# Prepare an External GitLab and Runner

## Overview

This page shows one recommended way to prepare a GitLab Enterprise Edition (EE)
server and a group runner for BuildStreaM in `external` mode. It is an example,
not the only way. Any setup that provides the values in
[Variables](#variables) and passes the checks in
[Verification](#verification) works.

The group, token, and runner names on this page are samples. Choose your own
names. The steps cover the GitLab host, the runner host, and the Omnia
Infrastructure Manager (OIM), in that order. In the example, GitLab and the
runner run on the same machine.

This page does not cover the generation of certificates. It also does not
replace the GitLab and GitLab Runner documentation. After you complete these
steps, continue with [Configure an External GitLab for BuildStreaM](configure_external_gitlab.md).

!!! note

    The steps on this page were validated by the Omnia engineering team in a
    laboratory with GitLab EE 19.6 and GitLab Runner 19.5. BuildStreaM accepts
    GitLab 17.x, 18.x, and 19.x. The commands for GitLab, GitLab Runner, and the
    operating system are examples. Check them against the documentation of the
    versions that you install.

## Prerequisites

- **GitLab host:** A RHEL-family Linux host with `dnf`, root access, and the
  hardware that the GitLab documentation lists for your number of users.
- **Runner host:** A RHEL-family Linux host with `dnf`, root access, and
  `podman`. It can be the GitLab host. A separate runner host also works; see
  step C3.
- **Network:**
    - The runner host and the OIM reach the GitLab host over HTTPS. The port is
      the port in `gitlab_external_url`, and 443 when the URL has no port.
    - The runner host reaches `OIM_IP:8010`. The port is the value of
      `build_stream_port`.
- **DNS:** Not required. The example uses the IP address.
- **Certificates:** Three files that you already have. See
  [Certificates](#certificates).
- **Air-gapped sites:** Mirror the `gitlab-ee` and `gitlab-runner` RPM packages,
  the `alpine` image that the runner uses, and the helper images that the
  `podman` executor pulls.

### Variables

Set each variable on the host where its commands run. Fill in the empty values
before you run the commands.

| Variable | Value | Used on | Description |
|---|---|---|---|
| `GITLAB_HOST` | Your value | GitLab host, runner host, OIM | IP address or host name of the GitLab server. The certificate file names and the URL must match it. |
| `GROUP_NAME` | Sample: `omnia-lab` | GitLab host, runner host, OIM | Name of the GitLab group that holds the Omnia project. Use a valid GitLab group path in lowercase, without spaces. It must equal `gitlab_project_namespace`. |
| `OIM_IP` | `<OIM_IP>` | Runner host, OIM | IP address of the OIM. The runner must reach `OIM_IP:8010`. |
| `GROUP_ID` | From step B3 | Runner host | ID of the group in `GROUP_NAME`. |
| `TOKEN` | From step B1 | GitLab host | Personal access token. Never store it in a file. |

### Certificates

The example uses the following files on the GitLab host in `/root/gitlab-certs/`.

| File | Description | Used by |
|---|---|---|
| `ca.crt` | Root CA certificate. It is the trust anchor and signs the server certificate. | Every client, such as GitLab Runner, the OIM, `curl`, and browsers |
| `gitlab.crt` | GitLab server certificate, signed by `ca.crt`. | GitLab only. GitLab presents it during the TLS handshake. |
| `gitlab.key` | Private key of `gitlab.crt`. | GitLab only. Never copy it to another host. |

`ca.crt` and `gitlab.crt` are different certificates. The Subject Alternative
Name (SAN) of `gitlab.crt` must contain `GITLAB_HOST`, because clients connect
with that value. The trust chain is:

```text
ca.crt (Root CA)
    |
    +-- gitlab.crt (GitLab server certificate)
```

Clients trust GitLab by installing `ca.crt`. They do not need `gitlab.crt`. In
the example, the same `ca.crt` is copied to the runner and to the OIM. You can
use separate certificates for different connections, if each client receives a
CA certificate that validates the GitLab server certificate.

## Procedure

Complete the following tasks in order. Run each task on the host that its heading names.

### Install GitLab EE

On the GitLab host, as root, add the GitLab package repository and install
GitLab EE. The installation starts over HTTP. The next section switches it to
HTTPS.

```bash title="Run on: GitLab host"
curl https://packages.gitlab.com/install/repositories/gitlab/gitlab-ee/script.rpm.sh | bash
dnf list --showduplicates gitlab-ee | grep '^gitlab-ee.*19\.6\.'
# Choose the exact 19.6.x version from the list, then run:
EXTERNAL_URL="http://$GITLAB_HOST" dnf install -y gitlab-ee-<19.6.x-version>
```

!!! warning

    The `script.rpm.sh | bash` commands run remote code as root. Use an
    internal mirror where your site requires it, or download the script and
    review it first.

### Enable HTTPS on GitLab

Perform these steps on the GitLab host, as root. They install the existing
server certificate and private key, and switch GitLab to HTTPS.

1. Install the server certificate and the private key. The file names must
   match `GITLAB_HOST`.

    ```bash title="Run on: GitLab host"
    mkdir -p /etc/gitlab/ssl && chmod 755 /etc/gitlab/ssl
    cp /root/gitlab-certs/gitlab.crt /etc/gitlab/ssl/$GITLAB_HOST.crt
    cp /root/gitlab-certs/gitlab.key /etc/gitlab/ssl/$GITLAB_HOST.key
    chmod 600 /etc/gitlab/ssl/$GITLAB_HOST.key
    ```

2. Switch GitLab to HTTPS and apply the configuration:

    ```bash title="Run on: GitLab host"
    cp /etc/gitlab/gitlab.rb /etc/gitlab/gitlab.rb.bak
    sed -i "s|^external_url .*|external_url 'https://$GITLAB_HOST'|" /etc/gitlab/gitlab.rb
    grep -q "redirect_http_to_https" /etc/gitlab/gitlab.rb || cat >> /etc/gitlab/gitlab.rb <<'EOF'
    nginx['redirect_http_to_https'] = true
    letsencrypt['enable'] = false
    EOF
    gitlab-ctl reconfigure
    gitlab-ctl restart nginx
    firewall-cmd --permanent --add-service=https && firewall-cmd --reload   # if firewalld is on
    ```

3. Verify that TLS works:

    ```bash title="Run on: GitLab host"
    curl --cacert /root/gitlab-certs/ca.crt -s https://$GITLAB_HOST/api/v4/version
    openssl s_client -connect $GITLAB_HOST:443 -CAfile /root/gitlab-certs/ca.crt </dev/null 2>/dev/null | grep "Verify return code"
    ```

    The first command returns `{"message":"401 Unauthorized"}`. TLS works, and
    GitLab requires authentication. The second command returns
    `Verify return code: 0 (ok)`.

### Create the personal access token and the group

Perform these steps on the GitLab host.

1. Create a personal access token with the `api` and `write_repository` scopes.
   In the GitLab UI, go to your profile, and then select **Access tokens**.

    The user must have the Owner or Maintainer role on the group and the right
    to create projects in it. Instance administrator rights are not required.
    The example uses the `root` user.

    As an alternative, create the token from the console. This command prints
    the token to the terminal. Clear the scrollback afterward, and do not paste
    the value anywhere else:

    ```bash title="Run on: GitLab host"
    gitlab-rails runner "t = User.find_by_username('root').personal_access_tokens.create!(scopes: [:api, :write_repository], name: 'omnia-external', expires_at: 365.days.from_now); puts t.token"
    ```

    Save the printed value as `TOKEN`. Let GitLab generate the token. Do not
    build a token by hand.

2. Check the GitLab version and the token. The version must be 17.x, 18.x, or
   19.x.

    ```bash title="Run on: GitLab host"
    export GL=https://$GITLAB_HOST CA=/root/gitlab-certs/ca.crt TOKEN=<paste-token> GROUP_NAME=omnia-lab
    curl -s --cacert $CA -H "PRIVATE-TOKEN: $TOKEN" $GL/api/v4/version
    ```

3. Create the group:

    ```bash title="Run on: GitLab host"
    curl -s --cacert $CA -H "PRIVATE-TOKEN: $TOKEN" -X POST $GL/api/v4/groups -d name=$GROUP_NAME -d path=$GROUP_NAME
    ```

    Note the `id` value in the response. It is `GROUP_ID`.

Do not create a project. BuildStreaM creates `<GROUP_NAME>/omnia-catalog`
itself.

### Create and register the group runner

Perform these steps on the runner host, as root.

1. Create the runner and get its token. In the GitLab UI, open the group
   `GROUP_NAME`, and then go to **Build** > **Runners**. Click **New group
   runner**, select **Run untagged jobs**, create the runner, and copy the
   `glrt-` token. As an alternative, use the API:

    ```bash title="Run on: GitLab host"
    curl -s --cacert $CA -H "PRIVATE-TOKEN: $TOKEN" -X POST $GL/api/v4/user/runners \
      -d runner_type=group_type -d group_id=<GROUP_ID> -d run_untagged=true -d description=omnia-ext-runner
    ```

    The response contains the runner `token`, which starts with `glrt-`.

2. Install GitLab Runner and `podman`. The BuildStreaM pipeline scripts run
   `apk add` inside an Alpine container. Use the docker executor with the
   `podman` socket, not the shell executor.

    ```bash title="Run on: runner host"
    curl -L https://packages.gitlab.com/install/repositories/runner/gitlab-runner/script.rpm.sh | bash
    dnf list --showduplicates gitlab-runner | grep '^gitlab-runner.*19\.5\.'
    # Choose the exact 19.5.x version from the list, then run:
    dnf install -y gitlab-runner-<19.5.x-version> podman podman-docker
    systemctl enable --now podman.socket
    gitlab-runner --version
    ```

3. Make the runner trust the Root CA. The runner reads the CA from
   `/etc/gitlab-runner/certs/<GITLAB_HOST>.crt`. The file is named after the
   GitLab host, but its content is `ca.crt`, not `gitlab.crt`. The runner passes
   the file to jobs as `CI_SERVER_TLS_CA_FILE`, which the BuildStreaM pipelines
   use for their calls to GitLab.

    When the runner runs on the GitLab host, copy the local file:

    ```bash title="Run on: runner host"
    mkdir -p /etc/gitlab-runner/certs
    cp /root/gitlab-certs/ca.crt /etc/gitlab-runner/certs/$GITLAB_HOST.crt
    ```

    When the runner runs on a separate host, copy the file from the GitLab
    host:

    ```bash title="Run on: runner host"
    mkdir -p /etc/gitlab-runner/certs
    scp root@$GITLAB_HOST:/root/gitlab-certs/ca.crt /etc/gitlab-runner/certs/$GITLAB_HOST.crt
    ```

4. Register and start the runner. Replace `glrt-XXXX` with the runner token.

    ```bash title="Run on: runner host"
    gitlab-runner register --non-interactive \
      --url https://$GITLAB_HOST/ --token glrt-XXXX \
      --executor docker --docker-image docker.io/library/alpine:3.24.2 \
      --docker-host unix:///run/podman/podman.sock \
      --docker-pull-policy if-not-present \
      --description omnia-ext-runner
    systemctl enable --now gitlab-runner
    gitlab-runner verify
    ```

    In the GitLab UI, confirm that the runner is online.

### Configure the OIM

Perform these steps on the OIM, as root.

1. Install the Root CA on the OIM. The OIM needs `ca.crt`, not `gitlab.crt`. The
   file must be owned by root and have mode `0644` or stricter. The path in this
   example must equal `gitlab_ca_cert_path` in step 2.

    ```bash title="Run on: OIM host"
    scp root@$GITLAB_HOST:/root/gitlab-certs/ca.crt /etc/pki/tls/certs/gitlab-ca.pem
    chown root:root /etc/pki/tls/certs/gitlab-ca.pem && chmod 644 /etc/pki/tls/certs/gitlab-ca.pem
    curl --cacert /etc/pki/tls/certs/gitlab-ca.pem -s -o /dev/null -w "%{http_code}\n" https://$GITLAB_HOST/api/v4/version
    ```

    The last command returns `401`.

    `gitlab-ca.pem` is a local copy of `ca.crt` with a different name. When the
    OIM connects, GitLab presents `gitlab.crt`, and the OIM validates it with
    `gitlab-ca.pem`.

2. Edit `build_stream_config.yml` in
   `$OMNIA_DATA_PATH/build_stream/input/<project>/`. Replace `<GITLAB_HOST>`,
   `<OIM_IP>`, and the namespace with your values. The namespace must equal
   `GROUP_NAME`.

    ```yaml title="File: /opt/omnia/build_stream/input/project_default/build_stream_config.yml"
    enable_build_stream: true
    build_stream_host_ip: "<OIM_IP>"
    gitlab_mode: "external"
    gitlab_external_url: "https://<GITLAB_HOST>"
    gitlab_project_namespace: "omnia-lab"
    gitlab_ca_cert_path: "/etc/pki/tls/certs/gitlab-ca.pem"
    ```

    Leave `gitlab_host` empty. It is a BuildStreaM setting for `hosted` mode,
    and it is separate from the `GITLAB_HOST` shell variable on this page.

3. Run the BuildStreaM deployment and enter the `gitlab_api_token` when prompted.
   For the command, the credentials, and the verification, see
   [Configure an External GitLab for BuildStreaM](configure_external_gitlab.md#procedure).

## Verification

Run the following checks before you deploy BuildStreaM.

| Number | Check | Expected result |
|---|---|---|
| 1 | `curl --cacert ... https://$GITLAB_HOST/api/v4/version` on the GitLab host and on the OIM | `401`, not a TLS error |
| 2 | `openssl s_client ... \| grep "Verify return code"` | `0 (ok)` |
| 3 | `GET /api/v4/version` with `TOKEN` | Version 17.x, 18.x, or 19.x |
| 4 | Group `GROUP_NAME` exists | The response of `GET /api/v4/groups?search=$GROUP_NAME` lists it |
| 5 | Runner `omnia-ext-runner` | Online in the UI, and `gitlab-runner verify` passes |
| 6 | Runner host to `OIM_IP:8010` | Reachable |
| 7 | `gitlab-runner --version` and the `gitlab-ee` version | The versions that you installed |
| 8 | `openssl x509 -in /root/gitlab-certs/ca.crt -noout -subject -issuer` | Subject and issuer are the same (self-signed Root CA) |
| 9 | `openssl x509 -in /root/gitlab-certs/gitlab.crt -noout -subject -issuer` | Subject is the GitLab host, and the issuer is the Root CA |

The output of checks 8 and 9 looks like this:

```text
ca.crt:      subject=CN=Omnia Lab CA      issuer=CN=Omnia Lab CA
gitlab.crt:  subject=CN=<GITLAB_HOST>     issuer=CN=Omnia Lab CA
```

### Notes

- **Certificate roles:** GitLab uses `gitlab.crt` and `gitlab.key`. The runner
  and the OIM trust `ca.crt`. On the runner the file is named
  `<GITLAB_HOST>.crt`, and on the OIM it is named `gitlab-ca.pem`. Both contain
  `ca.crt`.
- **Sample names:** `omnia-lab` (group), `omnia-external` (token), and
  `omnia-ext-runner` (runner) are examples. Only the group name must match
  between GitLab and `gitlab_project_namespace`.
- **Token format:** GitLab 19.x personal access tokens use a routable format.
  A token built from random hexadecimal characters does not match it. Let
  GitLab generate the token, and confirm it with check 3.
- **Alpine image:** The `alpine` image tag must exist in your registry mirror.
  Check it before you register the runner.
- **Secrets:** Keep the token out of files, shell history, and documents.

## Next steps

- [Configure an External GitLab for BuildStreaM](configure_external_gitlab.md) to configure BuildStreaM, enter the token, and deploy.
- [Execute Build Pipeline](execute_build_pipeline.md) to build images after the deployment.

## Troubleshooting

- **The runner does not pick up jobs:** Confirm that the runner is online, is
  not paused, and has **Run untagged jobs** selected.
- **Jobs fail with a TLS error against GitLab:** Confirm that
  `/etc/gitlab-runner/certs/<GITLAB_HOST>.crt` contains `ca.crt`, and that the
  file name matches the host name or IP address in the GitLab URL.
- **Jobs cannot reach the BuildStreaM API:** Confirm that the runner host
  reaches `OIM_IP:8010`.
- **BuildStreaM rejects the CA file:** Confirm that the file is owned by root,
  has mode `0644` or stricter, contains certificates only, and is 1 MiB or
  smaller.
- For other errors, see
  [Configure an External GitLab for BuildStreaM](configure_external_gitlab.md#troubleshooting).

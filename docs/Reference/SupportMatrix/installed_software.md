# Installed Software

This page lists software components that Omnia installs or configures across
the OIM, cluster nodes, and release container images. A version shown here can
represent an exact source pin, a permitted version constraint, or a version
provided by an operating-system repository. It does not imply that every
component is locked to one exact version.

The tables use the following version semantics:

- An exact value identifies a direct source pin for the named environment or
  artifact.
- A range such as `>=10.0.3` is an installation constraint, not a resolved
  version.
- `Latest` identifies a dynamically resolved package and is not reproducible
  without a release package manifest or SBOM.
- When the source does not record the resolved release version, the table says
  so rather than presenting the lower bound as the installed version.

## OIM software

|| Component | Version | License | Purpose |
|| --- | --- | --- | --- |
|| OpenCHAMI | v0.2.1 | Apache-2.0 | Open Composable Heterogeneous Adaptable Management Infrastructure |
|| ochami-cli | v0.11.0 | MIT | Command line interface for interacting with OpenCHAMI services. |
|| SMD | v2.20.5 | MIT | Stores and serves OpenCHAMI hardware inventory and functional-group membership. |
|| boot-service | v0.3.1 | MIT | Stores boot configurations and generates node iPXE boot parameters. |
|| metadata-service | v0.2.1 | MIT | Serves NoCloud-compatible metadata and cloud-init payloads for provisioned nodes. |
|| TokenSmith | v0.4.1 | MIT | Issues and validates the JWTs used for OpenCHAMI service access. |
|| local-ca | v0.2.6 | MIT | Provides the local certificate authority used by OpenCHAMI services. |
|| Image Thrillhouse | v0.0.26 | Apache-2.0 | OpenCHAMI image build engine used by Image Build Manager (ghcr.io/openchami/image-thrillhouse:v0.0.26) |
|| coresmd | v0.7.0 | MIT | Connects CoreDHCP and CoreDNS to the inventory held in SMD. |
|| HAProxy | latest | GPL-2.0-only | Exposes the OpenCHAMI service APIs through a single HTTPS endpoint. |
|| Pulp container | 3.123.1 | GPL-2.0-only | Pulp 3 pulpcore package |
|| pulpcore | 3.123.1 | GPL-2.0-only | Pulp Django Application and Related Modules |
|| pulp-cli | 0.41.1 | GPL-2.0-only | Command line interface to talk to pulpcore's REST API. |
|| minio | RELEASE.2026-08-04T00-00-00Z | GNU Affero General Public License v3.0 (AGPLv3) | MinIO is a high-performance object storage system compatible with the Amazon S3 API. |
|| s3cmd | Latest | GPL-2.0 | Command-line tool for MinIO S3 operations, installed from EPEL |
|| regctl | v0.11.7 | Apache-2.0 | Registry client downloaded from GitHub releases for OCI image operations |
|| registry | 3.1.2 | Apache-2.0 license | Docker Registry is the official image registry service for storing and distributing Docker images. |
|| PostgreSQL (OpenCHAMI) | 11.5-alpine | PostgreSQL | Stores OpenCHAMI service data. |
|| postgresSQL (BuildStreaM) | 16 | PostgreSQL | PostgreSQL, also known as Postgres, is a free and open-source relational database management system emphasizing extensibility and SQL compliance. |

## Build Stream

Omnia installs the GitLab CE, GitLab Runner, GitLab Runner Helper Image, and Alpine Runner Image components in `hosted` mode only. In `external` mode, you provide GitLab and the runner.

||| Component | Version | License | Purpose |
||| --- | --- | --- | --- |
||| GitLab CE | 19.5.3 | MIT | GitLab Community Edition for Git hosting and CI/CD |
||| GitLab Runner | v19.5.2 | MIT | GitLab Runner for executing CI/CD jobs |
||| GitLab Runner Helper Image | v19.5.2 | MIT | Helper image for GitLab Runner operations |
||| Alpine Runner Image | 3.24.2 | MIT | Alpine Linux base image for GitLab Runner |
||| Wolfi pip | 26.2.2-r0 | Apache-2.0 | Python package installer from Wolfi OS |
||| Omnia Build Stream | 1.3 | Apache License 2.0 | The omnia_build_stream image is the Omnia Build Stream API server (BSM FastAPI service). It orchestrates image builds, deployments, and validations for BuildStreaM. |

### Build Stream Python Dependencies

||| Package | Version | License | Purpose |
||| --- | --- | --- | --- |
||| setuptools | 84.2.1 | MIT | Python package installation and distribution |
||| uv | 0.13.4 | MIT | Fast Python package installer and resolver |
||| Black | 26.10.1 | MIT | Python code formatter |
||| PyJWT | >=2.15.0 | MIT | JSON Web Token implementation for Python |
||| urllib3 | >=2.8.0 | MIT | HTTP library with thread-safe connection pooling |
||| anyio | >=4.14.2 | MIT | Asyncio and trio compatibility layer |
||| cryptography | >=50.0.0 | Apache-2.0 | Cryptographic recipes and primitives for Python |
||| starlette | >=1.3.1 | BSD-3-Clause | Lightweight ASGI framework |
||| ansible-core | >=2.21.6 | GPL-3.0-only | Core components of Ansible automation tool |
||| pydantic-settings | >=2.14.2 | MIT | Settings management for Pydantic |
||| pydantic | >=2.11.0 | MIT | Data validation using Python type annotations |
||| Mako | >=1.4.2 | MIT | Hyperfast and lightweight templating library |
||| msgpack | >=1.2.1 | Apache-2.0 | Binary serialization library |
||| certifi | >=2026.10.19 | MPL-2.0 | Mozilla CA certificate bundle for validating TLS certificates in Python |

## Kubernetes

|| Component | Version | License | Purpose |
|| --- | --- | --- | --- |
|| Kubernetes Core Components | 1.35.1 | Apache-2.0 | Includes essential Kubernetes control plane and node components such as kubectl, kubelet, kubeadm, kube-apiserver, kube-controller-manager, kube-scheduler, kube-proxy, and cri-o for cluster management and container runtime. |
|| etcd | 3.6.6-0 | Apache-2.0 | Relational database used by Kubernetes |
|| CoreDNS | v1.13.1 | Apache-2.0 | DNS server that chains plugins. |
|| calico/cni | v3.32.1 | Apache-2.0 | Cloud native networking and network |
|| calico/kube-controllers | v3.32.1 | Apache-2.0 | Cloud native networking and network |
|| calico/node | v3.32.1 | Apache-2.0 | Cloud native networking and network |
|| metallb | v0.16.1 | Apache-2.0 | A network load-balancer implementation for Kubernetes using standard routing protocols |
|| kube-vip | v1.2.2 | Apache-2.0 | Kubernetes Control Plane Virtual IP and Load-Balancer |
|| cert-manager | v1.10.0 | Apache-2.0 | X.509 certificate management for Kubernetes |
|| helm | v3.20.1 | Apache-2.0 | Kubernetes Package Manager |
|| pause | 3.10.1 | Apache-2.0 | kubernetes pause container |
|| alpine/kubectl | 1.35.1 | Apache-2.0 | Lightweight Alpine-based container image providing kubectl CLI for Kubernetes cluster management. |
|| Kubernetes pip module | 37.0.1 | Apache-2.0 | Official Python client library for kubernetes |
|| kubernetes | 37.0.1 | Apache-2.0 | Python client for talk to a kubernetes cluster |
|| cri-o | 1.35.1 | Apache-2.0 | CLI and validation tools for Kubelet Container Runtime Interface (CRI) |

## Storage and CSI drivers

|| Component | Version | License | Purpose |
|| --- | --- | --- | --- |
|| csi powerscale driver | v2.18.0 | Apache-2.0 | CSI Driver for Dell PowerScale |
|| Dell helm-charts | container-storage-modules-1.11.0 | Apache-2.0 license | The source for Dell Helm charts |
|| CSI provisioner | v6.3.0 | Apache-2.0 license | Sidecar container that watches Kubernetes PersistentVolumeClaim objects and triggers CreateVolume/DeleteVolume against a CSI endpoint |
|| CSI attacher | v4.13.0 | Apache-2.0 license | Sidecar container that watches Kubernetes VolumeAttachment objects and triggers ControllerPublish/Unpublish against a CSI endpoint |
|| CSI snapshotter | v8.6.0 | Apache-2.0 license | Sidecar container that watches Kubernetes Snapshot CRD objects and triggers CreateSnapshot/DeleteSnapshot against a CSI endpoint. |
|| CSI resizer | v2.2.1 | Apache-2.0 license | Sidecar container that watches Kubernetes PersistentVolumeClaims objects and triggers controller side expansion operation against a CSI endpoint |
|| CSI node driver registrar | v2.18.0 | Apache-2.0 license | Sidecar container that registers a CSI driver with the kubelet using the kubelet plugin registration mechanism. |
|| CSI external health monitor controller | v0.18.0 | Apache-2.0 license | This repo contains sidecar controller and agent for volume health monitoring. |
|| CSI replicator | v1.16.0 | Apache-2.0 license | Dell Container Storage Modules (CSM) for Replication aims at extending native Kubernetes functionality to support Disaster Recovery workflows by utilizing storage array based replication. |
|| csm metadata retriever | v1.15.0 | Apache-2.0 license | Dell csi-metadata-retriever controller to retrieve various metadata from the cluster using kubeapi. |
|| csm-authorization-sidecar | v2.6.0 | Apache-2.0 | Dell CSI authorization sidecar for secure storage access |
|| podmon | v1.17.0 | Apache-2.0 license | Dell pod monitoring for CSI driver health monitoring |
|| external-snapshotter | v8.6.0 | Apache-2.0 license | External snapshotter for Kubernetes volume snapshots |
|| snapshot controller | v8.5.0 | Apache-2.0 license | The snapshot-controller in Kubernetes manages the creation and management of volume snapshots, enabling point-in-time copies of your data for CSI drivers |
|| karavi-observability | v1.16.0 | Apache-2.0 license | Dell CSM Observability for PowerScale |
|| CSM Metrics PowerScale | v1.13.0 | Apache-2.0 | Dell CSM Metrics PowerScale exporter for storage telemetry |
|| nfs-subdir-external-provisioner | v4.0.2 | Apache-2.0 | Dynamic sub-dir volume provisioner on a remote NFS server. |
|| nfs-subdir-external-provisioner image | v4.0.2 | Apache License 2.0 | A dynamic storage provisioner for Kubernetes that uses an existing NFS server to create subdirectories for Persistent Volumes automatically. |
|| VAST Repo and Client | 4.5.5 | GPL-2.0 | VAST NFS client installation and repository for storage telemetry integration |
|| iscsi-initiator-utils | Latest from RHEL 10 baseos | GPL-2.0-or-later | iSCSI initiator utilities |
|| device-mapper-multipath | Latest from RHEL 10 baseos | GPL-2.0-or-later | Device mapper multipath tools |
|| sg3_utils | Latest from RHEL 10 baseos | GPL-2.0-or-later | SCSI utility tools |
|| lsscsi | Latest from RHEL 10 baseos | GPL-2.0-or-later | List SCSI devices utility |

## Slurm

|| Component | Version | License | Purpose |
|| --- | --- | --- | --- |
|| Slurm Workload manager | 25.05.2 | GPL-2.0-only | HPC Workload Manager |
|| Munge | 0.5.15 | GPL-3.0 | MUNGE (MUNGE Uid 'N' Gid Emporium) is an authentication service for creating and validating user credentials. |
|| MariaDB | 10.11.18 | GPL-2.0-only | Open source relational database used by Slurm |
|| initscripts | 10.26 | GPL-2.0-only | Basic support for legacy System V init scripts |
|| python3-PyMySQL | 1.1.1 | MIT | Pure-Python MySQL client library |
|| OpenMPI | 5.0.7 | BSD-3-Clause-Clear | Open MPI main development repository |
|| nvidia/hpc-benchmarks | 25.09 | NVIDIA License | NVIDIA HPC benchmark suite for performance testing |
|| pmix | Latest from RHEL 10 appstream | BSD-3-Clause | Process Management Interface Exascale (PMIx) for parallel job management |

## GPU and accelerator

|| Component | Version | License | Purpose |
|| --- | --- | --- | --- |
|| CUDA | 13.3.1 | NVIDIA Software License | The NVIDIA® CUDA® Toolkit provides a development environment for creating high-performance, GPU-accelerated applications. |
|| doca-ofed | 3.2.1 | NVIDIA DOCA EULA | NVIDIA DOCA OFED driver |
|| UCX | 1.18.0 | BSD-3-Clause | Unified Communication X - high-performance network communication library for HPC |
|| UCX (with DOCA) | 1.20.0 | BSD-3-Clause | Unified Communication X - high-performance network communication library for HPC (installed with DOCA OFED) |

## Authentication

|| Component | Version | License | Purpose |
|| --- | --- | --- | --- |
|| OpenLDAP | Latest from Wolfi | GPL-3.0-only | OpenLDAP is a free, open-source implementation of the Lightweight Directory Access Protocol (LDAP) developed by the OpenLDAP Project |
|| openldap-clients | Latest RPM from RHEL 10 baseos | OpenLDAP Public License | LDAP client libraries for directory service access |
|| Omnia Auth | 1.2 | Apache License 2.0 | The omnia_auth image is part of Dell's Omnia toolkit and is responsible for authentication services within HPC, AI, and data analytics clusters. It primarily manages centralized user authentication and integrates with OpenLDAP to provide secure access control across the cluster. |
|| nss-pam-ldapd | Latest RPM from EPEL | LGPL-2.1-or-later | NSS/PAM module for LDAP authentication integration |
|| sssd | Latest RPM from RHEL 10 baseos | GPL-3.0-or-later | System Security Services Daemon for centralized identity management |
|| oddjob-mkhomedir | Latest RPM from RHEL 10 appstream | BSD-3-Clause | Oddjob helper for automatic home directory creation |
|| authselect | Latest RPM from RHEL 10 baseos | GPL-3.0-or-later | Tool for configuring system authentication sources |

## Runtime Ansible collections

Domain initialization installs these direct collection dependencies for Omnia
runtime operations on the OIM. In the **Declared by** column, each domain name
refers to `src/<domain>/requirements.yml`.

|| Component | Installed environment | Declared by | Direct/indirect | Constraint | Resolved and validated version | License |
|| --- | --- | --- | --- | --- | --- | --- |
|| containers.podman | OIM runtime Ansible collection set | `build_stream`, `image_build_manager`, `repo_manager`, `telemetry`, `utils` | Direct | `==1.16.2` | Not recorded separately; the source constraint is exact. | GPL-3.0-or-later |
|| kubernetes.core | OIM runtime Ansible collection set | `telemetry` | Direct | `==6.5.0` | Not recorded separately; the source constraint is exact. | GPL-3.0-only |
|| ansible.utils | OIM runtime Ansible collection set | `image_build_manager`, `orchestrator`, `repo_manager`, `telemetry`, `utils` | Direct | `==5.1.1` | Not recorded separately; the source constraint is exact. | Apache-2.0 |
|| community.crypto | OIM runtime Ansible collection set | `image_build_manager`, `repo_manager`, `telemetry`, `utils` | Direct | `==2.23.0` | Not recorded separately; the source constraint is exact. | Apache-2.0 |
|| community.general | OIM runtime Ansible collection set | `build_stream`, `discovery`, `image_build_manager`, `orchestrator`, `repo_manager`, `telemetry`, `utils` | Direct | `==10.3.0` | Not recorded separately; the source constraint is exact. | GPL-3.0-only |
|| ansible.posix | OIM runtime Ansible collection set | `build_stream`, `discovery`, `image_build_manager`, `orchestrator`, `repo_manager`, `telemetry` | Direct | `==2.0.0` | Not recorded separately; the source constraint is exact. | GPL-3.0-or-later |
|| dellemc.openmanage | OIM runtime Ansible collection set | `orchestrator`, `utils` | Direct | `>=10.0.3` | Not recorded. The installer can resolve any compatible version. | Apache-2.0 |


## Telemetry stack

|| Component | Version | License | Purpose |
|| --- | --- | --- | --- |
|| MySQL | 9.7.2 | GPL-2.0 | Internal database for the iDRAC Telemetry service inventory. |
|| PyMySQL | 1.2.3 | MIT | Python client used by Telemetry to reconcile iDRAC service-inventory records in MySQL. |
|| prometheus_client | 0.26.0 | Apache-2.0 AND BSD-2-Clause | Python client for the Prometheus monitoring system, used for PowerScale metrics export. |
|| idrac-telemetry-reference tools | commit ID: cfa9102a900a76afe9de578d080e98f685625814 | Apache-2.0 | Reference toolset for PowerEdge telemetry metric collection and integration with analytics and visualization solutions. |
|| idrac-telemetry-receiver | 1.4 | Apache License 2.0 | The idrac_telemetry_receiver image is part of Dell's Telemetry Reference Tools for PowerEdge servers. It is designed to collect and stream telemetry data from Dell iDRAC (Integrated Dell Remote Access Controller) interfaces to external analytics platforms for monitoring and visualization. |
|| LDMS | 4.5.3 | GPL-2.0 | OVIS/LDMS High Performance Computing monitoring, analysis, and visualization project. |
|| NERSC-LDMS | commit 1f46921 | BSD-3-Clause | Helm Chart, Image Build, and Dashboards for the Light Weight Distributed Metric Service |
|| LDMS Aggregator image | 1.3 | Apache License 2.0 and GPL-2.0-or-later | Ubuntu-based container with LDMS tools for telemetry and metric collection in HPC/AI environments. |
|| pip | 26.2.0 | MIT | Python package installer for Ubuntu LDMS container build and runtime. |
|| setuptools | 83.0.0 | MIT | Python package installation and distribution for Ubuntu LDMS container. |
|| Strimzi-Kafka | 1.2.0-kafka-4.3.1 | Apache-2.0 license | Apache Kafka® running on Kubernetes |
|| Strimzi Kafka Operator | 1.2.0 | Apache-2.0 license | Deploy and manage Apache Kafka clusters on Kubernetes/OpenShift |
|| Strimzi Kafka Operator Helm Chart | 1.2.0 | Apache-2.0 license | Deploy Strimzi Kafka Operator on Kubernetes using Helm 3 |
|| Strimzi Kafka Bridge | 1.2.0 | Apache-2.0 license | Provides an HTTP-based API for Apache Kafka, enabling REST clients to produce and consume messages without using Kafka protocol directly. |
|| apache/activemq | 6.3.2 | Apache-2.0 | Apache ActiveMQ message broker |
|| VictoriaMetrics | v1.153.0 | Apache-2.0 license | VictoriaMetrics: fast, cost-effective monitoring solution and time series database |
|| VictoriaMetrics operator | v0.75.0 | Apache-2.0 license | Kubernetes operator for VictoriaMetrics |
|| VictoriaMetrics operator Helm Chart | 0.68.1 | Apache-2.0 license | Deploy the VictoriaMetrics operator on Kubernetes using Helm |
|| VictoriaLogs | v1.53.0 | Apache-2.0 license | Centralized log storage and querying for VictoriaMetrics |
|| VLAgent | v1.53.0 | Apache-2.0 license | VictoriaLogs agent for log collection |
|| vmagent | v1.153.0 | Apache License 2.0 | A lightweight agent for collecting metrics from various sources, filtering, relabeling, and sending them to VictoriaMetrics or other storage systems via Prometheus/VictoriaMetrics remote_write protocols. |
|| vmstorage | v1.153.0 | Apache License 2.0 | vmstorage is the storage node for VictoriaMetrics cluster mode, responsible for storing time-series data. |
|| vminsert | v1.153.0 | Apache License 2.0 | vminsert handles ingestion of metrics into VictoriaMetrics cluster mode. |
|| vmselect | v1.153.0 | Apache License 2.0 | vmselect handles query execution in VictoriaMetrics cluster mode. |
|| victoriapump | 1.4 | Apache License 2.0 | The victoriapump image is part of Dell's Omnia telemetry pipeline and is designed to push telemetry metrics into VictoriaMetrics, a high-performance time-series database optimized for large-scale monitoring and observability. |
|| Kafkapump | 1.4 | Apache License 2.0 | The kafkapump image is part of Dell's Omnia telemetry pipeline and is designed to consume telemetry data from Kafka topics and forward it to downstream systems such as time-series databases (e.g., VictoriaMetrics) or analytics platforms. |
|| Vector | 0.59.0-debian | Apache-2.0 | A high-performance observability data pipeline for logs, metrics, and traces |
|| OTEL Collector | 0.160.0 | Apache-2.0 | OpenTelemetry Collector for metrics and logs collection |
|| curlimages/curl | 8.22.0 | MIT | Lightweight container with curl utility |
|| nginx-unprivileged | 1.30.4 | BSD-2-Clause | Unprivileged NGINX container image |
|| python | 3.12-slim | Python Software Foundation License (PSF) | Python 3.12 slim container image used by the PowerScale telemetry components |

!!! note
    The iDRAC Telemetry Reference Tools commit ID identifies the upstream
    source revision used to build the `kafkapump`, `victoriapump`, and
    `idrac-telemetry-receiver` images. The authoritative revision is the
    `IDRAC_TELEMETRY_COMMIT` value pinned in the Omnia telemetry container
    build script.

## Container and runtime software

|| Component | Version | License | Purpose |
|| --- | --- | --- | --- |
|| podman | Latest from RHEL 10 appstream | Apache License 2.0 | Podman: A tool for managing OCI containers and pods. |
|| Busybox base image | 1.38 | Apache-2.0 license | BusyBox combines tiny versions of many common UNIX utilities into a single small executable |
|| apptainer | Latest from EPEL | LGPL-2.1-or-later | Container runtime for HPC |

## Container Operating Systems

|| Component | Version | License | Purpose |
|| --- | --- | --- | --- |
|| Wolfi | wolfi-base | Apache-2.0 | Wolfi is a community Linux distribution designed for cloud-native workloads, built from source with reproducible builds. |
|| Ubuntu 26.04 | 26.04 | GNU General Public License v2.0 or later | Ubuntu is a Linux distribution for desktop and server. |
|| AlmaLinux 10.0 | 10.0 | GNU General Public License v2.0 or later | AlmaLinux is a free and open-source Linux distribution that is a downstream rebuild of RHEL. |

## Utilities and libraries

|| Component | Version | License | Purpose |
|| --- | --- | --- | --- |
|| gcc-c++ | Latest from RHEL appstream | GPL-3.0-only | This package adds C++ support to the GNU Compiler Collection. It includes support for most of the current C++ specification, including templates and exception handling. |
|| unattended-upgrades | Latest | GPL-2.0 | Automatic installation of security upgrades on Ubuntu systems |
|| golang.org/x/sys | v0.46.0 (image-build) | BSD-3-Clause | supplemental Go packages for low level interactions with the operating system |
|| golang.org/x/text | v0.40.0 | BSD-3-Clause | mirror Go text processing support |
|| Go | 1.26.5 | BSD-3-Clause | Go is an open source programming language that makes it easy to build simple, reliable, and efficient software. |
|| Git LFS | 3.7.1-patched | MIT | Git LFS is a command line extension and specification for managing large files with Git. |
|| python3-netaddr | 1.3.0 | BSD?2-Clause, BSD?3-Clause | A network address manipulation library for Python |
|| libssh | Latest from Wolfi | LGPL-2.1-OR-LATER | C library implementing SSHv2 protocol for secure remote access, file transfer, and encrypted communication |
|| python3.12 | 3.12.9 | Python Software Foundation License (PSF) | Python 3.12 is the core interpreter and standard library for the Python programming language, enabling execution of Python applications and scripts on the system. |

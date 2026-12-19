# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

This file was started on May 30, 2025. Changes prior to this date are not included in the CHANGELOG.

## [v0.20261219.0] - 2026-12-19

### Changed
- Rebuild without changes since v0.20261218.0: the tag only exists so that the container image is rebuilt with the component versions currently pinned in osism/release (above all the osism package) and is released under the same version as the other OSISM container images

## [v0.20261218.0] - 2026-12-18

### Fixed
- Backport kolla_toolbox fix that stopped service passwords and the Keystone admin password from leaking into syslog via "Invoked with" module logging (osism/container-image-kolla-ansible#1005)
- Fix kolla_toolbox masking auth dict values (domain, project and user names) in openstack.cloud module results, which broke keystone, octavia, magnum and nova tasks after the secrets fix backport (osism/container-image-kolla-ansible#1005)
- Carry the upstream fix giving each remaining uwsgi-hosted API its own oslo.messaging queue manager process name, fixing intermittent HTTP 500 errors caused by a shared /dev/shm qmanager file (osism/container-image-kolla-ansible#1008)
- Carry a patch to copy cinder's Ceph keyrings and cluster configuration into glance-api, opt-in via glance_cinder_store_ceph_keyrings, needed when cinder's image_upload_use_cinder_backend stores images as Ceph-backed volumes that glance's cinder store attaches directly (osism/container-image-kolla-ansible#1010)

### Removed
- Drop the 2025.1 and 2025.2 mariadb healthcheck start_period patches, now merged upstream (osism/container-image-kolla-ansible#1001)
- Trim the 2026.2 kolla_container_facts patches now that upstream covers the module-error fix and most of the removed-container skip, keeping only the remaining `ignore_removed=True` hunk (osism/container-image-kolla-ansible#1002)
- Drop the 2026.1 kolla_container_facts patches entirely and trim the 2025.2 and 2026.2 patches further, now that upstream backports cover them (osism/container-image-kolla-ansible#1004)
- Drop the remaining 2025.2 kolla_container_facts patch, now merged upstream (osism/container-image-kolla-ansible#1006)
- Drop the 2026.1 and 2026.2 uwsgi API processname patches, now merged upstream (osism/container-image-kolla-ansible#1009)

## [v0.20261202.1] - 2026-12-02

### Added
- Add 2026.2 build support, with build and push jobs and the carried 2026.1 patch set adapted for the new series (osism/container-image-kolla-ansible#997)

### Changed
- Mark the NVMe hostid patch as Submitted upstream now that it has been proposed to kolla-ansible master (osism/container-image-kolla-ansible#996)

### Fixed
- Backport the NVMe hostid patch to 2025.2 and 2026.1, fixing cinder-volume and nova-compute locking each other out of the shared NVMe host NQN when glance-api runs on the same host (osism/container-image-kolla-ansible#996)
- Backport the octavia-openvswitch patch to 2025.2 and 2026.1, fixing Open vSwitch not running on octavia-health-manager hosts when octavia_network_type is set to tenant (osism/container-image-kolla-ansible#996)
- Fix cinder image upload returning 403 by backporting glance service-to-service auth config to 2025.1 (osism/container-image-kolla-ansible#999)

## [v0.20261111.0] - 2026-11-11

### Added
- Add support for a proxy environment for Grafana via grafana_container_proxy (osism/container-image-kolla-ansible#958, contributed by Freerk-Ole Zakfeld (@fzakfeld))
- Add support for exporting ceilometer polled metrics to Prometheus via enable_ceilometer_prometheus_exporter (osism/container-image-kolla-ansible#981)

### Changed
- Install all Python packages, including kolla-ansible, in a single uv resolver run (osism/container-image-kolla-ansible#991)
- Always render ceilometer polling.yaml from a template and widen the default polled meters to cover billing and enabled services (osism/container-image-kolla-ansible#987)
- Update the upstream reference for the ironic shard ID patches to the change that actually merged (osism/container-image-kolla-ansible#990)

### Fixed
- Fix the Octavia precheck failing on tenant network deployments that use the OVN Neutron plugin agent (osism/container-image-kolla-ansible#986)
- Fix the 2025.1 build by cloning kolla-ansible from unmaintained/2025.1 now that stable/2025.1 was removed upstream (osism/container-image-kolla-ansible#993)

### Removed
- Remove the 2026.1 mariadb healthcheck start_period patch, now redundant since it merged upstream (osism/container-image-kolla-ansible#992)

## [v0.20261019.0] - 2026-10-19

### Added
- Fail the build when a package pinned in /requirements.txt is replaced by a later install, naming the package, the pin and the installed version (osism/container-image-kolla-ansible#983)
- Label a release build's image with the SBOM and base image it was built from, pinned by digest, resolving the release tag to a commit before reading any of its files (osism/container-image-kolla-ansible#978)

### Changed
- Log DNS resolution and connection attempts in check_patch_headers, and probe review.opendev.org in the patch-headers-upstream Zuul job, to diagnose Gerrit connectivity failures (osism/container-image-kolla-ansible#979)

### Fixed
- Retry dropped Gerrit calls in check_patch_headers with backoff, so a single stalled connection no longer fails the patch-headers-upstream job (osism/container-image-kolla-ansible#976)
- Render octavia bind_ip only for the health manager service, fixing a config failure when octavia-api runs on a host without the o-hm0 interface (osism/container-image-kolla-ansible#982)
- Write the installed ansible-core version to the motd after kolla-ansible's own requirements are installed, instead of before (osism/container-image-kolla-ansible#983)
- Backport mariadb healthcheck start_period 120s to 2026.1, 2025.2 and 2025.1, fixing a race where joining nodes are reported unhealthy before the monitor user exists (osism/container-image-kolla-ansible#984)

### Removed
- Unused PYTHON_VERSION build argument, since no Zuul job sets it (osism/container-image-kolla-ansible#978)

### Dependencies
- yq 4.4.0 → 4.4.5 (osism/container-image-kolla-ansible#980)

## [v0.20261011.0] - 2026-10-11

### Changed
- Install pinned Ansible collections without resolving the dependency graph against Galaxy, cutting build time (osism/container-image-kolla-ansible#970)

### Fixed
- Install python3-packaging so the pip module's dependency check succeeds on the debian-trixie nodeset (osism/container-image-kolla-ansible#973)
- Carry a patch to stop nova-scheduler from sleeping on shutdown, avoiding scheduler queue outages during reconfiguration (osism/container-image-kolla-ansible#974)
- Carry a patch to render the RabbitMQ prefetch count even when stream fanout is disabled, so unlimited prefetch no longer overloads a single consumer (osism/container-image-kolla-ansible#972)
- Render kolla_httpd_version, kolla_hacluster_version, kolla_hacluster_corosync_version, kolla_ovsdpdk_version, kolla_prometheus_openstack_network_exporter_version and kolla_prometheus_valkey_exporter_version from the SBOM, fixing requests for non-existent image tags (osism/container-image-kolla-ansible#975)

## [v0.20261008.0] - 2026-10-08

### Added
- Document Upstream-Status header convention for carried patches and add a checker script to validate, report on, and verify them against Gerrit (osism/container-image-kolla-ansible#956)
- Add CI jobs to validate carried patch headers and verify Upstream-Status claims against Gerrit on a daily schedule (osism/container-image-kolla-ansible#956)

### Changed
- Annotate carried and backport patches with Upstream-Status, Bug, and Related headers, classifying each as Submitted, Pending, or Inappropriate, and recording review and merge dates for merged-upstream backports (osism/container-image-kolla-ansible#956)

### Fixed
- Rotate HAProxy logs by renaming instead of copytruncate to prevent disk space exhaustion when logs grow large before rotation (osism/container-image-kolla-ansible#969)

### Dependencies
- cryptography 50.0.1 → 50.0.2 (osism/container-image-kolla-ansible#968)

## [v0.20261001.0] - 2026-10-01

### Added
- Add 2026.1 build pipeline, playbooks and patches, and mark mariadb, nova and rabbitmq as unsupported roles for the split site processing (osism/container-image-kolla-ansible#942)
- Label built images with the resolved commits of kolla-ansible, release, ansible-playbooks, generics and kolla-operations sources (osism/container-image-kolla-ansible#949)
- Fail early with a clear error when no Ansible Vault password file is available instead of continuing with a missing file (osism/container-image-kolla-ansible#957)
- Add a playbook reporting which host receives "osism apply mariadb-backup" archives (osism/container-image-kolla-ansible#965)

### Changed
- Drop the letsencrypt 2026.1 patch guarding the ACME route on a bool, now merged upstream (osism/container-image-kolla-ansible#959)

### Fixed
- Wait-for-keystone and wait-for-nova: bound the port wait with a 900s timeout instead of an effective 5+ hour retry loop (osism/container-image-kolla-ansible#943)
- Glance: set python_interpreter for uwsgi on 2026.1 to fix image conversion getting stuck in queued state (osism/container-image-kolla-ansible#948)
- Derive enable_* group_by items from each play's hosts selector instead of the role name, fixing undefined variable failures for cron, ovn-controller, ovn-db, prometheus-node-exporters and other roles (osism/container-image-kolla-ansible#946)
- Restore the Horizon cache backend configuration on 2026.1, fixing HTTP 500 errors caused by an unreachable default memcached host (osism/container-image-kolla-ansible#950)
- Set a valid default for gather_subset in the kolla-facts playbook (osism/container-image-kolla-ansible#945)
- Gather facts before applying the common role in kolla-common to avoid empty fact caches across mixed ansible-core versions (osism/container-image-kolla-ansible#945)
- Deploy the logs, kolla_toolbox, cron and fluentd roles that replaced the common role on 2026.1, fixing missing containers and MariaDB WSREP sync failures (osism/container-image-kolla-ansible#947)
- Pass the cloud parameter to the octavia loadbalancer subnet update task on 2026.1, fixing a missing auth_url error (osism/container-image-kolla-ansible#951)
- Restore the underscored mariadb-backup/mariadb-recovery playbook names on 2026.1 (osism/container-image-kolla-ansible#952)
- Restore Python deprecation warning suppression for uWSGI-based services on 2026.1 (osism/container-image-kolla-ansible#954)
- Guard the Let's Encrypt ACME challenge route with a boolean check on 2026.1, fixing certificate acquisition failures (osism/container-image-kolla-ansible#953)
- Prevent container facts lookups from failing when an unrelated container is removed mid-walk and ensure the real module error is reported on failure (osism/container-image-kolla-ansible#960)
- Stop nova-cell from overwriting a registered compute's identity with an invented compute_id by matching hypervisors by address instead of name (osism/container-image-kolla-ansible#963, osism/container-image-kolla-ansible#964)

### Removed
- Drop the redundant Skyline TLS backport patch on 2025.1 now that the fix has landed upstream (osism/container-image-kolla-ansible#955)
- Retire kolla-operations plumbing from 2025.1 onward, since the patch it depends on no longer applies (osism/container-image-kolla-ansible#961)

### Dependencies
- cryptography 50.0.0 → 50.0.1 (osism/container-image-kolla-ansible#944)
- yq 4.1.2 → 4.4.0 (osism/container-image-kolla-ansible#962, osism/container-image-kolla-ansible#966)

## [v0.20260814.0] - 2026-08-14

### Added
- Add kolla-purge-rabbitmq.yml playbook to fully remove the RabbitMQ service, including its container, data volume, host config and HAProxy frontend (osism/container-image-kolla-ansible#916)
- Keystone patch to allow multiple OIDCXForwardedHeaders options (osism/container-image-kolla-ansible#934)

### Changed
- Select valkey over redis in CI tests for OpenStack 2025.2 and newer, matching the upstream kolla-ansible switch (osism/container-image-kolla-ansible#925)

### Fixed
- Fix project-board automation for fork PRs by switching to pull_request_target and scoping the shared secret (osism/container-image-kolla-ansible#922)
- Add missing kolla_valkey_version entry to versions.yml.j2 so a versions.valkey override is no longer silently ignored (osism/container-image-kolla-ansible#921)
- Pin CycloneDX spec version to 1.6 for syft SBOM generation to fix DependencyTrack upload rejections (osism/container-image-kolla-ansible#923)
- Pin missing blazar and masakari image versions in versions.yml.j2 (osism/container-image-kolla-ansible#924)
- Pass container_engine to kolla_toolbox in kolla-rgw-endpoint.yml to fix a missing required argument error (osism/container-image-kolla-ansible#931)
- Bound ironic IPA image downloads with a 120 second timeout to prevent multi-hour stalls on slow transfers (osism/container-image-kolla-ansible#926)

### Removed
- Drop dead chrony, monasca, zookeeper and zun version pins from versions.yml.j2 (osism/container-image-kolla-ansible#924)
- Drop dead external Ceph keyring variables from the 2025.1 and 2025.2 overlays (osism/container-image-kolla-ansible#928)
- Drop next-generation kolla-mariadb-ng, kolla-rabbitmq-ng and kolla-loadbalancer-ng playbooks to avoid confusion with the regular plays (osism/container-image-kolla-ansible#929)

### Dependencies
- ghcr.io/astral-sh/uv 0.11.21 → 0.11.22 (osism/container-image-kolla-ansible#917)
- requests 2.32.5 → 2.34.2 (osism/container-image-kolla-ansible#882, osism/container-image-kolla-ansible#919)
- cryptography 46.0.7 → 48.0.1 (osism/container-image-kolla-ansible#918)
- yq 3.4.3 → 4.1.2 (osism/container-image-kolla-ansible#927)

## [v0.20260615.0] - 2026-06-15

### Added
- Automatically add opened issues and pull requests to project boards (osism/container-image-kolla-ansible#895)
- Add glance NVMe and NQN support patch for 2025.2 (osism/container-image-kolla-ansible#897)

### Changed
- Rename repository reference from cfg-generics to generics (osism/container-image-kolla-ansible#891)
- Apply patches in a deterministic, sorted order to ensure predictable dependency handling (osism/container-image-kolla-ansible#901)
- Increase Zuul push job timeout to 2700s to prevent spurious timeouts during collection dependency resolution (osism/container-image-kolla-ansible#904)
- Drop patches that already merged upstream and rebase the remaining patches so they keep applying cleanly (osism/container-image-kolla-ansible#902)
- Remove stale NOTES.md from patches/2025.2 now that the patch it documented was dropped (osism/container-image-kolla-ansible#903)
- Drop Python library pins already covered by python-osism's install_requires, and remove the unused asn1crypto pin (osism/container-image-kolla-ansible#906)
- Drop redundant paramiko and PyMySQL pins from requirements.txt.j2, now tracked solely via python-osism (osism/container-image-kolla-ansible#913)

### Fixed
- Correct authkey file path for corosync/pacemaker patch in 2025.1 and 2025.2 (osism/container-image-kolla-ansible#886)
- Re-enable opensearch shard allocation after upgrade to prevent cluster staying yellow (osism/container-image-kolla-ansible#890)
- Fix overly restrictive permissions on the ca-certificates directory via backported patch (osism/container-image-kolla-ansible#897)
- Use the 2024.2-eol tag when cloning kolla-ansible since the stable/2024.2 branch no longer exists upstream (osism/container-image-kolla-ansible#909)
- Designate: reject empty TSIG secrets by default (LP#1933760) (osism/container-image-kolla-ansible#1933760, osism/container-image-kolla-ansible#907)
- Horizon healthcheck now follows the login redirect so a broken offline-compressed manifest is detected instead of silently serving HTTP 500 (osism/container-image-kolla-ansible#911)

### Dependencies
- requests 2.32.5 → 2.34.2 (osism/container-image-kolla-ansible#880, osism/container-image-kolla-ansible#887)
- cryptography 46.0.5 → 46.0.7 (osism/container-image-kolla-ansible#881)
- pymysql 1.1.2 → 1.1.3 (osism/container-image-kolla-ansible#893)
- ghcr.io/astral-sh/uv 0.10.10 → 0.11.21 (osism/container-image-kolla-ansible#876, osism/container-image-kolla-ansible#888, osism/container-image-kolla-ansible#896, osism/container-image-kolla-ansible#898, osism/container-image-kolla-ansible#910, osism/container-image-kolla-ansible#912, osism/container-image-kolla-ansible#914)

## [v0.20260328.0] - 2026-03-28

### Added
- Enable openvswitch_db and openvswitch_vswitchd services on octavia-health-manager nodes for 2024.2 and 2025.1 (osism/container-image-kolla-ansible#879)
- Add support for building OpenStack 2025.2 images (osism/container-image-kolla-ansible#871)

### Dependencies
- ansible-pylibssh 1.3.0 → 1.4.0 (osism/container-image-kolla-ansible#873)

## [v0.20260319.0] - 2026-03-19

### Added
- Option to deploy a wrapper script for qemu (osism/container-image-kolla-ansible#864)
- Pre-start wait loop for octavia interface in systemd unit (osism/container-image-kolla-ansible#865)
- NVMe hostid support for cinder-volume, nova-compute, and glance (osism/container-image-kolla-ansible#863)

### Changed
- Use fast inventory directory when available, skipping inventory assembly (osism/container-image-kolla-ansible#872)

### Removed
- Defaults repository from container build (osism/container-image-kolla-ansible#875)

### Fixed
- Syntax errors and missing notify handlers in glance hostnqn/hostid patches (osism/container-image-kolla-ansible#877)

### Dependencies
- ghcr.io/astral-sh/uv 0.9.27 → 0.10.10 (osism/container-image-kolla-ansible#862, osism/container-image-kolla-ansible#866, osism/container-image-kolla-ansible#868, osism/container-image-kolla-ansible#869, osism/container-image-kolla-ansible#870)
- cryptography 46.0.4 → 46.0.5 (osism/container-image-kolla-ansible#867)

## [v0.20260129.0] - 2026-01-29

### Added
- Mitogen v0.3.39 Ansible plugin (osism/container-image-kolla-ansible#861)

## [v0.20260128.0] - 2026-01-28

### Dependencies
- ghcr.io/astral-sh/uv 0.9.16 → 0.9.27 (osism/container-image-kolla-ansible#854, osism/container-image-kolla-ansible#856, osism/container-image-kolla-ansible#858, osism/container-image-kolla-ansible#859)
- ruamel.yaml 0.18.16 → 0.19.1 (osism/container-image-kolla-ansible#855, osism/container-image-kolla-ansible#857)
- cryptography 46.0.3 → 46.0.4 (osism/container-image-kolla-ansible#860)

## [v0.20251208.0] - 2025-12-08

### Changed
- Remove useless RabbitMQ parameters and disable stream fanout for 2025.1 overlay (osism/container-image-kolla-ansible#852)
- Update SBOM namespace to include OpenStack version in registry path (osism/container-image-kolla-ansible#853)

### Dependencies
- ghcr.io/astral-sh/uv 0.9.13 → 0.9.16 (osism/container-image-kolla-ansible#851)

## [v0.20251130.0] - 2025-11-30

### Added
- Backport patch for letsencrypt to not hardcode the webserver port (2024.2/2025.1) (osism/container-image-kolla-ansible#831)
- Magnum kubeconfig patch for 2025.1 to allow configurable kubeconfig path (osism/container-image-kolla-ansible#837)
- Glance NVMe backend patch for 2024.2 and 2025.1 (osism/container-image-kolla-ansible#847)
- RabbitMQ cluster formation tuning patch for 2025.1 (osism/container-image-kolla-ansible#846)
- RabbitMQ hosts lookup patch for 2025.1 (osism/container-image-kolla-ansible#845)
- Watcher and letsencrypt version variables (osism/container-image-kolla-ansible#850)

### Changed
- Hardcode the kolla_ansible_version parameter instead of using Jinja2 template expression (osism/container-image-kolla-ansible#828)
- Disable 2024.1 build in Zuul CI (osism/container-image-kolla-ansible#834)
- Enable watcher role (osism/container-image-kolla-ansible#843)
- Set additional RabbitMQ parameters for 2025.1 (om_enable_queue_manager, om_enable_rabbitmq_quorum_queues, om_enable_rabbitmq_transient_quorum_queue) (osism/container-image-kolla-ansible#840)
- Remove mitogen plugin (osism/container-image-kolla-ansible#849)

### Fixed
- Fix /ansible directory permissions caused by Docker 29.0.0 changing WORKDIR ownership (osism/container-image-kolla-ansible#839)
- Fix horizon-always-configure-cache-backend.patch (osism/container-image-kolla-ansible#841)
- Fix horizon-always-configure-cache-backend.patch (part 2) (osism/container-image-kolla-ansible#842)
- Fix RabbitMQ deployment by adding 'upgrade' to post-deploy action conditions for 2025.1 (osism/container-image-kolla-ansible#845)

### Dependencies
- cryptography 46.0.1 → 46.0.3 (osism/container-image-kolla-ansible#827, osism/container-image-kolla-ansible#836)
- paramiko 3.5.1 → 4.0.0 (osism/container-image-kolla-ansible#795)
- ghcr.io/astral-sh/uv 0.8.22 → 0.9.13 (osism/container-image-kolla-ansible#829, osism/container-image-kolla-ansible#830, osism/container-image-kolla-ansible#835, osism/container-image-kolla-ansible#844)
- ansible-pylibssh 1.2.2 → 1.3.0 (osism/container-image-kolla-ansible#832)
- idna 3.10 → 3.11 (osism/container-image-kolla-ansible#833)
- ruamel.yaml 0.18.15 → 0.18.16 (osism/container-image-kolla-ansible#838)

## [v0.20250928.0] - 2025-09-28

### Added
- OpenStack 2025.1 build support with CI/CD jobs, playbooks, scripts, overlays, and patches (osism/container-image-kolla-ansible#808)

### Changed
- Sync rabbitmq plays for 2025.1, remove outward-rabbitmq support and add max_fail_percentage (osism/container-image-kolla-ansible#821)
- Add max_fail_percentage to additional rabbitmq plays for 2025.1 (osism/container-image-kolla-ansible#822)
- Keep old ovn_sb_connection parameter for 2024.1 and 2024.2 (osism/container-image-kolla-ansible#823)
- Enable om_enable_rabbitmq_stream_fanout for 2025.1 (osism/container-image-kolla-ansible#824)
- Keep old glance_backend_swift parameter for 2024.1 and 2024.2 (osism/container-image-kolla-ansible#825)
- Keep swift parameters for 2024.1 and 2024.2 required by prometheus role (osism/container-image-kolla-ansible#826)

### Fixed
- Enable and fix `use-share-directory-for-authkey-files` patch for 2025.1 (osism/container-image-kolla-ansible#809)
- Enable and fix `disable-python-deprecation-warnings-wsgi` patch for 2025.1, adding missing services (cloudkitty, ironic-prometheus-exporter) (osism/container-image-kolla-ansible#810)
- Enable and fix `add-graceful-shutdown-to-ovn-controller-unit` patch for 2025.1 (osism/container-image-kolla-ansible#811)
- Enable and fix hosts-kolla-loadbalancer patch for 2025.1 (osism/container-image-kolla-ansible#812)
- Backport fix for blackbox exporter target regex to 2024.1 and 2024.2 (osism/container-image-kolla-ansible#815)
- Pin bcrypt to <5.0.0 to work around password_hash filter bug with bcrypt 5.0.0 (osism/container-image-kolla-ansible#818)

### Dependencies
- ghcr.io/astral-sh/uv 0.8.19 → 0.8.22 (osism/container-image-kolla-ansible#816)
- pyyaml 6.0.2 → 6.0.3 (osism/container-image-kolla-ansible#817)

## [v0.20250920.0] - 2025-09-20

### Added
- Dynamic SBOM version detection for non-latest builds, with fallback to existing version derivation method (osism/container-image-kolla-ansible#806)

### Dependencies
- cryptography 45.0.7 → 46.0.1 (osism/container-image-kolla-ansible#804)
- ghcr.io/astral-sh/uv 0.8.17 → 0.8.19 (osism/container-image-kolla-ansible#805)

## [v0.20250916.0] - 2025-09-16

### Added
- Container image signing with cosign in Zuul CI pipeline (osism/container-image-kolla-ansible#793)

### Removed
- Neutron OVN VPNaaS backport patch (backport-924575.patch) for 2024.2, pending upstream merge (osism/container-image-kolla-ansible#800)

### Dependencies
- cryptography 45.0.5 → 45.0.7 (osism/container-image-kolla-ansible#796, osism/container-image-kolla-ansible#802)
- ghcr.io/astral-sh/uv 0.7.20 → 0.8.17 (osism/container-image-kolla-ansible#794, osism/container-image-kolla-ansible#801, osism/container-image-kolla-ansible#803)
- pymysql 1.1.1 → 1.1.2 (osism/container-image-kolla-ansible#799)
- requests 2.32.4 → 2.32.5 (osism/container-image-kolla-ansible#797)
- ruamel.yaml 0.18.14 → 0.18.15 (osism/container-image-kolla-ansible#798)

## [v0.20250711.0] - 2025-07-11

### Dependencies
- ghcr.io/astral-sh/uv 0.7.19 → 0.7.20 (osism/container-image-kolla-ansible#792)

## [v0.20250704.0] - 2025-07-04

### Fixed
- Skyline TLS errors when upstream endpoint uses HTTPS by adding TLSv1.2 and TLSv1.3 support via backport patch (osism/container-image-kolla-ansible#790)

### Dependencies
- ghcr.io/astral-sh/uv 0.7.8 → 0.7.19 (osism/container-image-kolla-ansible#774, osism/container-image-kolla-ansible#780, osism/container-image-kolla-ansible#781, osism/container-image-kolla-ansible#782, osism/container-image-kolla-ansible#787, osism/container-image-kolla-ansible#788, osism/container-image-kolla-ansible#789)
- cryptography 45.0.3 → 45.0.5 (osism/container-image-kolla-ansible#785, osism/container-image-kolla-ansible#791)
- requests 2.32.3 → 2.32.4 (osism/container-image-kolla-ansible#784, osism/container-image-kolla-ansible#786)
- ruamel.yaml 0.18.11 → 0.18.14 (osism/container-image-kolla-ansible#773, osism/container-image-kolla-ansible#783)

## [v0.20250530.0] - 2025-05-30

### Added
- Initial public release of the kolla-ansible container image with support for OpenStack Queens, Rocky, and Stein releases
- Support for building from the master (latest) branch, including playbooks, run script, and build/push handling (osism/container-image-kolla-ansible#5)
- Configurable RabbitMQ cluster version for Rocky (osism/container-image-kolla-ansible#8)
- Serial execution for HAProxy in site.yml for Rocky (osism/container-image-kolla-ansible#9)
- OpenStack Train release support with patches and playbooks (osism/container-image-kolla-ansible#12)
- Required patches for master branch (osism/container-image-kolla-ansible#14)
- Group hosts based on configuration in split-kolla-ansible-site script (osism/container-image-kolla-ansible#16)
- Filter plugins support in container image (osism/container-image-kolla-ansible#24)
- kolla-ansible package installation via pip (osism/container-image-kolla-ansible#25)
- Deployment tests for common, elasticsearch, etcd, glance, haproxy, heat, horizon, keystone, mariadb, memcached, openvswitch, rabbitmq, and redis (osism/container-image-kolla-ansible#28)
- Neutron deployment test and missing heat test (osism/container-image-kolla-ansible#29)
- Cinder deployment test with LVM backend (osism/container-image-kolla-ansible#34)
- Python 3 alternative in container image Dockerfile (osism/container-image-kolla-ansible#28)
- Patches to remove ceph-mon from cinder role host groups for rocky, stein, and train (osism/container-image-kolla-ansible#34)
- Testbed playbook for integrated deployment testing (osism/container-image-kolla-ansible#49)
- New kolla action `refresh` for config updates with container restarts (osism/container-image-kolla-ansible#58)
- Nova playbook group-hosts-based-on-configuration patch for master and train (osism/container-image-kolla-ansible#43)
- Backport-667801 patch for custom neutron dnsmasq configuration on Rocky and Stein (osism/container-image-kolla-ansible#45)
- Disable-kibana-post-config patch for ES 6.x compatibility (osism/container-image-kolla-ansible#51)
- Backport-569131 patch for nova migration interface support on Rocky (osism/container-image-kolla-ansible#55)
- Deployment tests for magnum, barbican, placement, and nova (osism/container-image-kolla-ansible#37, osism/container-image-kolla-ansible#38, osism/container-image-kolla-ansible#41, osism/container-image-kolla-ansible#32)
- Neutron FWaaS and VPNaaS test deployment (osism/container-image-kolla-ansible#39)
- OCI image labels for documentation, license, source, and vendor (osism/container-image-kolla-ansible#48)
- openssh-client package to container image (osism/container-image-kolla-ansible#53)
- QEMU process termination before purge to avoid stale processes (osism/container-image-kolla-ansible#52)
- Kolla testbed telemetry playbook (osism/container-image-kolla-ansible#60)
- OVN groups to the test inventory (osism/container-image-kolla-ansible#68)
- Backport of rabbitmq server additional erl args for rocky/stein (osism/container-image-kolla-ansible#71)
- HAProxy services.d directory to prevent missing overlay warning (osism/container-image-kolla-ansible#76)
- Ussuri OpenStack release support (osism/container-image-kolla-ansible#83)
- GitHub workflows for PR labeling and master repository sync (osism/container-image-kolla-ansible#87)
- Patch to prevent certificate role from copying certificates for rocky/stein/train (osism/container-image-kolla-ansible#92)
- Common host groups to the test inventory (osism/container-image-kolla-ansible#95)
- Trivy vulnerability scanner integration in CI (osism/container-image-kolla-ansible#98)
- NETBOX_TOKEN environment variable support via Docker secrets (osism/container-image-kolla-ansible#99)
- Netbox inventory file (99-netbox.yml) with automatic removal when no token is present (osism/container-image-kolla-ansible#100)
- Netbox Ansible collection installation (osism/container-image-kolla-ansible#102)
- Ceph inventory files to the container image (osism/container-image-kolla-ansible#104)
- Backport patches for Prometheus server toggle (backport-714180) for stein and train (osism/container-image-kolla-ansible#105)
- OVN deployment support in testbed when neutron_plugin_agent is set to ovn (osism/container-image-kolla-ansible#113)
- `kolla_image_version` variable for simplified image tagging
- GitHub Actions workflows for Docker and YAML syntax checking
- GitHub Actions CI workflow for building docker images
- Victoria OpenStack release support
- ansible.netcommon Ansible collection (osism/container-image-kolla-ansible#115)
- Playbook to write bifrost keypair (osism/container-image-kolla-ansible#120)
- Playbook to change MariaDB row format to DYNAMIC (osism/container-image-kolla-ansible#126)
- Playbook to create Keystone service, user and endpoint for Ceph RGW (osism/container-image-kolla-ansible#134)
- Playbook for nova-cell role on compute hosts (osism/container-image-kolla-ansible#135)
- Symlink for gather-facts.yml (osism/container-image-kolla-ansible#136)
- MariaDB monitoring user patch for victoria and master (osism/container-image-kolla-ansible#132)
- Missing defaults for ansible_become, haproxy timeouts, and TLS settings (osism/container-image-kolla-ansible#125)
- Ceph keyring defaults for cinder and nova (osism/container-image-kolla-ansible#127)
- octavia_amp_image_tag default (osism/container-image-kolla-ansible#129)
- rabbitmq_monitoring_user default (osism/container-image-kolla-ansible#133)
- pynetbox Python dependency (osism/container-image-kolla-ansible#124)
- kolla-testbed-identity playbook for identity-focused testbed deployments (osism/container-image-kolla-ansible#141)
- Inventory overwrite handling script to allow complete group redefinition via 99-overwrite file (osism/container-image-kolla-ansible#142)
- Inventory merging of numbered inventory files into single hosts file (osism/container-image-kolla-ansible#144)
- Backport patch for OpenID Connect authentication flow support in Keystone (osism/container-image-kolla-ansible#152)
- Fluentd watch timer enabled by default (osism/container-image-kolla-ansible#155)
- Wallaby OpenStack release support (osism/container-image-kolla-ansible#170)
- Interface volume for exposing playbooks to other containers (osism/container-image-kolla-ansible#166)
- Entrypoint script for populating interface directory (osism/container-image-kolla-ansible#167)
- Manual workflow triggering via `workflow_dispatch` (osism/container-image-kolla-ansible#160)
- "Release docker image" GitHub Actions workflow for tag-based releases
- kolla-operations repository to container build
- Openstackclient version to versions template
- Release version handling for non-latest builds
- python-osism installation (osism/container-image-kolla-ansible#197)
- celery and ansible-runner dependencies (osism/container-image-kolla-ansible#198)
- hiredis dependency (osism/container-image-kolla-ansible#200)
- Copy versions.yml to /interface directory (osism/container-image-kolla-ansible#201)
- Wallaby patch for reducing cAdvisor metrics cardinality (osism/container-image-kolla-ansible#202)
- Wallaby patch for fluentd_enable_watch_timer parameter (osism/container-image-kolla-ansible#203)
- Panko service defaults (osism/container-image-kolla-ansible#204)
- Xena release support (osism/container-image-kolla-ansible#206)
- Keystone OpenID Connect federation support via refreshed Victoria backport patch (osism/container-image-kolla-ansible#209)
- Kolla service version variables in versions.yml template for per-service version pinning
- SBOM-based versioning for release container images
- Renovate configuration for automated dependency updates
- pottery Python package as a build dependency
- Backport patch for OVS-DPDK ovs-dpdkctl.sh file location (xena) (osism/container-image-kolla-ansible#246)
- Backport patch for FluentD OpenvSwitch log matching configuration (xena) (osism/container-image-kolla-ansible#247)
- Install ansible-pylibssh for libssh SSH connection type support
- Missing `kolla_keepalived_version` to versions template (osism/container-image-kolla-ansible#256)
- `kolla_ironic_inspector_version` to versions template (osism/container-image-kolla-ansible#257)
- Yoga OpenStack release support (osism/container-image-kolla-ansible#262)
- Ansible-lint checks for attribute order and FQCN usage (osism/container-image-kolla-ansible#260)
- Patches required by yoga release (fluentd watch timer, OVS-DPDK, external ceph cinder, mariadb bootstrap, nova playbook grouping) (osism/container-image-kolla-ansible#264)
- `openstack_previous_release_name` to version rendering (osism/container-image-kolla-ansible#265)
- Copy of `module_utils` directory required since yoga (osism/container-image-kolla-ansible#266)
- SBOM generation to container image build workflow (osism/container-image-kolla-ansible#272)
- `de.osism.release.openstack` label to container image (osism/container-image-kolla-ansible#273)
- Backport of `external_ceph_always_copy_cinder_keyring` parameter for nova-cell (osism/container-image-kolla-ansible#276)
- Build images for master branch in preparation for stable/zed release, using Ubuntu 22.04 as base image (osism/container-image-kolla-ansible#277)
- Re-add mitogen Ansible plugin to container image (osism/container-image-kolla-ansible#280)
- Install osism package from PyPI instead of cloning the git repository (osism/container-image-kolla-ansible#285)
- Loadbalancer ng playbooks for per-service HAProxy configuration (osism/container-image-kolla-ansible#293)
- OpenStack Zed release support
- Backport for `ironic_tftp_cmdline_extras` parameter to Yoga (osism/container-image-kolla-ansible#291)
- Elasticsearch and Kibana compatibility playbooks for Zed
- Configurable datadir volumes for MariaDB and RabbitMQ in Zed via `mariadb_datadir_volume` and `rabbitmq_datadir_volume` (osism/container-image-kolla-ansible#321)
- Purge playbook now removes `/etc/kolla` directory (osism/container-image-kolla-ansible#322)
- Backport patch for oslo-config-validator integration, enabling configuration validation for OpenStack services via `kolla-ansible validate-config` command (osism/container-image-kolla-ansible#323)
- Config validation support via `validate-config` command using oslo-config-validator for OpenStack services (osism/container-image-kolla-ansible#325)
- Playbook listing script that generates `/ansible/playbooks.yml` with available playbooks (osism/container-image-kolla-ansible#331)
- Ansible collections required for ansible-core (osism/container-image-kolla-ansible#335)
- Horizon static Python version patch for Yoga (osism/container-image-kolla-ansible#327)
- Script to apply upstream kolla-ansible changes to the container (osism/container-image-kolla-ansible#337)
- Skyline role via backport for zed (osism/container-image-kolla-ansible#338)
- Skyline version variable in versions template (osism/container-image-kolla-ansible#339)
- OVN playbook for yoga (osism/container-image-kolla-ansible#340)
- Systemd container control patch for zed (backport-816724) (osism/container-image-kolla-ansible#342)
- Custom ironic playbook with agent image download support (osism/container-image-kolla-ansible#316)
- OVN playbook for zed release (osism/container-image-kolla-ansible#348)
- Zuul CI configuration for ansible-lint job (osism/container-image-kolla-ansible#351)
- Deprecation note to zed elasticsearch playbook about switch to Opensearch (osism/container-image-kolla-ansible#352)
- Backport patch (865434) to allow RabbitMQ configuration via `rabbitmq_extra_config` (osism/container-image-kolla-ansible#357)
- Allow environment overwrites in run scripts (osism/container-image-kolla-ansible#358)
- Allow sub environments in run scripts (osism/container-image-kolla-ansible#361)
- Node-specific ceph.conf and keyring support for Nova and Cinder (zed)
- Zed patch for do-not-copy-octavia-certificates (target location is read-only) (osism/container-image-kolla-ansible#374)
- Zed patch for horizon-use-static-python-version to make Zed container images usable on Ubuntu 20.04 (osism/container-image-kolla-ansible#378)
- Zed backport-876648 patch adding `enable_ironic_dnsmasq` parameter (osism/container-image-kolla-ansible#375)
- Zed backport-875777 patch adding `neutron_ovn_availability_zones` parameter (osism/container-image-kolla-ansible#379)
- Zed DCAP role for Intel SGX DCAP services (osism/container-image-kolla-ansible#384)
- Missing `kolla_opensearch_version` to versions template (osism/container-image-kolla-ansible#395)
- Elasticsearch/Kibana overlays for yoga release, including default parameters previously in ansible-defaults repository (osism/container-image-kolla-ansible#404)
- Additional elasticsearch parameters (connection string, osprofiler backend) for yoga overlay (osism/container-image-kolla-ansible#408)
- Missing yoga overlay parameters for opensearch compatibility (osism/container-image-kolla-ansible#416)
- kolla-iscsi playbook (osism/container-image-kolla-ansible#417)
- ansible-vault.py script for Ansible Vault support via OSISM workers with encrypted Redis storage (osism/container-image-kolla-ansible#433)
- Cryptography-based decryption (Fernet) to ansible-vault.py script (osism/container-image-kolla-ansible#439)
- kolla_opensearch_dashboards_version to versions template (osism/container-image-kolla-ansible#440)
- Periodic daily CI jobs for ansible-lint, flake8, hadolint, and yamllint (osism/container-image-kolla-ansible#437)
- json_stats callback plugin for outputting summary stats in JSON format (osism/container-image-kolla-ansible#445)
- Antelope (2023.1) OpenStack release support with playbooks, scripts, patches, and CI jobs (osism/container-image-kolla-ansible#480)
- Backport patch for ceilometer custom pipeline.yaml template module (osism/container-image-kolla-ansible#484)
- Push job to the tag pipeline for releasing images on tag creation (osism/container-image-kolla-ansible#491)
- Improved mariadb and rabbitmq playbooks for OpenStack 2023.1 (osism/container-image-kolla-ansible#494)
- Backport patch for HAProxy single external frontend support from kolla-ansible (osism/container-image-kolla-ansible#497)
- Backport patch for single external HAProxy frontend support to zed release (osism/container-image-kolla-ansible#499)
- Patch to replace `openstack_auth.system_scope` with default value for Zed release (osism/container-image-kolla-ansible#503)
- OVN controller host group to OVN playbooks
- Backport patch to fix Octavia subnet `no_gateway_ip` parameter and add subnet update task (osism/container-image-kolla-ansible#506, osism/container-image-kolla-ansible#507)
- Backport patch to handle custom Ceilometer `event_pipeline.yaml` as template
- kolla-mariadb-ng play that auto-detects running MariaDB and switches deploy to upgrade (osism/container-image-kolla-ansible#510)
- kolla-rabbitmq-ng play that auto-detects running RabbitMQ and switches deploy to upgrade (osism/container-image-kolla-ansible#511)
- Backport patch for Magnum kubeconfig configuration file support (osism/container-image-kolla-ansible#521)
- Patch to fix `osism validate *-config` commands (osism/container-image-kolla-ansible#536)
- `change-osism.sh` script to install a different python-osism version in a running inventory reconciler service (osism/container-image-kolla-ansible#538)
- Support for release-specific overlay files for version-specific configuration (osism/container-image-kolla-ansible#522)
- Asynchronous ARA callback wrapper for significantly faster playbook execution (osism/container-image-kolla-ansible#544)
- `kolla_proxysql_version` to versions template (osism/container-image-kolla-ansible#546)
- `kolla_haproxy_ssh_version` to versions template (osism/container-image-kolla-ansible#547)
- `set -e` to run scripts for proper error handling (osism/container-image-kolla-ansible#549)
- OpenStack 2023.2 (Bobcat) build support (osism/container-image-kolla-ansible#561)
- `containers.podman` Ansible collection, required by OpenStack 2023.2 (osism/container-image-kolla-ansible#563)
- `osism.commons` Ansible collection for still_alive callback plugin
- kolla-url filter plugin for zed and 2023.1 compatibility (osism/container-image-kolla-ansible#562)
- Backport patch for Octavia jobboard feature in 2023.1
- SPDX license identifiers to Python files (osism/container-image-kolla-ansible#558)
- python-black job to Zuul CI (osism/container-image-kolla-ansible#552)
- External Ceph keyring parameter overlays for 2023.2 (osism/container-image-kolla-ansible#567)
- Kolla-loadbalancer-opensearch play (osism/container-image-kolla-ansible#565)
- Play to manage the octavia amphora image with openstack.cloud collection and openstacksdk (osism/container-image-kolla-ansible#569)
- `kolla_ironic_prometheus_exporter_version` parameter required by kolla-ansible 2023.2 (osism/container-image-kolla-ansible#572)
- `kolla_skyline_console_version` parameter (osism/container-image-kolla-ansible#580)
- Play to wait for the keystone service (osism/container-image-kolla-ansible#598)
- Mitogen Ansible plugin v0.3.7 (osism/container-image-kolla-ansible#610)
- 2023.2: backport-894219.patch for octavia subnet update (osism/container-image-kolla-ansible#571)
- 2023.2: backport-913449.patch for missing ironic_database_shard_id parameter (osism/container-image-kolla-ansible#596)
- 2023.2: backport-913468.patch to fix ironic TFTP server address in dnsmasq config (osism/container-image-kolla-ansible#597)
- Ceph keyring parameters to 2023.1 and zed overlays (osism/container-image-kolla-ansible#577)
- Zuul semaphores for push jobs (osism/container-image-kolla-ansible#585)
- Dedicated `kolla-ironic-download-ipa-images` play for downloading Ironic IPA images (osism/container-image-kolla-ansible#613)
- `kolla-loadbalancer-without-service-config` play for managing loadbalancer service without including all service roles (osism/container-image-kolla-ansible#627)
- Blazar play support (osism/container-image-kolla-ansible#631)
- Configuration repository lock checks (global and per-environment) to prevent runs when `.lock` file is present (osism/container-image-kolla-ansible#637, osism/container-image-kolla-ansible#638)
- 2023.2 patch: `hosts-kolla-loadbalancer` parameter to allow configurable inventory group for loadbalancer nodes (osism/container-image-kolla-ansible#630, osism/container-image-kolla-ansible#632)
- 2023.2 patch: allow disabling Horizon loadbalancer backends/frontends via `haproxy_enable_horizon` and `haproxy_enable_horizon_external` parameters (osism/container-image-kolla-ansible#635)
- 2023.2 patch: backport-890056 for ceilometer pipeline.yaml template module fix (osism/container-image-kolla-ansible#620)
- 2023.2 patch: backport-876648 for `enable_ironic_dnsmasq` parameter (osism/container-image-kolla-ansible#621)
- Backport patch for loadbalancer to fail on failed "Wait for backup * to start" handlers (osism/container-image-kolla-ansible#640)
- Masakari play support (osism/container-image-kolla-ansible#643)
- Throttling support for kolla_container handler tasks via `kolla_handler_throttle` (osism/container-image-kolla-ansible#644)
- Patch to ensure isc-dhcp-client package is installed on Ubuntu 24.04 for Octavia (osism/container-image-kolla-ansible#650)
- Manage-loadbalancer play imported from osism/ansible-playbooks (osism/container-image-kolla-ansible#655)
- 2024.1 (Caracal) image build and push support (osism/container-image-kolla-ansible#658)
- Barbican CS_AUTH_KEYS environment variable patch for Utimaco HSM support (osism/container-image-kolla-ansible#657)
- Missing 2024.1 patches: horizon loadbalancer toggle, barbican CS_AUTH_KEYS, config-validate without become, octavia certificate handling, mariadb bootstrap resolveip, nova playbook group hosts, octavia isc-dhcp-client (osism/container-image-kolla-ansible#659)
- Missing 2024.1 backport patches: ironic dnsmasq toggle, ceilometer pipeline template, octavia subnet update, ironic shard_id, ironic tftp address, loadbalancer handler error handling (osism/container-image-kolla-ansible#660)
- Loadbalancer host group customization patch for 2024.1 (osism/container-image-kolla-ansible#661)
- Playbook to remove loadbalancer service configuration files (osism/container-image-kolla-ansible#662)
- Horizon cache backend always-configure patch for 2024.1 (osism/container-image-kolla-ansible#665)
- Skyline external Swift support backport patch for 2024.1 (osism/container-image-kolla-ansible#666)
- Backport patch for neutron-ovn-vpn-agent support enabling VPNaaS in OVN environments (2024.1) (osism/container-image-kolla-ansible#667)
- Backport patch for custom `cron-logrotate-global.conf` support (2023.2/2024.1) (osism/container-image-kolla-ansible#668)
- Disable Python deprecation warnings for WSGI services via `kolla_disable_python_deprecation_warnings` variable (osism/container-image-kolla-ansible#669)
- Generate and push SBOM to Dependency-Track during CI builds (osism/container-image-kolla-ansible#677)
- Hacluster play support by removing it from unsupported roles list (osism/container-image-kolla-ansible#685)
- Backport patch for missing `become` in Manila policy file copy task for 2023.2 and 2024.1 (osism/container-image-kolla-ansible#687)
- Patch to use share directory for hacluster authkey files in 2024.1 (osism/container-image-kolla-ansible#688)
- Backport of service-start role to allow starting all containers of a specific service (osism/container-image-kolla-ansible#698)
- Backport of logrotate config for redis (osism/container-image-kolla-ansible#699)
- Patches for kolla-operations deployment supporting Grafana and Prometheus override paths (osism/container-image-kolla-ansible#624)
- kolla-wait-for-nova play (osism/container-image-kolla-ansible#703)
- OpenStack 2024.2 (Dalmatian) build and support including CI jobs, playbooks, scripts, overlays, and patches (osism/container-image-kolla-ansible#711)
- Graceful shutdown for ovn-controller systemd unit to properly deregister chassis from OVN (osism/container-image-kolla-ansible#727)
- Patch to use public keystone URL for `www_authenticate_uri` across all OpenStack services (osism/container-image-kolla-ansible#721)
- 2024.1: backport-913724.patch to enable mariadb-backup with 2024.1 (osism/container-image-kolla-ansible#741)

### Changed
- Replace static patch files with a Python script to dynamically remove 'common' role dependency from all kolla-ansible roles (osism/container-image-kolla-ansible#3)
- Strip comments from site.yml using safe_load in split-kolla-ansible-site.py instead of static patches (osism/container-image-kolla-ansible#4)
- Split kolla-purge playbook into separate confirmation and purge plays and fix fail task condition (osism/container-image-kolla-ansible#6)
- Switched to org.opencontainers.image labels replacing custom labels (osism/container-image-kolla-ansible#11)
- Travis CI to use deploy provider instead of after_success (osism/container-image-kolla-ansible#15)
- Docker image tagging to push OPENSTACK_VERSION tag (osism/container-image-kolla-ansible#18)
- Default OPENSTACK_VERSION from rocky to master in build and helper scripts (osism/container-image-kolla-ansible#12)
- Image generation script to handle master branch without docker_openstack_version (osism/container-image-kolla-ansible#21)
- Patches to remove ceph-mon from site.yml playbook hosts for glance, cinder, nova, manila, and gnocchi roles across rocky, stein, and train releases (osism/container-image-kolla-ansible#31)
- Default Docker registry from Docker Hub to Quay (osism/container-image-kolla-ansible#47)
- Testbed playbook now usable with all OpenStack releases (osism/container-image-kolla-ansible#59)
- Tags added to testbed playbook for infrastructure and openstack roles (osism/container-image-kolla-ansible#54)
- Run script now warns when a playbook for a service does not exist instead of failing (osism/container-image-kolla-ansible#41)
- Test script now aborts on deployment failures (osism/container-image-kolla-ansible#44)
- Switched to Python 3 for python-openstackclient in tests (osism/container-image-kolla-ansible#56)
- Renamed .placeholder files to .gitkeep (osism/container-image-kolla-ansible#36)
- Cleaned up patch files by removing unnecessary diff headers (osism/container-image-kolla-ansible#33)
- Ignore additional roles in generate-images-file.py (osism/container-image-kolla-ansible#67)
- Documentation URL from docs.osism.io to docs.osism.de (osism/container-image-kolla-ansible#72)
- Travis CI to push tags (osism/container-image-kolla-ansible#74)
- Base image to Ubuntu 20.04 (focal) for master builds (osism/container-image-kolla-ansible#70)
- Clean up mitogen directory by removing tests, docs, and CI files (osism/container-image-kolla-ansible#78)
- Testbed playbook to deploy common role on all nodes instead of only control (osism/container-image-kolla-ansible#80)
- Enable Docker BuildKit for builds (osism/container-image-kolla-ansible#88)
- Set certificates_dir parameter to /share/certificates in defaults (osism/container-image-kolla-ansible#89)
- Inventory path to /ansible/inventory with sync from configuration (osism/container-image-kolla-ansible#97)
- Disabled Prometheus server, alertmanager, and node exporter by default (osism/container-image-kolla-ansible#101, osism/container-image-kolla-ansible#105, osism/container-image-kolla-ansible#109)
- Extended default configuration with Chrony, logging, Redis, Cinder, and various OpenStack service settings (osism/container-image-kolla-ansible#103)
- Ansible Galaxy now installs collections in addition to roles (osism/container-image-kolla-ansible#102)
- Sync group_vars to inventory group_vars directory during container startup (osism/container-image-kolla-ansible#111)
- Switched from Travis CI to GitHub Actions for CI/CD
- Renamed repository from docker-kolla-ansible to docker-image-kolla-ansible (osism/container-image-kolla-ansible#116)
- Switched from `docker build` to `docker buildx build` with `--load` flag (osism/container-image-kolla-ansible#117, osism/container-image-kolla-ansible#118)
- Trigger CI rebuild on changes in scripts directory (osism/container-image-kolla-ansible#119)
- Renamed refresh action to refresh-containers and included config tasks (osism/container-image-kolla-ansible#128, osism/container-image-kolla-ansible#130)
- Upgraded pip during container build (osism/container-image-kolla-ansible#137)
- Moved yamllint configuration to repository root (osism/container-image-kolla-ansible#123)
- Disable build of old stable releases (rocky, stein, train, ussuri) in CI (osism/container-image-kolla-ansible#139)
- Keep generics inventory separately and sync during run (osism/container-image-kolla-ansible#146)
- Disable gnocchi-statsd service by default (osism/container-image-kolla-ansible#150)
- Synchronize `/ansible/inventory` only if the directory is writable (osism/container-image-kolla-ansible#157)
- Only remove `99-netbox.yml` if `/ansible/inventory` is writable (osism/container-image-kolla-ansible#158)
- Use ansible-defaults repository instead of generating images file locally (osism/container-image-kolla-ansible#159)
- Rename Dockerfile to Containerfile with backward-compatible symlink (osism/container-image-kolla-ansible#165)
- Remove sudo package and sudoers configuration from container (osism/container-image-kolla-ansible#168)
- Update vendor label from "Betacloud Solutions GmbH" to "OSISM GmbH" (osism/container-image-kolla-ansible#171)
- Release 1.0.0 preparations: clone defaults, playbooks, and generics from release repository
- Get OpenStack version from release repository for release builds
- Use commit hash as internal Docker tag during builds
- Remove config tasks from the refresh-containers action (osism/container-image-kolla-ansible#162)
- Resolve hadolint warning DL3046 by adding `-l` flag to useradd (osism/container-image-kolla-ansible#169)
- Switch from Docker to buildah for container builds
- Switch from master to main branch references (osism/container-image-kolla-ansible#193)
- Cleanup version handling and rename environment variables in render-versions.py
- Improve Ansible version handling in requirements template
- Restrict CI image push to upstream repository only (osism/container-image-kolla-ansible#199)
- Run branch builds on main branch only (osism/container-image-kolla-ansible#207)
- Reclassified overlays to write files to /interface directory instead of overwriting kolla-ansible repository contents (osism/container-image-kolla-ansible#210)
- Pinned all dependency versions in requirements.txt.j2 (osism/container-image-kolla-ansible#223)
- Switched to `pip install --no-cache-dir` to reduce image size (osism/container-image-kolla-ansible#222)
- Squash container image during build (osism/container-image-kolla-ansible#243)
- Push release images to osism/release/kolla-ansible registry path
- Pinned Jinja2 to <3.1.0 due to Python 3.6 compatibility issue with kolla-ansible
- Use Ansible Fully Qualified Collection Names (FQCNs) in playbooks (osism/container-image-kolla-ansible#245)
- Use Ubuntu 22.04 as base image
- Source versions for defaults/generics/playbooks from openstack.yml instead of base.yml (osism/container-image-kolla-ansible#258)
- Yoga base image switched from Ubuntu 20.04 to Ubuntu 22.04 (osism/container-image-kolla-ansible#274)
- Stop building the master branch of kolla-ansible (osism/container-image-kolla-ansible#268)
- Add warn_list entries for `name[casing]` and `template-instead-of-copy` to ansible-lint configuration (osism/container-image-kolla-ansible#278)
- Sync unsupported roles list with the state in osism/release (osism/container-image-kolla-ansible#284)
- Autoformat Python code with black and fix syntax issues (osism/container-image-kolla-ansible#287)
- Copy loadbalancer ng playbooks into container image (osism/container-image-kolla-ansible#294)
- Remove outdated comment from requirements.txt referencing abandoned review (osism/container-image-kolla-ansible#310)
- Cleanup-host script is now optional in the purge playbook via `destroy_include_cleanup_host` parameter (osism/container-image-kolla-ansible#320)
- Use `kolla_tgtd_version` instead of `kolla_tgtd_tag` (osism/container-image-kolla-ansible#330)
- Use `ansible-core` instead of `ansible` package (osism/container-image-kolla-ansible#334)
- Install `ara` without server extras (osism/container-image-kolla-ansible#333)
- Keep prefix of ceph-rgw play in playbook listing (osism/container-image-kolla-ansible#332)
- Improved "Group hosts based on configuration" to filter services per playbook (osism/container-image-kolla-ansible#343)
- Added squash-merge mode to Zuul configuration (osism/container-image-kolla-ansible#353)
- Add yamllint, flake8, and hadolint checks to Zuul CI (osism/container-image-kolla-ansible#355)
- Add missing mock roles to ansible-lint configuration (osism/container-image-kolla-ansible#359)
- ARA configuration is now set via a static env file with sensible defaults (osism/container-image-kolla-ansible#381)
- Ironic agent files are now downloaded inside the kolla-ansible environment on localhost (osism/container-image-kolla-ansible#392)
- Disabled xena build in CI (osism/container-image-kolla-ansible#385)
- DCAP service is disabled by default (osism/container-image-kolla-ansible#402)
- Use osism version from osism/release repository instead of pinning in requirements.txt (osism/container-image-kolla-ansible#407)
- Use `hosts.yml` as inventory file instead of inventory directory (osism/container-image-kolla-ansible#418)
- Pin ansible.posix collection to version 1.5.2 to avoid race conditions in stable/yoga roles (osism/container-image-kolla-ansible#419)
- Use VERSION environment variable instead of OSISM_VERSION (osism/container-image-kolla-ansible#415)
- Vault password file path is now configurable via VAULT environment variable (osism/container-image-kolla-ansible#433)
- Install ansible instead of ansible-core for version 4.3.0 compatibility (osism/container-image-kolla-ansible#409)
- Disable build of master container image, only build stable images (osism/container-image-kolla-ansible#444)
- Enable ansible-lint rules: var-spacing, parser-error, fqcn-builtins (osism/container-image-kolla-ansible#421, osism/container-image-kolla-ansible#422, osism/container-image-kolla-ansible#423)
- Switch base image from Ubuntu to python:3.11-slim (osism/container-image-kolla-ansible#447)
- Install procps package required by docker compose health check (osism/container-image-kolla-ansible#449)
- Refactor ansible-lint rules and rework noqa usage (osism/container-image-kolla-ansible#450)
- Improve facts handling with custom filters, custom subsets, and disabled fact variable injection (osism/container-image-kolla-ansible#453)
- Revert pinning of ansible.posix version to 1.5.2, allowing latest version (osism/container-image-kolla-ansible#455)
- Move json_stats.py callback plugin to proper callback directory for zed (osism/container-image-kolla-ansible#456)
- Make mitogen strategy plugin available in zed run script (osism/container-image-kolla-ansible#457)
- Improve "Group hosts based on configuration" task to use specific host groups instead of `all` (osism/container-image-kolla-ansible#460, osism/container-image-kolla-ansible#461)
- Refactor Hadolint rules and fix related code issues (osism/container-image-kolla-ansible#458)
- Migrate CI/CD jobs from GitHub Actions to Zuul (osism/container-image-kolla-ansible#463, osism/container-image-kolla-ansible#464, osism/container-image-kolla-ansible#465, osism/container-image-kolla-ansible#466, osism/container-image-kolla-ansible#467, osism/container-image-kolla-ansible#468, osism/container-image-kolla-ansible#469, osism/container-image-kolla-ansible#470, osism/container-image-kolla-ansible#471, osism/container-image-kolla-ansible#472, osism/container-image-kolla-ansible#473)
- Use `COPY --link` in Containerfile for better layer caching (osism/container-image-kolla-ansible#463)
- Use multi-stage build in Containerfile (osism/container-image-kolla-ansible#467)
- Refactor Containerfile to use heredocs for better readability (osism/container-image-kolla-ansible#474)
- Switch kolla-ansible repository source from GitHub to opendev.org primary source
- Use `osism/defaults` repository instead of `osism/ansible-defaults` (osism/container-image-kolla-ansible#486)
- Support `/inventory/ansible/ansible.cfg` configuration path (osism/container-image-kolla-ansible#487)
- Enable ansible-lint schema check by removing it from skip list
- Refactor build playbook to use lowercase shell variables and top-level environment block
- Move `no_log` from push script to Docker login task in build playbook
- Unhide magnum service from rendered playbooks (osism/container-image-kolla-ansible#485)
- Improve external-ceph-host-specific patch to use `template` lookup consistently (osism/container-image-kolla-ansible#489)
- Version rendering logic to check SBOM URL HTTP status instead of using IS_RELEASE flag (osism/container-image-kolla-ansible#491)
- Copy version-specific playbooks at the end of the container build to avoid being overwritten (osism/container-image-kolla-ansible#496)
- Autoformat render-python-requirements.py with black (osism/container-image-kolla-ansible#498)
- Sync backport-894182.patch to use `merge_yaml` for ceilometer event_pipeline.yaml processing (osism/container-image-kolla-ansible#509, osism/container-image-kolla-ansible#514)
- Use PyYAML instead of ruamel.yaml in `split-kolla-ansible-site.py` (osism/container-image-kolla-ansible#535)
- Simplify COPY statements in Containerfile using wildcard pattern (osism/container-image-kolla-ansible#529)
- Use Debian Bookworm as base image (osism/container-image-kolla-ansible#556)
- Allow local builds in Zuul build playbook (osism/container-image-kolla-ansible#527)
- Schedule Zuul builds at midnight
- Python version is now configurable via build argument, defaulting to 3.11 (osism/container-image-kolla-ansible#583)
- Use Python 3.12 for 2023.2 release builds (osism/container-image-kolla-ansible#584)
- Unified change.sh script, removing separate change-osism.sh (osism/container-image-kolla-ansible#590)
- Allow use of custom playbooks from the environment directory (osism/container-image-kolla-ansible#599)
- Set proxy environment variables in ironic image download tasks (osism/container-image-kolla-ansible#591)
- Remove pycache directories and pyc files during container build (osism/container-image-kolla-ansible#555)
- Update container image labels to new documentation URLs (osism/container-image-kolla-ansible#592, osism/container-image-kolla-ansible#601, osism/container-image-kolla-ansible#603)
- 2023.2: set `mariadb_backup_database_schema` to `mysql` for MariaBackup privileges (osism/container-image-kolla-ansible#575)
- Zuul: set timeout to 3600 for zed build jobs (osism/container-image-kolla-ansible#586)
- Use Python 3.12 base image by default (osism/container-image-kolla-ansible#623)
- Use `pip` instead of `pip3` in Containerfile (osism/container-image-kolla-ansible#634)
- Correct the certificates play name prefix to `kolla-certificates` (osism/container-image-kolla-ansible#612)
- Remove disabled injection of ansible_* facts (osism/container-image-kolla-ansible#651)
- Use `ENV key=value` syntax in Containerfile (osism/container-image-kolla-ansible#652)
- Fix `FROM ... as` to `FROM ... AS` casing in Containerfile (osism/container-image-kolla-ansible#653)
- Ignore all Python UserWarnings to suppress CryptographyDeprecationWarning warnings (osism/container-image-kolla-ansible#670)
- Ignore all Python warnings instead of only DeprecationWarning in WSGI services patch (osism/container-image-kolla-ansible#683)
- Make default host group configurable via `hosts_kolla_default_group` variable, defaulting to `generic` instead of `all` (osism/container-image-kolla-ansible#693)
- Make mariadb backup/recovery playbooks also available with hyphenated names (osism/container-image-kolla-ansible#694)
- Use Python 3.13 base image instead of 3.12 (osism/container-image-kolla-ansible#697)
- Improved Grafana dashboard deployment to avoid unnecessary container restarts (osism/container-image-kolla-ansible#624)
- Keystone OIDC metadata and attribute mappings are now handled as templates instead of plain copies (2024.1 backport-937094) (osism/container-image-kolla-ansible#708)
- Use SBOM from osism/release repository instead of osism/sbom (osism/container-image-kolla-ansible#712, osism/container-image-kolla-ansible#713)
- Improve hadolint configuration with documentation links and additional DL3003 rule (osism/container-image-kolla-ansible#714)
- Use version numbers instead of release names in CI job definitions (osism/container-image-kolla-ansible#733)
- Use dtrack.osism.tech for dependency tracking (osism/container-image-kolla-ansible#734)
- Only checkout specific tags when not building latest (osism/container-image-kolla-ansible#744)
- Remove 2023.2 CI jobs (osism/container-image-kolla-ansible#1178976)
- Use uv instead of pip for Python package management (osism/container-image-kolla-ansible#749)
- Use new sbom image to get release image versions (osism/container-image-kolla-ansible#751)
- Use Python 3.13 base image by default (osism/container-image-kolla-ansible#758)
- Use github.com instead of opendev.org for kolla-ansible repository cloning (osism/container-image-kolla-ansible#759)
- Use image cache for container builds (osism/container-image-kolla-ansible#762)
- Decouple the image build from the old OSISM X.Y.Z release scheme (osism/container-image-kolla-ansible#772)
- Make release sbom available in the container (osism/container-image-kolla-ansible#778)
- Re-add horizon-always-configure-cache-backend.patch with improved default options including connection pooling (osism/container-image-kolla-ansible#779)
- Refresh Zuul secrets (osism/container-image-kolla-ansible#761)

### Fixed
- Preserved requirements.txt in container image, required by osism/manager image (osism/container-image-kolla-ansible#10)
- HAProxy certificate variable patch for master branch (osism/container-image-kolla-ansible#17)
- Missing $VERSION in docker push command (osism/container-image-kolla-ansible#19)
- placement-api image name mapping for OpenStack >= Stein (osism/container-image-kolla-ansible#20)
- Duplicate keys in generated images-project.yml (osism/container-image-kolla-ansible#22)
- Duplicate nova_tag in images-project.yml for nova-cell role (osism/container-image-kolla-ansible#23, osism/container-image-kolla-ansible#26)
- Copy kolla-nova.yml for train and newer releases, not only master (osism/container-image-kolla-ansible#30)
- External-ceph-glance patch for Rocky, Stein, and Train releases (osism/container-image-kolla-ansible#40)
- MariaDB bootstrap resolveip patch for master/train to account for timezone volume (osism/container-image-kolla-ansible#64)
- MariaDB bootstrap resolveip patch for stein
- Travis CI tag push configuration (osism/container-image-kolla-ansible#75)
- Kuryr-libnetwork image name in generate-images-file.py (osism/container-image-kolla-ansible#77)
- OVN image names in generate-images-file.py (osism/container-image-kolla-ansible#84)
- Neutron OVN metadata agent image mapping (osism/container-image-kolla-ansible#85)
- Elasticsearch and Kibana v6 patches for train (osism/container-image-kolla-ansible#86)
- Cinder remove ceph-mon patch for stein/train (osism/container-image-kolla-ansible#96)
- secrets.sh error when NETBOX_TOKEN file does not exist (osism/container-image-kolla-ansible#110)
- MariaDB bootstrap resolveip patch for master (osism/container-image-kolla-ansible#107)
- MariaDB bootstrap resolveip patch for train and ussuri (osism/container-image-kolla-ansible#112)
- Test inventory configuration (osism/container-image-kolla-ansible#106)
- Check docker syntax workflow to use hadolint-action directly (osism/container-image-kolla-ansible#122)
- Copy kolla-bifrost-keypair.yml in Dockerfile (osism/container-image-kolla-ansible#121)
- ironic-dnsmasq image name mapping in generate-images-file.py (osism/container-image-kolla-ansible#138)
- YAML syntax issues (indentation, truthy values, gather_facts boolean) across playbooks
- Preserve /src directory during container cleanup (osism/container-image-kolla-ansible#143)
- Typo in inventory merge path (osism/container-image-kolla-ansible#145)
- Indentation in handle-inventory-overwrite.py (osism/container-image-kolla-ansible#147)
- :children handling in handle-inventory-overwrite.py (osism/container-image-kolla-ansible#148)
- Gnocchi external ceph integration when gnocchi-statsd is disabled via backport of 782916 (osism/container-image-kolla-ansible#150)
- mariadb-monitoring-user.patch for master (osism/container-image-kolla-ansible#153)
- Monasca logstash image name mapping in image generation script (osism/container-image-kolla-ansible#156)
- Add missing `become: true` to kolla-purge playbook for killing qemu processes (osism/container-image-kolla-ansible#164)
- Docker tags in push script for release vs latest builds
- Missing quotes in versions.yml.j2 template
- mariadb-bootstrap-resolveip-issue patch format
- backport-785309.patch for master branch to align with upstream changes
- Ansible-lint errors in playbooks (osism/container-image-kolla-ansible#269)
- Elasticsearch `/_flush/synced` call using `raw` body format instead of `json` for xena and yoga (osism/container-image-kolla-ansible#271)
- Ansible-lint errors by switching bifrost key tasks from `copy` to `template` module and correcting play name casing (osism/container-image-kolla-ansible#278)
- kolla-purge playbook failing with "Illegal option -o pipefail" in /bin/sh (osism/container-image-kolla-ansible#275)
- Order of OVN deployment in yoga playbook (osism/container-image-kolla-ansible#341)
- Openvswitch handling in "Group hosts based on configuration" (osism/container-image-kolla-ansible#344)
- Compatibility issue in backport-816724.patch with ansible-core >2.12 (osism/container-image-kolla-ansible#346)
- Typo in backport-816724.patch (osism/container-image-kolla-ansible#347)
- Horizon patch not being applied due to filename typo (osism/container-image-kolla-ansible#349)
- Ansible-lint findings in playbooks (osism/container-image-kolla-ansible#364)
- Zed patch for handling of libvirt secrets with host-specific keyrings (osism/container-image-kolla-ansible#372)
- ARA default label corrected from `ceph-ansible` to `kolla-ansible` (osism/container-image-kolla-ansible#382)
- Yoga fluentd-enable-watch-timer-parameter patch (osism/container-image-kolla-ansible#390)
- Yoga backport-868046 and zed backport-871054 patches for ironic defaults (osism/container-image-kolla-ansible#384)
- DCAP role missing `container_engine` parameter in precheck (osism/container-image-kolla-ansible#403)
- Stray newline in yoga elasticsearch overlay es_java_opts value (osism/container-image-kolla-ansible#406)
- backport-865434.patch for zed to match updated upstream rabbitmq defaults (osism/container-image-kolla-ansible#435)
- Rebase backport-865434.patch for yoga after upstream fixes merged (osism/container-image-kolla-ansible#436)
- Decode ansible_vault_password bytes to UTF-8 string in ansible-vault.py (osism/container-image-kolla-ansible#434)
- Ansible-lint pipeline and add var-naming[no-role-prefix] skip rule (osism/container-image-kolla-ansible#437)
- Misplaced `| default` filter in external-ceph-host-specific patch (osism/container-image-kolla-ansible#490)
- Missing default value for `version_openstack` in push task (osism/container-image-kolla-ansible#492)
- List of playbooks generation in /interface by reordering Containerfile steps (osism/container-image-kolla-ansible#500)
- Missing files in Zed backport-823395.patch for HAProxy single external frontend feature (osism/container-image-kolla-ansible#501)
- "Get running qemu processes" task in purge play (osism/container-image-kolla-ansible#512)
- `when` condition in ng rabbitmq/mariadb plays (osism/container-image-kolla-ansible#513)
- yamllint and flake8 issues in playbooks and Python scripts (osism/container-image-kolla-ansible#523)
- Missing `then` statement in entrypoint.sh (osism/container-image-kolla-ansible#524)
- Missing dirname in overlay path in Containerfile (osism/container-image-kolla-ansible#526)
- `osism validate *-config` commands (osism/container-image-kolla-ansible#536)
- Missing DOCUMENTATION import in ara-callback plugin (osism/container-image-kolla-ansible#545)
- kolla-url.patch to include filter plugin registration (osism/container-image-kolla-ansible#568)
- 2023.2: ceph nova keyring to use proper per-user format (osism/container-image-kolla-ansible#570)
- Syntax issue in kolla-loadbalancer-ceph-rgw play (`enable_ceph-rgw` to `enable_ceph_rgw`) (osism/container-image-kolla-ansible#574)
- Ironic IPA download path to use `ironic/` subdirectory (osism/container-image-kolla-ansible#614)
- Wrong path in kolla-container-throttle.py (osism/container-image-kolla-ansible#645)
- Barbican `barbican_cs_auth_keys.patch` missing environment parameter in check-containers task (osism/container-image-kolla-ansible#676)
- Barbican `barbican_cs_auth_keys.patch` missing environment parameter in service handlers (osism/container-image-kolla-ansible#681)
- SBOM version handling when using `latest` tag (osism/container-image-kolla-ansible#678)
- SBOM registry prefix for repository in scan command (osism/container-image-kolla-ansible#679)
- Pin MarkupSafe < 3.0.0 to prevent template rendering errors (osism/container-image-kolla-ansible#695)
- Redundant extra config files in Grafana role now properly excluded (osism/container-image-kolla-ansible#624)
- Wrong path to the inventory directory in run.sh scripts (osism/container-image-kolla-ansible#716)
- change.sh to properly fetch and checkout the specified reference for kolla-ansible (osism/container-image-kolla-ansible#726)
- kolla-operations patches for 2023.2 and 2024.1, add patch for 2024.2 (osism/container-image-kolla-ansible#731)
- Rebase backport-924575 patches for neutron-ovn-vpn-agent on 2024.1 and 2024.2 (osism/container-image-kolla-ansible#747)
- Retry IPA image downloads up to 3 times on failure (osism/container-image-kolla-ansible#757)
- OpenStack version quoting in build play (osism/container-image-kolla-ansible#775)
- Versions in build play for new release scheme (osism/container-image-kolla-ansible#776)
- Versions in build play for push job (osism/container-image-kolla-ansible#777)

### Removed
- Static patch files for removing common role dependency (queens, rocky, stein) (osism/container-image-kolla-ansible#3)
- Static patch files for removing comments from site.yml (queens, rocky, stein) (osism/container-image-kolla-ansible#4)
- Obsolete keystone-use-python3.patch for master branch (osism/container-image-kolla-ansible#7)
- Queens build from Travis CI matrix (osism/container-image-kolla-ansible#27)
- Deprecated opendaylight role support (osism/container-image-kolla-ansible#13)
- Obsolete keystone-use-python3 patch for Train (osism/container-image-kolla-ansible#46)
- Rocky rabbitmq-cluster-version patch, replaced by upstream fix (osism/container-image-kolla-ansible#61)
- Master elasticsearch-6 patch, no longer required (osism/container-image-kolla-ansible#65)
- Master haproxy-certificate-variable patch, certificates now provided via files (osism/container-image-kolla-ansible#66)
- License note from README (osism/container-image-kolla-ansible#73)
- AWX playbooks and related code (osism/container-image-kolla-ansible#79, osism/container-image-kolla-ansible#82)
- Kibana post-config patch for master/train/stein, replaced by upstream fixes (osism/container-image-kolla-ansible#81, osism/container-image-kolla-ansible#91)
- Elasticsearch custom config patch for stein/train, replaced by upstream backport (osism/container-image-kolla-ansible#90)
- Trivy vulnerability scanner from CI due to API rate limiting (osism/container-image-kolla-ansible#114)
- Sync with master repository GitHub Actions workflow
- Author information section from README
- Travis CI integration and related files (.travis.yml, scripts/travis.sh, scripts/lint.sh)
- Mitogen Ansible plugin (osism/container-image-kolla-ansible#131)
- Docker build `--squash` and `--no-cache` flags
- PR Labeler GitHub workflow (osism/container-image-kolla-ansible#161)
- kolla-testbed-telemetry.yml playbook (osism/container-image-kolla-ansible#172)
- generate-images-file.py script, replaced by ansible-defaults repository (osism/container-image-kolla-ansible#159)
- repository_version from versions template
- defaults.yml file with hardcoded Kolla defaults
- Netbox inventory plugin handling (osism/container-image-kolla-ansible#194)
- Backport-812284 patch after upstream inclusion (osism/container-image-kolla-ansible#195)
- Victoria OpenStack version from CI build matrix (osism/container-image-kolla-ansible#229)
- Build of wallaby container image (osism/container-image-kolla-ansible#281)
- defaults-panko.yml as Panko no longer exists as an OpenStack service (osism/container-image-kolla-ansible#286)
- proxmoxer package from requirements (osism/container-image-kolla-ansible#312)
- Release-specific playbooks, scripts, and patches for OpenStack releases before Xena (Queens, Rocky, Stein, Train, Ussuri, Victoria, Wallaby) (osism/container-image-kolla-ansible#324)
- vim-tiny from container image (osism/container-image-kolla-ansible#317)
- Unused Python requirements: ansible-runner, celery[redis], hiredis, pynetbox (osism/container-image-kolla-ansible#329)
- GitHub Actions workflow for ansible-lint check (osism/container-image-kolla-ansible#351)
- `swift_admin_endpoint` from RGW endpoint configuration (osism/container-image-kolla-ansible#365)
- Custom ansible-lint rule directory (osism/container-image-kolla-ansible#367)
- Xena release files including defaults, playbooks, scripts, overlays, and patches (osism/container-image-kolla-ansible#443)
- Old defaults files for rocky, stein, train, ussuri, victoria, and wallaby releases (osism/container-image-kolla-ansible#448)
- redis from requirements as it is a dependency of osism (osism/container-image-kolla-ansible#446)
- Old overlay files for victoria and wallaby
- DCAP role patch for zed, moved to osism.services
- Yoga build from CI pipeline (osism/container-image-kolla-ansible#493)
- `IS_RELEASE` build argument from Containerfile and build playbook (osism/container-image-kolla-ansible#491)
- HAProxy single external frontend backport patch (`backport-823395.patch`) due to breaking stable/zed (osism/container-image-kolla-ansible#502)
- Mitogen Ansible plugin and its strategy plugin reference (osism/container-image-kolla-ansible#517, osism/container-image-kolla-ansible#528)
- backport-865434.patch for zed, now merged upstream (osism/container-image-kolla-ansible#541)
- json_stats callback plugin auto-enablement (osism/container-image-kolla-ansible#543)
- Yoga release files including defaults, playbooks, scripts, overlays, and patches (osism/container-image-kolla-ansible#548)
- json_stats Ansible callback plugin, no longer required by python-osism (osism/container-image-kolla-ansible#550)
- ara-wrapper callback plugin (osism/container-image-kolla-ansible#551)
- Old .gitignore file (osism/container-image-kolla-ansible#594)
- 2023.2: backport-913410.patch, upstream fix merged (osism/container-image-kolla-ansible#600)
- 2023.2: keystone-add-service-role.patch, upstream fix merged (osism/container-image-kolla-ansible#602)
- All Zed OpenStack release CI jobs and semaphores (osism/container-image-kolla-ansible#611)
- Release notes from repository, now managed centrally in osism/release and osism/osism.github.io (osism/container-image-kolla-ansible#633)
- Master branch files no longer needed since only stable branches are built (osism/container-image-kolla-ansible#639)
- Obsolete loadbalancer playbooks for cyborg, elasticsearch, freezer, influxdb, kibana, murano, sahara, skydive, solum, tacker, and vitrage (osism/container-image-kolla-ansible#663)
- Old Zed release files including playbooks, scripts, overlays, and patches (osism/container-image-kolla-ansible#671)
- MarkupSafe version pin, issue fixed upstream in 3.0.2 (osism/container-image-kolla-ansible#705)
- Patch backport-932392 for 2024.1, merged upstream (osism/container-image-kolla-ansible#707)
- OpenStack Antelope (2023.1) release support including CI jobs, playbooks, scripts, patches, and overlays (osism/container-image-kolla-ansible#708)
- openstacksdk from requirements to avoid version conflicts with python-osism (osism/container-image-kolla-ansible#717)
- Broken patch `backport-937094.patch` for keystone OIDC metadata templating (osism/container-image-kolla-ansible#730)

### Dependencies
- actions/checkout v2 → v3 (osism/container-image-kolla-ansible#217)
- actions/setup-python v2 → v4 (osism/container-image-kolla-ansible#218, osism/container-image-kolla-ansible#253)
- ansible-pylibssh 0.3.0 → 1.2.2 (osism/container-image-kolla-ansible#306, osism/container-image-kolla-ansible#642, osism/container-image-kolla-ansible#648)
- ansible-runner 2.1.2 → 2.3.1 (osism/container-image-kolla-ansible#234, osism/container-image-kolla-ansible#301)
- asn1crypto 1.4.0 → 1.5.1 (osism/container-image-kolla-ansible#230)
- brpaz/hadolint-action v1.2.1 → v1.5.0 (osism/container-image-kolla-ansible#216)
- celery[redis] 5.2.0 → 5.2.7 (osism/container-image-kolla-ansible#244, osism/container-image-kolla-ansible#297)
- cryptography 36.0.1 → 45.0.3 (osism/container-image-kolla-ansible#231, osism/container-image-kolla-ansible#311, osism/container-image-kolla-ansible#373, osism/container-image-kolla-ansible#388, osism/container-image-kolla-ansible#396, osism/container-image-kolla-ansible#431, osism/container-image-kolla-ansible#438, osism/container-image-kolla-ansible#459, osism/container-image-kolla-ansible#488, osism/container-image-kolla-ansible#515, osism/container-image-kolla-ansible#534, osism/container-image-kolla-ansible#542, osism/container-image-kolla-ansible#576, osism/container-image-kolla-ansible#582, osism/container-image-kolla-ansible#587, osism/container-image-kolla-ansible#589, osism/container-image-kolla-ansible#615, osism/container-image-kolla-ansible#617, osism/container-image-kolla-ansible#641, osism/container-image-kolla-ansible#664, osism/container-image-kolla-ansible#686, osism/container-image-kolla-ansible#701, osism/container-image-kolla-ansible#706, osism/container-image-kolla-ansible#736, osism/container-image-kolla-ansible#738, osism/container-image-kolla-ansible#755, osism/container-image-kolla-ansible#765, osism/container-image-kolla-ansible#766, osism/container-image-kolla-ansible#771)
- docker/setup-buildx-action v1 → v2 (osism/container-image-kolla-ansible#249)
- ghcr.io/astral-sh/uv 0.6.14 → 0.7.8 (osism/container-image-kolla-ansible#750, osism/container-image-kolla-ansible#752, osism/container-image-kolla-ansible#753, osism/container-image-kolla-ansible#754, osism/container-image-kolla-ansible#756, osism/container-image-kolla-ansible#763, osism/container-image-kolla-ansible#764, osism/container-image-kolla-ansible#767, osism/container-image-kolla-ansible#768, osism/container-image-kolla-ansible#769)
- hiredis 2.0.0 → 2.1.1 (osism/container-image-kolla-ansible#302, osism/container-image-kolla-ansible#313)
- idna 3.3 → 3.10 (osism/container-image-kolla-ansible#303, osism/container-image-kolla-ansible#540, osism/container-image-kolla-ansible#604, osism/container-image-kolla-ansible#682, osism/container-image-kolla-ansible#690, osism/container-image-kolla-ansible#691)
- jinja2 3.0.1 → 3.1.6 (osism/container-image-kolla-ansible#214, osism/container-image-kolla-ansible#237, osism/container-image-kolla-ansible#560, osism/container-image-kolla-ansible#616, osism/container-image-kolla-ansible#719, osism/container-image-kolla-ansible#740)
- mitogen 0.2.8 → 0.3.22 (osism/container-image-kolla-ansible#57, osism/container-image-kolla-ansible#455, osism/container-image-kolla-ansible#680, osism/container-image-kolla-ansible#702, osism/container-image-kolla-ansible#708, osism/container-image-kolla-ansible#729, osism/container-image-kolla-ansible#742)
- openstacksdk 2.1.0 → 4.1.0 (osism/container-image-kolla-ansible#588, osism/container-image-kolla-ansible#607, osism/container-image-kolla-ansible#649, osism/container-image-kolla-ansible#656, osism/container-image-kolla-ansible#684, osism/container-image-kolla-ansible#700)
- osism 0.6.0 → 0.20230501.0 (osism/container-image-kolla-ansible#288, osism/container-image-kolla-ansible#295, osism/container-image-kolla-ansible#296, osism/container-image-kolla-ansible#350, osism/container-image-kolla-ansible#360, osism/container-image-kolla-ansible#362, osism/container-image-kolla-ansible#363, osism/container-image-kolla-ansible#376, osism/container-image-kolla-ansible#377, osism/container-image-kolla-ansible#383, osism/container-image-kolla-ansible#394, osism/container-image-kolla-ansible#405)
- paramiko 2.9.2 → 3.5.1 (osism/container-image-kolla-ansible#232, osism/container-image-kolla-ansible#304, osism/container-image-kolla-ansible#319, osism/container-image-kolla-ansible#380, osism/container-image-kolla-ansible#429, osism/container-image-kolla-ansible#483, osism/container-image-kolla-ansible#554, osism/container-image-kolla-ansible#675, osism/container-image-kolla-ansible#692, osism/container-image-kolla-ansible#732)
- pip 21.1.3 → 25.0.1 (osism/container-image-kolla-ansible#239, osism/container-image-kolla-ansible#250, osism/container-image-kolla-ansible#251, osism/container-image-kolla-ansible#252, osism/container-image-kolla-ansible#261, osism/container-image-kolla-ansible#267, osism/container-image-kolla-ansible#270, osism/container-image-kolla-ansible#283, osism/container-image-kolla-ansible#289, osism/container-image-kolla-ansible#326, osism/container-image-kolla-ansible#354, osism/container-image-kolla-ansible#397, osism/container-image-kolla-ansible#398, osism/container-image-kolla-ansible#400, osism/container-image-kolla-ansible#462, osism/container-image-kolla-ansible#477, osism/container-image-kolla-ansible#525, osism/container-image-kolla-ansible#532, osism/container-image-kolla-ansible#553, osism/container-image-kolla-ansible#579, osism/container-image-kolla-ansible#646, osism/container-image-kolla-ansible#647, osism/container-image-kolla-ansible#654, osism/container-image-kolla-ansible#673, osism/container-image-kolla-ansible#704, osism/container-image-kolla-ansible#728, osism/container-image-kolla-ansible#735)
- pottery 2.3.6 → 3.0.1 (osism/container-image-kolla-ansible#220, osism/container-image-kolla-ansible#743)
- proxmoxer 1.2.0 → 1.3.0 (osism/container-image-kolla-ansible#227)
- pyclean 2.7.6 → 3.0.0 (osism/container-image-kolla-ansible#618)
- pymysql 1.0.2 → 1.1.1 (osism/container-image-kolla-ansible#389, osism/container-image-kolla-ansible#451, osism/container-image-kolla-ansible#628)
- pynetbox 6.6.1 → 6.6.2 (osism/container-image-kolla-ansible#299)
- pyyaml 5.4.1 → 6.0.2 (osism/container-image-kolla-ansible#221, osism/container-image-kolla-ansible#475, osism/container-image-kolla-ansible#674)
- redis 4.1.4 → 4.5.5 (osism/container-image-kolla-ansible#242, osism/container-image-kolla-ansible#305, osism/container-image-kolla-ansible#314, osism/container-image-kolla-ansible#336, osism/container-image-kolla-ansible#345, osism/container-image-kolla-ansible#386, osism/container-image-kolla-ansible#387, osism/container-image-kolla-ansible#391, osism/container-image-kolla-ansible#413)
- requests 2.27.1 → 2.32.3 (osism/container-image-kolla-ansible#254, osism/container-image-kolla-ansible#255, osism/container-image-kolla-ansible#315, osism/container-image-kolla-ansible#401, osism/container-image-kolla-ansible#411, osism/container-image-kolla-ansible#425, osism/container-image-kolla-ansible#427, osism/container-image-kolla-ansible#625, osism/container-image-kolla-ansible#626, osism/container-image-kolla-ansible#629, osism/container-image-kolla-ansible#636)
- ruamel.yaml 0.17.21 → 0.18.11 (osism/container-image-kolla-ansible#410, osism/container-image-kolla-ansible#412, osism/container-image-kolla-ansible#414, osism/container-image-kolla-ansible#428, osism/container-image-kolla-ansible#430, osism/container-image-kolla-ansible#432, osism/container-image-kolla-ansible#442, osism/container-image-kolla-ansible#516, osism/container-image-kolla-ansible#519, osism/container-image-kolla-ansible#520, osism/container-image-kolla-ansible#530, osism/container-image-kolla-ansible#531, osism/container-image-kolla-ansible#533, osism/container-image-kolla-ansible#537, osism/container-image-kolla-ansible#581, osism/container-image-kolla-ansible#720, osism/container-image-kolla-ansible#722, osism/container-image-kolla-ansible#723, osism/container-image-kolla-ansible#725, osism/container-image-kolla-ansible#770)
- yq 2.12.2 → 3.4.3 (osism/container-image-kolla-ansible#219, osism/container-image-kolla-ansible#259, osism/container-image-kolla-ansible#263, osism/container-image-kolla-ansible#356, osism/container-image-kolla-ansible#393, osism/container-image-kolla-ansible#399, osism/container-image-kolla-ansible#508, osism/container-image-kolla-ansible#605, osism/container-image-kolla-ansible#606, osism/container-image-kolla-ansible#608, osism/container-image-kolla-ansible#609)


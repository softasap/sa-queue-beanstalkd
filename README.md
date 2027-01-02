sa-queue-beanstalkd
===================

[![Build Status](https://github.com/softasap/sa-queue-beanstalkd/workflows/CI/badge.svg?event=push)](https://github.com/softasap/sa-queue-beanstalkd/actions?query=workflow%3ACI)

Installs [beanstalkd](https://beanstalkd.github.io/) — a simple, fast work
queue. Its interface is generic, but was originally designed for reducing
the latency of page views in high-volume web applications by running
time-consuming tasks asynchronously — from the distro repositories, and
applies your tuning patches to the family config file.

Supported platforms: Ubuntu (jammy, noble), Debian (bookworm, trixie),
Alpine 3.19+ (community repo). **EL9 is NOT supported** — beanstalkd is not
packaged in EPEL 9 (repodata-verified 2026-12-27) and this role does not
source-build.

beanstalkd_properties: list of regexes in form (regexp, line) to adjust the
family config file with necessary changes. The config path is
`/etc/default/beanstalkd` on Debian/Ubuntu (systemd reads `BEANSTALKD_OPTS`
from it) and `/etc/conf.d/beanstalkd` on Alpine (openrc).

Example of usage (all parameters are optional)

Simple

  roles:
    - {
        role: "sa-queue-beanstalkd"
      }


Advanced:


  roles:
    - {
        role: "sa-queue-beanstalkd",
        beanstalkd_properties:
          - {regexp: "^BEANSTALKD_OPTS=.*", line: "BEANSTALKD_OPTS=\"-b /var/lib/beanstalkd\""}
      }




Role variables (defaults, see `defaults/main.yml`):

| Variable | Default | Purpose |
|----------|---------|---------|
| `beanstalkd_properties` | `[]` | lineinfile patches for the family config file (both families use the `BEANSTALKD_OPTS` style) |

The daemon listens on `11300/tcp`. A quick smoke test from the box:

```sh
printf 'put 1 0 5 5\r\nhello\r\nreserve\r\n' | nc 127.0.0.1 11300
# → INSERTED 1
# → RESERVED 1 5
# → hello
```

Usage with ansible galaxy workflow
----------------------------------

If you installed the `sa-queue-beanstalkd` role using the command


`
   ansible-galaxy install softasap.sa-queue-beanstalkd
`

the role will be available in the folder `library/softasap.sa-queue-beanstalkd`
Please adjust the path accordingly.

```YAML

     - {
         role: "softasap.sa-queue-beanstalkd"
       }

```


Molecule testing
----------------

Default scenario (libvirt/KVM, local): `make molecule-libvirt`
(= `MOLECULE_TEST_ROLE=sa-queue-beanstalkd poetry run molecule test -s default`)
across ubuntu2404, debian13 and alpine319. Acceptance proves the daemon
WORKS: service running+enabled, 11300/tcp listener bound, and a REAL job
round-trip through the ASCII protocol (PUT a job, RESERVE it, assert the
payload). Docker scenario (CI): `make molecule-docker` — geerlingguy
ubuntu2404/ubuntu2604 containers with the safe cgroup-v2 recipe; beanstalkd
is pure userspace, so the docker verify runs the same gold job round-trip
in-container.


Copyright and license
---------------------

Code is dual licensed under the [BSD 3 clause] (https://opensource.org/licenses/BSD-3-Clause) and the [MIT License] (http://opensource.org/licenses/MIT). Choose the one that suits you best.

Reach us:

Subscribe for roles updates at [FB] (https://www.facebook.com/SoftAsap/)

Join gitter discussion channel at [Gitter](https://gitter.im/softasap)

Discover other roles at  http://www.softasap.com/roles/registry_generated.html

visit our blog at http://www.softasap.com/blog/archive.html

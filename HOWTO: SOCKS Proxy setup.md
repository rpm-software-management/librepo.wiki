* **P** - A proxy
 * Runs ssh server (sshd)
 * Has access to some specific resources (IP addresses, hostnames, etc)
 * In our example the resource is mocked by a specific hostname defined in `/etc/hosts`
* **C** - A client
 * Needs access the specific resource

## Setup

* **P** Be sure that sshd is configured correctly
* **P** Add a record into the `/etc/hosts`
 * `198.145.20.143          mirrors_kernel  # mirrors.kernel.org`
* **C** Run `ssh -N -D localhost:8001 proxy`
* **C** Run `curl --proxy socks5h://localhost:8001 mirrors_kernel`
* If everything works, you will get a HTML with response from mirrors.kernel.org
* **C** Run `curl --proxy socks5h://localhost:8001 mirrors_kernel/fedora/development/rawhide/x86_64/os/repodata/repomd.xml`
* Now you should have a repomd.xml of fedora rawhide repo for x86_64

## Librepo & DNF SOCKS proxy testing

### By http_proxy env variable

`sudo vim /etc/yum.repos.d/socks_test.repo`

    [socks_test]
    name=SOCKS proxy test repo
    baseurl=http://mirrors_kernel/fedora/development/rawhide/$basearch/os/
    enabled=0
    gpgcheck=0

`sudo dnf update librepo --disablerepo '*' --enablerepo 'socks_test'`

* Should fail now, because mirrors_kernel hostname is unknown on **C**

`export http_proxy=socks5h://localhost:8001`

* You can check if you set the proxy correctly by:
* `curl mirrors_kernel/fedora/development/rawhide/x86_64/os/repodata/repomd.xml`

`sudo http_proxy=socks5h://localhost:8001 dnf update librepo --disablerepo '*' --enablerepo 'socks_test'`

* Should work know, because we said to dnf to use proxy by the `http_proxy` variable

## By TSOCKS

**DOESN'T WORK**

As a `root`

`vim ~/.tsocks.conf`

    server = localhost
    server_port = 8001
    server_type = 5

`tsocks dnf update librepo --disablerepo '*' --enablerepo 'socks_test'`

### References:

* http://blog.sanctum.geek.nz/ssh-socks-and-curl/

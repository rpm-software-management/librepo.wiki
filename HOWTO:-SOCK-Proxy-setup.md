* **P** - A proxy
 * Runs ssh server (sshd)
 * Has access to some specific resources (IP addresses, hostnames, etc)
 * In our example the resource is mocked by a specific hostname defined in `/etc/hosts`
* **C** - A client
 * Needs access the specific resource

## Setup

* **P** Be sure that sshd is configured correctly
* **P** Add a record into the `/etc/hosts` (e.g. `173.194.112.39          googleaddress`)
* **C** Run `ssh -N -D localhost:8001 proxy`
* **C** Run `curl --proxy socks5h://localhost:8001 googleaddress`
* If everything works, you will get a HTML with response from google

### References:

* http://blog.sanctum.geek.nz/ssh-socks-and-curl/

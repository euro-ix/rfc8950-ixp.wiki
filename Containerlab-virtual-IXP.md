At netsim.bcix.de we are operating a system running [Containerlab](https://containerlab.dev/). Anyone who wants to contibute to the working group may apply for access to the environment.

Containerlabs is specialized in running several containerized or virtualized network operating systems or just Linux based systems and interconnecting those. For a list of supported systems, have a look into the [documentation](https://containerlab.dev/manual/kinds/).

## How to get access

If you want to get access, please contact André (via Mattermost or e-mail) with the following info:
* A preferred username
* Your SSH public key
* A preferred AS number (otherwise a private ASN will be assigned to you)

In return you will get:
* SSH access to netsim.bcix.de and `sudo` access to the `containerlab` and `docker` commands
* An interfaces on the virtual peering bridge
* An IPv6 address for the peering LAN
* Some private IPv4 address space that may be announced.
* A namespace for your virtual lab(s)

## What can you do with this?

Once you have the information above, you may create your own virtual infrastructure.

1. Create a directory of your choice
2. Within that directory create the topology file `<lab>.clab.yml` (see below)
3. Start the environment (`sudo containerlab deploy -t <lab>.clab.yml`)
4. Play with your systems
5. Stop your environment (`sudo containerlab destroy -t <lab>.clab.yml`)
6. Document your results/findings in GitHub

## Example Containerlab topology file

Suppose you were provided:
* namespace: `rfc8950-dummy`
* Bridge port: eth3

The resulting file may look like this:

```
name: rfc8950-dummy-1

topology:
  kinds:
    ceos:
      image: ceos:4.30.3M
  nodes:
    peer-b:
      kind: ceos
      startup-config: config/peer-b
    ibgp-b:
      kind: ceos
      startup-config: config/ibgp-b
    brixp:
      kind: bridge
  links:
    - endpoints: ["peer-b:eth1", "brixp:eth3"]
    - endpoints: ["peer-b:eth2", "ibgp-b:eth2"]
```

Note the name and the link endpoint towards the brixp bridge. All the other pieces are totally up to you. You may follow the [documentation](https://containerlab.dev/manual/topo-def-file/).

## Rules

* This is a cooperative environment, do not negatively interfere with others.
* The environment is provided AS IS and best-effort. No guarantees at all. I.e. your data may get lost.
* Please respect licenses of vendors etc.
* If you find an issue or need some support, contact André
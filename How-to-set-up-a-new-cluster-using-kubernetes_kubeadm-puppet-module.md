## Pre-installation requirements
- You should configure puppet eyaml. This guide from the TechOps space can be useful: [Hiera-gpg](https://ppinc.atlassian.net/wiki/spaces/TECHOPS/pages/878591/Hiera-gpg#Hiera-gpg-Howtopreparehiera-eyamlonMacOS)
- Current giude implies that we already have VMs / Baremetal nodes provisioned with the default puppet role and visible in Foreman. If not - ask Taras / Preston / somebody from TechOps to help with this. [Ticket example](https://ppinc.atlassian.net/browse/TO-17377)

## Installation
1. Create a NETENG ticket to setup a LoadBalancer for kube API. [Example](https://ppinc.atlassian.net/browse/NETENG-5730)
2. Check `dmesg -T`, `journalctl -f`, `uname -a` and `puppet agent -t` on all nodes. It will be easier to resetup any broken node now, than debug it later
3. Create puppet branch
3. Add master role
4. Add worker role
5. Add cluster_init
6. Disable puppet
7. Add foreman hostgroup
8. Change env and hostgroup
10. Run puppet on the first master
11. Run puppet on other mastes
12. Run puppet on workers
13. Remove cluster_init
14. Merge
15. Change hostgroup
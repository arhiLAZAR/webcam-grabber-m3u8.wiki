## Pre-installation requirements
- You should configure puppet eyaml. This guide from the TechOps space can be useful: [Hiera-gpg](https://ppinc.atlassian.net/wiki/spaces/TECHOPS/pages/878591/Hiera-gpg#Hiera-gpg-Howtopreparehiera-eyamlonMacOS)
- Current giude implies that we already have VMs / Baremetal nodes provisioned with the default puppet role and visible in Foreman. If not - ask Taras / Preston / somebody from TechOps to help with this. [Ticket example](https://ppinc.atlassian.net/browse/TO-17377)

## Installation
1. Create a NETENG ticket to setup a LoadBalancer for kube API. [Example](https://ppinc.atlassian.net/browse/NETENG-5730)
2. Check `dmesg -T`, `journalctl -f`, `uname -a` and `puppet agent -t` on all nodes. It will be easier to resetup any broken node now, than debug it later
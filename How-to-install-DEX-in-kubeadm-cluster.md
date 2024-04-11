1) Find the LoadBalancer address for the cluster. Pick any node and check the kubelet's config:
```
aevdokimov@ma2-et-k8s-agent-prod20 ~ $ sudo cat /etc/kubernetes/kubelet.conf | grep server

server: https://ma2-api-et-k8s-prod.pulse.prod:6443
```

2) Ask the NETENG team to add the DEX port to this LoadBalancer. Example: [NETENG-5556](https://ppinc.atlassian.net/issues/NETENG-5556).

Better to explicitly specify that even if all DEX endpoints go down this should NOT cause the LoadBalancer to goes down as well.

3) Disable puppet agents on all kubemasters in the cluster:
```
root@ma2-et-k8s-master-prod01 ~ # puppet agent --disable "Enabling DEX"
```
Ensure you're logged in as root, using sudo you need to specify full path to puppet's binary.

4) Set `kubernetes_kubeadm::master::dex_enabled: true` and file modes in puppet's hiera:
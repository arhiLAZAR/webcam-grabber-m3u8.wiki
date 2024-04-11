1) Find the LoadBalancer address for the cluster. Pick any node and check the kubelet's config:
```
aevdokimov@ma2-et-k8s-agent-prod20 ~ $ sudo cat /etc/kubernetes/kubelet.conf | grep server

server: https://ma2-api-et-k8s-prod.pulse.prod:6443
```

2) Ask the NETENG team to add the DEX port to this LoadBalancer config. Example: [NETENG-5556](https://ppinc.atlassian.net/issues/NETENG-5556).

It's better to explicitly say that even if all DEX endpoints go down, this should NOT cause the LoadBalancer to go down as well.

3) Deploy DEX daemonset to the cluster: [Example](https://github.com/pulsepointinc/kube-manifests/commit/c64bb25ca8d765c2a339b1839258d1707eb95661)

Use proper parameters in the configmap:
- change all `ma2-api-et-k8s-prod.pulse.prod` to the LoadBalancer from point 1.
- change the `ma2` part in
```
      localUserName: ${USER}_ma2
      localRootCA: ${HOME}/.kube/ma2/ca.cert
```

4) Disable puppet agents on all kubemasters in the cluster:
```
root@ma2-et-k8s-master-prod01 ~ # puppet agent --disable "Enabling DEX"
```
Ensure you're logged in as root. Otherwise, you'd need to specify the **full** path to a puppet's binary while using sudo.
 
5) Set `kubernetes_kubeadm::master::dex_enabled: true` and file modes in hiera:
[Enabling DEX](https://github.com/pulsepointinc/puppet/blob/95695dc25eeb8cdba997b76452f4b6aafc26a979/hieradata/roles/et_k8s_master_prod_ma2.yaml#L48), [File modes](https://github.com/pulsepointinc/puppet/blob/95695dc25eeb8cdba997b76452f4b6aafc26a979/hieradata/roles/et_k8s_master_prod_ma2.yaml#L31-L33)

6) Ensure that `kubernetes_kubeadm::master::kubernetes_api_lb_name` is present and has the same value as in point 1. 
[Example](https://github.com/pulsepointinc/puppet/blob/95695dc25eeb8cdba997b76452f4b6aafc26a979/hieradata/roles/et_k8s_master_prod_ma2.yaml#L47)

7) Enable and run puppet on the kubemaster nodes (one by one!):
```
root@ma2-et-k8s-master-prod01 ~ # puppet agent --enable && puppet agent -t
```
and check logs of the kube-apiserver and dex pods

8) Update scripts in [pulsepointinc/kubernetes](https://github.com/pulsepointinc/kubernetes/tree/master) (master branch): [Example](https://github.com/pulsepointinc/kubernetes/commit/97dcd4b2c0ff8e485ac50780fb995b94f04ce125)
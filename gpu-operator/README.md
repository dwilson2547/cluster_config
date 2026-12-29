# GPU operator settings

The NVIDIA GPU operator itself was installed by the microk8s `nvidia` addon (Helm release `gpu-operator` in
`gpu-operator-resources`, host driver) and is not managed by git. This folder holds the settings added to it;
`argocd/gpu-operator-config.yaml` syncs the manifests.

## Time-slicing: two pods share the one GPU

`time-slicing.yaml` makes `k8s-ainode` advertise `nvidia.com/gpu: 2` for its one RTX 3080, so gpu-scheduler's model
loop and its transcode worker can each request one. The two share the card's memory and faults: a pod that fills the
12 GB makes the other's allocations fail.

The operator reads the ConfigMap only once its ClusterPolicy names it. That is a hand-applied patch, **to be run again
after any reinstall or upgrade of the addon** (`microk8s enable nvidia` rewrites the ClusterPolicy):

```bash
kubectl patch clusterpolicies.nvidia.com/cluster-policy --type merge \
  -p '{"spec": {"devicePlugin": {"config": {"name": "time-slicing-config-all", "default": "any"}}}}'
```

Check: the node shows two.

```bash
kubectl get node daniel-ainode1 -o jsonpath='{.status.allocatable.nvidia\.com/gpu}{"\n"}'     # 2
```

The operator does not watch the ConfigMap. After editing it:
`kubectl rollout restart -n gpu-operator-resources ds/nvidia-device-plugin-daemonset`.

To undo: `kubectl patch clusterpolicies.nvidia.com/cluster-policy --type json -p '[{"op": "remove", "path": "/spec/devicePlugin/config"}]'`.

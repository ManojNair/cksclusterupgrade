# Clip 3 — Demo: Post-Upgrade Validation and Troubleshooting

> Demo clip. Target runtime ~4 min 45 s. Lab: two-node kubeadm cluster — `controlplane` and `node01` — freshly upgraded to **v1.35.1**. Three sections: validate cluster state, run a smoke-test workload, then simulate and recover from a kubelet that failed to come back up after the upgrade.
>
> Every narrator paragraph is paired with an **[ON SCREEN]** cue. Long waits carry **[EDIT POINT]** markers.

---

## Section 1 — Validate node versions and control-plane health

**[ON SCREEN]** Terminal on `controlplane`. Prompt visible: `azureuser@controlplane:~$`. Window chrome reads "Terminal — controlplane."

Alright, so I'm back on the control plane node of my cluster. I've just finished upgrading both nodes to v1.35.1, and before I declare victory I want to actually verify everything came up cleanly. Let's start with the simplest check — what versions are the nodes reporting, and are they all `Ready`?

**[ON SCREEN]** Run:

```bash
kubectl get nodes -o wide
```

Expected output:

```
NAME           STATUS   ROLES           AGE    VERSION   ...
controlplane   Ready    control-plane   145d   v1.35.1   ...
node01         Ready    <none>          145d   v1.35.1   ...
```

Both nodes on v1.35.1, both `Ready` — that's exactly what we want to see. Now let's also confirm that the kubectl client itself matches the server.

**[ON SCREEN]** Run:

```bash
kubectl version
```

Client and server both on v1.35.1. Quick troubleshooting tip — if you see a mismatch here, what it usually means is `kubectl` got missed during the worker step. Just re-run the `apt-get install kubectl=…` line on whichever node is out of sync, and you're good. Now let's look at the control-plane components themselves — they run as static pods in `kube-system`, and after an upgrade every one of them should be on a v1.35.1 image.

**[ON SCREEN]** Run:

```bash
kubectl get pods -n kube-system -o wide
```

Expected: `kube-apiserver-controlplane`, `kube-controller-manager-controlplane`, `kube-scheduler-controlplane`, `etcd-controlplane`, and the two `kube-proxy` daemonset pods, all in `Running` state.

There they are — kube-apiserver, controller-manager, scheduler, etcd, all `Running`. Plus the two kube-proxy daemonset pods, one per node. Now — node versions are one thing, but I want to actually prove the API server *binary* moved to v1.35.1. So let me pull the image tag off the kube-apiserver pod directly.

**[ON SCREEN]** Run:

```bash
kubectl -n kube-system describe pod kube-apiserver-controlplane | grep "Image:"
```

Expected output:

```
    Image:         registry.k8s.io/kube-apiserver:v1.35.1
```

v1.35.1 — image tag matches. That's a concrete check, not just what the node is reporting itself. One more thing while we're here — you might have seen tutorials using `kubectl get componentstatuses` to ask 'is the control plane healthy'. That endpoint's been deprecated for years now. The supported way to do this is to hit the raw `/readyz` probe on the API server.

**[ON SCREEN]** Run:

```bash
kubectl get --raw='/readyz?verbose'
```

Every check passes, and at the bottom — `readyz check passed`. That right there is the definitive control-plane health signal.

---

## Section 2 — Smoke-test workload

**[ON SCREEN]** Same terminal on `controlplane`.

Now — a green node list doesn't actually prove the cluster can schedule pods, pull images, and serve traffic. So let me run a tiny smoke test against the freshly upgraded data plane.

**[ON SCREEN]** Run:

```bash
kubectl create deployment hello --image=nginx --replicas=2
kubectl expose deployment hello --port=80
kubectl rollout status deployment/hello
```

Expected tail: `deployment "hello" successfully rolled out`. Two `nginx` pods scheduled, both running, with a ClusterIP service in front of them.

Two nginx pods scheduled, both running, with a ClusterIP service in front. Now let me actually talk to that service from inside the cluster — easiest way is a throwaway busybox pod.

**[ON SCREEN]** Run:

```bash
kubectl run probe --rm -i --restart=Never --image=busybox:1.36 -- wget -qO- 10.108.121.71
```

Expected output: the default nginx HTML page, starting with `<!DOCTYPE html>` and ending with `</html>`, followed by `pod "probe" deleted`. The pod cleans itself up because of `--rm`.

And there's the default nginx HTML page. Now that one command actually proves a lot — the scheduler placed a pod, the kubelet pulled the busybox image, DNS resolved the `hello` service name, kube-proxy programmed the routing, and the workload pods actually served traffic. The probe pod cleans itself up because of `--rm`. Let me tear the smoke test down before we move on.

**[ON SCREEN]** Run:

```bash
kubectl delete deployment hello
kubectl delete service hello
```

---

## Section 3 — Troubleshoot a kubelet that didn't come back

**[ON SCREEN]** Terminal on `controlplane`. About to open a second pane on `node01`.

OK now for the part that catches everyone out. The most common post-upgrade failure mode I see is a kubelet that didn't come back up cleanly after `systemctl restart kubelet`. So let me simulate that exact failure on `node01` and walk you through how I'd diagnose it.

**[ON SCREEN]** Run from `controlplane`:

```bash
ssh node01 'sudo systemctl stop kubelet'
```

Kubelet on `node01` is now down. Watch what the API server sees.

**[ON SCREEN]** Run:

```bash
kubectl get nodes
```

**[EDIT POINT]** Wait ~40 seconds for the node-monitor grace period to expire, then re-run the same command. Cut the wait in editing.

Expected output after the grace period:

```
NAME           STATUS     ROLES           AGE    VERSION
controlplane   Ready      control-plane   145d   v1.35.1
node01         NotReady   <none>          145d   v1.35.1
```

At first, `node01` still shows `Ready` — that's because there's a node-monitor grace period before the controller manager actually marks a node `NotReady`. Give it about forty seconds, run it again, and there — `node01` is `NotReady`. The node itself is up, the API server is up, but the kubelet on that node isn't posting status anymore. Let's diagnose from the node itself.

**[ON SCREEN]** Run:

```bash
ssh node01
sudo systemctl status kubelet --no-pager
```

`Active: inactive (dead)`. The unit stopped and never came back. Now in a real post-upgrade failure, you'd usually see `failed` here rather than `inactive` — but the diagnostic path is exactly the same either way. Let's pull the journal to see what the kubelet was actually saying before it stopped.

**[ON SCREEN]** Run:

```bash
sudo journalctl -u kubelet -n 30 --no-pager
```

Now the journal is where the real signal lives. After a kubeadm minor upgrade, there are three specific things I'm looking for in this output. First — a config-drift error mentioning `/var/lib/kubelet/config.yaml`. That means the kubelet config didn't get updated to match the new version. Second — a CRI socket mismatch, where the kubelet is trying to talk to a stale `dockershim` socket or the wrong containerd socket. And third — an expired client certificate, usually referencing `/var/lib/kubelet/pki/kubelet-client-current.pem`. All three of those trace back to either the kubelet config or the PKI material being out of step with the new version.

For our simulated failure, the journal just shows a clean shutdown — because we stopped the unit manually. So the fix here is dead simple — start it back up.

**[ON SCREEN]** Run on `node01`:

```bash
sudo systemctl start kubelet
sudo systemctl status kubelet --no-pager | head -n 5
```

Expected: `Active: active (running)`.

`Active: active (running)`. Kubelet's back up. Let me head back to the control plane and confirm the API server sees the node recover.

**[ON SCREEN]** Switch to the `controlplane` pane. Run:

```bash
kubectl get nodes
```

Expected output:

```
NAME           STATUS   ROLES           AGE    VERSION
controlplane   Ready    control-plane   145d   v1.35.1
node01         Ready    <none>          145d   v1.35.1
```

`node01` is back to `Ready`. And that's the full post-upgrade loop — verify versions, confirm control-plane health, run a real workload to prove the data plane, and use `systemctl status` plus `journalctl -u kubelet` to recover any node the upgrade left behind.

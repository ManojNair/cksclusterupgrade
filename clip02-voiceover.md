# Clip 2 — Demo: Planning and Executing Cluster Upgrades

> Demo clip. Target runtime ~4 min 45 s. Lab: two-node kubeadm cluster on Ubuntu — `controlplane` and `node01` — currently at **v1.34.3**, target **v1.35.1**. Producer note: if `apt-cache madison kubeadm` reports a newer 1.35 patch when filming, do a global find-replace of `1.35.1` → `1.35.x` before recording.
>
> Conventions used below: every narrator paragraph is paired with an **[ON SCREEN]** cue. Long-running commands carry an **[EDIT POINT]** marker so the producer knows where to cut to fast-forward.

---

## Section 1 — Plan the upgrade

**[ON SCREEN]** Terminal on `controlplane`. Prompt visible: `azureuser@controlplane:~$`. Top-right window chrome shows "Terminal — controlplane."

Alright, so I'm logged into the control plane node of my kubeadm cluster, and what I want to do is take this cluster from v1.34.3 up to the latest v1.35 patch — which for today is `1.35.1`. Quick heads-up — kubeadm only lets us jump one minor version at a time, so 1.34 to 1.35 is exactly the right size of bump. Let's start by checking what we've actually got.

**[ON SCREEN]** Run:

```bash
kubectl get nodes
```

Expected output:

```
NAME           STATUS   ROLES           AGE    VERSION
controlplane   Ready    control-plane   145d   v1.34.3
node01         Ready    <none>          145d   v1.34.3
```

And there it is — two nodes, both on v1.34.3, both `Ready`. Now here's a thing that catches a lot of people out — the apt repo on this node is still pointing at the v1.34 channel. v1.35 packages live in a completely different repo path on `pkgs.k8s.io`. So before we install anything, we need to swap that source list out and refresh the signing key. Let me walk through it.

**[ON SCREEN]** Run, one block at a time:

```bash
sudo rm /etc/apt/sources.list.d/kubernetes.list

echo 'deb [signed-by=/etc/apt/keyrings/kubernetes-apt-keyring.gpg] https://pkgs.k8s.io/core:/stable:/v1.35/deb/ /' \
  | sudo tee /etc/apt/sources.list.d/kubernetes.list

curl -fsSL https://pkgs.k8s.io/core:/stable:/v1.35/deb/Release.key \
  | sudo gpg --dearmor --yes -o /etc/apt/keyrings/kubernetes-apt-keyring.gpg

sudo apt-get update
```

OK so now the repo file is pointing at v1.35, the keyring's fresh, and `apt-get update` came back clean — no `NO_PUBKEY` warnings. Before we install `kubeadm`, let's see which patch versions the repo is actually offering us.

**[ON SCREEN]** Run:

```bash
apt-cache madison kubeadm | head -n 5
```

Expected output (top entry):

```
   kubeadm | 1.35.1-1.1 | https://pkgs.k8s.io/core:/stable:/v1.35/deb  Packages
```

Perfect — `1.35.1-1.1` is right there at the top. That's the version we're going to pin to. Now on any properly managed cluster, `kubeadm`, `kubelet`, and `kubectl` are all on apt hold so a stray `apt-get upgrade` can't accidentally move them. So what we do is lift the hold, install the exact version we want, then put the hold back on so nothing surprises us later.

**[ON SCREEN]** Run:

```bash
sudo apt-mark unhold kubeadm
sudo apt-get install -y kubeadm=1.35.1-1.1
sudo apt-mark hold kubeadm
kubeadm version -o short
```

**[EDIT POINT]** Fast-forward through the apt install. `kubeadm version -o short` at the end should print `v1.35.1`.

And `kubeadm version` confirms we're on v1.35.1. Now before we actually go touching the cluster, let's ask kubeadm what this upgrade is going to do.

**[ON SCREEN]** Run:

```bash
sudo kubeadm upgrade plan
```

OK there's a few things I want you to look at in this output. Right at the top, you can see the target version — `v1.35.1`. Below that, there's this *components to upgrade* table — kube-apiserver, controller-manager, scheduler, kube-proxy, CoreDNS, etcd. kubeadm is going to handle all of those for us. And then down here — this is the important bit — there's a *manual upgrade required* section calling out `kubelet` and `kubectl` on every node. That's the part kubeadm *won't* do for us. We'll get to those in a moment.

---

## Section 2 — Upgrade the control plane

**[ON SCREEN]** Same terminal on `controlplane`.

Right, let's actually run the upgrade. The `kubeadm upgrade apply` command is going to rewrite the static pod manifests under `/etc/kubernetes/manifests` and restart the control-plane components one at a time — kube-apiserver, controller-manager, scheduler, etcd. We just sit back and let it do its thing.

**[ON SCREEN]** Run:

```bash
sudo kubeadm upgrade apply v1.35.1 -y
```

**[EDIT POINT]** Fast-forward through the apply. The last line of output should read:

```
[upgrade] SUCCESS! A control plane node of your cluster was upgraded to "v1.35.1".
```

And there we go — *'A control plane node of your cluster was upgraded to v1.35.1.'* But notice — that's only the control-plane components. The kubelet on this same node is still on v1.34.3. So next thing — we drain the control plane so anything running on it relocates, and then we'll bump the kubelet and kubectl packages.

**[ON SCREEN]** Run:

```bash
kubectl drain controlplane --ignore-daemonsets --delete-emptydir-data
```

Expected tail: `node/controlplane drained`.

OK control plane's drained — anything that was on this node has either moved elsewhere or been gracefully evicted. Now let's get the kubelet and kubectl packages up to v1.35.1.

**[ON SCREEN]** Run:

```bash
sudo apt-mark unhold kubelet kubectl
sudo apt-get install -y kubelet=1.35.1-1.1 kubectl=1.35.1-1.1
sudo apt-mark hold kubelet kubectl
```

**[EDIT POINT]** Fast-forward through the kubelet/kubectl install.

Installed. Now the kubelet unit file might have changed between versions, so we daemon-reload systemd before we restart — that way we pick up any new unit settings.

**[ON SCREEN]** Run:

```bash
sudo systemctl daemon-reload
sudo systemctl restart kubelet
```

OK kubelet's restarted. Give it a couple seconds to register with the API server, then put this node back into service.

**[ON SCREEN]** Run:

```bash
kubectl uncordon controlplane
kubectl get nodes
```

Expected output:

```
NAME           STATUS   ROLES           AGE    VERSION
controlplane   Ready    control-plane   145d   v1.35.1
node01         Ready    <none>          145d   v1.34.3
```

And look at that — control plane's on v1.35.1, but `node01` is still on v1.34.3. That mixed state is actually fine — it's a supported intermediate state while the worker upgrade is in progress. Now let's go upgrade the worker.

---

## Section 3 — Upgrade `node01`

**[ON SCREEN]** Still on `controlplane`. Run:

```bash
ssh node01
```

> Producer note for the on-screen overlay: most kubeadm labs allow passwordless `ssh node01` from the control plane. If a different lab requires a console switch instead, substitute that here.

**[ON SCREEN]** Prompt changes to `azureuser@node01:~$`.

OK I'm on `node01` now — you can see the prompt's changed. Every node has its own apt source list, so we need to repeat that whole repo swap here too.

**[ON SCREEN]** Run:

```bash
sudo rm /etc/apt/sources.list.d/kubernetes.list

echo 'deb [signed-by=/etc/apt/keyrings/kubernetes-apt-keyring.gpg] https://pkgs.k8s.io/core:/stable:/v1.35/deb/ /' \
  | sudo tee /etc/apt/sources.list.d/kubernetes.list

curl -fsSL https://pkgs.k8s.io/core:/stable:/v1.35/deb/Release.key \
  | sudo gpg --dearmor --yes -o /etc/apt/keyrings/kubernetes-apt-keyring.gpg

sudo apt-get update

sudo apt-mark unhold kubeadm
sudo apt-get install -y kubeadm=1.35.1-1.1
sudo apt-mark hold kubeadm
```

**[EDIT POINT]** Fast-forward through the apt operations on `node01`.

Same drill as on the control plane — repo's pointing at v1.35, keyring's refreshed, kubeadm is pinned to 1.35.1. Now here's where the worker workflow diverges. We're *not* running `kubeadm upgrade apply` on the worker — that only happens once, on the control plane. Workers run `kubeadm upgrade node`, which just rewrites the local config to match the new control-plane version. But before we touch this worker, we need to drain it — and the drain has to come from the control plane.

**[ON SCREEN]** Open a second terminal pane on `controlplane`. Run:

```bash
kubectl drain node01 --ignore-daemonsets --delete-emptydir-data
```

Expected tail: `node/node01 drained`.

**[ON SCREEN]** Back to the `node01` pane. Run:

```bash
sudo kubeadm upgrade node
```

Expected tail: `[upgrade] The configuration for this node was successfully updated!`

*'The configuration for this node was successfully updated.'* Now same kubelet and kubectl bump as before — install, daemon-reload, restart. Let's do it all in one go.

**[ON SCREEN]** Run on `node01`:

```bash
sudo apt-mark unhold kubelet kubectl
sudo apt-get install -y kubelet=1.35.1-1.1 kubectl=1.35.1-1.1
sudo apt-mark hold kubelet kubectl
sudo systemctl daemon-reload
sudo systemctl restart kubelet
```

**[EDIT POINT]** Fast-forward through the install.

OK worker's fully upgraded. Last thing — back on the control plane, let's uncordon `node01` so it can start taking pods again.

**[ON SCREEN]** Switch to the `controlplane` pane. Run:

```bash
kubectl uncordon node01
```

---

## Section 4 — Confirm both nodes upgraded

And here's the moment of truth — let's see what `kubectl get nodes` reports now.

**[ON SCREEN]** Still on `controlplane`. Run:

```bash
kubectl get nodes -o wide
```

Expected output:

```
NAME           STATUS   ROLES           AGE    VERSION   ...   KERNEL-VERSION   CONTAINER-RUNTIME
controlplane   Ready    control-plane   145d   v1.35.1   ...   5.15.0-...       containerd://1.7.x
node01         Ready    <none>          145d   v1.35.1   ...   5.15.0-...       containerd://1.7.x
```

There we go. Both nodes `Ready`. Both on v1.35.1. The cluster is fully on the new minor version — control plane upgraded, worker upgraded, kubelet and kubectl bumped on both nodes. That's the planning, control-plane, and worker upgrade end-to-end on a kubeadm cluster.

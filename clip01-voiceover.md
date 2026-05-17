# Clip 1 — Importance of Kubernetes Upgrades (Voiceover)

> Theory clip. Target runtime ~4 min 30 s. Eight narrator blocks, one per slide. Every block opens with an **[ON SCREEN]** cue describing what the viewer is seeing. Slide source lives in `clip01-slides.md`.

---

### Block 1 — Title

**[ON SCREEN]** Slide 1. Full-bleed title card: "Upgrading Kubernetes for Security." Shield icon to the left of the title. Hold for three seconds before the narrator starts.

Alright, so when people talk about hardening a Kubernetes cluster, most of the time we jump straight to network policies, RBAC, admission controllers — all the good stuff. But here's the thing — none of that really matters if the platform underneath is running a version that stopped getting security patches months ago. So keeping your cluster on a supported version isn't really maintenance work — it's a security control. And honestly, it's the first thing I check on any cluster I walk into.

---

### Block 2 — The Threat Clock

**[ON SCREEN]** Slide 2. Two-column layout. Left column: stopwatch icon with "Disclosure clock." Right column: bug icon with "Unpatched debt." A third row underneath shows the inventory icon with "Supply chain."

So let's talk about how this threat clock actually works. The Kubernetes security response committee publishes CVE advisories on a public schedule — and yeah, the attackers are reading the same announcements you are, on the same day. As long as your cluster is on a supported minor version, the patches show up alongside the advisory and you can get ahead of it. But the moment your version ages out of support, the advisories keep coming and the fixes just don't. Throw in an outdated kubelet and a runtime that's stuck a couple releases behind, and one freshly disclosed bug can land on a cluster with literally no patched build waiting for it.

---

### Block 3 — Where This Lives in the CKS Exam

**[ON SCREEN]** Slide 3. Two stacked callout cards. The top card is highlighted in the primary accent colour and reads "Cluster Hardening — Update Kubernetes frequently." The card below reads "Cluster Setup — Verify platform binaries before deploying."

Now, the CKS exam is actually pretty explicit about this. If you look under the Cluster Hardening domain, there's a line item called *Update Kubernetes frequently* — and the exam expects you to walk through a kubeadm upgrade end-to-end. And then right next to it, under Cluster Setup, there's *Verify platform binaries before deploying*, which is really just the other half of the same conversation — you trust the binaries you put on the node, and you keep those binaries current. So everything we're going to look at flows out of those two objectives.

---

### Block 4 — Release Cadence and the Support Window

**[ON SCREEN]** Slide 4. Mermaid timeline diagram centred on the slide. Three rows in the "Active patch support" section labelled v1.n-2, v1.n-1, and v1.n. A fourth row in an "Upcoming" section labelled v1.n+1. Caption underneath reads "Three minor releases per year. ~14 months of patch support."

OK so here's the cadence you're actually planning around. Kubernetes ships three minor releases every year — roughly one every four months. Each one gets about fourteen months of patch support, and then it's done. So what you get is a rolling window of three supported minor versions at any given time — the current one, plus the two before it. If you plan your upgrades against that window, a minor bump is just a routine scheduled thing. Ignore it, and the next upgrade ends up being this emergency one that needs to cross multiple minor versions at once — and kubeadm just refuses to do that. So this cadence isn't a suggestion, it's the constraint you're working with.

---

### Block 5 — What an Upgrade Actually Patches

**[ON SCREEN]** Slide 5. Four tiles in a 2×2 grid. Top-left: shield icon, "kube-apiserver." Top-right: lock icon, "Kubelet." Bottom-left: dns icon, "etcd." Bottom-right: precision_manufacturing icon, "Runtime."

And it's worth being concrete about what an upgrade is actually fixing, because the word *patches* sounds kind of abstract. So look at these four boxes. The `kube-apiserver` patch stream is catching authentication and authorization bypasses — the kind of bug where an unauthenticated request reaches an endpoint it really shouldn't. The kubelet patches are catching credential exposure and privilege-escalation paths on the node itself. etcd is shipping fixes for the data store holding every secret and every RBAC binding in your cluster. And the container runtime — which gets pulled in alongside the matching kubelet release — is shipping fixes for container escape paths. So every upgrade you skip means one of these surfaces stays unpatched.

---

### Block 6 — The kubeadm Upgrade Model

**[ON SCREEN]** Slide 6. Mermaid horizontal flowchart spanning the slide. Boxes left to right: control plane → node01 → node02 → "Cluster on n+1." A rule strip underneath shows two icons: "One minor at a time" and "Control plane first."

Now kubeadm enforces two rules here — and these show up on the exam and on every real upgrade I've ever done. First rule — one minor version at a time. So v1.34 to v1.35, totally fine. v1.34 to v1.36 — kubeadm just won't let you do it. Second rule — order matters. Control plane first, then workers, one node at a time. And that order isn't a style thing — it's how the version-skew policy keeps the kubelet inside the API server's supported range. Break either rule and the upgrade either refuses to start, or it leaves you in a configuration that nobody actually supports.

---

### Block 7 — What Breaks if You Skip Upgrades

**[ON SCREEN]** Slide 7. Single column of four warning rows. Top row: warning icon, "Removed APIs." Second row: block icon, "Addon drift." Third row: link_off icon, "Kubelet/CRI gap." Fourth row: gavel icon, "Compliance."

And the cost of just standing still isn't only the unpatched CVEs. Look — every minor version retires some beta APIs and promotes others. So manifests that quietly target something like `extensions/v1beta1` or `policy/v1beta1` will just stop applying one day. Your CNI, your CSI driver, your ingress controller — they drift away from the API surface they were built against, and the addon that worked yesterday suddenly starts logging permission errors. The kubelet and the runtime slide out of their supported skew window, and you get pods failing in ways that are really hard to attribute. And on top of all that, auditors flag unsupported Kubernetes versions on sight — most compliance frameworks treat *out of support* as a finding on its own.

---

### Block 8 — The Safe Upgrade Workflow

**[ON SCREEN]** Slide 8. Mermaid top-down flowchart on the left two-thirds of the slide. Boxes: Read release notes → kubeadm upgrade plan → Drain node → Upgrade binaries → Restart kubelet → Uncordon → Validate. Right-side strip: play_circle icon with "Demo next."

Alright, so here's the workflow we follow every single time, and it's the same script whether you're upgrading a lab or a production cluster. Read the release notes for your target version — look for removed APIs and behaviour changes. Run `kubeadm upgrade plan` to confirm the target version and surface anything you'll have to do by hand. Drain the node you're about to touch so workloads relocate cleanly. Upgrade `kubeadm` first, then `kubelet` and `kubectl`, in that order. Restart the kubelet so the new binary actually takes effect. Uncordon the node to put it back into service. And then validate — node versions, control-plane pod health, and a real workload talking to the API server. That's the model — and that's exactly what we're going to execute live against a kubeadm cluster.

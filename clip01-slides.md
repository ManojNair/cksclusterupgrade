---
marp: true
theme: default
paginate: true
size: 16:9
header: 'Upgrading Kubernetes for Security · Clip 1'
footer: 'CKS · Cluster Hardening'
style: |
  section { font-family: 'Segoe UI', sans-serif; }
  section.title { background: #1f2937; color: #f9fafb; }
  section.title h1, section.title h2 { color: #f9fafb; }
  .tip { background: #fef3c7; border-left: 6px solid #f59e0b; padding: 0.75em 1em; }
  .danger { background: #fee2e2; border-left: 6px solid #dc2626; padding: 0.75em 1em; }
  .primary { background: #dbeafe; border-left: 6px solid #1d4ed8; padding: 0.75em 1em; margin-bottom: 0.75em; }
  .secondary { background: #e5e7eb; border-left: 6px solid #4b5563; padding: 0.75em 1em; }
  code { background: #f3f4f6; padding: 0.05em 0.3em; border-radius: 4px; }
---

<!-- _class: title -->

# Upgrading Kubernetes for Security

## Module: Upgrading Kubernetes for Security · Clip 1 of 3

**Pluralsight · CKS Exam Prep · Cluster Hardening**

<!--
NARRATION (Slide 1 — Title):
Alright, so when people talk about hardening a Kubernetes cluster, most of the
time we jump straight to network policies, RBAC, admission controllers — all
the good stuff. But here's the thing — none of that really matters if the
platform underneath is running a version that stopped getting security patches
months ago. So keeping your cluster on a supported version isn't really
maintenance work — it's a security control. And honestly, it's the first thing
I check on any cluster I walk into.
-->

---

## The Threat Clock

### An old cluster is a published attack surface

- **Disclosure clock** — Public CVEs land on a fixed schedule. Attackers see them the same day you do.
- **Unpatched debt** — Every minor version that ages out of support stops receiving security fixes entirely.
- **Supply chain** — Outdated kubelet and container runtime versions widen the supply-chain blast radius.

<!--
NARRATION (Slide 2 — The Threat Clock):
So let's talk about how this threat clock actually works. The Kubernetes
security response committee publishes CVE advisories on a public schedule —
and yeah, the attackers are reading the same announcements you are, on the
same day. As long as your cluster is on a supported minor version, the
patches show up alongside the advisory and you can get ahead of it. But the
moment your version ages out of support, the advisories keep coming and the
fixes just don't. Throw in an outdated kubelet and a runtime that's stuck a
couple releases behind, and one freshly disclosed bug can land on a cluster
with literally no patched build waiting for it.
-->

---

## Where This Lives in the CKS Exam

<div class="primary">

**Cluster Hardening — *Update Kubernetes frequently***
Walk through a `kubeadm` upgrade end-to-end.

</div>

<div class="secondary">

**Cluster Setup — *Verify platform binaries before deploying***
Trust the binaries you put on the node, and keep them current.

</div>

The upgrade workflow is the single most-tested operational skill in this domain.

<!--
NARRATION (Slide 3 — Where This Lives in the CKS Exam):
Now, the CKS exam is actually pretty explicit about this. If you look under
the Cluster Hardening domain, there's a line item called Update Kubernetes
frequently — and the exam expects you to walk through a kubeadm upgrade
end-to-end. And then right next to it, under Cluster Setup, there's Verify
platform binaries before deploying, which is really just the other half of
the same conversation — you trust the binaries you put on the node, and you
keep those binaries current. So everything we're going to look at flows out
of those two objectives.
-->

---

## Release Cadence and the Support Window

```mermaid
timeline
    title Kubernetes release & support cadence
    section Active patch support (~14 months)
        v1.n-2 : End of life nears : Security fixes stop
        v1.n-1 : Patch support     : Security fixes only
        v1.n   : Current stable    : Features + security
    section Upcoming
        v1.n+1 : Next minor release : Plan upgrade window
```

**Three minor releases per year · ~14 months of patch support · rolling window of 3 supported versions**

<!--
NARRATION (Slide 4 — Release Cadence and the Support Window):
OK so here's the cadence you're actually planning around. Kubernetes ships
three minor releases every year — roughly one every four months. Each one
gets about fourteen months of patch support, and then it's done. So what you
get is a rolling window of three supported minor versions at any given time —
the current one, plus the two before it. If you plan your upgrades against
that window, a minor bump is just a routine scheduled thing. Ignore it, and
the next upgrade ends up being this emergency one that needs to cross
multiple minor versions at once — and kubeadm just refuses to do that. So
this cadence isn't a suggestion, it's the constraint you're working with.
-->

---

## What an Upgrade Actually Patches

|   |   |
|---|---|
| **`kube-apiserver`** Authentication and authorization bypasses | **Kubelet** Credential exposure and node-side privilege escalation |
| **etcd** Data-store fixes — every Secret and every RBAC binding lives here | **Runtime** CRI / container-runtime fixes pulled in by the matching kubelet release |

Every upgrade you skip leaves one of these surfaces unpatched.

<!--
NARRATION (Slide 5 — What an Upgrade Actually Patches):
And it's worth being concrete about what an upgrade is actually fixing,
because the word patches sounds kind of abstract. So look at these four
boxes. The kube-apiserver patch stream is catching authentication and
authorization bypasses — the kind of bug where an unauthenticated request
reaches an endpoint it really shouldn't. The kubelet patches are catching
credential exposure and privilege-escalation paths on the node itself. etcd
is shipping fixes for the data store holding every secret and every RBAC
binding in your cluster. And the container runtime — which gets pulled in
alongside the matching kubelet release — is shipping fixes for container
escape paths. So every upgrade you skip means one of these surfaces stays
unpatched.
-->

---

## The kubeadm Upgrade Model

```mermaid
flowchart LR
    A["Control plane<br/>kubeadm upgrade apply"] --> B["node01<br/>kubeadm upgrade node"]
    B --> C["node02<br/>kubeadm upgrade node"]
    C --> D["Cluster on n+1"]

    classDef cp fill:#1f6feb,stroke:#0b3d91,color:#ffffff;
    classDef wk fill:#238636,stroke:#0f5132,color:#ffffff;
    classDef done fill:#6f42c1,stroke:#3d1f7a,color:#ffffff;
    class A cp;
    class B,C wk;
    class D done;
```

<div class="tip">

- **One minor at a time** — `v1.n` → `v1.n+1` only. No skipping.
- **Control plane first** — workers never run ahead of the control plane.

</div>

<!--
NARRATION (Slide 6 — The kubeadm Upgrade Model):
Now kubeadm enforces two rules here — and these show up on the exam and on
every real upgrade I've ever done. First rule — one minor version at a time.
So v1.34 to v1.35, totally fine. v1.34 to v1.36 — kubeadm just won't let you
do it. Second rule — order matters. Control plane first, then workers, one
node at a time. And that order isn't a style thing — it's how the
version-skew policy keeps the kubelet inside the API server's supported
range. Break either rule and the upgrade either refuses to start, or it
leaves you in a configuration that nobody actually supports.
-->

---

## What Breaks if You Skip Upgrades

<div class="danger">

- **Removed APIs** — Beta APIs your manifests still target disappear without ceremony.
- **Addon drift** — CNI, CSI, and ingress controllers stop matching the API surface they were built against.
- **Kubelet / CRI gap** — Node agent and runtime versions slip outside the supported skew window.
- **Compliance** — Auditors flag clusters running unsupported versions on sight.

</div>

<!--
NARRATION (Slide 7 — What Breaks if You Skip Upgrades):
And the cost of just standing still isn't only the unpatched CVEs. Look —
every minor version retires some beta APIs and promotes others. So manifests
that quietly target something like extensions/v1beta1 or policy/v1beta1 will
just stop applying one day. Your CNI, your CSI driver, your ingress
controller — they drift away from the API surface they were built against,
and the addon that worked yesterday suddenly starts logging permission
errors. The kubelet and the runtime slide out of their supported skew
window, and you get pods failing in ways that are really hard to attribute.
And on top of all that, auditors flag unsupported Kubernetes versions on
sight — most compliance frameworks treat out of support as a finding on its
own.
-->

---

<!-- _class: title -->

## The Safe Upgrade Workflow

```mermaid
flowchart TD
    R["Read release notes"] --> P["kubeadm upgrade plan"]
    P --> D["Drain node"]
    D --> U["Upgrade kubeadm, kubelet, kubectl"]
    U --> S["Restart kubelet"]
    S --> N["Uncordon"]
    N --> V["Validate"]

    classDef plan fill:#0969da,stroke:#0b3d91,color:#ffffff;
    classDef act  fill:#bf8700,stroke:#7d5700,color:#ffffff;
    classDef done fill:#1a7f37,stroke:#0f5132,color:#ffffff;
    class R,P plan;
    class D,U,S,N act;
    class V done;
```

**Next up:** Clip 2 — Demo: Planning and Executing Cluster Upgrades

<!--
NARRATION (Slide 8 — The Safe Upgrade Workflow):
Alright, so here's the workflow we follow every single time, and it's the
same script whether you're upgrading a lab or a production cluster. Read the
release notes for your target version — look for removed APIs and behaviour
changes. Run kubeadm upgrade plan to confirm the target version and surface
anything you'll have to do by hand. Drain the node you're about to touch so
workloads relocate cleanly. Upgrade kubeadm first, then kubelet and kubectl,
in that order. Restart the kubelet so the new binary actually takes effect.
Uncordon the node to put it back into service. And then validate — node
versions, control-plane pod health, and a real workload talking to the API
server. That's the model — and that's exactly what we're going to execute
live against a kubeadm cluster.
-->


# Clip 1 — Importance of Kubernetes Upgrades (Slides)

> Slide deck for the theory clip. Each slide block lists the title, a short visual brief, the bullet copy for the slide, and any Mermaid diagram source. Material Icon names appear inline as `[material:icon_name Label]` placeholders. Swap them for the real Google Material Symbol glyphs at slide-production time. A full icon legend lives at the bottom of this file.

---

## Slide 1 — Title

**Visual brief:** Full-bleed title slide. Large module title centred. Subtitle underneath. A single shield icon to the left of the title.

**On-slide copy**

- **Upgrading Kubernetes for Security**
- *Cluster Hardening · CKS*
- `[material:security Module]`

---

## Slide 2 — The Threat Clock

**Visual brief:** Two-column layout. Left column: a stopwatch icon and a short line about CVE disclosure cadence. Right column: a bug icon and a short line about EOL clusters becoming a permanent attack surface.

**On-slide copy**

- **An old cluster is a published attack surface.**
- `[material:schedule Disclosure clock]` Public CVEs land on a fixed schedule — attackers see them the same day you do.
- `[material:bug_report Unpatched debt]` Every minor version that ages out of support stops receiving security fixes entirely.
- `[material:inventory_2 Supply chain]` Outdated kubelet and container runtime versions widen the supply-chain blast radius.

---

## Slide 3 — Where This Lives in the CKS Exam

**Visual brief:** Two stacked callout cards. Card 1 highlighted in the primary accent colour. Card 2 in a secondary tone.

**On-slide copy**

- **Cluster Hardening — *Update Kubernetes frequently*** `[material:verified Primary]`
- **Cluster Setup — *Verify platform binaries before deploying*** `[material:assignment_turned_in Secondary]`
- The upgrade workflow is the single most-tested operational skill in this domain.

---

## Slide 4 — Release Cadence and the Support Window

**Visual brief:** Mermaid timeline filling the centre of the slide. Caption underneath the diagram.

**Mermaid diagram**

```mermaid
timeline
    title Kubernetes release & support cadence
    section Active patch support (~14 months)
        v1.n-2 : End of life nears : Security fixes stop
        v1.n-1 : Patch support      : Security fixes only
        v1.n   : Current stable     : Features + security
    section Upcoming
        v1.n+1 : Next minor release : Plan upgrade window
```

**Caption copy**

- Three minor releases land per year. Each gets roughly fourteen months of patch support, then nothing.
- `[material:event Cadence]` `[material:update Window]`

---

## Slide 5 — What an Upgrade Actually Patches

**Visual brief:** Four chip-style tiles in a 2×2 grid. Each tile has an icon and a one-line example.

**On-slide copy**

- **`[material:shield API server]`** Authentication and authorization bypasses in `kube-apiserver`.
- **`[material:lock Kubelet]`** Credential exposure and privilege-escalation paths in the node agent.
- **`[material:dns etcd]`** Patch coverage for the data store that holds every secret and RBAC binding.
- **`[material:precision_manufacturing Runtime]`** CRI and container-runtime fixes pulled in by the matching kubelet release.

---

## Slide 6 — The kubeadm Upgrade Model

**Visual brief:** Mermaid flowchart filling the slide horizontally. Two key rules pinned underneath the diagram.

**Mermaid diagram**

```mermaid
flowchart LR
    A["[material:dns Control plane]<br/>kubeadm upgrade apply"] --> B["[material:desktop_windows node01]<br/>kubeadm upgrade node"]
    B --> C["[material:desktop_windows node02]<br/>kubeadm upgrade node"]
    C --> D["[material:task_alt Cluster on n+1]"]

    classDef cp fill:#1f6feb,stroke:#0b3d91,color:#ffffff;
    classDef wk fill:#238636,stroke:#0f5132,color:#ffffff;
    classDef done fill:#6f42c1,stroke:#3d1f7a,color:#ffffff;
    class A cp;
    class B,C wk;
    class D done;
```

**Rule strip underneath**

- `[material:arrow_forward One minor at a time]` v1.n → v1.n+1 only. No skipping.
- `[material:rule Control plane first]` Workers never run ahead of the control plane.

---

## Slide 7 — What Breaks if You Skip Upgrades

**Visual brief:** Single column of four warning rows. Each row has a warning icon and a short label.

**On-slide copy**

- **`[material:warning Removed APIs]`** Beta APIs your manifests still target disappear without ceremony.
- **`[material:block Addon drift]`** CNI, CSI, and ingress controllers stop matching the API surface they were built against.
- **`[material:link_off Kubelet/CRI gap]`** Node agent and runtime versions slip outside the supported skew window.
- **`[material:gavel Compliance]`** Auditors flag clusters running unsupported versions on sight.

---

## Slide 8 — The Safe Upgrade Workflow

**Visual brief:** Mermaid top-down flowchart on the left two-thirds. A single call-to-action line on the right.

**Mermaid diagram**

```mermaid
flowchart TD
    R["[material:menu_book Read release notes]"] --> P["[material:fact_check kubeadm upgrade plan]"]
    P --> D["[material:do_not_disturb_on Drain node]"]
    D --> U["[material:engineering Upgrade kubeadm, kubelet, kubectl]"]
    U --> S["[material:restart_alt Restart kubelet]"]
    S --> N["[material:check_circle Uncordon]"]
    N --> V["[material:task_alt Validate]"]

    classDef plan fill:#0969da,stroke:#0b3d91,color:#ffffff;
    classDef act  fill:#bf8700,stroke:#7d5700,color:#ffffff;
    classDef done fill:#1a7f37,stroke:#0f5132,color:#ffffff;
    class R,P plan;
    class D,U,S,N act;
    class V done;
```

**Right-side strip**

- `[material:play_circle Demo next]` That is the model executed live against a kubeadm cluster.

---

## Material Icons used in this deck

| Slide | Icon name (Google Material Symbols) | Used for |
|---:|---|---|
| 1 | `security` | Title shield |
| 2 | `schedule` | Disclosure clock |
| 2 | `bug_report` | Unpatched debt |
| 2 | `inventory_2` | Supply chain |
| 3 | `verified` | Primary CKS objective |
| 3 | `assignment_turned_in` | Secondary CKS objective |
| 4 | `event` | Cadence caption |
| 4 | `update` | Window caption |
| 5 | `shield` | API server tile |
| 5 | `lock` | Kubelet tile |
| 5 | `dns` | etcd tile (and control plane on slide 6) |
| 5 | `precision_manufacturing` | Runtime tile |
| 6 | `desktop_windows` | Worker nodes |
| 6 | `arrow_forward` | One-minor-at-a-time rule |
| 6 | `rule` | Order rule |
| 6 | `task_alt` | Cluster on n+1 (and validate on slide 8) |
| 7 | `warning` | Removed APIs |
| 7 | `block` | Addon drift |
| 7 | `link_off` | Kubelet/CRI gap |
| 7 | `gavel` | Compliance |
| 8 | `menu_book` | Read release notes |
| 8 | `fact_check` | kubeadm upgrade plan |
| 8 | `do_not_disturb_on` | Drain node |
| 8 | `engineering` | Upgrade binaries |
| 8 | `restart_alt` | Restart kubelet |
| 8 | `check_circle` | Uncordon |
| 8 | `play_circle` | Call-to-action |

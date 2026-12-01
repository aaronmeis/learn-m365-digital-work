# T-Shirt Sized (Small / Medium / Large) Data Center & AI Factory Architectures — TOGAF Prompt Set

Use these prompts inside NotebookLM to analyze, compare, and design **Small**, **Medium**, and **Large** T-shirt sized data center / AI infrastructure architectures grounded in your Obsidian sources, vendor Reference Architectures, and the **TOGAF Framework**.

---

## Baseline T-Shirt Sizing Framing
- **Small (S) — Pilot / Edge / Departmental Pod:** ~8–32 GPUs (1–4 nodes or single rack), air or rear-door heat exchanger cooling, standard enterprise Ethernet or single-switch fabric, single-site/single-tenant.
- **Medium (M) — Enterprise AI Factory:** ~32–256 GPUs (multi-rack pod, e.g., NVIDIA RTX PRO / HGX AI Factory, DGX BasePOD, Intel Gaudi 3 cluster, Cisco AI PODs), 40kW+ racks, high-speed east-west fabric (InfiniBand / 400–800GbE / Spectrum-X), tiered parallel NVMe storage, formal ARB governance.
- **Large (L) — Rack-Scale / Hyperscale / Sovereign AI Factory:** ~256–1,024+ GPUs (e.g., NVIDIA NVL72 / Vera Rubin NVL72 Scalable Units, DSX POD, AMD MI300+ clusters), direct-to-chip liquid cooling, dedicated substation/facility power & water planning, multi-tenant/classified enclave isolation, multi-phase migration & strict compliance governance.

---

## Prompt 1: Cross-Size Comparison & TOGAF Preliminary + Phase A (Architecture Vision)
> Using the TOGAF **Preliminary Phase** and **Phase A (Architecture Vision)**, define a comparative **T-Shirt Sizing Framework (Small, Medium, Large)** for AI Data Center architectures based on all sources in this notebook. Include:
> 1. **Architecture Principles** (Name, Statement, Rationale, Implications) that stay constant across S/M/L vs. principles that change by size.
> 2. **Stakeholder Map & Concerns** (e.g., Executive Sponsor, Facilities/Power, Network/Storage, Security/ARB, FinOps/Sustainability) for S, M, and L.
> 3. A side-by-side **Scope & Capability Summary Table** comparing Small, Medium, and Large across Compute, Intra-node Interconnect, Cluster Networking, Storage, Power/Cooling, Orchestration, Security/Governance, and Environmental Impact (energy, water, carbon).

## Prompt 2: Small (S) Architecture — TOGAF Phases B, C, D & Building Blocks
> Design the **Small (S)** T-shirt sized data center architecture using **TOGAF Phases B (Business), C (Data & Application), and D (Technology)** and the **TOGAF Content Framework**:
> 1. Identify the target business capabilities and AI workloads suited for Small.
> 2. Map **Architecture Building Blocks (ABBs)** to concrete **Solution Building Blocks (SBBs)** from our sources (e.g., NVIDIA RTX PRO AI Factory, single-rack Cisco AI PODs, or edge/departmental deployments).
> 3. Specify the **Technology Architecture (Phase D)** across all 7 stack layers (Compute, Interconnect, Networking, Storage, Power & Cooling, Software/Orchestration, Security/Governance), noting where air cooling vs. rear-door heat exchangers apply and what `NFR-*` targets are realistic.

## Prompt 3: Medium (M) Architecture — TOGAF Phases B, C, D & Building Blocks
> Design the **Medium (M)** T-shirt sized data center architecture using **TOGAF Phases B, C, and D**:
> 1. What business drivers and workload shifts (e.g., multi-team training/fine-tuning, RAG + agentic inference, higher concurrency) justify moving from Small to Medium?
> 2. Map **ABBs → SBBs** using our reference architectures (e.g., NVIDIA HGX AI Factory, DGX BasePOD, AMD Instinct MI300 cluster, Intel Gaudi 3 cluster, IBM Storage Scale Tiers 0–3, Cisco Nexus Hyperfabric).
> 3. Detail the **Phase D Technology Architecture** challenges at Medium scale: east-west fabric topology (rail/fat-tree), storage tiering + KV-cache offload, 40kW+ rack power/cooling transitions, and environmental footprint (energy/water/PUE).

## Prompt 4: Large (L) Architecture — TOGAF Phases B, C, D & Building Blocks
> Design the **Large (L)** T-shirt sized data center architecture (rack-scale / hyperscale / sovereign / classified-ready) using **TOGAF Phases B, C, and D**:
> 1. Map **ABBs → SBBs** using our Large-scale sources (e.g., NVIDIA NVL72 / Vera Rubin NVL72 Scalable Units, NVIDIA DSX POD, Sovereign AI Infrastructure, and GPU Cluster Challenges).
> 2. Address **Phase D Physical & Facility Constraints**: liquid cooling, site power/substation/water requirements (including findings from the Iowa DC Impact Study and environmental impact sources), high-density rack elevations, and multi-tenant or enclave security isolation.
> 3. Identify the critical **Technical Risks & Bottlenecks** unique to Large scale (power delivery, thermal density, collective communication tail latency, supply chain lead times).

## Prompt 5: TOGAF Content Metamodel & Artifacts (Catalogs, Matrices, Diagrams)
> Using the **TOGAF Architecture Content Framework & Content Metamodel**, list the exact **Deliverables, Artifacts (Catalogs, Matrices, Diagrams), and Building Blocks** required to document Small, Medium, and Large data center architectures. Highlight which artifacts are **lightweight/optional for Small**, **standard for Medium**, and **mandatory/rigorous for Large** (including `ADR-*`, `NFR-*`, `RSK-*`, and facility/rack elevation diagrams).

## Prompt 6: TOGAF Enterprise Continuum & Architecture Repository Mapping
> Classify the data center and AI infrastructure assets in this notebook using the **TOGAF Enterprise Continuum** (Foundation → Common Systems → Industry → Organization-Specific across both the **Architecture Continuum** and **Solutions Continuum**) and map where each belongs in the **TOGAF Architecture Repository** (Architecture Landscape, Standards Information Base [SIB], Reference Library, Governance Log, Requirements Repository).

## Prompt 7: TOGAF Phases E & F — Evolution & Migration Path (Small → Medium → Large)
> Using **TOGAF Phase E (Opportunities & Solutions)** and **Phase F (Migration Planning)**, design a phased **Transition Architecture Roadmap** that evolves an organization from **Small → Medium → Large**:
> 1. Perform a **Gap Analysis** between S → M and M → L across all 7 technology stack layers and facility power/cooling.
> 2. Identify **No-Regret / Modular Investments** (e.g., network-first phased paths, liquid-cooling readiness, tiered storage) vs. **Forklift/Stranded-Asset Traps** to avoid.
> 3. Define concrete **Work Packages, Transition States, and Decision Gates** for scaling up.

## Prompt 8: TOGAF Phases G & H — Governance, ARB Review & Change Management
> Using **TOGAF Phase G (Implementation Governance)**, **Phase H (Architecture Change Management)**, and **Requirements Management**, create an **Architecture Review Board (ARB) Governance Checklist** tailored to Small, Medium, and Large data centers:
> 1. Define **Architecture Contracts**, compliance review gates, and waiver criteria for each T-shirt size.
> 2. Include **AI & Sustainability Governance** checks (tenant isolation, API/traffic inspection, PUE/water/carbon thresholds, and FinOps utilization metrics).
> 3. Define the **Phase H triggers** (e.g., rack power exceeding 40kW, new GPU generation like Blackwell → Rubin, regulatory/classification changes) that initiate a new ADM cycle.

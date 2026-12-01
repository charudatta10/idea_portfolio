# GTD Board

Getting-things-done view of the portfolio. Hierarchy: **Area → Project → Idea → Phase → Task**.

- An **Area** is a long-term responsibility domain containing one or more projects.
- A **Project** is an umbrella initiative with an outcome (see `PROJECTS.md`).
- An **Idea** is a catalogue item with a stable ID (see `IDEAS.md`).
- A **Phase** is the idea's position in the status lifecycle: Captured → Exploring → Researching → Designed → Building → Validating → Released (side states: Paused, Archived).
- A **Task** is a checkbox with exactly one next action per idea. Check it off and write the next one.

**Profiles:** [chaito10](https://github.com/chaito10) · [charudatta10](https://github.com/charudatta10)

---

## Area 1 — Artificial Intelligence & Security

### Project P-02 — Generative AI Research Laboratory
- Phase: Researching · Priority: High
- Goal: Develop and evaluate new generative architectures with GPU/FPGA deployment.
- Repos: [charudatta10/PGAN-DNN](https://github.com/charudatta10/PGAN-DNN)
- Task:
  - [ ] Create a research matrix with hypotheses, baselines, datasets and ablations.

**Ideas:**

- **AI-001 — New Mathematical Neural Architecture** · Phase: Exploring
  - [ ] Choose 2–3 mathematical families and define falsifiable benchmark hypotheses.
- **AI-002 — Hybrid Multimodal Generative Neural Network** · Phase: Exploring · Repo: [PGAN-DNN](https://github.com/charudatta10/PGAN-DNN)
  - [ ] Write a minimal architecture specification for two modalities before expanding scope.
- **AI-004 — FPGA Generative AI** · Phase: Researching
  - [ ] Create a reproducible baseline table separating measured results from proposed targets.

**Unassigned ideas (no project yet):**

- **AI-005 — AI Digital Forensics** · Phase: Exploring
  - [ ] Draft an agent event schema and threat model.
- **AI-006 — AI Vulnerability Discovery and Remediation** · Phase: Exploring · Repo: [ctf-training-lab](https://github.com/charudatta10/ctf-training-lab)
  - [ ] Choose a narrow vulnerability class and define a safe evaluation dataset.

---

## Area 2 — Decentralized Computing

### Project P-01 — Decentralized Computing Platform
- Phase: Exploring · Priority: High
- Goal: Reusable networking and distributed compute foundation.
- Repos: [chaito10/banana](https://github.com/chaito10/banana) · [chaito10/minara](https://github.com/chaito10/minara)
- Task:
  - [ ] Define the smallest two-peer QUIC networking and tensor-transfer milestone.

**Ideas:**

- **NET-001 — Banana RFC — P2P Networking Foundation** · Phase: Exploring · Repo: [banana](https://github.com/chaito10/banana)
  - [ ] Write the protocol scope and smallest two-peer demo.
- **NET-002 — Distributed LLM Training and Inference Network** · Phase: Exploring
  - [ ] Decide whether the first milestone is distributed inference or training; avoid combining both initially.
- **NET-003 — Kademlia DHT Tracker** · Phase: Exploring
  - [ ] Specify record types and lookup/announce API.
- **AI-003 — ShardX — Distributed Model Training** · Phase: Designed
  - [ ] Define the first two-node training topology, tensor protocol and smallest end-to-end example.
- **NET-005 — Decentralized Federated Learning** · Phase: Exploring
  - [ ] Define a small two-peer dataset experiment and privacy assumptions.

**Unassigned ideas (no project yet):**

- **AI-007 — Sovereign and Efficient AI Infrastructure** · Phase: Exploring
  - [ ] Write a scope note distinguishing infrastructure research from a deployable product.

---

## Area 3 — Local-first Software

### Project P-03 — Local-first Software Ecosystem
- Phase: Exploring · Priority: High
- Goal: Small, composable, offline-capable developer and agent tools.
- Repos: [chaito10/Nucleus](https://github.com/chaito10/Nucleus) · [chaito10/agent](https://github.com/chaito10/agent) · [chaito10/fileOps](https://github.com/chaito10/fileOps)
- Task:
  - [ ] Choose one vertical slice and keep the agent/tool contract minimal.

**Ideas:**

- **DEV-001 — Minimal Self-hosted AI Coding Platform** · Phase: Exploring · Repo: [agent](https://github.com/chaito10/agent)
  - [ ] Define the smallest vertical slice: inspect repository, propose patch, run tests, show diff.
- **DEV-002 — Nucleus Browser OS** · Phase: Exploring · Repo: [Nucleus](https://github.com/chaito10/Nucleus)
  - [ ] Audit the current Nucleus prototype and define the shell/app boundary.
- **DEV-003 — Lightweight AI Agent Framework** · Phase: Exploring · Repo: [agent](https://github.com/chaito10/agent)
  - [ ] Write a minimal agent contract and one end-to-end tool workflow.
- **DEV-004 — Capsule-like Executable Documents** · Phase: Captured
  - [ ] Research existing implementations and determine whether there is a distinct unmet need.

---

## Area 4 — Knowledge, Learning & Language

### Project P-04 — Digital Knowledge and Education
- Phase: Designed · Priority: High
- Goal: Knowledge, learning, research sharing and verifiable credentials.
- Repos: [chaito10/VidyantInstitute](https://github.com/chaito10/VidyantInstitute) · [charudatta10/link-net](https://github.com/charudatta10/link-net)
- Task:
  - [ ] Freeze Vidyarthi MVP and identify reusable knowledge components.

**Ideas:**

- **EDU-001 — Vidyarthi — Digital Distributed University** · Phase: Designed · Repo: [VidyantInstitute](https://github.com/chaito10/VidyantInstitute)
  - [ ] Freeze MVP scope and separate must-have learning workflows from future DAO/blockchain features.
- **KM-001 — AI Wiki / Digital Garden** · Phase: Exploring · Repo: [link-net](https://github.com/charudatta10/link-net)
  - [ ] Define the note schema, indexing pipeline and first useful search experience.
- **KM-002 — Offline Read-it-later Application** · Phase: Captured
  - [ ] Define capture methods and supported content formats.
- **KM-003 — Weekly Long-Read Curation** · Phase: Captured
  - [ ] Create a simple topic rotation and article quality checklist.
- **SEC-001 — Zero-Knowledge Proof Learning and Prototype** · Phase: Researching
  - [ ] Choose a pedagogical protocol and document its security limitations.
- **NET-004 — Custom Rust Blockchain** · Phase: Exploring · Repo: [minara](https://github.com/chaito10/minara)
  - [ ] Write a decision note comparing blockchain, transparency log and signed database approaches.

**Unassigned ideas (no project yet):**

- **LANG-001 — Minimal Mathematical Language and Script** · Phase: Exploring · Repo: [usgl](https://github.com/chaito10/usgl)
  - [ ] Consolidate the current vowel/consonant inventory and grammar into a versioned specification.

---

## Area 5 — Applied Engineering & Systems

### Project P-05 — Applied Engineering Projects
- Phase: Exploring · Priority: Low
- Goal: Safe, affordable physical prototypes for home and garden use.
- Task:
  - [ ] Prioritize the distiller concept and non-burning garden waste management.

**Ideas:**

- **ENG-001 — Essential Oil and Hydrosol Distiller** · Phase: Exploring
  - [ ] Prepare a safe concept drawing and bill of materials; review pressure and heat hazards.
- **ENG-002 — Garden Waste Management Structure** · Phase: Exploring
  - [ ] Measure the site and select a non-burning waste-management approach.
- **ENG-003 — Small Garden Fireplace Exploration** · Phase: Captured
  - [ ] Reassess feasibility against measured clearances and local safety guidance.

**Unassigned ideas (no project yet):**

- **APP-001 — Decimal Calendar and Clock** · Phase: Building · Repo: [project-tile](https://github.com/charudatta10/project-tile)
  - [ ] Validate conversion rules and test boundary dates, leap years and timezone behavior.
- **EXP-001 — USB Passthrough and Virtualization Experiments** · Phase: Captured
  - [ ] Capture a reproducible test matrix for the USB device and VM configuration.

---

## Weekly review checklist

- [ ] Empty the inbox: every new idea gets an ID and a phase.
- [ ] One next action per idea; completed actions replaced with the next.
- [ ] Cap active Building-phase work at two or fewer (see `ROADMAP.md` guardrails).
- [ ] Promote unassigned ideas into a project, or park them as Captured.
- [ ] Move stalled ideas to Paused; drop dead ones to Archived (IDs are never reused).

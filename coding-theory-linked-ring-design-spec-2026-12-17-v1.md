[Muse · Thu 2026-12-17 · 21:12 PT · overnight build] # Design Spec — Coding Theory: Linked Ring

**System:** The Linked Ring overlay network, from Steven Vann Shoemaker, *Coding Theory — Linked Ring* (v1, 2026-12-17).
**Companion:** *Mathematical Feasibility Analysis* (coding-theory-linked-ring-math-analysis-2026-12-17-v1.md). Every mechanism below carries its analysis verdict; everything the analysis marked UNPROVEN or FAILS AS STATED reappears in §9 as a named engineering risk. Nothing is silently designed around.
**Framing — stated honestly, per Steve's standing rule:** this spec is written under Steve's **ISO 313** framing. ISO 313 / ISO/IEC 313000 is a **Menschee designation, not an ISO-published standard**, and it is labeled that way wherever it appears. The designation names Steve's framework; it claims no standing with the International Organization for Standardization.
**Design rule (Steve's, governing the whole spec):** *Write beside, not over.* The system supplements IPv4 and IPv6; it never replaces, modifies, or depends on modifying them.

---

## 1 · Architecture

The system is an **overlay at the ends**. Between Steve's endpoints, the wire carries ordinary IPv4/IPv6. All private semantics live inside encrypted-or-coded tunnel payloads between endpoints Steve controls, and inside firmware/VMs Steve controls. Five layers, each independently replaceable (hardware- and software-independence is achieved by specifying every layer as protocol states and formats, never as a vendor feature):

| Layer | Name | Function | Analysis verdict |
|---|---|---|---|
| L0 | Underlay | Public IPv4/IPv6, unmodified. Carries tunnels. | — (given) |
| L1 | Pipe Wrapper | Three-stage checked IO at each endpoint, in and out; kill cue. (§3) | FEASIBLE SYNTHESIS |
| L2 | Tunnel & Selector | Endpoint-to-endpoint tunnels; 4-bit private selector demultiplexes up to 16 sub-protocols *inside* the tunnel and on private links. (§2) | ESTABLISHED as multiplexing |
| L3 | Coding & Dispersal | Content coding (codebook layer, §5), striping, (k, n) threshold dispersal, composite reassembly. (§§5–6) | Mixed — see §9 |
| L4 | Carrier & Map | Continuous heartbeat/ping mesh for connectivity observation; DNS dimensional map as rendezvous and control addressing. (§§4, 7) | ESTABLISHED with caveats |

**Endpoints.** Any machine that can run a VM or a user-space process speaking IP: the prototype (§8) uses two VMs on Steve's own machines (the Big Hammer and the office machine are the natural first pair, per the Dec 15 network design). No component requires a specific CPU, OS, hypervisor, or NIC; the spec's conformance test is behavioral (§8.3), not a parts list.

**Addressing.** Each endpoint holds: (a) one or more ordinary underlay addresses (IPv4 and/or IPv6); (b) a Linked Ring node ID (128-bit, self-generated, registered in the DNS map, §4); (c) tunnel keys/state per peer (§5.3 states honestly what protects these).

---

## 2 · Tunnel and selector: packet formats and protocol states

### 2.1 Wire format (between endpoints, over the underlay)

The tunnel rides UDP (Steve's stated preference: no handshakes, no noise; UDP header 8 bytes, minimal) with TCP fallback for paths that filter UDP. Outer packet: standard IPv4 (20-byte header) or IPv6 (40-byte header) + UDP (8) + Linked Ring header + payload + trailer.

**Linked Ring header (inside the tunnel, never exposed as an IP version field on public hops):**

| Field | Bits | Meaning |
|---|---|---|
| SEL | 4 | Sub-protocol selector, values 0–15 (§2.2). This is Steve's version-field idea, relocated to where it can legally live: inside his own packet format. On private point-to-point links running his firmware, SEL semantics MAY additionally be mirrored into the outer version nibble; on public paths it MUST NOT be (public routers drop non-{4,6} nibbles — Analysis §2.2). |
| FLAGS | 4 | Bit 0: FRAG (fragment of a supersized packet). Bit 1: ACK-REQ. Bit 2: CONTROL (carrier/management traffic). Bit 3: reserved, must be zero in v1. |
| STREAM | 16 | Stream identifier (multiplexes conversations within a tunnel). |
| SEQ | 32 | Per-stream sequence number. |
| EPOCH | 32 | Coding epoch: seconds since epoch start (UTC), drives codebook rotation (§5). Both ends compute it from the public clock — synchronization, not secrecy (Analysis §3.3). |
| LEN | 16 | Payload length in bytes. |

Trailer: 32-bit CRC over header + payload (integrity against noise, not against adversaries — labeled as such; adversarial integrity is Open Problem #2).

### 2.2 The selector space — all sixteen values

| SEL | Assignment in v1 |
|---|---|
| 0 | NULL / padding (carrier-only packet) |
| 1 | DATA — coded content, single-packet |
| 2 | DATA-FRAG — fragment of a supersized packet (§2.3) |
| 3 | SHARE — one (k, n) dispersal share (§6) |
| 4 | CONTROL — path switch, parameter change |
| 5 | HEARTBEAT — carrier/ping mesh (§7) |
| 6 | MAP — DNS-map update / rendezvous |
| 7 | DUMP — pipe-wrapper event record (§3.4) |
| 8–14 | Unassigned — reserved for future sub-protocols (Steve's combinatorial headroom, kept empty on purpose) |
| 15 | ESCAPE — the next 8 bits are an extended selector (256 further values) for future use |

### 2.3 Supersized packets

A logical message of arbitrary size is segmented into FRAG packets carrying (STREAM, MSG-ID 32-bit in payload head, FRAG-NO, FRAG-COUNT). Reassembly at the receiving endpoint only; intermediate underlay hops see ordinary small packets (Steve's small-packet preference is preserved on the wire; the supersizing is virtual, at the ends — Analysis §4.2). Reassembly timeout: incomplete messages are discarded and the discard is logged; no partial message is ever delivered upward.

### 2.4 Protocol states (per tunnel)

`DOWN → SYNC (exchange node IDs, epoch alignment) → UP (data) → DEGRADED (heartbeat loss on primary path; striping weights shift, §6.3) → DOWN`. State transitions are driven by the carrier layer (§7), never by timers alone. Path switching (Steve's A→B becomes A→C) is a CONTROL message (SEL=4) naming the new egress path set; the switch takes effect at an epoch boundary so both ends interpret it identically.

---

## 3 · The pipe wrapper (enforcement at the ends)

From Steve's pipe-wrapper note (2026-12-17 20:39 PT), specified. Every byte entering or leaving a Linked Ring endpoint passes three stages in series, in both directions. A stage either passes the traffic (possibly transformed) or diverts it to the dump (§3.4). No stage may be bypassed; the endpoint's underlay interface connects *only* to Pipe 1.

| Stage | Checks (inbound shown; outbound mirrors) |
|---|---|
| **Pipe 1 — Shape** | Parse outer headers; drop malformed, drop non-{4,6} version nibbles, enforce size/rate envelopes per peer, verify tunnel framing (LR header bounds, LEN consistency). Anything unparseable dies here. |
| **Pipe 2 — Standing** | Is this peer known (node ID in the map)? Is the epoch current (±1)? Is SEQ in window (anti-replay)? Is the SEL value assigned? Failures divert to dump with a DUMP record. |
| **Pipe 3 — Combination** | Steve's "extra combination of events the crosser has no knowledge of": a packet is admitted to the inner system only when a *combination* holds simultaneously — e.g., correct peer + current epoch + expected path set + a per-epoch admittance token derived from the shared coding state (§5). The combination is a conjunction: any single element wrong, the packet diverts. Honest note: the token's strength is exactly the strength of the shared state behind it (Open Problem #1); the wrapper's structure is sound defense-in-depth regardless — it forces an intruder to satisfy every stage at once, and it makes failure *visible* (every divert is a record). |

### 3.1 Symmetry
Outbound traffic passes Pipe 3 → Pipe 2 → Pipe 1 with the mirrored checks (egress shape, standing, combination), so a compromised inner process cannot emit unshaped traffic onto the underlay.

### 3.2 The trap
Diverted traffic may optionally be routed to a **watch partition** (Steve: *"if I want to watch it and see who's hacking me, I can go watch it"*) — an isolated VM segment with no route inward, where diverted flows are logged in full for observation. The watch partition can observe; it cannot be used as a bridge (no forwarding interface exists by construction).

### 3.3 The cue
On Steve's cue — a local control action at the endpoint console, deliberately *not* a network message (a network kill command could be forged; a local cue cannot) — the endpoint: (1) halts all tunnel states to DOWN, (2) snapshots pipe buffers and divert logs to the dump store, (3) closes the underlay interface. Restart is manual, from the console, after the dump is reviewed. This is the pull-the-plug, specified.

### 3.4 The dump
Every divert writes a DUMP record (SEL=7 format on the internal bus): timestamp (UTC), stage, reason code, peer claim, first 256 bytes of the offending packet. Dumps are write-once and are themselves triple-written per §6.4 — the evidence of an attack gets the same protection as the archive.

---

## 4 · Combinatorial capability statement (ISO 313 framing; real counts)

Steve's requirement: *"full capabilities for all possible combinations and permutations as allowed in combinatorial theory, across all interfaces."* Below are the spaces the design actually uses, with exact counts and the formulas that generate them. Where an input number comes from Steve's dictation it is marked (S); where it is a protocol constant, (P).

### 4.1 Selector space
- Base field: 4 bits → **16 values** (P). Assigned in v1: 9 (0–7, 15); reserved: 7 (8–14). With ESCAPE extension: 16 + 256 = **272** addressable sub-protocols (P).
- Distance structure around any value: C(4,k) = 1, 4, 6, 4, 1 values at Hamming distance k = 0…4 (P). (This is the true form of Steve's 4↔6 observation: 0100 and 0110 are one of the four distance-1 neighbors of each other.)

### 4.2 DNS dimensional space
Inputs: domains D = **4** (S: menschee.com, Don't Believe Everything You Think, ia-ai.ai, god.rocks) + artstorefronts.com as storefront = 5 addressable roots; bases B = **5** (S: Body, Mind, Soul, IA-AI, iCare); trademarks M = **5** (S: "our trademarks are five"); entry variants V = **4** (P: http/https × www/bare).
- Steve's basic routing patterns: V × D × B = 4 × 4 × 5 = **80** (his count, confirmed arithmetically).
- Trademark subdomains on every domain: D × M = **20** trademark entry points (25 counting the storefront root).
- Topical stacks: let the topic alphabet be T topics (Steve's dictation names, illustratively: frequency, electronics, artwork, things-we-like, bookmarks, rocks, music, world peace, drugs, animal, vegetable, mineral → T = 12 as spoken; the formula is what governs). Ordered stacks of depth d over T topics, order significant (A.B.C ≠ A.C.B): **T^d** names per base per domain. At T = 12: depth 1 → 12; depth 2 → 144; depth 3 → 1,728. Across D × B = 20 base points: depth-3 topical space = 20 × 1,728 = **34,560** distinct names, before trademarks.
- Hard limits (P): each label ≤ 63 octets; full name ≤ 253 octets. A stack of single-word topics (~≤10 chars + dot) fits depth ≤ ~23 within the name limit; the binding constraint in practice is human memorability, not DNS.
- Steve's 1-3-9 pattern, counted honestly: a full mesh of n nodes has n² ordered self/peer views; n = 3 → **9**. It is an observation count, not a redundancy factor (Analysis §4.4); redundancy is counted in §4.4 below.

### 4.3 Codebook space
- Layers: L layers, each layer's book chosen from a library of C books, each use at (page, offset) — the *sequence* space is C^L book-sequences times offset choices. Worked example (illustrative inputs): C = 32 books, L = 12 layers → 32^12 ≈ 2^60 sequences.
- **The ceiling the analysis imposes (must appear wherever this space is advertised):** if every layer is a permutation of the same alphabet, the composite is one permutation; total distinct composites ≤ |S₂₆| = 26! ≈ 2^88.4 for letters, regardless of L (Analysis §3.2). Layers acting on different object classes (letters, positions, books, epochs) enlarge the function class but not past the known-plaintext limit: observed pairs teach the composite directly. The spec therefore treats the codebook layer as **coding** (its name in Steve's title is exact) — format and obscurity — and never as the secrecy mechanism. Secrecy, where required, comes from §6 dispersal (provable) or §5.3's stated options.

### 4.4 Redundancy space
- Crash tolerance: n replicas, majority quorum → tolerates f = ⌊(n−1)/2⌋ crashes. n = 3 → f = 1; n = 4 → f = 1 (with 3-of-4 read quorum); n = 5 → f = 2.
- Byzantine tolerance: n ≥ 3f + 1. f = 1 → n = 4 (Steve's N+4 — adopted for adversarial records); f = 2 → n = 7.
- Dispersal: (k, n) threshold — any k of n shares reconstruct; ≤ k − 1 shares yield zero information (Shannon). Design points: archive (k=3, n=5) across ≥ 3 geographic locations; live-traffic dispersal (k=2, n=3) where latency matters.

### 4.5 Prefix space
Between an IPv6 /45 and a /64 lie 19 bits: **2^19 = 524,288** /64 subnets. In Steve's allocations, low-order prefix bits may be assigned as routing or as code (his dial); the count of code values available in that band is 524,288 per /45, labeled obscurity-grade wherever used (Analysis §4.5).

---

## 5 · Coding, rotation, and shared state

### 5.1 Codebook layer (SEL = 1, 2)
Content passes through the codebook stack defined by the current epoch's parameter tuple: (book sequence, page/offset schedule, cross-map chain). The tuple is a *coding* choice — it determines format. Rotation: the tuple advances at epoch boundaries (default epoch = 1 second, Steve's "rolling by the second"), driven by the public UTC clock so all endpoints change in step without exchanging schedule messages. **What rotation buys:** a moving format; a casual observer sees structure change constantly. **What it does not buy:** secrecy against a recording adversary with known plaintext (Analysis §§3.2–3.4). Both sentences belong to the spec, permanently.

### 5.2 Nano-packets and typing-speed operation
The design point from Steve's dictation: payloads may be as small as one character. Overhead accounting, stated honestly because Steve said he does not care about the price — the spec records it anyway: one character in one tunnel packet costs 20 (IPv4) + 8 (UDP) + 14 (LR header) + 4 (CRC) = **46 bytes of wrapper per 1 byte of content** (IPv6: 66). At human typing speed (~5 chars/s) that is ~230 bytes/s — trivially within any link's capacity, and the striping layer (§6) can pre-position predicted continuations. The cost is real and acceptable at human rates; it would not be acceptable for bulk transfer, which uses FRAG supersizing instead.

### 5.3 Shared state and the key problem (carried in the open)
Endpoints share: node IDs (public), epoch schedule (public), codebook library and tuple schedule (**the sensitive item**), and dispersal parameters. The spec does not pretend the tuple schedule distributes itself. v1 prototype: the schedule is installed by hand, out of band, on Steve's own machines (sneakernet between two VMs he owns — a legitimate bootstrap for a two-node test). Any deployment beyond Steve's physical control requires a key-establishment mechanism; the analysis found none inside the design (Open Problem #1), and conventional key exchange (e.g., ML-KEM, or X25519 hybrid) is listed there as the known-good filler Steve may accept or reject with the tradeoff in front of him. For in-flight content secrecy, the options are stated, not chosen: (a) threshold dispersal (§6) — provable, at striping cost; (b) a standard AEAD cipher inside the tunnel — conventional cryptography, against Steve's stated preference, recorded as available; (c) coding only — obscurity + expiry, labeled as such wherever relied on.

---

## 6 · Striping, dispersal, and replication

### 6.1 Striping (throughput)
Outbound messages are split across the currently-UP paths with weights proportional to measured path capacity (from §7's carrier observations). Mixing: fragments carry (MSG-ID, FRAG-NO) and the receiver reassembles in any arrival order — Steve's "ABC or CBA… they all meet in the middle and return as one composite answer." Where paths are lossy, fragments are erasure-coded: m data fragments + p parity fragments (Reed–Solomon), any m of m + p reconstruct (Analysis §4.3).

### 6.2 Dispersal (the archive-grade path)
Records designated ARCHIVE are split by (k, n) threshold secret sharing (Shamir over GF(2^8) per byte, or an equivalent audited implementation) — default (3, 5) — and the five shares are striped to five destinations across at least three geographic locations (Steve's zones: home machines, GoDaddy projection, Tracy's-house box when it exists, per the Global Configuration direction). Fewer than 3 shares, wherever seized or lost, contain zero information about the record — this is the design's one information-theoretic guarantee, and it is stated at exactly that strength, no further.

### 6.3 Degradation
Carrier loss on a path (§7) reduces its striping weight to zero and raises p (parity) by 1 until the path returns, so a mid-transfer path death loses nothing already sent.

### 6.4 Triple/quadruple write (the ledger rule)
Steve's "deposit in three sources at once," corrected per Analysis §4.4: operational records (logs, dumps, ordinary writes) are written to **3** replicas with 2-of-3 read quorum (crash tolerance 1). Adversarial records (the archive index, DUMP evidence, configuration) are written to **4** replicas with 3-of-4 quorum (Byzantine tolerance 1 — Steve's N+4). A write is acknowledged only when its quorum confirms; a record that cannot reach quorum is queued locally and the queue state is visible at the console — never silently dropped.

---

## 7 · Carrier and connectivity monitoring

Each endpoint emits HEARTBEAT packets (SEL=5) to every peer on a fixed cadence (default 5 s, jittered ±20% to avoid synchronization artifacts), each carrying: sender node ID, epoch, a path nonce, and the sender's current view-vector (which peers it has heard from within the last 3 cadences — the gossip element). Returns build, at each endpoint, a live connectivity matrix: paths up/down, observed routes where the underlay exposes them (traceroute-style probes at low rate fill route detail, with Analysis §4.1's partial-observability caveat displayed, not hidden). The matrix drives §2.4 state transitions and §6.3 degradation. The carrier also carries, by low-rate modulation of inter-heartbeat timing, the CONTROL channel's keepalive signal — capacity budgeted at single-digit bits/second per the square-root-law regime (Analysis §4.1); bulk control uses ordinary SEL=4 packets. The carrier never stops while the endpoint is up: silence from a peer *is* the outage signal.

---

## 8 · Build order — first prototype (two VMs, Steve's machines)

Sequence is strict: each step is testable before the next begins. All steps run on Steve's hardware under his hand; nothing here touches any third party's system.

1. **P0 — Bench tunnel.** Two VMs, one host or two, UDP tunnel per §2.1 with SEL demux (values 0–7 only), no coding. *Test:* move a file; verify with an outside packet capture that the wire shows only standard IPv4/IPv6 + UDP.
2. **P1 — Pipe wrapper.** Implement Pipes 1–2 (shape, standing) both directions; divert-to-dump with DUMP records. *Test:* inject malformed, wrong-epoch, and unknown-peer packets from a third VM; every one must divert and log; none may reach the inner side.
3. **P2 — Pipe 3 + the cue.** Combination admittance; console kill cue per §3.3. *Test:* Steve pulls the cue mid-transfer; verify halt, snapshot, closed interface; restart by hand.
4. **P3 — Carrier.** Heartbeat mesh between the two VMs plus a third observer VM; connectivity matrix display. *Test:* kill one path (host firewall rule); watch DEGRADED transition and recovery.
5. **P4 — Striping + erasure.** Two-path striping with (m + p) fragments. *Test:* drop 30% of packets on one path (netem); message still completes; measure the cost.
6. **P5 — Dispersal.** (3, 5) Shamir split of a test record to five destinations (VMs/folders standing in for locations). *Test:* delete any 2 shares — record reconstructs; hold any 2 shares alone — verify they are indistinguishable from random (statistical sanity check + the theorem).
7. **P6 — Codebook layer + rotation.** Epoch-driven tuple rotation at 1 s; known-plaintext self-test: *the red-team step* — hand the traffic capture and a known message to the test notes and demonstrate, in writing, how much of the composite map the known plaintext reveals. This step exists to keep the system honest about §5.1, not to pass a secrecy bar it does not claim.
8. **P7 — DNS map.** Register node IDs and the 80 basic patterns across the four domains (Steve's zones, his registrar), trademark subdomains per §4.2; verify rerouting of each trademark subdomain to its canonical entry.
9. **P8 — Replication.** Triple-write operational records; quadruple-write the archive index; quorum behavior under one killed replica (crash) and one lying replica (Byzantine, index only).

### 8.3 Conformance (hardware/software independence)
An implementation conforms if it passes P0–P8 behavioral tests, whatever it runs on. The spec's formats (§2.1), states (§2.4), and counts (§4) are the contract; code is replaceable beneath them — write beside, not over, applied to the spec itself.

---

## 9 · Open problems (carried from the analysis — named risks, not footnotes)

1. **Key establishment & entropy (Analysis §5 — the hardest problem).** The design has no internal mechanism to establish shared secret state between endpoints that do not already share it, and its public references (clock, published books) contribute zero secret entropy. *Risk:* any deployment past Steve's physical reach either adopts conventional key exchange (his call, tradeoffs in Analysis §3.5) or operates without in-flight secrecy. **Status: UNPROVEN — blocks any multi-party rollout; does not block the two-VM prototype (out-of-band install, §5.3).**
2. **Adversarial integrity.** CRC detects noise, not enemies. Without a MAC/signature — again conventional cryptography — a active adversary can alter tunnel payloads undetected by the format itself. Pipe 3's combination check mitigates admission, not alteration in transit. **Status: UNPROVEN within the design's no-crypto constraint.**
3. **Active warden.** Against an adversary who normalizes timing, pads packets, and rewrites headers at a choke point, the carrier's covert channel and the selector's obscurity both fail (Analysis §4.1). The system's answer today is path diversity (§6.3); a proof or even a model of survival against a state-level active warden does not exist. **Status: UNPROVEN.**
4. **"Uncrackable" as stated.** FAILS AS STATED for the coding layer (Analysis §3.3, Shannon bound). The spec's standing wording, to be used in any outward description: *the archive's dispersal is information-theoretically secure below threshold; the coding layer is a moving format providing obscurity and operational expiry, not information-theoretic secrecy.* Any stronger sentence requires Open Problem #1 to be solved first.
5. **Public-internet selector.** FAILS AS STATED if read as modifying the wire's version nibble beyond Steve's links; the spec's relocation of SEL inside the tunnel (§2.1) is the repair, and it costs the design the elegance of using the real header. Recorded as a design change forced by fact.
6. **DNS publicity.** The map is public and logged by resolvers (Analysis §4.5). Rendezvous data in DNS must be treated as published data; anything sensitive in the map needs the dispersal treatment or stays out of DNS. **Status: standing constraint, accepted in design.**
7. **Observability limits.** The connectivity map is partial by nature (MPLS, anycast, ICMP filtering). Decisions (§6.3) are therefore made on incomplete information; the failure mode to guard is overconfidence in the map, and the guard is conservative degradation (assume a silent path is down, never assume a seen path is whole). **Status: standing constraint.**

*Prepared for Steve's adjudication. His design, his claims labeled his, the mathematics stated as found. Nothing published, nothing shared.*

© 2026 Menschee LLC · Counterevidence preserved

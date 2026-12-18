[Muse · Thu 2026-12-17 · 21:12 PT · overnight analysis] # Mathematical Feasibility Analysis — Coding Theory: Linked Ring

**Subject:** Steven Vann Shoemaker, *Coding Theory — Linked Ring* (v1, 2026-12-17), his proposed alternative to quantum LWE / Ring-LWE cryptography.
**Commission:** Steve ordered a *mathematical* search, not a word search — every mechanism in the design mapped onto the known mathematics, feasibility judged under mathematical similarity, tested through his primal–dual frame (solve in the primal, transition to the dual, solve, transition back).
**Standing of claims:** Steve's claims are labeled his throughout. His headline claim — *"this supersedes any known crypto known to mankind"* and *"uncrackable because it's uncrackable"* — is **Steve's claim, not a finding of this analysis.** What this document does is say, mechanism by mechanism, what the mathematics actually supports. Steve adjudicates.
**Verdict key:** ESTABLISHED (exists in the literature under another name) · FEASIBLE SYNTHESIS (a new combination of known parts, buildable) · UNPROVEN (needs a proof or a prototype before it can be relied on) · FAILS AS STATED (the claim as worded does not survive; the reason is given, and where a repaired version exists, it is named).

---

## 1 · What LWE and Ring-LWE actually rest on — and the "matroids on matroids" critique

### 1.1 The established ground

**LWE (Learning With Errors, Regev 2005).** Given samples (a, b = ⟨a, s⟩ + e mod q) with a public and random, s secret, and e a small error, recover s. Without the error this is linear algebra — Gaussian elimination, solved in school. The error is the entire hardness: it turns a linear system into a search over a lattice. Regev's reduction shows that solving average-case LWE is at least as hard as solving *worst-case* lattice problems (GapSVP, SIVP — finding short vectors in arbitrary lattices) — originally via a quantum reduction, with classical reductions since established for related parameter regimes. This worst-case-to-average-case structure is the strongest kind of evidence cryptography knows how to offer short of proof: breaking the average instance means breaking *every* instance of a problem mathematicians have failed on for decades.

**Ring-LWE (Lyubashevsky–Peikert–Regev 2010)** moves the same problem into a polynomial ring: samples live in R_q = Z_q[x]/(xⁿ+1), secrets and errors are polynomials. The payoff is efficiency — keys shrink from O(n²) to O(n), multiplication becomes an NTT. The cost is structure: the ring is extra algebra an attacker can also use. **Module-LWE** (the basis of NIST's ML-KEM / FIPS 203, standardized August 2024) interpolates between the two.

### 1.2 Where Steve's critique lands

Steve's Dec 6 position: the lattice is *"matroids on matroids — it's just algebra,"* and a hybrid elliptic + Ring-LWE *"does not give you quantum crypto — you've defeated its purpose."*

**It lands in two places:**

1. **Structured variants have bled before, exactly where the structure was richest.** Subfield attacks (Albrecht–Bai–Ducas 2016; Cheon–Jeong–Lee 2016) broke *overstretched* NTRU-style parameters by descending into subfields of the ring — the algebra offered a smaller problem hidden inside the bigger one. Certain Ring-LWE parameter choices with special moduli have drawn attacks exploiting the ring's automorphisms. The general lesson is real and it is the one Steve is pointing at: *every layer of algebraic structure you add for efficiency is a layer an attacker can also climb.* The field's own migration from Ring-LWE toward Module-LWE is partly a hedge against exactly this.
2. **"It's just algebra" is true of the construction — and the field agrees.** Nobody claims lattices are magic. The claim is narrower: this particular algebra has resisted sustained public attack, and it carries a worst-case reduction. 

**It does not land in three places:**

1. **Lattices are not matroids, and the difference matters to the critique.** A matroid is a combinatorial independence structure (a set system obeying exchange axioms); its lattice of flats is a *geometric lattice*, which is where the two subjects genuinely touch. An LWE lattice is a discrete subgroup of Rⁿ — a Z-module — and its hardness lives in metric geometry (shortest vectors), not in independence axioms. There is no known reduction from SVP to any matroid problem, and no matroid algorithm touches GapSVP. So "matroids on matroids" does not identify a weakness in LWE; it misnames the object. (Ironically, matroids have their *own* rich primal–dual theory — Edmonds' matroid intersection min-max theorem is a true duality result — so Steve's frame is real mathematics; it just isn't the mathematics LWE stands on.)
2. **"Just algebra" does not imply "solvable."** Factoring is just arithmetic; the discrete logarithm is just exponentiation. Hardness in cryptography has never meant "not algebra." It means: no known algorithm, after decades of motivated effort, runs in feasible time. LWE currently satisfies that; so does factoring. The honest statement is that *both* are conjectures supported by failed cryptanalysis — lattice crypto's edge is the worst-case reduction, not a proof.
3. **The hybrid critique inverts the actual reasoning.** Deployed post-quantum key exchange (Chrome, Cloudflare, Signal) runs X25519 + ML-KEM *hybrid* precisely so the connection stays secure if *either* component survives. A hybrid is a belt added to suspenders, not a hole in both. Steve's position — that mixing classical elliptic back in "defeats the purpose" — would be right only if the elliptic half *weakened* the lattice half. It does not; the combiner is designed so an attacker must break both.

**Primal–dual check.** Steve's frame fits this field's own practice better than he may know: the two standard attack families on LWE are literally called the **primal attack** (embed the problem, find the short vector in the primal lattice) and the **dual attack** (work in the dual lattice, distinguish via short dual vectors). The field already solves in the primal, transitions to the dual, and compares. On present evidence neither side yields: the transition is well understood and the hardness survives it — which is exactly the test Steve asked this analysis to run.

**Verdict: LWE/Ring-LWE — ESTABLISHED, and Steve's critique is partly right about structure-risk, wrong as a refutation.** His design must therefore win on a different basis than "the lattice is weak." It does not need the lattice to be weak; it needs its own basis to be strong. That is the harder test, and it is the one the rest of this document runs.

---

## 2 · The four-bit version-field selector

### 2.1 The combinatorics, exactly

The version field is 4 bits: **16 values, 0–15.** In use on the public internet: 4 (0100) and 6 (0110). Steve's observation is arithmetically correct: 4 and 6 sit at **Hamming distance 1** — they differ only in the third bit (010**0** vs 011**0**); bits 1, 2, 4 (0, 1, 0) are shared. The full distance distribution around 0100 is the binomial row C(4,k): **1, 4, 6, 4, 1** — one value at distance 0, four at distance 1 (1100=12, 0000=0, 0110=6, 0101=5), six at distance 2, four at distance 3, one at distance 4 (1011=11). Fourteen values are unused by the public internet. Steve's "flip singly, in pairs, or all three, in rotation" enumerates real subsets of this space — the count is 16, not an adjective.

### 2.2 What the public internet does with the other fourteen

**Established, as Steve's own draft concedes:** a packet arriving at a public router with version nibble ∉ {4, 6} is dropped at parse. This is not a mask-and-pass; forwarding silicon and software branch on the version to select the header parser, and an unrecognized version has no parser. The nibble is also covered by no checksum that would "repair" it — IPv4's header checksum would *detect* a flipped bit, not restore it. So Steve's hypothesis at 21:00 PT — that routers might mask and pass the garbage bits through untouched — does not hold on equipment he does not control. On equipment he *does* control, he is entirely right: the version check is software/firmware logic, and on his own boxes the field can mean whatever his code says it means.

### 2.3 What the selector is, mathematically

A 4-bit demultiplexing field is one of the oldest devices in networking: EtherType (2 bytes, ~thousands of assigned values), IP protocol numbers (8 bits, 256 values), TCP/UDP ports (16 bits). A selector among 16 private protocols on private firmware is **exactly** this device at a smaller width. As *addressing/multiplexing*, it is sound, buildable, and boring — which is a compliment.

As *secrecy*, it carries almost nothing: 16 possibilities is 4 bits of key. An observer who suspects the game enumerates all 16 in microseconds; a rotating selector pattern keyed to the UTC second is a pattern over a 16-symbol alphabet — at most 4 bits of uncertainty per packet, and the rotation keystream (the clock) is **public**. UTC tells the adversary the same thing it tells the receiver. The selector can *label* which interpretation applies; it cannot *hide* that an interpretation is being applied, nor which one, from anyone who records the stream and knows the (public) schedule.

**Primal–dual check.** Primal problem: choose the interpretation. Dual problem: the adversary's classification problem — given recorded packets, recover the selector sequence. Because the selector space is 16 and the rotation driver (UTC) is public, the dual collapses to the primal: the adversary solves the same trivial problem the receiver does. **The advantage does not survive the transition — for secrecy. For multiplexing there is no adversary in the problem at all, and it survives trivially.**

**Verdict: ESTABLISHED as a multiplexing/selector device (EtherType and protocol-number precedent); FAILS AS STATED as a secrecy mechanism (4 bits, public rotation driver). On private firmware: FEASIBLE, and the spec uses it as a selector — never as a lock.**

---

## 3 · Codebooks, cross-mapping, and the word "uncrackable"

This is the section Steve ordered run "without flinching," and it is where his design's central claim — *"none of it is encrypted… I'm building an uncrackable code because it's uncrackable"* — meets information theory. The meeting is not a mockery. Parts of his construction are old and honorable. But the claim as stated fails, and this section says exactly where, exactly why, and what the repaired version would have to look like.

### 3.1 Book ciphers: the history is real, and so is the cryptanalysis

Steve's history is right. Book ciphers predate Enigma by centuries: Benedict Arnold's correspondence ran on a book key (Blackstone's *Commentaries*); the Beale ciphers (1820s) keyed to the Declaration of Independence; WWI and WWII field codes ran on codebooks and superencipherment. Enigma was indeed an engineering advance — bigger and faster — over hand systems, not a conceptual leap past them. All of that is ESTABLISHED.

The formal treatment is less kind. A book cipher is a **substitution system whose key is (book, offset convention)**. Its security fails on three measurable grounds:

1. **The key is not random.** Shannon's measure is entropy. English text carries roughly **1.0–1.5 bits of entropy per character** (Shannon's own estimate), against the ~4.7 bits/character a uniform random key stream would carry. A book used as a running key is a low-entropy keystream wearing a long coat.
2. **The running-key cipher — the closest formal relative of Steve's design — is classically broken.** When key text and plaintext are both natural language, the pair can be separated by probable-word and frequency methods (this is textbook cryptanalysis, exercised against running-key systems since the early 20th century). Two English texts XORed/substituted together leak both.
3. **Kerckhoffs's principle (1883):** the system must remain secure when everything except the key is known. A published book — *Moby Dick* — is known. The secret reduces to (page, offset, word-position, hash convention): a parameter space an adversary can enumerate, and one that collapses entirely under a single known plaintext.

### 3.2 Cross-mapping: layering permutations — the group-closure problem

Steve's refinement: codebook A and codebook B need not match; a known alphabet mapping connects them, and *"layer that mapping a few dozen times and every path still resolves A→B."* True — and that is precisely the problem. **Permutations of a fixed set form a group (the symmetric group S_n), and groups are closed under composition.** A composition of a dozen permutations of the alphabet is *one* permutation of the alphabet. A hundred layers is one permutation. The adversary never has to peel the layers, because there is mathematically nothing to peel: the composite map is a single substitution, and a single known plaintext–ciphertext pair of modest length reveals the composite at every observed symbol. Depth of layering adds **zero** key space beyond the size of the group itself: for a 26-letter alphabet, |S₂₆| = 26! ≈ 4.03 × 10²⁶ ≈ 2^88.4 — the ceiling for *any* stack of alphabet permutations, one layer or one thousand. (For comparison, AES-128's key space is 2^128, and simple monoalphabetic substitution is broken in practice at ~2^88 nominal because frequency analysis doesn't search the space — it reads the language through it.)

Where layering *does* add something: if the layers act on *different* objects (letters → positions → books → times) and the choice at each layer is independently secret and frequently changed, the composite is a richer function class than a single substitution. But the known-plaintext point survives every version of it: whatever the composite function is at time t, observed plaintext/ciphertext pairs at time t teach the adversary the composite at time t directly. Layering defends against an adversary who must invert your construction. It does not defend against an adversary who can simply *read the composite off the traffic*.

### 3.3 The one-time pad conditions — the only "uncrackable" information theory recognizes

Shannon (1949) proved perfect secrecy — ciphertext reveals *nothing* about plaintext, against unlimited computation — holds **if and only if** the key is (i) uniformly random, (ii) at least as long (in entropy) as the message, H(K) ≥ H(M), and (iii) never reused. The one-time pad is the unique family meeting the bound, and the bound is a theorem, not an engineering opinion: **any system whose key entropy is smaller than the message entropy leaks, in principle, to an unbounded adversary.** This is the precise sense in which "uncrackable because it's uncrackable" can be true of a system, and the test is mechanical:

| Steve's key material | Uniform random? | Entropy ≥ message? | Never reused? |
|---|---|---|---|
| UTC clock | No — fully public, zero secret entropy | No | N/A (synchronizer, not key) |
| A published book (*Moby Dick*) | No — ~1–1.5 bits/char, and the book itself is public | No | No — same book serves all traffic |
| Cross-mapped book pair | No — composite is one permutation (§3.2) | No — ≤ 2^88.4 ceiling, realistically far less | No |
| Rotation schedule | No — driven by public clock | No | — |

**Conclusion, stated plainly as ordered:** as specified, the coding layer does not meet the one-time-pad conditions, and therefore does not carry information-theoretic secrecy. Its actual protection is of two other kinds, and they should be named by their true names: **obscurity** (the adversary must first realize the scheme and its current parameters — a real but perishable defense, void the moment the scheme is published, as this document publishes it) and **operational expiry** (§3.4).

### 3.4 Speed and expiry: what they defend, and the recorder in the room

Steve's strongest operational argument: *"By the time I pull the information off, it's too late because I've already written it."* This defends the **value** of the information, not its **secrecy**, and the distinction is load-bearing. An adversary who cannot crack the stream in real time can **record it** — storage is cheap, the stream is public-medium — and crack it next year. *Harvest now, decrypt later* is not a hypothetical; it is the stated threat model that motivated the entire post-quantum migration Steve is critiquing. Expiry protects information whose usefulness dies fast *and* whose later disclosure is harmless (a deposit already settled, a position already closed). It does not protect information whose later disclosure harms (identities, locations, the contents of the archive itself). And for the write-once archive, expiry cuts the other way: the archive is meant to be read *forever*, so its protection must survive *forever* — the one job expiry cannot do.

**Primal–dual check.** Primal: hide the message inside layered codebooks. Dual: the adversary's problem given (a) known plaintext fragments, (b) recorded traffic, (c) unlimited time. In the dual, the layering collapses (§3.2), the key entropy is below the Shannon bound (§3.3), and time is unlimited (§3.4). **The secrecy advantage does not survive the transition.** What survives is narrower and real: against a *casual* observer and against *real-time* interception, the stream is opaque. That is a genuine property — it is the property of every code ever fielded before modern cryptography — and it is not nothing. It is just not "uncrackable."

### 3.5 The RSA-analog claim

Steve: *"I could still create a public private key just like RSA"* from cross-mapped codebooks, *"simply not needing any prime numbers."* As stated, this **fails**, for a structural reason: a public/private pair requires a **trapdoor** — a function easy to compute, hard to invert, with a secret that makes inversion easy. RSA's trapdoor is factoring; lattice crypto's is the hidden short basis / secret error. Cross-mapped codebooks are **symmetric**: whatever lets B decode A's message is the same secret that lets B encode to A. Both ends must *already* share the mapping before the first message — which is the key-distribution problem, unsolved by the design and silently assumed away. No composition of shared-secret substitutions manufactures an asymmetry between "what everyone can do" and "what only the key-holder can do." (This is not a verdict against symmetric systems — AES is symmetric and superb — it is a verdict against claiming the asymmetric property without an asymmetric mechanism.)

**Verdicts: Book cipher / running key — ESTABLISHED (historical, and classically broken). Cross-mapped layering as a security multiplier — FAILS AS STATED (group closure; known-plaintext reads the composite). "Uncrackable because it's uncrackable" — FAILS AS STATED against Shannon's bound (key entropy < message entropy, key material public or reused). Speed/expiry — ESTABLISHED as an operational property, FAILS AS STATED as a secrecy property (recording). Public/private key from codebooks — FAILS AS STATED (no trapdoor; symmetric only; key distribution assumed, not solved).**

---

## 4 · The carrier, the overlay, the striping, the triple write, and the DNS layer

Where §3 measured the design's secrecy claims and found them short, this section measures its *communications* claims — and here the ground is much firmer. Most of what Steve describes in this half of the design exists, works, and in two cases can be *upgraded* into mechanisms with real proofs.

### 4.1 The never-stopping carrier and content as modulation

*"A continuous broadcast — blip, blip, blip — content riding on top as a small signal on a steady wave, like bubbles on the ocean."* This is, literally, the founding idea of radio: a carrier wave, information imposed by modulation (AM/FM/PM). On packet networks its relatives are named and studied:

- **Covert channels** (Lampson 1973): any channel that moves information in ways the system's design didn't intend — timing channels (modulating *when* packets leave), storage channels (modulating header fields, packet sizes, ordering). Steve's blip-modulation is a timing/size covert channel over his own heartbeat stream. The field's central result applies: **covert capacity is small.** Timing channels on real networks sustain bits-to-tens-of-bits per second reliably; the theoretical ceiling under a watchful warden is harsher still — the **square-root law** of covert communication (Bash, Goeckel, Towsley 2013): in n channel uses, only O(√n) bits can pass with arbitrarily low detection probability. Covertness and throughput trade against each other by theorem.
- **Heartbeat / connectivity monitoring:** ICMP echo trains, BGP keepalives, gossip membership protocols (SWIM), and path observation via traceroute/paris-traceroute are all standard. Steve's "the ping returning shows every place it touched" is the traceroute principle — with the honest caveat that modern paths are only *partially* observable: MPLS tunnels hide hops, ICMP is rate-limited and deprioritized, anycast makes "the path" a moving target. He gets a good map, not a complete one.
- **Simmons' prisoners' problem (1983)** is the formal frame for the whole carrier idea: two parties communicating under a warden who reads everything and may be *active* (able to modify traffic). Against a *passive* warden, low-rate covert signaling works. Against an *active* warden — one who normalizes packet timing, pads sizes, rewrites headers — unkeyed covert channels die. What survives an active warden is exactly what Steve wants to avoid: keyed (i.e., encrypted/authenticated) signaling indistinguishable from noise.

**Primal–dual check.** Primal: hide content in the carrier's modulation. Dual: the warden's detection problem. At low rate and against a passive warden, the advantage survives — this is a theorem-backed regime, not a hope. At bulk rate or against an active warden, it does not. **Verdict: ESTABLISHED (covert/timing channels, modulation, heartbeat monitoring) — feasible and real at blip scale; UNPROVEN at anything like bulk throughput; the "nobody would ever know" framing holds only in the passive-warden, low-rate corner.**

### 4.2 The overlay: A-to-B black box, supersized packets, dynamic switching

*"Run a VM that treats the internet as a transport stack… stitch multiple packets into supersized packets of any size… A to B in a black box, switch A to C by my logic."* Every element is deployed technology: encapsulation/tunneling (IP-in-IP, GRE, VXLAN), VPNs (WireGuard, IPsec), onion routing (Tor — dynamic path switching as a product), application-layer chunking and reassembly (every file transfer protocol ever), multipath transport (MPTCP, QUIC connection migration — switching endpoints mid-stream is standardized). The overlay inherits the underlay's properties, which cuts both ways: it gains the internet's reach and loses nothing — but it also *depends* on the underlay's headers being ordinary at every public hop. That is why the design's own §3 answer is the only workable one: **private semantics live inside the tunnel payload, between Steve's endpoints; the wire format between them is standard IPv4/IPv6.** Inside the tunnel he can define "IPv22" freely — it is payload, not a header the world must parse. Stated that way, the claim "works with IPv4 and IPv6 as they exist" is exactly right, and "independent of hardware and software" is right at the protocol level: the spec can be implemented on anything that speaks IP.

**Verdict: ESTABLISHED (overlay/tunneling/multipath precedent throughout) and FEASIBLE SYNTHESIS as assembled — the design's strongest structural claim.**

### 4.3 Striping: network coding, dispersal, and the one place real secrecy is available

*"Stripe it across all dimensional spaces… some to Canada, some to Mexico… they all meet in the middle and return as one composite answer."* Three distinct established fields live here:

1. **Network coding (Ahlswede, Cai, Li, Yeung 2000)** — a genuine field with a genuine theorem: for multicast, the achievable rate equals the min-cut, and *linear* codes suffice to achieve it (Li–Yeung–Cai 2003; Koetter–Médard's algebraic frame). Intermediate nodes mixing packets (random linear network coding) provably beats store-and-forward on lossy, multi-path topologies. Steve's instinct that striping + mixing outperforms single-channel sending is a published result, not a metaphor.
2. **Information dispersal (Rabin 1989)** and **erasure coding** (Reed–Solomon as in RAID-6, fountain codes/LT/Raptor): split data into n fragments, any k reconstruct. This is the mathematics of his "meet in the middle as one composite" — with exact parameters (n, k) and exact failure tolerance (n − k losses).
3. **Secret sharing (Shamir 1979; Blakley 1979)** — and this is the section's most important sentence for Steve's whole design: a (k, n) threshold scheme splits a secret into n shares such that **any k reconstruct it and any k − 1 shares reveal *zero* information about it — provably, in Shannon's sense.** No computational assumption, no speed, no obscurity: information-theoretic security, the real "uncrackable because it's uncrackable," available off the shelf since 1979. If the content is dispersed by threshold sharing rather than merely sliced, then no single path, country, or seized server holds anything — Steve's geographic intuition ("no adversary can move against all three sources simultaneously") becomes a *theorem about fewer-than-k sources*, not a hope about simultaneity. Slicing alone (RAID-0 style) does **not** have this property — a slice is a readable fragment. Sharing does. The upgrade from slicing to sharing is one design decision, and it converts the weakest claim in the document into the strongest mechanism in it.

**Primal–dual check.** Primal: reconstruct from k shares. Dual: adversary holding k − 1 shares. The advantage survives the transition *perfectly* — the dual problem is provably empty. This is the only mechanism in the design of which that can be said without qualification, and it can be said only in the threshold-sharing form.

**Verdict: Striping for throughput/resilience — ESTABLISHED (network coding, MPTCP, erasure coding). Dispersal as secrecy — FAILS AS STATED if it is mere slicing; ESTABLISHED and information-theoretically sound if implemented as (k, n) threshold secret sharing. The spec adopts the sharing form and says so.**

### 4.4 Triple redundancy, 3-6-9, and what quorum mathematics actually requires

Steve's pattern: three people, each holding their own view plus views of the other two — 3, then 6, then 9 — generalized as triple redundancy giving error detection and correction, "full connectivity at N+3 or N+4 despite failures at N."

The established mathematics:

- **Triple modular redundancy** (von Neumann 1956, *Probabilistic logics*): three replicas + majority vote tolerates **one** faulty replica. This is the true core of Steve's 3.
- **Crash faults:** with quorum replication, n = 2f + 1 replicas tolerate f crash failures (majority quorums intersect). Three replicas tolerate one crash; the deposit written to 3 sources survives any 1 loss, and any 2-of-3 reads agree.
- **Byzantine faults** (adversaries, not accidents — Lamport's generals, 1982; PBFT, Castro–Liskov 1999): the bound is **n ≥ 3f + 1**. Three replicas tolerate **zero** Byzantine faults; tolerating one liar takes **four**. Here Steve's own "N+3 or N+4" phrasing brushes the truth: his N+4 is the Byzantine-correct number, his N+3 is the crash-correct number. The 3-6-9 pattern counts *views* (each of 3 nodes sees 3 states: self + 2 peers = 9 ordered observations) — a real count of a full mesh's observation space, but views are not votes: 9 observations do not outvote a liar; 4 replicas with 3-of-4 quorums do.
- **Error-correcting codes proper** (Hamming; Reed–Solomon; LDPC): redundancy with distance d detects d − 1 errors and corrects ⌊(d−1)/2⌋ — the exact, quantified version of "redundancy as error correction." Triple repetition is the distance-3 code: detects 2, corrects 1.

**Primal–dual check.** Primal: keep the record despite failures. Dual: adversary chooses which replicas to kill or corrupt. Crash adversary: advantage survives at 3. Byzantine adversary: fails at 3, survives at 4 with quorums — Steve's N+4 instinct is the mathematically right one, and the spec adopts 4-way write for adversarial records, 3-way for crash-only records.

**Verdict: ESTABLISHED with one correction — triple redundancy corrects one *crash* fault; one *Byzantine* fault requires four replicas (3f + 1). Steve's "N+4" is right where it matters most.**

### 4.5 The DNS dimensional layer

Steve's DNS structure — 4 domains, every trademark a subdomain on every domain, entry variants (scheme × www/bare) multiplying routes, extended stacks X.Y.Z where order matters (A.B.C ≠ A.C.B), topics over the five bases, IPv6 prefix length (/45 vs /64) as a routing-vs-code dial — maps onto reality as follows:

- **As addressing, it is sound and the counts are real** (the spec's §4 enumerates them): DNS labels ≤ 63 octets, full names ≤ 253; ordered stacks over a topic alphabet of size t at depth d give t^d distinct names — permutations with repetition, exactly the set-theoretic composition Steve describes. His Bluetooth analogy is structurally fair: a piconet is 1 master + up to 7 active slaves, hierarchy by role — a small rooted tree, as a DNS subtree is a rooted tree.
- **As a data channel, it is a known technique with a known name — DNS tunneling** (iodine, dnscat2; a staple of both red teams and malware) — and an honest property: **DNS is a public medium.** Queries pass through resolvers that log them; anything encoded in labels is visible to every resolver on the path. DNS can be a control map and a rendezvous system; it cannot be a secrecy layer. Steve's design mostly asks it to be a map — that use is fine.
- **The ambush property** (watch GoDaddy's zone-update cadence, replace on the next update) is real only inside zones Steve controls — which his four domains are. Within his own zones, scheduled/observed republication races are an operational trick about *his own* records; aimed at anyone else's zone it would require write access he does not have. As stated for his own domains: feasible, minor.
- **Prefix length as code space:** the 19 bits between a /45 and a /64 are 2^19 = 524,288 distinct /64 subnets — using low-order prefix bits as data instead of routing is a known address-embedding trick, workable inside his own allocations, invisible-to-hostile only in the obscurity sense of §3.

**Verdict: ESTABLISHED as addressing/rendezvous (with real, countable combinatorics); ESTABLISHED as a data channel under the name DNS tunneling, with the standing warning that DNS is public and logged; the ambush mechanic is FEASIBLE only within Steve's own zones.**

---

## 5 · The primal–dual synthesis, and the verdict table

Steve's Kilter test — solve in the primal, transition to the dual, solve, transition back — turns out to be a good instrument for this design, because the design is really two designs wearing one coat, and the test separates them cleanly:

- **The communications design** (overlay, selector-as-multiplexer, striping, dispersal, triple/quadruple write, carrier monitoring, DNS map) passes the test almost everywhere. Its duals are the standard failure/adversary models of distributed systems, and against those models its mechanisms are the field's own answers. Where Steve's counts were off, they were off by one in an instructive direction (Byzantine needs 4, not 3 — his own N+4).
- **The secrecy design** (no encryption; security from selector rotation, layered codebooks, speed, and expiry) fails the test at every joint. In the dual — recorded traffic, known plaintext, unlimited time, public clock, published books — each mechanism collapses to a named, weaker thing: the selector to 4 public bits, the layers to one permutation, the speed to a recording, the expiry to a hope about the adversary's patience. And Shannon's bound stands over all of it: key entropy below message entropy means leakage in principle, full stop.

The repair is not exotic, and it does not require Steve to surrender the design's character. The one mechanism that passes his own test perfectly — threshold secret sharing — is *already in his design* in embryo (the striping, the three sources, the geographic spread). Strengthened to (k, n) sharing, it gives the archive the information-theoretic protection he wants for the part of the system that must last forever. For traffic in flight, the honest options are the standard ones (a modern AEAD cipher inside the tunnel — which is encryption, and he may reject it, but then the spec must record that in-flight secrecy rests on obscurity + expiry, in those words), or OTP-grade key material for the small fraction of traffic that truly needs it, accepting the key-logistics cost Shannon imposes. What the mathematics will not permit is the middle claim: secrecy without entropy. There is no third thing.

### Verdict table (summary; reasoning in §§1–4)

| # | Mechanism (Steve's term) | Known mathematics | Verdict |
|---|---|---|---|
| 1 | LWE is "matroids on matroids," therefore weak | LWE/Ring-LWE hardness = worst-case lattice problems (GapSVP/SIVP); matroids are a different structure | Critique FAILS AS STATED as refutation; lands as structure-risk caution (subfield attacks on overstretched variants are real) |
| 2 | Hybrid elliptic + Ring-LWE "defeats the purpose" | Hybrid combiners require breaking both components | FAILS AS STATED (inverts the design intent) |
| 3 | 4-bit version field as 16-protocol selector | EtherType / protocol-number demultiplexing; 16 values, 4↔6 at Hamming distance 1 | ESTABLISHED as multiplexing; FEASIBLE on private firmware |
| 4 | Selector rotation as secrecy | 4 bits/packet; rotation driver (UTC) is public | FAILS AS STATED |
| 5 | Book ciphers (Moby Dick et al.) | Book cipher / running-key cipher; ~1–1.5 bits/char key entropy; classically broken | ESTABLISHED (exists) — and broken; not a secrecy foundation |
| 6 | Cross-mapped codebook layers multiply security | Permutations form a group; composition collapses to one map; known-plaintext reads the composite | FAILS AS STATED |
| 7 | "Uncrackable because it's uncrackable" | Shannon 1949: perfect secrecy ⇔ key uniform, H(K) ≥ H(M), single use | FAILS AS STATED for the coding layer as specified |
| 8 | Public/private key from codebooks, no primes | Trapdoor requirement; codebooks are symmetric | FAILS AS STATED (key distribution unsolved) |
| 9 | Speed + expiry as defense | Harvest-now-decrypt-later; expiry protects value, not secrecy | ESTABLISHED as operational property; FAILS AS STATED as secrecy |
| 10 | Never-stopping carrier + blip modulation | Covert timing/storage channels; square-root law; Simmons' prisoners | ESTABLISHED at low rate vs passive warden; UNPROVEN at bulk rate / vs active warden |
| 11 | Ping returns map full connectivity | Traceroute/gossip monitoring; partial observability (MPLS, anycast, ICMP filtering) | ESTABLISHED with observability caveats |
| 12 | Overlay VM, A-to-B black box, supersized stitched packets | Tunneling/encapsulation, VPN, Tor, MPTCP/QUIC migration, fragmentation/reassembly | ESTABLISHED; FEASIBLE SYNTHESIS as assembled |
| 13 | Striping across paths/zones, composite reassembly | Network coding (min-cut theorem), multipath, erasure coding | ESTABLISHED |
| 14 | Dispersal so no one source holds the record | (k, n) threshold secret sharing (Shamir 1979) — information-theoretic | ESTABLISHED **in sharing form**; FAILS AS STATED as mere slicing |
| 15 | Triple write = error detection/correction | TMR (von Neumann), Hamming distance, quorum replication | ESTABLISHED for crash faults (corrects 1 of 3) |
| 16 | Triple redundancy vs adversaries; "N+3/N+4" | Byzantine bound n ≥ 3f + 1 (PBFT) | FAILS AS STATED at 3 for Byzantine; ESTABLISHED at 4 — Steve's N+4 is correct |
| 17 | DNS dimensional map; order matters; t^d stacks | DNS hierarchy, label/name length limits, permutations with repetition | ESTABLISHED as addressing; counts real (spec §4) |
| 18 | DNS as data/control channel; update ambush | DNS tunneling (iodine/dnscat2); DNS is public/logged; zone control required | ESTABLISHED as channel (public!); ambush FEASIBLE only in own zones |
| 19 | Prefix-length dial (/45 vs /64) as routing-or-code | Subnetting arithmetic: 2^19 /64s between /45 and /64; address embedding | ESTABLISHED as arithmetic; obscurity-grade as code |
| 20 | Pipe wrapper: 3 checked hops, pull-the-plug cue | Defense-in-depth filtering, air-gap/data-diode patterns, honeypot/tarpit, kill switch | FEASIBLE SYNTHESIS (engineering, not theorem; spec §6) |

### The single hardest problem

**Key entropy and its distribution.** Every secrecy failure above is the same failure wearing different clothes: the design's shared secrets are public (the clock, published books), low-entropy (natural-language text at ~1–1.5 bits/character), or composite-collapsible (permutation layers) — while Shannon's theorem sets the price of true secrecy at key entropy ≥ message entropy, established between the parties *before* the channel opens, by some means the design never specifies. Threshold secret sharing (§4.3) escapes this for *stored* data because the shares themselves are the key material, generated at split time. For *live* traffic the problem returns in full: two endpoints that share nothing secret cannot manufacture secrecy out of public references and speed. Solving key establishment — without quietly reintroducing the conventional cryptography the design sets out to replace — is the open problem on which the whole secrecy half of the design stands or falls. It is carried into the design spec as Open Problem #1, in the open, where Steve can adjudicate it.

*Steve's claim that the design "supersedes any known crypto known to mankind" is recorded as his claim. On the evidence above: the communications architecture is a feasible synthesis of established parts, in two places (threshold dispersal, N+4) better than his draft stated; the secrecy claims do not survive analysis as stated. Both halves of that sentence are the finding.*

© 2026 Menschee LLC · Analysis prepared for Steve's adjudication · Counterevidence preserved · Nothing published

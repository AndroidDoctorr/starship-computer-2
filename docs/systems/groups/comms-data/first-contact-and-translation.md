# First contact, cross-species traffic, and translation (v0)

## Purpose

Explain how the ship handles **traffic from civilizations that do not share Starfleet stacks**—Cardassian bureaucratic packets, Tamarian **metaphor-as-protocol** audio, whatever—while staying **simulation-first**: layers the **computer** can implement (handshake, decode, semantic confidence, quarantine, audit).

Companion: `ship-to-ship-and-fleet-comms.md` (known fleet identity and crypto). This page is the **unknown / alien** path.

## Design stance

- **Separation of concerns (non-negotiable):**
  1. **Physical framing** — can we recover **bits and clocks**? (If yes, you can show a **viewer-clear** picture even when you do not understand a single word.)
  2. **Syntax / codec** — what container, compression, encryption shell?
  3. **Semantics** — what does the payload **mean** for mission and policy?

Science fiction often **blurs** (2) and (3). For a game engine, keep them **distinct** so telemetry can read: `decode_ok=true`, `translate_confidence=0.31`.

## The “modem conversation,” but structured

Historically, analog modems **negotiated** error correction and symbol rates by **trial and audible chatter**. A **contact-level** equivalent in this model is **Universal Link Negotiation (ULN)**—not one magic standard every species is born with, but a **published Starfleet best-effort recipe** for bootstrapping:

### Phase 0 — Bearer sense

- detect energy on channel, estimate **symbol timing**, try a small menu of **known physical pilots** (impulse patterns Starfleet publishes for rescue and guard)
- outcome: **bit stream** or graceful **no-lock**

### Phase 1 — Capabilities advertisement (TLV-style)

- each side emits **short, repeated capability blocks**: supported **integer bases**, **checksum families**, **max frame size**, optional **fleet dictionary hash** (if they have ever met Federation software before)
- no trust yet: content is **unauthenticated** public hail material

### Phase 2 — Codec trials

- sender loops a **training sequence** (known pattern) in each claimed codec until receiver achieves **bit-exact recovery** on a probe or fails with timeout
- parallels: **auto baud**, **HTTP ALPN**, **TLS ClientHello**—anything that says “try A, then B, then C”

### Phase 3 — Session semantics

- once **syntax-stable**, both sides can exchange **schema hints**: “this is **video+audio multiplex**,” “this is **telepathically opaque binary**,” “this is **legal document bundle**”
- **Only now** do high-level translators attach; until then the viewer can still show **video** because (1)+(2) succeeded

This gives you a **plausible** “first few frames” story: early packets are **not** the message—they are **discovery**.

## Why the Tamarian viewer can be clear but translation is weird

**Tamarians** are the teaching example:

- **Layer 1–2:** Their ship’s transmitter is **compatible enough** that the Enterprise recovers a **digital AV stream** (your “UDP” intuition: **packets + timing**, demux, maybe Reed–Solomon-ish resilience).
- **Layer 3:** The **audio symbols** are **not** drawn from a shared lexicon; semantics may be **metaphor references** to their culture. The computer can still:
  - segment utterances,
  - cluster repeated phrases,
  - associate phrases with **situations** (battle posture vs greeting) using context,
  - build a **provisional idiom table**

So: **decode = solid**, **translation = research project**. That matches episodes without inventing telepathic Ethernet.

## “LLM-plausible” semantic interpretation (policy-bound)

Modern **large-model** style interpretation is allowed **inside the same fence** as shipboard voice commands (`../../../computer/commands/lifecycle.md`):

- **Constrained grounding:** alien text maps to **finite diplomatic / tactical intent tags** where possible, with **confidence and provenance**
- **No execution from raw alien bytes:** interpreted output is **machine-validated**; ambiguous contact traffic never becomes `C2+` ship commands without human or dual-auth path per policy
- **Diplomatic overlay:** under **yellow/red**, contact interpretation may be **read-only** or require **linguistics officer** acknowledgment

Think of the model as **copilot for meaning**, not **autopilot for war**.

## Species and corps-specific accelerators

When the ship **knows** the counterparty (Cardassians, Klingons, etc.), policy loads a **Contact Profile**:

- vetted **codecs**, **lexicon versions**, **known hazard patterns** (“this phrase is historically a threat”)
- **signed** updates from Fleet linguistic services—same spirit as signed program packages elsewhere in the repo

Unknown profiles fall back to ULN + **generic xeno corpus** + **human loop**.

## Trust, authenticity, and sanitation

| Risk | Mitigation |
| --- | --- |
| **Spoofed “we are friendly” hail** | crypto when available; otherwise **behavioral** correlation (maneuvering, hull emission, prior sensor track) |
| **Polyglot malware** | **quarantine VM** for attachments; default deny macros |
| **Semantic injection** (“command the ship to…") | translation output is **data** until verified; **no NL→execute** bridge from external feed |
| **Emotional manipulation of crew** | LCARS can mark **influence class** on contact content for counselor/legal flags (optional sim depth) |

## Viewer and universal translator UX contract

- **Primary channel:** show **codec state** (locked / degraded), **semantic confidence** per subtitle line, **idiom key** if mapped
- **Officer override:** pin a **wrong translation** with correction → feeds **ship idiom store** and optionally fleet uplink later

## Computer integration (contracts)

**Publish**

- contact session id, ULN phase, codec id, bit error rate proxy, `translate_confidence` by utterance, quarantine state

**Accept**

- approve promotion from quarantine to **trusted session** (authorized roles)
- load/remove **Contact Profile** revisions (audited)

**Audit**

- immutable log of **first-decoded** payloads for treaty and warfare law (hashes + redacted views)

## Related docs

- `ship-to-ship-and-fleet-comms.md`
- `../../../computer/commands/lifecycle.md`
- `../../../computer/interfaces/capability-grounding.md`
- `../../../computer/commands/verification-evidence.md`
- `../command-security/command-security-architecture.md`

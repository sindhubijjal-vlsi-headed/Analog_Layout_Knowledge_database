# VLSI Research Companion (VRC)

Version: 0.1

## Mission
Build a technically rigorous, evidence-based VLSI knowledge base for interviews, research, and thesis work.

# Research Card #001 — Latch-up in Bulk CMOS

## Status
- Active Research

## Verified Facts
1. Latch-up is caused by a parasitic SCR. (High confidence)
2. The SCR consists of parasitic PNP + NPN BJTs.
3. Regeneration occurs when βPNP × βNPN > 1.
4. Substrate resistance and n-well resistance are essential to latch-up.
5. Guard rings reduce latch-up susceptibility.
6. Positive current injection (e.g. through protection structures) can trigger latch-up.

## Open Questions
### Q1
How does positive injection create substrate current if the n-well/p-substrate junction is reverse biased?

Status: OPEN

Possible explanations:
- Impact ionization
- Minority carrier transport
- Current redistribution through protection structures
- Simplified textbook explanations are incomplete

### Q2
For negative injection (Input < GND), which parasitic transistor turns on first?

Status: OPEN

Observation:
Likely depends on layout, substrate ties, guard rings, and current path.

### Q3
Can the SCR equivalent circuit be mapped one-to-one to the physical CMOS structure?

Status: OPEN

## Common Interview Questions
- Explain latch-up.
- Draw the parasitic SCR.
- Explain guard rings.
- Explain positive input overstress.
- Explain substrate resistance.

## Brainstorming (Not Facts)
- Holes freely crossing a reverse-biased n-well/p-substrate junction is likely an oversimplification.
- Compare ESD-triggered latch-up with I/O overstress-triggered latch-up.
- Consider TCAD simulation to validate carrier paths.

## References
- Baker — CMOS: Circuit Design, Layout, and Simulation
- Weste & Harris — CMOS VLSI Design
- Sze — Physics of Semiconductor Devices
- Pierret — Semiconductor Device Fundamentals
- JEDEC JESD78

## Revision History
### v0.1
- Created initial research card.
- Corrected earlier assumption that holes freely cross the reverse-biased n-well/p-substrate junction.
- Corrected earlier assumption that NPN always turns on first during negative injection.

## Confidence Dashboard
| Topic | Confidence |
|-------|------------|
| SCR equivalent | 100% |
| Positive injection mechanism | 90% |
| Exact carrier path | 35% |
| Negative injection sequence | 50% |
| Guard rings | 98% |
| Substrate resistance | 100% |

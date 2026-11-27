# Pipeline: five stages

```mermaid
flowchart TD
  S1["1 Evaluate current visual usability<br/>1.1 locale, 1.2 calibrate, 1.3 inventory + evaluation"] --> S2["2 List the serious problems<br/>P1..Pn, evidence, severity, baseline metrics"]
  S2 --> S3["3 Three better, strongly different solutions<br/>3.1 benchmark + playbook, 3.2 diverge (problem map each)"]
  S3 --> S4["4 Select a coherent direction, improve every level<br/>4.1 select or optionally synthesize, 4.2 converge, 4.3 raise every level,<br/>4.4 close problems, 4.5 to 4.9 system, build, pixel pass, checks"]
  S4 --> S5["5 Brief defense document<br/>5.1 deliver, 5.2 management report"]
  S4 -. skeleton-level problem found in 4.2 .-> S4
```

## Authority
The skeleton (organization, grouping, navigation model, component set) is free in Stage 3 and in 4.1, and fixed from 4.2, except that 4.2 item 8 may swap individual components inside it.

Precedence when rules collide: (1) the user's brief and pinned constraints, (2) the Commitment and honesty (A4), (3) accessibility and ergonomic floors, (4) the later step over the earlier one, (5) the quieter, clearer, more exact option.

## Traceability
Every problem gets a number (P1..Pn) in Stage 2. Each of the three versions in 3.2 carries a problem map. 4.4 closes every P with evidence. Every decision in 5.2 points to a P-number, or is labeled an identity or brand choice. This is what makes the final report defensible.

## Copy
Microcopy wording may be improved (4.3), never its meaning. Each changed string is listed with before, after, reason and P-number.

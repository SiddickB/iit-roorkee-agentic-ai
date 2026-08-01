README_2
research-claim-rigor-check
By SiddickB, developed in collaboration with Claude (Anthropic).
A Claude Skill that catches a specific, common failure in academic writing: a claim that sounds rigorous, cites the right things, and still doesn't follow from what the underlying methodology actually measures.
Origin
This skill wasn't designed abstractly. It was extracted from a real catch: while drafting a doctoral (DBA) research proposal, a contribution claim stated that a threshold-based readiness score would "directly protect SME and public capital... from digital transformation attempts that would otherwise fail." The proposal's own methodology only measured a self-reported readiness score — it never collected investment return, business outcome, or ROI data anywhere. The claim had quietly drifted from what was measured to what it implied.
That specific catch — construct in, different construct out — turned out to be a repeatable pattern, not a one-off. Tracing it back further found the same drift sitting in the root research question itself, not just its downstream restatements in the abstract and contribution section. This skill generalizes that method: identify the exact claim, trace it to the exact analysis that's supposed to produce it, and check whether the outcome and the confidence language actually match.
Developed in collaboration with Claude (Anthropic) through iterative use on a real document, not designed in the abstract and tested afterward.
What it does
For every claim of a finding, contribution, or effect in a document, the skill walks through:
Identify the exact claim — outcome named, strength of relationship implied.
Find the exact source — which analysis or dataset is this supposed to rest on.
Check the outcome match — does the claim's outcome match what the method actually measures, or has it drifted to an adjacent-sounding proxy?
Check the confidence match — does "causes," "ensures," or "identified" match what a correlational, cross-sectional, or not-yet-run analysis can actually support?
Trace to the root, not just its restatements — a claim usually appears first precisely (in a research question or hypothesis) and again loosely (in the abstract, background, contribution). Fixing the loose copies while leaving the root imprecise re-infects everything downstream.
Cross-reference for consistency — the same claim should be equally hedged everywhere it appears. A correctly-hedged limitations section next to an overclaimed contribution section is itself a defect.
Check the "so what" extension — a practical or policy recommendation built on a finding often needs its own evidence the study doesn't have.
See SKILL.md for the full method and the specific trigger-word list used to find candidate claims.
What it's not
Not a grammar or style checker.
Not a substitute for a fresh, context-free reader — this method still runs on the same context that helped produce the document, so it's much better at catching claim drift (a checkable, structural comparison) than at catching things a genuinely new reader would question on grounds the author never considered. Pair it with an independent review (human or a separate AI session with no prior context) before anything goes to a real reviewer.
Not tested at scale yet. Validated so far against one real academic proposal (18 pages) and three short synthetic test cases (two with deliberately injected overclaiming, one clean control to check for false positives) — all three synthetic cases were classified correctly. Feedback and further test cases are welcome via issues or pull requests.
Usage
Drop the research-claim-rigor-check folder into your Claude Skills directory, or reference SKILL.md directly. Trigger it by asking Claude to check a document for academic rigor, audit it for overclaiming, or stress-test a specific claim — or let it trigger proactively whenever Claude is about to write a finding or contribution sentence in an academic document.
License
MIT — see LICENSE.

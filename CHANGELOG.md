# Changelog

## 2026-12-03

**Technical description aligned with the Max patch** (`FluteCoMa-FinalClean.maxpat`)
- Network structure corrected: one hidden layer of three units (2–3–5), not three hidden layers.
- New Table 2 lists the five MLP outputs and the nine parameters they drive across the Experimental and Musical tracks; the reaction-time ramp (200 ms) is now described.
- Musical track: `retune~` is used only for pitch detection, which drives a 20-voice sawtooth/sine oscillator bank that adds chord tones.
- Stochastic mechanism rewritten: switchable input randomization (a random XY cursor every 200 ms, passed through the learned mapping) plus always-on signal-level micro-variation. The coupling between randomness and the learned mapping is now a point in the paper.
- Removed the claim about perturbing stored gesture coordinates, which the patch does not implement.
- Comparisons A–C and Table 1 updated: the direct-mapping baseline for A still needs to be built; B switches input randomization only.

**Figures and front matter**
- Figures 1 and 3 reduced in size; all four figures have descriptive alt text.
- Removed "New Interfaces for Musical Expression" from the keywords.

**Ethical Standards**
- Removed the paragraph on generative AI use.

**Other**
- Section 6 tightened.

**To do**
- Verify Table 2 (which track each parameter belongs to)
- Overleaf: set the main document to `main.tex` (Menu → Settings) before compiling
- Build the direct-mapping baseline if Comparison A is to be run

## 2026-12-01

**Language and structure**
- Tightened prose throughout: shorter sentences, consistent "we", fewer repeated disclaimers.
- The three uncertainty mechanisms and the contributions are now stated as separate points; the three design considerations in the Discussion are a numbered list.
- Removed the draft note at the end of Section 6 ("A final submission should replace…").
- Renamed Section 6 to "Design Insights and Analytical Questions" and aligned it with Comparisons A/B/C in Section 5.
- Corrected the object name `fluid.mlpregressor~`; Max objects are now set in monospace.
- Research content, arguments and terminology are unchanged.

**References**
- Corrected the title of ref5; completed authors, pages and DOIs for ref3, ref5 and ref6.

**Ethical Standards**
- Added the section before the references, covering funding, conflicts of interest, human participants, the cat recording, and sustainability. It does not count toward the word limit.

**To do**
- Compile and check in Overleaf
- Decide whether to keep ref18 (Xenakis), which is not cited in the text
- Re-check against the NIME 2027 template once it is published on 4 December

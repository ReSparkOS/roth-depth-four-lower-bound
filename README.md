# A depth-four tower certificate for the Behrend lower bound

This is the revised private referee draft for the integer three-term progression-free set lower bound. The construction gives an admissible base-2 coefficient in the interval **2.58568515092 < C* < 2.58568515094**. It is not an upper bound on the size of progression-free sets and does not resolve Erdős Problem #142.

- [Revised proof paper (PDF)](Roth-depth-four-proof-draft-revised.pdf)
- [Editable LaTeX source](Roth-depth-four-proof-draft-revised.tex)
- [Referee revisions patch](Roth-depth-four-proof-draft-referee-revisions.patch), for the original draft
- [Review bundle with both frozen RC1 archives](Roth-depth-four-proof-draft-revised-review-bundle.zip)
- [SHA-256 digests](SHA256SUMS)

The geometry and integer transfer are proved on paper. The frozen Lean package checks numerical comparisons using Lean's native evaluator and includes a separate kernel-checked proof of the real coefficient interval. It is not an end-to-end Lean proof of the integer theorem. The review ZIP contains the replay instructions and retains the upstream attribution.

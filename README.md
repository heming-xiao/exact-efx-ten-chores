# Exact EFX for three agents and up to ten additive chores

**Heming Xiao · Independent Research · Research preprint · 2 December 2026**

Three agents can allocate any finite set of at most ten indivisible chores so that, after deleting any one chore from her own bundle, each agent values the remaining cost at most as highly as the cost of either other bundle. Costs may differ across agents and are arbitrary nonnegative additive real numbers. The result includes ties, zero-cost chores and empty bundles.

The proof gives a reduction valid at arbitrary cardinality. If every instance with k chores permits an EFX allocation in which a person designated in advance receives a cheapest whole bundle by her own valuation, then three-agent EFX exists for every size through k + 3, for k ≥ 2. The six- and seven-chore designated-agent statements are credited to the earlier work cited in the paper. The present project supplies Lean proofs and uses the seven-chore case to obtain the ten-chore result.

## Read and reproduce

The [manuscript](ten_chores_preprint.pdf) and [LaTeX source](ten_chores.tex) include the updated contributions and reproduction statements. The [source archive](ten_chores_lean_reproduction.zip) is the exact input of the independent build. Its embedded paper predates those editorial updates. Both manuscripts state the same theorem and use the same proof.

Extract the source archive into a fresh directory. From its root, run the following with elan, Git and Python 3.10 or newer.

    lake exe cache get
    lake env python verify_lean.py ../ten-chores-clean-run --jobs 2

The package pins Lean 4.36.0 and the library revisions. The final theorem on arbitrary finite labels is `TenChores.exact_efx_finite` in `src/TenExactEFX.lean`. In `src/TenDispatch.lean`, lines 44–47 first choose the designated agent and then obtain an allocation for that agent. An interrupted run can resume in the same output directory with `--resume`.

## Reproduction evidence

Two AI agents divided one reproduction in a separate build environment. One agent rebuilt all 1,183 project modules from source using the pinned upstream dependencies and audited the output. The second compared the manuscript and formal statements. The final build exited successfully. All seven audited declarations depend only on `propext`, `Classical.choice` and `Quot.sound`. [Build result](replay/result.json) · [Lean audit output](replay/TenFullAudit.log)

Section 5 uses a separate exact integer check for its 12 mutual-pair and 32 cycle witnesses. Run `python -I supplement/insertion/check_lower_bounds.py` from the extracted archive to repeat it. [Witness-check output](replay/lower-bounds.log)

## Author contributions and AI disclosure

Heming Xiao initiated and directed the project, oversaw the Lean verification of the six- and seven-chore base cases, and arranged a separate rebuild of the full Lean proof. OpenAI Codex agents developed the mathematical argument, formalized it in Lean, wrote the verification code, and drafted the manuscript. Independent human review of the full proof remains pending.

The [file checksums](SHA256SUMS.txt) include the SHA-256 of the independently rebuilt source archive.

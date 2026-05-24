# my-ppt

This repository contains the minimal material needed to update the
CRISPR-Cas12a group meeting presentation.

## Files

- `CRISPR_Cas12a_组会报告.pptx`
  - Existing presentation from last week.
  - Keep the paper/background section unless the user explicitly asks to
    rewrite it.
- `CRISPR_Cas12a_weekly_update_for_PPT_AI_v2.docx`
  - Main brief for the new weekly update section.
  - Use this as the source of truth for slide content, wording boundaries,
    and suggested visuals.
- `assets/`
  - `bc_all_stage_cards.png`
  - `beiji_stage_cards.png`
  - `bc_all_alphafold_confidence.png`
  - `k93_foldseek_top_hits.png`

## Intended Update

Add or revise the lab-progress section of the existing deck. The core
narrative is:

1. `k93_2770296_1` is the strongest long Cas12a-like candidate and now has
   AlphaFold plus Foldseek structural support.
2. `BC_all` did not yield long Cas12/Cas9 candidates, but produced a
   TnpB/InsQ-like mini-nuclease candidate set with representative
   AlphaFold models.
3. `beiji/polar` completed initial staged seed screening and top10 ORF
   localization; it should be described as a preliminary mini-nuclease-like
   branch pending BLAST/Pfam annotation.

## Wording Boundaries

- Do not claim BC_all or beiji found complete Cas12/Cas9 systems.
- Do not claim AlphaFold or Foldseek proves enzymatic activity.
- For `k93_2770296_1`, use "strong structural support" rather than
  "experimentally validated".
- For beiji, describe the new material as top10 localization and triage,
  not functional annotation.

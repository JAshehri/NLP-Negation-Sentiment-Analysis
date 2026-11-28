# ARTI 501 - Review candidate files (NOT yet approved annotations)

All source IDs and original review texts are preserved. These are AI-proposed annotations, **not student/human-reviewed gold labels**. Students must independently verify and set `annotation_status=Reviewed` only after reviewing each record. The notebook's validation step still determines which records are accepted.

## Copy locations (Google Colab, relative to notebook working directory)

1. `data/diagnostic/diagnostic_annotation_worklist.csv` (30 rows): suggested `gold_sentiment` filled, statuses **Pending**. DIAG_004 `control_text` corrected to `The replacement battery is dependable.`. DIAG_027 and DIAG_030 need special polarity judgment. Label balance is still proposed, not validated.
2. `data/annotated/negation_annotation_worklist.csv` (62 rows): candidate scope, category and relevance filled as **AI suggestions**. All statuses stay **Pending**. False-positive `No` tokens inside a Japanese movie title have `sentiment_relevance=No`; do not count them as confirmed sentiment negation.
3. `data/annotated/all_detected_negation_cues.csv` (796 rows): **unchanged detection log**. Do not delete detector false positives from raw records.
4. `data/results/error_log_for_manual_coding.csv` (163 rows): three **draft** explanations entered in `manual_error_cause`/`notes` for REV_2859, REV_0702 and REV_2474. The remainder is preserved.
5. `archived_predictions/distilbert_diagnostic_predictions_BEFORE_CONTROL_FIX.csv`: **old predictions, archived only**. The changed DIAG_004 control invalidates its saved control prediction. Do NOT copy this archive as new results.
6. `NLP_PROJECT_Minimal_Control_Fix.ipynb`: one-line DIAG_004 control update in the generator. No original notebook cell removed; old cached outputs are not new results.

## Required run order

- Start the patched notebook in Colab, and copy the new worklists to the exact relative paths above **before the review-load cells**.
- The notebook recreates default templates only if missing; it will NOT overwrite a worklist that is already present.
- Review 30 diagnostic labels, especially DIAG_027/030. The notebook's `diagnostic_dataset_final.csv` is generated only once ALL 30 have been individually marked Reviewed with valid binary labels.
- Review all 62 negation cue suggestions. Set `Reviewed` only for sentiment-related cues with a verified valid category and scope. Use `Not Sentiment-Related` or `Ambiguous` for the corresponding other cases.
- Restart + Run All in the updated notebook to regenerate `data/diagnostic/distilbert_diagnostic_predictions.csv` and `data/results/` summaries. Do not use previously cached diagnostic percentages after the DIAG_004 control correction.
- Overall held-out 606-review scores are separate from this diagnostic control correction; do not present draft diagnostic scores as approved evidence.

**Important:** Since both the new worklist and the edited generator must match, use the included patched notebook if using the modified `control_text`. If you prefer your existing notebook unchanged, keep its original control string and do not use the new DIAG_004 change.

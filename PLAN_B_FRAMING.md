# Framing the paper after the full-data results (decide AFTER reading report/REPORT.md)

The paper must report what the full MIMIC-III runs show. Pick the framing that matches Table 4 / 4H,
not the other way round. Never drop a baseline, seed or cohort because it is unfavourable.

## Case A – CT-HTTPS is best (lower mean MSE AND 95% CI excludes 0) in most combinations of Table 4H or 4
Keep the current title. Claims allowed:
- "lower test MSE than six baselines trained on identical patient-level splits in X of 6 combinations";
- name the combinations where it is not better;
- ablations: only components whose effect exceeds the seed-to-seed SD count as "contributing";
- privacy: state that inputs and labels are not transmitted but ARE recoverable (Table 10), and report
  the cost of the defenses (Figs. 12–13). Do not write "privacy-preserving" without this qualification.

## Case B – CT-HTTPS is comparable to (CIs overlap) or worse than simple baselines
The architecture claim is not supported; the study is still publishable as a rigorous evaluation.
Suggested title:
"Does a three-segment split architecture keep ICU data private? A reproducible evaluation of
Transformer–capsule split learning on MIMIC-III"

Contributions in this framing (all supported by the v3 experiments):
1. A leakage-free, reproducible benchmark for heterogeneous ICU vital-sign prediction (patient-level
   splits, strictly past windows, documented cleaning, identical splits for every model), and evidence
   that earlier protocols (window cleared after each label, MSE numbers copied across protocols, unit
   and itemid errors) can change conclusions.
2. A fair comparison of a split Transformer–capsule model (CT-HTTPS) with six centralised baselines in
   an estimation and a forecasting setting, with paired patient-level bootstrap CIs.
3. A threat-model-based privacy evaluation showing that moving the loss to the client does not protect
   labels (exact recovery from the returned gradient with ~10 auxiliary labels) and that per-feature
   autoencoder latents allow reconstruction of raw vital signs; plus the accuracy cost of latent and
   gradient noise defenses.
4. Open code that regenerates every number from logs.

Abstract skeleton (fill with report numbers):
Background – split learning is proposed for privacy-preserving ICU prediction, but accuracy and privacy
claims are rarely tested on identical data and under an explicit threat model. Methods – … (as in v3).
Results – CT-HTTPS reached MSE within ⟦…⟧ of the best baseline (⟦model⟧) …; an honest-but-curious server
recovered labels with R2 = ⟦…⟧ from 10 auxiliary labels and reconstructed raw inputs with R2 = ⟦…⟧;
gradient noise σ = ⟦…⟧ reduced label recovery to R2 = ⟦…⟧ at an MSE increase of ⟦…⟧%.
Conclusions – architectural complexity did not translate into accuracy gains over simple sequence
models; keeping data "on the client" is not a privacy guarantee without formal mechanisms.

Venue fit for Case B: journals that publish rigorous evaluation / negative-result studies and privacy in
health informatics (e.g. Journal of Biomedical Informatics, JAMIA, International Journal of Medical
Informatics, Artificial Intelligence in Medicine, PLOS Digital Health). Check each journal's current
scope and article types before submission.

## What NOT to do in either case
- tune hyper-parameters on the test set or re-run only the losing configurations;
- report the best seed instead of mean ± SD;
- compare with the MSE values printed in the HTTPS paper as if they were measured on the same data.

# AI/ML learning progress log

Paste this file into a new chat to pick up where I left off.

## Setup
- GitHub: `sumanas-ai-ml-tpm/ai-ml-learning` → `week1/` holds the notebook, dataset, README, dashboard image and `index.html` (interactive dashboard)
- Colab working copy: https://colab.research.google.com/drive/1HCsux1q_EJ_solsU2fwRc2AF_W1_gRXr
- Save to GitHub from Colab: File → Save a copy in GitHub → `week1/Week1_Music_Pandas.ipynb`
- Dataset: TidyTuesday Spotify Songs, a January 2020 snapshot (releases up to early 2020). Spotify closed its audio-features API to new apps in Nov 2024, so newer data with these columns is hard to get.

## Status: Weeks 1, 2 and 3 ✅ complete · Next: Week 4 (salary prediction app)
- 🔗 Live dashboards: https://sumanas-ai-ml-tpm.github.io/ai-ml-learning/week1/ · https://sumanas-ai-ml-tpm.github.io/ai-ml-learning/week2/ · https://sumanas-ai-ml-tpm.github.io/ai-ml-learning/week3/

### Week 1 days
| Day | Status |
|---|---|
| Monday: load and inspect | ✅ Done |
| Tuesday: clean | ✅ Done |
| Wednesday: transform | ✅ Done |
| Thursday: visualize | ✅ Done |
| Friday: findings, reflection, README update, GitHub Pages | ✅ Done |

## Key numbers
- Raw: 32,833 rows × 23 columns
- 5 rows missing name/artist → removed
- 4,477 duplicate track IDs on raw data; 4,476 removed after dropping missing rows (one missing-name song appeared twice)
- 28,352 unique songs after cleaning; 28,217 released 1970–2020 are charted
- Top artist (raw, with duplicates): Martin Garrix, 161 tracks; 7 of the top 10 are EDM
- Wednesday: 70% of songs are from the 2010s (19,830); 2020 = 626 songs (data stops Jan 2020)
- 2,616 songs have popularity 0 → why `pd.cut` bins start at -1
- 1970s → 2010s: valence 0.61 → 0.47 (median 0.62 in 2000s → 0.47 in 2010s); length 4.3 → 3.6 min (peak 4.47 in 1980s)
- Genre mix: rock 88.6% of 1970s songs → 6.7% of 2010s; EDM leads the 2010s (23.2%)
- Genres: rap most danceable (0.716), EDM least acoustic (0.077) and highest energy (0.810, n=4,877), rock least danceable (0.519)
- Correlation with popularity is weak for every feature (strongest: duration -0.14), so audio features alone can't predict a hit
- NumPy vs Python loop for z-scores: 33.4 µs vs 5.98 ms → about 179× faster

- Thursday charts: valence flat ~0.6 for 40 years, then drops to ~0.46 after 2010; acousticness 0.30 → ~0.15 by the 1980s; danceability 0.53 → 0.67
- Song length peaks ~4.6 min (late 1980s), falls steeply after 2012 to ~3.25 min (streaming era)
- Popularity-tier box plots overlap almost completely (popular songs slightly lower energy, slightly more acoustic)
- Energy vs loudness: strong positive relationship, same curve for every genre
- Heatmap: strongest pairs are energy ↔ acousticness (-0.55) and danceability ↔ valence (+0.33)
- Energy by genre: rock rises over time (~0.6 → 0.85); pop and rap drift down in the late 2010s; EDM highest and steadiest after 2000; early years jumpy (few songs per year)

## Friday findings (written in the notebook)
1. **Genres shifted:** rock 88.6% of 1970s songs → 6.7% of 2010s; R&B (33.4%) and rap (28.3%) rose in the 1990s; EDM led the 2010s at 23.2%, no genre above 25%.
2. **Popular tracks:** audio features barely predict popularity (strongest correlations: length -0.14, energy -0.10, acousticness +0.09); box plots overlap almost completely. Popularity likely depends on artist fame, marketing and playlist placement.
3. **Energy and danceability by year:** danceability rose ~0.53 (early 1970s) → ~0.67 (2020); energy stayed ~0.6–0.75. By genre, rock's energy climbed ~0.6 → 0.85 while pop and rap drifted down in the late 2010s.

## TPM stories from Wednesday
- **Sample size first:** 70% of data from one decade and a 3-song 1950s group → framed findings "in this dataset" and reported counts beside every average.
- **Knowing when not to build:** popularity correlations ≤ 0.14 → told stakeholders the data can't support a hit-prediction model and named missing signals (artist fame, marketing, playlist placement).
- **Reusable tooling:** wrote `summarize(df, col)` once, reused on 3 metrics (like building a standard dashboard instead of one-off reports).
- **Performance:** vectorized NumPy was ~179× faster than a loop; same result, far less compute.

## TPM stories from Thursday
- **Smoothing:** 3-year rolling mean so leadership reacts to real shifts, not one-year noise.
- **Picture over table:** overlapping box plots made "no strong popularity signal" obvious to non-technical stakeholders.
- **Metric overlap:** heatmap shows which metrics duplicate each other, so a team doesn't track two that say the same thing.
- **Split the view:** one panel per genre revealed opposite trends (rock up, pop/rap down) hidden in the overall average.

## Decisions
- **Anomaly:** one 4-second clip ("Hi, How're You Doin'?", DREAMS COME TRUE, 1989) has tempo 0 and most features 0. Root-caused, flagged and kept.
- **Edge cases:** 25 tracks under 1 minute (interludes, skits, live snippets, ambient). Reviewed and kept: under 0.1% of songs, no effect on results.
- **Pre-1970:** 135 songs kept in the data but not charted (too few per year).
- **Small groups:** 1950s = 3 songs (valence std 0.006), so its averages are ignored. Always show count next to a mean.
- **Mean vs median:** energy median > mean (a few quiet songs pull it down); duration mean > median (a few long songs pull it up).

## Week 1 checklist
- [x] Monday–Thursday notebook sections and all Try-it exercises
- [x] Friday: 3 findings and reflection in the notebook
- [x] Notebook saved to GitHub (`week1/Week1_Music_Pandas.ipynb`)
- [x] `week1/README.md` updated (findings, 179× NumPy, dashboard link)
- [x] Main README: Week 1 → ✅ Complete
- [x] GitHub Pages on → dashboard live

## Optional polish
- Dashboard footer says clips under 30 seconds were removed, but the notebook kept them (25 tracks under 1 min reviewed and kept). Align the wording.

## Next

## Week 2: Loan default classifier ✅
- German Credit data: 1,000 loans, 21 columns, 30% defaulted
- Dropped `personal_status` and `foreign_worker` (responsible AI). One-hot encoded → 44 features.
- Stratified split: 750 train / 250 test. StandardScaler fit on train only.
- Logistic Regression: accuracy 0.736, precision 0.542, recall 0.773, ROC AUC 0.802 (caught 58 of 75 defaults)
- Random Forest (notebook's saved output): accuracy 0.736, recall 0.653, ROC AUC 0.787
- `class_weight="balanced"` raised caught defaults from 40 to 58
- Cost model (missed default = 5x a false alarm): 0.4 costs 133, 0.5 costs 134. Chose 0.5 because 0.4 drops precision to 0.492.
- Quirk: `credit_history_repaid` looks risky only because of its baseline group
- All 7 success criteria met

## Week 2 checklist
- [x] Monday–Friday notebook sections and Try-it exercises
- [x] Goal and success criteria, filled with results
- [x] Findings and reflection in the notebook
- [x] Notebook saved to GitHub (`week2/Week2_Loan_Default_ML.ipynb`)
- [x] `week2/README.md` with goal, criteria, pipeline diagram and results
- [x] Goal and success criteria added to `week1/README.md`
- [x] Main README: Week 2 → ✅ Complete
- [x] `week2/README.md`: Random Forest row now matches the notebook output

## Week 3: Hospital readmissions ✅
Notebook: `Week3_Hospital_Readmissions.ipynb` (Colab; save to GitHub as `week3/Week3_Hospital_Readmissions.ipynb`)
Data: https://archive.ics.uci.edu/static/public/296/data.csv (load with `low_memory=False`)

| Day | Status |
|---|---|
| Monday: load, define target, find the mess | ✅ Done (Dec 21, 2026) |
| Tuesday: clean, choose features, split train/validation/test | ✅ Done (Dec 21, 2026) |
| Wednesday: class imbalance, baseline and XGBoost | ✅ Done (Dec 22, 2026) |
| Thursday: evaluate, pick a threshold, explain with SHAP | ✅ Done (Dec 22, 2026) |
| Friday: findings, reflection, README, GitHub | ✅ Done (Dec 22, 2026) |

### Monday findings
- 101,766 stays × 50 columns, 130 US hospitals, 1999-2008. Each row is a stay, not a patient.
- Target = readmitted within 30 days (`<30`): 11.2%. `>30` is 34.9%, `NO` is 53.9%.
- Baseline "nobody returns" = 88.8% accurate, catches 0. Judge on recall, precision, ROC AUC.
- Missing: weight 96.9%, max_glu_serum 94.7%, A1Cresult 83.3%, medical_specialty 49.1%, payer_code 39.6%, race 2.2%, diag_3 1.4%, diag_2 0.4%, diag_1 21 rows
- A1Cresult blanks labelled "Not tested": 11.4% readmitted vs 9.7-10.0% for tested (correlation, not causation)
- 71,518 unique patients; 16,773 have 2+ stays; the most is 40

### Tuesday findings
- Removed 2,423 stays (1,652 deaths, 771 hospice) → 99,343 stays, 11.4% readmitted
- Dropped weight, payer_code, encounter_id, readmitted (target leakage), examide and citoglipton (one value only)
- Blanks labelled "Not tested" (max_glu_serum) or "Unknown" (race, medical_specialty, diagnoses); none left
- Diagnosis codes (716/748/787) grouped into body systems. Main diagnosis diabetes: 13.1% return; musculoskeletal: 9.5%. "Unknown" is 25% but only 20 stays.
- Age bands → midpoints; 73 specialties → 11; ID codes treated as categories
- Ages 20-30 have the highest rate (14.3%), but 10 patients account for 94 of the 236 quick returns
- 147 features after one-hot encoding
- Split by patient, 60/20/20: train 59,346 stays (11.1%), validation 20,093 (12.0%), test 19,904 (11.7%); 0 patients in both train and test

### Wednesday findings
- Imbalance: 8 stays without a quick return for every one with; both models weight quick returns more
- Validation set, threshold 0.5:
  - Logistic Regression: accuracy 0.662, precision 0.190, recall 0.556, ROC AUC 0.670
  - XGBoost: accuracy 0.657, precision 0.194, recall 0.589, ROC AUC 0.679
- XGBoost catches about 80 more returning stays; the gain is small, so useful signals are probably missing from the data

### Thursday findings
- Thresholds 0.47 to 0.49 met both validation targets (recall 0.60, precision 0.18)
- SHAP: hospital stays in the past year is the strongest signal, followed by discharge to a nursing facility, number of diagnoses and age
- Fairness (validation recall): Caucasian 0.635, African American 0.610; the other groups had only 17 to 44 returns each, too few to judge
- Final test, used once: recall 0.605, precision 0.180, ROC AUC 0.667; caught 1,412 of 2,334 returns, flagged 7,860 of 19,904 stays
- All three score targets met, recall and precision only narrowly; about 4 in 5 flags are false alarms

### Week 3 decisions
- Threshold 0.48, because it leaves some room on both targets
- Continue with XGBoost, because missing a patient matters most
- Remove death and hospice stays (hospice is a judgment call)
- Keep race out of the features, but use it on Thursday to check fairness
- Drop `weight`; keep `A1Cresult` with a "Not tested" group
- Split by patient, so nobody is in both train and test (avoids data leakage)
- Use a separate validation set to pick the threshold (Week 2 compared thresholds on the test set)
- Notebook notes are headed "Key findings", not "TPM stories"

## Next
- [ ] Week 4 of Ruchi's roadmap: salary prediction app (see Ruchi_8_Week_AI_ML_Roadmap.txt)
- [ ] Interview prep: fine-tune the Week 3 reflection answers in your own words
- [ ] Kaggle 5-day GenAI Intensive before Week 5

## 💡 Later: TPM capstone idea
AI Program Health Briefing. Synthetic Slack, Jira and incident data → exec summary, engineering dashboard and 2-minute audio briefing, with LLM-as-judge fact-checking and human review. Build after Week 8.

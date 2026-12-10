# Who Sent It vs. What It Does
### Fingerprint evasion against an ML network intrusion detector (NF-UNSW-NB15-v2)

Final project for **Artificial Intelligence and Security Technology** (인공지능과 보안기술, Chung-Ang University, School of Industrial Security). Chaeeun Kim, 20236576.

## Summary

The midterm showed that a Random Forest separates benign and attack NetFlow records almost perfectly (PR-AUC 0.990), but that `MAX_TTL` + `MIN_TTL` hold 42% of its feature importance. TTL describes the **sending host** (its OS default minus router hops), not the **attack**. The final project tests what happens when an attacker changes that fingerprint.

* **Analysis.** Six "environment fingerprint" features hold **68.2%** of the baseline model's importance: TTL, TCP window, and minimum packet length. The 52 vs 40 byte gap in minimum packet length is exactly the 12-byte TCP timestamp option.
* **Evasion generator.** It applies three levels of protocol-preserving perturbations to attack flows: L1 copies a benign TTL, L2 also copies the TCP stack (window, timestamps), and L3 adds padding and pacing. It only adds or changes values and never removes attack traffic.
* **Collapse.** Copying a benign TTL alone drops Random Forest recall from **0.979 to 0.019** (XGBoost: 0.017). Alerts per day *fall* from 4,038 to 219, while missed attacks rise to 3,902 per 100k flows/day.
* **Defences.**
  * (a) Dropping the 6 fingerprint features keeps clean PR-AUC at 0.990 and recall at 0.977 under L2.
  * (b) Adversarial training covers only what it saw. Trained on L1 only, it reaches 0.394 on L2.
  * (c) A **two-view disagreement flag** (behaviour model says attack, fingerprint model says benign) fires on 95.9% of L2-spoofed attacks and on about 3 benign flows per day.
* **Adaptive attacker (Section 5.6).** This attacker knows both models, can query their scores (up to 200 tries per flow) and controls only its own side of the connection, within 3x its original bytes. On 4,000 stratified test attacks:
  * it evades the baseline RF in a single try (recall 0.016);
  * it lowers the two-view detector from 0.976 to 0.477 recall (evasion flag 0.474), but needs about 102 tries and 2.1x the bytes per flow. Exploits are still caught at 0.86, while one-way Generic floods fall to 0.19;
  * the L1-L3 adversarially trained model keeps 0.965 when attacked directly, and 0.84 when TTL and window may take any value.
* **Proposed service: FlowTruth**, an add-on for network detection and response (NDR) products with three parts:
  1. an evasion stress test for detection models,
  2. a fingerprint-mismatch alert queue for SOC analysts,
  3. detection built on server-response behaviour (45.2% of the behaviour model's importance).

All numbers are printed by `final_analysis.ipynb` (Section 6, "Key numbers"). They refer to the **full dataset** (2,390,275 flows), split 70/15/15 exactly as in the midterm (test set: 358,542 flows).

## Files

| File | Description |
|---|---|
| `final_analysis.ipynb` | **Main notebook** (executed, outputs saved): baseline reproduction, fingerprint analysis, evasion generator, degradation, three defences, adaptive attacker |
| `requirements.txt` | Python packages |
| `NF-UNSW-NB15-v2.csv` | Dataset (440 MB, stored with **Git LFS**) |
| `.gitattributes` | Git LFS setting for the CSV (needed to download the real dataset) |

## Dataset

**NF-UNSW-NB15-v2**: 2,390,275 NetFlow records with 43 features, labelled benign or one of nine attack categories.
Original source: **https://staff.itee.uq.edu.au/marius/NIDS_datasets/** (Sarhan et al., 2021, *Towards a Standard Feature Set for Network Intrusion Detection System Datasets*).
The CSV in this repository is an unmodified copy stored via Git LFS.

## How to view / How to run

**View (no install needed)**
1. Open https://github.com/chaeeun-P/AI_project
2. Click `final_analysis.ipynb`. GitHub renders the notebook with all saved outputs, tables and plots.
3. If GitHub's preview fails to load (large notebooks sometimes time out), use nbviewer: https://nbviewer.org/github/chaeeun-P/AI_project/blob/main/final_analysis.ipynb

**Run** (tested with **Python 3.11**; 3.10-3.11 recommended)
1. Get the code and data:
   1. **Recommended:** download `NF-UNSW-NB15-v2.csv` from the original URL (https://staff.itee.uq.edu.au/marius/NIDS_datasets/) and place it next to the notebook. Clone the code without the LFS file:
      `GIT_LFS_SKIP_SMUDGE=1 git clone https://github.com/chaeeun-P/AI_project.git`
   2. Or pull the CSV from this repository with Git LFS: `git lfs install`, then `git clone https://github.com/chaeeun-P/AI_project.git`. GitHub limits monthly LFS download bandwidth, so this may fail if the quota is used up.
2. `pip install -r requirements.txt`
3. Run all cells (Jupyter "Run All", or `jupyter nbconvert --to notebook --execute final_analysis.ipynb --output final_analysis_run.ipynb`). A full run takes about 7-10 minutes.

* The notebook reads `NF-UNSW-NB15-v2.csv` from the same folder, using a relative path.
* The full CSV is read in 300k-row chunks and concatenated in file order (no sampling), so the split matches the midterm. 16 GB RAM was enough on my laptop.
* Rules followed:
  * `IPV4_SRC_ADDR`, `L4_SRC_PORT`, `IPV4_DST_ADDR`, `L4_DST_PORT`, `Label` and `Attack` are never inputs, leaving 39 numeric features.
  * The data is split 70/15/15, stratified, with `random_state=42`. No resampling is applied.
  * Metrics are PR-AUC, recall, FPR and alerts/day. Accuracy is not used because classes are imbalanced 24:1.

## Limitations

* The data is a 2015 lab dataset (synthetic benign traffic, a small fixed set of attacker hosts).
* Perturbations are applied to NetFlow records, not to replayed packets.
* The evasion generator is a self-built design, so adversarial-training results are optimistic for attacks generated the same way.
* The 12-byte timestamp shift is not propagated into packet-size histogram bins.
* The adaptive attacker is a score-querying random search on a stratified sample of 4,000 test attacks. A smarter (e.g. gradient-guided) attacker could do better; a real attacker without score access would do worse.

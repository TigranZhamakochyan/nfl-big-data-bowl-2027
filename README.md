# Fast Isn't Free: What 10 Hz Combine Tracking Can (and Can't) Tell You

My submission to the **NFL Big Data Bowl 2027** (Open Track), which asks how 10 Hz Combine sensor tracking links to future regular-season performance.

**Kaggle writeup:** [Fast Isn't Free: What Combine Tracking Can and Can't Tell You](https://www.kaggle.com/competitions/nfl-big-data-bowl-2027/writeups/fast-isnt-free-what-combine-tracking-cant-tell)

I linked 463,000 frames of Combine tracking (510 players, 2023–2025 draft classes) to 22.6 million frames of game tracking and these players' NFL snaps.

![Expected-YAC models over-credit fast receivers](figures/fig1_headline.png)

## Findings

1. **Expected-YAC models over-credit fast receivers.** Faster WRs gain no more actual yards after the catch (Spearman ρ = −0.08), but the provided xYAC model expects more from them (ρ = +0.24), so "YAC over expected" penalizes speed (ρ = −0.56, permutation-adjusted p = 0.007, partial ρ = −0.60 controlling for draft pick). At the catch level the penalty is about 0.3 yards per catch per SD of 40 top speed and holds in every season and subsample. A speed-neutral version re-ranks receivers (for example Adonai Mitchell 18th → 7th, Keon Coleman 7th → 18th).
2. **A trust score for every Combine number.** Using repeat attempts, I measured how repeatable each tracking metric is and how many tries it needs to reach 0.8 reliability. 40 top speed is near-perfect (r = 0.99) and stays so within every position group, while the tracked 40 *time* drops to 0.18 within WRs. Most braking and cutting numbers from position drills are noise from a single rep (WR route-cut braking would need about 20 tries).
3. **The skills that win games stay invisible to the drills.** Getting open (WR separation over expected, reliability 0.84) and breaking on the throw (DB post-throw acceleration, reliability 0.68) are stable NFL skills, but no Combine drill metric predicts them. Nothing measured predicts snaps beyond what draft position already does.

The full argument, figures, methods and limitations are in [`writeup.md`](writeup.md).

## Repository contents

| Path | What it is |
|---|---|
| `work.ipynb` | The full analysis, from raw CSVs to every number and figure (Parts 1–8 features and scans, 9–10 YAC analysis and trust scores, 11 figures) |
| `writeup.md` | The writeup, with figures inline |
| `figures/` | The six figures in the writeup |
| `kaggle_submission/` | The text and card image as submitted to Kaggle |
| `requirements.txt` | Python packages used (Python 3.13) |

## Reproducing

The competition data is not included, because Kaggle's rules don't allow redistributing it. To rerun:

1. Download the data from the [NFL Big Data Bowl 2027 competition page](https://www.kaggle.com/competitions/nfl-big-data-bowl-2027/data) and unpack it to `data/nfl-big-data-bowl-2027/`.
2. Install the packages and open the notebook:

```bash
python -m venv .venv
.venv/Scripts/activate      # macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
jupyter notebook work.ipynb
```

The notebook runs end to end and regenerates the figures.

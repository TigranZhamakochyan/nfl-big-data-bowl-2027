# Fast Isn't Free: What 10 Hz Combine Tracking Can (and Can't) Tell You About NFL Receivers

## Why this matters

A few hundredths of a second in the 40 move players up and down draft boards. With every Combine drill now tracked at 10 Hz, we can ask a sharper question than "who ran fastest?": **which Combine numbers can be trusted, and what do they actually buy on Sundays?**

We linked 463,000 frames of Combine tracking (510 players, 2023–2025 draft classes) to 22.6 million frames of game tracking and these players' NFL snaps. Three findings:

1. **Headline: expected-YAC models over-credit fast receivers.** A fast 40 barely changes what a wide receiver does after the catch, but standard expected-YAC (xYAC) models expect more from him. So "YAC over expected" quietly penalizes speed. We show where the bias lives and offer a speed-neutral fix that re-ranks receivers.
2. **A trust score for every Combine number.** From players' repeat attempts we measure how repeatable each tracking metric is and how many tries it would take to believe it. Top speed is nearly perfect; most braking and cutting numbers are noise.
3. **The skills that matter most are real but invisible to the drills.** Getting open (WRs) and breaking on the throw (DBs) are stable NFL skills, yet no Combine drill metric captures them.

---

## 1. Headline: expected-YAC models over-credit fast receivers

**Setup.** For every regular-season WR catch we have actual yards after catch (YAC), the provided expected YAC (xYAC), and "YAC over expected" (actual minus expected). From the Combine tracking we take each receiver's **40 top speed**, his peak speed during the 40. It's measured far more reliably than the 40 time itself (Section 2).

Faster receivers gain **no more actual YAC** than slower ones (Spearman ρ = −0.08 across 48 WRs with 10+ tracked catches). But the xYAC model **expects more** from them (ρ = +0.24). The result is a strong penalty on YAC over expected (ρ = −0.56).

![Figure 1](figures/fig1_headline.png)
*Figure 1. Each dot is a WR (size = catches). Actual YAC is flat across 40 top speed, expected YAC rises, so YAC over expected falls.*

**Is it real?** It surfaced in a blind scan of 20 Combine features × 5 NFL outcomes (97 tests). To guard against luck we used a **permutation test**: shuffle outcomes between players 2,000 times, record the strongest correlation that appears by chance each time, and compare. Chance alone produced |ρ| up to 0.46. This result beat 99.3% of the shuffles (adjusted p = 0.007), and it holds after controlling for draft pick (partial ρ = −0.60). At the catch level (2,857 catches, 69 WRs, standard errors clustered by player), the penalty is **−0.26 to −0.32 yards per catch per standard deviation of top speed**. That figure barely moves when we add catch depth, route type, slot vs. outside alignment, body weight, and draft pick (p < 0.01 in every specification).

| Check (players) | Original xYAC | Recalibrated xYAC | xYAC + our tracking features | Own model, no xYAC |
|---|---|---|---|---|
| 2023 season (17) | −0.51 | −0.61 | −0.61 | −0.37 |
| 2024 season (35) | −0.36 | −0.35 | −0.31 | −0.10 |
| 2025 season (42) | −0.29 | −0.30 | −0.28 | 0.00 |
| All catches (53) | −0.47 | −0.48 | −0.46 | −0.08 |
| Without top-2% YAC breakaways (53) | −0.53 | −0.56 | −0.54 | −0.07 |
| Only catches with defender contact (44) | −0.52 | −0.53 | −0.51 | −0.24 |

*Table 1. Correlation of 40 top speed with YAC over expected under each model (WRs with 8+ catches in the sample). The penalty holds in every season and subsample, but almost disappears when the original xYAC is removed.*

**Where does the bias come from?** We used each receiver's own game tracking to break the catch into pieces (Figure 2, left):

- **Speed at the catch is *not* over-credited.** Every extra yd/s at the moment of the catch adds 0.61 yards to xYAC and 0.72 yards to actual YAC, so the model is, if anything, cautious here.
- **A fast 40 barely changes the catch itself:** speed at the catch (ρ = 0.12), separation at the throw (0.00), catch depth (0.15), yards before contact (0.10). Fast receivers gain somewhat *fewer* yards after contact (−0.26).
- **The penalty survives every fix except removing the original xYAC** (Figure 2, right). Recalibrating it, or adding our tracking features to it, leaves ρ ≈ −0.55. A model built without it, from catch speed, separation, depth, route and alignment and cross-validated by player, shows almost no penalty (−0.14).

![Figure 2](figures/fig2_where_bias_lives.png)
*Figure 2. Left: how 40 top speed relates to each part of a catch. Right: the speed penalty under four expected-YAC models. Only a model that never sees the original xYAC removes it.*

So the bias lives *inside* the original xYAC, in information we can't see. Our best explanation, which we can't test here because defenders aren't tracked in this dataset: the model sees **more open field** in front of fast receivers (deeper alignments, softer cushions) and expects them to use it. They don't.

**What to do about it: speed-neutral YAC.** Our own model is less accurate (R² 0.25 vs 0.56) because it can't see defenders, so we don't propose replacing xYAC. We keep its accuracy and remove the speed penalty instead: compare each receiver's YAC over expected with receivers of the **same 40 top speed** (a catch-weighted fit; the raw penalty is about 0.57 yards per catch for every extra mph). This changes evaluations (Figure 3). Fast receivers such as **Adonai Mitchell** (18th → 7th of 40 WRs with 20+ catches) and **Troy Franklin** (21st → 11th) move up. Slower ones who looked like YAC specialists, such as **Keon Coleman** (7th → 18th) and **Pat Bryant** (6th → 17th), move down.

![Figure 3](figures/fig3_rerank.png)
*Figure 3. Rank by YAC over expected, before and after holding 40 top speed constant (40 WRs with 20+ catches). The four biggest risers and fallers are highlighted.*

**Actionable takeaways**
- **Evaluators:** don't pay for 40 speed expecting yards after the catch. Faster WRs gain no more YAC.
- **Analysts:** if you grade receivers with YAC over expected, check it against speed. As-is, it under-rates fast receivers by about a third of a yard per catch per standard deviation of speed.
- **Model builders:** audit xYAC for player-trait bias. An unbiased model should leave its residuals uncorrelated with traits it never meant to reward.

---

## 2. A trust score for every Combine number

Most players ran the 40 twice, and many ran position drills twice. That allows a simple test of **reliability**: compute the same number from attempt 1 and attempt 2, then correlate them across players. A number with one-try reliability *r* needs about 4(1 − *r*)/*r* attempts before its average reaches 0.8, a common bar for decisions about individuals (Spearman-Brown formula). First, we checked that the tracking measures what we think it measures: the tracked 40 time matches the official 40 at r = 0.90 (411 players).

![Figure 4](figures/fig4_trust_scores.png)
*Figure 4. Trust scores. The bar shows how many tries each number needs to reach 0.8 reliability (log scale). Grades: A ≥ 0.8, B 0.6–0.8, C 0.4–0.6, D < 0.4 one-try correlation.*

- **A grade:** 40 top speed (r = 0.99, 375 players), the DB backpedal-and-transition drill time (0.91), and the tracked 40 time (0.82).
- **B:** DB backpedal braking, gauntlet braking and top speed, 3-cone time (about 2 tries).
- **C/D:** nearly every *braking*, *acceleration* and *launch* number in position drills. WR braking into route cuts has r = 0.17 and would need about **20 tries**. One Combine gives 1–2.

**The 40 time vs 40 top speed.** Pooled across positions, both look excellent. But scouts compare players **within** a position, and there the picture changes (Figure 5). Top speed stays near-perfect (0.89–0.98) in every group. The tracked 40 *time* drops to 0.18 for WRs, 0.38 for DBs and 0.33 for TEs. Within a group of similar athletes, the try-to-try noise of the start is as big as the real differences between players.

![Figure 5](figures/fig5_forty_within_position.png)
*Figure 5. Attempt-to-attempt reliability within each position group.*

**Actionable:** report 40 **top speed** alongside the 40 time, especially for skill positions. Treat single-rep braking and agility numbers from position drills as **noise unless repeated**; the trust score says how many repeats a drill needs.

Caveat: our tracked time starts a moment after the player's first movement, so official laser and hand timing may be more repeatable than ours. Top speed doesn't depend on the start at all.

---

## 3. Real skills the drills can't see

The hope for Combine tracking is that position drills reveal the movement skills that win games. For the two positions with the richest drill data, the honest answer is **no**:

- **WRs: getting open.** For 29,561 routes we measured *separation over expected* (separation at the throw minus the average for that route type). It's a stable skill: a receiver's separation in odd-numbered games predicts his even-numbered games (reliability 0.84). But no Combine tracking feature predicts it (best |ρ| = 0.26, below the luck line). How hard and how fast a player cuts in route drills doesn't even match how he cuts on real hitches, ins and outs (|r| ≤ 0.19 across 10,282 game routes).
- **DBs: breaking on the throw.** The DB backpedal drill is the most reliable position drill at the Combine. We measured the game version directly, a DB's acceleration in the first half-second after each throw, across 34,342 coverage snaps. It's a stable trait (reliability 0.68). The drill's correlation with it: 0.12.

![Figure 6](figures/fig6_skills_vs_drills.png)
*Figure 6. Blue: how stable each NFL skill is. Orange: the strongest correlation any Combine drill metric has with it.*

Across all ~410 players with a 40, faster players do earn more snaps (ρ ≈ 0.16–0.19, survives the permutation guard). But **nothing we measured predicts snaps beyond what draft position already predicts.** Teams already price in what the Combine shows. Our one borderline lead, a WR's average braking across all route reps (ρ = 0.35 with snaps beyond draft slot), was present in two draft classes but absent in the third, so we report it only as a hypothesis.

**Actionable:** a drill that measures one thing reliably (the backpedal) doesn't automatically measure the football skill it imitates. Teams should validate drills against **in-game tracking of the same movement**, as we did, before giving them weight.

---

## Methods in brief

- **Tracking features:** speed, signed acceleration (the provided acceleration is unsigned), braking, launch, and turn detection (velocity-direction change over ±0.3 s), windowed by snap, throw, catch, first-contact and tackle events. Tracked YAC matches official YAC at r = 0.98.
- **False-positive guards:** max-statistic permutation tests (2,000 shuffles) on every scan, partial correlations controlling for draft pick, replication by season and draft class, and player-grouped cross-validation.
- **Reliability:** attempt-to-attempt and split-half correlations, with Spearman-Brown projections.

## Limitations

- **No defenders in the tracking.** Game tracking covers only the competition's ~500 players, so we can't measure the open field around a catch. That's why our explanation of the xYAC bias is a hypothesis.
- **Small samples.** 48–69 WRs per test; individual ranks in Figure 3 rest on 20–150 catches and should be read loosely. The YAC finding did **not** replicate for 21 tight ends (ρ = +0.28), so it may be WR-specific.
- **Short careers.** The 2025 class has one season, which limits career outcomes.
- **Tracked timing.** Our 40 time starts slightly after first movement (see Section 2).

## Appendix

All code, from raw CSVs to every number and figure here, is in the attached public notebook (`work.ipynb`), which runs end to end. Parts 1–8 build the features and scans, Parts 9–10 the YAC analysis and trust scores, and Part 11 regenerates these figures.

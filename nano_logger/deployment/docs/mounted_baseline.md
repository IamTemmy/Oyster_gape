# Mounted-Oyster Baseline — 2026-12-02

**Recorded immediately before deployment, with all six sensors and magnets
mounted on live oysters.** This is the reference state the deployment data should
be read against.

Raw: [`../data/mounted_baseline_20261202.csv`](../data/mounted_baseline_20261202.csv) (`LOG0006.CSV`, 323 rows, 32.2 s)

---

## Resting values per channel

| Channel | Resting (counts) | Est. magnet gap | Sensitivity there |
|---|---|---|---|
| s1 | 509 | ~4.5 mm | ~60 % of peak |
| s2 | 517 | ~4.5 mm | ~60 % |
| **s3** | 400 | ~3.5 mm | ~85 % — **oyster inverted, see below** |
| **s4** | 415 | ~3.6 mm | ~80 % — **oyster inverted, see below** |
| **s5** | **769** | **~8.3 mm** | **~25 %** |
| s6 | 412 | ~3.6 mm | ~80 % |

Gaps are **estimates**, obtained by mapping each resting count back through the
±25 mT characterization curve (`magrange_25mT_run_1`). They assume the
characterization shape carries through linearization, so treat the ranking as
reliable and the absolute millimetres as approximate.

### Interpretation

**Five of six are well placed.** All sit clear of the 1.9 mm saturation floor and
within the steep region of the response, where sensitivity runs 150–290 counts/mm.

**s5 is the outlier.** At roughly 8 mm it sits where sensitivity has fallen to about
a quarter of peak — near 75 counts/mm against s3's 290. It will track gape, but with
roughly a third of the resolution of the other five and proportionally more noise for
the same movement. **Flag s5 as the low-resolution channel when analysing the
deployment data.**

s5 also moved a long way during mounting: it read 87 (hard saturated against the
magnet) in `LOG0004` and `LOG0005`, then 769 once mounted. Worth checking how
securely that magnet is fixed.

---

## s3 and s4 oysters are mounted upside down

**All six channels carry live oysters.** An earlier fit put s4 on a dead oyster; it
was replaced with a live one before deployment.

**The oysters on s3 and s4 were placed inverted.** The biologist on site advised that
oysters survive in that orientation, so this is recorded as a **possible confound to
check for, not a known fault**.

### Why orientation could matter

Oyster valve movement is asymmetric by mechanism. The hinge ligament springs the
shell *open* passively; the adductor muscle pulls it *closed* actively. Gravity acts
on the free valve and therefore adds to one of those directions and subtracts from
the other. Inverting the animal swaps which.

Plausible effects on the data, none of them established:

- a shift in **resting gape** — the baseline the valve settles to when the adductor
  relaxes
- a change in **opening amplitude**, if gravity now opposes the ligament
- different **closure dynamics**, since the muscle works with or against the valve's
  weight
- different sediment and fouling accumulation at the hinge

### How to handle it in analysis

Compare **s3 and s4** against **s1, s2, s5, s6** for systematic differences in resting
level, amplitude and closure rate.

**But treat any difference as a hypothesis, not a result.** Two inverted animals
against four upright ones cannot separate an orientation effect from ordinary
individual variation — oyster gape behaviour varies widely between individuals in
the same conditions. A real test needs a designed experiment with balanced groups.

Convenient detail: s3 (~3.5 mm) and s4 (~3.6 mm) sit at nearly identical standoffs,
so the two inverted animals are directly comparable to each other without scaling.

**Note there is no control channel in this deployment.** Every channel carries a live
animal, so shared drift — thermal, and the ratiometric drift as pack voltage decays —
has to be separated statistically across channels rather than measured directly. A
future deployment should consider deliberately instrumenting one dead shell for
exactly that purpose.

---

## How the mounted state is visible in the data

The transition is unambiguous in the run sequence on the deployment card:

| file | s1 | s2 | s3 | s4 | s5 | s6 |
|---|---|---|---|---|---|---|
| LOG0001 | 980 | 973 | 972 | 973 | 971 | 971 |
| LOG0002 | 981 | 973 | 971 | 972 | 971 | 971 |
| LOG0003 | 980 | 973 | 971 | 972 | **301** | 971 |
| LOG0004 | 980 | 973 | 971 | 972 | **87** | 971 |
| LOG0005 | 980 | 974 | 971 | 973 | **87** | 971 |
| **LOG0006** | **509** | **517** | **400** | **415** | **769** | **412** |

~975 is the **no-field rail** — zero flux on the sensor. A channel resting there has
no magnet in range. The drop to distinct mid-range values in `LOG0006` is the moment
all six magnets came into working position.

**This is a useful field check:** any deployment channel that returns to ~975 and
stays there has lost its magnet.

---

## Channel health

All six verified responding, across two runs:

| Run | What it showed |
|---|---|
| `LOG0002` (`../data/channel_sweep_20261202.csv`) | s1, s2, s4, s5, s6 each swung ~890 counts. **s3 flat (span 5).** |
| `LOG0006` | **s3 swung 888 counts** — 972 with magnet away, down to 84 with it close. |

The flat s3 in `LOG0002` was a missed sweep, not a fault — the follow-up run cleared
it. Worth recording because a missed channel in a sweep is indistinguishable from a
dead one, and the only way to tell is to re-run it deliberately.

**Lesson:** sweep each channel individually and confirm all six before closing the
tube. A flat channel always needs a second, targeted run before it is written off or
accepted.

---

## Deployment card state

| Card | State |
|---|---|
| `DISK_IMG` | validated 2026-12-02 overnight (`LOG0020`, 6,075 rows); **not on site** |
| `NO NAME` | **the deployment card.** Six clean runs, `wr_err` 0 throughout |
| `CARD` | unrelated factory card (`uupd.bin`, 2012); never written to |

Three physically similar cards were in circulation on deployment day and were
confused twice. **Label cards physically.**

The deployment card carries `LOG0001`–`LOG0006` plus four macOS `._LOG000X.CSV`
AppleDouble stubs. Total ~103 KB, so fragmentation is negligible — the ms step held
at **99–101 ms** across every run, tighter than the 70–131 ms seen on the old card
with 455 MB on it. This confirms the fragmentation explanation for that jitter.

**Not reformatted before deployment.** The card had already demonstrated six clean
writes in this exact logger, which is what a format would have been protecting
against; reformatting would have reset it to unverified and cost another validation
cycle.

---

## Deployment record

| | |
|---|---|
| **Deployment file** | **`LOG0008.CSV`** |
| RTC anchored | `unix 1796246523` = **2026-12-02 21:22:03 UTC** (15:22:03 CST) |
| Anchor confirmed | serial echoed `>> RTC now reads 2026-12-2 21:22:3` |
| Live channels | **all six** — s1, s2, s3, s4, s5, s6 |
| Inverted oysters | s3, s4 |
| Low-resolution channel | s5 (~8.3 mm standoff) |
| Control channel | **none** |

### Open item for retrieval

The board was sealed without confirming that `time_valid=1` actually landed in the
file after USB was disconnected. The DS3231 has no coin cell, so a reset at that
moment would have lost the anchor.

**Check on retrieval:**

- **`LOG0009.CSV` exists** → the board reset when USB was pulled. `LOG0008` holds only
  the pre-reset rows and the anchor was lost.
- **No `LOG0009`, and `LOG0008` carries `time_valid=1`** → anchored cleanly.

Either outcome is recoverable. `ms` and `sample` are generated on the Nano and remain
a exact relative axis, and the deployment start is known to the second
(2026-12-02 21:22:03 UTC), so absolute time can be reconstructed regardless.

**Design fix for the next build: fit the DS3231 coin cell.** Every anchoring risk in
this deployment traces to its absence.

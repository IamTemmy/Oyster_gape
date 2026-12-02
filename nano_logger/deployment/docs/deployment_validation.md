# Deployment Unit — Acceptance Validation

**Dates:** 2026-11-27 (endurance) → 2026-12-02 (post-coating)
**Unit:** N1 — stripped Nano, DS3231, SD module, MT3608, six pre-linearized HAL2425
**Outcome:** **PASS.** Unit accepted for deployment.

---

## Summary

| Run | Date | Duration | Samples | Rate | `wr_err` | Verdict |
|---|---|---|---|---|---|---|
| Endurance | 2026-11-27 | 7.15 h | 257,325 | 9.9968 Hz | **0** | pass |
| Pre-coating | 2026-12-02 | 2.8 min | 1,655 | 9.9969 Hz | **0** | pass, with RTC note |
| **Post-coating** | 2026-12-02 | **10.1 min** | **6,075** | **9.9968 Hz** | **0** | **pass** |

Every run held sample continuity with **zero sequence breaks** — i.e. not one row
was lost to a write failure across 265,000 samples.

---

## Acceptance criteria

A unit is accepted only if all five hold:

1. **Sample continuity** — the `sample` column increments by exactly 1 across the
   whole file. Any gap is an exact count of rows lost to write failure.
2. **`wr_err` = 0** on every row.
3. **Rate within 0.1 % of 10 Hz**, computed from the `ms` column end to end.
4. **All six channels respond** to a magnet pass with a full-scale excursion,
   not merely sitting at a plausible idle value.
5. **Channel order verified 1:1** — a labelled sequential sweep s1→s6 must appear
   in the data in that order.

Criterion 4 exists because a bridged or coated-over signal line reads a stable,
believable number. Idle values prove nothing; only a commanded excursion does.

---

## Post-coating validation (the acceptance run)

Raw data: [`../data/validation_postcoating_20261202.csv`](../data/validation_postcoating_20261202.csv)
(`LOG0020.CSV` as written by the unit)

The electronics were coated with liquid electrical tape before this run. Coating is
a hardware change — it wicks under components while wet and can bridge pads — so the
unit was re-qualified against the full criteria rather than assumed good.

### Timing and integrity

```
rows                 6,075
sample continuity    continuous 1 -> 6075, no gaps
wr_err               0 on every row
rate                 9.9968 Hz
ms step              min 70, max 131, mean 100.032
duration             607.6 s
corrupt RTC reads    0
```

### Channel response — magnet sweep

| Channel | Idle mean | Minimum | Span | Peak at | Below 500 for |
|---|---|---|---|---|---|
| s1 | 976.0 | 84 | **899** | 7.5 s | 3.2 s |
| s2 | 970.3 | 83 | **893** | 18.2 s | 2.2 s |
| s3 | 963.9 | 83 | **890** | 27.8 s | 4.9 s |
| s4 | 964.3 | 84 | **891** | 42.7 s | 5.4 s |
| s5 | 965.3 | 84 | **890** | 55.7 s | 4.0 s |
| s6 | 966.5 | 84 | **889** | 64.4 s | 3.0 s |

**Response order: s1 → s2 → s3 → s4 → s5 → s6**, matching the physical sweep order,
with clean separation and no overlap between channels.

Channel mapping is therefore confirmed **1:1** — each sensor is wired to the channel
it is labelled as. Spans of ~890 counts on all six confirm nothing is bridged,
coated over or floating.

**The coating cost nothing electrically.**

---

## Open observation: three corrupt RTC reads, pre-coating

In the pre-coating run (`LOG0019.CSV`, 1,655 rows) three rows carried
`2021-14-22T23:14:00` / `unix 1645917240`. Month 14 does not exist, so this is a
**garbled I²C read from the DS3231**, not an unset clock. All three were identical
and clustered in the final 1 % of the run.

### Why it mattered

Not because of the timestamps. `ms` and `sample` are generated on the Nano and were
perfectly monotonic throughout, so one anchor plus `millis()` reconstructs absolute
time regardless of what the RTC reports on any given row. The data survives.

**The risk is a bus hang.** The AVR `Wire` library has no timeout. If SDA or SCL is
held low, `rtc.now()` blocks forever and the logger stops dead — inside a sealed
tube, with no indication. Garbled reads are the early warning for exactly that.

### Disposition

The post-coating run produced **0 corrupt reads in 6,075 rows**. At the observed
pre-coating rate of 0.18 % one would expect ~11. Zero is a meaningful result.

Conclusion: the earlier glitches were most likely a transient from handling the
board, not a degrading joint. The liquid-tape coating now mechanically encapsulates
the RTC's four joints, which stabilises them — at the cost of making them
un-inspectable and un-reflowable.

**Carried forward:** if a future unit shows corrupt RTC reads, check SDA (A4),
SCL (A5), VCC and GND before coating, not after. Consider a bounded I²C read with a
timeout so a held-low bus degrades to `time_valid=0` instead of halting the logger.

---

## Timing jitter note

| Run | ms step range |
|---|---|
| Endurance (7.15 h) | no step over 101 ms |
| Pre-coating | 66 – 134 ms |
| Post-coating | 70 – 131 ms |

Mean step stayed at 100.03 ms and the end-to-end rate is exact, so **Timer1 is not
drifting** — the interrupt fires on schedule and the CPU occasionally services the
sample late, then catches up on the next one.

The cause is individual SD writes taking longer, which is what a fragmented FAT does.
The card used for these runs still held 455 MB across 18 previous log files. A card
formatted fresh for deployment should return to the endurance run's tighter spread.

This is cosmetic for gape science — the `ms` column records when each sample was
actually taken, so the time axis stays exact regardless.

---

## Card handling

Before deployment the working card's full contents were backed up and verified
byte-for-byte (19 files, 455 MB, including the 466 MB six-day soak test
`LOG0004.CSV`) to an external drive at `MBRACE_sdcard_backup_20261201`.

**Procedure, in order:**

1. Back up and **verify byte-for-byte** — compare sizes file by file, don't trust
   the copy. The first verification pass showed `LOG0004.CSV` 18.8 MB short; it was
   mid-flush and matched on re-check. Always re-check before deleting anything.
2. Reformat FAT32 / MBR rather than deleting files. This clears the macOS metadata
   directories (`.Spotlight-V100`, `.Trashes`, `.fseventsd`), resets the root
   directory, and clears any FAT damage left by the write-lockup runs.
3. `mdutil -i off /Volumes/<NAME>` to stop macOS re-indexing it.
4. **Power down before removing or inserting the card.** The firmware flushes after
   every row, so a write is in flight roughly every 100 ms. Pulling the card live is
   how an allocation table gets damaged.
5. The firmware initialises the card once in `setup()` — inserting it after boot does
   nothing and produces `SD init failed`.

### SD failure signatures

| Serial output | Means |
|---|---|
| `Init SD... ok` then `open log failed` | card mounted but won't accept a file — write-protect tab, card full, or full root directory |
| `SD init failed` | card never mounted — wrong filesystem (exFAT out of the packet), card >32 GB, or not seated |

Both were encountered on 2026-12-01. The first card was replaced; the second was a
new card still formatted exFAT.

---

## Closing sequence

1. Card in, **unpowered**. Power up. **Record the filename the serial prints** — that
   is the authoritative deployment file.
2. Battery connected **first**, then USB. Send `T<unix_epoch>`. Confirm the echoed
   time and `time_valid=1`.
3. USB out with the battery still connected. **Confirm it is still logging** — pulling
   USB can reset the board, and that must be caught before the tube closes.
4. Silica gel and a paper-towel strip inside. The strip is the leak post-mortem: in
   thirty days it says immediately whether water entered and roughly how much.
5. Fresh PTFE tape on the threads, caps hand tight plus a firm nudge. **Do not
   overtighten** — NPT is tapered and seals by wedging, so extra turns drive the
   female cap wider. PVC caps split from this.

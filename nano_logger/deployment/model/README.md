# Assembly Model — Node N1

`assembly.html` is a self-contained interactive 3D model of the deployed logger.
Open it in a browser; it pulls three.js r128 from cdnjs and needs nothing else.

## Viewing it

**From a clone** — open `assembly.html` in any browser. Nothing to install, no
account, no server.

**As a link** — enable GitHub Pages (Settings → Pages → Source: *Deploy from a
branch* → `main` / `/ (root)` → Save). The model is then served at:

```
https://iamtemmy.github.io/Oyster_gape/nano_logger/deployment/model/assembly.html
```

Note that `github.io` serves the whole repository, which is already public.

---

## Views

| View | Shows |
|---|---|
| **Assembled** | the sealed tube as it went into the water |
| **Cutaway** | shell translucent, internal stack visible |
| **Exploded** | enclosure separated along the axis, spread on a slider |
| **Deployed** | tube on the bed with all six instrumented animals |

**"Show as actually deployed"** switches between design intent and what was built:
with it on, the RTC loses its carrier (only the Nano and the SD module had one), and
the stack settles against the bore, because nothing was fixed to the pipe.

Click any part, or any row in the legend, for its dimensions and the reason it is
the way it is.

---

## What is modelled from measurement

| Feature | Value | Source |
|---|---|---|
| Pipe | Ø60.3 OD × Ø52.5 ID | 2 in Sch 40, calipered |
| Adapter socket | 38 mm | measured |
| Adapter bore | Ø46 mm | must clear the 42.1 mm holder |
| Battery holder | 42.08 × 78.84 × 36.69 mm | corrected STL, `battery_container_72.5mm.stl` |
| Cells | Ø18.6 × 65 mm, 6 off | INR18650-35E |
| Nano | 43.8 × 18.22 mm | calipered |
| SD module | 41.6 × 23.6 mm | calipered |
| RTC | 38.0 × 21.5 mm | calipered |
| Gland | PG7, Ø12.5 mm hole | measured |
| Magnet standoffs | s1 4.5 · s2 4.5 · s3 3.5 · s4 3.6 · s5 8.3 · s6 3.6 mm | derived from the mounted baseline, `mounted_baseline.md` |

Sensor leads are drawn as three 30 AWG conductors per channel, which is what was
built: six channels, eighteen conductors through one gland.

---

## Known approximations

**Pipe length is 480 mm in the model and was never measured.** The tube was cut to
fit on build day and the as-cut length was not recorded. 480 mm is derived from the
internal stack plus two socket depths. **Measure the tube on retrieval and correct
this**, along with the `≈612 mm` overall figure in the footer.

Adapter and cap profiles are generic 2 in Schedule 40 geometry, not traced from the
specific fittings used.

Shell geometry is procedural — each valve is a deformed hemisphere with growth bands
and an irregular outline, seeded per animal. It is representative of *Crassostrea*
proportion, not a scan of the actual animals.

Internal cable routing is plausible rather than recorded. No photograph of the
as-wired interior was taken before the tube was closed. **Photograph the interior
before sealing on the next build** so this can be drawn from evidence.

---

## What the model makes visible

Two things that are easier to see than to describe, and that drive Group B of the
next-deployment buy list:

**Nothing restrains the stack.** With "as actually deployed" on, the whole assembly
sits loose against the bore. Over thirty days of handling and current that works
every solder joint at both ends.

**The harness is the retrieval handle.** Pulling the stack out means dragging roughly
600 g of battery through the one sealed joint. A chassis, an internal strain-relief
anchor and a pull cord to the chassis all follow from that.

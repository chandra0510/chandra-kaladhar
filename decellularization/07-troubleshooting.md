# Troubleshooting

| Problem | Likely cause | What to try |
| --- | --- | --- |
| Nuclei remain in the core | Piece too thick; too few cycles; weak agitation | Thin to ≤3–5 mm; add one DET cycle; ensure rocker moves fluid through the piece |
| Scaffold falls apart | Over-digestion; excessive agitation; too many SDS cycles | Reduce cycles; gentler rock; switch muscle arm back toward SDC if SDS was used |
| DNA still >50 ng/mg dry | Incomplete DNase step; SDS left inhibiting DNase; silica assay under/over reading | Extend water washout after detergent; fresh DNase; quantify with Qubit on lysate; dry-weight normalize correctly |
| Cells die on scaffold | Residual SDS/SDC | Extra PBS+P/S wash days; optional overnight medium soak before seeding; cytocompatibility smoke test |
| No laminin / collagen signal | Over-decellularization or failed IF | Shorten detergent time on next batch; verify antibodies on native control |
| sGAG near zero after SDS | Expected risk of anionic detergents | Minimize SDS cycles; prioritize GAG QC for FGF2/HSPG studies; consider SDC muscle scaffolds as GAG-rich comparators |
| Low GAG/HS after Triton/NH₄OH + trypsin | Trypsin cleaves proteoglycan **core proteins** → HS/GAG fragments wash out (trypsin does not cut the sugar chain like heparinase) | Drop or shorten trypsin; compare ± trypsin with Blyscan + HS IF; keep Triton/NH₄OH wash times matched |
| Batch-to-batch variability | Inconsistent thickness or tumor necrosis | Standardize slice thickness; trim necrosis; always log wet weight and cycle number |
| Strong autofluorescence masking DAPI | Collagen autofluorescence ± residual detergent | Use Feulgen or carefully matched exposure; extend washout |
| Gel shows high-MW DNA | Incomplete fragmentation / clearance | Extra DNase cycle; do not pass batch for implantation-style use |
| Want to reseed after formalin + ethanol rehydration | Fixation is covalent and not reversed by ethanol step-down | Discard that piece for culture; reseed only **unfixed** scaffolds stored in PBS+P/S or LN2 freezing medium |
| Scaffold looks clear in SDS, then turns **white** after PBS wash | Expected optics of fibrous collagen (see below) | Not a failed wash; white = light scattering by hydrated fibrils. Do not leave SDS in to keep it clear |

## Why dECM goes clear in SDS, then white in PBS

This is normal for **intact fibrous** decellularized muscle/tumor ECM. It is not a sign that PBS “ruined” the matrix.

### During SDS

- Cells, lipids, and many cytoplasmic proteins are solubilized and leave.
- The piece is swollen and filled with detergent solution.
- SDS solution partially **matches refractive index** and reduces interfaces that scatter light → the scaffold looks **translucent / transparent**.

### After SDS removal + PBS washes

- Detergent and solubilized debris are gone.
- What remains is a porous network of **collagen / ECM fibrils** in water-based buffer.
- Water and collagen have different refractive indices, so fibrils **scatter light** strongly → the scaffold looks **opaque white** (same reason wet tendon, dermis ECM, or a collagen sponge look white, not glass-clear).

So the white color after washing usually means you successfully cleared detergent and are seeing native-like fibrous ECM — the opposite of a problem for a 3D dECM scaffold.

### Why commercial collagen can look transparent

“Transparent collagen” products are usually a **different material class**:

| Material | Appearance | What it is |
| --- | --- | --- |
| Your washed dECM | White / translucent white | Intact 3D fibrous scaffold |
| Acid- or pepsin-solubilized collagen solution / gel | Clear | Molecules dissolved or a fine hydrogel; native tissue architecture largely gone |
| Thin cast collagen membranes | Often clearer | Very thin path length |
| Optically cleared tissue (glycerol, CUBIC, etc.) | Temporarily clear | RI-matching for imaging; not a culture-ready SDS-filled state |

You cannot keep the SDS-swollen clear look and still have a cytocompatible, washed scaffold for reseeding. Residual SDS is toxic.

### If you need something closer to “commercial clear collagen”

Pick the goal:

1. **Keep native 3D dECM for reseeding (recommended for your project)**  
   Accept white/translucent-white after PBS. Use thin slices (≤1–2 mm) if you want more light through for microscopy. Keep fully hydrated; air drying makes it chalkier.

2. **Need optical clarity for imaging only**  
   After QC on a sacrificial piece, use a reversible **optical clearing** agent (e.g. glycerol gradient) on fixed or imaging samples — not as the storage state for live reseeding unless you validate washout and cytocompatibility.

3. **Need a clear gel like commercial collagen**  
   That means **digest / solubilize** dECM or use purified collagen, then cast a hydrogel. You gain clarity; you **lose** the native 3D architecture your decell protocol was built to preserve. That is a separate product from washed ARMS/muscle dECM.

4. **Do not** leave SDS in, under-wash, or skip PBS to “keep it transparent” for culture.

When in doubt, prioritize **DNA clearance + matrix cohesion + cytocompatibility** over forcing another detergent cycle or chasing SDS-bath clarity.

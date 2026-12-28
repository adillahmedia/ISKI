# Gate G-2 Exercise — Export and Independent Rebuild Evidence

**Document ID:** G2-EX
**Version:** 1.0
**Status:** Exercise evidence — **owner acceptance pending**; execution directed by owner 2026‑12‑28 under RM‑007 gate G‑2 / TR‑21
**Parent documents:** RM-007 v1.0 (TR‑21, TR‑25, gate G‑2); RM-006 v1.0 (I‑6 exit without permission); RM-008 v1.0 (§4 continuity minima)
**Prepared:** 2026‑12‑28

---

## 1. What was tested

RM‑007 gate G‑2 requires: *"Exit demonstrated: full export of the current corpus reconstructed independently (TR‑21 evidence)."* TR‑21 requires complete export in open, documented forms such that a third party can reconstruct the full corpus from an export alone. RM‑006 I‑6 requires exit without permission.

## 2. Method (executed 2026‑12‑28, this sandbox)

1. Confirmed clean working tree at HEAD `f5c7381aaff10779760b7659b0286d192ce57bb5` (DEC‑028).
2. Exported the full repository — all refs and history — as a single self‑contained **git bundle** file (303 KB): `git bundle create iski-export.bundle --all`.
3. In a separate directory, reconstructed the repository **from the bundle alone**, with no network access and no access to the original: `git clone iski-export.bundle rebuild`.
4. Compared original vs rebuild: HEAD commit, `git fsck --full --strict`, tracked‑file list, and a sha256 manifest over every tracked file.

## 3. Results

| Check | Result |
|---|---|
| Bundle size | 303 KB (single file, complete history) |
| Rebuilt HEAD | `f5c7381aaff10779760b7659b0286d192ce57bb5` — **identical** |
| `git fsck --full --strict` | Clean (no corruption) |
| Tracked files | 51 — lists **identical** |
| sha256 manifest (all tracked files) | **Byte‑identical** |
| Working tree | Clean |

## 4. Verdict

**G‑2 evidence produced:** the corpus reconstructs completely and verifiably from a single‑file export, offline, without the original host or any vendor's permission. Exit (I‑6/TR‑21) is demonstrated at the substrate level, not merely asserted.

## 5. Honest limits

- Both sides used the same git tooling; the test proves git‑native exportability, not readability by arbitrary future tools (format‑migration duty TR‑23 remains a stated, open requirement).
- Single‑machine test; it demonstrates *reconstruction*, not geographically distributed preservation (TR‑22 / gate G‑4 remains open).
- Record‑level machine formats (TR‑17) do not yet exist — the schema stage (Phase B) will add export obligations beyond git objects.

## 6. Disposition

Gate G‑2: **evidence satisfied, pending owner acceptance.** Gates G‑3 (signing/fixity practice), G‑4 (preservation plurality), G‑5 (owner risk‑register review) remain open per RM‑007 §5. No implementation is authorised by this exercise.

—

**END OF G2 EXERCISE EVIDENCE**

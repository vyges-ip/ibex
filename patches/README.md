# Patches — ibex

This mirror carries upstream's files exactly as upstream ships them. Every change we need is a
patch here, applied after download in file-name order with `git apply -p1` from the repository
root (heddle and soc-generator both do this, and refuse the build if a patch does not apply).
The upstream-sync workflow checks that every patch still applies before it commits a sync, so an
upstream change under a patch stops the sync instead of being masked.

| Patch | File | What and why |
|---|---|---|
| `0001-add-dv-fcov-macros.patch` | `rtl/dv_fcov_macros.svh` (new) | The ibex RTL includes `dv_fcov_macros.svh`, which upstream ships with its DV utilities rather than with the CPU RTL. The patch adds upstream's header unmodified (source commits in the patch header); under `SYNTHESIS` every macro expands to nothing. It replaces the former hand-written stub in `vyges-overlays/`. |

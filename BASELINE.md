# Baseline measurements (Milestone 1)

Machine: Windows 11 build 26300, Intel i7-9850H, 16 GB RAM, 2026-12-22.
Method: official `scripts/build.sh --portable --release --forcefallback -b build`
(MSYS2 UCRT64, GCC 15.2, Meson 1.10, Ninja 1.13.2, CMake 4.2.1; SDL 3.2.14,
Lua 5.4.6, PCRE2 10.44, FreeType2 built statically). Bundle = `meson install
--destdir`; zip = Python `zipfile` DEFLATED. RSS = psutil working set ~6 s after
launch with `D:\develop\Photon\data` open. Single sample per build — indicative,
not a benchmark suite. No LTO (upstream release artifacts use LTO, hence smaller).

| Build | exe | bundle (extracted) | zip | idle RSS |
|---|---|---|---|---|
| Lite XL v2.1.8 official release (M0) | (in zip) | 5.32 MB | 2.20 MB | 27.0 MB |
| Lite XL v2.1.8, our local build (unmodified) | 5.29 MB | 9.57 MB | 3.69 MB | 26.5–29.5 MB |
| **Photon 0.1.0 (branding only)** | **5.29 MB** | **9.57 MB** | **3.69 MB** | **29.4 MB** |

Notes: our bundle and zip are larger than upstream's release archive because the
release uses LTO/strip and different packaging; the extracted bundle here also
contains Meson-installed subproject metadata (`msys64/`). Photon branding changed
no measured size and no material memory. Aspirational targets (<30 MB installer,
<150 MB idle, no bundled runtimes, offline core) are met by this baseline with
wide margins; Milestone 5 must re-measure with LTO packaging on multiple machines.

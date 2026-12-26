# well, actually. — Interactive Simulation (`well-actually-sim`)

Self-contained single-file HTML simulation built using the **`well-actually-ui.html` (`brand-spec.md`)** design system — **Field Notes (Light)** & **Darkroom (Dark)** — using illustrative Vietnamese nutrition sample data (`BẢNG TPVN 2007 · VIỆN DINH DƯỠNG`, no live backend or real user data).

## Live Shareable Link & Files
- **Live Simulation:** https://well-actually-info.github.io/well-actually-sim/
- [`index.html`](index.html) — Live GitHub Pages entrypoint (`Người dùng` + `Chuyên gia` roles, Field Notes / Darkroom themes, responsive Phone & Desktop).
- [`well-actually-sim.html`](well-actually-sim.html) — Exact standalone downloadable copy for direct offline sharing.

## Verified Design & Functional Rules
- **Fixed Tokens (`lint_wa_tokens.mjs` PASSED):** `Field Notes` (`#F3EEE3`, `#FBF8F1`, `#4A5639` olive, `#A9472A` terracotta `--cam` exclusive to `Chụp món`) & `Darkroom` (`#141210`, `#1E1B17`, `#A9B78F` sage, `#E2A93B` saffron `--cam`), `Be Vietnam Pro` + `Xanh Mono` + `Jost 500` wordmark.
- **Nutrition Engine (`wa-nutrition-engine`):** Photo consensus flow, 4 portion provenance tags (`ảnh đoán`, `cỡ chuẩn`, `ước tính`, `bạn sửa`), `½× · 1× · 1½× · 2×`, shared tray (`½ · ⅓ · ¼`), live cooked-to-raw formula, `Nước mắm pha · cần chọn`, `CANXI — CHƯA ĐỦ DỮ LIỆU`, and 7-day Natri dashed target threshold.
- **Clinical & Privacy (`wa-clinical-legal-gate`):** Read-only client sharing toggle (Law 91/2025), account delete/export controls, `>= 16` scope notice, and Nutritionist **Allergy Hard-Block (`--danger`)** with 1-tap safe swap.

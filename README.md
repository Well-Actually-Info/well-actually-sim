# Well Actually — Interactive Shareable Simulation (`well-actually-sim`)

Self-contained single-file HTML simulation replicating the **actual Well Actually app (`origin` Porcelain & Cobalt UI)** using illustrative Vietnamese nutrition sample data (no live backend, no real user data, no API keys).

## Files
- [`index.html`](index.html) — Live GitHub Pages entrypoint (`Consumer` + `Nutritionist /pro` roles, Light + Dark mode, responsive Phone + Desktop).
- [`well-actually-sim.html`](well-actually-sim.html) — Exact standalone downloadable copy for direct offline sharing (double-click to open in any browser).

## Simulated Flows (Matching `origin` Rules)
- **Today Dashboard:** Porcelain CalorieRing (`1.850 kcal` target), MacroBars (`VN RDA 2007`: Jade Protein, Rice Straw Carbs, Chili Fat), Natri text alert (`vượt 37%`), TDEE (`BMR × PAL`), and 1-tap `Món quen` / `Vận động` / `Bổ sung`.
- **AI Photo Meal Flow:** Simulated 3-run Gemini consensus → `ảnh đoán` / `cỡ chuẩn` / `ước tính` / `bạn sửa` provenance badges → live `½× · 1× · 1½× · 2×` & shared-tray (`½ · ⅓ · ¼`) adjustments → dynamic cooked-to-raw formula (`100 G CƠM CHÍN ÷ 2,5 = 40 G GẠO KHÔ`) → `CHƯA ĐỦ DỮ LIỆU` honesty → Toast Undo.
- **Nutritionist Portal (`/pro`):** Read-only client view + **Allergy Hard-Block** (`Hải sản` conflict blocks sending menu until 1-tap safe swap).
- **Privacy & Trust:** Law 91/2025 revocable sharing toggle, data export/delete controls, `>= 16` scope notice.

# iromine website

Static homepage for いろみね株式会社 (iromine). Plain HTML + CSS, no build step.
Open `index.html` in a browser, or serve the folder:

```sh
python3 -m http.server 8000   # then http://localhost:8000
```

## Structure

```
index.html            one-page site (sections below)
css/style.css         all styles; brand colours as CSS variables at the top
assets/logo/          official logo artwork from the logo guideline (SVG)
assets/images/        generated website images and their generation prompts
```

Page sections, top to bottom: header → hero → concept → properties (宿のかたち) →
services (事業) → human × AI → food (食) → why now → closing concept → contact → footer.

## Brand rules (from the iromine logo guideline)

- Colours: iromine orange `#DC550F` and black, plus their official tints (variables in `style.css`).
- Logos: use only the files in `assets/logo/`. No stretching, recolouring, effects,
  outlines or busy backgrounds behind them; keep clear space around them; min. 12 mm wide in print.
- Don't use the logo fonts (Baloo Thambi 2, タイプラボN) for body text.
- Body font: Noto Sans JP. Concept text: Shippori Mincho (to match the founder's concept slides).

## Website imagery

All 17 image slots use locally saved JPEGs generated with the built-in image generation
tool. They share a warm, natural Japanese hospitality photography direction. Exact prompts
are saved in `assets/images/generation-prompts.json`.

These are illustrative AI-generated scenes, not photographs of actual iromine properties,
employees, guests, or menus. Use actual commissioned photos when presenting a specific
property or team.

| Section | Image files in `assets/images/` |
|---|---|
| Hero | `hero-onsen.jpg` |
| Concept | `concept-landscape.jpg`, `concept-taste.jpg`, `concept-nature.jpg`, `concept-people.jpg`, `ryokan-entrance.jpg` |
| Properties | `ryokan-bath.jpg`, `business-hotel.jpg` |
| Services | `service-technology.jpg`, `service-welcome.jpg`, `service-village.jpg` |
| Human × AI | `human-hospitality.jpg` |
| Food | `food-kaiseki.jpg`, `food-breakfast.jpg`, `food-ingredients.jpg`, `food-chef.jpg` |
| Closing | `closing-lanterns.jpg` |

Images use `object-fit: cover` with section-specific aspect ratios. The hero loads with high
priority; below-the-fold images load lazily. Japanese alt text describes content images;
the decorative full-bleed backgrounds have empty alt text.

## Open items

- Contact: the links open a modal form delivered through FormSubmit to the configured inbox,
  then replace the form with an in-modal thank-you message. `thanks.html` remains as a
  no-JavaScript fallback. FormSubmit requires a one-time activation from that inbox after
  the first submission.
- Belief line wording: this site uses the founder's 「一隅を照らす、その灯を世界へ。」;
  the brochure uses 「一隅を照らし、その灯火を世界へ。」 — pick one.
- Mobile menu: nav links are hidden below 760 px (only お問い合わせ shows). TODO in `style.css`.
- Copy review: the concept text is the founder's; mission/vision and the three businesses come
  from Ryota's deck. The properties, food, services descriptions and the AI/人 lists were drafted
  by Claude and need review.
- Figures (Why now) were checked against JNTO, 観光庁, 帝国データバンク and JLL in Dec 2026;
  update them as new data is published.

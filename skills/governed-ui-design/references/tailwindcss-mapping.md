# TailwindCSS Mapping

Use this file when the design needs to become implementation guidance for TailwindCSS.

Translate abstract design intent into:

- a small token set,
- a narrow allowed utility range,
- concrete `use / avoid` recommendations.

Do not output vague styling language like "slightly rounded" if the user is likely to implement the design directly.

## Radius Scale

Tailwind default radius scale:

- `rounded-sm` = `4px`
- `rounded-md` = `6px`
- `rounded-lg` = `8px`
- `rounded-xl` = `12px`
- `rounded-2xl` = `16px`
- `rounded-3xl` = `24px`
- `rounded-4xl` = `32px`

Use radii as a system, not one component at a time.

Recommended defaults:

- dense or operational UI: prefer `rounded-md` to `rounded-lg`
- standard product UI cards and inputs: prefer `rounded-lg` to `rounded-xl`
- calm premium marketing or editorial surfaces: prefer `rounded-xl` to `rounded-2xl`
- oversized hero shells, immersive media frames, or intentionally soft mobile surfaces: allow `rounded-3xl`
- avoid `rounded-4xl` for ordinary cards unless the component is unusually large and the softness is intentional

Practical rule:

- if a standard card looks pillowy, step the radius down one level
- if many components use `rounded-3xl` or `rounded-4xl`, the whole interface tone shifts softer and less disciplined

## Shadow And Surface Scale

Prefer a restrained shadow ladder:

- flat or bordered surfaces: `shadow-none` with `ring-1`
- standard cards: `shadow-sm`
- emphasized but still disciplined cards: `shadow-md`
- avoid stacking heavy blur, glow, and large shadow on ordinary surfaces

If a surface needs both a large radius and a large shadow to feel important, re-check hierarchy first.

## Tailwind-Friendly Output Format

When giving implementation direction, prefer this format:

- Surface: `rounded-xl bg-stone-50 shadow-sm ring-1 ring-black/5`
- Primary CTA: `rounded-full` only if the button should read as a pill by brand intent
- Standard button: prefer `rounded-lg` or `rounded-xl`
- Input: match or sit one radius step below the surrounding card

Prefer ranges when appropriate:

- "Use `rounded-lg` to `rounded-xl` for standard cards"
- "Keep ordinary testimonial cards below `rounded-3xl`"

Avoid one-off arbitrary values unless the project already uses them:

- avoid `rounded-[28px]` as a default recommendation
- prefer theme tokens via `@theme` if custom radii are required

## Theme Variable Guidance

In Tailwind v4, prefer tokenized shape decisions in `@theme`:

```css
@import "tailwindcss";

@theme {
  --radius-card: 12px;
  --radius-field: 10px;
  --radius-button: 9999px;
}
```

Then reference them explicitly:

```html
<article class="rounded-(--radius-card) shadow-sm ring-1 ring-black/5"></article>
<input class="rounded-(--radius-field) ring-1 ring-black/10" />
<button class="rounded-(--radius-button)"></button>
```

Use this when the design needs semantic consistency across many surfaces.

## Tone Heuristics

Use smaller radii when the product should feel:

- calm,
- editorial,
- operational,
- premium in a restrained way,
- data-forward,
- architectural.

Use larger radii when the product should feel:

- friendly,
- tactile,
- playful,
- mobile-first,
- soft,
- youthful.

If the tone and the radius disagree, trust the tone.

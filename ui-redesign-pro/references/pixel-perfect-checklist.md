# Pixel-Perfect Checklist (final pass, 4.8 and 4.9)

Run the sections that apply. Distinguish binding requirements from contextual aesthetic guidance (SKILL.md A3a); heuristic ranges alone are not pass/fail tests. Label results "measured" or "computed, not rendered". Name every exception and say why it is intentional.

## 1. Proportion and scale
- [ ] Equivalent component roles share coherent dimensions and padding; content-driven heights and responsive variants are intentional.
- [ ] Control heights come from one family (for example 40 / 48 / 56); no one-off heights.
- [ ] Type roles have clear rendered hierarchy; ratios such as 1.2 to 1.33 are starting points, not mandatory thresholds.
- [ ] Icon size and optical weight fit adjacent visible letterforms, neighboring icons, role and component proportions; no fixed icon-to-font-size ratio is required.
- [ ] Nested contours look coherent; use outer radius minus padding only where that geometry applies.
- [ ] Sizes fit the task and viewport; hierarchy can come from position, contrast or weight without making the primary control physically largest.

## 2. Alignment and geometry
- [ ] Shared left/right (or start/end) guides for text, icons and controls.
- [ ] Shared geometric anchors align in equivalent coordinate spaces; account for device-pixel rounding and responsive fractions. Authored spacing follows project tokens; deliberate optical adjustments are checked separately.
- [ ] Inspect drawn path bounds and visible glyph mass at native size and enlarged detail; matching bounding boxes is not proof of optical alignment. Keep justified optical corrections inside stable layout and touch-target boxes, and record/reuse them.
- [ ] Choose baseline, first-line or whole-block alignment by role. Check geometric alignment and perceived alignment independently; no universal center-delta threshold applies.

## 3. Spacing audit
- [ ] Table delivered: edge margins, padding per container type, gaps inside groups, between groups, between sections.
- [ ] Every value is on the scale (run off_scale from Part I); exceptions are named.
- [ ] Gap inside a group is smaller than the gap between groups (proximity).
- [ ] Same component type = identical padding everywhere.
- [ ] Inner padding never exceeds the gap to the neighbour; left and right margins match.

## 4. Micro-detail consistency
- [ ] One stroke width, one border width, one radius family, one shadow recipe.
- [ ] Dividers carry no meaning; meaning-bearing borders meet 3:1 contrast.
- [ ] Icons share grid, stroke, cap and join style; no mixed families.

## 5. Typography
- [ ] Fonts loaded and not substituted; script coverage confirmed with real strings.
- [ ] Roles defined (display, headline, title, body, label, caption, numeric) with size, line-height, weight.
- [ ] Line length about 45 to 75 characters; no widows or orphans in headings.
- [ ] Numerals consistent (one digit style), tabular where columns align.
- [ ] Persian (Mode FA): size and line-height floors from Part H, ZWNJ preserved, no letter-spacing, no justified text.

## 6. Color and contrast (computed)
- [ ] Every text and UI pair has a computed ratio (primary text 7:1 or more target, secondary at least 4.5:1, icons, control borders and focus rings at least 3:1).
- [ ] Color is never the only carrier of meaning; status colors pass color-vision-deficiency simulation.
- [ ] Light and dark themes both checked; color proportions fit the content and hierarchy (60-30-10 is optional guidance).

## 7. Icons and graphics
- [ ] One family, one weight, license recorded, every meaning from the Inventory covered.
- [ ] 24 px base with live area; 20 and 16 px use optical versions, not scaled-down 24 px.
- [ ] Icon color from semantic tokens only; selected state uses the family's fill or bold variant.
- [ ] Checked at 1x, 2x, 3x for blurry lines.
- [ ] Illustrations use token colors only; alt text correct (empty for decorative).

## 8. States
- [ ] Default, hover, focus-visible, pressed, disabled, loading, error, success, selected, empty are drawn or explicitly deferred.
- [ ] Focus ring is visible, at least 3:1, and not clipped.
- [ ] Error states say what happened and how to recover.

## 9. Content stress
- [ ] Strings 2x longer and very short; 0, 1 and many items; large numbers.
- [ ] Missing image, slow network, offline; skeletons match the final layout.
- [ ] Text scaled to 200% without loss of content or function.
- [ ] Mixed-direction text and bidi isolation tested (Mode FA).

## 10. Motion
- [ ] Every animation has a purpose (orient, confirm, guide).
- [ ] Duration and easing come from tokens; reduced-motion alternative exists.
- [ ] Motion direction follows the reading flow.

## 11. Accessibility and ergonomics
- [ ] Targets at least 44 x 44 pt (iOS), 48 x 48 dp (Android) or 24 x 24 CSS px (WCAG 2.2 AA floor); primary actions larger.
- [ ] Spacing between targets; one-hand reach for frequent actions.
- [ ] Focus order matches reading order; icon-only controls have accessible names.
- [ ] Destructive actions are separated and confirmed or undoable.

## 12. Noise, balance and handoff
- [ ] Density, whitespace and grouping support the task; no mandatory whitespace percentage or seven-element/group cap. Preserve all content and capabilities.
- [ ] Grayscale and blur views: one focal point, balanced masses.
- [ ] Squint test and 3-second test pass; primary action found first.
- [ ] No hardcoded fills, strokes, radii, spacing or text properties outside variables and styles.
- [ ] Handoff notes: component-to-code hints, responsive rules, export specs, license notes.

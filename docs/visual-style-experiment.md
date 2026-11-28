# BATE-BOLA Rio — Visual style experiment

## Goal
Compare the same Rodado character in two render styles before committing to production art: (A) low-poly stylized 3D isometric; (B) 3D model rendered at low resolution with pixel-art presentation (2.5D).

## Controlled conditions
- Same character silhouette, proportions, mask, palette, arena, movement speed and hitbox.
- Same fixed orthographic isometric camera, 360-degree character movement, input and lighting direction.
- No camera pan, zoom or rotation.
- Browser-first, keyboard and touch controls considered separately.

## First playable vertical slice
- One small arena; Rodado player versus one bot.
- Move, basic attack, one special ability, HP, damage, knockback, respawn.
- No matchmaking, clans, progression, cosmetics, or networked play in this phase.
- Keep gameplay simulation independent of rendering mode.

## Evaluation
- Character readability at actual gameplay size (especially mask, skirt and sleeves).
- Animation clarity and attack telegraphing.
- Frame pacing on a mid-range phone and desktop.
- Time and complexity required to add a second character.
- Visual preference based on side-by-side gameplay, not static screenshots.

## Release gates
1. Both modes render the same playable scene.
2. Character stays fully visible at fixed camera scale.
3. Switching styles does not change gameplay mechanics.
4. Preview deployment is verified before any merge to main.

## Scope guardrail
A low-resolution render of a 3D model is not hand-authored 2D pixel art. If that look fails, evaluate a separate sprite-based approach rather than assuming equivalent costs.

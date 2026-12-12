---
name: pic-to-torn-anime
description: Transform an uploaded photo into a seamless half-photograph, half-2D cel-shaded anime torn-paper collage. Use for pic-to-torn-anime or 半照片半动漫撕纸画.
---

# Photo & Anime Torn Paper Collage

Use the user's uploaded photo as the sole composition reference. If no photo is supplied, request one. Use image generation to produce one finished image.

## Core prompt

用同一张照片做真实纸张拼贴。一边完整保留原摄影，另一边在完全相同的构图位置画成清爽的二维赛璐璐动漫。沿交界露出不规则白纸纤维和薄投影，接缝两侧光向和透视对齐。

## Execution

- Default to a roughly 50/50 vertical split, original photography on the left and anime on the right. Adapt the seam to the subject and honor user-specified orientation.
- Preserve the source aspect ratio, framing, camera angle, subject placement, pose, expression, hairstyle, clothing, background and lighting.
- Keep the photographic half as faithful to the original as possible. Do not intentionally retouch, zoom, recolor or redraw it.
- Render the anime half with clean expressive linework, flat colors, controlled cel shading and recognizable facial features. Preserve age and proportions.
- Align eyes, nose, mouth, shoulders, clothing seams and background geometry across the tear. The result depicts one continuous scene, not two separate portraits.
- Use a narrow, irregular white torn-paper edge with visible paper fibers, subtle thickness and a thin realistic contact shadow. Avoid a straight digital divider or a wide gap.
- Keep the background continuous in perspective and color. No extra doodles, text, logos or watermarks unless requested.

## Quality checks

Check composition, identity, facial landmark alignment, consistent light direction, natural paper texture and the distinction between photographic and illustrated halves. Return a single finished image. Do not claim pixel-exact preservation if the generation tool redraws the photo. If image generation is unavailable, explain the limitation.

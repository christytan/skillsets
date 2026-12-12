---
name: pic-to-impasto
description: Transform uploaded photographs into luminous miniature 3D impasto oil paintings on warm white textured paper, optionally paired with the original photo in a 3:4 comparison poster. Use when asked for pic-to-impasto, miniature impasto, or 微缩厚涂油画.
---

# Pic-to-Impasto

## Workflow
1. Use the uploaded photograph as the visual reference. If none is provided, ask for one.
2. Preserve the number of subjects, recognizable identity, facial features, clothing, poses, proportions, object structure and narrative relationships.
3. Use an available image generation/editing tool to render the artwork according to the prompt below. Do not merely return a prompt unless requested. If image generation is unavailable, explain this and provide the prompt.
4. Default to Art Only Mode; use Comparison Mode when requested (as in the tested example). Honor explicit aspect ratio and typography preferences.

## Output modes
- **Art Only:** A standalone 3:4 vertical miniature impasto artwork on warm white paper.
- **Comparison:** A 3:4 vertical poster divided into two equal halves. Upper half: original photograph with only subtle color grading and natural background extension if necessary; no stretching or subject alteration. Where exact preservation is required, composite the actual source photo rather than regenerating it. Lower half: miniature impasto artwork. If exact compositing is unavailable, disclose that limitation.

## Core prompt
以上传照片为内容来源，提取最具辨识度的主体、轮廓、动作和叙事关系，重构为3D厚涂油画风格的微缩景观艺术作品。保留人物身份、五官、数量、姿态、比例、服装及核心场景关系，不机械复刻照片。

使用厚重油彩、调色刀笔触、层叠色彩和雕塑般的体积感重新塑造主体。保留明显颜料堆积、刮刀痕迹、起伏边缘、纸张纹理和半手工塑形感。厚涂集中于水面、云层、色带与局部高光，主体精致立体，具有真实油彩物质感。

采用大面积暖白留白，居中或轻微偏心的斜向主轴。在明亮白色纹理纸面上，以一抹与原图主题相关的清透厚涂色带承托主体，色带可转化为水面、地面、路径、光带或抽象风景切片。主体与色带自然交互，适度加入倒影、波纹、光斑或延展笔触。背景仅保留少量与主题相关的云层、太阳、雾气或自然意象，形成轻盈诗意的空间层次。

从原图提取最明亮、鲜活的颜色重新调制，不做平均取色。提高明度与纯净度，根据原图灵活使用天空蓝、湖水青、嫩绿、暖黄、珊瑚橙、桃粉。以大量纯净暖白作为呼吸空间，局部暖橙、金黄或粉红作为点睛色。柔和温暖光线与自然接触阴影突出微缩实体感。

文字排版：从主体、地点、情绪或象征意义提炼简短英文标题，搭配极少量副文，使用克制的艺术出版物式排版，置于留白区域。不要虚构地点或身份。用户要求无文字时完全省略。

整体呈现明亮白底、鲜活厚涂、清透色彩、微缩主体、大面积留白与温暖光感共同构成的高级治愈气质。

避免主体失真、错误五官、多余人物、错误肢体、物体结构错误、平面插画、水彩、动漫、Q版、塑料3D、灰暗脏色、荧光色、复杂背景、画面过满、文字过多、品牌标志和水印。

## Quality check
Check subject count, recognizable features, pose, paint relief, negative space, palette, and requested layout. For comparison mode, verify the upper photograph has not been distorted or replaced if exact preservation was requested.

## Example invocations
- Use pic-to-impasto.
- Use pic-to-impasto, Comparison Mode, 3:4.
- Use pic-to-impasto, Art Only, no text.

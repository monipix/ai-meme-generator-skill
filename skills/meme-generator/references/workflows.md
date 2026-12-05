# Monipix Meme Generator — Specialized Workflows

## 1. Modern Social Caption-Bar Meme on a User Photo

Use when the user attaches a photo and wants a clean Twitter/Instagram/Slack style caption strip above the image.

1. **Upload the custom photo first**: Call `upload_meme_image` with the attached image or HTTPS URL. Never pass a local file path.
2. **Render with `caption_bar`**: Call `create_meme` with the returned `image_url`, `layout: "caption_bar"`, `top_text` for the white top strip, and `uppercase: false` when conversational sentence case reads more naturally.
3. **Deliver**: Confirm watermark-free rendering, dimensions, format, durable output URL, and 0 credits used.

## 2. Instant Starter-Template Classic Meme

Use when the user has a joke or punchline without supplying a custom photo.

1. **Skip upload**: Do **not** call `upload_meme_image` when using a starter template. Optionally call `list_meme_templates` if the user wants to browse options first.
2. **Match template to tone**:
   - `midnight`: developer, product, or late-night hot-take memes.
   - `split`: expectation vs reality or two-beat contrasts.
   - `sunset`: celebratory wins and bold reaction captions.
   - `breaking`: urgent announcement parodies and headline jokes.
3. **Render**: Call `create_meme` with `template`, `layout: "classic"`, `top_text`, and/or `bottom_text` (at least one is required).

## 3. Lightweight WebP / JPEG Meme Export

Use when the user wants a smaller file for instant chat, Discord, or social posting.

1. **Choose output format and font size**: Pass `output_format: "webp"` or `"jpeg"` and an explicit `font_size` (`16–120`) if the user asks for larger or smaller caption typography.
2. **Deliver**: Report format, dimensions, file size, durable output URL, zero watermark, and 0 credits.

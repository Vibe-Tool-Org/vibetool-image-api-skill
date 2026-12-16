# Prompting and settings

**Structure:** subject first, then setting, light and mood, then camera or art direction. Concrete beats vague: "an old fisherman mending a blue net on a wooden pier at sunrise, warm backlight, shallow depth of field" beats "a fisherman".

**Length:** about 20 to 60 words. Long lists of adjectives dilute the picture.

**Negative prompt:** things to avoid, comma separated: "extra fingers, text, watermark, blurry".

**Style:** pick one style id from `list_image_styles` and keep it for the whole set. Mixing styles makes a set look like different artists made it.

**Ratio:** `9_16` for stories, shorts and phone wallpapers; `16_9` for thumbnails, banners and video frames; `1_1` for posts and avatars.

**Same character in many pictures:** save a character blueprint in the dashboard (tab Blueprints), then pass `character_id` (and `environment_id` for a place) with a new scene each time. Without a blueprint the face changes from picture to picture.

**Text inside images** is unreliable. Add lettering afterwards in an editor.

**Iterate:** change one thing at a time (light, lens, setting) so you know what caused the difference.

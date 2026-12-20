# WP Multi Post Adder

A simple WordPress admin plugin for creating multiple posts from one screen.

## Overview

WP Multi Post Adder adds a custom **Add Multiple Posts** page inside the WordPress admin dashboard. Instead of creating posts one by one, users can choose how many posts they want to add, fill in each post title and content, select a category, add hashtags/tags, choose featured images, and submit everything together.

The plugin is useful for WordPress sites that need to publish or prepare several posts quickly, such as blogs, content-heavy websites, news-style sites, or testing environments where many sample posts are needed.

## Features

- Add multiple WordPress posts from a single admin page
- Choose the number of posts dynamically
- Add a title and rich text content for each post
- Select one or more categories from a searchable checkbox dropdown (shown as `Parent › Child`)
- Add comma-separated hashtags/tags
- Upload or select a featured image for each post
- Add custom fields / post metadata
- Publish posts immediately, schedule them, or save them as drafts
- Basic admin styling for a cleaner editing workflow
- Translation-ready plugin structure
- Automation box: fill placeholders in each post with one click (title translation, download link, image file name)
- One-click updates from GitHub right inside the WordPress dashboard
- Add Posts with AI: pick images, load a setup file, add notes, and let Claude, Gemini, DeepSeek or Qwen write each post's title, image ALT text and description

## Technologies Used

- PHP
- WordPress Plugin API
- JavaScript / jQuery
- WordPress Media Library
- WordPress Editor API
- CSS

## Installation

1. Download or clone this repository.
2. Copy the plugin folder into your WordPress `wp-content/plugins/` directory.
3. Go to the WordPress admin dashboard.
4. Open **Plugins** and activate **Multi Post Adder**.
5. Go to **Posts → Add Multiple Posts**.

## Usage

1. Open **Posts → Add Multiple Posts** in the WordPress dashboard.
2. Enter the number of posts you want to create.
3. Select one or more categories.
4. Add optional hashtags/tags.
5. Fill in each post title, content, featured image, and custom fields.
6. Click **Publish Posts** to publish them immediately, or **Save as Draft** to save them for later editing.

## Automation

Tick **Automation** on the Add Multiple Posts page to show the Automation box and a row of buttons on every post. Put these placeholders in the post content (or in a content preset), then click the buttons to fill them in:

| Placeholder | Button | Replaced with |
| --- | --- | --- |
| `{translated_title}` | Translate title | The post title translated from Persian to English (Google Translate) |
| `{download_link}` | Download link | The **Download link pattern** from the Automation box, with `{file_name}` filled in for that post |
| `{file_name}` | File name | The featured image's file name, without extension |
| `{custom_text}` | Custom text | The **Custom text** from the Automation box, exactly as typed (text or HTML) |

Each post's buttons work independently. **Run all** runs every automation on one post, and **Run all automations on every post** does it for every post. Clicking a button again updates the value it inserted before, e.g. after changing the featured image. The Automation on/off state, the download link pattern and the custom text are remembered per user.

Example pattern: `https://dl.example.com/files/{file_name}.zip`

Developers can change the translation languages with the `mpa_translate_source_lang` and `mpa_translate_target_lang` filters.

## Add Posts with AI

**Posts → Add Posts with AI** creates one post per image, with help from Claude, Gemini, DeepSeek or Qwen:

1. **Images** – select or upload images (drag to reorder). The number of images is the number of posts. Switch on **Add hints** to give an image a 1–3 word hint (e.g. “oak”); the AI treats it as the main subject of the title.
2. **Setup file** – load a JSON setup file (required). It sets everything except the number of posts.
3. **Prompt** – notes that help the AI understand the images.
4. **Generate** – for each image the AI writes:
   - a descriptive, SEO-friendly **post title**,
   - short **image ALT text** (≤ 125 characters), also saved as the **image title**,
   - a short **description**, placed where `{custom_text}` is in the post content (or at the top if there is no `{custom_text}`).

For a series of similar images, each request also tells the AI the image's position in the series and the titles already written for the others, so every post gets a distinct title.

**Send images in groups:** in the Prompt step, *Send images* can be set to groups of 3, 5, 8 or 10 (default under **Images per request** in the AI settings). The AI then sees a whole group at once and compares the photos, which works best for series of very similar images. Images in a group are sent at up to 1024 px. If a group request fails, or the AI skips an image, those images are redone one at a time automatically, and the rest of that run continues one at a time.

Failed images can be retried. Then the normal Add Multiple Posts page opens, filled in, so everything can still be checked and edited before publishing. The image ALT text and title are saved when you publish, schedule or save as draft.

### AI settings (Settings → MPA Settings → AI)

- **Provider:** Claude, Gemini, DeepSeek or Qwen (only the selected provider's settings are shown).
- **API keys:** from the [Claude Console](https://platform.claude.com/settings/keys), [Google AI Studio](https://aistudio.google.com/api-keys), the [DeepSeek Platform](https://platform.deepseek.com/) or [Alibaba Cloud Model Studio](https://www.alibabacloud.com/help/en/model-studio/first-api-call-to-qwen). Qwen also needs the workspace **base URL** (ends in `/compatible-mode/v1`). A Claude.ai or Gemini app subscription is not the same as API access. Keys are stored on the server and never sent to the browser.
- **Models:** “Check key & load models” lists the models your key can use. The model must accept images.
- **Backup model (optional):** when the main model is overloaded (“high demand”), each image is retried twice automatically and then sent to the backup model.
- **Language, title length, description length, default prompt.**

Images are scaled down to at most 1568 px before sending. Offloaded media (images moved to a CDN or cloud storage by plugins such as WP Offload Media) works too: when an image is not on the server, it is downloaded from its CDN URL first. AI writing needs internet access.

## Setup files (import / export)

Use **Export setup** (next to the page title) to save the current setup as a `.json` file, and **Import setup** to load it again later or on another site. A setup file covers:

- **Global Adjustments:** number of posts, categories, hashtags, content preset
- **Global Custom Fields:** on/off and the fields
- **Automation:** on/off, download link pattern and custom text

Anything empty or missing in the file is left as it is on the page, so you can keep partial setup files. Categories are stored with their ID and full path (e.g. `Software › Windows › Utilities`), so categories with the same name under different parents are never mixed up. On another site they are matched by path. Categories or presets that can't be found are skipped and listed in a notice.

## Scheduling

Turn on **Scheduling** (above the Publish button) to publish the posts later:

- **All at once** – every post is published at the chosen date and time.
- **One by one** – the first post at the chosen time, then one post every 15 min, 30 min, 1 h, 2 h, 3 h, 6 h, 12 h or 24 h.

Each post shows its publish time while scheduling is on, and the Publish button becomes **Schedule Posts**. Times use the site timezone (Settings → General). Save as Draft ignores scheduling. The on/off state, mode and interval are remembered per user.

## Updates from GitHub

The plugin updates itself from this GitHub repository, just like plugins from wordpress.org: new versions appear under **Dashboard → Updates** and **Plugins**, with an **Update now** link and support for WordPress auto-updates.

### Publishing a new version

1. Make your changes.
2. Increase the `Version:` number in the header of `multi-post-adder.php` (e.g. `1.5` → `1.6`). **WordPress only offers an update when this number goes up.**
3. Commit and push to `main`.

Sites check GitHub roughly every 12 hours. To check immediately, use **Settings → MPA Settings → Updates → Check for updates now**, the **Check for updates** link under the plugin on the Plugins screen, or **Dashboard → Updates → Check again**.

### Settings (Settings → MPA Settings → Updates)

| Setting | Description |
| --- | --- |
| Repository | `owner/repository` to update from. Default: `ali-soheili/wp-multipost-adder`. |
| Update source | **Branch** (default): update when the version on the branch is higher. **Releases**: update only when you publish a GitHub Release; the tag (`v1.6` or `1.6`) is the version, and an attached `.zip` is used if present. |
| Branch | Branch to follow in Branch mode. Default: `main`. |
| Access token | Only for private repositories. Create a fine-grained token with read-only **Contents** access to this repo. |

Requires WordPress 5.8 or newer (uses the `Update URI` plugin header). The plugin folder name on the site is kept as-is during updates.

## Offline / intranet use

The plugin loads only its own files and WordPress's built-in scripts, styles and icons; nothing comes from a CDN. On a site without internet access everything works except three optional online features:

- **Translate title** needs Google Translate. Offline it stops after about 6 seconds with a clear message.
- **Add Posts with AI** needs an online AI provider.
- **Updates from GitHub** can be turned off under **Settings → MPA Settings → Updates → Update checks**. If left on, a failed check is retried at most every 6 hours.

Scheduled posts are published by WP-Cron, which runs on your own server and needs no internet.

## Project Structure

```text
wp-multipost-adder/
├── multi-post-adder.php   # Main WordPress plugin file
├── mpa-script.js          # Admin-side JavaScript for dynamic post fields
├── mpa-style.css          # Admin page styling
├── mpa-ai.js              # Add Posts with AI wizard + AI settings tab
├── includes/
│   ├── class-mpa-ai.php              # AI settings, Claude/Gemini requests
│   └── class-mpa-github-updater.php  # Updates from GitHub
├── languages/             # Translations (fa_IR)
├── LICENSE                # Proprietary License
└── README.md
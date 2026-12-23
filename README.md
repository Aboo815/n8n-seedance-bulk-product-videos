# Bulk AI product videos in n8n with the Seedance 2.5 API

[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

A free n8n workflow template. It reads product images and prompts from Google Sheets, generates videos with the Seedance 2.5 image-to-video API, saves them to Google Drive and writes the links back to the Sheet.

![n8n workflow canvas](workflow.png)

## Quick start

1. Download [`seedance-bulk-video-n8n.json`](seedance-bulk-video-n8n.json).
2. In n8n, create a workflow, open the **...** menu and choose **Import from file**.
3. Follow the yellow note on the canvas, or the full guide in [TEMPLATE_LISTING.md](TEMPLATE_LISTING.md).

[`products-template.csv`](products-template.csv) has the column headers and sample prompts. After you import it into Google Sheets, rename the tab to `Products` and replace the image links.

## What it handles

- **Resumes safely.** The task ID is saved as soon as a video is submitted, so a second run does not submit it again.
- **Reports problems per row.** One rejected image or failed video does not stop the others.
- **Keeps the first test small.** It handles 3 rows per run until you change the limit.

## How much does it cost?

The workflow is free. You pay only for the videos you generate. Estimated prices for Seedance 2.5 on PxRouter Enterprise Direct, checked on 2026-12-23:

| Resolution | Official list price | Enterprise Direct | 100 five-second videos |
|---|---|---|---|
| 480p | $0.104 / sec | $0.0714 / sec | $35.70 |
| 720p | $0.231 / sec | $0.1587 / sec | $79.35 |
| 1080p | $0.569 / sec | $0.3927 / sec | $196.35 |

Estimates are for 16:9 output. The final charge follows actual usage.

## FAQ

**Can I use n8n to create product videos from images in bulk?**
Yes. Put one image link and one prompt in each row of a Google Sheet. The workflow turns every row into a video and saves it to Google Drive.

**Which video model does it use?**
Seedance 2.5 by default (`doubao-seedance-2.5-tp`). Change `model` in **Set your values** to use another one.

**Am I charged for failed videos?**
No. Failed tasks are not charged on PxRouter. Completed videos are billed even if you decide not to use them.

**Can I use a different API provider?**
Yes, if it offers ModelArk-compatible task endpoints. Change `api_base_url` and `model`, and use that provider's key.

## API

The workflow uses the ModelArk-compatible endpoints `POST /api/v3/contents/generations/tasks` and `GET /api/v3/contents/generations/tasks/{id}`. The default base URL is PxRouter's.

Access is through PxRouter's Enterprise Direct official channel. Seedance costs 25%-61% less than official list prices, with per-second billing, no waitlist and low-threshold paid testing. Failed tasks are not charged. See [current Seedance API prices](https://pricing.pxrouter.com/?utm_source=n8n&utm_medium=template&utm_campaign=workflow).

## Tested with

- Imported in the n8n 2.49.9 editor and run end to end there against simulated Google and video API responses. The tests covered success, slow tasks, rejected images, failed generation, a temporary API error, a failed Drive upload, a timeout and a second run.
- Every node version and parameter checked against the n8n 3.7.4 node package.

## Related

- [ai-video-pricing-mcp](https://github.com/Aboo815/ai-video-pricing-mcp): estimate AI video costs in Cursor or Claude Desktop

This template is maintained for PxRouter. MIT licensed.

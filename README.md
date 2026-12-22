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

## API

The workflow uses the ModelArk-compatible endpoints `POST /api/v3/contents/generations/tasks` and `GET /api/v3/contents/generations/tasks/{id}`. The default base URL is PxRouter's.

Access is through PxRouter's Enterprise Direct official channel. Seedance costs 25%-61% less than official list prices, with per-second billing, no waitlist and low-threshold paid testing. Failed tasks are not charged. See [current Seedance API prices](https://pricing.pxrouter.com/?utm_source=n8n&utm_medium=template&utm_campaign=workflow).

## Tested with

- Imported in the n8n 2.49.9 editor and run end to end there against simulated Google and video API responses. The tests covered success, slow tasks, rejected images, failed generation, a temporary API error, a failed Drive upload, a timeout and a second run.
- Every node version and parameter checked against the n8n 3.7.4 node package.

## Related

- [ai-video-pricing-mcp](https://github.com/Aboo815/ai-video-pricing-mcp): estimate AI video costs in Cursor or Claude Desktop

This template is maintained for PxRouter. MIT licensed.

# Auto-Generate E-commerce Product Videos in Bulk using Seedance 2.5 API (Google Sheets -> AI Video -> Drive)

Turn a Google Sheet of product photos and prompts into finished short videos, saved to Google Drive, with each video link written back to its row.

## Who is this for

- E-commerce sellers who need a video for every product listing
- Agencies that produce ad variations for several clients
- Short-drama and content studios that animate still frames in batches

## Use cases

- Create 5-second product clips for Shopify, Amazon, TikTok Shop or Instagram
- Test several prompts for the same product photo by adding one row per prompt
- Refresh a catalog in small batches, with the Sheet as the progress tracker

## How it works

1. Reads rows from Google Sheets and skips finished, failed or incomplete ones.
2. Sends each image and prompt to the Seedance 2.5 API, and saves the task ID to the Sheet.
3. Checks all tasks every 15 seconds until each one finishes or reaches the check limit.
4. Downloads each finished video, uploads it to Google Drive and writes the Drive link to the row.

If a run stops halfway, run it again. Rows that already have a task ID resume, so they are not submitted or charged twice.

## Requirements

- A Google account with Google Sheets and Google Drive credentials in n8n
- An API key for a ModelArk-compatible Seedance 2.5 endpoint. The template is set up for [PxRouter](https://pricing.pxrouter.com/?utm_source=n8n&utm_medium=template&utm_campaign=workflow).

**About the default API.** PxRouter provides Seedance through its Enterprise Direct official channel. Seedance costs 25%-61% less than official list prices, with per-second billing, no waitlist and low-threshold paid testing. Failed tasks are not charged. This template is maintained for PxRouter.

## Setup

1. **Sheet.** Create a Google Sheet with a tab named `Products` and these headers in row 1: `image_url`, `prompt`, `status`, `task_id`, `video_url`, `note`. Fill in the first two columns. Image links must open without a login.
2. **API key.** Sign up at PxRouter, top up from $3 and create a key in the **Seedance 2.5 / 2.6 (doubao-tp)** group.
3. **API credential.** Open **Submit video task**, create a **Bearer Auth** credential and paste the key. Select the same credential in **Check task status**.
4. **Google credentials.** Select your Google Sheets credential in the four Google Sheets nodes, and your Google Drive credential in **Upload to Google Drive**.
5. **Values.** Open **Set your values** and paste your Sheet link and Drive folder link.
6. **Run.** The first run handles 3 rows. At 480p on Enterprise Direct ($0.0714 per second), three 5-second videos cost about $1.07.

## Customization

Edit these in **Set your values**:

| Value | Default | Notes |
|---|---|---|
| `resolution` | `480p` | Or `720p`, `1080p`. See the cost table below |
| `ratio` | `adaptive` | Or `9:16`, `16:9`, `1:1`, `4:3`, `3:4`, `21:9` |
| `duration_seconds` | `5` | 4 to 30 |
| `generate_audio` | `false` | Set to `true` for sound |
| `max_rows_per_run` | `3` | Raise it after a successful test |
| `max_checks` | `80` | 80 checks x 15 seconds = 20 minutes |

### Cost per video

Seedance 2.5 on PxRouter Enterprise Direct, image to video, checked on 2026-12-23. Official prices are BytePlus list prices.

| Resolution | Official | Enterprise Direct | One 5-second video | 100 five-second videos |
|---|---|---|---|---|
| 480p | $0.104 / sec | $0.0714 / sec | $0.36 | $35.70 |
| 720p | $0.231 / sec | $0.1587 / sec | $0.79 | $79.35 |
| 1080p | $0.569 / sec | $0.3927 / sec | $1.96 | $196.35 |

These are estimates for 16:9 output. The final charge follows actual usage, and the price shown at order time applies.

To run it automatically, replace **Start** with a Schedule Trigger. Leave enough time between runs so that they do not overlap.

## Status values

| `status` | Meaning | What to do |
|---|---|---|
| `submitted` | Task sent, video not saved yet | Run the workflow again to resume |
| `done` | Video is in Drive | Nothing |
| `upload_failed` | Video is ready, but Drive upload failed. `video_url` holds a temporary link | Fix the Drive credential or folder, then run again |
| `submit_error` | The API rejected the request. See `note` | Fix the row, then clear `status` |
| `failed` | Generation failed. See `note` | Edit the prompt, then clear `status` and `task_id` |

## Limitations

- Links returned by the API expire, which is why videos are copied to Drive.
- Videos in Drive keep the sharing settings of the destination folder.
- Submissions are not retried automatically, to avoid duplicate charges.
- Use images you have the right to use. The API reviews reference images and can reject them.

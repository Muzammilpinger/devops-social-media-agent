# DevOps Social Media Agent

An n8n workflow for a personal DevOps portfolio. One idea becomes separate LinkedIn, X, and Instagram drafts for startup engineering teams, technical recruiters, and DevOps practitioners. A matched image and the drafts go to a reviewer. The workflow writes one calendar row per platform after approval.

## Setup

1. Import `workflow.json` into n8n. The workflow was assembled against n8n 2.50.8.
2. In **Edit Fields**, enter your idea, tone, a future `post_at` with a timezone offset, and your own address as `reviewer_email`.
3. Create a Google spreadsheet and enter these headers in row 1: `post_at`, `platform`, `text`, `image`, `status`. Set `spreadsheet_id` to the ID from its URL and `calendar_tab` to the tab name.
4. Connect your Gemini API credential to **Google Gemini Chat Model** and **Generate Brand Image**. Select an image model your credential can access if the configured image model is unavailable.
5. In Google Cloud Console, enable Gmail, Google Drive, and Google Sheets APIs. Create a Web OAuth client, add the exact redirect URL shown in n8n, and add your Google account as a test user if the app is in External testing mode.
6. Connect Gmail, Google Drive, and Google Sheets credentials to their respective nodes. Test with the same Google account as reviewer so it can open the image uploaded to its Drive. Keep n8n running and open localhost approval links on the machine running n8n.

## Run

Click **Execute workflow**. Review the drafts and linked image in the email. **Approve** creates three Sheet rows. **Decline** creates no rows. A draft with an X value of 280 characters or more stops before image generation. The Sheet is a content calendar for manual publishing.

## Design choices

- The brand voice prioritizes concrete technical decisions and verified outcomes in language a recruiter can follow.
- The structured parser separates the platform drafts and image prompt. The length check is a separate condition because model-generated text can exceed the limit.
- One square image serves all three drafts. Gemini is attempted first. If Gemini returns an error, the workflow renders a local SVG cover using the idea. Drive stores the review copy and the calendar records its link.
- The approval condition requires an explicit boolean true. Gmail supplies the decision and Sheets records the approved schedule.

## Evaluation

I ran ten distinct ideas through the same draft-generation chain, producing 30 drafts. The platform check used 2–4 short paragraphs for LinkedIn, under 280 JavaScript character units for X, and a caption of at most 500 units with at least one hashtag for Instagram. The banned phrase check looked for “game changer” and “revolutionary.” The CTA check required an explicit closing question. Brand voice and grounding were reviewed manually for practical technical language and unsupported claims.

| Check | Passed |
| --- | ---: |
| Platform fit | 30/30 |
| Banned phrases absent | 30/30 |
| Explicit CTA | 10/30 |
| Brand voice and grounding | 12/30 |
| All four checks | **2/30 (6.7%)** |

The main gaps were missing questions on X and Instagram and stronger claims than the source ideas supported. These are drafts for review. The per-draft scores are in [evaluation.csv](evaluation.csv).

## Integration test and demo

The live approval run uploaded a fallback cover, delivered the Gmail message, and added three approved calendar rows. A second live run was declined, and the calendar stayed at three rows.

[Two-minute demo walkthrough](https://drive.google.com/file/d/1N5PpqWA2Og5u7fdDOX-7YQvu4diRtTXV/view) showing the recorded run inputs, draft excerpts, cover, approval and decline outcomes, calendar rows, and evaluation. The video uses annotated frames based on live execution data.

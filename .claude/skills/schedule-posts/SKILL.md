---
name: schedule-posts
description: Using the owner's own computer and browser, schedule the content the owner approved in content-out/<date>/schedule.md on Stibee, Instagram (Meta Business Suite), YouTube Studio and LinkedIn, and add it to the website ahead of time so it appears there when it goes out. Use only when the owner says "예약해줘", "올려줘" or "/schedule-posts". Never post anything immediately.
---

# Schedule posts (on the owner's computer)

Reply in Korean. This skill controls the owner's browser and posts content publicly, so follow these rules.

## Rules

- Only schedule items in `content-out/<date>/schedule.md` whose status is **승인**. Skip any that are waiting for review, and tell the owner.
- **Always schedule. Never publish now.** If a screen only has a "지금 게시" or "Publish" button and you can't find a scheduling option, stop and ask the owner.
- Use only accounts that are already logged in. Never type passwords or two-factor codes; if you're asked to log in, ask the owner to do it.
- **Before clicking the final "예약" button**, take a screenshot of the date, time, account and the first lines of the caption, and check them against `schedule.md`. If anything differs, stop.
- If an upload fails, retry once. If it fails again, record the failure and move on to the next item.

## Order and where to go

1. **Newsletter → Stibee** (stibee.com). The KO and EN address books are separate. Do each one the same way:
   1. In that address book, **copy the most recently sent email**.
   2. In the copy, change only the **issue number in the subject line** (use `newsletter/meta.txt`), then **replace the whole HTML code** with this week's file. Change nothing else.
   3. Send a test email to the owner's own address and ask the owner to check it.
   4. Only then set a **scheduled send**: KO Tuesday 08:00 **KST**, EN Tuesday 08:00 **UK time**. Check that Stibee's time zone setting matches.
2. **Instagram card news and Reels → Meta Business Suite** (business.facebook.com > Planner/Content)
   - Card news: create a post, upload the PNGs in the order 01, 02, …, enter the caption, then schedule.
   - Reels: create a reel, upload the mp4 and the cover image, enter the caption, then schedule.
   - **From the 12/14-week batch (owner, 2026-12-02): Instagram is Korean only.** Term posts go only with card news (C1, C2) and series A and B shorts: KO post, then the term post 30 minutes later. Cartoon, S1, S2 and S3 reels go up alone. Don't put English posts on Instagram. Up to 12/13 the old trio KO → term → EN stays as already scheduled.
   - **Term posts (T rows):** upload the four `terms/verify` PNGs in the order body1 → body2 → body3 → cta, with `terms/caption.txt`. If C1, C2, series A or series B has no term post, stop and tell the owner.
   - If instagram.com asks for a login, use Business Suite (Create post / Create reel). It works without the instagram.com session. Steps that worked on 2026-12-02:
     - Patch `HTMLInputElement.prototype.click` to catch the file input the Add button creates.
     - For videos over 10 MB, put the chunks together **before** clicking Add Video, then set the File on the caught input in the same script. The input stops listening if you wait. (2026-12-09: the video only attached once an `input` event was dispatched, about 300 ms after the caught click; `change` alone did nothing. For the cover image, append the caught input to the page instead and use the file-upload tool on it.)
     - LinkedIn schedule dialog: typing into the date field doesn't take; set it with `execCommand('insertText')` on `#share-post__scheduled-date`, then click the time in the list.
     - For reels, choose **Schedule** in Share (the default is Share now).
     - Business Suite has no AI-label switch for reels.
   - Afterwards, check that every item is in Business Suite's scheduled list. That list doesn't show posts scheduled on instagram.com itself; check those on instagram.com/scheduled_content/ while signed in as bio.on_insight.
3. **YouTube Shorts → YouTube Studio** (studio.youtube.com, the BIO:ON Insight channel)
   - **From the 12/14-week batch, Korean Shorts only**, Monday, Wednesday and Friday at 19:00 KST (owner, 2026-12-08) (10:00 UK; the scheduler shows GMT+0000).
   - Upload the video and enter the title and description. Select **Not made for kids** and set altered content to **No**, then in Visibility choose **Schedule** and set the date and time.
   - After clicking 예약, a "콘텐츠를 아직 검토 중입니다" notice may appear: press 확인, then wait for "동영상 예약됨".
   - Don't leave the page while the upload runs; a "Leave site?" prompt means it hasn't finished.
4. **LinkedIn → the BIO:ON page** (post as the page, not the personal profile)
   - Card news: separate KO and EN posts. Upload the card images (or a PDF made from them) with `caption-linkedin-ko.txt` / `caption-linkedin-en.txt`, then use the clock icon to schedule. EN goes at 08:30 UK on the KO post's Korean date.
   - **From the 12/14-week batch:** the English cut of each short goes up as a LinkedIn video post at 08:30 UK the day after the Korean short. Use `caption-en.txt` shortened to 3–5 lines plus a source link.
5. **The website (bioon-website)**: put the week's approved newsletter and card news on the site now. The site keeps each one hidden until its time and then shows it by itself, so nothing needs doing on the day.
   - Newsletter: the `publish-issue` skill, part A, with `newsletter/BIO.ON Insight KO|EN #<n>.html`. The issue appears at 08:00 on its date (KO Korean time, EN UK time), when Stibee sends it.
   - Card news: the `publish-cardnews` skill with `cardnews/<slug>/ko` and `/en` (the `verify/` PNGs are used as they are). Use `--date` = the KO Instagram post date and `--issue` = this week's issue slug when the episode is based on it. It appears at 08:30 Korean time on that date. If the post time in `schedule.md` is different, add `--publish-at`.
   - One branch and PR for the whole week. Merge it once lint, build and the `next start` checks pass (the owner has approved merging these). Only add approved items.
   - Lists, the home page and the sitemap pick each item up within about 10 minutes of its time. Before that, its page exists at its URL but nothing links to it.

## Recording and reporting

- For each item in `schedule.md`, change its status to **예약됨 (<platform>, <KST time>)**. If you can see a scheduled-post link or ID, record it too.
- In `BIO.ON/cardnews/posting-log.md`, change each trio's status to `scheduled`, with the times.
- Report in Korean:
  - The list of scheduled items (platform, language, date and time), including when each one goes live on the website, with the PR link
  - Items that failed or were skipped, and why
  - What the owner needs to check (e.g. the Stibee test email)

## Tidy up (after every item is 예약됨)

- In `content-out/<date>/`, send these to the Recycle Bin (never delete them permanently):
  - `_unused/` and `_verify/`
  - the copied `cardnews/assets/`. The originals are in the card news design folder; copy it back if a card ever needs re-rendering.
  - any temporary upload or checklist files
- Keep the newsletter, the card HTML and PNG files, the captions, `schedule.md` and `PROGRESS.md`.
- Ask the owner before running `C:\Users\yaehy\dev\bioon-shorts\scripts\cleanup.ps1 -Apply`. It clears the render cache and old short versions. Run it without `-Apply` first and show the preview.

# Daily social routine (Threads, Instagram Stories, Pinterest, TikTok)

> **CLOSED for shopping content, 2026-12-29.** Amazon closed the affiliate account and the owner stopped Vonguul Picks and
> Vonguul Clarity. Never post, mention or link to them, Amazon, product guides or shopping. No article posts, info posts,
> Pinterest pins, voiceovers or product proposals. Only three parts of this file are still used, by the Movement task: the
> **Threads**, **Instagram Stories** and **TikTok** browser procedures. Everything else is kept as an archive.

Runs every day at 1:00 PM (changed from 10:00 AM on 2026-12-06) as the scheduled task `vonguul-daily-social`. Owner: offbahr@vonguul.com.
Sites: Vonguul Picks (`C:\Users\laker\Downloads\vonguul-picks`, https://vonguul-picks.vercel.app)
and Vonguul Clarity (`C:\Users\laker\Downloads\vonguul-clarity`, https://vonguulian-clarity.vercel.app).
Browser: Claude in Chrome (the user's Chrome, already signed in to Threads, Instagram and Meta
Business Suite). Work in a new tab and close it at the end.

**Shell: use the Bash tool only, never PowerShell.** The run's permission allow rules cover these
Bash forms: `python /c/Users/laker/Downloads/vonguul-picks/tools/social/render_motion.py ...` (and `render_card.py ...`),
`git -C /c/Users/laker/Downloads/vonguul-picks <pull/fetch/status/log/diff/add/commit/push ...>` (or `vonguul-clarity`),
`ls`, `grep`, `date`, and `tail`, `head`, `wc`, `sort` as pipe filters. Read files with the Read tool and change trackers with the Edit tool.
Anything else will stop the run on an approval prompt. **Never write `cd <repo> && git ...`**: a
cd followed by git always asks for approval, which stalled the 2026-10-23 run for six hours. Use
`git -C <repo>` and one git command per Bash call.
**No shell loops or command substitution** (`for`, `while`, `$(...)`, backticks, `xargs`): they are not
covered by the allow rules and stalled the 2026-10-26 run on an approval prompt. To search the
trackers or articles use the **Grep** tool (e.g. pattern = the slug, path = the repo, glob = `*.md`,
output_mode = files_with_matches or count) and the **Glob** tool to list files; read files with Read.
Keep Bash for the allowed forms above, one simple command per call.

## Reduced daily quota (owner decision 2026-12-24, OVERRIDES everything below that says otherwise)

The December analytics showed that about 19 posts a day brought almost no visits. Until the owner changes this:

| Platform | Per day |
|---|---|
| TikTok | 2 article videos on topics people search for (owner decision 2026-12-25, see below), plus the Tue/Thu/Sat Movement video. The Mon/Wed/Fri informational post, when one is ready, takes one of the 2 |
| Threads | 1 post. Tue/Thu/Sat: the Movement post is that one. Other days: one article post, Picks and Clarity in turn |
| Instagram Stories | 1 Story. Tue/Thu/Sat: the Movement Story is that one. Other days: one article Story, for the same article as the Threads post |
| Pinterest | None. Don't open Pinterest, and don't pin the informational posts. Existing pins stay up |
| Discord #movement | Tue/Thu/Sat, unchanged |

- **TikTok topics (owner decision 2026-12-25):** 23% of TikTok views come from search, so pick articles that match what people type.
  - One Clarity and one Picks video a day. Clarity: pendulums, enneagram, runes, tarot for beginners, birth charts. Picks: closets, shelves, small spaces, kitchen counters.
  - Once a week, on Monday, open TikTok Studio > Analytics (last 7 days) and read "Search queries". Prefer articles that answer those searches, and add new topics here.
    Added 2026-12-28: baking sheet holders (Picks), Kabbalah (Clarity).
  - Put the searched words in the first line of the caption and in the headline on the video, in plain words ("How to use a pendulum: ...").
  - Never repeat an article within 14 days. If a searched topic has no article, note it in the report as a topic to write.
  - The first Picks and first Clarity video still get the voiceover, so both do when credits allow.
- **Ideas posts, Dec 27 to Jan 6 (owner-approved 2026-12-25):** on six dates the Threads post comes from `vonguul-picks/IDEAS-POSTS.md` instead of an article. Check that file every day until its log is full.
- **"Where's your line?" Fridays (owner-approved 2026-12-26):** on 2027-01-08, 01-15, 01-22, 01-29, 02-05 and 02-12, the task `vonguul-wheres-your-line`
  posts that day's Threads post, Instagram Story and one TikTok before this routine runs. On those six dates post only **1** article video on TikTok, and no Threads post
  and no Story of your own. If `C:\Users\laker\Documents\Vonguul Promo\2026-12-26 wheres-your-line\POSTED.md` has no row for today, say so in the report and still don't
  post them yourself.
- Pick the day's article by the usual order (never posted first, then the oldest), and choose the angle most useful to a reader.
- No Pinterest also means no PIN-BATCH files and no Pinterest account switching.
- Don't report unpinned articles or the Threads and Stories backlog as work that is owed.
- Not affected: the Gate of the week and Alignment Zone Sunday tasks, which have their own rules.

## Daily quota (before 2026-12-24; read the reduced quota above first)

1. **Threads: up to 8 posts.** First the backlog of articles that have never had a Threads post
   (see "Still never on Threads" in `vonguul-picks/THREADS-POSTS.md`, plus any article in either
   `src/content/articles/` folder that is not in either THREADS-POSTS.md). Once the backlog is
   empty, drop to 4 a day and post a fresh angle for the articles whose most recent thread is
   oldest. Never post the same text twice.
2. **Instagram Stories: up to 6.** First articles that have never had a Story (lists at the end of
   both `INSTAGRAM-STORIES.md` files). Once empty, keep 5 a day cycling through all articles,
   oldest Story first. Stories expire after 24 hours, so this keeps something live every day.
3. Alternate Picks and Clarity where both have backlog. Skip any article marked `unlisted: true`.
4. **Pinterest: up to 5 fresh pins** and **TikTok: up to 5 video posts** (added 2026-10-18; videos since 2026-10-25).
   Order for both: articles that have never had one first (new articles go first: check
   `src/content/articles/` in both repos for anything with no `PIN-BATCH-*.md` / no row in
   `TIKTOK-POSTS.md`), then articles whose most recent pin or TikTok is oldest. Alternate Picks
   and Clarity where both have backlog. Use a fresh angle (a different product or tip) for a
   repeat pin; never reuse the same title or text.
   **Monday, Wednesday and Friday** (check with `date +%a`), one of the day's TikTok videos is replaced by an
   informational post, and it also takes one of the day's pin slots (see "Informational posts" below).
5. **Movement post (Tuesday, Thursday and Saturday, added 2026-12-09, owner-approved).** One Threads
   post from @offbahr for the Vonguul Movement, pointing to `https://vonguul.com`, on top of the
   quota above. Follow `vonguul-picks/MOVEMENT-POSTS.md` exactly (approved themes, voice, the never-post
   list), pick the theme least recently used and not the same as the last one, post it with the Threads
   procedure below (topic `Community`), and log it in that file's "Posted" table. Skip it if a row with
   today's date is already there. Then post the same theme as an **Instagram Story**: render the card from
   the pre-made ElevenLabs art with `render_info.py vonguul ...` exactly as "Instagram Story" in
   MOVEMENT-POSTS.md says, and post the PNG with a `https://vonguul.com` link sticker. It doesn't count
   toward the 6 article Stories and costs no ElevenLabs credits. Log `yes` in the Story column.
   Then post the MP4 from that same render to **TikTok** as one of the day's 5 TikTok videos (it replaces an
   article video, like the Mon/Wed/Fri info post), with the caption and AI-generated label from "TikTok" in
   MOVEMENT-POSTS.md. Log `yes` in the TikTok column.
   The same `render_info.py` command also posts the card to the Vonguul Discord's read-only **#movement**
   channel, using the `--discord-channel` / `--discord-text` options from "Discord #movement" in
   MOVEMENT-POSTS.md (no browser, no extra command). Log `yes` in the Discord column.
6. The quota is per calendar day. Before posting, count rows already logged with today's date in
   the trackers (Threads, Stories, Pinterest PIN-BATCH status lines, TikTok) and post only the remainder, so a manual "Run now" plus the 1:00 PM run never
   doubles a day.

## Content rules (non-negotiable)

- Read the article body before writing. Every claim in a post must be in the article. Do not
  invent product features, counts or results.
- No prices or dollar amounts anywhere.
- Clarity: never present tarot, astrology, crystals, Human Design, etc. as proven. Frame them as
  tools for reflection, matching the article's "Worth being direct about" section. No health claims.
- Voice on Threads: first person, lowercase, casual, one concrete tip from the article, under
  400 characters, ending with the link. Example:
  `small pantry tip: the back of every shelf is dead space until you can see into it. a turntable and clear bins with handles do more than buying another set of matching containers. 12 picks for tight kitchens and awkward cabinets: <link>`
- Links: Picks Threads `?src=threads`; Clarity Threads `?src=instagram`; every Story link
  sticker `?src=instagram`. Format: `https://<site>/articles/<slug>/?src=...`
- Do not post Support Vonguul posts, replies, DMs or anything else. Those need the user's approval.
  The only exceptions are the Tue/Thu/Sat Movement post from `MOVEMENT-POSTS.md` (quota item 5) and the dated posts in `IDEAS-POSTS.md`.

## Videos (since 2026-10-25: TikTok and Pinterest use motion videos; Stories use the video's still last frame, since 2026-10-26)

The owner switched visuals from still cards to 9-second vertical videos. Render ONE video per
article per day and reuse it on every platform it goes to (each render takes about 75 s; give the
Bash call a 300000 ms timeout):

`python /c/Users/laker/Downloads/vonguul-picks/tools/social/render_motion.py <picks|clarity> <slug> "<headline>" <scratchpad>/<slug>.mp4 [--bg auto|none] [--voice <scratchpad>/<slug>-voice.url]`

It also writes `<slug>.png` (the last frame) next to the MP4. Write both into the session
scratchpad (`file_upload` only reads there). Headline: a short hook from the article, under 70
characters, no prices. Check the printed `background:` / `symbol:` line.

- **Clarity:** no `--bg`. A sacred-geometry or esoteric figure matched to the topic draws itself,
  then the real product photos rise in. It is computed geometry, not AI: no AI label. Format: `motion-geometry`.
- **Picks: two-week test (2026-10-25 to 2026-11-08), alternate the two looks** across the day's
  Picks videos: the first Picks video of the day `--bg auto`, the next `--bg none`, and so on.
  - `--bg auto` puts an AI-generated room scene behind the real products (`tools/social/backgrounds/`).
    Format `motion-ai`. **This post MUST carry the AI label** on TikTok and Pinterest (see those
    procedures). If the printed line says `background: none`, no scene matched: treat it as `motion-plain`.
  - `--bg none` uses a blurred real product photo. Format `motion-plain`. No label.
  - For Instagram Stories, always render Picks with `--bg none` unless Business Suite shows an
    "AI info"/AI label option you can switch on (Meta labeling is not verified in this workflow).
- **Instagram Stories use the still, not the video** (owner decision 2026-10-26). Business Suite
  disables "Add link" for an uploaded video and its video editor has no stickers, so a video Story
  cannot carry the link sticker. Upload the `<slug>.png` last frame that `render_motion.py` writes
  next to the MP4 instead; the link sticker matters more than the motion. Log the format as `still`.
- **Sound (since 2026-11-26, owner-approved):** every video now carries its own sound. `render_motion.py` always
  mixes in the site's music bed (`tools/social/audio/`, made once, free to reuse). The **first Picks video and the
  first Clarity video of the day** also get an ElevenLabs voiceover: pass `--voice <scratchpad>/<slug>-voice.url`
  (see "ElevenLabs" below). The video then runs as long as the voice needs (about 10 s). The printed line says
  `sound: voice + music` or `sound: music`; check it.
- Log the format with every TikTok row, Story row and PIN-BATCH file (see Logging), so the weekly
  review can compare `motion-ai` and `motion-plain` views. The still-card renderer `render_card.py`
  is only a fallback if a video render fails.

## Threads procedure (https://www.threads.com/)

1. Confirm the signed-in account is @offbahr (the "Profile" link points to `/@offbahr`). Stop if not.
2. Click the "What's new?" composer at the top of the feed (about x=680, y=87 at a 1568x779
   viewport). In a separate call, confirm `document.activeElement.getAttribute('aria-label')` is
   "Empty text field. Type to compose a new post." before typing. Never type in the same batch as
   the previous Post click: keystrokes can land on the feed and open a "Save to drafts?" prompt.
   If that prompt appears, choose Cancel, select all the composer text and retype it.
3. Type the post, wait 3 s for the link preview.
4. `find` "Community or topic add button in New thread dialog", click it, type the topic
   (`organization` for Picks; a fitting one for Clarity, e.g. Spirituality, Tarot, Astrology,
   Psychology, Meditation), then `find` the option with exactly that name and click it.
5. Zoom on the composer to check text + topic, `find` "Post button inside the New thread dialog",
   click it, wait 8 s.
6. After the round, open https://www.threads.com/@offbahr, scroll, and confirm each new post
   appears exactly once (the list is virtualized; check by scrolling and screenshots).

## Instagram Stories procedure (Meta Business Suite)

Instagram's website cannot create Stories; use Business Suite.

1. Render (or reuse) the article's video as in "Videos" above (Picks Stories: `--bg none`) and use
   its `<slug>.png` last frame, not the MP4: video Stories can't take a link sticker (see "Videos").
   `file_upload` only reads files in the session's scratchpad, so the PNG must be there.
2. Open `https://business.facebook.com/latest/story_composer/?asset_id=109580998478548&business_id=123462012162006`.
3. Share to: click the dropdown (600,105). It defaults to BOTH the Facebook Page (`offbar1`, or `Offbahr Vonguul` once Facebook approves its new name) and
   `offbahr`. Click the Facebook Page (410,168) to uncheck it, zoom to confirm only `offbahr` is checked,
   click empty space (1100,500) to close.
4. Before clicking "Add photo/video", run this in the page so no native file dialog opens:
   `if(!window.__patched){const o=HTMLInputElement.prototype.click;HTMLInputElement.prototype.click=function(){if(this.type==='file'){if(!this.isConnected){document.body.appendChild(this)}return}return o.call(this)};window.__patched=true}`
   Then `find` and click "Add photo/video", `find` "file input element (type=file)", and
   `file_upload` the PNG to it. Wait 5 s.
5. Business Suite screenshots often time out here; `find` refs work reliably (verified 2026-10-26:
   "Edit button next to uploaded media" → "More stickers button" → "Create link sticker button" →
   "Link textbox" / "Custom sticker text textbox" / sticker "Apply" → editor "Apply" → "Share
   button (not Share now)"; confirm Share to with `document.querySelector('[role=combobox]').textContent`).
   Coordinates, if screenshots work: Edit (715,214) → More stickers (393,347) → Link sticker (628,213) → click the link field
   (620,358) and type the URL → click the sticker text field (610,428) and type the sticker text
   (25 characters max, e.g. "See full breakdown") → zoom to check both fields, and read the
   input values with JS to confirm the URL → Apply (727,468) → editor Apply (1198,605).
6. Zoom on "Share to" (still only `offbahr`), then Share (1243,530). Business Suite moves to the
   Planner and shows "Your story is being published".
7. After the round, open https://www.instagram.com/stories/offbahr/ and count the progress
   segments to confirm the new Stories are live.

Coordinates are for a 1568x779 viewport. If the layout looks different, take a screenshot and
adjust instead of clicking blind.

## Pinterest procedure (added 2026-10-18; no verified coordinates yet, screenshot before clicking)

Accounts: Picks = @lakeramw (the Chrome session is normally signed in as this one); Clarity =
@vonguulian, reached via the account menu > "Your accounts" > Vonguul Clarity. Switch BACK to
Picks when done. Confirm the account name before every pin; stop if it is not the expected one.

1. Draft first. For each article create the next `PIN-BATCH-NN.md` in that site's repo (copy the
   layout of `vonguul-picks/PIN-BATCH-41.md`): Board, Article, Destination URL, then one pin with
   Title (under 100 chars, no prices), Description (the article's tip + 2-3 hashtags, no prices;
   Clarity: reflection framing, never proof) and the product image from `public/images/products/`.
2. Destination URL: `https://<site>/articles/<slug>/?src=pinterest` (the tag is mandatory).
3. Board: verify the real board name in the pin builder's board search (names in
   `PINTEREST-BOARDS.md` and `PIN-REFRESH.md` have been wrong before). Click into the board search
   box first, then pick the exact match. If no existing board fits (e.g. a new Clarity practice
   like Palmistry), create one (added 2026-10-22 at the user's request): "Create board" at the
   bottom of the board picker, named after the practice or topic in the style of the existing
   boards (e.g. "Palmistry", "Tea Leaf Reading"), public (not secret), on the account you are
   pinning to. Confirm the account first, never create a duplicate of an existing board, and log
   the new board in the PIN-BATCH file (and add a row to Clarity's `PINTEREST-BOARDS.md`).
4. Tagged topic: set it at creation (it cannot be edited later). Never accept Pinterest's first
   suggestion. Wait for suggestions to settle, read the option list, and choose an exact or clearly
   relevant match (e.g. "Baking Organization", "Spice Storage"). If none is clearly right, use a
   safe generic one and log it. A wrong topic ("Computer", "Dog Tattoo") has happened before.
5. Publish immediately (do not use Schedule). Upload the article's MP4 with `file_upload` (the pin
   builder accepts MP4; the video must be in the scratchpad) and wait for it to process. If it
   will not process within about 60 s, use the matching `.png` still instead. **If the video is
   `motion-ai`, switch on "Mark as AI-modified"** in the pin builder before publishing (screenshot
   to confirm). Clarity and `motion-plain` pins: leave it off. Pin pages only hydrate after a screenshot,
   so take one after navigating. JS-clicking `[role=option]` and `button[role=menuitem]` works for
   tags and menus.
6. Verify the pin appears on the board and its link is the tagged URL (check from the pin page).
   Output containing URLs with query strings can be blocked in the JS tool: return booleans.
7. Log: set the PIN-BATCH status line (`Pins posted (date), verified linking with ?src=pinterest`),
   and in Clarity's `PINTEREST-BOARDS.md` set the row to `posted` if all its pins are live.

## ElevenLabs (voiceovers and informational images, since 2026-11-26)

The owner approved a budget of about 10% of the monthly ElevenLabs credits for this routine (the rest is for
other projects). ElevenLabs is used for exactly three things: **2 voiceovers a day** (about 140 credits each),
and on Mon/Wed/Fri **1 informational image + 1 voiceover** (about 325). Nothing else: no music (the beds are
already made), no video, no extra takes.

1. Load the tools with ONE ToolSearch call: `select:mcp__b2b124e1-83c5-43d4-9b74-3f1ddd319a99__account_get_usage,mcp__b2b124e1-83c5-43d4-9b74-3f1ddd319a99__creative_generate_speech,mcp__b2b124e1-83c5-43d4-9b74-3f1ddd319a99__creative_add_flow_node,mcp__b2b124e1-83c5-43d4-9b74-3f1ddd319a99__creative_run_flow_nodes,mcp__b2b124e1-83c5-43d4-9b74-3f1ddd319a99__creative_get_flow_run_status,mcp__b2b124e1-83c5-43d4-9b74-3f1ddd319a99__creative_get_generations`.
   If they are not available, skip all ElevenLabs steps today (videos still get the music bed), post the
   regular videos, and say so in the report.
2. **Budget check first:** `account_get_usage`. Remaining = `character_limit - character_count`. If fewer than
   20,000 remain, skip all ElevenLabs steps today and report the remaining number.
3. **Voiceover** (first Picks and first Clarity video of the day; on an info day the info post also gets one):
   - Script: under 30 words (about 9-10 s), plain spoken English, only claims from the article (or the
     INFO-POSTS.md row), no prices, no hashtags. End a regular video with "...on Vonguul Picks." / "...on
     Vonguul Clarity." Clarity: reflection framing, never "it works".
   - `creative_generate_speech` with `flow_id` = `AdBGkZOnI7J6Y0SxpD1J` (the "Vonguul daily social" flow),
     `model_id` = `eleven_v4`, `generations_count` = 1, `voice_id` = `sfJopaWaOtauCD3HKX6Q` for Picks ("Arthur")
     or `alFofuDn3cOwyoz1i44T` for Clarity ("Dallin"). **Never call it a second time to retry: each call is
     charged.**
   - Wait about 15 s, then `creative_get_flow_run_status` (flow_id + the session_ids it returned) until done,
     then `creative_get_generations` for the `full_res_url`.
   - Write that URL with the **Write tool** into `<scratchpad>/<slug>-voice.url` (never put the URL in a shell
     command), and render with `--voice <scratchpad>/<slug>-voice.url`.
   - If the generation fails, render without `--voice` (music only), log the format without `+voice`, report it.

## Informational posts (Mon/Wed/Fri, since 2026-11-26)

Full rules and the topic queue: `vonguul-picks/INFO-POSTS.md`. Take the next row for the site whose turn it is
(alternate with the last row in its "Posted" table). If no row is left for either site, skip and report.

1. **Image:** `creative_add_flow_node` with `flow_id` `AdBGkZOnI7J6Y0SxpD1J`, `node_type` `image-generation`,
   `model_id` `gpt-image-2`, `model_parameters` `{"aspect_ratio": "9:16", "quality": "medium", "resolution": "1K"}`
   and the row's image prompt; then `creative_run_flow_nodes` on that node with `generations_count` 1. Poll as
   above, then `creative_get_generations` and LOOK at the preview: reject it if it shows readable text, people,
   brand names, or the subject is wrong (e.g. a moon lit on the wrong side for the topic). At most ONE
   replacement image per post; if the second is also unusable, skip the info post and report it.
2. Write the image URL into `<scratchpad>/info-<#>-bg.url` with the Write tool. Voiceover: the row's text, as in
   "ElevenLabs" step 3, into `<scratchpad>/info-<#>-voice.url`.
3. Render (Bash timeout 300000):
   `python /c/Users/laker/Downloads/vonguul-picks/tools/social/render_info.py <site> <scratchpad>/info-<#>-bg.url <scratchpad>/info-<#>.mp4 --title "<title>" --line "<caption 1>" --line "<caption 2>" --line "<caption 3>" --voice <scratchpad>/info-<#>-voice.url --ai-label`
   Add `--title-y 640` when the picture's subject sits in the top third. Read the written `info-<#>.png` and check
   the title does not cover the subject; if it does, re-render with a different `--title-y` (rendering is free).
4. Post it to TikTok as that day's replaced video (caption: the title as the first line, one sentence from the
   captions, "More on the Vonguul Picks site, link in bio." / "Vonguul Clarity", 5 hashtags; **AI-generated
   content ON**) and to Pinterest as one of the day's pins (next PIN-BATCH file, link = the row's related
   article with `?src=pinterest`, **Mark as AI-modified ON**, Format `info-ai`). No Story and no Threads post.
5. Log it in INFO-POSTS.md (see Logging).

## TikTok procedure (added 2026-10-18; account @offbahrvonguul, shared by Picks and Clarity)

Video posts since 2026-10-25 (Photo Mode before that). Older gotchas are in `TIKTOK-POSTS.md`
(read its "Gotcha" and "Repost round" sections before the first post of the day).

1. Video: render (or reuse) the article's MP4 as in "Videos" above.
2. Open `https://www.tiktok.com/tiktokstudio/upload` (the Videos tab), confirm the account is
   @offbahrvonguul, then `find` "file input for video upload (type=file)" and `file_upload` the MP4.
   If the call reports a lost connection, screenshot first; retry only if the upload did not land.
   Wait 8 s. Pop-ups after upload (verified 2026-10-25): **"Turn on automatic content checks?" ->
   click Cancel, never "Turn on"** (it changes account settings); "New editing features added" ->
   "Got it".
3. The video form has ONE Description field (no separate title; it starts filled with the file
   name). Select all and replace it with: a punchy first line (under 90 characters, no prices), a
   short caption ending "Full guide on the Vonguul Picks site, link in bio." (Clarity: "Vonguul
   Clarity") and 5 hashtags. Screenshot to confirm the text. **Do not add a TikTok sound** (since
   2026-11-26 the video carries its own music and voiceover; a TikTok sound would cover them).
   **Informational posts (`info-ai`):** switch ON "AI-generated content" under "Show more", like `motion-ai`.
   **`motion-ai` videos:** click "Show more" and switch ON "AI-generated content"; zoom to confirm.
   Clarity (`motion-geometry`) and `motion-plain`: leave it off.
4. Leave "Now" / "Everyone" selected. Never use "Schedule" (it triggers a consent prompt that must
   not be accepted). The Post button moves with viewport height: screenshot, then click it.
   Click Post in its own batch, then start the next upload in a separate batch.
5. "Content under review" / "Only me" right after posting is normal and clears by itself.
6. After the round, open TikTok Studio's content list and confirm each new post is listed.
7. Log: add rows to the newest dated table in `vonguul-picks/TIKTOK-POSTS.md` or
   `vonguul-clarity/TIKTOK-POSTS.md` (article, title, posted date, format).

## Logging

- Threads: add rows to the dated catch-up table in `vonguul-picks/THREADS-POSTS.md` or
  `vonguul-clarity/THREADS-POSTS.md` (article, type, topic, date) and update the "Still never on
  Threads" list.
- Stories: add rows to the newest dated table in each `INSTAGRAM-STORIES.md` (article, date,
  sticker text, format) and update the "Never had a Story yet" lists.
- Format values: `motion-geometry` (Clarity), `motion-ai` / `motion-plain` (Picks test), `still`
  (fallback card, and every Instagram Story since 2026-10-26), `info-ai` (informational post). Since 2026-11-26
  add `+voice` to a voiced video's format (e.g. `motion-plain+voice`); unvoiced videos carry music only. Add a
  `**Format:**` line to each new PIN-BATCH file.
- Informational posts: a row in the "Posted" table of `vonguul-picks/INFO-POSTS.md` (date, #, site, TikTok
  first line, PIN-BATCH number, format, credits spent), and move that topic's row out of "Verified, ready".
- Pinterest: the new `PIN-BATCH-NN.md` files and, for Clarity, `PINTEREST-BOARDS.md`. TikTok: the
  two `TIKTOK-POSTS.md` files.
- In each repo, with `git -C <repo>` (never `cd`): `pull --rebase`, `add` only the tracker files you changed, commit with a
  message ending in `Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>`, push.

## Content pipeline (last step of every run, added 2026-10-26)

So the backlog never runs dry, end every run by keeping researched topics waiting for the owner.
Do this AFTER posting and logging are pushed, and skip it if the run hit a stop condition.

**Never open amazon.com (changed 2026-11-04).** Amazon now shows AI agents an "Access restricted"
page saying agent access violates its Conditions of Use. Do not click past it, retry it, or use another
browser to get around it. The owner checks products on Amazon personally; the routine only prepares
the topic and a checklist for that check.

**Grok Bot research files (added 2026-11-19).** Grok Bot, the owner's research assistant, drops files into both
`research/` folders: `IDEAS-GROK-<date>.md` (weekly topic ideas from X and public complaints) and
`PICKS-GROK-<date>-<topic>.md` (a filled product table for a proposal, researched from brand and review sites,
not amazon.com). Before step 1, read any `*-GROK-*` files newer than the last run: add good new ideas to the
"Ideas" list in PIPELINE.md (skip ones an existing article covers), and in the final report list each PICKS file
next to its proposal so the owner can confirm the picks on Amazon. Grok Bot's picks are suggestions, not verified:
only the owner moves a topic to "Researched". Commit `*-GROK-*` files along with the proposal files.

1. Read `vonguul-picks/research/PIPELINE.md`. Count the rows per site in "Researched, waiting for the
   owner's approval" plus "Proposed, waiting for the owner's product check". If both sites have 3 or
   more, stop here (nothing to do).
2. Otherwise propose ONE new topic for each site that is short (at most 2 topics per run). Take the
   first fitting row from "Ideas" (seasonal window first), or a "Hold" row whose recheck date has
   passed, or a spin-off of a recently published article. Skip anything an existing article already
   covers: search both `src/content/articles/` folders with the Grep tool for the topic's keywords.
3. Write a proposal with the Write tool to `vonguul-picks/research/PROPOSAL-<YYYY-MM-DD>-<topic-slug>.md`
   (Clarity: `vonguul-clarity/research/...`). No ASINs, ratings or prices from memory: anything about a
   specific product is for the owner to confirm. Include:
   - the angle, why now (season or the article it spins off from), and the internal links to existing articles;
   - 5 to 9 product slots, each a product type plus the Amazon search terms to try, plus a blank
     table for the owner to fill: product, ASIN, rating (reviews), seller, in stock, verdict;
   - the quality bar the owner checks against: in stock, rating about 4.3 or better with a real review
     count, Amazon-sold or a reputable seller, and an ASIN not already on either site (the owner can
     ask for a duplicate check in a session);
   - writing notes, and for Clarity the "Worth being direct about" angle (no health or efficacy claims).
4. Update `PIPELINE.md`: move the topic from Ideas/Hold to "Proposed, waiting for the owner's product
   check". Only the owner (in a session) fills the product table and moves a topic on to "Researched".
   Commit only the proposal files and PIPELINE.md with `git -C` (pull --rebase, add, commit, push),
   message ending in the Co-Authored-By line.
5. **Never build, draft or publish an article in this routine.** Building needs the owner's approval
   in a session. In the final report, list every topic waiting for approval (site, topic, product
   count, recommendation) so the owner can reply "build X", and every proposal waiting for the owner's
   product check (site, topic, file).

## Stop conditions

Stop posting (log what was done, report it) if: the wrong account is signed in; a platform shows
a limit or "try again later" message (TikTok "Too many uploading attempts" ends TikTok for the day;
Pinterest rate or spam warnings end Pinterest for the day); a post fails to appear after a retry; or anything asks for
a password, consent, terms or payment. Never accept consent prompts (for example TikTok's
"Allow your video to be saved for scheduled posting"). Pinterest and TikTok stop independently:
if one platform hits a stop condition, finish the others and report it.

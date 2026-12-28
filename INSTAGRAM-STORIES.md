# Vonguul Picks — Instagram Stories Tracker (VG-52)

Account: **@offbahr** on Instagram — same account as the feed post tracker
(`INSTAGRAM-POSTS.md`). Stories are a separate, additive channel: a traffic
experiment (per the Vonguul Operations Command Framework, Section 22.3) to
send viewers straight to a specific article via a link sticker, without
touching the mission-first `vonguul.com/support` bio link used by every feed
caption.

## Why this exists

Analytics review on 2026-09-09/10 found the Instagram feed → bio link path
converting almost nobody (2 external link taps in 30 days on 284 views,
across dozens of feed posts). Stories support a **link sticker** that jumps
straight to a specific article — no bio-link detour, no scrolling past
movement framing first. This is the fix being tested for that funnel gap.

## Posting process (Instagram web does NOT support Story creation —
## use Meta Business Suite instead)

1. Go to `business.facebook.com` → log in with "Continue with Instagram"
   (requires the user to complete this login step interactively; the
   session doesn't carry over silently from instagram.com).
2. Home → **Create story**.
3. Select the **Instagram story** tab (not Facebook story — the composer
   defaults to showing both, but only check the `offbahr` row under "Share
   to", leaving the Facebook Page unchecked, since the Page has 0 followers
   and isn't part of this operation).
4. Click **Add photo/video**. **This opens a native OS file picker that
   cannot be automated** — the user has to select the file themselves.
   Reuse the existing canvas-card PNGs already rendered for feed posts
   (1200×750, in the scratchpad) rather than building new art per Story.
5. Click **Edit** on the uploaded photo.
   - Crop: "Original" keeps the whole card (headline + branding) intact,
     letterboxed top/bottom on a vertical screen. "Fullscreen vertical
     (9:16)" crops in tight and cuts off the headline/branding — avoid it
     for these landscape feed-card assets.
   - Stickers → **More stickers** → **Link**. This is the actual Instagram
     link sticker (the top-level "Add link" button next to the photo
     thumbnail is Facebook-only — it's disabled/grayed when only Instagram
     is selected as the destination, and the tooltip literally says "swipe
     up link to your **Facebook** story").
   - Paste the article URL with `?src=instagram` (same convention as feed
     posts — see [[vonguul-affiliate-tracking-ids]]).
   - Custom sticker text: 25-character limit. Something like "See full
     breakdown" fits; don't let it get truncated mid-word.
   - Apply.
6. Confirm "Share to" still shows only `offbahr`, Schedule = "Share now",
   then **Share**.
7. Verify: go to instagram.com/offbahr/, click the profile picture — it
   opens `/stories/offbahr/` and the Story (with tappable link sticker)
   should be visible there.

## Status

| Article | Posted | Link sticker text | Notes |
|---|---|---|---|
| under-sink-organization-ideas.md | posted 2026-09-10 | "See full breakdown" | Pilot post — process above written from this run. Confirmed live via /stories/offbahr/. |
| craft-room-organization-ideas.md | posted 2026-09-10 | "See full breakdown" | Second Picks Story, scaling past the pilot. Confirmed live via /stories/offbahr/, ~31s after posting. Also accidentally cross-posted to the unused Facebook Page `offbar1` (misread the "Share to" checkbox state) — 0 views, auto-expired after 24h. Root cause and fix logged below. |
| small-bathroom-storage-ideas.md | posted 2026-09-12 | "See full breakdown" | VG-52 scale-up batch, approved via Result→Decision review (see [[vonguul-operations-command-framework]]). Confirmed Instagram-only. |
| small-bedroom-closet-organization-ideas.md | posted 2026-09-12 | "See full breakdown" | VG-52 scale-up batch. Confirmed Instagram-only. |
| entryway-organization-ideas.md | posted 2026-09-12 | "See full breakdown" | VG-52 scale-up batch. Confirmed Instagram-only. |
| kitchen-counter-organization-ideas.md | posted 2026-09-12 | "See full breakdown" | VG-52 scale-up batch. Confirmed Instagram-only. |
| shoe-storage-organization-ideas.md | posted 2026-09-15 | "See full breakdown" | Batch 29 Story, same-day follow-up to the feed post. Confirmed Instagram-only via checkbox-zoom. |
| coffee-bar-station-organization-ideas.md | posted 2026-09-15 | "See full breakdown" | Batch 30 Story. Confirmed Instagram-only. |
| freezer-organization-ideas.md | posted 2026-09-15 | "See full breakdown" | Batch 31 Story. Confirmed Instagram-only. |
| car-trunk-organization-ideas.md | posted 2026-09-15 | "See full breakdown" | Batch 32 Story. Confirmed Instagram-only. |
| board-game-puzzle-storage-ideas.md | posted 2026-09-17 | "See full breakdown" | Batch 33 Story, same-day follow-up to the feed post. Confirmed Instagram-only via Share-to check. |
| recycling-trash-bin-organization-ideas.md | posted 2026-09-17 | "See full breakdown" | Batch 34 Story. Confirmed Instagram-only. |
| water-bottle-tumbler-organization-ideas.md | posted 2026-09-17 | "See full breakdown" | Batch 35 Story. Confirmed Instagram-only. |
| bookshelf-home-library-organization-ideas.md | posted 2026-09-17 | "See full breakdown" | Batch 36 Story, last of this week's Picks batches. Confirmed Instagram-only. |
| baking-supplies-bakeware-organization-ideas.md | posted 2026-09-22 | "See full breakdown" | Reused `ig-card-baking.png`. Confirmed live via /stories/offbahr/, link sticker tappable. First attempt (before fixing process) used a new vertical no-link asset and was deleted/redone correctly — see "Process correction" note below. |
| car-trunk-organization-ideas.md (2nd post, tire inflator angle) | posted 2026-09-22 | "See full breakdown" | Reused `ig-card-cartrunk2.png`. Confirmed Instagram-only, Original crop. |
| spice-rack-organization-ideas.md (2nd post, uniform jars angle) | posted 2026-09-22 | "See full breakdown" | Reused `ig-card-spicerack2.png`. Confirmed Instagram-only, Original crop. |
| cleaning-supplies-closet-organization-ideas.md | posted 2026-09-23 | "See full breakdown" | Reused `ig-card-cleaning.png`. Confirmed Instagram-only, Original crop, live via /stories/offbahr/. |
| cord-cable-management-ideas.md | posted 2026-09-23 | "See full breakdown" | Reused `ig-card-cordcable.png`. Confirmed Instagram-only, Original crop. |
| dorm-room-organization-ideas.md | posted 2026-09-23 | "See full breakdown" | Reused `ig-card-dorm.png`. Confirmed Instagram-only, Original crop. |

## Checkbox gotcha (found 2026-09-10, confirmed 2026-09-12)

The "Share to" list under Create Story **always defaults to both accounts
checked** (the linked Facebook Page `offbar1` + Instagram `offbahr`) every
time the composer opens — it is not sticky from a prior session, and a quick
glance can misread a checked box as unchecked if the cursor happens to sit
over the checkmark in a screenshot (this is exactly how the craft-room
cross-post above happened). Fix, applied from 2026-09-12 onward: open the
"Share to" dropdown, move the mouse away from the checkboxes, then
screenshot/zoom on just that region before trusting what it shows — do this
both before unchecking the Facebook Page and again after, to positively
confirm only `offbahr` remains checked.

## Evidence

- 2026-09-10: Story posted, confirmed live at instagram.com/stories/offbahr/
  ~46s after posting, link sticker visible and pointing to
  `vonguul-picks.vercel.app/articles/under-sink-organization-ideas/?src=instagram`.
  Baseline metrics before this experiment (30-day): Instagram external link
  taps = 2, Vercel Analytics visitors = 12, Amazon Associates clicks = 24,
  revenue = $0. Re-check these after a few more Story posts to see if the
  link-sticker path moves any of them (framework Section 22.3 experiment
  structure: Hypothesis → Metric → Baseline → Experiment → Result →
  Decision — this row is the Baseline/Experiment start).
- 2026-09-10: Second Story (craft-room-organization-ideas) posted and
  confirmed live ~31s after posting, link sticker pointing to
  `vonguul-picks.vercel.app/articles/craft-room-organization-ideas/?src=instagram`.
  "VONGUUL PICKS" branding and full card intact (Original crop).
- 2026-09-11: Analytics re-check (7-day Vercel window) showed the first real
  signal: 1 visitor referred via `l.instagram.com` (Instagram's external-link
  redirect domain) — consistent with a Story link-sticker tap. Amazon
  Associates clicks unchanged at 24/30 days, $0 revenue — too early/thin a
  sample to call a result either way. Full breakdown in the "Vonguul Content
  Ops" artifact.
- 2026-09-12: Per the framework's Result→Decision gate (Section 22.3), the
  user approved scaling VG-52 up rather than holding or killing it. Posted 4
  more Stories (small-bathroom-storage, small-bedroom-closet, entryway,
  kitchen-counter) — all confirmed Instagram-only via the checkbox-zoom
  method above, no repeat of the Facebook cross-post.
- 2026-09-17: Analytics re-check (7-day Vercel window, checked immediately
  after posting Batch 33-36 Stories): 18 visitors (+29% WoW), 1 referred via
  `l.instagram.com`. This reflects the Sep 15 batch (shoe-storage,
  coffee-bar-station, freezer, car-trunk) and earlier — too soon after
  posting for the board-game-puzzle-storage/recycling-trash-bin/
  water-bottle-tumbler/bookshelf-home-library batch to register any clicks
  yet. Re-check in a few days for that batch's signal.

## Process correction (2026-09-22)

A resumed session (after a multi-day gap, driven partly by the user relaying
instructions from a native file-picker dialog it couldn't see) initially
posted the baking/car-trunk/spice-rack batch as plain static images on a
**new vertical 9:16 template**, with no link sticker at all — missing the
entire point of VG-52. Caught before any real traffic accrued, all 3 were
deleted and reposted correctly per the process above (existing 1200×750
feed cards, Original crop, Link sticker with `?src=instagram` + "See full
breakdown"). Lesson: always re-read this file's posting process before
resuming Stories work in a new session — don't rebuild the workflow from
memory or general Instagram/Meta Business Suite familiarity.

## Catch-up round 2026-10-17

Cards: the new vertical 1080x1350 cards from the TikTok repost round (Original crop, fits a Story
with small letterbox), not the old 1200x750 feed cards. Link sticker with `?src=instagram`.
Confirmed live: 10 segments in /stories/offbahr/ after the round (5 Picks + 5 Clarity).

**File picker solved (2026-10-17):** the "Add photo/video" button creates a hidden file input and
calls `.click()` on it, which opens the native OS dialog. Before clicking it, run in the page:
`const o=HTMLInputElement.prototype.click; HTMLInputElement.prototype.click=function(){if(this.type==='file'){if(!this.isConnected){document.body.appendChild(this)}return}return o.call(this)}`
Then click Add photo/video, `find` the file input, and `file_upload` to it. No user action needed.
Re-run the patch after every page load. Share-to defaults to BOTH offbar1 (Facebook Page) and
offbahr each time; uncheck offbar1 every time.

Fixed coordinates at a 1568x779 viewport: Share-to dropdown (600,105), offbar1 checkbox (410,168),
Edit (715,214), More stickers (393,347), Link sticker (628,213), link field (620,358), sticker
text (610,428), sticker Apply (727,468), editor Apply (1198,605), Share (1243,530).

| Article | Posted | Link sticker text |
|---|---|---|
| indoor-growing-systems-guide.md | posted 2026-10-17 | "See full breakdown" |
| iphone-15-pro-max-cases.md | posted 2026-10-17 | "See full breakdown" |
| gift-ideas-for-people-who-love-organizing.md | posted 2026-10-17 | "See all 18 gifts" |
| winter-gear-storage-ideas.md | posted 2026-10-17 | "See full breakdown" |
| holiday-seasonal-decor-storage-ideas.md | posted 2026-10-17 | "See full breakdown" |
| junk-drawer-organization-ideas.md | posted 2026-10-18 | "See full breakdown" |
| laundry-room-organization-ideas.md | posted 2026-10-18 | "See all 7 ideas" |
| pet-supplies-organization-ideas.md | posted 2026-10-18 | "See all 6 ideas" |

## Daily round 2026-10-18

(Rows above: 2026-10-18; Clarity rows are in `../vonguul-clarity/INSTAGRAM-STORIES.md`.)

## Daily round 2026-10-20

Verified as 6 "Instagram, Active" stories in Business Suite's Planner for 10/20 (Picks + Clarity),
then confirmed at instagram.com/stories/offbahr/ (6 segments) once the user approved the site.

| Article | Posted | Link sticker text |
|---|---|---|
| digital-privacy-security-essentials.md | posted 2026-10-20 | "See all 6 tools" |
| food-storage-container-organization-ideas.md | posted 2026-10-20 | "See all 5 fixes" |
| garage-organization-ideas.md | posted 2026-10-20 | "See all 7 ideas" |
| home-gym-organization-ideas.md | posted 2026-10-20 | "See all 6 ideas" |

## Daily round 2026-10-21

Verified as 6 "Instagram, Active" stories in Business Suite's Planner for 10/21 (Picks + Clarity),
Instagram icon only. The instagram.com/stories/offbahr/ check was not done: the site-approval prompt
went unanswered in the unattended run.

| Article | Posted | Link sticker text |
|---|---|---|
| home-office-organization-ideas.md | posted 2026-10-21 | "See all 7 fixes" |
| jewelry-organization-ideas.md | posted 2026-10-21 | "See all 6 fixes" |
| kids-toy-room-organization-ideas.md | posted 2026-10-21 | "See all 7 ideas" |

## Daily round 2026-10-22

Confirmed at instagram.com/stories/offbahr/: 6 segments (3 Picks + 3 Clarity), link stickers visible.

| Article | Posted | Link sticker text |
|---|---|---|
| linen-closet-organization-ideas.md | posted 2026-10-22 | "See all 6 fixes" |
| makeup-vanity-organization-ideas.md | posted 2026-10-22 | "See all 6 fixes" |
| nursery-organization-ideas.md | posted 2026-10-22 | "See all 6 ideas" |

## Daily round 2026-10-23

All 6 from the never-had-a-Story list (Clarity has none left, so all 6 went to Picks). Each shown
"Your story has been published" in Business Suite, then confirmed at instagram.com/stories/offbahr/:
6 segments, link stickers visible.

| Article | Posted | Link sticker text |
|---|---|---|
| refrigerator-organization-ideas.md | posted 2026-10-23 | "See all 6 ideas" |
| small-pantry-organization-ideas.md | posted 2026-10-23 | "See all 12 ideas" |
| sock-drawer-organization-ideas.md | posted 2026-10-23 | "See all 6 ideas" |
| under-bed-storage-organization-ideas.md | posted 2026-10-23 | "See all 6 ideas" |
| wine-bar-cart-organization-ideas.md | posted 2026-10-23 | "See all 7 ideas" |
| home-espresso-machine-and-gear-guide.md | posted 2026-10-23 | "See the 3 machines" |

## Daily round 2026-10-24 (new 2026-10-23 guides)

Run by hand (scheduled run stalled). Screenshots timed out in Business Suite, so every step used
`find` refs instead of coordinates; Share to checked as "offbahr" only via read_page before each
Share. Confirmed at instagram.com/stories/offbahr/: 6 segments (3 Picks + 3 Clarity).

| Article | Posted | Link sticker text |
|---|---|---|
| pots-and-pans-organization-and-cookware-guide.md | posted 2026-10-24 | "See the storage fixes" |
| kitchen-knives-and-knife-storage-guide.md | posted 2026-10-24 | "See the 4 knives" |
| holiday-travel-packing-luggage-guide.md | posted 2026-10-24 | "See the packing list" |

## Daily round 2026-10-25

All 6 from the never-had-a-Story list (Clarity has none left). Share to set to `offbahr` only
before each Share (zoom check). All 6 shown "Instagram, Active" in Business Suite's Planner for
10/25; instagram.com/stories/offbahr/ showed 12 segments (these 6 plus the 6 from 10/24), and 5 of
the 6 were viewed there directly (the guest-room one was not viewed: the viewer froze on the last
screenshots). Coordinates moved slightly this run: More stickers (393,330), Link sticker (628,197),
link field (617,343); sticker text field via `find` "Custom sticker text", sticker Apply (727,452),
editor Apply (1197,590).

| Article | Posted | Link sticker text |
|---|---|---|
| home-office-upgrade-chair-desk-guide.md | posted 2026-10-25 | "See the 5 upgrades" |
| robot-vacuum-buying-guide.md | posted 2026-10-25 | "See the 6 models" |
| air-purifiers-by-room-size.md | posted 2026-10-25 | "Match one to your room" |
| humidifiers-by-room-size.md | posted 2026-10-25 | "See the 6 humidifiers" |
| holiday-hosting-seating-serving-storage.md | posted 2026-10-25 | "See the hosting gear" |
| guest-room-ready-for-holiday-visitors.md | posted 2026-10-25 | "Get the room ready" |

**Never had a Story yet (4):** holiday-baking-setup-mixer-tools-storage, space-heaters-heated-throws-warm-one-room,
artificial-christmas-trees-and-tree-storage, home-gym-equipment-for-small-spaces.

## Daily round 2026-10-26

6 never-had-a-Story articles: 4 Picks + 2 Clarity (Clarity rows in `../vonguul-clarity/INSTAGRAM-STORIES.md`).
Share to set to `offbahr` only before each Share (checked via the combobox text). Confirmed at
instagram.com/stories/offbahr/: 12 segments (the 6 from 10/25 plus these 6), link sticker visible.

**Video Stories can't carry a link (found 2026-10-26).** With an MP4 uploaded, Business Suite's
"Add link" button is disabled (`aria-disabled="true"`) and the video editor only offers Trim and
Crop, no stickers. So a motion-video Story has no link sticker. Each Story used the `.png` last
frame that `render_motion.py` writes next to the MP4 (same design, still), which keeps the link
sticker: Edit -> More stickers -> Create link sticker. Format logged as `still`. Business Suite
screenshots timed out again; every step used `find` refs (ref ids were stable across all 6).

| Article | Posted | Link sticker text | Format |
|---|---|---|---|
| thanksgiving-turkey-tools-roaster-thermometer.md | posted 2026-10-26 | "See the turkey tools" | still (motion last frame) |
| holiday-baking-setup-mixer-tools-storage.md | posted 2026-10-26 | "See the baking setup" | still (motion last frame) |
| space-heaters-heated-throws-warm-one-room.md | posted 2026-10-26 | "Warm just one room" | still (motion last frame) |
| artificial-christmas-trees-and-tree-storage.md | posted 2026-10-26 | "See the 5 trees" | still (motion last frame) |

**Never had a Story yet (3):** home-gym-equipment-for-small-spaces, winter-car-driveway-snow-tools,
air-fryers-by-household-size (all posted 2026-10-28, below).

## Daily round 2026-10-28

The last 3 never-had-a-Story articles plus the oldest Stories (2026-09-10): 4 Picks + 2 Clarity
(Clarity rows in `../vonguul-clarity/INSTAGRAM-STORIES.md`). Picks stills rendered `--bg none`.
Share to set to `offbahr` only before each Share (combobox text). Business Suite screenshots timed out
again partway through; `find` refs worked (same ids each time). Confirmed at
instagram.com/stories/offbahr/: 6 segments, link sticker visible.

| Article | Posted | Link sticker text | Format |
|---|---|---|---|
| home-gym-equipment-for-small-spaces.md | posted 2026-10-28 | "See the 7 picks" | still (motion last frame) |
| winter-car-driveway-snow-tools.md | posted 2026-10-28 | "See the winter kit" | still (motion last frame) |
| air-fryers-by-household-size.md | posted 2026-10-28 | "Find your size" | still (motion last frame) |
| under-sink-organization-ideas.md | posted 2026-10-28 (repeat, oldest Story) | "See all 6 fixes" | still (motion last frame) |

**Never had a Story yet (0).** From here, cycle oldest Story first (next: craft-room 2026-09-10, then the
2026-09-12 batch).

## Daily round 2026-10-29 (repeats, oldest Story first)

5 Stories (the routine's "keep 5 a day" once the never-had list is empty): 3 Picks + 2 Clarity (Clarity
rows in `../vonguul-clarity/INSTAGRAM-STORIES.md`). Picks stills rendered `--bg none`. Share to set to
`offbahr` only before each Share (combobox text). Business Suite screenshots timed out again; `find` refs
worked (same ids each time). Each showed "story is being published"; confirmed at
instagram.com/stories/offbahr/: 5 segments, link sticker visible.

| Article | Posted | Link sticker text | Format |
|---|---|---|---|
| craft-room-organization-ideas.md | posted 2026-10-29 (repeat, oldest Story) | "See all 6 ideas" | still (motion last frame) |
| small-bathroom-storage-ideas.md | posted 2026-10-29 (repeat) | "See all 10 ideas" | still (motion last frame) |
| small-bedroom-closet-organization-ideas.md | posted 2026-10-29 (repeat) | "See all 11 ideas" | still (motion last frame) |

Next oldest: entryway and kitchen-counter (2026-09-12), then the 2026-09-15 batch.

## Daily round 2026-10-30 (new guide, then repeats, oldest Story first)

6 Stories: 3 Picks + 3 Clarity (Clarity rows in `../vonguul-clarity/INSTAGRAM-STORIES.md`). Picks stills rendered
`--bg none`. Share to set to `offbahr` only before each Share (combobox text). `find` refs worked; the editor Apply
ref can read `ref_192` instead of `ref_191`, but `ref_191` still applied the sticker (checked by reopening the
editor). Each showed "story is being published"; instagram.com/stories/offbahr/ showed 9 segments (these 6 plus,
apparently, 3 from 10/29 not yet expired), link sticker visible.

| Article | Posted | Link sticker text | Format |
|---|---|---|---|
| stocking-stuffers-that-organize.md | posted 2026-10-30 (first Story) | "See the 8 small gifts" | still (motion last frame) |
| entryway-organization-ideas.md | posted 2026-10-30 (repeat, oldest Story) | "See all 6 ideas" | still (motion last frame) |
| kitchen-counter-organization-ideas.md | posted 2026-10-30 (repeat) | "See all 11 ideas" | still (motion last frame) |

**Never had a Story yet (0).** Next oldest: the 2026-09-15 batch (shoe storage, coffee bar, freezer, car trunk).

## Daily round 2026-11-01 (new Clarity guide, then repeats, oldest Story first)

5 Stories: 2 Picks + 3 Clarity (Clarity rows in `../vonguul-clarity/INSTAGRAM-STORIES.md`). Picks stills rendered
`--bg none`. Share to set to `offbahr` only before each Share (combobox text). `find` refs worked. One Share click
did not register (the viewport height changed mid-run), so check that the page moved to the Planner before leaving
the composer. instagram.com/stories/offbahr/ showed 5 segments, link sticker visible.

| Article | Posted | Link sticker text | Format |
|---|---|---|---|
| shoe-storage-organization-ideas.md | posted 2026-11-01 (repeat, oldest Story) | "See all 6 fixes" | still (motion last frame) |
| coffee-bar-station-organization-ideas.md | posted 2026-11-01 (repeat) | "See the 7 picks" | still (motion last frame) |

**Never had a Story yet (0).** Next oldest: freezer (2026-09-15), then the 2026-09-17 batch. Car trunk last ran 2026-09-22.

## Daily round 2026-11-02 (repeats, oldest Story first)

5 Stories: 3 Picks + 2 Clarity (Clarity rows in `../vonguul-clarity/INSTAGRAM-STORIES.md`). Picks stills rendered `--bg none`.
Share to set to `offbahr` only before each Share (combobox text, checked before upload and before Share). `find` refs
worked and were the same each time. Each moved to the Planner with "story is being published";
instagram.com/stories/offbahr/ showed 5 segments, link sticker visible.

| Article | Posted | Link sticker text | Format |
|---|---|---|---|
| freezer-organization-ideas.md | posted 2026-11-02 (repeat, oldest Story) | "Fix your freezer type" | still (motion last frame) |
| board-game-puzzle-storage-ideas.md | posted 2026-11-02 (repeat) | "Free up the table" | still (motion last frame) |
| recycling-trash-bin-organization-ideas.md | posted 2026-11-02 (repeat) | "Sort all three streams" | still (motion last frame) |

**Never had a Story yet (0).** Next oldest: water bottle and bookshelf (2026-09-17). Car trunk last ran 2026-09-22.

## Daily round 2026-11-03 (repeats, oldest Story first)

5 Stories: 2 Picks + 3 Clarity (Clarity rows in `../vonguul-clarity/INSTAGRAM-STORIES.md`). Rerun by the owner after the 10:00
run stopped on an unanswered Chrome approval prompt. Picks stills rendered `--bg none`. Share to set to `offbahr` only (combobox
text, checked before upload and before Share). "Create link sticker" now only places the sticker on the canvas: click the sticker
on the canvas (about 1053,402) to open the Link / Custom sticker text form. Element refs changed between Stories, so `find` each
time. Each moved to the Planner with "story is being published"; instagram.com/stories/offbahr/ showed 5 segments, link sticker visible.

| Article | Posted | Link sticker text | Format |
|---|---|---|---|
| water-bottle-tumbler-organization-ideas.md | posted 2026-11-03 (repeat, oldest Story) | "Fix the bottle cabinet" | still (motion last frame) |
| bookshelf-home-library-organization-ideas.md | posted 2026-11-03 (repeat) | "Anchor it before you load" | still (motion last frame) |

**Never had a Story yet (0).** Next oldest: baking supplies, car trunk and spice rack (2026-09-22), then cleaning supplies, cord cable and dorm (2026-09-23).

## Daily round 2026-11-04 (new guide, then repeats, oldest Story first)

6 Stories: 3 Picks + 3 Clarity (Clarity rows in `../vonguul-clarity/INSTAGRAM-STORIES.md`). Rerun by the owner after the 10:00
run stopped on an unanswered Chrome approval prompt. Picks stills rendered `--bg none`. Share to set to `offbahr` only (combobox
text checked before upload and before Share). Edit / More stickers / Create link sticker clicked by JS (button text or aria-label),
then the sticker on the canvas (about 1047,402) clicked to open the Link form (the first Story opened the form directly). Each moved
to the Planner with "story is being published"; instagram.com/stories/offbahr/ showed 11 segments (these 6 plus 5 from 11/03).

| Article | Posted | Link sticker text | Format |
|---|---|---|---|
| coat-closet-organization-ideas.md | posted 2026-11-04 (first Story) | "Give the closet structure" | still (motion last frame) |
| baking-supplies-bakeware-organization-ideas.md | posted 2026-11-04 (repeat, oldest Story) | "Stand the pans up" | still (motion last frame) |
| car-trunk-organization-ideas.md | posted 2026-11-04 (repeat) | "Sort the trunk in 3" | still (motion last frame) |

**Never had a Story yet (0).** Next oldest: spice rack (2026-09-22), then cleaning supplies, cord cable and dorm (2026-09-23).

## Daily round 2026-11-05 (repeats, oldest Story first)

5 Stories (backlog empty, so 5 a day): 3 Picks + 2 Clarity (Clarity rows in `../vonguul-clarity/INSTAGRAM-STORIES.md`). Scheduled
10:00 run. Picks stills rendered `--bg none`. Share to set to `offbahr` only (combobox text checked before upload and before Share).
Edit / More stickers / Create link sticker / Link / sticker text / both Apply buttons all reached by `find` refs; link and sticker
values confirmed by reading the inputs. Each moved to the Planner; instagram.com/stories/offbahr/ showed 5 segments, the first
today's spice rack Story with its "See all 6 spice fixes" sticker.

| Article | Posted | Link sticker text | Format |
|---|---|---|---|
| spice-rack-organization-ideas.md | posted 2026-11-05 (repeat, oldest Story) | "See all 6 spice fixes" | still (motion last frame) |
| cleaning-supplies-closet-organization-ideas.md | posted 2026-11-05 (repeat) | "Give the mop a spot" | still (motion last frame) |
| cord-cable-management-ideas.md | posted 2026-11-05 (repeat) | "Get cords off the floor" | still (motion last frame) |

**Never had a Story yet (0).** Next oldest: dorm (2026-09-23), then the next-oldest repeats.

## Daily round 2026-11-06 (repeats, oldest Story first)

5 Stories: 3 Picks + 2 Clarity (Clarity rows in `../vonguul-clarity/INSTAGRAM-STORIES.md`). Scheduled 10:00 run. Picks stills
rendered `--bg none`. Share to set to `offbahr` only (combobox text checked before upload and before Share). All steps by `find`
refs; link and sticker values confirmed by reading the inputs. Screenshots of Business Suite timed out after the second Story, so
the offbar1 checkbox was found by `find` ("offbar1 checkbox option in Share to dropdown"). The first indoor-growing upload did not
register (no media shown); the second did, and the page showed exactly one 1080 x 1920 item. Each moved to the Planner with "story
is being published"; instagram.com/stories/offbahr/ showed 5 segments (yesterday's had expired), holiday decor second and moon
phases last, link stickers visible.

| Article | Posted | Link sticker text | Format |
|---|---|---|---|
| dorm-room-organization-ideas.md | posted 2026-11-06 (repeat, oldest Story) | "Pack-flat dorm storage" | still (motion last frame) |
| holiday-seasonal-decor-storage-ideas.md | posted 2026-11-06 (repeat) | "Protect the ornaments" | still (motion last frame) |
| indoor-growing-systems-guide.md | posted 2026-11-06 (repeat) | "Pick your grow setup" | still (motion last frame) |

**Never had a Story yet (0).** Next oldest: iPhone cases, gift ideas, winter gear (2026-10-17), then junk drawer, laundry, pet supplies (2026-10-18).

## Daily round 2026-11-07 (repeats, oldest Story first)

5 Stories: 3 Picks + 2 Clarity (Clarity rows in `../vonguul-clarity/INSTAGRAM-STORIES.md`). Scheduled 10:00 run. Picks stills
rendered `--bg none`. Share to set to `offbahr` only (combobox text checked before upload and before Share). All steps by `find`
refs (the refs were identical every round: offbar1 ref_45, Add photo/video ref_18, file input ref_140, Edit ref_143, More stickers
ref_179, Create link sticker ref_205, Link ref_222, sticker text ref_229, sticker Apply ref_232, editor Apply ref_202); link and
sticker values confirmed by reading the inputs. Share at (1243,546). Each moved to the Planner; instagram.com/stories/offbahr/
showed 10 segments (yesterday's 5 plus these 5), link stickers visible.

| Article | Posted | Link sticker text | Format |
|---|---|---|---|
| iphone-15-pro-max-cases.md | posted 2026-11-07 (repeat, oldest Story) | "Check for MagSafe magnets" | still (motion last frame) |
| gift-ideas-for-people-who-love-organizing.md | posted 2026-11-07 (repeat) | "Gifts sorted by person" | still (motion last frame) |
| winter-gear-storage-ideas.md | posted 2026-11-07 (repeat) | "One pocket per person" | still (motion last frame) |

**Never had a Story yet (0).** Next oldest: junk drawer, laundry, pet supplies (2026-10-18), then the next-oldest repeats.

## Daily round 2026-11-08 (repeats, oldest Story first)

5 Stories: 3 Picks + 2 Clarity (Clarity rows in `../vonguul-clarity/INSTAGRAM-STORIES.md`). Scheduled 10:00 run. Picks stills
rendered `--bg none`. Share to set to `offbahr` only (combobox text checked before upload and before Share). Screenshots of Business
Suite timed out from the third Story on, so the rest went by `find` refs (same refs as 2026-11-07, but each must be found again before
it can be clicked); link and sticker values confirmed by reading the inputs. Each moved to the Planner with "story is being published".
instagram.com/stories/offbahr/ showed 5 segments, junk drawer first. Note: the viewer first opened at segment 2 (it skips Stories it
counts as seen), so reload and pause before concluding one is missing.

| Article | Posted | Link sticker text | Format |
|---|---|---|---|
| junk-drawer-organization-ideas.md | posted 2026-11-08 (repeat, oldest Story) | "Give batteries a case" | still (motion last frame) |
| laundry-room-organization-ideas.md | posted 2026-11-08 (repeat) | "Bag the delicates" | still (motion last frame) |
| pet-supplies-organization-ideas.md | posted 2026-11-08 (repeat) | "Give leashes a hook" | still (motion last frame) |

**Never had a Story yet (0).** Next oldest: the rest of the 2026-10-18 round, then the next-oldest repeats.

## Daily round 2026-11-09 (repeats, oldest Story first)

5 Stories: 3 Picks + 2 Clarity (Clarity rows in `../vonguul-clarity/INSTAGRAM-STORIES.md`). Scheduled 10:00 run. Picks stills
rendered `--bg none`. Share to set to `offbahr` only (combobox text checked before upload and before Share). Screenshots of
Business Suite timed out from the start, so everything went by `find` refs (same refs as 2026-11-07; the first Story's refs differed
because the first Share-to click did not open the list). The first garage `file_upload` lost its connection and did not land; the
retry did and the page showed exactly one 1080 x 1920 item. Each moved to the Planner with "story is being published".
instagram.com/stories/offbahr/ showed 7 segments (2 from 11/08 plus these 5, aged 6m to 1m).

| Article | Posted | Link sticker text | Format |
|---|---|---|---|
| digital-privacy-security-essentials.md | posted 2026-11-09 (repeat, oldest Story) | "See the 6 privacy fixes" | still (motion last frame) |
| food-storage-container-organization-ideas.md | posted 2026-11-09 (repeat) | "Double the cabinet shelf" | still (motion last frame) |
| garage-organization-ideas.md | posted 2026-11-09 (repeat) | "Use walls and ceiling" | still (motion last frame) |

**Never had a Story yet (0).** Next oldest: home gym (2026-10-20), then home office, jewelry, kids toy room (2026-10-21).

## Daily round 2026-11-10 (repeats, oldest Story first)

5 Stories: 3 Picks + 2 Clarity (Clarity rows in `../vonguul-clarity/INSTAGRAM-STORIES.md`). Scheduled 10:00 run. Picks stills
rendered `--bg none`. Share to set to `offbahr` only (combobox text checked before upload and before Share). All steps by `find`
refs (same refs as 2026-11-07, found again before each click); link and sticker values confirmed by reading the inputs. Each moved
to the Planner with "story is being published". instagram.com/stories/offbahr/ showed 5 segments in order (home gym, home office,
jewelry, numerology, sage), link stickers visible; the viewer first opened at segment 2 and skipped one, so step through after a reload.

| Article | Posted | Link sticker text | Format |
|---|---|---|---|
| home-gym-organization-ideas.md | posted 2026-11-10 (repeat, oldest Story) | "Get gear off the floor" | still (motion last frame) |
| home-office-organization-ideas.md | posted 2026-11-10 (repeat) | "Give paper a system" | still (motion last frame) |
| jewelry-organization-ideas.md | posted 2026-11-10 (repeat) | "Untangle the necklaces" | still (motion last frame) |

**Never had a Story yet (0).** Next oldest: kids toy room (2026-10-21), then the next-oldest repeats.

## Daily round 2026-11-11 (repeats, oldest Story first)

5 Stories: 3 Picks + 2 Clarity (Clarity rows in `../vonguul-clarity/INSTAGRAM-STORIES.md`). Scheduled 10:00 run. Picks stills
rendered `--bg none`. Share to set to `offbahr` only (combobox text checked before upload and before Share). All steps by `find`
refs (same refs as 2026-11-07, found again before each click); link and sticker values confirmed by reading the inputs. Each moved
to the Planner with "story is being published". instagram.com/stories/offbahr/ showed 5 segments (yesterday's had expired), linen
closet second with its link sticker visible; the other segments were not stepped through one by one.

| Article | Posted | Link sticker text | Format |
|---|---|---|---|
| kids-toy-room-organization-ideas.md | posted 2026-11-11 (repeat, oldest Story) | "Cleanup in one pull" | still (motion last frame) |
| linen-closet-organization-ideas.md | posted 2026-11-11 (repeat) | "Don't crush the down" | still (motion last frame) |
| makeup-vanity-organization-ideas.md | posted 2026-11-11 (repeat) | "Pack makeup in one case" | still (motion last frame) |

**Never had a Story yet (0).** Next oldest: nursery (2026-10-22), then the 2026-10-23 round (refrigerator, sock drawer, under bed, wine bar cart, espresso).

## Daily round 2026-11-12 (repeats, oldest Story first)

5 Stories: 3 Picks + 2 Clarity (Clarity rows in `../vonguul-clarity/INSTAGRAM-STORIES.md`). Scheduled 10:00 run. Picks stills
rendered `--bg none`. Share to set to `offbahr` only (combobox text checked before upload and before Share). Element refs changed
after the first Story, so each was found again. On the first Story "Create link sticker" opened the Link form directly; on the
other four it only placed the sticker, and a click on the sticker on the canvas (about 1047,402) opened the form. Edit / More
stickers / Create link sticker were clicked by JS (button text). Link and sticker values confirmed by reading the inputs. Each moved
to the Planner with "story is being published". instagram.com/stories/offbahr/ showed 6 segments (today's 5 plus, apparently, 1 from
11/11 not yet expired), the refrigerator Story with its "Give cans a rack" sticker visible; the others were not stepped through.

| Article | Posted | Link sticker text | Format |
|---|---|---|---|
| nursery-organization-ideas.md | posted 2026-11-12 (repeat, oldest Story) | "Label clothes by age" | still (motion last frame) |
| refrigerator-organization-ideas.md | posted 2026-11-12 (repeat) | "Give cans a rack" | still (motion last frame) |
| sock-drawer-organization-ideas.md | posted 2026-11-12 (repeat) | "Fold to one size" | still (motion last frame) |

**Never had a Story yet (0).** Next oldest: the rest of the 2026-10-23 round (under bed, wine bar cart, espresso), then the 2026-10-24 round.

## Daily round 2026-11-13 (repeats, oldest Story first)

5 Stories: 3 Picks + 2 Clarity (Clarity rows in `../vonguul-clarity/INSTAGRAM-STORIES.md`). Scheduled 10:00 run. Picks stills
rendered `--bg none`. Share to set to `offbahr` only (combobox text checked before upload and before Share). Business Suite
screenshots timed out all run, so every step used `find` refs; "Create link sticker" opened the Link form directly each time, and
link and sticker values were confirmed by reading the inputs. Each moved to the Planner with "story is being published".
instagram.com/stories/offbahr/ showed 5 segments (yesterday's had expired). The wine bar cart, scrying and tea leaf Stories were
seen with their link stickers; the under-bed and espresso segments were not viewed one by one (the viewer skips, and screenshots
stopped responding), so those two rest on the segment count.

| Article | Posted | Link sticker text | Format |
|---|---|---|---|
| under-bed-storage-organization-ideas.md | posted 2026-11-13 (repeat, oldest Story) | "Swap lids for drawers" | still (motion last frame) |
| wine-bar-cart-organization-ideas.md | posted 2026-11-13 (repeat) | "Hang the glasses up" | still (motion last frame) |
| home-espresso-machine-and-gear-guide.md | posted 2026-11-13 (repeat) | "Tidy the coffee station" | still (motion last frame) |

**Never had a Story yet (0).** The 2026-10-23 round is now fully repeated. Next oldest: the 2026-10-24 round, then humidifiers, holiday hosting, guest room (2026-10-25).

## Daily round 2026-11-14 (repeats, oldest Story first; logged 2026-11-15)

5 Stories: 3 Picks + 2 Clarity (Clarity rows in `../vonguul-clarity/INSTAGRAM-STORIES.md`). The 11-14 scheduled run posted these
but never logged or committed anything; the 11-15 run found them in instagram.com/archive/stories/ (dated 14 Nov, each with its
link sticker) and logged the sticker text from the archive thumbnails.

| Article | Posted | Link sticker text | Format |
|---|---|---|---|
| pots-and-pans-organization-and-cookware-guide.md | posted 2026-11-14 (repeat, oldest Story) | "File pans, don't stack" | still (motion last frame) |
| kitchen-knives-and-knife-storage-guide.md | posted 2026-11-14 (repeat) | "Honing isn't sharpening" | still (motion last frame) |
| holiday-travel-packing-luggage-guide.md | posted 2026-11-14 (repeat) | "Weigh the bag at home" | still (motion last frame) |

## Daily round 2026-11-15 (repeats, oldest Story first)

5 Stories: 3 Picks + 2 Clarity (Clarity rows in `../vonguul-clarity/INSTAGRAM-STORIES.md`). Scheduled 10:00 run. Picks stills
rendered `--bg none`. Share to set to `offbahr` only (combobox text checked before upload and before Share). Edit / More stickers /
Create link sticker clicked by JS (button text); the form opened after a click on the sticker on the canvas (1047,402) every time
except the first. Link and sticker values confirmed by reading the inputs. Each moved to the Planner with "story is being
published". All 5 appear in instagram.com/archive/stories/ dated 15 Nov with their link stickers.

| Article | Posted | Link sticker text | Format |
|---|---|---|---|
| humidifiers-by-room-size.md | posted 2026-11-15 (repeat, oldest Story) | "Measure humidity first" | still (motion last frame) |
| holiday-hosting-seating-serving-storage.md | posted 2026-11-15 (repeat) | "Store the good china" | still (motion last frame) |
| guest-room-ready-for-holiday-visitors.md | posted 2026-11-15 (repeat) | "Inflate it the day before" | still (motion last frame) |

**Never had a Story yet (0).** The 2026-10-24 and 2026-10-25 rounds are now repeated. Next oldest: the 2026-10-26 round onward (check the dated tables above).

## Daily round 2026-11-16 (repeats, oldest Story first: the 2026-10-26 round)

5 Stories: 3 Picks + 2 Clarity (Clarity rows in `../vonguul-clarity/INSTAGRAM-STORIES.md`). Scheduled 10:00 run. Picks stills
rendered `--bg none`. Share to set to `offbahr` only (combobox text checked before upload and before Share). Business Suite
screenshots timed out all run; Edit / More stickers / Create link sticker clicked by JS, the form opened after a click on the sticker
on the canvas (1047,402), link and sticker values confirmed by reading the inputs. Twice (baking, yoga gear) the first Share click
did nothing and a second click published; instagram.com/archive/stories/ shows exactly 5 Stories dated 16 Nov, so no duplicates.
**The space heater and 2027 planner Stories went live WITHOUT a link sticker** (archive thumbnails and the viewer show none, though
the inputs read correctly before Apply); the other three carry theirs. Not reposted, to avoid same-day duplicates.

| Article | Posted | Link sticker text | Format |
|---|---|---|---|
| thanksgiving-turkey-tools-roaster-thermometer.md | posted 2026-11-16 (repeat, oldest Story) | "Check the bird, not clock" | still (motion last frame) |
| holiday-baking-setup-mixer-tools-storage.md | posted 2026-11-16 (repeat) | "Slide the mixer out" | still (motion last frame) |
| space-heaters-heated-throws-warm-one-room.md | posted 2026-11-16 (repeat) | none: sticker did not stick (intended "Lower the thermostat too") | still (motion last frame) |

**Never had a Story yet (0).** Next oldest: artificial Christmas trees (2026-10-26), then the 2026-10-28 round (home gym equipment, winter car, air fryers, under sink). Space heaters is worth repeating early since today's Story had no link.

## Daily round 2026-11-17 (repeats, oldest Story first)

5 Stories: 3 Picks + 2 Clarity (Clarity rows in `../vonguul-clarity/INSTAGRAM-STORIES.md`). Scheduled 10:00 run. Picks stills
rendered `--bg none`. Share to set to `offbahr` only (combobox text checked before upload and before Share). Edit / More stickers
clicked by JS; the link-sticker form opened on a click on "Link" in the sticker panel (628,213) each time (a click on the empty sticker
on the canvas removed it once, so it was re-added). Link and sticker values confirmed by reading the inputs, and the sticker text was
visible on the preview before Share. Each moved to the Planner with "story is being published". instagram.com/archive/stories/
shows exactly 5 Stories dated 17 Nov, each with its link sticker. Space heaters repeated early to replace yesterday's sticker-less Story.

| Article | Posted | Link sticker text | Format |
|---|---|---|---|
| artificial-christmas-trees-and-tree-storage.md | posted 2026-11-17 (repeat, oldest Story) | "Measure the width too" | still (motion last frame) |
| space-heaters-heated-throws-warm-one-room.md | posted 2026-11-17 (early repeat: 11-16 Story had no link) | "Lower the thermostat too" | still (motion last frame) |
| home-gym-equipment-for-small-spaces.md | posted 2026-11-17 (repeat) | "Skip the dumbbell rack" | still (motion last frame) |

**Never had a Story yet (0).** Next oldest: the rest of the 2026-10-28 round (winter car, air fryers, under sink), then onward.

## Daily round 2026-11-18 (repeats, oldest Story first)

5 Stories: 3 Picks + 2 Clarity (Clarity rows in `../vonguul-clarity/INSTAGRAM-STORIES.md`). Scheduled 10:00 run. Picks stills
rendered `--bg none`. Share to set to `offbahr` only (combobox text checked before upload and before Share). Screenshots worked all
run: Edit (716,213) -> More stickers (393,347) -> Link (628,213) -> link field (620,358); after the URL is typed the sticker text field
moves up to (620,428). Link and sticker values confirmed by reading the inputs, and the sticker was visible on the preview before
Share. Each moved to the Planner with "story is being published". instagram.com/archive/stories/ shows exactly 5 Stories dated
18 Nov, each with its link sticker.

| Article | Posted | Link sticker text | Format |
|---|---|---|---|
| winter-car-driveway-snow-tools.md | posted 2026-11-18 (repeat, oldest Story) | "Clear the roof first" | still (motion last frame) |
| air-fryers-by-household-size.md | posted 2026-11-18 (repeat) | "Size it by household" | still (motion last frame) |
| under-sink-organization-ideas.md | posted 2026-11-18 (repeat) | "Mat the cabinet floor" | still (motion last frame) |

**Never had a Story yet (0).** The 2026-10-28 round is now repeated. Next oldest: the 2026-10-29 round onward (check the dated tables above).

## Daily round 2026-11-19 (repeats, oldest Story first: the 2026-10-29 round)

5 Stories: 3 Picks + 2 Clarity (Clarity rows in `../vonguul-clarity/INSTAGRAM-STORIES.md`). Scheduled 10:00 run. Picks stills
rendered `--bg none`. Share to set to `offbahr` only by JS on the combobox options (checked before upload and before Share; it stayed
offbahr-only on later Stories). Screenshots of the composer timed out once, then worked: Edit (715,214) -> More stickers (393,347) ->
Link (628,213) -> link field (620,358) -> sticker text (620,428) -> Apply (727,468) -> editor Apply (1198,605). Link and sticker values
confirmed by reading the inputs; the sticker sometimes takes a few seconds to appear on the composer preview, so zoom again before
Share. Each moved to the Planner with "story is being published". instagram.com/archive/stories/ shows exactly 5 Stories dated
19 Nov, each with its link sticker.

| Article | Posted | Link sticker text | Format |
|---|---|---|---|
| craft-room-organization-ideas.md | posted 2026-11-19 (repeat, oldest Story) | "Keep the paper flat" | still (motion last frame) |
| small-bathroom-storage-ideas.md | posted 2026-11-19 (repeat) | "Free up the counter" | still (motion last frame) |
| small-bedroom-closet-organization-ideas.md | posted 2026-11-19 (repeat) | "Hangers first, bins later" | still (motion last frame) |

**Never had a Story yet (0).** The 2026-10-29 round is now repeated. Next oldest: the 2026-10-30 round (stocking stuffers, entryway, kitchen counter), then onward.

## Daily round 2026-11-20 (repeats, oldest Story first: the 2026-10-30 round)

5 Stories: 3 Picks + 2 Clarity (Clarity rows in `../vonguul-clarity/INSTAGRAM-STORIES.md`). Scheduled 10:00 run. Picks stills
rendered `--bg none`. Share to set to `offbahr` only (offbar1 unchecked at (410,168); combobox text checked before upload and before
Share). Screenshots worked all run with the 2026-11-19 coordinates. One sticker text was 26 characters and got cut at 25, so it was
replaced before Apply. Link and sticker values confirmed by reading the inputs, and the sticker was zoomed on the preview before Share.
Each moved to the Planner with "story is being published". instagram.com/archive/stories/ shows exactly 5 Stories dated 20 Nov, each
with its link sticker.

| Article | Posted | Link sticker text | Format |
|---|---|---|---|
| stocking-stuffers-that-organize.md | posted 2026-11-20 (repeat, oldest Story) | "Gifts that get used daily" | still (motion last frame) |
| entryway-organization-ideas.md | posted 2026-11-20 (repeat) | "Stop dirt at the door" | still (motion last frame) |
| kitchen-counter-organization-ideas.md | posted 2026-11-20 (repeat) | "Dry dishes over the sink" | still (motion last frame) |

**Never had a Story yet (0).** The 2026-10-30 round is now repeated. Next oldest: the 2026-10-31 round onward (check the dated tables above).

## Daily round 2026-11-21 (repeats, oldest Story first: the 2026-11-01 and 2026-11-02 rounds)

5 Stories: 3 Picks + 2 Clarity (Clarity rows in `../vonguul-clarity/INSTAGRAM-STORIES.md`). Scheduled 10:00 run. There is no
2026-10-31 round in this file, so the oldest Picks Stories were shoe storage and coffee bar (11-01), then freezer (11-02). Picks stills
rendered `--bg none`. Share to set to `offbahr` only (offbar1 unchecked at (410,168), zoomed each time; combobox text checked before
upload and before Share). Screenshots worked with the 2026-11-19 coordinates. Link and sticker values confirmed by reading the inputs,
and the sticker checked on the preview before Share. Each moved to the Planner with "story is being published".
instagram.com/stories/offbahr/ shows exactly 5 segments (yesterday's had expired), link sticker visible.

| Article | Posted | Link sticker text | Format |
|---|---|---|---|
| shoe-storage-organization-ideas.md | posted 2026-11-21 (repeat, oldest Story) | "Stand tall boots up" | still (motion last frame) |
| coffee-bar-station-organization-ideas.md | posted 2026-11-21 (repeat) | "Seal the beans" | still (motion last frame) |
| freezer-organization-ideas.md | posted 2026-11-21 (repeat) | "Label before you freeze" | still (motion last frame) |

**Never had a Story yet (0).** Next oldest: board games and recycling (2026-11-02), then the 2026-11-03 round onward.

## Daily round 2026-11-22 (repeats, oldest Story first: the 2026-11-02 and 2026-11-03 rounds)

5 Stories: 3 Picks + 2 Clarity (Clarity rows in `../vonguul-clarity/INSTAGRAM-STORIES.md`). Scheduled 10:00 run. Picks stills
rendered `--bg none`. Share to set to `offbahr` only (offbar1 unchecked at (410,168); combobox text read as `offbahr` before upload and
before Share each time). Screenshots timed out on first load but worked inside the editor; the 2026-11-19 coordinates still fit. Link
and sticker values confirmed by reading the inputs, and the sticker checked on the preview before Share. Each moved to the Planner
with "story is being published". instagram.com/stories/offbahr/ shows 10 segments (yesterday's 5, still inside 24 hours, plus today's 5).

| Article | Posted | Link sticker text | Format |
|---|---|---|---|
| board-game-puzzle-storage-ideas.md | posted 2026-11-22 (repeat, oldest Story) | "Slim cases stack flat" | still (motion last frame) |
| recycling-trash-bin-organization-ideas.md | posted 2026-11-22 (repeat) | "Line the compost bin" | still (motion last frame) |
| water-bottle-tumbler-organization-ideas.md | posted 2026-11-22 (repeat) | "Stand the lids up" | still (motion last frame) |

**Never had a Story yet (0).** Next oldest: bookshelf (2026-11-03), then the 2026-11-04 round onward.

## Daily round 2026-11-23 (repeats, oldest Story first: bookshelf, then the 2026-11-04 round)

5 Stories: 3 Picks + 2 Clarity (Clarity rows in `../vonguul-clarity/INSTAGRAM-STORIES.md`). Scheduled 10:00 run. Picks stills
rendered `--bg none`. Share to set to `offbahr` only (offbar1 unchecked by `find` ref; combobox text read as `offbahr` before upload
and before Share each time). Screenshots timed out on first load but worked inside the editor; the 2026-11-19 coordinates still fit
(Edit at (715,228) after the page scrolls slightly). Link and sticker values confirmed by reading the inputs. The page preview can lag
a few seconds behind the editor: on the coat closet Story it first showed no sticker, reopening the editor showed it was there, and
the preview then caught up, so wait for the sticker on the preview before Share. Each moved to the Planner with "story is being
published". instagram.com/stories/offbahr/ shows 5 segments (yesterday's had expired), the last one today's shadow work Story,
link stickers visible.

| Article | Posted | Link sticker text | Format |
|---|---|---|---|
| bookshelf-home-library-organization-ideas.md | posted 2026-11-23 (repeat, oldest Story) | "Hold the row upright" | still (motion last frame) |
| coat-closet-organization-ideas.md | posted 2026-11-23 (repeat) | "One pocket per person" | still (motion last frame) |
| baking-supplies-bakeware-organization-ideas.md | posted 2026-11-23 (repeat) | "Seal the flour" | still (motion last frame) |

**Never had a Story yet (0).** Next oldest: car trunk (2026-11-04), then the 2026-11-05 round onward.

## Daily round 2026-11-24 (repeats, oldest Story first: car trunk, then the 2026-11-05 round)

5 Stories: 3 Picks + 2 Clarity (Clarity rows in `../vonguul-clarity/INSTAGRAM-STORIES.md`). Scheduled 10:00 run. Picks stills
rendered `--bg none`. Share to set to `offbahr` only (offbar1 unchecked by `find` ref each time; combobox text read as `offbahr`
before upload and before Share). The first screenshot on the composer timed out, later ones worked; the 2026-11-19 coordinates still
fit. Note: `find` refs must be looked up again in each batch before clicking them (a click on a not-yet-found ref fails). Link and
sticker values confirmed by reading the inputs, sticker checked on the preview before Share. Each moved to the Planner with "story is
being published". instagram.com/stories/offbahr/ shows 7 segments (yesterday's 2 Clarity, still inside 24 hours, plus today's 5), the
last one today's Akashic records Story with its link sticker.

| Article | Posted | Link sticker text | Format |
|---|---|---|---|
| car-trunk-organization-ideas.md | posted 2026-11-24 (repeat, oldest Story) | "Check the kit first" | still (motion last frame) |
| spice-rack-organization-ideas.md | posted 2026-11-24 (repeat) | "Label before a new rack" | still (motion last frame) |
| cleaning-supplies-closet-organization-ideas.md | posted 2026-11-24 (repeat) | "One caddy, one trip" | still (motion last frame) |

**Never had a Story yet (0).** Next oldest: cord management (2026-11-05), then the 2026-11-06 round onward.

## Daily round 2026-11-25 (repeats, oldest Story first: cord management, then the 2026-11-06 round)

5 Stories: 3 Picks + 2 Clarity (Clarity rows in `../vonguul-clarity/INSTAGRAM-STORIES.md`). Scheduled 10:00 run. Picks stills
rendered `--bg none`. Share to set to `offbahr` only (offbar1 unchecked at (410,168) and zoomed each time; combobox text read as
`offbahr` before upload and before Share). Viewport was 1568x737 today: Edit (715,214) -> More stickers (393,331) -> Link (628,197)
-> link field (628,343) -> sticker text (610,413) -> Apply (727,452) -> editor Apply (1197,591) -> Share (1243,532). Screenshots
worked all run. Link and sticker values confirmed by reading the inputs, sticker checked on the preview before Share. Each moved to
the Planner with "story is being published". instagram.com/stories/offbahr/ shows 7 segments (yesterday's 2 Clarity, still inside
24 hours, plus today's 5), the last one today's candle magic Story with its link sticker.

| Article | Posted | Link sticker text | Format |
|---|---|---|---|
| cord-cable-management-ideas.md | posted 2026-11-25 (repeat, oldest Story) | "Tray first, sleeves next" | still (motion last frame) |
| dorm-room-organization-ideas.md | posted 2026-11-25 (repeat) | "Bins that fold flat" | still (motion last frame) |
| holiday-seasonal-decor-storage-ideas.md | posted 2026-11-25 (repeat) | "Reel the lights up" | still (motion last frame) |

**Never had a Story yet (0).** Next oldest: indoor growing (2026-11-06), then the 2026-11-07 round onward.

## Daily round 2026-11-26 (repeats, oldest Story first: indoor growing, then the 2026-11-07 round)

5 Stories: 3 Picks + 2 Clarity (Clarity rows in `../vonguul-clarity/INSTAGRAM-STORIES.md`). Scheduled 10:00 run. Picks stills
rendered `--bg none`. Share to set to `offbahr` only (offbar1 unchecked at (410,168) and zoomed each time; combobox text read as
`offbahr` before upload and before Share). Viewport 1568x779; the 2026-10-26 coordinates fit: Edit by `find` ref -> More stickers
(393,347) -> Link (628,213) -> link field (628,359) -> sticker text (610,429) -> Apply (727,468) -> editor Apply (1198,605) -> Share
(1243,545). Link and sticker values confirmed by reading the inputs, sticker checked on the preview before Share. Each moved to the
Planner with "story is being published". instagram.com/stories/offbahr/ shows 5 segments (yesterday's had expired), the last one
today's sacred geometry Story with its link sticker.

| Article | Posted | Link sticker text | Format |
|---|---|---|---|
| indoor-growing-systems-guide.md | posted 2026-11-26 (repeat, oldest Story) | "Pick your size first" | still (motion last frame) |
| iphone-15-pro-max-cases.md | posted 2026-11-26 (repeat) | "Check the exact model" | still (motion last frame) |
| gift-ideas-for-people-who-love-organizing.md | posted 2026-11-26 (repeat) | "Gifts used in January" | still (motion last frame) |

**Never had a Story yet (0).** Next oldest: winter gear (2026-11-07), then the 2026-11-08 round onward.

## Daily round 2026-11-27 (repeats, oldest Story first: winter gear, then the 2026-11-08 round)

5 Stories: 3 Picks + 2 Clarity (Clarity rows in `../vonguul-clarity/INSTAGRAM-STORIES.md`). Scheduled 10:00 run. Picks stills
rendered `--bg none`. Share to set to `offbahr` only (offbar1 unchecked by `find` ref each time; combobox text read as `offbahr`
before upload and before Share). The first composer screenshot timed out, later ones worked; the 2026-10-26 coordinates fit: Edit
(715,214) -> More stickers (393,347) -> Link (628,213) -> link field (620,358) -> sticker text (610,429) -> Apply (727,468) -> editor
Apply (1198,605) -> Share (1243,531). Link and sticker values confirmed by reading the inputs, sticker checked on the preview before
Share. Each moved to the Planner with "story is being published". instagram.com/stories/offbahr/ shows 6 segments (one of
yesterday's still inside 24 hours, plus today's 5), link stickers visible.

| Article | Posted | Link sticker text | Format |
|---|---|---|---|
| winter-gear-storage-ideas.md | posted 2026-11-27 (repeat, oldest Story) | "Dry boots from inside" | still (motion last frame) |
| junk-drawer-organization-ideas.md | posted 2026-11-27 (repeat) | "Liner first, tray second" | still (motion last frame) |
| laundry-room-organization-ideas.md | posted 2026-11-27 (repeat) | "Use the gap by the washer" | still (motion last frame) |

**Never had a Story yet (0).** Next oldest: pet supplies (2026-11-08), then the 2026-11-09 round onward.

## Daily round 2026-11-28 (repeats, oldest Story first: pet supplies, then the 2026-11-09 round)

5 Stories: 3 Picks + 2 Clarity (Clarity rows in `../vonguul-clarity/INSTAGRAM-STORIES.md`). Scheduled 10:00 run. Picks stills
rendered `--bg none`. Share to set to `offbahr` only (offbar1 unchecked each time; combobox text read as `offbahr` before upload and
before Share). The 2026-10-26 coordinates fit. One slip: on the 5th Story (food storage) the editor had not opened when the sticker
clicks ran, so an emoji sticker landed and the typed URL hit the page (it opened Facebook's keyboard-shortcuts panel; nothing else
changed). Closed the panel, cancelled the edit, and redid the link sticker step by step with `find` refs; the shared Story is clean.
Link and sticker values confirmed by reading the inputs, sticker checked on the preview before Share. Each moved to the Planner with
"story is being published". instagram.com/stories/offbahr/ shows 10 segments (yesterday's 5 still inside 24 hours, plus today's 5);
the last is today's food storage Story with its link sticker.

| Article | Posted | Link sticker text | Format |
|---|---|---|---|
| pet-supplies-organization-ideas.md | posted 2026-11-28 (repeat, oldest Story) | "Find the leash first try" | still (motion last frame) |
| digital-privacy-security-essentials.md | posted 2026-11-28 (repeat) | "Cover the lens for real" | still (motion last frame) |
| food-storage-container-organization-ideas.md | posted 2026-11-28 (repeat) | "Stand the lids up" | still (motion last frame) |

**Never had a Story yet (0).** Next oldest: garage (2026-11-09), then the 2026-11-10 round onward.

## Daily round 2026-11-29 (repeats, oldest Story first: garage, then the 2026-11-10 round)

5 Stories: 3 Picks + 2 Clarity (Clarity rows in `../vonguul-clarity/INSTAGRAM-STORIES.md`). Scheduled 10:00 run. Picks stills
rendered `--bg none`. Share to set to `offbahr` only (offbar1 unchecked at (410,168) each time; combobox text read as `offbahr` before
upload and before Share). The 2026-10-26 coordinates fit (viewport 1568x779; Share at (1243,532)); screenshot taken with the link form
open before typing, so no repeat of yesterday's slip. Link and sticker values confirmed by reading the inputs, sticker checked on the
preview before Share. Each moved to the Planner with "story has been published". instagram.com/stories/offbahr/ shows 5 segments
(yesterday's had expired), link stickers visible.

| Article | Posted | Link sticker text | Format |
|---|---|---|---|
| garage-organization-ideas.md | posted 2026-11-29 (repeat, oldest Story) | "Hang the long handles" | still (motion last frame) |
| home-gym-organization-ideas.md | posted 2026-11-29 (repeat) | "Off the floor, on a wall" | still (motion last frame) |
| home-office-organization-ideas.md | posted 2026-11-29 (repeat) | "Add a drawer, no drilling" | still (motion last frame) |

**Never had a Story yet (0).** Next oldest: jewelry (2026-11-10), then the 2026-11-11 round onward.

## Daily round 2026-11-30 (repeats, oldest Story first: jewelry, then the 2026-11-11 round)

5 Stories: 3 Picks + 2 Clarity (Clarity rows in `../vonguul-clarity/INSTAGRAM-STORIES.md`). Scheduled 10:00 run. Picks stills
rendered `--bg none`. Share to set to `offbahr` only (offbar1 unchecked at (410,168) each time; combobox text read as `offbahr` before
upload and before Share). The 2026-10-26 coordinates fit (Share at (1243,532)). On the first two Stories the link form only opened after
a click on the sticker on the canvas (1053,402); on the other three it opened by itself, so take a screenshot after adding the sticker
and only click the canvas if the form is closed (a click there when it was open removed the sticker once, and it was re-added). Link and
sticker values confirmed by reading the inputs, sticker checked on the preview before Share. Each moved to the Planner.
instagram.com/archive/stories/ shows exactly 5 Stories dated 30 Nov, each with its link sticker.

| Article | Posted | Link sticker text | Format |
|---|---|---|---|
| jewelry-organization-ideas.md | posted 2026-11-30 (repeat, oldest Story) | "Divide the drawer" | still (motion last frame) |
| kids-toy-room-organization-ideas.md | posted 2026-11-30 (repeat) | "Hang the stuffed animals" | still (motion last frame) |
| linen-closet-organization-ideas.md | posted 2026-11-30 (repeat) | "Divide the towel stacks" | still (motion last frame) |

**Never had a Story yet (0).** Next oldest: makeup vanity (2026-11-11), then the 2026-11-12 round onward.

## Daily round 2026-12-01 (repeats, oldest Story first: makeup vanity, then the 2026-11-12 round)

5 Stories: 3 Picks + 2 Clarity (Clarity rows in `../vonguul-clarity/INSTAGRAM-STORIES.md`). Scheduled 10:00 run. Picks stills
rendered `--bg none`. Share to set to `offbahr` only (offbar1 unchecked at (410,168) each time; combobox text read as `offbahr` before
upload and before Share; it contains zero-width characters, so strip them when comparing). The 2026-10-26 coordinates fit (Add
photo/video (601,336), Share (1243,532)). The link form opened by itself on all 5; a JS check for "Edit photo" and "Add link sticker" in
the page text before typing stops the batch if it has not. Link and sticker values confirmed by reading the inputs, sticker checked on
the preview before Share. Each moved to the Planner. instagram.com/archive/stories/ shows exactly 5 Stories dated 1 Dec, each with its
link sticker.

| Article | Posted | Link sticker text | Format |
|---|---|---|---|
| makeup-vanity-organization-ideas.md | posted 2026-12-01 (repeat, oldest Story) | "Spin the tray to you" | still (motion last frame) |
| nursery-organization-ideas.md | posted 2026-12-01 (repeat) | "Give diapers a caddy" | still (motion last frame) |
| refrigerator-organization-ideas.md | posted 2026-12-01 (repeat) | "Stack the eggs safely" | still (motion last frame) |

**Never had a Story yet (0).** Next oldest: sock drawer (2026-11-12), then the 2026-11-13 round onward.

## Daily round 2026-12-02 (repeats, oldest Story first: sock drawer, then the 2026-11-13 round)

5 Stories: 3 Picks + 2 Clarity (Clarity rows in `../vonguul-clarity/INSTAGRAM-STORIES.md`). Scheduled 10:00 run. Picks stills
rendered `--bg none`. Share to set to `offbahr` only (offbar1 unchecked at (410,168) each time; combobox text read as `offbahr`, zero-width
characters stripped, before upload and before Share). The 2026-10-26 coordinates fit (Add photo/video (601,336), Share (1243,530)). The
link form opened by itself on all 5 (JS check for "Edit photo" + "Add link sticker" before typing). Link and sticker values confirmed by
reading the inputs, sticker checked on the preview before Share. Each moved to the Planner with "being published".
instagram.com/archive/stories/ shows exactly 5 Stories dated 2 Dec, each with its link sticker.

| Article | Posted | Link sticker text | Format |
|---|---|---|---|
| sock-drawer-organization-ideas.md | posted 2026-12-02 (repeat, oldest Story) | "Stand shirts on edge" | still (motion last frame) |
| under-bed-storage-organization-ideas.md | posted 2026-12-02 (repeat) | "Add risers, gain space" | still (motion last frame) |
| wine-bar-cart-organization-ideas.md | posted 2026-12-02 (repeat) | "Give bottles a rack" | still (motion last frame) |

**Never had a Story yet (0).** Next oldest: home espresso (2026-11-13), then the 2026-11-14 round onward.

## Daily round 2026-12-03 (repeats, oldest Story first: home espresso, then the 2026-11-14 round)

5 Stories: 3 Picks + 2 Clarity (Clarity rows in `../vonguul-clarity/INSTAGRAM-STORIES.md`). Scheduled 10:00 run. Picks stills
rendered `--bg none`. Share to set to `offbahr` only (offbar1 unchecked at (410,168) each time, checked on a zoom; combobox text read as
`offbahr`, zero-width characters stripped, before upload and before Share). The 2026-10-26 coordinates fit (Add photo/video (601,336),
Share (1243,531)). The link form opened by itself on all 5 (JS check for "Edit photo" + "Add link sticker" before typing). Link and
sticker values confirmed by reading the inputs, sticker checked on the preview before Share. Each moved to the Planner with "being
published". instagram.com/archive/stories/ shows exactly 5 Stories dated 3 Dec. Screenshots of the Instagram tab timed out, so the
archive count was read by JS.

| Article | Posted | Link sticker text | Format |
|---|---|---|---|
| home-espresso-machine-and-gear-guide.md | posted 2026-12-03 (repeat, oldest Story) | "Give the puck a home" | still (motion last frame) |
| pots-and-pans-organization-and-cookware-guide.md | posted 2026-12-03 (repeat) | "Lids get their own rack" | still (motion last frame) |
| kitchen-knives-and-knife-storage-guide.md | posted 2026-12-03 (repeat) | "Get knives out of drawers" | still (motion last frame) |

**Never had a Story yet (0).** Next oldest: holiday travel packing (2026-11-14), then the 2026-11-15 round (humidifiers, holiday hosting, guest room) onward.

## Daily round 2026-12-04 (repeats, oldest Story first: holiday travel packing, then the 2026-11-15 round)

5 Stories: 3 Picks + 2 Clarity (Clarity rows in `../vonguul-clarity/INSTAGRAM-STORIES.md`). Scheduled 10:00 run. Picks stills
rendered `--bg none`. Share to set to `offbahr` only (offbar1 unchecked at (410,168) each time, checked on a zoom; combobox text read as
`offbahr`, zero-width characters stripped, before upload and before Share). The link form did NOT open by itself today: each Story went
Edit (717,213) -> More stickers (393,347) -> Link sticker (628,213) -> link field (628,358) / sticker text (610,428) -> Apply (727,468) ->
editor Apply (1198,605); the page sits about 9 px higher than the 10-26 layout. Link and sticker values confirmed by reading the inputs,
sticker checked on the preview before Share (1243,530). Each moved to the Planner with "being published". instagram.com/archive/stories/
shows exactly 5 Stories dated 4 Dec, each with its link sticker.

| Article | Posted | Link sticker text | Format |
|---|---|---|---|
| holiday-travel-packing-luggage-guide.md | posted 2026-12-04 (repeat, oldest Story) | "Weigh the bag at home" | still (motion last frame) |
| humidifiers-by-room-size.md | posted 2026-12-04 (repeat) | "Measure humidity first" | still (motion last frame) |
| holiday-hosting-seating-serving-storage.md | posted 2026-12-04 (repeat) | "Give the coats a rack" | still (motion last frame) |

**Never had a Story yet (0).** Next oldest: guest room (2026-11-15), then the 2026-11-16 round onward.

## Daily round 2026-12-05 (repeats, oldest Story first: guest room, then the 2026-11-16 round)

5 Stories: 3 Picks + 2 Clarity (Clarity rows in `../vonguul-clarity/INSTAGRAM-STORIES.md`). Scheduled 10:00 run. Picks stills
rendered `--bg none`. Business Suite screenshots timed out all run, so everything went by `find` refs and JS: Share to set to `offbahr`
only (offbar1 unchecked at (410,168), combobox text read as `offbahr`, zero-width characters stripped, before upload and before Share).
Refs were stable across all 5: Add photo/video ref_16 -> file input ref_118 -> Edit ref_121 -> More stickers ref_157 -> Create link
sticker ref_183 -> link field (628,358) / sticker text (610,428) by coordinate -> sticker Apply ref_208/209 -> editor Apply ref_180 ->
Share ref_30. Link and sticker values confirmed by reading the inputs, sticker text confirmed in the editor before Share. Each moved to the
Planner with "being published". instagram.com/archive/stories/ shows exactly 5 Stories dated 5 Dec (grid position of the date labels,
read by JS).

| Article | Posted | Link sticker text | Format |
|---|---|---|---|
| guest-room-ready-for-holiday-visitors.md | posted 2026-12-05 (repeat, oldest Story) | "Top the air mattress" | still (motion last frame) |
| thanksgiving-turkey-tools-roaster-thermometer.md | posted 2026-12-05 (repeat) | "Check 165°F in 3 spots" | still (motion last frame) |
| holiday-baking-setup-mixer-tools-storage.md | posted 2026-12-05 (repeat) | "Use same-size scoops" | still (motion last frame) |

**Never had a Story yet (0).** Next oldest: artificial trees, space heaters, home gym (2026-11-17), then the 2026-11-18 round onward.

## Daily round 2026-12-06 (repeats, oldest Story first: the 2026-11-17 round)

5 Stories: 3 Picks + 2 Clarity (Clarity rows in `../vonguul-clarity/INSTAGRAM-STORIES.md`). Scheduled 1:00 PM run. Picks stills
rendered `--bg none`. Share to set to `offbahr` only (offbar1 unchecked at (410,168) each time, checked on a zoom; combobox text read as
`offbahr`, zero-width characters stripped, before upload and before Share). The link form did not open by itself; each Story went
Edit (715,214) -> More stickers (393,347) -> Link sticker (628,213) -> link field (628,358) / sticker text (610,428) -> Apply (727,468) ->
editor Apply (1198,607) -> Share (1243,531). Screenshots worked all run. Link values confirmed by reading the inputs, sticker checked on
a zoom of the preview before Share. Each moved to the Planner with "being published". instagram.com/archive/stories/ shows exactly 5
Stories under 6 Dec, each with its link sticker.

| Article | Posted | Link sticker text | Format |
|---|---|---|---|
| artificial-christmas-trees-and-tree-storage.md | posted 2026-12-06 (repeat, oldest Story) | "Hinged branches save time" | still (motion last frame) |
| space-heaters-heated-throws-warm-one-room.md | posted 2026-12-06 (repeat) | "Skip the power strip" | still (motion last frame) |
| home-gym-equipment-for-small-spaces.md | posted 2026-12-06 (repeat) | "Gear that folds away" | still (motion last frame) |

**Never had a Story yet (0).** Next oldest: the 2026-11-18 round onward.

## Daily round 2026-12-07 (repeats, oldest Story first: the 2026-11-18 round)

5 Stories: 3 Picks + 2 Clarity (Clarity rows in `../vonguul-clarity/INSTAGRAM-STORIES.md`). Scheduled 1:00 PM run. Picks stills
rendered `--bg none`. The composer loaded behind a pale veil the first time and the first Share-to click did nothing; a second click opened
it. Share to set to `offbahr` only (offbar1 unchecked at (410,168) each time, checked on a zoom; combobox text read as `offbahr`, zero-width
characters stripped, before upload and before Share). Same coordinates as 12-06: Edit (715,214) -> More stickers (393,347) -> Link sticker
(628,213) -> link field (628,358) / sticker text (610,428) -> Apply (727,468) -> editor Apply (1198,605) -> Share (1243,531). Link values
confirmed by reading the inputs, sticker checked on a zoom of the preview before Share. Each moved to the Planner with "being published".
instagram.com/archive/stories/ shows exactly 5 Stories under 7 Dec (grid position of the date labels, read by JS; screenshots timed out there).

| Article | Posted | Link sticker text | Format |
|---|---|---|---|
| winter-car-driveway-snow-tools.md | posted 2026-12-07 (repeat, oldest Story) | "Cover the glass overnight" | still (motion last frame) |
| air-fryers-by-household-size.md | posted 2026-12-07 (repeat) | "Single layer crisps best" | still (motion last frame) |
| under-sink-organization-ideas.md | posted 2026-12-07 (repeat) | "Protect the cabinet floor" | still (motion last frame) |

**Never had a Story yet (0).** Next oldest: the 2026-11-19 round (craft room, small bathroom, small bedroom closet) onward.

## Daily round 2026-12-08 (repeats, oldest Story first: the 2026-11-19 round)

5 Stories: 3 Picks + 2 Clarity (Clarity rows in `../vonguul-clarity/INSTAGRAM-STORIES.md`). Scheduled 1:00 PM run. Picks stills
rendered `--bg none`. Share to set to `offbahr` only (offbar1 unchecked at (410,168) each time, checked on a zoom; combobox text read as
`offbahr`, zero-width characters stripped, before upload and before Share). The page sat about 9 px higher, same as 12-04: Edit (717,213) ->
More stickers (393,347) -> Link sticker (628,213) -> link field (628,358) / sticker text (610,428) -> Apply (727,468) -> editor Apply
(1198,605) -> Share (1243,530). Link values confirmed by reading the inputs, sticker checked on the preview before Share. Each moved to the
Planner. instagram.com/stories/offbahr/ shows 10 progress segments afterwards (the 5 from 12-07, still inside 24 hours, plus today's 5).

| Article | Posted | Link sticker text | Format |
|---|---|---|---|
| craft-room-organization-ideas.md | posted 2026-12-08 (repeat, oldest Story) | "Put the kit on wheels" | still (motion last frame) |
| small-bathroom-storage-ideas.md | posted 2026-12-08 (repeat) | "Start under the sink" | still (motion last frame) |
| small-bedroom-closet-organization-ideas.md | posted 2026-12-08 (repeat) | "Slim hangers first" | still (motion last frame) |

**Never had a Story yet (0).** Next oldest: the 2026-11-20 round onward.

## Daily round 2026-12-09 (repeats, oldest Story first: the 2026-11-20 round)

5 Stories: 3 Picks + 2 Clarity (Clarity rows in `../vonguul-clarity/INSTAGRAM-STORIES.md`). Scheduled 1:00 PM run. Picks stills
rendered `--bg none`. Share to set to `offbahr` only (offbar1 unchecked at (410,168) each time, checked on a zoom; combobox text read as
`offbahr`, zero-width characters stripped, before upload and before Share). The viewport dropped from 779 to 737 px tall partway through
(after the 3rd Story), which moved the editor dialog about 16 px up: link field (628,343), sticker text (628,412), Apply (727,452), editor
Apply (1198,590), Share (1243,547). Before that was noticed, keystrokes for the 4th Story landed on the page and opened Facebook's
keyboard-shortcuts dialog; nothing was shared, the draft was discarded and that Story redone. Use `find` refs or a screenshot after any
viewport change. Link values confirmed by reading the inputs, sticker checked on the preview before Share. Each moved to the Planner.
instagram.com/stories/offbahr/ shows 10 progress segments afterwards (12-08's 5, still inside 24 hours, plus today's 5).

| Article | Posted | Link sticker text | Format |
|---|---|---|---|
| stocking-stuffers-that-organize.md | posted 2026-12-09 (repeat, oldest Story) | "Gifts they won't buy" | still (motion last frame) |
| entryway-organization-ideas.md | posted 2026-12-09 (repeat) | "Catch dirt at the door" | still (motion last frame) |
| kitchen-counter-organization-ideas.md | posted 2026-12-09 (repeat) | "Fix the coffee spot first" | still (motion last frame) |

**Never had a Story yet (0).** Next oldest: the 2026-11-21 round (shoe storage, coffee bar, freezer) onward.

## Daily round 2026-12-10 (repeats, oldest Story first: the 2026-11-21 round; Thursday Movement Story)

5 article Stories: 3 Picks + 2 Clarity (Clarity rows in `../vonguul-clarity/INSTAGRAM-STORIES.md`), plus the Movement Story (theme 2,
`movement-2.png`, link sticker `https://vonguul.com` "Visit vonguul.com", logged in `MOVEMENT-POSTS.md`; no AI label option was shown,
the card itself says "AI-generated image"). Scheduled 1:00 PM run. Picks stills rendered `--bg none`. Share to set to `offbahr` only
(offbar1 unchecked at (410,168) each time, checked on a zoom; combobox text read as `offbahr` before upload and before Share). Viewport stayed
1568x779 all round. `find` refs change between page loads (ref_16/128/131/167/193 on most loads, ref_118/121/157/183 on one), so find them
each time. Link values confirmed by reading the inputs, sticker checked on the preview before Share. Each moved to the Planner.
instagram.com/stories/offbahr/ shows 9 progress segments afterwards (3 older ones still inside 24 hours, then today's Movement Story and 5).

| Article | Posted | Link sticker text | Format |
|---|---|---|---|
| shoe-storage-organization-ideas.md | posted 2026-12-10 (repeat, oldest Story) | "Stack pairs, not shelves" | still (motion last frame) |
| coffee-bar-station-organization-ideas.md | posted 2026-12-10 (repeat) | "Give coffee its own spot" | still (motion last frame) |
| freezer-organization-ideas.md | posted 2026-12-10 (repeat) | "Label before it freezes" | still (motion last frame) |

**Never had a Story yet (0).** Next oldest: the 2026-11-22 round onward.

## Daily round 2026-12-11 (repeats, oldest Story first: the 2026-11-22 round)

5 Stories: 3 Picks + 2 Clarity (Clarity rows in `../vonguul-clarity/INSTAGRAM-STORIES.md`). Scheduled 1:00 PM run. Picks stills rendered
`--bg none`. Share to set to `offbahr` only (offbar1 unchecked at (410,168) each time, checked on a zoom; combobox text read as `offbahr` before
upload and before Share). Viewport 1568x779 all round, same coordinates as 12-10. `find` refs shift between loads (More stickers was ref_167 on
most loads, ref_169 on one, which opened the Mention panel instead; nothing was added), so clicking More stickers at (393,347) and the Link
sticker at (628,214) by coordinate was more reliable. On the first Story the outer preview did not draw the sticker; reopening Edit showed it
was there, and it appeared after closing the editor. Link values confirmed by reading the inputs, sticker checked on the editor preview before
Share. Each moved to the Planner. instagram.com/stories/offbahr/ shows 9 segments afterwards (4 older ones still inside 24 hours, then today's 5,
each opened and checked).

| Article | Posted | Link sticker text | Format |
|---|---|---|---|
| board-game-puzzle-storage-ideas.md | posted 2026-12-11 (repeat, oldest Story) | "Trays for the tokens" | still (motion last frame) |
| recycling-trash-bin-organization-ideas.md | posted 2026-12-11 (repeat) | "Two bins, one cabinet" | still (motion last frame) |
| water-bottle-tumbler-organization-ideas.md | posted 2026-12-11 (repeat) | "Dry them upside down" | still (motion last frame) |

**Never had a Story yet (0).** Next oldest: the 2026-11-23 round (bookshelf, coat closet, baking) onward.

## Daily round 2026-12-13 (repeats, oldest Story first: the 2026-11-23 round)

5 Stories: 3 Picks + 2 Clarity (Clarity rows in `../vonguul-clarity/INSTAGRAM-STORIES.md`). Scheduled 1:00 PM run (Sunday; no 2026-12-12 round
was run). Picks stills rendered `--bg none`. Share to set to `offbahr` only (offbar1 unchecked at (410,168) each time, checked on a zoom; combobox
text read as `offbahr` before upload and before Share). Viewport 1568x779 all round, same coordinates as 12-11 (Edit (715,214), More stickers
(393,347), Link sticker (628,214), link field (627,359), sticker text (610,429), Apply (727,468), editor Apply (1198,606), Share (1243,530)).
Link values confirmed by reading the inputs, sticker checked on the preview before Share. Each moved to the Planner.
instagram.com/stories/offbahr/ shows 6 segments afterwards (1 older one still inside 24 hours, then today's 5; the bookshelf and meditation
Stories were opened and checked).

| Article | Posted | Link sticker text | Format |
|---|---|---|---|
| bookshelf-home-library-organization-ideas.md | posted 2026-12-13 (repeat, oldest Story) | "Face a favorite out" | still (motion last frame) |
| coat-closet-organization-ideas.md | posted 2026-12-13 (repeat) | "Start with the hangers" | still (motion last frame) |
| baking-supplies-bakeware-organization-ideas.md | posted 2026-12-13 (repeat) | "Divide the measuring cups" | still (motion last frame) |

**Never had a Story yet (0).** Next oldest: the 2026-11-24 round onward.

## Daily round 2026-12-14 (repeats, oldest Story first: the 2026-11-24 round)

5 Stories: 3 Picks + 2 Clarity (Clarity rows in `../vonguul-clarity/INSTAGRAM-STORIES.md`). Scheduled 1:00 PM run (Monday). Picks stills rendered
`--bg none`. Share to set to `offbahr` only (offbar1 unchecked at (410,168) each time, checked on a zoom; combobox text read as `offbahr` before
upload and before Share). Same coordinates as 12-13 (Edit (715,214), More stickers (393,347), Link sticker (628,214), link field (627,359),
sticker text (610,429), Apply (727,468), editor Apply (1198,606), Share (1243,531)). Link values confirmed by reading the inputs, sticker checked on
the preview before Share. Each moved to the Planner. instagram.com/stories/offbahr/ shows 9 segments afterwards (4 older ones still inside 24 hours,
then today's 5; the car trunk Story was opened and checked mid-row, the feng shui Story is the last segment).

| Article | Posted | Link sticker text | Format |
|---|---|---|---|
| car-trunk-organization-ideas.md | posted 2026-12-14 (repeat, oldest Story) | "Give the trash a spot" | still (motion last frame) |
| spice-rack-organization-ideas.md | posted 2026-12-14 (repeat) | "Use the cabinet door" | still (motion last frame) |
| cleaning-supplies-closet-organization-ideas.md | posted 2026-12-14 (repeat) | "Bin the small stuff" | still (motion last frame) |

**Never had a Story yet (0).** Next oldest: the 2026-11-25 round (cord/cable, dorm, holiday decor) onward.

## Daily round 2026-12-15 (repeats, oldest Story first: the 2026-11-25 round; Tuesday Movement Story)

5 Stories: 3 Picks + 2 Clarity (Clarity rows in `../vonguul-clarity/INSTAGRAM-STORIES.md`), plus the Movement Story (theme 3, logged in
`MOVEMENT-POSTS.md`, link sticker `https://vonguul.com` "Visit vonguul.com"). Scheduled 1:00 PM run. Picks stills rendered `--bg none`. Share to set to
`offbahr` only (offbar1 unchecked at (410,168) each time, checked on a zoom; combobox text read as `offbahr` before upload and before Share). The
composer first loaded under a faint overlay; one click on Share to cleared it. Same coordinates as 12-14 (More stickers (393,347), Link sticker
(628,214), link field (627,359), sticker text (610,429), Apply (727,468), editor Apply (1198,606), Share (1243,545)); Edit clicked by `find` ref.
Link values confirmed by reading the inputs, sticker checked on the preview before Share. Each moved to the Planner. instagram.com/stories/offbahr/
shows 6 segments, all today's (Movement first, oracle cards last; both opened and checked).

| Article | Posted | Link sticker text | Format |
|---|---|---|---|
| cord-cable-management-ideas.md | posted 2026-12-15 (repeat, oldest Story) | "Box the power strip" | still (motion last frame) |
| dorm-room-organization-ideas.md | posted 2026-12-15 (repeat) | "Storage under the bed" | still (motion last frame) |
| holiday-seasonal-decor-storage-ideas.md | posted 2026-12-15 (repeat) | "One wrapping station" | still (motion last frame) |

**Never had a Story yet (0).** Next oldest: the 2026-11-26 round onward.

## Daily round 2026-12-16 (repeats, oldest Story first: the 2026-11-26 round)

5 Stories: 3 Picks + 2 Clarity (Clarity rows in `../vonguul-clarity/INSTAGRAM-STORIES.md`). Scheduled 1:00 PM run (Wednesday). Picks stills rendered
`--bg none`. Share to set to `offbahr` only (offbar1 unchecked at (410,168) each time, checked on a zoom; combobox text read as `offbahr` before
upload and before Share). Same coordinates as 12-15 (More stickers (393,347), Link sticker (628,214), link field (627,358), sticker text (610,429),
Apply (727,468), editor Apply (1198,606), Share (1243,545)); Edit clicked by `find` ref. Link values confirmed by reading the inputs, sticker checked
on the preview before Share. Each moved to the Planner ("being published"). instagram.com/stories/offbahr/ shows 5 segments, all today's (indoor
growing first, runes last; both opened and checked, organizing gifts checked mid-row).

| Article | Posted | Link sticker text | Format |
|---|---|---|---|
| indoor-growing-systems-guide.md | posted 2026-12-16 (repeat, oldest Story) | "Check the refill pods" | still (motion last frame) |
| iphone-15-pro-max-cases.md | posted 2026-12-16 (repeat) | "Pick a coated clear case" | still (motion last frame) |
| gift-ideas-for-people-who-love-organizing.md | posted 2026-12-16 (repeat) | "For the one who labels" | still (motion last frame) |

**Never had a Story yet (0).** Next oldest: the 2026-11-27 round (winter gear, junk drawer, laundry room) onward.

## Daily round 2026-12-17 (repeats, oldest Story first: the 2026-11-27 round; Thursday Movement Story)

5 Stories: 3 Picks + 2 Clarity (Clarity rows in `../vonguul-clarity/INSTAGRAM-STORIES.md`), plus the Movement Story (theme 4, logged in
`MOVEMENT-POSTS.md`, link sticker `https://vonguul.com` "Visit vonguul.com"). Scheduled 1:00 PM run. Picks stills rendered `--bg none`. Share to set to
`offbahr` only (offbar1 unchecked at (410,168) each time, checked on a zoom; combobox text read as `offbahr` before upload and before Share). A "Content
creation tools" tip popup showed once and was closed. Same coordinates as 12-16 (More stickers (393,347), Link sticker (628,214), link field (627,358),
sticker text (610,429), Apply (727,468), editor Apply (1198,606), Share (1243,545)); Add photo/video, file input and Edit by `find` ref. Link values
confirmed by reading the inputs, sticker checked on the preview before Share. Each moved to the Planner. instagram.com/stories/offbahr/ shows 6 segments,
all today's (Movement first, aura last; Movement, junk drawer and aura opened and checked).

| Article | Posted | Link sticker text | Format |
|---|---|---|---|
| winter-gear-storage-ideas.md | posted 2026-12-17 (repeat, oldest Story) | "Dry boots from inside" | still (motion last frame) |
| junk-drawer-organization-ideas.md | posted 2026-12-17 (repeat) | "Slots for long items" | still (motion last frame) |
| laundry-room-organization-ideas.md | posted 2026-12-17 (repeat) | "Sort as you go" | still (motion last frame) |

**Never had a Story yet (0).** Next oldest: the 2026-11-28 round onward.

## Daily round 2026-12-18 (repeats, oldest Story first: the 2026-11-28 round)

5 Stories: 3 Picks + 2 Clarity (Clarity rows in `../vonguul-clarity/INSTAGRAM-STORIES.md`). Scheduled 1:00 PM run (Friday). Picks stills rendered
`--bg none`. Share to set to `offbahr` only (offbar1 unchecked at (410,168) each time, checked on a zoom; combobox text read as `offbahr` before
upload and before Share). Same coordinates as 12-17 (More stickers (393,347), Link sticker (628,214), link field (627,358), sticker text (610,429),
Apply (727,468), editor Apply (1198,606), Share (1243,545)); Add photo/video, file input and Edit by `find` ref. Link values confirmed by reading the
inputs, sticker checked on the preview before Share. Each moved to the Planner ("being published"). instagram.com/stories/offbahr/ shows 5 segments,
all today's (pet supplies first, I Ching last; pet supplies, candle magic and I Ching opened and checked).

| Article | Posted | Link sticker text | Format |
|---|---|---|---|
| pet-supplies-organization-ideas.md | posted 2026-12-18 (repeat, oldest Story) | "Carry one walk kit" | still (motion last frame) |
| digital-privacy-security-essentials.md | posted 2026-12-18 (repeat) | "Stop phishing at the key" | still (motion last frame) |
| food-storage-container-organization-ideas.md | posted 2026-12-18 (repeat) | "Use the air above stacks" | still (motion last frame) |

**Never had a Story yet (0).** Next oldest: the 2026-11-29 round (garage, home gym, home office) onward.

## Daily round 2026-12-19 (Saturday: Movement Story + repeats, oldest Story first: the 2026-11-29 round)

6 Stories: the Movement Story (theme 5, logged in `MOVEMENT-POSTS.md`) + 3 Picks + 2 Clarity (Clarity rows in
`../vonguul-clarity/INSTAGRAM-STORIES.md`). Scheduled 1:00 PM run. Picks stills rendered `--bg none`. Share to set to `offbahr` only (offbar1
unchecked at (410,168) each time, checked on a zoom; combobox text read as `offbahr` before upload and before Share). Same coordinates as 12-18;
after choosing the Link sticker, the "Add link sticker" form only opened after clicking the sticker on the preview (1048,402). Link values confirmed
by reading the inputs, sticker checked on the preview before Share. Each moved to the Planner ("being published"). instagram.com/stories/offbahr/
shows 6 segments, all today's (Movement first, home office last; Movement, sacred geometry, astrology and home office opened and checked).

| Article | Posted | Link sticker text | Format |
|---|---|---|---|
| garage-organization-ideas.md | posted 2026-12-19 (repeat, oldest Story) | "Store it overhead" | still (motion last frame) |
| home-gym-organization-ideas.md | posted 2026-12-19 (repeat) | "Tiles that stack away" | still (motion last frame) |
| home-office-organization-ideas.md | posted 2026-12-19 (repeat) | "Label it so it lasts" | still (motion last frame) |

**Never had a Story yet (0).** Next oldest: the 2026-11-30 round onward.

## Daily round 2026-12-20 (Sunday: repeats, oldest Story first: the 2026-11-30 round)

5 Stories: 3 Picks + 2 Clarity (Clarity rows in `../vonguul-clarity/INSTAGRAM-STORIES.md`). Scheduled 1:00 PM run. Picks stills rendered `--bg none`.
Share to set to `offbahr` only (offbar1 unchecked at (410,168) each time, checked on a zoom; combobox text read as `offbahr` before upload and before
Share). Same coordinates as 12-18 (More stickers (393,347), Link sticker (628,214), link field (627,358), sticker text (610,429), Apply (727,468),
editor Apply (1198,606), Share (1243,545)); Add photo/video, file input and Edit by `find` ref. The link form opened directly after choosing the Link
sticker today. Link values confirmed by reading the inputs, sticker checked on the preview before Share. Each moved to the Planner ("being published").
instagram.com/stories/offbahr/ shows all 5 of today's after the Alignment Zone routine's earlier Stories (manifestation first, linen closet last; all 5
opened and checked).

| Article | Posted | Link sticker text | Format |
|---|---|---|---|
| jewelry-organization-ideas.md | posted 2026-12-20 (repeat, oldest Story) | "Hang every chain free" | still (motion last frame) |
| kids-toy-room-organization-ideas.md | posted 2026-12-20 (repeat) | "Art supplies on wheels" | still (motion last frame) |
| linen-closet-organization-ideas.md | posted 2026-12-20 (repeat) | "Light up the top shelf" | still (motion last frame) |

**Never had a Story yet (0).** Next oldest: makeup vanity (2026-12-01), then the 2026-12-01/02 rounds onward.

## Daily round 2026-12-21 (Monday: repeats, oldest Story first: the 2026-12-01 round)

5 Stories: 3 Picks + 2 Clarity (Clarity rows in `../vonguul-clarity/INSTAGRAM-STORIES.md`). Scheduled 1:00 PM run. Picks stills rendered `--bg none`.
Share to set to `offbahr` only (offbar1 unchecked at (410,168) each time, checked on a zoom; combobox text read as `offbahr` before upload and before
Share). Same coordinates as 12-20 (Edit by `find` ref, More stickers (393,347), Link sticker (628,214), link field (627,358), sticker text (610,429),
Apply (727,468), editor Apply (1198,606), Share (1243,545)); Add photo/video at (601,336) when its ref went stale. Link values confirmed by reading the
inputs, sticker checked on the preview before Share. Each moved to the Planner ("being published"). instagram.com/stories/offbahr/ shows 10 segments:
yesterday's 5, then today's 5 in order (makeup, moon, nursery, Clarity gifts, refrigerator; all opened and checked).

| Article | Posted | Link sticker text | Format |
|---|---|---|---|
| makeup-vanity-organization-ideas.md | posted 2026-12-21 (repeat, oldest Story) | "Line up every lipstick" | still (motion last frame) |
| nursery-organization-ideas.md | posted 2026-12-21 (repeat) | "Lift toys off the floor" | still (motion last frame) |
| refrigerator-organization-ideas.md | posted 2026-12-21 (repeat) | "Give herbs a keeper" | still (motion last frame) |

**Never had a Story yet (0).** Next oldest: the 2026-12-02 round (sock drawer, under-bed, wine/bar cart) onward.

## Daily round 2026-12-22 (Tuesday: Movement Story + repeats, oldest Story first: the 2026-12-02 round)

6 Stories: the Movement Story (theme 6, logged in `MOVEMENT-POSTS.md`) + 3 Picks + 2 Clarity (Clarity rows in
`../vonguul-clarity/INSTAGRAM-STORIES.md`). Scheduled 1:00 PM run. Picks stills rendered `--bg none`. Share to set to `offbahr` only (offbar1
unchecked at (410,168) each time, checked on a zoom; combobox text read as `offbahr` before upload and before Share). The composer loads under a pale
overlay: one click on empty space (1100,600) clears it, then the Share to dropdown opens on the first click. Coordinates: Add photo/video (601,336),
Edit (715,215), More stickers (393,347), Link sticker (628,214), link field (627,359), sticker text (610,429), Apply (727,468), editor Apply (1198,606),
Share (1243,532); the file input was `ref_123` on every load. Link values confirmed by reading the inputs, sticker checked on the preview before Share.
Each moved to the Planner. instagram.com/stories/offbahr/ shows 7 segments: one Support Vonguul Story from the evening before (not from this routine),
then today's 6 (Movement, sock drawer, pendulum, under-bed, Kabbalah, bar cart; all opened and checked).

| Article | Posted | Link sticker text | Format |
|---|---|---|---|
| sock-drawer-organization-ideas.md | posted 2026-12-22 (repeat, oldest Story) | "Split it into sections" | still (motion last frame) |
| under-bed-storage-organization-ideas.md | posted 2026-12-22 (repeat) | "Roll it, don't drag it" | still (motion last frame) |
| wine-bar-cart-organization-ideas.md | posted 2026-12-22 (repeat) | "See every label" | still (motion last frame) |

**Never had a Story yet (0).** Next oldest: the 2026-12-03 round (home espresso, pots and pans, kitchen knives) onward.

## Daily round 2026-12-23 (Wednesday: repeats, oldest Story first: the 2026-12-03 round)

5 Stories: 3 Picks + 2 Clarity (Clarity rows in `../vonguul-clarity/INSTAGRAM-STORIES.md`). Scheduled 1:00 PM run. Picks stills rendered `--bg none`.
Share to set to `offbahr` only (offbar1 unchecked at (410,168) each time; combobox text read as `offbahr` before upload and before Share). Same
coordinates as 12-22, Share at (1243,531), file input `ref_123` on every load. Link values confirmed by reading the inputs, sticker checked on the
preview before Share. Each moved to the Planner. instagram.com/stories/offbahr/ shows 5 segments, all today's (all 5 opened and checked).

| Article | Posted | Link sticker text | Format |
|---|---|---|---|
| home-espresso-machine-and-gear-guide.md | posted 2026-12-23 (repeat, oldest Story) | "Weigh dose and shot" | still (motion last frame) |
| pots-and-pans-organization-and-cookware-guide.md | posted 2026-12-23 (repeat) | "Pad it if you stack" | still (motion last frame) |
| kitchen-knives-and-knife-storage-guide.md | posted 2026-12-23 (repeat) | "Hand wash your knives" | still (motion last frame) |

**Never had a Story yet (0).** Next oldest: the 2026-12-04 round (holiday travel packing, humidifiers, holiday hosting) onward.

## Daily round 2026-12-24 (Thursday: Movement Story + repeats, oldest Story first: the 2026-12-04 round)

6 Stories: the Movement Story (theme 7, logged in `MOVEMENT-POSTS.md`) + 3 Picks + 2 Clarity (Clarity rows in
`../vonguul-clarity/INSTAGRAM-STORIES.md`). Scheduled 1:00 PM run. Picks stills rendered `--bg none`. Share to set to `offbahr` only (offbar1 unchecked
at (410,168) each time; combobox text read as `offbahr` before upload and before Share). Same coordinates as 12-23 (Share (1243,531), file input
`ref_123`). Two `file_upload` calls lost their connection and had not landed. After the first, the sticker text was typed onto the page and opened
Facebook's keyboard-shortcuts dialog; nothing was shared, the page was reloaded and that Story redone. Take a screenshot after every upload, before
typing. Link values confirmed by reading the inputs, sticker checked on the preview before Share. instagram.com/stories/offbahr/ shows today's 6 once
yesterday's expired (Movement, humidifiers, astral projection, travel, numerology, hosting; all opened and checked).

| Article | Posted | Link sticker text | Format |
|---|---|---|---|
| humidifiers-by-room-size.md | posted 2026-12-24 (repeat, oldest Story) | "Stop the white dust" | still (motion last frame) |
| holiday-travel-packing-luggage-guide.md | posted 2026-12-24 (repeat) | "Compare the 4 carry-ons" | still (motion last frame) |
| holiday-hosting-seating-serving-storage.md | posted 2026-12-24 (repeat) | "Seat six to eight" | still (motion last frame) |

**Never had a Story yet (0).** Next oldest: the 2026-12-05 round (guest room, Thanksgiving (out of season), holiday baking) onward.

## Daily round 2026-12-25 (reduced quota: 1 Story, same article as the Threads post)

Scheduled 1:00 PM run. Still rendered `--bg none`. Share to set to `offbahr` only (combobox text read before upload and before Share). Same coordinates as
12-24; the upload landed first time. Link value confirmed by reading the input. Opened and checked on instagram.com/stories/offbahr/.

| Article | Posted | Link sticker text | Format |
|---|---|---|---|
| home-gym-equipment-for-small-spaces.md | posted 2026-12-25 (repeat) | "Pin, dial or screw-on?" | still (motion last frame) |

**Never had a Story yet (0).** Stories now follow the day's Threads article.

## Daily round 2026-12-28 (reduced quota: 1 Story)

Scheduled 1:00 PM run. The Threads post came from `IDEAS-POSTS.md`, so the Story is a Picks article (Clarity had yesterday's): spice rack, the first in the
Threads order without a Story in the last two weeks apart from seasonal ones. Still rendered `--bg none`. Share to set to `offbahr` only (combobox text read
before upload and before Share). After clicking "Link" at (628,213) the link panel did not open by itself; the next click added an emoji sticker, which was
removed before sharing. Clicking the "Link" sticker on the preview (1048,402) opens the panel: take a screenshot before clicking into its fields. Link and
sticker values confirmed by reading the inputs. Opened and checked on instagram.com/stories/offbahr/ (the only live segment).

| Article | Posted | Link sticker text | Format |
|---|---|---|---|
| spice-rack-organization-ideas.md | posted 2026-12-28 (repeat) | "Stop the sliding jars" | still (motion last frame) |

**Never had a Story yet (0).**

# Vonguul Picks — TikTok Tracker

Account: **@offbahrvonguul** on TikTok (the existing "Vonguul Movement" personal-brand
account: bio "Anomaly by birth, Vonguulian by choice... Support the Movement", link
`vonguul.com`, ~1382 followers before this batch). Same account is shared with
Vonguul Clarity, matching the precedent already set for Instagram/Threads/X.

## Format: Photo Mode, not video

TikTok's "Photos" upload tab (`tiktokstudio/upload?tab=photo`) accepts a static
image post instead of video — same 1200x750 canvas cards already built for the
Instagram feed pipeline (see `INSTAGRAM-POSTS.md` for the render process),
uploaded as-is via TikTok's own file input. No video/audio production needed.

Each post has a **Title** (max 90 chars, short and punchy — this is TikTok's
own "catchy title" field, separate from the caption) and a **Description**
(the caption, max 4000 chars) with inline hashtags. Posting mode: "Now" /
"Everyone" visibility.

**Link-in-bio only** — same constraint as Instagram, TikTok captions can't
carry a working link. Bio points to `vonguul.com`.

**Gotcha (2026-09-22): TikTok's own content moderation holds every first-time
post as "Content under review" with visibility silently downgraded to "Only
me", even though "Everyone" was selected at posting.** Not an error on the
posting side — every post in this batch cleared review and flipped to
"Everyone" within a few minutes on its own. No action needed; just don't be
alarmed if a freshly-posted TikTok photo shows "Only me" immediately after
posting.

**Gotcha (2026-09-22): title/description fields sometimes don't take the
first `type()` call right after a photo finishes uploading** (silently stays
at 0/90, 0/4000, as if nothing landed) — happened intermittently, roughly
every other post. Fix: re-run `find` for the field and retry the click+type;
the second attempt always worked. Always screenshot after typing to confirm
the field actually shows the new character count before moving to the next
field or clicking Post.

## Status

| Article | Title | Posted |
|---|---|---|
| baking-supplies-bakeware-organization-ideas.md | "The Baking Cabinet Organizer Nobody Tells You to Buy" | posted 2026-09-22 |
| car-trunk-organization-ideas.md (2nd post, tire inflator angle) | "A Tire Inflator That Lives in Your Trunk for Emergencies" | posted 2026-09-22 |
| spice-rack-organization-ideas.md (2nd post, uniform jars angle) | "Why Matching Spice Jars Actually Save You Time" | posted 2026-09-22 |
| winter-gear-storage-ideas.md | "Wet boots by the door are still wet in the morning. Fix that." (sound: "Floating Dreams (Lofi)") | posted 2026-10-05, confirmed "Everyone" |

First 3 TikTok Photo Mode posts for Picks. 34 articles remain uncovered on
this platform (same backlog size as Threads' first-batch note, since TikTok
started at zero same as Threads did).

## How to apply for new articles

1. Reuse an existing rendered `ig-card-*.png` from the scratchpad if one
   already exists for the article (same visual works for both platforms);
   otherwise render a new one via `canvas-card.html` following the
   `INSTAGRAM-POSTS.md` process.
2. Navigate to `tiktokstudio/upload?tab=photo`, upload via the file input.
3. Fill Title (punchy, <90 chars) and Description (caption + 4-5 hashtags).
   Verify both landed via screenshot before proceeding (see gotcha above).
4. Leave "Now" / "Everyone" selected, click Post.
5. Expect "Content under review" / "Only me" immediately after — this
   self-resolves, don't attempt to fix it.
6. Update this table, commit/push.

## Repost round 2026-10-16 (articles already on Instagram, first time on TikTok)

User asked for "as many reposts as you can with the remaining limit available". Every article
already posted to Instagram but never to TikTok got a new vertical card (1080x1350, 3 products,
rendered with PIL; Picks charcoal/amber, Clarity indigo/gold) and a Photo Mode post. Sounds:
Picks "Lofi Chill" (Alberto Lofi), Clarity "Ambient-style emotional piano" (MoppySound).
Captions end "Full guide on the Vonguul Picks site, link in bio." plus 5 hashtags.
No prices anywhere.

**Limit hit:** after 60 posts in about an hour across both sites, TikTok returned
"Too many uploading attempts. Try again later." That is the TikTok upload cap for the day.
All 60 showed visibility "Everyone" in TikTok Studio at the end of the round.

**Gotchas:** the "Schedule" option asks to "Allow your video to be saved for scheduled posting"
(a consent prompt) so it was not used. Clicking Post then navigating in the same browser batch
sometimes drops the batch; split post and next-upload into separate batches. The viewport
height changed mid-run, which moved the Post button (779px tall: y=740; 737px: y=698).

| Article | Title | Status |
|---|---|---|
| indoor-growing-systems-guide.md | "Want to grow food indoors? Start with how much you actually want to grow" | posted 2026-10-16 |
| iphone-15-pro-max-cases.md | "iPhone 15 Pro Max cases, sorted by how you actually use your phone" | posted 2026-10-16 |
| gift-ideas-for-people-who-love-organizing.md | "Gifts for the person who loves an organized home" | posted 2026-10-16 |
| holiday-seasonal-decor-storage-ideas.md | "Stop storing ornaments in a garbage bag" | posted 2026-10-16 |
| small-pantry-organization-ideas.md | "12 small pantry ideas that fit a tiny kitchen" | posted 2026-10-16 |
| small-bedroom-closet-organization-ideas.md | "Small closet? You don't need a renovation" | posted 2026-10-16 |
| small-bathroom-storage-ideas.md | "Small bathroom storage with zero drilling into tile" | posted 2026-10-16 |
| kitchen-counter-organization-ideas.md | "Get your kitchen counter back" | posted 2026-10-16 |
| entryway-organization-ideas.md | "The chaos right inside your front door, fixed" | posted 2026-10-16 |
| garage-organization-ideas.md | "Your garage has walls and a ceiling. Use them." | posted 2026-10-16 |
| home-office-organization-ideas.md | "7 fixes for a desk that actually works" | posted 2026-10-16 |
| laundry-room-organization-ideas.md | "Cut the weekly laundry time down" | posted 2026-10-16 |
| kids-toy-room-organization-ideas.md | "Toy storage a kid can actually use on their own" | posted 2026-10-16 |
| linen-closet-organization-ideas.md | "Sheets, towels and the off-season pile" | posted 2026-10-16 |
| under-sink-organization-ideas.md | "Under-sink organizers that fit around the pipes" | posted 2026-10-16 |
| craft-room-organization-ideas.md | "Craft supplies that actually have a home" | posted 2026-10-16 |
| dorm-room-organization-ideas.md | "Dorm organization for a room you move out of every year" | posted 2026-10-16 |
| nursery-organization-ideas.md | "Nursery storage for clothes they outgrow every few months" | posted 2026-10-16 |
| home-gym-organization-ideas.md | "A home gym that doubles as a living room" | posted 2026-10-16 |
| jewelry-organization-ideas.md | "When all your jewelry is in one tangled bowl" | posted 2026-10-16 |
| food-storage-container-organization-ideas.md | "The container cabinet everyone dreads opening" | posted 2026-10-16 |
| cleaning-supplies-closet-organization-ideas.md | "The cleaning closet that's just a pile" | posted 2026-10-16 |
| under-bed-storage-organization-ideas.md | "The space under your bed is wasted storage" | posted 2026-10-16 |
| sock-drawer-organization-ideas.md | "The drawer that's just a pile" | posted 2026-10-16 |
| cord-cable-management-ideas.md | "Cable management that actually stays neat" | posted 2026-10-16 |
| junk-drawer-organization-ideas.md | "A junk drawer fix that doesn't just move the mess" | posted 2026-10-16 |
| wine-bar-cart-organization-ideas.md | "Your bar cart is wasting its top shelf" | posted 2026-10-16 |
| shoe-storage-organization-ideas.md | "Shoe storage when there's no entryway bench" | posted 2026-10-16 |
| coffee-bar-station-organization-ideas.md | "A coffee station sized for a counter, not a cafe" | posted 2026-10-16 |
| freezer-organization-ideas.md | "Your freezer is a deep, cold junk drawer" | posted 2026-10-16 |
| board-game-puzzle-storage-ideas.md | "Storage for a shelf full of board games" | posted 2026-10-16 |
| recycling-trash-bin-organization-ideas.md | "A kitchen that actually sorts its trash" | posted 2026-10-16 |
| water-bottle-tumbler-organization-ideas.md | "The water bottle cabinet that won't close" | posted 2026-10-16 |
| bookshelf-home-library-organization-ideas.md | "Organizing a book collection that keeps growing" | posted 2026-10-16 |
| refrigerator-organization-ideas.md | "The fridge shelf that's always a mess" | posted 2026-10-16 |
| makeup-vanity-organization-ideas.md | "The vanity counter that's always cluttered" | posted 2026-10-16 |
| pet-supplies-organization-ideas.md | "Pet gear taking over the house?" | posted 2026-10-16 |
| digital-privacy-security-essentials.md | "Privacy tools that actually protect you" | posted 2026-10-16 |

## Daily round 2026-10-18 (new high-ticket guides, first time on TikTok)

Vertical 1080x1350 cards from `tools/social/render_card.py`, sound "Lofi Chill" (Alberto Lofi).
All showed "Everyone" in TikTok Studio's content list after the round.

| Article | Title | Status |
|---|---|---|
| home-espresso-machine-and-gear-guide.md | "The grinder matters as much as the espresso machine" | posted 2026-10-18 |
| robot-vacuum-buying-guide.md | "Pick a robot vacuum by your floors, not the hype" | posted 2026-10-18 |
| home-office-upgrade-chair-desk-guide.md | "Home office upgrades: chair first, then the rest" | posted 2026-10-18 |

Every Picks article now has at least one TikTok.

## Daily round 2026-10-20 (repeats, oldest TikTok first)

Vertical cards from `tools/social/render_card.py`, sound "Lofi Chill" (Alberto Lofi), Now / Everyone.
Both listed once in TikTok Studio's content list as "Everyone". The baking post replaced a stale
unsaved photo draft left in Studio from an earlier session (an old baking card with no caption).
Clarity's 3 posts from this round are in `../vonguul-clarity/TIKTOK-POSTS.md`.

| Article | Title | Status |
|---|---|---|
| baking-supplies-bakeware-organization-ideas.md | "Baking pans should stand, not stack" | posted 2026-10-20 |
| car-trunk-organization-ideas.md | "Your trunk holds three different kinds of stuff" | posted 2026-10-20 |

## Daily round 2026-10-21 (new 2026-10-20 guides, first time on TikTok)

Vertical cards from `tools/social/render_card.py`, sound "Lofi Chill" (Alberto Lofi), Now / Everyone.
All listed once in TikTok Studio's content list (holiday hosting still "Content under review" at
check time, which clears by itself). Clarity's 2 posts from this round are in
`../vonguul-clarity/TIKTOK-POSTS.md`.

| Article | Title | Status |
|---|---|---|
| air-purifiers-by-room-size.md | "Air purifier boxes overstate room size. Divide by 5." | posted 2026-10-21 |
| humidifiers-by-room-size.md | "Measure your humidity before you buy a humidifier" | posted 2026-10-21 |
| holiday-hosting-seating-serving-storage.md | "Holiday hosting gear that folds away for the other 11 months" | posted 2026-10-21 |

## Daily round 2026-10-22 (first time on TikTok)

Vertical cards from `tools/social/render_card.py`, sound "Lofi Chill" (Alberto Lofi), Now / Everyone.
All listed once in TikTok Studio's content list (space heaters still "Content under review" at check
time). Clarity's 2 posts from this round are in `../vonguul-clarity/TIKTOK-POSTS.md`.

| Article | Title | Status |
|---|---|---|
| guest-room-ready-for-holiday-visitors.md | "Guest room ready in an afternoon, and it all packs away after" | posted 2026-10-22 |
| holiday-baking-setup-mixer-tools-storage.md | "Your stand mixer gets used more when it's easy to reach" | posted 2026-10-22 |
| space-heaters-heated-throws-warm-one-room.md | "Warm the room you're in, not the whole house" | posted 2026-10-22 |

Still never on TikTok (as of 2026-10-22): artificial-christmas-trees-and-tree-storage, home-gym-equipment-for-small-spaces (both posted 2026-10-23, below).

## Daily round 2026-10-23 (2 first-time + 1 repeat, oldest TikTok first)

Vertical cards from `tools/social/render_card.py`, sound "Lofi Chill" (Alberto Lofi), Now / Everyone.
All listed once in TikTok Studio's content list (spice rack still "Content under review" at check
time). Clarity's 2 posts from this round are in `../vonguul-clarity/TIKTOK-POSTS.md`.

| Article | Title | Status |
|---|---|---|
| artificial-christmas-trees-and-tree-storage.md | "Measure your ceiling before you buy a Christmas tree" | posted 2026-10-23 (first TikTok) |
| home-gym-equipment-for-small-spaces.md | "One pair of adjustable dumbbells replaces a whole rack" | posted 2026-10-23 (first TikTok) |
| spice-rack-organization-ideas.md | "Label your spice jars before you buy another rack" | posted 2026-10-23 |

Every Picks article now has at least one TikTok. Next repeats, oldest first: the 2026-10-16 repost round.

## Daily round 2026-10-24 (new 2026-10-23 guides, first time on TikTok)

Run by hand after the scheduled run stalled; the session hit a usage limit partway through, so the
round finished after midnight (knives and travel are dated 2026-10-25 and count toward that day's
TikTok quota). Vertical cards from `tools/social/render_card.py`, sound "Lofi Chill" (Alberto
Lofi), Now / Everyone. All listed once in TikTok Studio's content list (travel still "Content under
review" at check time). Clarity's 2 posts are in `../vonguul-clarity/TIKTOK-POSTS.md`.

| Article | Title | Status |
|---|---|---|
| pots-and-pans-organization-and-cookware-guide.md | "Stop stacking your pans. Store them on edge." | posted 2026-10-24 |
| kitchen-knives-and-knife-storage-guide.md | "Honing isn't sharpening. Here's the difference." | posted 2026-10-25 |
| holiday-travel-packing-luggage-guide.md | "Pack for the holidays in one carry-on" | posted 2026-10-25 |

Every Picks article has at least one TikTok.

## Daily round 2026-10-25 (repeat, oldest TikTok first)

The 2026-10-24 round already put 3 TikToks on 10/25 (knives, travel, Enneagram), so this run posted the
remaining 2 (one Picks, one Clarity). Vertical card from `tools/social/render_card.py`, sound "Lofi
Chill" (Alberto Lofi), Now / Everyone. Listed once in TikTok Studio's content list ("Content under
review" at check time). Clarity's post is in `../vonguul-clarity/TIKTOK-POSTS.md`.

| Article | Title | Status |
|---|---|---|
| winter-gear-storage-ideas.md | "One pocket per person ends the lost-glove hunt" | posted 2026-10-25 |

Next repeats, oldest first: the 2026-10-16 repost round.

## Daily round 2026-10-26 (new 2026-10-26 guides, first time on TikTok)

9-second motion videos from `tools/social/render_motion.py`, no sound added, Now / Everyone. Thanksgiving
and air fryers were rendered with `--bg auto` but the renderer printed `background: none` (no scene
matched), so all three are `motion-plain` and carry no AI label. All listed once in TikTok Studio's
content list (air fryers still "Content under review" at check time). Clarity's 2 posts are in
`../vonguul-clarity/TIKTOK-POSTS.md`.

| Article | Title (first line) | Status | Format |
|---|---|---|---|
| thanksgiving-turkey-tools-roaster-thermometer.md | "Is the turkey done? The clock can't tell you." | posted 2026-10-26 (first TikTok) | motion-plain |
| winter-car-driveway-snow-tools.md | "Skip scraping the windshield this winter." | posted 2026-10-26 (first TikTok) | motion-plain |
| air-fryers-by-household-size.md | "What size air fryer do you actually need?" | posted 2026-10-26 (first TikTok) | motion-plain |

Every Picks article has at least one TikTok. Next repeats, oldest first: the 2026-10-16 repost round.

## Daily round 2026-10-28 (repeats, oldest TikTok first: the 2026-10-16 round)

9-second motion videos from `tools/social/render_motion.py`, no sound added, Now / Everyone. Picks A/B:
laundry `--bg auto` (background `entryway.jpg`), under-sink `--bg none`, craft room `--bg auto`
(background `home-office.jpg`). Both `motion-ai` posts had "AI-generated content" switched on (the first
toggle of the day shows a "Labeling AI-generated content" explainer; its "Turn on" applies the label to
that post). All listed once in TikTok Studio's content list (craft room and under-sink still "Content
under review" at check time). Clarity's 2 posts are in `../vonguul-clarity/TIKTOK-POSTS.md`.

| Article | Title (first line) | Status | Format |
|---|---|---|---|
| laundry-room-organization-ideas.md | "Sort laundry as it goes in, not on wash day." | posted 2026-10-28 | motion-ai (AI label on) |
| under-sink-organization-ideas.md | "Under-sink storage that works around the pipes." | posted 2026-10-28 | motion-plain |
| craft-room-organization-ideas.md | "Craft supplies that actually have a home." | posted 2026-10-28 | motion-ai (AI label on) |

## Daily round 2026-10-29 (repeats, oldest TikTok first: the 2026-10-16 round)

9-second motion videos from `tools/social/render_motion.py`, no sound added, Now / Everyone. Picks A/B:
home office `--bg auto` (background `home-office.jpg`, "AI-generated content" switched on), small bathroom
`--bg none`, kids' toy room `--bg auto` but the renderer printed `background: none` (no scene matched), so it
is `motion-plain` with no label. All listed once in TikTok Studio's content list (kids' toy room still
"Content under review" at check time). Clarity's 2 posts are in `../vonguul-clarity/TIKTOK-POSTS.md`.

| Article | Title (first line) | Status | Format |
|---|---|---|---|
| home-office-organization-ideas.md | "Get the cable tangle off the floor first." | posted 2026-10-29 | motion-ai (AI label on) |
| small-bathroom-storage-ideas.md | "Small bathroom storage, no drilling into tile." | posted 2026-10-29 | motion-plain |
| kids-toy-room-organization-ideas.md | "Toy storage a kid can clean up alone." | posted 2026-10-29 | motion-plain |

## Daily round 2026-10-30 (new guide, then repeats, oldest TikTok first: the 2026-10-16 round)

9-second motion videos from `tools/social/render_motion.py`, no sound added, Now / Everyone. Picks A/B: stocking
stuffers `--bg auto` but the renderer printed `background: none`, so it is `motion-plain` with no label; linen closet
`--bg auto` (background `closet.jpg`, "AI-generated content" switched on); nursery `--bg none`. All listed once in
TikTok Studio's content list (nursery still "Content under review" at check time). Clarity's 2 posts are in
`../vonguul-clarity/TIKTOK-POSTS.md`.

| Article | Title (first line) | Status | Format |
|---|---|---|---|
| stocking-stuffers-that-organize.md | "The best stocking stuffers fix one tiny annoyance." | posted 2026-10-30 (first TikTok) | motion-plain |
| linen-closet-organization-ideas.md | "Your linen closet needs boundaries, not more shelves." | posted 2026-10-30 | motion-ai (AI label on) |
| nursery-organization-ideas.md | "Baby clothes stop fitting every couple of months." | posted 2026-10-30 | motion-plain |

## Daily round 2026-11-01 (repeats, oldest TikTok first: the 2026-10-16 round)

9-second motion videos from `tools/social/render_motion.py`, no sound added, Now / Everyone. Picks A/B: dorm room
`--bg auto` (background `closet.jpg`, "AI-generated content" switched on), home gym `--bg none`, jewelry `--bg auto`
(background `closet.jpg`, "AI-generated content" switched on). All listed once in TikTok Studio's content list as
"Everyone". Clarity's 2 posts are in `../vonguul-clarity/TIKTOK-POSTS.md`. Studio showed "A video you were editing
wasn't saved" before the first upload; it was neither continued nor discarded, and Studio's Drafts tab showed 0 after the round.

| Article | Title (first line) | Status | Format |
|---|---|---|---|
| dorm-room-organization-ideas.md | "Dorm storage should disappear when it's empty." | posted 2026-11-01 | motion-ai (AI label on) |
| home-gym-organization-ideas.md | "Your workout corner should vanish after the workout." | posted 2026-11-01 | motion-plain |
| jewelry-organization-ideas.md | "Necklaces tangle because they're piled. Hang them." | posted 2026-11-01 | motion-ai (AI label on) |

## Daily round 2026-11-02 (repeats, oldest TikTok first: the 2026-10-16 round)

9-second motion videos from `tools/social/render_motion.py`, no sound added, Now / Everyone. Picks A/B: food storage
`--bg auto` (background `kitchen.jpg`, "AI-generated content" switched on), cleaning supplies `--bg none`, under-bed `--bg auto`
(background `closet.jpg`, "AI-generated content" switched on). All listed once in TikTok Studio's content list (under-bed still
"Content under review" at check time). Clarity's 2 posts are in `../vonguul-clarity/TIKTOK-POSTS.md`. The "A video you were
editing wasn't saved" notice was neither continued nor discarded; Drafts showed 0.

| Article | Title (first line) | Status | Format |
|---|---|---|---|
| food-storage-container-organization-ideas.md | "Lids avalanche because they stack. Stand them up." | posted 2026-11-02 | motion-ai (AI label on) |
| cleaning-supplies-closet-organization-ideas.md | "Your cleaning closet's real problem is tall tools." | posted 2026-11-02 | motion-plain |
| under-bed-storage-organization-ideas.md | "No room under the bed? Create the clearance." | posted 2026-11-02 | motion-ai (AI label on) |

## Daily round 2026-11-03 (repeats, oldest TikTok first: the 2026-10-16 round)

Rerun by the owner after the 10:00 run stopped on an unanswered Chrome approval prompt. 9-second motion videos from
`tools/social/render_motion.py`, no sound added, Now / Everyone. Picks A/B: sock drawer `--bg auto` (background `closet.jpg`,
"AI-generated content" switched on), cord cable `--bg none`, junk drawer `--bg auto` (background `home-office.jpg`, "AI-generated
content" switched on). All listed once in TikTok Studio's content list (the last ones still "Content under review" at check time).
No pop-ups after upload this time. Clarity's 2 posts are in `../vonguul-clarity/TIKTOK-POSTS.md`.

| Article | Title (first line) | Status | Format |
|---|---|---|---|
| sock-drawer-organization-ideas.md | "Your sock drawer needs walls, not more space." | posted 2026-11-03 | motion-ai (AI label on) |
| cord-cable-management-ideas.md | "Box the power strip before you touch a single cord." | posted 2026-11-03 | motion-plain |
| junk-drawer-organization-ideas.md | "Liner first, tray second. That's the junk drawer fix." | posted 2026-11-03 | motion-ai (AI label on) |

## Daily round 2026-11-04 (new guide, then repeats, oldest TikTok first: the 2026-10-16 round)

Rerun by the owner after the 10:00 run stopped on an unanswered Chrome approval prompt. 9-second motion videos from
`tools/social/render_motion.py`, no sound added, Now / Everyone. Picks A/B: coat closet `--bg none` (rendered first so its still
could serve the Story), wine bar cart `--bg auto` (background `kitchen.jpg`, "AI-generated content" switched on), shoe storage
`--bg auto` (background `closet.jpg`, "AI-generated content" switched on). All listed once in TikTok Studio's content list as "Everyone".
Studio showed "A video you were editing wasn't saved"; it was neither continued nor discarded, and Drafts showed 0 after the round.
Clarity's 2 posts are in `../vonguul-clarity/TIKTOK-POSTS.md`.

| Article | Title (first line) | Status | Format |
|---|---|---|---|
| coat-closet-organization-ideas.md | "Your coat closet ran out of structure, not space." | posted 2026-11-04 (first TikTok) | motion-plain |
| wine-bar-cart-organization-ideas.md | "Your bar cart needs four spots, not one crowded top shelf." | posted 2026-11-04 | motion-ai (AI label on) |
| shoe-storage-organization-ideas.md | "Tall boots need to stand, not stack." | posted 2026-11-04 | motion-ai (AI label on) |

## Daily round 2026-11-05 (repeats, oldest TikTok first: the 2026-10-16 round)

Scheduled 10:00 run. 9-second motion videos, no sound added, Now / Everyone. Picks A/B: refrigerator `--bg auto` (background
`kitchen.jpg`, "AI-generated content" on), freezer `--bg none`, coffee bar `--bg auto` (background `kitchen.jpg`, "AI-generated
content" on; switch state read from the page because screenshots timed out). The same videos went to Pinterest. All 5 of the day's
posts listed once in TikTok Studio's content list. Clarity's 2 posts are in `../vonguul-clarity/TIKTOK-POSTS.md`.
Still never repeated from the 2026-10-16 round: indoor growing, iPhone cases, gift ideas, holiday decor, small pantry, small closet,
kitchen counter, entryway, garage, board games, recycling, water bottle, bookshelf, makeup vanity, pet supplies, digital privacy.

| Article | Title (first line) | Status | Format |
|---|---|---|---|
| refrigerator-organization-ideas.md | "Herbs wilt in the crisper drawer. Give them a keeper." | posted 2026-11-05 | motion-ai (AI label on) |
| freezer-organization-ideas.md | "Freeze soup in one-cup portions, not one big block." | posted 2026-11-05 | motion-plain |
| coffee-bar-station-organization-ideas.md | "Coffee beans need an airtight canister, not a clipped bag." | posted 2026-11-05 | motion-ai (AI label on) |

## Daily round 2026-11-06 (repeats, oldest TikTok first: the 2026-10-16 round)

Scheduled 10:00 run. 9-second motion videos, no sound added, Now / Everyone. Picks A/B: makeup vanity `--bg auto` (background
`closet.jpg`, "AI-generated content" on), holiday decor `--bg none` (its still also served the Story), pet supplies `--bg auto`
(background `entryway.jpg`, "AI-generated content" on). Picked articles that were oldest on both TikTok and Pinterest, so the same
videos went to Pinterest. The first holiday-decor `file_upload` lost its connection and did not land; the retry did. All 5 of the
day's posts listed once in TikTok Studio's content list. Clarity's 2 posts are in `../vonguul-clarity/TIKTOK-POSTS.md`.
Still never repeated from the 2026-10-16 round: indoor growing, iPhone cases, gift ideas, small pantry, small closet, kitchen
counter, entryway, garage, board games, recycling, water bottle, bookshelf, digital privacy.

| Article | Title (first line) | Status | Format |
|---|---|---|---|
| makeup-vanity-organization-ideas.md | "Palettes stacked flat hide everything but the top one." | posted 2026-11-06 | motion-ai (AI label on) |
| holiday-seasonal-decor-storage-ideas.md | "Ornaments chip in storage, not on the tree." | posted 2026-11-06 | motion-plain |
| pet-supplies-organization-ideas.md | "Treats, bags and clicker in one pouch, not three pockets." | posted 2026-11-06 | motion-ai (AI label on) |

## Daily round 2026-11-07 (repeats, oldest TikTok first: the 2026-10-16 round)

Scheduled 10:00 run. 9-second motion videos, no sound added, Now / Everyone. Picks A/B: board games `--bg auto` (background
`home-office.jpg`, "AI-generated content" switched on), iPhone cases `--bg none`, gift ideas `--bg none` (both stills also served
the day's Stories). The board games video also went to Pinterest. No pop-ups after upload; Post button at (362,702) once the form
was scrolled to it. All 5 of the day's posts listed once in TikTok Studio's content list (Drafts 0). Clarity's 2 posts are in
`../vonguul-clarity/TIKTOK-POSTS.md`.
Still never repeated from the 2026-10-16 round: indoor growing, small pantry, small closet, kitchen counter, entryway, garage,
recycling, water bottle, bookshelf, digital privacy.

| Article | Title (first line) | Status | Format |
|---|---|---|---|
| board-game-puzzle-storage-ideas.md | "A puzzle in progress shouldn't hold your table hostage." | posted 2026-11-07 | motion-ai (AI label on) |
| iphone-15-pro-max-cases.md | "Use MagSafe? Make sure your case has magnets." | posted 2026-11-07 | motion-plain |
| gift-ideas-for-people-who-love-organizing.md | "Gifts that get used in January, not stored in a closet." | posted 2026-11-07 | motion-plain |

## Daily round 2026-11-08 (repeats, oldest TikTok first: the 2026-10-16 round)

Scheduled 10:00 run, last day of the AI-background A/B test. 9-second motion videos, no sound added, Now / Everyone. Picks A/B:
recycling `--bg auto` (background `entryway.jpg`, "AI-generated content" switched on), water bottle `--bg none`, bookshelf `--bg auto`
(background `home-office.jpg`, "AI-generated content" switched on). Picked articles that were oldest on both TikTok and Pinterest
(pin batches 34-36), so the same videos went to Pinterest. No pop-ups after upload. All 5 of the day's posts listed once in TikTok
Studio's content list (Drafts 0; bookshelf still "Content under review" at check time). Clarity's 2 posts are in
`../vonguul-clarity/TIKTOK-POSTS.md`.
Still never repeated from the 2026-10-16 round: indoor growing, small pantry, small closet, kitchen counter, entryway, garage,
digital privacy.

| Article | Title (first line) | Status | Format |
|---|---|---|---|
| recycling-trash-bin-organization-ideas.md | "No counter for a compost bin? Hang it on a cabinet door." | posted 2026-11-08 | motion-ai (AI label on) |
| water-bottle-tumbler-organization-ideas.md | "Damp bottles make the cabinet smell. Dry them upside down." | posted 2026-11-08 | motion-plain |
| bookshelf-home-library-organization-ideas.md | "Anchor a tall bookshelf before you load it." | posted 2026-11-08 | motion-ai (AI label on) |

## Daily round 2026-11-09 (repeats, oldest TikTok first: the 2026-10-16 round)

Scheduled 10:00 run, first day after the AI-background A/B test ended. No rule for Picks after the test was written down, so
all Picks videos were rendered `--bg none` (motion-plain, no AI label) until the owner decides; "AI-generated content" checked
off under "Show more" on each. 9-second motion videos, no sound added, Now / Everyone. No pop-ups after upload. Same videos went to
Pinterest (digital privacy, indoor growing) and their stills to Stories (digital privacy, garage). All 5 of the day's posts listed
once in TikTok Studio's content list (Posts 354 -> 359, Drafts 0). Clarity's 2 posts are in `../vonguul-clarity/TIKTOK-POSTS.md`.
Still never repeated from the 2026-10-16 round: small pantry, small closet, kitchen counter, entryway.

| Article | Title (first line) | Status | Format |
|---|---|---|---|
| digital-privacy-security-essentials.md | "Airplane mode is a setting, not a hardware guarantee." | posted 2026-11-09 | motion-plain |
| indoor-growing-systems-guide.md | "A plain grow light needs a timer, not your memory." | posted 2026-11-09 | motion-plain |
| garage-organization-ideas.md | "Your garage floor is the one space you actually need." | posted 2026-11-09 | motion-plain |

## Daily round 2026-11-10 (repeats, oldest TikTok first: the 2026-10-16 round)

Scheduled 10:00 run. Picks videos still rendered `--bg none` (motion-plain, no AI label) while the owner's decision on the ended
A/B test is pending; "AI-generated content" checked off under "Show more" on each. 9-second motion videos, no sound added,
Now / Everyone. No pop-ups after upload. The first small-pantry `file_upload` lost its connection and did not land; the retry did.
All 5 of the day's posts listed once in TikTok Studio's content list (Posts 359 -> 364, Drafts 0). Clarity's 2 posts are in
`../vonguul-clarity/TIKTOK-POSTS.md`. Today's Picks pins (winter gear, espresso, robot vacuum) used separate renders, since their
TikToks are newer. Still never repeated from the 2026-10-16 round: entryway.

| Article | Title (first line) | Status | Format |
|---|---|---|---|
| small-pantry-organization-ideas.md | "Every small pantry has a dead corner. A turntable brings it back." | posted 2026-11-10 | motion-plain |
| small-bedroom-closet-organization-ideas.md | "Slim hangers first, bins second. That's the small closet order." | posted 2026-11-10 | motion-plain |
| kitchen-counter-organization-ideas.md | "The best dish rack for a small counter isn't on the counter." | posted 2026-11-10 | motion-plain |

## Daily round 2026-11-11 (repeats, oldest TikTok first: last of the 2026-10-16 round, then 2026-10-18)

Scheduled 10:00 run. 5 posts: 2 Picks + 3 Clarity (Clarity's 3 are in `../vonguul-clarity/TIKTOK-POSTS.md`). Picks videos still
rendered `--bg none` (motion-plain, no AI label) while the owner's decision on the ended A/B test is pending; "AI-generated content"
checked off under "Show more" on each. 9-second motion videos, no sound added, Now / Everyone. No pop-ups after upload. The upload
page showed "A video you were editing wasn't saved. Continue editing?" (left alone, neither Discard nor Continue). The first entryway
`file_upload` call failed before reaching the page and did not land; the retry did. All 5 of the day's posts listed once in TikTok
Studio's content list (Drafts 0). The home office video also went to Pinterest. The 2026-10-16 round is now fully repeated.
Next oldest Picks TikToks: espresso, robot vacuum (2026-10-18), then baking supplies, car trunk (2026-10-20).

| Article | Title (first line) | Status | Format |
|---|---|---|---|
| entryway-organization-ideas.md | "No wall to drill? A coat tree does the same job." | posted 2026-11-11 | motion-plain |
| home-office-upgrade-chair-desk-guide.md | "A monitor on its own stand is rarely at the right height." | posted 2026-11-11 | motion-plain |

## Daily round 2026-11-12 (repeats, oldest TikTok first: 2026-10-18, then 2026-10-20)

Scheduled 10:00 run. 5 posts: 3 Picks + 2 Clarity (Clarity's 2 are in `../vonguul-clarity/TIKTOK-POSTS.md`). Picks videos still
rendered `--bg none` (motion-plain, no AI label) while the owner's decision on the ended A/B test is pending; "AI-generated content"
read as off under "Show more" on each. 9-second motion videos, no sound added, Now / Everyone. No pop-ups after upload. The upload
page again showed "A video you were editing wasn't saved. Continue editing?" (left alone). Screenshots of TikTok Studio timed out
after the first post, so the caption, the AI switch and Now were read back from the page instead. All 5 of the day's posts listed
once in TikTok Studio's content list (Posts 369 -> 374, Drafts 0). Today's Picks pins (kitchen counter, air purifiers) used separate
renders, since their TikToks are newer.
Next oldest Picks TikToks: car trunk (2026-10-20), then air purifiers, humidifiers, holiday hosting (2026-10-21).

| Article | Title (first line) | Status | Format |
|---|---|---|---|
| home-espresso-machine-and-gear-guide.md | "Weigh your espresso shot. It's the cheapest way to make it repeatable." | posted 2026-11-12 | motion-plain |
| robot-vacuum-buying-guide.md | "The dock is what makes a robot vacuum hands-off." | posted 2026-11-12 | motion-plain |
| baking-supplies-bakeware-organization-ideas.md | "An opened bag of flour never really closes again." | posted 2026-11-12 | motion-plain |

## Daily round 2026-11-13 (repeats, oldest TikTok first: 2026-10-20, then 2026-10-21)

Scheduled 10:00 run. 5 posts: 2 Picks + 3 Clarity (Clarity's 3 are in `../vonguul-clarity/TIKTOK-POSTS.md`). Picks videos still
rendered `--bg none` (motion-plain, no AI label) while the owner's decision on the ended A/B test is pending; "AI-generated content"
read as off under "Show more" on each. 9-second motion videos, no sound added, Now / Everyone. No pop-ups after upload. The upload
page again showed "A video you were editing wasn't saved. Continue editing?" (left alone). Screenshots of TikTok Studio timed out, so
the caption, the AI switch and Now were read back from the page. All 5 of the day's posts listed once in TikTok Studio's content
list (Drafts 0). The humidifiers video also went to Pinterest. Air purifiers (also 2026-10-21) was passed over for humidifiers so one
render served both platforms.
Next oldest Picks TikToks: air purifiers, holiday hosting (2026-10-21), then guest room (2026-10-22).

| Article | Title (first line) | Status | Format |
|---|---|---|---|
| car-trunk-organization-ideas.md | "Frozen food thaws in a regular trunk organizer." | posted 2026-11-13 | motion-plain |
| humidifiers-by-room-size.md | "White dust on the furniture? It's your tap water." | posted 2026-11-13 | motion-plain |

## Daily round 2026-11-14 (repeats, oldest TikTok first; logged 2026-11-15)

The 11-14 scheduled run posted 4 videos (3 Picks + 1 Clarity, Clarity's in `../vonguul-clarity/TIKTOK-POSTS.md`) but never logged
or committed anything. The 11-15 run found each listed once in TikTok Studio's content list (Everyone) and logged them from the
live captions. Format assumed motion-plain (the run rendered `--bg none` like the days before it; not re-checked).

| Article | Title (first line) | Status | Format |
|---|---|---|---|
| air-purifiers-by-room-size.md | "Buy an air purifier one size up, then run it quieter." | posted 2026-11-14 | motion-plain |
| holiday-hosting-seating-serving-storage.md | "The coat pile on the guest bed? Set up a rack before the doorbell rings." | posted 2026-11-14 | motion-plain |
| holiday-baking-setup-mixer-tools-storage.md | "Weigh the flour and every batch of cookies comes out the same." | posted 2026-11-14 | motion-plain |

## Daily round 2026-11-15 (repeats, oldest TikTok first: 2026-10-22, then 2026-10-23)

Scheduled 10:00 run. 5 posts: 3 Picks + 2 Clarity (Clarity's 2 are in `../vonguul-clarity/TIKTOK-POSTS.md`). Picks videos rendered
`--bg none` (motion-plain, no AI label) while the owner's decision on the ended A/B test is pending; "AI-generated content" read
as off on each. 9-second motion videos, no sound added, Now / Everyone. No pop-ups after upload. All 5 listed once in TikTok
Studio's content list (the last one still "Content under review", which clears by itself). The Christmas tree video also went to
Pinterest (batch 115), and the guest room video's still to Stories.
Next oldest Picks TikToks: home gym equipment, spice rack (2026-10-23), then the 2026-10-24/25 rounds.

| Article | Title (first line) | Status | Format |
|---|---|---|---|
| guest-room-ready-for-holiday-visitors.md | "Inflate the air mattress the day before guests arrive." | posted 2026-11-15 | motion-plain |
| space-heaters-heated-throws-warm-one-room.md | "A space heater only saves money if the thermostat goes down." | posted 2026-11-15 | motion-plain |
| artificial-christmas-trees-and-tree-storage.md | "Artificial trees get crushed in storage, not in use." | posted 2026-11-15 | motion-plain |

## Daily round 2026-11-16 (repeats, oldest TikTok first: 2026-10-23, then 2026-10-24)

Scheduled 10:00 run. 5 posts: 3 Picks + 2 Clarity (Clarity's 2 are in `../vonguul-clarity/TIKTOK-POSTS.md`). Picks videos rendered
`--bg none` (motion-plain, no AI label) while the owner's decision on the ended A/B test is pending; "AI-generated content" read
as off on each. 9-second motion videos, no sound added, Now / Everyone. No pop-ups after upload. Screenshots timed out, so caption,
AI switch and Now were read back from the page. All 5 listed once in TikTok Studio's content list (Posts 396, Drafts 0). The pots and
pans video also went to Pinterest (batch 119).
Next oldest Picks TikToks: kitchen knives, holiday travel, winter gear (2026-10-25).

| Article | Title (first line) | Status | Format |
|---|---|---|---|
| home-gym-equipment-for-small-spaces.md | "Measure your ceiling before you buy a treadmill." | posted 2026-11-16 | motion-plain |
| spice-rack-organization-ideas.md | "No spare shelf for spices? The pantry door is doing nothing." | posted 2026-11-16 | motion-plain |
| pots-and-pans-organization-and-cookware-guide.md | "Loose lids are why the pan cabinet looks chaotic." | posted 2026-11-16 | motion-plain |

## Daily round 2026-11-17 (repeats, oldest TikTok first: 2026-10-25)

Scheduled 10:00 run. 5 posts: 3 Picks + 2 Clarity (Clarity's 2 are in `../vonguul-clarity/TIKTOK-POSTS.md`). Picks videos rendered
`--bg none` (motion-plain, no AI label) while the owner's decision on the ended A/B test is pending; "AI-generated content" read
as off on each (after "Show more"), Now selected. 9-second motion videos, no sound added, Everyone. No pop-ups after upload. All 5
listed once in TikTok Studio's content list (Posts 396 -> 401, Drafts 0, none still under review at the end). The kitchen knives and
holiday travel videos also went to Pinterest (batches 120-121).
Next oldest Picks TikToks: the rest of the 2026-10-25 round onward (check the dated tables above).

| Article | Title (first line) | Status | Format |
|---|---|---|---|
| kitchen-knives-and-knife-storage-guide.md | "A knife loose in the drawer dulls fast and catches fingers. Give it a slot." | posted 2026-11-17 | motion-plain |
| holiday-travel-packing-luggage-guide.md | "Check your airline's carry-on limit with the wheels and handles included." | posted 2026-11-17 | motion-plain |
| winter-gear-storage-ideas.md | "A boot tray saves the floor. The boots are still wet in the morning." | posted 2026-11-17 | motion-plain |

## Daily round 2026-11-18 (repeats, oldest TikTok first: 2026-10-26)

Scheduled 10:00 run. 5 posts: 3 Picks + 2 Clarity (Clarity's 2 are in `../vonguul-clarity/TIKTOK-POSTS.md`). Picks videos rendered
`--bg none` (motion-plain, no AI label) while the owner's decision on the ended A/B test is pending; "AI-generated content" read
as off on each (after "Show more"), Now / Everyone. 9-second motion videos, no sound added. No pop-ups after upload. All 5 listed
once in TikTok Studio's content list (Drafts 0; the newest still "Content under review" at check time). The Thanksgiving video also
went to Pinterest (batch 124). The upload page shows an old "A video you were editing wasn't saved" banner; left alone (not Discarded).
**Caption gotcha:** a hashtag typed straight after the body text, or after a second line break, can be swallowed by the hashtag
suggestion box. Type each hashtag on its own, wait 2 s, then type a space, and read the editor's innerText back before posting.
Next oldest Picks TikToks: the 2026-10-28 round (laundry, under sink, craft room), then onward.

| Article | Title (first line) | Status | Format |
|---|---|---|---|
| thanksgiving-turkey-tools-roaster-thermometer.md | "Greasy gravy? Fat floats, so pour from underneath." | posted 2026-11-18 | motion-plain |
| winter-car-driveway-snow-tools.md | "Snow left on the roof slides onto the windshield the first time you brake." | posted 2026-11-18 | motion-plain |
| air-fryers-by-household-size.md | "A bigger air fryer isn't better. Size it by who you cook for." | posted 2026-11-18 | motion-plain |

## Daily round 2026-11-19 (repeats, oldest TikTok first: the 2026-10-28 round)

Scheduled 10:00 run. 5 posts: 3 Picks + 2 Clarity (Clarity's 2 are in `../vonguul-clarity/TIKTOK-POSTS.md`). Picks videos rendered
`--bg none` (motion-plain, no AI label) while the owner's decision on the ended A/B test is pending; "AI-generated content" read
as off under "Show more" on each, Now / Everyone. 9-second motion videos, no sound added. No pop-ups after upload. All 5 listed once in
TikTok Studio's content list (Drafts 0). The laundry video also went to Pinterest (batch 127), and the craft room video's still to Stories.
Caption gotcha seen again: the first hashtag after the body's line break was swallowed three times out of five; each was re-typed at the
end and the editor's innerText read back before posting.
Next oldest Picks TikToks: the 2026-10-29 round onward (check the dated tables above).

| Article | Title (first line) | Status | Format |
|---|---|---|---|
| laundry-room-organization-ideas.md | "Bras and tights in with the jeans? That's why they come out stretched." | posted 2026-11-19 | motion-plain |
| under-sink-organization-ideas.md | "Spare trash bags living as a loose wad under the sink?" | posted 2026-11-19 | motion-plain |
| craft-room-organization-ideas.md | "Craft paper gets ruined by storage, not by use." | posted 2026-11-19 | motion-plain |

## Daily round 2026-11-20 (repeats, oldest TikTok first: the 2026-10-29 round)

Scheduled 10:00 run. 5 posts: 3 Picks + 2 Clarity (Clarity's 2 are in `../vonguul-clarity/TIKTOK-POSTS.md`). Picks videos rendered
`--bg none` (motion-plain, no AI label) while the owner's decision on the ended A/B test is pending; "AI-generated content" read
as off on each, Now / Everyone. 9-second motion videos, no sound added. No pop-ups after upload. All 5 listed once in TikTok Studio's
content list (Posts 411 -> 416, Drafts 0; the newest still "Content under review" at check time). Caption gotcha again: the first
hashtag was swallowed on 4 of 5; each was re-typed at the end and the editor's innerText read back before posting.
Next oldest Picks TikToks: the 2026-10-30 round (stocking stuffers, linen closet, nursery), then onward.

| Article | Title (first line) | Status | Format |
|---|---|---|---|
| home-office-organization-ideas.md | "No drawer in your desk? Stick one underneath." | posted 2026-11-20 | motion-plain |
| small-bathroom-storage-ideas.md | "Measure the gap beside the toilet before you buy a bin." | posted 2026-11-20 | motion-plain |
| kids-toy-room-organization-ideas.md | "Cleanup in one pull: the play mat that becomes a bag." | posted 2026-11-20 | motion-plain |

## Daily round 2026-11-21 (repeats, oldest TikTok first: the 2026-10-30 round)

Scheduled 10:00 run. 5 posts: 3 Picks + 2 Clarity (Clarity's 2 are in `../vonguul-clarity/TIKTOK-POSTS.md`). Picks videos rendered
`--bg none` (motion-plain, no AI label) while the owner's decision on the ended A/B test is pending; the AI-generated switch read as
off on each, Now / Everyone. 9-second motion videos, no sound added. No pop-ups after upload. All 5 listed once in TikTok Studio's
content list (Posts 415 -> 420, Drafts 0; the newest still "Content under review" at check time). Account confirmed as
@offbahrvonguul. Caption gotcha on all 5: the first hashtag was swallowed every time; each was re-typed at the end and the editor's
innerText read back before posting. The stocking stuffers video also went to Pinterest (batch 133).
Next oldest Picks TikToks: the 2026-11-01 round onward (check the dated tables above).

| Article | Title (first line) | Status | Format |
|---|---|---|---|
| stocking-stuffers-that-organize.md | "Keys jabbing through your pocket? Fold them flat." | posted 2026-11-21 | motion-plain |
| linen-closet-organization-ideas.md | "Sheet sets split up the moment they leave the package." | posted 2026-11-21 | motion-plain |
| nursery-organization-ideas.md | "Diaper changes happen wherever the baby is." | posted 2026-11-21 | motion-plain |

## Daily round 2026-11-22 (repeats, oldest TikTok first: the 2026-11-01 round)

Scheduled 10:00 run. 5 posts: 3 Picks + 2 Clarity (Clarity's 2 are in `../vonguul-clarity/TIKTOK-POSTS.md`). Picks videos rendered
`--bg none` (motion-plain, no AI label) while the owner's decision on the ended A/B test is pending; the AI-generated switch read as
off on each, Now / Everyone. 9-second motion videos, no sound added. No pop-ups after upload. All 5 listed once in TikTok Studio's
content list (Posts 421 -> 426, Drafts 0). Account confirmed as @offbahrvonguul (passport account-info username, screenshots timed out).
The upload page shows a stale "A video you were editing wasn't saved" banner for a file called "sample-humidifier" (not from this
routine); it was left alone ("Not now", not Discard) and uploads went straight to the file input. Caption gotcha again: one or two
hashtags were swallowed on every post (typing each with a 2 s pause did not stop it); each missing one was re-typed at the end and the
editor's innerText read back before posting. The dorm video also went to Pinterest (batch 136).
Next oldest Picks TikToks: the 2026-11-02 round onward (check the dated tables above).

| Article | Title (first line) | Status | Format |
|---|---|---|---|
| dorm-room-organization-ideas.md | "No nails allowed in the dorm? Hang it all on adhesive hooks." | posted 2026-11-22 | motion-plain |
| home-gym-organization-ideas.md | "Resistance bands tangle because they have nowhere to hang." | posted 2026-11-22 | motion-plain |
| jewelry-organization-ideas.md | "Stud earrings go missing one at a time. Give them a stand." | posted 2026-11-22 | motion-plain |

## Daily round 2026-11-23 (repeats, oldest TikTok first: the 2026-11-02 round)

Scheduled 10:00 run. 5 posts: 3 Picks + 2 Clarity (Clarity's 2 are in `../vonguul-clarity/TIKTOK-POSTS.md`). Picks videos rendered
`--bg none` (motion-plain, no AI label) while the owner's decision on the ended A/B test is pending; the AI-generated switch read as
off on each (checked by JS), Now / Everyone. 9-second motion videos, no sound added. No pop-ups after upload. All 5 listed once in
TikTok Studio's content list (Posts 426 -> 431, Drafts 0; the count lagged one post behind right after the moon video, so check the
list, not the counter). Account confirmed as @offbahrvonguul (passport account-info username). The stale "A video you were editing
wasn't saved" banner is still there and was left alone. One `file_upload` lost its connection and did not land; the page was checked
and the upload retried once. Caption gotcha: the first hashtag was swallowed on 4 of 5 posts; each was re-typed at the end and the
editor's innerText read back before posting. The food storage video also went to Pinterest (batch 139).
Next oldest Picks TikToks: the 2026-11-03 round (sock drawer, cord management, junk drawer).

| Article | Title (first line) | Status | Format |
|---|---|---|---|
| food-storage-container-organization-ideas.md | "There's a whole second shelf hiding above your containers." | posted 2026-11-23 | motion-plain |
| cleaning-supplies-closet-organization-ideas.md | "The bottle you need is always behind three you don't." | posted 2026-11-23 | motion-plain |
| under-bed-storage-organization-ideas.md | "Drawers beat lids for anything under the bed you use weekly." | posted 2026-11-23 | motion-plain |

## Daily round 2026-11-24 (repeats, oldest TikTok first: the 2026-11-03 round)

Scheduled 10:00 run. 5 posts: 3 Picks + 2 Clarity (Clarity's 2 are in `../vonguul-clarity/TIKTOK-POSTS.md`). Picks videos rendered
`--bg none` (motion-plain, no AI label) while the owner's decision on the ended A/B test is pending; the AI-generated switch read as
off on each (checked by JS under "Show more"), Now / Everyone. 9-second motion videos, no sound added. No pop-ups after upload. All 5
listed once in TikTok Studio's content list (the counter read 435 at the end, lagging one behind the list again). Account confirmed as
@offbahrvonguul (passport account-info username). Stale "A video you were editing wasn't saved" banner left alone. One batch lost its
connection before uploading; the page was checked (nothing uploaded) and the upload retried once. Caption gotcha: typing each
hashtag with a 2 s pause kept all 5 on the first post, but the first hashtag was swallowed on the other 4; each was re-typed at the
end and the editor's innerText read back before posting. The sock drawer video also went to Pinterest (batch 142).
Next oldest Picks TikToks: the 2026-11-04 round (coat closet, wine bar cart, shoe storage).

| Article | Title (first line) | Status | Format |
|---|---|---|---|
| sock-drawer-organization-ideas.md | "Fold every shirt the same size, then stand it on edge." | posted 2026-11-24 | motion-plain |
| cord-cable-management-ideas.md | "Tidy cords all look the same. Label both ends." | posted 2026-11-24 | motion-plain |
| junk-drawer-organization-ideas.md | "Loose batteries can drain each other. Get them out of the junk drawer." | posted 2026-11-24 | motion-plain |

## Daily round 2026-11-25 (repeats, oldest TikTok first: the 2026-11-04 round)

Scheduled 10:00 run. 5 posts: 3 Picks + 2 Clarity (Clarity's 2 are in `../vonguul-clarity/TIKTOK-POSTS.md`). Picks videos rendered
`--bg none` (motion-plain, no AI label) while the owner's decision on the ended A/B test is pending; the AI-generated switch read as
off on each (checked by JS), Now / Everyone. 9-second motion videos, no sound added. No pop-ups after upload. All 5 listed once in
TikTok Studio's content list (counter 440, Drafts 0; the newest still "Content under review" at check time). Account confirmed as
@offbahrvonguul (passport account-info username). Stale "A video you were editing wasn't saved" banner left alone. Caption: each
hashtag typed separately with a 2 s pause; all 5 hashtags kept on every post this time (editor innerText read back before posting).
The coat closet video also went to Pinterest (batch 145).
Next oldest Picks TikToks: the 2026-11-05 round onward (check the dated tables above).

| Article | Title (first line) | Status | Format |
|---|---|---|---|
| coat-closet-organization-ideas.md | "Coats nobody wears this month are hogging the closet rod." | posted 2026-11-25 | motion-plain |
| wine-bar-cart-organization-ideas.md | "The shaker lives in a kitchen drawer, so every drink turns into a trip." | posted 2026-11-25 | motion-plain |
| shoe-storage-organization-ideas.md | "The back of a door is shoe storage nobody is using." | posted 2026-11-25 | motion-plain |

## Daily round 2026-11-26 (repeats, oldest TikTok first: the 2026-11-05 round)

Scheduled 10:00 run. 5 posts: 3 Picks + 2 Clarity (Clarity's 2 are in `../vonguul-clarity/TIKTOK-POSTS.md`). First day with sound
(owner-approved 2026-11-26): every video carries the site's music bed; the first Picks video (refrigerator) and the first Clarity
video also carry an ElevenLabs voiceover (Picks voice "Arthur", 150 credits; the fridge video ran 10.7 s). No TikTok sound added.
Picks videos rendered `--bg none` (motion-plain, no AI label) while the owner's decision on the ended A/B test is pending; the
AI-generated switch read as off (checked under "Show more" on the first post), Now / Everyone. No pop-ups after upload. All 5 listed
once in TikTok Studio's content list (Posts 441 -> 446). Account confirmed as @offbahrvonguul (passport account-info username).
Stale "A video you were editing wasn't saved" banner left alone. Caption gotcha: the first hashtag was swallowed on all 5 posts even
with a 2 s pause between hashtags; each was re-typed at the end and the editor's innerText read back before posting. The fridge
video also went to Pinterest (batch 148).
Next oldest Picks TikToks: the 2026-11-06 round (makeup vanity, holiday decor, pet supplies).

| Article | Title (first line) | Status | Format |
|---|---|---|---|
| refrigerator-organization-ideas.md | "Food expires at the back of the fridge. Roll the back row forward." | posted 2026-11-26 | motion-plain+voice |
| freezer-organization-ideas.md | "Freezer burn is an air problem, not a time problem." | posted 2026-11-26 | motion-plain |
| coffee-bar-station-organization-ideas.md | "Hang the mugs next to the machine, not in a far cabinet." | posted 2026-11-26 | motion-plain |

## Daily round 2026-11-27 (Friday: informational post + repeats, oldest TikTok first: the 2026-11-06 round)

Scheduled 10:00 run. 5 posts: 1 informational (P1, Picks) + 2 Picks + 2 Clarity (Clarity's 2 are in `../vonguul-clarity/TIKTOK-POSTS.md`).
First informational post: AI background (ElevenLabs gpt-image-2) + voiceover "Arthur" + music bed, rendered by render_info.py, logged in
`INFO-POSTS.md`; "AI-generated content" switched ON under "Show more" (checked by JS before posting). The makeup vanity video carries the
day's Picks voiceover ("Arthur", 12.0 s); Picks videos rendered `--bg none` (motion-plain, AI switch read as off). No TikTok sound added,
Now / Everyone. No pop-ups after upload. All 5 listed once in TikTok Studio's content list (Posts 446 -> 451, Drafts 0). Account confirmed
as @offbahrvonguul (passport account-info username). Stale "A video you were editing wasn't saved" banner left alone. Caption gotcha:
the first hashtag was swallowed on the makeup post only (re-typed at the end); the other 4 kept all 5, editor innerText read back
before every post. The info video also went to Pinterest (batch 149).
Next oldest Picks TikToks: pet supplies (2026-11-06), then the 2026-11-07 round onward.

| Article | Title (first line) | Status | Format |
|---|---|---|---|
| refrigerator-organization-ideas.md (info post P1) | "Is your fridge cold enough?" | posted 2026-11-27 | info-ai (AI label on) |
| makeup-vanity-organization-ideas.md | "Every lipstick looks the same in a pile." | posted 2026-11-27 | motion-plain+voice |
| holiday-seasonal-decor-storage-ideas.md | "Tangled lights? Give the cord a reel to wind onto." | posted 2026-11-27 | motion-plain |

## Daily round 2026-11-28 (repeats, oldest TikTok first: pet supplies, then the 2026-11-07 round)

Scheduled 10:00 run (Saturday, no informational post). 5 posts: 3 Picks + 2 Clarity (Clarity's 2 are in `../vonguul-clarity/TIKTOK-POSTS.md`).
The pet supplies video carries the day's Picks voiceover ("Arthur", 162 credits, 11.8 s); Picks videos rendered `--bg none` (motion-plain,
AI switch read as off under "Show more" on every post). No TikTok sound added, Now / Everyone. No pop-ups after upload. All 5 listed once
in TikTok Studio's content list (Posts 451 -> 456, Drafts 0). Account confirmed as @offbahrvonguul (passport account-info username). Stale
"A video you were editing wasn't saved" banner left alone. Caption gotcha: the first hashtag was swallowed on all 5 posts; each was
re-typed at the end and the editor's innerText read back before posting. The pet supplies video also went to Pinterest (batch 154) and
its still to an Instagram Story.
Next oldest Picks TikToks: gift ideas (2026-11-07), then the 2026-11-08 round (recycling, water bottles, bookshelf) onward.

| Article | Title (first line) | Status | Format |
|---|---|---|---|
| pet-supplies-organization-ideas.md | "Leashes dropped by the door stay wherever they land." | posted 2026-11-28 | motion-plain+voice |
| board-game-puzzle-storage-ideas.md | "Flimsy game boxes crush. Slim cases stack flat." | posted 2026-11-28 | motion-plain |
| iphone-15-pro-max-cases.md | "Wallet cases block wireless charging. The cards sit in the way." | posted 2026-11-28 | motion-plain |

## Daily round 2026-11-29 (repeats, oldest TikTok first: gift ideas, then the 2026-11-08 round)

Scheduled 10:00 run (Sunday, no informational post). 5 posts: 3 Picks + 2 Clarity (Clarity's 2 are in `../vonguul-clarity/TIKTOK-POSTS.md`).
The gift ideas video carries the day's Picks voiceover ("Arthur", 147 credits, 10.6 s); Picks videos rendered `--bg none` (motion-plain,
AI switch read as off by JS before every post). No TikTok sound added, Now / Everyone. No pop-ups after upload. All 5 listed once in
TikTok Studio's content list (Posts 456 -> 460 at check time, the newest still "Content under review"). Account confirmed as
@offbahrvonguul (passport account-info username). Stale "A video you were editing wasn't saved" banner left alone. Captions: all 5
hashtags kept on every post this time (each typed separately with a 2 s pause; editor innerText read back before posting).
Next oldest Picks TikToks: bookshelf (2026-11-08), then the 2026-11-09 round (digital privacy, indoor growing, garage) onward.

| Article | Title (first line) | Status | Format |
|---|---|---|---|
| gift-ideas-for-people-who-love-organizing.md | "The easy gift for the coffee person." | posted 2026-11-29 | motion-plain+voice |
| recycling-trash-bin-organization-ideas.md | "A compost bin you have to scrub is one you stop using." | posted 2026-11-29 | motion-plain |
| water-bottle-tumbler-organization-ideas.md | "Pull one water bottle and the rest fall like dominoes." | posted 2026-11-29 | motion-plain |

## Daily round 2026-11-30 (Monday: informational post + repeats, oldest TikTok first: bookshelf, then the 2026-11-09 round)

Scheduled 10:00 run. 5 posts: 1 informational (C1, Clarity) + 3 Picks + 1 Clarity (the info post and Kabbalah are in
`../vonguul-clarity/TIKTOK-POSTS.md`). The bookshelf video carries the day's Picks voiceover ("Arthur", 161 credits, 11.8 s); Picks videos
rendered `--bg none` (motion-plain, AI switch seen off under "Show more" on each post). No TikTok sound added, Now / Everyone. No pop-ups
after upload. All 5 listed once in TikTok Studio's content list (Posts 461 -> 466, Drafts 0, the newest still "Content under review").
Account confirmed as @offbahrvonguul (passport account-info username). Stale "A video you were editing wasn't saved" banner left alone.
Two `file_upload` calls lost their connection and did not land; the page was checked and each retried once. After the first one the
caption keystrokes ran on the empty upload page (nothing was created); since then the batch reads the caption editor before typing, so it
stops if the upload has not landed. Captions: all 5 hashtags kept on every post (typed on the same line as the body, after a space, with
a 2 s pause each; no line break before the hashtags). The bookshelf video also went to Pinterest (batch 160).
"Show more" shows Audience control on: the account limits its profile and videos to viewers aged 18 and older (changed only in the
mobile app; not touched).
Next oldest Picks TikToks: garage (2026-11-09), then the 2026-11-10 round (small pantry, small closet, kitchen counter) onward.

| Article | Title (first line) | Status | Format |
|---|---|---|---|
| bookshelf-home-library-organization-ideas.md | "Bookshelf full? You may not need a second one." | posted 2026-11-30 | motion-plain+voice |
| digital-privacy-security-essentials.md | "Sweep the rental before you unpack." | posted 2026-11-30 | motion-plain |
| indoor-growing-systems-guide.md | "Seeds sprout faster with warmth underneath." | posted 2026-11-30 | motion-plain |

## Daily round 2026-12-01 (repeats, oldest TikTok first: garage, then the 2026-11-10 round)

Scheduled 10:00 run (Tuesday, no informational post). 5 posts: 3 Picks + 2 Clarity (Clarity's 2 are in `../vonguul-clarity/TIKTOK-POSTS.md`).
The garage video carries the day's Picks voiceover ("Arthur", 152 credits, 11.4 s); Picks videos rendered `--bg none` (motion-plain,
AI switch read as off by JS before every post). No TikTok sound added, Now / Everyone. No pop-ups after upload, all uploads landed first
time. All 5 listed once in TikTok Studio's content list (Posts 466 -> 471, Drafts 0, the newest still "Content under review"). Account
confirmed as @offbahrvonguul (passport account-info username). Stale "A video you were editing wasn't saved" banner left alone. Captions:
all 5 hashtags kept on every post (same line as the body, 2 s pause each; editor innerText read back before posting).
Next oldest Picks TikToks: kitchen counter (2026-11-10), then the 2026-11-11 round (entryway, home office upgrade) onward.

| Article | Title (first line) | Status | Format |
|---|---|---|---|
| garage-organization-ideas.md | "Sports balls always roll to the lowest spot in the garage." | posted 2026-12-01 | motion-plain+voice |
| small-pantry-organization-ideas.md | "There's a spare layer hiding under your pantry shelf." | posted 2026-12-01 | motion-plain |
| small-bedroom-closet-organization-ideas.md | "The gap under your hanging clothes is free storage." | posted 2026-12-01 | motion-plain |

## Daily round 2026-12-02 (Wednesday: informational post P2 + repeats, oldest TikTok first: kitchen counter, then the 2026-11-11 round)

Scheduled 10:00 run. 5 posts: 1 informational (P2, Picks) + 2 Picks + 2 Clarity (Clarity's 2 are in `../vonguul-clarity/TIKTOK-POSTS.md`).
The info post (AI background, voiceover "Arthur", 11.5 s) has "AI-generated content" switched ON under "Show more" (seen on before
posting) and is logged in `INFO-POSTS.md`. The kitchen counter video carries the day's Picks voiceover ("Arthur", 170 credits, 11.6 s);
Picks videos rendered `--bg none` (motion-plain, AI switch seen off under "Show more"). No TikTok sound added, Now / Everyone. No pop-ups
after upload, all uploads landed first time (the caption editor was read for the file name before typing). All 5 listed once in TikTok
Studio's content list (Posts 471 -> 476). Account confirmed as @offbahrvonguul (passport account-info username). Captions: all 5
hashtags kept on every post (same line as the body, 2 s pause each; editor innerText read back before posting).
Next oldest Picks TikToks: home office upgrade (2026-11-11), then the 2026-11-12 round onward.

| Article | Title (first line) | Status | Format |
|---|---|---|---|
| food-storage-container-organization-ideas.md (info post P2) | "The two-hour rule" | posted 2026-12-02 | info-ai (AI label on) |
| kitchen-counter-organization-ideas.md | "Fruit spread across the counter takes more room than you think." | posted 2026-12-02 | motion-plain+voice |
| entryway-organization-ideas.md | "A wet umbrella in the corner leaves a puddle every time it rains." | posted 2026-12-02 | motion-plain |

## Daily round 2026-12-03 (repeats, oldest TikTok first: home office upgrade, then the 2026-11-12 round)

Scheduled 10:00 run (Thursday, no informational post). 5 posts: 3 Picks + 2 Clarity (Clarity's 2 are in `../vonguul-clarity/TIKTOK-POSTS.md`).
The home office upgrade video carries the day's Picks voiceover ("Arthur", 168 credits, 12.6 s); Picks videos rendered `--bg none`
(motion-plain, AI switch read as off by JS before every post). No TikTok sound added, Now / Everyone. No pop-ups after upload, all uploads
landed first time (the caption editor was read for the file name before typing). All 5 listed once in TikTok Studio's content list
(Posts 476 -> 481, Drafts 0; the counter lagged by one or two posts right after posting). Account confirmed as @offbahrvonguul (passport
account-info username). Captions: the first hashtag was swallowed once (flameless candles, Clarity) and re-typed at the end; from then on a
2 s pause after the body kept all 5. The home office upgrade and robot vacuum videos also went to Pinterest (batches 168 and 167) and the
espresso video's still to an Instagram Story.
Next oldest Picks TikToks: baking supplies (2026-11-12), then the 2026-11-13 round (car trunk, humidifiers) onward.

| Article | Title (first line) | Status | Format |
|---|---|---|---|
| home-office-upgrade-chair-desk-guide.md | "A standing desk only helps if you actually change position." | posted 2026-12-03 | motion-plain+voice |
| home-espresso-machine-and-gear-guide.md | "Knock the espresso puck into a box, not the sink." | posted 2026-12-03 | motion-plain |
| robot-vacuum-buying-guide.md | "A robot vacuum won't replace your full-size vacuum." | posted 2026-12-03 | motion-plain |

## Daily round 2026-12-04 (Friday: informational post C2 (Clarity) + repeats, oldest TikTok first: baking supplies, then the 2026-11-13 round)

Scheduled 10:00 run. 5 posts: 3 Picks + 2 Clarity incl. the informational post C2 (Clarity's 2 are in `../vonguul-clarity/TIKTOK-POSTS.md`).
The baking supplies video carries the day's Picks voiceover ("Arthur", 155 credits, 10.4 s); Picks videos rendered `--bg none` (motion-plain,
AI switch seen off under "Show more" before every post). No TikTok sound added, Now / Everyone. No pop-ups after upload, all uploads landed
first time (the caption editor was read for the file name before typing). All 5 listed once in TikTok Studio's content list (Posts 481 -> 486,
Drafts 0). Account confirmed as @offbahrvonguul (passport account-info username). Captions: all 5 hashtags kept on every post (same line as
the body, 2 s pause; editor innerText read back before posting). First lines were changed from the video headlines where an older TikTok had
nearly the same title (baking 10-20, humidifiers 10-21); the car trunk video was re-rendered with a new angle (emergency basics) because
its first render repeated the 11-13 frozen-groceries angle. The humidifiers video's still also went to an Instagram Story.
Next oldest Picks TikToks: the 2026-11-14 round onward.

| Article | Title (first line) | Status | Format |
|---|---|---|---|
| baking-supplies-bakeware-organization-ideas.md | "Pulling out three baking pans to reach the one on the bottom?" | posted 2026-12-04 | motion-plain+voice |
| humidifiers-by-room-size.md | "The EPA recommends keeping indoor humidity between 30% and 50%." | posted 2026-12-04 | motion-plain |
| car-trunk-organization-ideas.md | "Neatly organized around jumper cables you don't have?" | posted 2026-12-04 | motion-plain |

## Daily round 2026-12-05 (repeats, oldest TikTok first: the 2026-11-14 round)

Scheduled 10:00 run (Saturday, no informational post). 5 posts: 3 Picks + 2 Clarity (Clarity's 2 are in `../vonguul-clarity/TIKTOK-POSTS.md`).
The air purifier video carries the day's Picks voiceover ("Arthur", 143 credits, 13.4 s video); Picks videos rendered `--bg none`
(motion-plain, AI switch read as off by JS under "Show more" before every post). No TikTok sound added, Now / Everyone. No pop-ups after
upload. The first air purifier `file_upload` reported a lost connection and had not landed (no form, nothing in Drafts); the retry worked.
All 5 listed once in TikTok Studio's content list (Posts 486 -> 493, Drafts 0: the other 2 are TikTok "LIVE highlight" clips the account
got at 2:54 AM, not from this routine). Account confirmed as @offbahrvonguul (passport account-info username). Captions: all 5 hashtags kept
on every post (same line as the body, 2 s pause each; editor innerText read back before posting). The hosting video also went to Pinterest
(batch 174) and the baking video's still to an Instagram Story.
Next oldest Picks TikToks: the 2026-11-15 round (guest room, space heaters, artificial trees) onward.

| Article | Title (first line) | Status | Format |
|---|---|---|---|
| air-purifiers-by-room-size.md | "That \"up to 1,748 sq ft\" on the box? Divide it by five." | posted 2026-12-05 | motion-plain+voice |
| holiday-hosting-seating-serving-storage.md | "Oven full? Chafing dishes keep the holiday buffet warm." | posted 2026-12-05 | motion-plain |
| holiday-baking-setup-mixer-tools-storage.md | "Half the cookies burnt, half still raw? Blame the scoop." | posted 2026-12-05 | motion-plain |

## Daily round 2026-12-06 (repeats, oldest TikTok first: the 2026-11-15 round)

Scheduled 1:00 PM run (Sunday, no informational post). 5 posts: 3 Picks + 2 Clarity (Clarity's 2 are in `../vonguul-clarity/TIKTOK-POSTS.md`).
The guest room video carries the day's Picks voiceover ("Arthur", 132 credits, 10.0 s video); Picks videos rendered `--bg none` (motion-plain,
AI switch seen off under "Show more" before every post). No TikTok sound added, Now / Everyone. No pop-ups after upload; every upload landed
first time. The upload page showed "A video you were editing wasn't saved. Continue editing?" each time; it was left alone (neither
Continue nor Discard) and Drafts stayed 0. All 5 listed once in TikTok Studio's content list (Posts 493 -> 498, Drafts 0). Account confirmed
as @offbahrvonguul (passport account-info username). Captions: all 5 hashtags kept on every post (2 s pause; editor innerText read back
before posting). The heater and tree videos also went to Pinterest (batches 177, 178) and their stills to Instagram Stories.
Next oldest Picks TikToks: the 2026-11-16 round (home gym) onward.

| Article | Title (first line) | Status | Format |
|---|---|---|---|
| guest-room-ready-for-holiday-visitors.md | "A suitcase on the floor takes over a guest room within a day." | posted 2026-12-06 | motion-plain+voice |
| space-heaters-heated-throws-warm-one-room.md | "Never plug a space heater into a power strip or extension cord." | posted 2026-12-06 | motion-plain |
| artificial-christmas-trees-and-tree-storage.md | "Fluffing an artificial tree takes longer than putting it together." | posted 2026-12-06 | motion-plain |

## Daily round 2026-12-07 (info post P3, then repeats, oldest TikTok first: the 2026-11-16 round)

Scheduled 1:00 PM run (Monday: informational post P3 replaced one Picks video). 5 posts: info P3 + 2 Picks + 2 Clarity (Clarity's 2 are in
`../vonguul-clarity/TIKTOK-POSTS.md`). The info post carries "AI-generated content" ON (switch read as checked by JS after the click and seen
on a screenshot). The home gym video carries the day's Picks voiceover ("Arthur", 161 credits, 12.1 s video); Picks videos rendered `--bg none`
(motion-plain, AI switch read as off by JS under "Show more" before every post). No TikTok sound added, Now / Everyone. No pop-ups after
upload; every upload landed first time ("A video you were editing wasn't saved" banner left alone). One hashtag (#homegym) was dropped while
typing and re-added at the end; editor innerText read back before every post. All 5 listed once in TikTok Studio's content list (Posts 500 -> 505,
Drafts 0). Account confirmed as @offbahrvonguul (passport account-info username). The home gym and info videos also went to Pinterest
(batches 179, 180).
Next oldest Picks TikToks: pots and pans (2026-11-16), then the 2026-11-17 round (kitchen knives, holiday travel, winter gear) onward.

| Article | Title (first line) | Status | Format |
|---|---|---|---|
| freezer-organization-ideas.md (info post P3) | "Frozen food doesn't spoil. It fades." | posted 2026-12-07 | info-ai (AI label on) |
| home-gym-equipment-for-small-spaces.md | "One pair of dumbbells can replace a whole rack." | posted 2026-12-07 | motion-plain+voice |
| spice-rack-organization-ideas.md | "Can't tell cumin from coriander? Label the jars first." | posted 2026-12-07 | motion-plain |

## Daily round 2026-12-08 (repeats, oldest TikTok first: pots and pans, then the 2026-11-17 round)

Scheduled 1:00 PM run (Tuesday, no informational post). 5 posts: 3 Picks + 2 Clarity (Clarity's 2 are in `../vonguul-clarity/TIKTOK-POSTS.md`).
The pots and pans video carries the day's Picks voiceover ("Arthur", 148 credits, 11.3 s video); Picks videos rendered `--bg none` (motion-plain,
AI switch read as off by JS under "Show more" before every post). No TikTok sound added, Now / Everyone. No pop-ups after upload ("A video you
were editing wasn't saved" banner left alone). The first pots and pans `file_upload` reported a lost connection and had not landed (screenshot
showed the empty upload page); the retry worked. Editor innerText read back before every post (all 5 hashtags kept). All 5 listed once in TikTok
Studio's content list (Posts 505 -> 510, Drafts 0). Account confirmed as @offbahrvonguul (passport account-info username). The pots and pans video
also went to Pinterest (batch 183).
Next oldest Picks TikToks: winter gear (2026-11-17), then the 2026-11-18 round onward.

| Article | Title (first line) | Status | Format |
|---|---|---|---|
| pots-and-pans-organization-and-cookware-guide.md | "Stacked pans? The one you want is always at the bottom." | posted 2026-12-08 | motion-plain+voice |
| kitchen-knives-and-knife-storage-guide.md | "One good chef's knife beats a block full of knives nobody uses." | posted 2026-12-08 | motion-plain |
| holiday-travel-packing-luggage-guide.md | "Packing cubes don't make clothes smaller. They turn a suitcase into drawers." | posted 2026-12-08 | motion-plain |

## Daily round 2026-12-09 (Wednesday: informational post C3 + repeats, oldest TikTok first: winter gear, then the 2026-11-18 round)

Scheduled 1:00 PM run. 5 posts: 3 Picks + 2 Clarity (Clarity's 2, including informational post C3, are in `../vonguul-clarity/TIKTOK-POSTS.md`).
The winter gear video carries the day's Picks voiceover ("Arthur", 159 credits, 12.0 s video); Picks videos rendered `--bg none` (motion-plain,
AI switch read as off by JS under "Show more" before every post). No TikTok sound added, Now / Everyone. No pop-ups after upload ("A video you
were editing wasn't saved" banner left alone). Editor innerText read back before every post (all 5 hashtags kept). All 5 listed once in TikTok
Studio's content list (Posts 510 -> 515, Drafts 0). Account confirmed as @offbahrvonguul (passport account-info username).
Thanksgiving (2026-11-18) was skipped as out of season; winter car was re-rendered with a new headline (ice melt) because its last TikTok used
the roof-snow angle. The Picks pins today were kitchen knives and holiday travel (batches 184-185), not these videos.
Next oldest Picks TikToks: Thanksgiving (2026-11-18, seasonal; consider skipping until next fall), then the 2026-11-19 round (laundry, under
sink, craft room) onward.

| Article | Title (first line) | Status | Format |
|---|---|---|---|
| winter-gear-storage-ideas.md | "Wet boots on a tray are still wet in the morning." | posted 2026-12-09 | motion-plain+voice |
| winter-car-driveway-snow-tools.md | "Rock salt can pit your concrete." | posted 2026-12-09 | motion-plain |
| air-fryers-by-household-size.md | "A single layer crisps better than a bigger basket piled high." | posted 2026-12-09 | motion-plain |

## Daily round 2026-12-10 (Thursday: Movement video + repeats, oldest TikTok first: the 2026-11-19 round)

Scheduled 1:00 PM run. 5 posts: the Movement video (theme 2), 2 Picks and 2 Clarity (Clarity's 2 are in `../vonguul-clarity/TIKTOK-POSTS.md`).
**No voiceovers today:** ElevenLabs had 18,796 credits left this month, under the 20,000 floor, so every video carries the music bed only.
Thanksgiving (2026-11-18) skipped again as out of season. Picks videos rendered `--bg none` (motion-plain, AI switch seen off under "Show more"
before posting). The Movement video (`movement-2.mp4`, 8.0 s, Alignment Zone soundscape) has "AI-generated content" switched ON (read as on by
JS, confirmed on a screenshot); caption from MOVEMENT-POSTS.md with the 5 Movement hashtags. No TikTok sound added, Now / Everyone. No pop-ups
after upload ("A video you were editing wasn't saved" banner left alone). Editor innerText read back before every post (all 5 hashtags kept).
All 5 listed once in TikTok Studio's content list (Posts 518 -> 523, Drafts 0). Account confirmed as @offbahrvonguul (passport account-info username).
Next oldest Picks TikToks: craft room (2026-11-19), then the 2026-11-20 round onward (Thanksgiving still skipped).

| Article | Title (first line) | Status | Format |
|---|---|---|---|
| Movement theme 2 (Mindset) | "We don't care about your religion, your politics or your affiliations. We care about your mindset." | posted 2026-12-10 | movement-ai (AI label on) |
| laundry-room-organization-ideas.md | "A drying rack you only use some days shouldn't live on the floor." | posted 2026-12-10 | motion-plain |
| under-sink-organization-ideas.md | "Under the sink, a small leak damages the cabinet floor first." | posted 2026-12-10 | motion-plain |

## Daily round 2026-12-11 (Friday: repeats, oldest TikTok first: craft room, then the 2026-11-20 round; informational post skipped)

Scheduled 1:00 PM run. 5 posts: 3 Picks + 2 Clarity (Clarity's 2 are in `../vonguul-clarity/TIKTOK-POSTS.md`).
**No voiceovers and no informational post today:** ElevenLabs had 18,725 credits left this month, under the 20,000 floor, so every video
carries the music bed only and the Friday info post (which needs an ElevenLabs image) was skipped; all 5 slots went to article videos.
Thanksgiving (2026-11-18) still skipped as out of season. Picks videos rendered `--bg none` (motion-plain, AI switch seen off under "Show more"
before every post). No TikTok sound added, Now / Everyone. No pop-ups after upload ("A video you were editing wasn't saved" banner left alone).
Editor innerText read back before every post (all 5 hashtags kept). All 5 listed once in TikTok Studio's content list (Posts 523 -> 527,
Drafts 0). Account confirmed as @offbahrvonguul (passport account-info username).
Next oldest Picks TikToks: the 2026-11-21 round (stocking stuffers, linen closet, nursery) onward (Thanksgiving still skipped).

| Article | Title (first line) | Status | Format |
|---|---|---|---|
| craft-room-organization-ideas.md | "Half-finished projects are what make a craft room look messy." | posted 2026-12-11 | motion-plain |
| home-office-organization-ideas.md | "Most desk clutter you notice is the cable tangle under the desk." | posted 2026-12-11 | motion-plain |
| small-bathroom-storage-ideas.md | "The wall above the toilet is free storage in a small bathroom." | posted 2026-12-11 | motion-plain |

## Daily round 2026-12-13 (Sunday: repeats, oldest TikTok first: the 2026-11-21 round)

Scheduled 1:00 PM run (no 2026-12-12 round was run). 5 posts: 3 Picks + 2 Clarity (Clarity's 2 are in `../vonguul-clarity/TIKTOK-POSTS.md`).
**No voiceovers today:** ElevenLabs had 18,725 credits left this month, under the 20,000 floor, so every video carries the music bed only.
Picks videos rendered `--bg none` (motion-plain, AI switch seen off under "Show more" before every post). No TikTok sound added, Now / Everyone.
No pop-ups after upload ("A video you were editing wasn't saved" banner left alone). Editor innerText read back before every post (all 5 hashtags
kept). All 5 listed once in TikTok Studio's content list (Posts 529 -> 534, Drafts 0; 529 includes the 12-13 Alignment Zone post from the AZ
rotation). Account confirmed as @offbahrvonguul (passport account-info username). Post button at (364,700) after scrolling.
Next oldest Picks TikToks: the 2026-11-22 round onward (Thanksgiving still skipped).

| Article | Title (first line) | Status | Format |
|---|---|---|---|
| stocking-stuffers-that-organize.md | "Necklaces tangled after every trip? Gift a travel case." | posted 2026-12-13 | motion-plain |
| linen-closet-organization-ideas.md | "A dark top shelf is where linens get forgotten." | posted 2026-12-13 | motion-plain |
| nursery-organization-ideas.md | "Stuffed animals can't be binned. Hang them in a corner." | posted 2026-12-13 | motion-plain |

## Daily round 2026-12-14 (Monday: repeats, oldest TikTok first: the 2026-11-22 round)

Scheduled 1:00 PM run. 5 posts: 3 Picks + 2 Clarity (Clarity's 2 are in `../vonguul-clarity/TIKTOK-POSTS.md`).
**No info post today:** INFO-POSTS.md has no verified topics left (queue empty since C3, 12-09), so a regular video took its slot.
**No voiceovers today:** ElevenLabs had 18,725 credits left this month (unchanged since 12-11), under the 20,000 floor, so every video carries the
music bed only. Picks videos rendered `--bg none` (motion-plain, AI switch read as off before every post). No TikTok sound added, Now / Everyone.
No pop-ups after upload. Editor innerText read back before every post (all 5 hashtags kept). All 5 listed once in TikTok Studio's content list
(Posts 534 -> 539, Drafts 0). Account confirmed as @offbahrvonguul (passport account-info username). Post button at (364,701) after scrolling.
Next oldest Picks TikToks: the 2026-11-23 round (food storage, cleaning supplies, under-bed) onward (Thanksgiving still skipped).

| Article | Title (first line) | Status | Format |
|---|---|---|---|
| dorm-room-organization-ideas.md | "Dorm closet is one rod? Hang six shelves from it." | posted 2026-12-14 | motion-plain |
| home-gym-organization-ideas.md | "Weight plates on the floor? Hang them on the wall." | posted 2026-12-14 | motion-plain |
| jewelry-organization-ideas.md | "No dividers? Your jewelry drawer is one big tangle." | posted 2026-12-14 | motion-plain |

## Daily round 2026-12-15 (Tuesday: Movement video + repeats, oldest TikTok first: the 2026-11-23 round)

Scheduled 1:00 PM run. 5 posts: the Movement video (theme 3, logged in `MOVEMENT-POSTS.md`, AI-generated content ON, seen on before posting) + 2 Picks
+ 2 Clarity (Clarity's 2 are in `../vonguul-clarity/TIKTOK-POSTS.md`). The Movement video took the third Picks slot, so under-bed waits for the next run.
**No voiceovers today:** ElevenLabs had 18,725 credits left this month (unchanged), under the 20,000 floor, so every video carries the music bed only.
Picks videos rendered `--bg none` (motion-plain, AI switch seen off before posting). No TikTok sound added, Now / Everyone. No pop-ups after upload
(the upload page showed an old "A video you were editing wasn't saved" banner; left alone). Editor innerText read back before every post (all 5
hashtags kept). All 5 listed once in TikTok Studio's content list (Posts 541 -> 546, Drafts 0). Account confirmed as @offbahrvonguul (passport
account-info username). Post button at (364,700) after scrolling to it.
Next oldest Picks TikToks: under-bed (2026-11-23), then the 2026-11-24 round onward (Thanksgiving still skipped).

| Article | Title (first line) | Status | Format |
|---|---|---|---|
| food-storage-container-organization-ideas.md | "Mismatched containers are the real reason the cabinet is a mess." | posted 2026-12-15 | motion-plain |
| cleaning-supplies-closet-organization-ideas.md | "The back of the closet door is the space nobody uses." | posted 2026-12-15 | motion-plain |
| Vonguul Movement theme 3 (not an article) | "Administration. Technology. Education. Private Security. Medicine." | posted 2026-12-15 | movement-ai (AI label on) |

## Daily round 2026-12-16 (Wednesday: repeats, oldest TikTok first: under-bed, then the 2026-11-24 round)

Scheduled 1:00 PM run. 5 posts: 3 Picks + 2 Clarity (Clarity's 2 are in `../vonguul-clarity/TIKTOK-POSTS.md`).
**No info post today:** INFO-POSTS.md still has no verified topics, so a regular video took its slot.
**No voiceovers today:** ElevenLabs had 18,725 credits left this month (unchanged), under the 20,000 floor, so every video carries the music bed only.
Picks videos rendered `--bg none` (motion-plain, AI switch read as off before every post). No TikTok sound added, Now / Everyone. No pop-ups after
upload (the old "A video you were editing wasn't saved" banner was still there; left alone). Editor innerText read back before every post (all 5
hashtags kept). All 5 listed once in TikTok Studio's content list (Posts 548 -> 553, Drafts 0). Account confirmed as @offbahrvonguul (passport
account-info username). Post button at (364,700) after scrolling to it.
Next oldest Picks TikToks: junk drawer (2026-11-24), then the 2026-11-25 round onward (Thanksgiving still skipped).

| Article | Title (first line) | Status | Format |
|---|---|---|---|
| under-bed-storage-organization-ideas.md | "Under the bed is where dust collects. Latch what you keep there." | posted 2026-12-16 | motion-plain |
| sock-drawer-organization-ideas.md | "Drawer organizers creep every time it opens. Line it first." | posted 2026-12-16 | motion-plain |
| cord-cable-management-ideas.md | "Get cords off the floor before you bundle them." | posted 2026-12-16 | motion-plain |

## Daily round 2026-12-17 (Thursday: Movement video + repeats, oldest TikTok first: junk drawer, then the 2026-11-25 round)

Scheduled 1:00 PM run. 5 posts: the Movement video (theme 4, logged in `MOVEMENT-POSTS.md`, AI-generated content ON, zoomed on before posting) + 2 Picks
+ 2 Clarity (Clarity's 2 are in `../vonguul-clarity/TIKTOK-POSTS.md`). The Movement video took the third Picks slot.
**No voiceovers today:** ElevenLabs had 18,725 credits left this month (unchanged), under the 20,000 floor, so every video carries the music bed only.
Picks videos rendered `--bg none` (motion-plain, AI switch seen off before posting). No TikTok sound added, Now / Everyone. No pop-ups after upload (the
old "A video you were editing wasn't saved" banner was still there; left alone). Editor innerText read back before every post (all 5 hashtags kept). All
5 listed once in TikTok Studio's content list (Posts 559 afterwards, Drafts 0). Account confirmed as @offbahrvonguul (passport account-info username).
Post button at (364,700) after scrolling to it.
Next oldest Picks TikToks: wine/bar cart and shoe storage (2026-11-25), then the 2026-11-26 round onward (Thanksgiving still skipped).

| Article | Title (first line) | Status | Format |
|---|---|---|---|
| junk-drawer-organization-ideas.md | "Long items get lost in square bins. Give them slots." | posted 2026-12-17 | motion-plain |
| coat-closet-organization-ideas.md | "Thin hangers drop winter coats on the floor. Swap them all." | posted 2026-12-17 | motion-plain |
| Vonguul Movement theme 4 (not an article) | "Everyone is tested. Even the founders." | posted 2026-12-17 | movement-ai (AI label on) |

## Daily round 2026-12-18 (Friday: repeats, oldest TikTok first: wine/bar cart and shoe storage, then the 2026-11-26 round)

Scheduled 1:00 PM run. 5 posts: 3 Picks + 2 Clarity (Clarity's 2 are in `../vonguul-clarity/TIKTOK-POSTS.md`).
**No info post today:** INFO-POSTS.md still has no verified topics, so a regular video took its slot.
**No voiceovers today:** ElevenLabs had only 1,186 credits left this month (down from 18,725; used elsewhere), under the 20,000 floor, so every video
carries the music bed only. Picks videos rendered `--bg none` (motion-plain, AI switch seen off before every post). No TikTok sound added, Now / Everyone.
No pop-ups after upload (the old "A video you were editing wasn't saved" banner was still there; left alone). The shoe storage `file_upload` lost its
connection once; a screenshot showed it had not landed, so it was uploaded again (one post). Editor innerText read back before every post (all 5
hashtags kept). All 5 listed once in TikTok Studio's content list (Posts 559 -> 564, Drafts 0). Account confirmed as @offbahrvonguul (passport
account-info username). Post button at (364,701) after scrolling to it.
Next oldest Picks TikToks: freezer and coffee bar (2026-11-26), then the 2026-11-27 round onward (Thanksgiving still skipped).

| Article | Title (first line) | Status | Format |
|---|---|---|---|
| wine-bar-cart-organization-ideas.md | "Stemmed glasses standing up? Hang them stem-down." | posted 2026-12-18 | motion-plain |
| shoe-storage-organization-ideas.md | "Empty air above your shoes? Stack a second pair." | posted 2026-12-18 | motion-plain |
| refrigerator-organization-ideas.md | "Cans are the one thing in a fridge that rolls." | posted 2026-12-18 | motion-plain |

## Daily round 2026-12-19 (Saturday: Movement video + repeats, oldest TikTok first: freezer and coffee bar)

Scheduled 1:00 PM run. 5 posts: 2 Picks + the Movement video (theme 5) + 2 Clarity (Clarity's 2 are in `../vonguul-clarity/TIKTOK-POSTS.md`).
**No voiceovers today:** ElevenLabs had only 1,186 credits left this month (unchanged), under the 20,000 floor, so every video carries the music bed
only. Picks videos rendered `--bg none` (motion-plain, AI switch read as off before posting). Movement video: AI-generated content switched ON and read
back as on. No TikTok sound added, Now / Everyone. No pop-ups after upload (the old "A video you were editing wasn't saved" banner was still there; left
alone). Two `file_upload` calls (coffee bar, Akashic) lost their connection; screenshots showed they had not landed, so each was uploaded again (one
post each). Editor innerText read back before every post (all 5 hashtags kept). All 5 listed once in TikTok Studio's content list (Posts 564 -> 569,
Drafts 0). Account confirmed as @offbahrvonguul (passport account-info username). Post button at (364,701) after scrolling to it.
Next oldest Picks TikToks: the 2026-11-27 round onward (Thanksgiving still skipped).

| Article | Title (first line) | Status | Format |
|---|---|---|---|
| freezer-organization-ideas.md | "Chest or upright? Freezers fail in opposite ways." | posted 2026-12-19 | motion-plain |
| coffee-bar-station-organization-ideas.md | "Your coffee station is really four jobs in one spot." | posted 2026-12-19 | motion-plain |
| Vonguul Movement theme 5 (not an article) | "Not just another community. A culture designed to thrive." | posted 2026-12-19 | movement-ai (AI label on) |

## Daily round 2026-12-20 (Sunday: repeats, oldest TikTok first: the 2026-11-27/28 rounds)

Scheduled 1:00 PM run. 5 posts: 3 Picks + 2 Clarity (Clarity's 2 are in `../vonguul-clarity/TIKTOK-POSTS.md`). **No voiceovers today:** ElevenLabs had
only 1,186 credits left this month (unchanged; resets about 2026-12-25), under the 20,000 floor, so every video carries the music bed only. Picks videos
rendered `--bg none` (motion-plain); the AI-generated content switch was read as off by JS before each post. No TikTok sound added, Now / Everyone. No
pop-ups after upload; every `file_upload` landed first time. Description innerText read back before every post (all 5 hashtags kept); the pet caption was
retyped once to match the article's wording. Post clicked by `find` ref after `scroll_to`. All 5 listed once in TikTok Studio's content list (Posts 570 ->
575, Drafts 0; one Alignment Zone post from another routine also appeared today). Account confirmed as @offbahrvonguul (passport account-info username).
Next oldest Picks TikToks: iPhone cases, board games (2026-11-28), then the 2026-11-29 round onward (Thanksgiving still skipped).

| Article | Title (first line) | Status | Format |
|---|---|---|---|
| makeup-vanity-organization-ideas.md | "A pile of palettes hides all but the top one." | posted 2026-12-20 | motion-plain |
| holiday-seasonal-decor-storage-ideas.md | "Ornaments chip by touching, not by the box." | posted 2026-12-20 | motion-plain |
| pet-supplies-organization-ideas.md | "A chip-clipped treat bag goes stale fast." | posted 2026-12-20 | motion-plain |

## Daily round 2026-12-21 (Monday: repeats, oldest TikTok first: iPhone cases, board games, then the 2026-11-29 round)

Scheduled 1:00 PM run. 5 posts: 3 Picks + 2 Clarity (Clarity's 2 are in `../vonguul-clarity/TIKTOK-POSTS.md`).
**No info post today:** INFO-POSTS.md still has no verified topics, so a regular video took its slot. **No voiceovers today:** ElevenLabs had only
1,157 credits left this month (resets about 2026-12-25), under the 20,000 floor, so every video carries the music bed only. Picks videos rendered
`--bg none` (motion-plain); the AI-generated content switch was read as off by JS before each post. No TikTok sound added, Now / Everyone. No pop-ups
after upload; every `file_upload` landed first time. Description innerText read back before every post (all 5 hashtags kept on all 5, each typed
separately with a 2 s pause). Post clicked by `find` ref after `scroll_to`. All 5 listed once in TikTok Studio's content list (Posts 575 -> 580,
Drafts 0). Account confirmed as @offbahrvonguul (passport account-info username).
Next oldest Picks TikToks: recycling and water bottle (2026-11-29), then the 2026-11-30 round onward (Thanksgiving still skipped).

| Article | Title (first line) | Status | Format |
|---|---|---|---|
| iphone-15-pro-max-cases.md | "A 16 Pro Max case won't fit a 15 Pro Max. Check the listing." | posted 2026-12-21 | motion-plain |
| board-game-puzzle-storage-ideas.md | "Loose tokens outlive sandwich bags. Give them trays." | posted 2026-12-21 | motion-plain |
| gift-ideas-for-people-who-love-organizing.md | "New driver on your list? A tire inflator gets used, not stored." | posted 2026-12-21 | motion-plain |

## Daily round 2026-12-22 (Tuesday: Movement video + repeats, oldest TikTok first: recycling and water bottle)

Scheduled 1:00 PM run. 5 posts: the Movement video (theme 6, AI-generated content ON, seen on before posting) + 2 Picks + 2 Clarity (Clarity's 2 are in
`../vonguul-clarity/TIKTOK-POSTS.md`). **No voiceovers today:** ElevenLabs had only 1,098 credits left this month (resets about 2026-12-25), under the
20,000 floor, so every video carries the music bed only. Picks videos rendered `--bg none` (motion-plain, AI switch seen off under "Show more" before each
post). No TikTok sound added, Now / Everyone. No pop-ups after upload; every `file_upload` landed first time (file input was `ref_99` on every load).
Description innerText read back before every post (all 5 hashtags kept). Post button at (364,702) after scrolling. All 5 listed once in TikTok Studio's
content list as "Everyone" (Posts 587, Drafts 0). Account confirmed as @offbahrvonguul (passport account-info username).
Next oldest Picks TikToks: the 2026-11-30 round (bookshelf, digital privacy, indoor growing) onward (Thanksgiving still skipped).

| Article | Title (first line) | Status | Format |
|---|---|---|---|
| recycling-trash-bin-organization-ideas.md | "No cabinet space? Give recycling a corner instead." | posted 2026-12-22 | motion-plain |
| water-bottle-tumbler-organization-ideas.md | "Too many straws? Use the inside of the cabinet door." | posted 2026-12-22 | motion-plain |
| Vonguul Movement theme 6 (not an article) | "We are creating leaders, not workers who can only follow instruction." | posted 2026-12-22 | movement-ai (AI label on) |

## Daily round 2026-12-23 (Wednesday: repeats, oldest TikTok first: the 2026-11-30 round)

Scheduled 1:00 PM run. 5 posts: 3 Picks + 2 Clarity (Clarity's 2 are in `../vonguul-clarity/TIKTOK-POSTS.md`).
**No info post today:** INFO-POSTS.md still has no verified topics, so a regular video took its slot. **No voiceovers today:** ElevenLabs had only
1,087 credits left this month (resets about 2026-12-25), under the 20,000 floor, so every video carries the music bed only. Picks videos rendered
`--bg none` (motion-plain, AI switch seen off under "Show more" before each post). No TikTok sound added, Now / Everyone. No pop-ups after upload;
every `file_upload` landed first time (file input `ref_99`, "Show more" `ref_198` on every load). Description innerText read back before every post (all
5 hashtags kept). Post button at (364,702) after scrolling. All 5 listed once in TikTok Studio's content list (Posts 593, Drafts 0; oracle cards still
"Content under review" at check time). Account confirmed as @offbahrvonguul (passport account-info username).
Next oldest Picks TikToks: the 2026-12-01 round (garage, small pantry, small bedroom closet) onward (Thanksgiving still skipped).

| Article | Title (first line) | Status | Format |
|---|---|---|---|
| bookshelf-home-library-organization-ideas.md | "Even a two-thirds-full shelf lets books lean and warp." | posted 2026-12-23 | motion-plain |
| digital-privacy-security-essentials.md | "The webcam light isn't proof the camera is off." | posted 2026-12-23 | motion-plain |
| indoor-growing-systems-guide.md | "Water garden stalled? Check the pH first." | posted 2026-12-23 | motion-plain |

## Daily round 2026-12-24 (Thursday: Movement video + repeats, oldest TikTok first: garage, small pantry)

Scheduled 1:00 PM run. 5 posts: the Movement video (theme 7, AI-generated content ON, seen on before posting) + 2 Picks + 2 Clarity (Clarity's 2 are in
`../vonguul-clarity/TIKTOK-POSTS.md`). **No voiceovers today:** ElevenLabs had only 1,087 credits left this month (unchanged), under the 20,000 floor,
so every video carries the music bed only. Picks videos rendered `--bg none` (motion-plain, AI switch seen off under "Show more" before each post). The
videos show the first 4 products in the article, so pick a headline about one of those (pantry was re-rendered for this). No TikTok sound added, Now /
Everyone. No pop-ups after upload; every `file_upload` landed first time (file input `ref_99`). Description innerText read back before every post (all 5
hashtags kept). Post button at (364,702) after scrolling. A new post can take a minute to show in the list. All 5 listed once in TikTok Studio's content
list as "Everyone" (Posts 598, Drafts 0). Account confirmed as @offbahrvonguul (passport account-info username). "Show more" also says the account is
limited to viewers aged 18 and older (Audience control, an account setting in the mobile app); left alone, reported to the owner.
Next oldest Picks TikToks: small bedroom closet (2026-12-01), then the 2026-12-02 round (kitchen counter, entryway) onward (Thanksgiving still skipped).

| Article | Title (first line) | Status | Format |
|---|---|---|---|
| Vonguul Movement theme 7 (not an article) | "From a negative place, that the people made great." | posted 2026-12-24 | movement-ai (AI label on) |
| garage-organization-ideas.md | "Four bikes, almost no floor. Hang them flat on the wall." | posted 2026-12-24 | motion-plain |
| small-pantry-organization-ideas.md | "Short cans, tall shelf? A riser doubles the surface." | posted 2026-12-24 | motion-plain |

## Daily round 2026-12-25 (Friday: repeats, oldest TikTok first: small bedroom closet, then the 2026-12-02 round)

Scheduled 1:00 PM run. 5 posts: 3 Picks + 2 Clarity (Clarity's 2 are in `../vonguul-clarity/TIKTOK-POSTS.md`). **No info post today:** INFO-POSTS.md
still has no verified topics, so a regular video took its slot. **No voiceovers today:** ElevenLabs still showed 1,087 credits left at 1:15 PM, although
its own reset time was 1:08 PM, so every video carries the music bed only. Picks videos rendered `--bg none` (motion-plain, AI switch seen off under "Show
more" before each post). No TikTok sound added, Now / Everyone. The old "A video you were editing wasn't saved" banner was left alone. The first entryway
`file_upload` lost its connection and had not landed; a second try worked. Description innerText read back before every post (all 5 hashtags kept). Post
button at (364,702) after scrolling. All 5 listed once in TikTok Studio's content list as "Everyone" (Posts 603, Drafts 0). Account confirmed as
@offbahrvonguul (passport account-info username).
Next oldest Picks TikToks: kids' toy room (2026-11-20, missed by the December rotation), then the 2026-12-03 round (home office upgrade, espresso, robot
vacuum) onward (Thanksgiving still skipped).

| Article | Title (first line) | Status | Format |
|---|---|---|---|
| kitchen-counter-organization-ideas.md | "Cutting boards leaning on the backsplash? Stand them in a rack." | posted 2026-12-25 | motion-plain |
| entryway-organization-ideas.md | "Make putting shoes away as fast as kicking them off." | posted 2026-12-25 | motion-plain |
| small-bedroom-closet-organization-ideas.md | "Still digging through a pile on the closet floor?" | posted 2026-12-25 | motion-plain |

## Daily round 2026-12-26 (Saturday, reduced quota: Movement video + 1 Picks + 1 Clarity, searched topics)

Scheduled 1:00 PM run. 3 posts: the Movement video (theme 8, AI-generated content ON, seen on before posting) + 1 Picks + 1 Clarity (in
`../vonguul-clarity/TIKTOK-POSTS.md`). First round picked by what people search for (small spaces, birth charts), with the searched words first in the
caption and headline. **Voiceovers are back:** ElevenLabs had 24,845 credits left before the run and 24,689 after (Picks "Arthur" 79, Clarity "Dallin" 77).
Picks video rendered `--bg none` (AI switch seen off before posting). No TikTok sound added, Now / Everyone. No pop-ups; every `file_upload` landed first
time (file input `ref_99`). Description innerText read back before every post (all 5 hashtags kept). All 3 listed once in TikTok Studio's content list
(Posts 608, Drafts 0). Account confirmed as @offbahrvonguul (passport account-info username).

| Article | Title (first line) | Status | Format |
|---|---|---|---|
| Vonguul Movement theme 8 (not an article) | "Hear first when testing opens." | posted 2026-12-26 | movement-ai (AI label on) |
| small-bathroom-storage-ideas.md | "Small bathroom storage: start under the sink." | posted 2026-12-26 | motion-plain+voice |

## Daily round 2026-12-27 (Sunday, reduced quota: 1 Picks + 1 Clarity, searched topics)

Scheduled 1:00 PM run. 2 posts: 1 Picks (linen closet, searched topic: closets) + 1 Clarity (in `../vonguul-clarity/TIKTOK-POSTS.md`). ElevenLabs had 24,655
credits left before the run; the two voiceovers cost 162 (Picks "Arthur" 84, Clarity "Dallin" 78). Picks video 13.3 s, rendered `--bg none` (AI switch seen
off under "Show more" before posting). No TikTok sound added, Now / Everyone. No pop-ups; both uploads landed first time (file input `ref_99`, "Show more"
`ref_201`). Description innerText read back before both posts (all 5 hashtags kept). Both listed once in TikTok Studio's content list. Account confirmed as
@offbahrvonguul (passport account-info username).

| Article | Title (first line) | Status | Format |
|---|---|---|---|
| linen-closet-organization-ideas.md | "How to organize a linen closet so the towel stacks don't topple." | posted 2026-12-27 | motion-plain+voice |

## Daily round 2026-12-28 (Monday, reduced quota: 1 Picks + 1 Clarity, searched topics)

Scheduled 1:00 PM run. 2 posts: 1 Picks (baking sheets, searched topic) + 1 Clarity (in `../vonguul-clarity/TIKTOK-POSTS.md`). No informational post
(queue empty). **Weekly search check (last 7 days, 1.4K views, 19.4% from search):** "dom's closet shelf solution" 18%, "pendulum" 6.2%, "Rune Symbols"
4.1%, "pull out baking sheet holder" 2.1%, "kabbalah" 1.5%. ElevenLabs had 24,493 credits left before the run and 24,338 after (Picks "Arthur" 79,
Clarity "Dallin" 76). Picks video 11.2 s, rendered `--bg none` (AI switch seen off under "Show more" before posting). No TikTok sound added, Now /
Everyone. No pop-ups; both uploads landed first time (file input `ref_90`, "Show more" `ref_191`). The old "A video you were editing wasn't saved" banner
was opened once to see what it holds (still the `sample-humidifier` test clip); not posted or discarded, and the uploads were done in a new tab. Description
innerText read back before both posts (all 5 hashtags kept). Both listed once in TikTok Studio's content list. Account confirmed as @offbahrvonguul.

| Article | Title (first line) | Status | Format |
|---|---|---|---|
| baking-supplies-bakeware-organization-ideas.md | "Need a baking sheet holder? Stand your pans up, don't stack them." | posted 2026-12-28 | motion-plain+voice |

## Daily round 2026-12-29 (Tuesday, reduced quota: Movement video + 1 Picks + 1 Clarity)

Scheduled 1:00 PM run. 3 posts: the Movement video (theme 9, AI-generated content ON, seen on before posting) + 1 Picks + 1 Clarity (in
`../vonguul-clarity/TIKTOK-POSTS.md`). Kids' toy room was the oldest Picks TikTok (2026-11-20, missed by the December rotation) and fits the days after
Christmas. ElevenLabs had 134,338 credits left before the run and 134,188 after (150 in all: Picks "Arthur" 67, Clarity "Dallin" 83). Picks video 11.9 s,
rendered `--bg none` (AI switch seen off under "Show more" before posting). No TikTok sound added, Now / Everyone. No pop-ups. The first Movement
`file_upload` lost its connection and had not landed; the second try worked (file input `ref_99`). Description innerText read back before every post (all 5
hashtags kept). All 3 listed once in TikTok Studio's content list (Posts 620, Drafts 0). Account confirmed as @offbahrvonguul (passport account-info username).

| Article | Title (first line) | Status | Format |
|---|---|---|---|
| Vonguul Movement theme 9 (not an article) | "Join the conversation on the Vonguul Discord." | posted 2026-12-29 | movement-ai (AI label on) |
| kids-toy-room-organization-ideas.md | "Toy storage ideas: open bins beat folding and stacking." | posted 2026-12-29 | motion-plain+voice |

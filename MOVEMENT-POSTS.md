# Vonguul Movement posts (Threads, @offbahr)

Owner-approved 2026-12-09: two or three Movement posts a week from the owner's own Threads account,
each pointing to https://vonguul.com, to grow the Vonguul newsletter list. Posted by the task
`vonguul-daily-social` ("Vonguul Movement posts") on **Tuesday, Thursday and Saturday** (one post each).

## Rules

- Use only the approved messages below. They come from the owner's own words on vonguul.com.
  Never add facts, numbers, dates or promises.
- Voice: first person, plain and direct, the owner speaking for Vonguul. Normal capitalization is fine
  for the rule itself. Under 400 characters. End with `https://vonguul.com`.
- Never post the same text twice. Rotate themes so the same theme never appears two posts in a row.
  Use a fresh angle each time (a different sentence from the theme, or a question to the reader).
- Threads topic: `Community`.
- NEVER post about:
  - Vonguul Picks, Vonguul Clarity, Amazon, product guides or shopping links (stopped by the owner, 2026-12-29);
  - how the test works (anything beyond "everyone is tested, even the founders" and "testing isn't open
    to the public yet"; the testing process is private);
  - money, sharing proceeds, profits, returns, investing or trading;
  - G&B Taxes' finances, partners' names, or anything about individual members;
  - game nights, room codes, private links, or any Discord server other than the Vonguul server (the owner
    will add those later alongside other approved community servers). The Vonguul Discord invites ARE
    allowed since 2026-12-09 (theme 9). Use the tracked link for each platform (see theme 9);
  - religion or politics as topics to argue (only "we don't care about your religion or politics").
- No hashtags, no replies, no DMs, no tagging people.

## Themes (approved messages)

1. **The one rule.** "Do not impose yourself onto others without their consent." It is the only rule
   required of every member. There are other rule-like suggestions, but this is the one we require.
2. **Mindset, not demographics.** "We do not discriminate against anyone for anything other than your
   mindset. We do not care about your religion, your politics, your affiliations." As long as you can follow
   the one rule, with the betterment of society at the forefront, we will accept you.
3. **Five pillars.** A structured approach to Administration, Technology, Education, Private Security and
   Medicine is the key to an economical system designed for our growth and development. One pillar per post
   is a good angle.
4. **Everyone is tested.** You cannot join by simply expressing a desire to be a part. Everyone is tested,
   even the founding individuals. Future generations will be tested through a coming of age ceremony.
   Testing isn't open to the public yet: subscribe at vonguul.com to hear when it opens.
5. **A culture, not just a community.** We are creating a culture designed to thrive in an ever-changing
   environment. We have music, art pieces and artists, technological ideas for the advancement of humanity.
6. **Leaders, not workers.** A new approach to education that shows we believe our children are the future.
   We are not creating another group of workers that can only follow instruction; we are creating leaders
   who can take responsibility for the guidance they give.
7. **The name.** To be Vonguulian is to be utterly and completely free. The name originally meant "From a
   negative place, that the people made great." Vonguul, the root, means "From a negative place." Every
   member should remember to leave this place greater than they found it.
8. **Stay connected.** The Vonguul newsletter carries the updates, including when testing opens. No set
   schedule, no spam. Sign up at vonguul.com.
9. **Join the conversation (added 2026-12-09).** The Vonguul Discord is where the community talks: the five
   pillars, business, culture, and The Alignment Zone. **This theme links to the Discord instead of
   vonguul.com, with a tracked invite per platform (2026-12-10) so the weekly scoreboard shows which platform
   brings members:** Threads link `https://discord.gg/zh6F8ZJWEk`; Story link sticker (text `Join the
   Discord`) `https://discord.gg/uXhHBBfkYz`; the TikTok caption says "Discord link at vonguul.com". Never
   use one platform's link on another. Use this theme about once every three weeks, not more.

## Instagram Story (same days, same theme; added 2026-12-09, owner-approved)

After the Threads post, post one Instagram Story for the same theme from `offbahr`. It uses the pre-made
ElevenLabs artwork in `tools/social/movement/theme-<N>.png`. The images were made once on 2026-12-09, so a
Movement Story costs no credits. Never generate new Movement images in the routine.

1. Render the card (Bash timeout 300000). The headline and line come from the table below:
   `python /c/Users/laker/Downloads/vonguul-picks/tools/social/render_info.py vonguul /c/Users/laker/Downloads/vonguul-picks/tools/social/movement/theme-<N>.png <scratchpad>/movement-<N>.mp4 --title "<headline>" --line "<line>" --ai-label`
2. Read `<scratchpad>/movement-<N>.png` and check that the headline is readable and doesn't cover the artwork's
   centre. If it does, re-render with `--title-y 140` (rendering is free).
3. Post the PNG (not the MP4) with the Instagram Stories procedure in DAILY-ROUTINE.md:
   - Share to `offbahr` only.
   - Link sticker URL `https://vonguul.com`, sticker text `Visit vonguul.com`.
   - The card already says "AI-generated image". If Business Suite shows an AI label option, turn it on.

| N | Theme | Headline (`--title`) | Line (`--line`) |
|---|---|---|---|
| 1 | The one rule | Our one rule: do not impose yourself onto others without their consent. | Learn more at vonguul.com |
| 2 | Mindset | We don't care about your religion, your politics or your affiliations. We care about your mindset. | Learn more at vonguul.com |
| 3 | Five pillars | Administration. Technology. Education. Private Security. Medicine. | Learn more at vonguul.com |
| 4 | Everyone is tested | Everyone is tested. Even the founders. | Subscribe at vonguul.com |
| 5 | Culture | Not just another community. A culture designed to thrive. | Learn more at vonguul.com |
| 6 | Leaders | We are creating leaders, not workers who can only follow instruction. | Learn more at vonguul.com |
| 7 | The name | From a negative place, that the people made great. | Learn more at vonguul.com |
| 8 | Stay connected | Hear first when testing opens. | Subscribe at vonguul.com |
| 9 | Join the conversation | Join the conversation on the Vonguul Discord. | Threads: discord.gg/zh6F8ZJWEk; Story: discord.gg/uXhHBBfkYz |

Theme 9 reuses the theme 8 art (`theme-8.png`, the constellation network); there is no `theme-9.png`.

## Discord #movement (same days, same theme; added 2026-12-09, owner-approved)

The same render also posts the card to the read-only **#movement** channel on the Vonguul Discord. Add these two
options to the render command in step 1 above. They are part of the same pre-approved `render_info.py` command,
so they don't need a separate approval:

`--discord-channel 1580170224685027439 --discord-text "**<headline>** <one sentence from the theme's approved message> <https://vonguul.com>"`

- For theme 9 (readers are already in the server), end the text with "Invite someone:
  <https://discord.gg/gySXrzQF3M>" instead (the tracked members invite).
- The script refuses any other channel, and it never mentions anyone.
- It prints `posted to Discord #movement (message <id>)`. Log `yes` in the Discord column. If it fails, carry on
  with the other platforms and report the error.

## TikTok (same days, same theme; added 2026-12-09, owner-approved)

`render_info.py vonguul` also writes `<scratchpad>/movement-<N>.mp4`, an 8-second video with the Grimoire
soundscape from The Alignment Zone (`tools/social/audio/vonguul-bed.mp3`). On Tue/Thu/Sat it is the routine's one TikTok.

Post it with the TikTok procedure in DAILY-ROUTINE.md (@offbahrvonguul):
- Description:
  - first line: the theme's headline;
  - then one sentence from the theme's approved message;
  - then `Learn more at vonguul.com.`;
  - then these 5 hashtags: `#Vonguul #VonguulianMovement #Community #Mindset #Culture`.
- **AI-generated content ON** (under "Show more"), because the background is ElevenLabs art.
- Do not add a TikTok sound.
- Log `yes` in the TikTok column.

## Posted

| Date | Theme | First words (Threads) | Topic | Story | TikTok | Discord |
|---|---|---|---|---|---|---|
| 2026-12-09 | 1 (first #movement post, by hand) | - | - | - | - | yes |
| 2026-12-10 | 2 (Mindset) | "We do not discriminate against anyone for anything other than your mindset..." | Community | yes | yes | yes (message 1580662943014584424) |
| 2026-12-15 | 3 (Five pillars) | "Five pillars: Administration, Technology, Education, Private Security and Medicine. A structured approach to all five..." | Community | yes | yes | yes (message 1582474635155611648) |
| 2026-12-17 | 4 (Everyone is tested) | "You can't join Vonguul just by saying you want to be part of it. Everyone is tested, even the founders..." | Community | yes | yes | yes (message 1583199050583511050) |
| 2026-12-19 | 5 (Culture) | "Vonguul isn't just another community. We're creating a culture designed to thrive in an ever-changing environment..." | Community | yes | yes | unknown: the render's Discord call failed with an SSL error (bad record MAC) while reading Discord's reply, so no message id; it may or may not have posted. Not retried, to avoid a duplicate. Owner to check #movement. |
| 2026-12-22 | 6 (Leaders) | "We believe our children are the future, and that takes a new approach to education..." | Community | yes | yes | yes (message 1585010198798667786) |
| 2026-12-24 | 7 (The name) | "What does the name Vonguulian mean? It originally meant..." | Community | yes | yes | yes (message 1585736257181585429) |
| 2026-12-26 | 8 (Stay connected) | "Testing for Vonguul isn't open to the public yet. If you want to know when it opens..." | Community | yes | yes | yes (message 1586459531787903169) |
| 2026-12-29 | 9 (Join the conversation) | "The Vonguul Discord is where the community talks: the five pillars, business, culture..." (Threads invite link) | Community | yes (Story invite link, "Join the Discord") | yes | yes (message 1587546508025139200, members invite) |
| 2026-12-31 | 1 (The one rule) | "Vonguul has other rule-like suggestions, but only one rule we require of every member..." | Community | yes | yes | yes (message 1588272284135854311) |
| 2027-01-02 | 2 (Mindset) | "If you can follow one rule, with the betterment of society at the forefront, we will accept you..." | Community | yes | yes | yes (message 1588996267361570866) |

2026-12-29 note: the theme 9 card was rendered with the line "Discord link at vonguul.com", because the same render goes to the Story, TikTok and Discord
and no platform may show another platform's tracked invite.

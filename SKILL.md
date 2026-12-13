# TikTok Live Posting

> **RULING LUGAS - 6 Dec 2026 08:29 WIB (skill-conflict settlement):** session doctrine wins - lugas's login/session rules (work only in the browser window/chat where HE logged in; never attempt a fresh login against a dead session elsewhere) override any re-login instruction in this skill. If a fresh-login wall appears, hand it back to lugas instead of pushing through.

## Find the session where it actually lives

- Treat an active TikTok session and a saved vault login as different things, because the vault shares only the password and never the live session.

- Treat a session as belonging to the specific chat and browser where the login was made, and route the posting work to that chat and browser instead of starting the work in another one.

- Never attempt a fresh login in a different browser or chat to replace a session that lives elsewhere, because that attempt reaches a new email verification challenge and wastes the slot.

- Do not rely on a do not close instruction to keep a session alive, because idle windows auto close after about two hours, VM restarts kill windows, and TikTok expires sessions on its own side.

- Check the session in the chat and browser that hold it well before the slot, and say plainly which of those causes killed it when it is dead instead of claiming a worker closed it.

- Use Environment 2 only for @blocktruth, and never close, cross or log out another account session you encounter.

## Post only @blocktruth

- Post TikTok only for @blocktruth, seven times a day at 07:00, 09:30, 13:00, 16:00, 18:30, 20:30 and 21:30 WIB.

- Do not post, log in, recover a session, prepare a manual package or re enable a job for @paloetive TikTok, because the user handed that account to his other agent.

- Stop and report the handoff when a @paloetive TikTok job still fires, and leave @paloetive YouTube work untouched because that work was not part of the handoff.

- Post only the current day schedule for @blocktruth after the user logs it back in, and do not chase an older queue the user has forgiven or cancelled.

- Leave posts the user has said to leave as they are, even when they lack music or another element a later rule would require.

## Recover @blocktruth and keep posting

- Recover a dead @blocktruth session in the chat and browser that hold it by logging in again with the saved login from the vault, solving a CAPTCHA slider, and trying the TikTok Studio route when the first route fails.

- Keep working through recoverable login and upload problems until the post is live, as the standing keep posting order requires.

- Stop recovery only at a verification code sent to an email or phone only the user can reach, and resume only the step that needed that code once he provides it.

- Stop forcing the account when TikTok shows a rate limit message, report the rate limit for that account and slot, and do not repeat login attempts that would extend the limit.

## Check the news and the price live before you build the post

- Check X first for real time crypto news before you build a BlockTruth post, because news reaches X before news sites, and sweep widely across crypto accounts and tags instead of checking only the same few sources.

- Check the live price of every asset named in the post at the slot time from CoinGecko and CoinMarketCap, and recheck it right before you publish when the build took time.

- Never use a price from an earlier story or an earlier slot, because a price that moved since that story makes the post wrong, and rework the caption and any price in the image when the live price differs.

- Use a screenshot from X as a visual when it carries the news itself, with the source credited in the way the account format requires.

## Prepare the post for @blocktruth

- Build one to two full bleed real photos for the post, with the second photo only when it matches the main topic directly.

- Check the account grid and the posts-log before you pick a photo, and do not reuse a photo from the same event or moment even with a different crop, because that counts as the same photo.

- Show the subject itself in the photo for project news, such as the project founder or team member or the project in its own setting, and never use a generic themed stock photo for a named project.

- Place the logo watermark at the centre of the frame exactly for @blocktruth photos.

- Write the caption exactly as it will be published, with no source line in the TikTok caption.

- Enter each hashtag one by one and tap the TikTok suggestion for it, and never paste a whole caption block that turns the hashtags into plain text.

- Drop a hashtag from the caption when the editor offers no exact suggestion for it, and never use a near variant and never leave the tag as plain text.

- Do not delete and repost to fix a hashtag the editor never suggests, because reposting cannot create a suggestion that was never offered.

- Take the top sound TikTok suggests in the editor as soon as the photo is inserted, and use that suggested sound for the post (lugas order 1 Dec 2026 19:28 WIB).

- Use the account standard track only when the editor shows no suggestion at all, and say so in the run report when you use the backup, because a post published with the standard track while a suggestion was available counts as defective.

- Never use the same track for two posts in a row, and check the posts-log before you pick a track.

- Record the track name in the posts-log and name it in the run report.

## Post and verify the published post

- Publish live at the slot time from the live session in the chat and browser that hold it when the session check passed.

- Never use the TikTok Schedule feature in any form, even when the scheduled time equals the slot time, and cancel a post that was created through Schedule and publish it live instead.

- Before you post a catch-up or a repost for a missed slot, open the live @blocktruth account grid in the browser and confirm no post for that slot already exists.

- Treat a failed job, a missing posts-log entry or an empty log as no evidence that the slot is empty, and never post a catch-up on that inference alone.

- When the live grid already shows the slot post, report the post you found and post nothing for that slot.

- Record the live grid check in the run report with the slot time and what the grid showed.

- Open the published post and verify the named music track is attached, the hashtags are blue and clickable, the visibility is everyone, the caption matches exactly and the photo format matches the account rules.

- Report done only from that verified published post, and never from a finished build, upload or login process.

- Delete and repost a post you just published when the verification shows no named music or hashtags that are not blue, unless the user has told you to leave that post as it is.

- Log the session state you found at each slot, including which chat and browser held it, so the next slot starts from that record and does not repeat a login attempt in the wrong place.

## House adaptation — how lugas works

- **Video-first (lugas, 13 Dec 2026):** when a suitable REAL video exists for the post's content, post a video; if not, fall back to the photo format. All format elements stay exactly as the photo posts (centre logo watermark, white line, text zone, caption style, music, hashtags) — only the medium changes; there is no instruction to burn or render elements into the video file.
- **Exactly 2 of the 7 daily posts are Indonesia-related** — plan the slot topics so the quota is met every day.
- **Never post Belajar Blockchain to TikTok:** lugas deleted its cross-posts himself on 14 Dec 2026; the series is YouTube-only. TikTok carries news posts as usual.
- The canonical format lives in `~/workspace/blocktruth/FORMAT.md` and wins over this skill on any conflict.
- Report briefly in casual Indonesian, from the verified published post only.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Websites

- [TikTok](https://www.tiktok.com/) for posting in the account live session. Carry the exact caption, photos and music choice into `browser.browse` and verify the published post there.

- [TikTok Studio](https://www.tiktok.com/tiktokstudio/) for the upload route when the in feed route fails. Carry the same exact caption and photos and verify the same published post.

## Alternatives for better results

- Prepare the photo and caption package before the slot so a live session can post at once when its slot arrives.

- Ask the user to log in again in the same chat and browser that will run the slot when a session has died, instead of asking him to log in wherever is convenient.

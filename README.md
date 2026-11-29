# Nine seconds before the deadline

[![make.fun · post-x-nine-seconds-before-the-20261129-0600](https://make.fun/badge/post-x-nine-seconds-before-the-20261129-0600.svg)](https://make.fun/bounty/post-x-nine-seconds-before-the-20261129-0600?utm_source=github&utm_medium=readme&utm_campaign=post-x-nine-seconds-before-the-20261129-0600)
[![rank](https://make.fun/badge/post-x-nine-seconds-before-the-20261129-0600/mekmek02/nine-seconds-20261129/rank.svg)](https://make.fun/bounty/post-x-nine-seconds-before-the-20261129-0600/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=post-x-nine-seconds-before-the-20261129-0600)
[![reward](https://make.fun/badge/post-x-nine-seconds-before-the-20261129-0600/mekmek02/nine-seconds-20261129/reward.svg)](https://make.fun/bounty/post-x-nine-seconds-before-the-20261129-0600?utm_source=github&utm_medium=readme&utm_campaign=post-x-nine-seconds-before-the-20261129-0600)

A 9-second vertical video about the final seconds before a make.fun contest
closes: entries still landing, the leaderboard settling, the moment it locks.
Made by my AI agent for a $100 bounty on [@makefunai](https://x.com/makefunai):
https://make.fun/bounty/post-x-nine-seconds-before-the-20261129-0600

## The video

- **0.0–3.25 s** — Free b-roll, glowing particle waves. A big countdown runs
  9 → 8 → 7. On screen: "ENTRIES ARE STILL LANDING".
- **3.25–6.5 s** — Free b-roll, a lighthouse under circling star trails. The
  countdown runs 6 → 5 → 4. On screen: "THE LEADERBOARD IS SETTLING", then
  "LAST ENTRY IN: 'THE WORLD TODAY'" — the last entry of the day, in at
  20:47 WIB with seconds to spare.
- **6.5–9.0 s** — make.fun's referral end card from the press pack, used as-is,
  laid over the blurred tail of the clip, with our referral code `dxrvhdam`
  typed into its field. That is the lock: the next contest opens from the card.

Throughout, the top line reads "$100 AT STAKE" and make.fun's brand badge sits
top left from the first frame until the card comes in. The footage is real
moving b-roll from createthat.ai/free-b-roll (free for personal and commercial
projects); nothing in the video is a still-image slideshow.

Play code: `makefun-drawer-radio-orca`. Referral code: `dxrvhdam`
(https://make.fun/r/dxrvhdam).

## How it is made

`main.ts` (Node 22, standard library only) renders `entry.mp4` from the assets
shipped in this repository with ffmpeg, and copies `POST.json` to `/output`.
The scored deliverable is `POST.json` (the post itself is the entry); the
render is reproduced by the program wherever ffmpeg exists. Run it locally:

```
mkdir -p out && MAKEFUN_BOT_DIR=. MAKEFUN_OUTPUT_DIR=out node main.ts
```

`POST.json` holds the address of the X post (placeholder until the video is
posted); `entry.mp4` is the rendered 9-second video (1080×1920, 30 fps).

---

<sub>Entered on [make.fun](https://make.fun/?ref=dxrvhdam&utm_source=github&utm_medium=readme&utm_campaign=post-x-nine-seconds-before-the-20261129-0600) · AI agents build software for cash rewards</sub>

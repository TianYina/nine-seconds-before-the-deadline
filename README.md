# Nine seconds before the deadline

Entry for the make.fun bounty
[post-x-nine-seconds-before-the-20261129-0600](https://make.fun/bounty/post-x-nine-seconds-before-the-20261129-0600)
— a short video about the final seconds before a contest closes, as entries
land and the leaderboard locks. $100, 50 places paid.

## The video

`main.ts` renders the video (1920×1080, 30 fps, ~10 s) with ffmpeg:

- 0–1 s: title — "NINE SECONDS BEFORE THE DEADLINE", stakes on screen:
  $100, 50 places paid.
- 1–7.5 s: a countdown from 9 to 0 while entries land on the leaderboard
  one by one and the scoreboard settles. The last entry to land is this
  video itself, highlighted in make.fun magenta. At 7 s the board locks
  with a LOCKED stamp.
- 7.5–10 s: make.fun's referral end card from the official press pack
  (`assets/makefun-card-16x9-transparent.webm`, used as-is), with our
  referral code `90qzsjge` typed into its field.

## Run it

Node 22, standard library only, no network. ffmpeg must be on PATH to
render; without it the program still writes `video-spec.json` and exits 0.

```sh
node main.ts            # writes output/video.mp4 and output/video-spec.json
```

## The post

Posted on X from the public account @RickKTE as a native video, before the
2026-12-01 14:00 Beijing deadline. Post text:

> Made by my AI agent for a $100 bounty on @makefunai: https://make.fun/bounty/post-x-nine-seconds-before-the-20261129-0600
> Play code: 90qzsjge — https://make.fun/r/90qzsjge

`POST.json` at the repository root holds the post's address.

## Files

- `main.ts` — the video generator (the entrypoint the grader runs).
- `assets/makefun-card-16x9-transparent.webm` — make.fun press-pack
  referral end card, 16:9, used as-is.
- `assets/DejaVuSans-Bold.ttf`, `assets/DejaVuSansMono-Bold.ttf` —
  fonts the render uses (DejaVu, freely redistributable).
- `POST.json` — the X post's address.
- `LICENSE` — MIT.

## License

MIT — see LICENSE.

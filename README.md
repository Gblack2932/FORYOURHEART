# For Your Heart

A **Ghetto Geekz** 1v1 arcade basketball game. Black vs Bee — they play each other for their heart. No matter who wins, they both win.

**▶ Play it live: https://gblack2932.github.io/FORYOURHEART/**

No downloads. No sign-up. Works on your phone and your computer.

## The game

NBA Jam rules — no fouls, all heart. Pick **Black** (hi-top fade, black tee) or **Bee** (ponytail, navy kit, gold chain) and play the other as the CPU, or go head-to-head with a second player on the same screen.

- **First to 7** (quick game) or **First to 21**, win by 2
- Hold-and-release **shot meter** — every release graded PERFECT / EARLY / LATE
- **Turbo** drives, theatrical dunks, steals, blocks, shoves, ankle-breaker crossovers
- Three straight makes and you're **IN LOVE** — the shot meter widens

## The Heart Meter

One shared meter under the scoreboard. Big plays from **either** side fill it — dunks, blocks, crossovers, comebacks — and a close game fills it fastest. At the final buzzer the loser calls "double or nothing," and the two walk off the court together at golden hour. You can lose the game. You can't lose each other.

## It learns you

A recursive adaptation system studies every game you play: your dunks, your threes, your crossovers, your release timing. Win and your rival gains a **Rivalry Level** and starts countering your favorite moves. Lose two straight and it eases back. Your own PERFECT window grows with your career perfect releases. Records live on your device — no account, no sign-in.

## Controls

- **Player 1:** A/D move · W shoot (hold & release) · S steal / crossover · Shift turbo
- **Player 2:** Arrow keys · Right Shift turbo
- **Phone:** on-screen touch controls (split in two-player)

## Music

**"For Your Heart"** — built on Sade's "No Ordinary Love" (beat prod. TrashBaggBeatz), looping under the menu and the game.

## Tech

One self-contained HTML file — art, animation, sound, and music embedded. Deployed with GitHub Pages from this repo.

## Upgrade log
Dec 28, 2026 — Ending fix: every ending now shows the winner's cleaned win-screen art with large RUN IT BACK / QUIT TO MENU buttons (previously unreachable on phones).
Dec 28, 2026 — Music fix: the "For Your Heart" track ("No Ordinary Love") is now embedded in the game file and plays through the game's own audio engine — previously it streamed from a separate file that never  reached the site, so the game ran silent.

**Dec 27, 2026 — Deployed**
- For Your Heart goes live on GitHub Pages

**Dec 27, 2026 — The game learns**
- Recursive adaptation: the rival studies your tendencies and levels up between games; Rivalry Level shown on menu and ending screens

**Dec 27, 2026 — Soundtrack**
- "For Your Heart" (No Ordinary Love) added as the game's music

**Dec 27, 2026 — First-timer pass**
- Rookie default for new players, in-play coaching prompts, bigger shot meter with release grades, visible turbo/cooldowns, floating Heart Meter causes, First to 7 quick game, end-game stat line and on-device records

**Dec 27, 2026 — v1.0**
- The original build: Black vs Bee, character select, single player + two player, Heart Meter, golden-hour ending

---
*A Ghetto Geekz game. Just Overtown.*
Dec 31, 2026 — Loose-ball pickup fix: a dropped ball that settles on the floor can now be picked up by walking to it (pickup reach is measured against the player's whole body, not only the chest). Before, a settled ball sat just outside pickup reach and the game could stall with the ball on the floor.

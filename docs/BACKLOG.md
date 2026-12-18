# Backlog

Future work, grouped into batches of items that touch the same code, so each batch opens those files once. Batches run in this order: the ones with bugs first, then quality of life, then features. Each batch gets one plan before any code is written, and ships as one release.

Everything else the backlog used to list has shipped; `CHANGELOG.md` says when.

## Batch 1: Host leaves after the game

Code: `onClosed` in `net.ts`, the end-of-game modal, `p2p.ts`.

- **Bug:** when the game is over and the host leaves, players get kicked out: `onClosed` clears the room and shows "The host closed the room" as an error toast. They should stay on the end-of-game modal, see a "host left" notice, and still be able to copy the log, look at the scores and stats, or go to the main menu.

## Batch 2: Phone layout

Code: `styles.css`, `game/layout.ts`, the top bar and plates in `ui/Hud.tsx`.

- Check whether these still hold, since many phone fixes have shipped since they were written:
  - The phone layout is too sparse: use the free space to make plates, piles, buttons and labels bigger and cozier.
  - In Portuguese the longer top-bar labels wrap to three rows and the name plates cover the ? and Settings buttons.

## Batch 3: Hand odds

Code: `shared/src/formations.ts` and the hand evaluator behind "After formations".

- Chances of an instant loss or instant win for the current hand, calculated or simulated.

## Batch 4: Cursor

Code: `styles.css`, drag and drop in `game/table.ts`.

- A hand-drawn cursor that changes image and animates with context: an open hand over a card you can pick up, closing into a fist while grabbing it, and a pointing finger with the thumb out over buttons. Other states to be defined. Needs the art first (can be drawn in Aseprite).

## Batch 5: Audio

Code: `SFX` in `tools/build-assets.mjs`, `audio.ts`. Can run any time it's wanted, since it touches nothing else.

- Sound effects: the 0.16.0 Kenney sounds need another pass. Several feel too short, too long or too high-pitched next to the old ones. Pick replacements by ear (sound-check page with old and new side by side).

# The Bay Hill Drive Heist (v16)

Upload the whole folder (index.html + assets/) to the game's folder in the GitHub repo. No build step.

## Chapters (3, with a 4th coming later)
1. Spot the Bandits: catch them in the windows of our house (unchanged).
2. Kevin's Battle Plan: match each trap to its spot (unchanged).
3. Hold Out Till 9:20: 8-bit survival inspired by the 1991 NES game. Tap anywhere in the house to send Kevin there (he takes the stairs himself), or use the arrows. Run, take the stairs, hide, grab trap boxes and drop them in the bandits' path. Survive about 90 seconds (9:00 to 9:20 PM) until the police arrive. 3 lives.
4. Marley Saves the Day: built but switched off (CHAPTERS entry has ready: false). Set it to true and change `if (ch === 3) return;` to `return introC4M();` to turn it on.
Clearing chapters 1-3 shows the Wet Bandits Defeated badge.

Kevin, Harry and Marv in Chapter 3 are original pixel characters drawn in code (no images to load). Nothing is taken from the original NES game.

## Yard QR bonuses
Switched off (hasYard always returns false).

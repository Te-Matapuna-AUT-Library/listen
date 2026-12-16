# Listen player

A "listen to this page" player for Canvas and web pages, from Te Mātāpuna Library & Learning Services.

It reads a short spoken script aloud using the voices on the student's own device (Microsoft Edge has natural-sounding New Zealand voices), shows each sentence as it reads, and lets the student change speed and voice, skip between sentences and start from any sentence in the transcript. Nothing is recorded or sent anywhere.

## Add it to a page

1. Open the player's own page (https://te-matapuna-aut-library.github.io/listen/) and write the script there. You can hear it as you go.
2. Save the script as a text file in this repository's `scripts` folder, for example `scripts/referencing-basics.txt`.
3. Copy the embed code from step 3 of the player's page and paste it into the Canvas page's HTML editor.

The embed code includes the transcript as ordinary Canvas text, so students who can't or don't want to listen get the same content, and the page still works if GitHub is unavailable.

## Script files

- Plain text, UTF-8.
- An optional first line starting with `#` becomes the title.
- A blank line between paragraphs.
- Write it to be heard: short sentences, no tables, nothing like "see below".

## How it loads

`https://te-matapuna-aut-library.github.io/listen/?src=scripts/NAME.txt&embed=1`

- `src` must be a `.txt` or `.md` file in this repository; the player refuses anything else.
- `embed=1` gives the compact player for iframes. Without it, the page shows the full player with a clickable transcript.
- `transcript=1` adds the clickable transcript to the compact player.

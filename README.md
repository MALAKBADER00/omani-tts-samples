# Omani Arabic Text-to-Speech: audio samples

A one-page site with audio samples from our text-to-speech model fine-tuned for Omani Arabic. Fifteen Omani sentences are each spoken by a female model and a male model, both with anonymised voices. These are the sentences native listeners rated in our blind evaluation (40 listeners; mean opinion score 4.34 for the female model and 4.27 for the male model, out of 5).

Part of the project *Developing Automatic Speech Recognition and Text-to-Speech Models for Omani Arabic*, Department of Computer Science, College of Science, Sultan Qaboos University.

## Folder layout

```
index.html          the page
audio/female/       female-model clips (clip_XX.mp3)
audio/male/         male-model clips (clip_XX.mp3)
.nojekyll           tells GitHub Pages to serve the files as they are
```

The page expects these file names:

| # | Female | Male |
|---|---|---|
| 1 | clip_19.mp3 | clip_02.mp3 |
| 2 | clip_03.mp3 | clip_10.mp3 |
| 3 | clip_04.mp3 | clip_25.mp3 |
| 4 | clip_12.mp3 | clip_05.mp3 |
| 5 | clip_06.mp3 | clip_29.mp3 |
| 6 | clip_08.mp3 | clip_33.mp3 |
| 7 | clip_18.mp3 | clip_11.mp3 |
| 8 | clip_34.mp3 | clip_13.mp3 |
| 9 | clip_20.mp3 | clip_14.mp3 |
| 10 | clip_36.mp3 | clip_15.mp3 |
| 11 | clip_21.mp3 | clip_24.mp3 |
| 12 | clip_22.mp3 | clip_23.mp3 |
| 13 | clip_31.mp3 | clip_27.mp3 |
| 14 | clip_28.mp3 | clip_30.mp3 |
| 15 | clip_35.mp3 | clip_32.mp3 |

A clip that is missing shows "Audio not available yet" on the page instead of a player.

## Publishing with GitHub Pages

1. Put the mp3 files in `audio/female/` and `audio/male/`, with the names above (lower case, `.mp3`).
2. Push the folder to a public GitHub repository.
3. On GitHub, open **Settings → Pages**, set **Source** to *Deploy from a branch*, choose the `main` branch and the `/ (root)` folder, and save.
4. After a minute or two the page is live at `https://<your-username>.github.io/<repository-name>/`. That address goes in the poster's QR code.

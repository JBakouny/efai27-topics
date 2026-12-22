# EFAI27 key topics

Interactive guide to the eleven key topics of EFAI27, Engineering the Future with AI (ESIB, USJ, 17–18 June 2027): talks to watch, proposed speakers, reading lists and the related international conferences.

## Showing or hiding speakers

`config.json` has two switches:

```json
{ "showSpeakers": false, "showNames": true }
```

- `showSpeakers`: `false` removes everything about speakers from the site and shows a small note in the footer. The speaker data is not stored in this repo. To bring speakers back, add the private `speakers.json` file next to `index.html` and set this to `true`.
- `showNames`: only matters when speakers are shown (see below).

The page also has matching defaults near the top of its script (`let SHOW=` and `let SP=`), used when `config.json` can't be read. Keep them in step with the file.

## Showing or hiding speaker names

Open `config.json` and set:

```json
{ "showNames": true }
```

- `true` shows speaker names, their links and the full bios.
- `false` shows each person as "Proposed speaker" with their role and bio only, and hides their profile links.

Commit the change on `main` and GitHub Pages republishes within a minute or two. Only people with write access to this repository can change it.



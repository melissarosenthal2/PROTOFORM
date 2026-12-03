# PROTOFORM website: start here

This folder is the whole website. Open `index.html` in a browser to see it.

## What's built so far
- One-page portfolio site for **PROTOFORM** (design studio).
- Red monospace "PROTOFORM" logo top-left, "DESIGN STUDIO" top-right.
- **Top section:** a full-width slideshow. It plays images, GIFs and videos (videos play muted).
  Images stay 5 seconds each; videos play to the end. It runs on its own (no counter, no click controls).
- **Bottom section:** a project list (project, client, type, year, Download).
  Hovering a project shows its image, which follows the mouse.
- The **slideshow** has 24 real images (01–24 in `media/slideshow`), exported from the Figma file "PROTOFORM", frame CONTENT MOODBOARD_R1, in board order. 07 and 09 are animated GIFs (09 is large, ~6.8 MB).
- The **project list** names and pictures are still **placeholders** (random stock photos).

## How to add pictures
1. Slideshow files go in `media/slideshow`. Project hover pictures go in `media/projects`.
2. In `index.html`, near the top of the `<script>` section:
   - Add slideshow filenames to the `SLIDES` list, e.g. `"media/slideshow/01.jpg",`
   - Put each project's picture path in its `img: ""` field, e.g. `img: "media/projects/al13.png"`
3. Use simple filenames with no spaces. Keep images under ~1 MB; use MP4 instead of long GIFs.

## Still to do
- Replace the placeholder project names with real ones.
- Add the real project hover pictures (`media/projects`).
- Decide whether tall slideshow images should be cropped (current) or shown whole.
- Put the site online: drag this folder onto https://app.netlify.com/drop (free).
  Optionally buy a domain (e.g. protoform.com) and connect it in Netlify's domain settings.

## For a new Claude session
Open Claude Code, choose this folder as the project, and say:
"Read START-HERE.md. This is my PROTOFORM website. Let's keep working on it."

## Where things live
- Main working copy: this folder (Desktop → PROTOFORM), tracked with git.
- Older backup: MELISSA drive → "PROTO FORM website" (not updated automatically).
- `index.backup.html` is the version from before the rename and slideshow changes.

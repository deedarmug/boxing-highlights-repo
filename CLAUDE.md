# 🥊 Boxing Highlights Studio

## Purpose

This project automates a boxing-highlight workflow from source selection through editing, captions, thumbnails, metadata, and optional narration. Claude Code acts as the project assistant: it prepares the environment, runs the tools, checks outputs, and asks the user to choose the format and creative direction.

## First-time setup

1. Open the project folder in Claude Code.
2. Run `python3 CHECK-MY-PC.py --fix` (use `py` on Windows) to check Python, FFmpeg, yt-dlp, NumPy, OpenPyXL, Pillow, OpenCV, and optional voice tools.
3. If the project is not installed yet, download or clone it into a normal working directory, then reopen that directory in Claude Code.
4. Run `python3 studio/tools/menu.py` to confirm that the studio menu loads.
5. Keep personal configuration in `studio/config.env`; use `studio/config.env.example` as the template.

## Operating flow

When the user says **“highlight banao”**, ask for the fight, output format, video type, and optional add-ons. Then run the appropriate fetch, analysis, editing, caption, thumbnail, and metadata steps. Keep generated work inside `studio/projects/<name>/` so source media and final exports stay organized.

Supported formats include 16:9 long-form video, 9:16 Shorts/Reels, 4:3, 1:1, and 4:5. Optional features include commentary, SFX, B-roll, rank badges, fighter stories, countdowns, and thumbnail variants.

## Working principles

- Preserve the original fight audio unless the user explicitly requests a different mix.
- Review every rendered output for framing, captions, audio balance, faces, logos, and end cards.
- Keep API credentials in local configuration files and out of commits.
- Use source links, credits, and attribution details in project metadata when required by the source.
- For related sports or experiments, create a separate working folder and keep the main project stable.

## 📚 Library (user ko batane ke liye)
9,929 full fights (1921–2026, 69 YouTube channels, har ek ka link) · 6,756 boxers (fighter-wise list; 252 boxers ki 10+ fights)
· 618 chuni hui fights ki "pehle banao" list (top 120 alag). Muhammad Ali 167, Chavez 164, Holmes 123, Tyson 124, Holyfield 117 …

Poori instructions:

@studio/CLAUDE.md

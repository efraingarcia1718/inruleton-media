# inruleton-media

Finished, owner-approved cuts of the @inruleton shorts (TikTok, YouTube Shorts, Instagram Reels), stored as
**GitHub Release assets** (one release per episode, e.g. `ep006`). They are not committed to git.

Why: the posting scheduler (Metricool) imports a video from a URL. The old route through Google Drive capped
uploads at ~7 MB, which crushed a 78 s cut to ~0.55 Mbps. Release assets keep the full 6 Mbps master.

Uploaded by `tools/publish_media.sh` in the studio repo (`efraingarcia1718/roblox-shorts-studio`):

    tools/publish_media.sh ep006 ready-to-post/inruleton-ep006.mp4 ready-to-post/inruleton-ep006-youtube.mp4

The script refuses files under 3.0 Mbps, and checks that each URL downloads without a login
(that needs this repository to be **public**; a private repo's release assets need a GitHub login, so Metricool can't fetch them).

`kits/DATE-am.md` / `-pm.md`: the posting kit for that slot (written by `tools/publish_kits.py`), read by the daily phone reminder.

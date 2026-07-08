_Note: This is generally done by a subset of the Program Committee with appropriate access to edit talks and videos. Most folks won't be able to do this but posting here so the process is known._

## Background
The A/V team manages streaming room videos to YouTube. A subset of that team manages tooling to split up the streams into individual videos for each talk and re-upload them to YouTube with additional metadata. That tooling is described here:
https://github.com/socallinuxexpo/scale-av-cutter/blob/master/tools/README.md

This process starts once the AV Cutter tool has uploaded videos and the team has provided a document with notes on any issues found during review.

## Getting Started
I check that videos are getting uploaded with the proper preloaded metadata by the cutter script:
* language - English
* Recording Date - the right date
* License - Creative Commons - Attribution

You’ll want YouTube Studio open in 1 window and another window with the Program spreadsheet open.

## For Every Video
1. Go in YouTube studio, look at videos and filter for Unlisted videos, choose the first video to work on.
2. Check editing spreadsheet if there are any issues with the video. If so, decide if it’s worth posting. If posted with issues, add a Note: to the description acknowledging the issue so people don’t wonder.
3. Check the video title and description for any obvious issues (e.g. missing name, weird formatting). Resolve if necessary.
4. Open the talk page and click edit - can use Program spreadsheet or link in video description.
5. Go to Audio / Video text box, set Text format to full HTML, click Source in the upper right of the box
6. Open the video itself, click Share, click Embed, check Enable privacy-enhanced mode and click Copy
7. Paste the copied text into the Audio / Video text box and click Save at the top
8. Validate that the video embedded properly in the talk page
9. Return to YouTube studio video details. Check that the video thumbnail is reasonable (usually the first slide with the title). If not, check if there is an auto-generated option that is better and select it. If not, generally I’ll just open the video to the frame that looks good and screenshot it and upload that as the thumbnail. It’s easy and good enough.
10. Select the playlists for the video, creating it if necessary. Note, set playlist order to Manual.
    1. Full conference playlist e.g. SCaLE 23x
    2. Track playlist e.g. SCaLE 23x Cloud Native
11. Set visibility to Public & click Done
12. Check the “Video Published” box on the Program spreadsheet row for this video so we know later that we have this done.
13. Click Save, return to Channel content and move on to the next video

## Playlist Ordering
When you reach the last video in a track, edit the track playlist and sort it into schedule order.

# Clips from a long video

Put the video into an empty folder and open Claude Code, Codex, Cursor or another agent there. Two free programs do the work. If they are missing, type this first: “Install ffmpeg and faster-whisper on this computer and download its small model.”

Then paste the prompt and replace the words in [brackets]. The ones you see are from our run.

```text
Make [5] short clips for [TikTok, Reels and YouTube Shorts] from [swimming-podcast.webm].

What it is: [a podcast, two people in one room]
Who should watch: [people who love adventure stories]
Length: [20 to 45 seconds] each

First write down every word with its start and end time. faster-whisper does that on this
computer. Read the whole text before you choose. Then make the clips:

- Each one makes sense to somebody who knows nothing about the video. It opens with a
  sentence that makes people curious, tells one thing and stops when that thought is
  finished. Skip greetings, adverts and inserts from other videos.
- Cut between words, never inside one. Take out pauses longer than half a second.
- Upright, 1080 x 1920, filled to the edges. Look at a picture from every shot first, then
  crop so that the face of the person who speaks is in the upper half. When the camera
  changes, the crop changes too.
- Captions of two to four words at a time, large and white with a dark outline, the spoken
  word in yellow. Keep them off the face and out of the lowest fifth, where the apps put
  their buttons.
- A headline of up to eight words at the top for the first three seconds, in the speaker's
  own words.
- The same loudness in all clips, about -14 LUFS. Save them as MP4 with H.264 and AAC.

If ffmpeg has no text filter, draw the captions as transparent pictures and lay them over
the video. Then take a picture every two seconds from each finished clip, look at all of
them, and fix faces that are cut off and captions that are late or hard to read.

Write posts.md with a title, a caption and hashtags for each clip, the time it comes from
and why you chose it. At the end, tell me what I should check. Please finish it without
asking me anything.
```

## What came out

One run in Claude Code with Claude Sonnet 5.6, without a skill. This is the first result, not edited. 24 minutes, $1.35 at API prices. The picture shows how each one starts. [Watch all of them](https://skilltryout.com/learn/clips-from-long-video-with-ai?utm_source=github).

![How the five upright clips start: a man in a white T-shirt at a microphone in four of them, the host in one, each with a headline at the top and a caption with one yellow word](../images/prompts/clips.jpg)

- Five clips of 24 to 38 seconds, 1080 × 1920, without a watermark and without a pause longer than half a second.
- The spoken word turns yellow. The agent wrote down its finished clips once more and compared them with the captions.
- A title, a caption and hashtags for each clip, and a list of places to check by ear.

## What to watch

- Three headlines start 34 pixels below the upper edge, where an app can cover them. Ask for them lower.
- One caption says “You have for two, three meters high”. The speech program misheard, so listen to every clip before you post it.
- The first five were there after 15 minutes. Then it checked them and made every one again.

## More

[Our article](https://skilltryout.com/learn/clips-from-long-video-with-ai?utm_source=github) shows this result next to what one plain sentence gives you. The original video, which the agent cut, cropped and captioned, is [“Swimming around the world in 500 days”, Rotary Expo2020](https://commons.wikimedia.org/wiki/File:Swimming_around_the_world_in_500_days_-_Martin_Strel_-_Rotary_in_Action_Podcast_-_David_Royce.webm), [CC BY 3.0](https://creativecommons.org/licenses/by/3.0/). The people in it have nothing to do with us.

[Back to the list](../README.md)

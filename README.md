# Clip That

Say "nvidia clip that" and it saves the last 30 seconds of your screen. You can use a key too if you don't feel like talking.

**[Download for Windows](https://github.com/Sketch494/ClipThat/releases/latest/download/Clip-That-Setup.exe)** (free, 6 MB)

<img src="assets/home.png" alt="The Clip That panel" width="340"> <img src="assets/phrases.png" alt="The phrases page" width="340">

It runs in the tray and keeps the last bit of your screen and sound in memory. When it hears your phrase it saves that as a video, and a little "Clip saved" box slides in on the right. If you never say the phrase or press the key, nothing gets saved.

- You can change the phrase or add more. A phrase can also have its own folder.
- Saving a clip can have a key, and so can each of your folders. Set them on the Phrases page.
- Say "start recording" and "stop recording" if you want a longer video. There's a button for it too.
- Clips can be anywhere from 5 seconds to 10 minutes long. Longer ones use more memory.
- Alt+Shift+C opens the panel, where you can watch, trim, copy or delete your clips.
- Clips go in `Videos\Clip That`, sorted by game and then by month.
- Your voice is only listened to on your own PC. Your mic isn't in the clips unless you turn that on.

Older versions needed the NVIDIA app. Since 1.3.0 it does its own recording, so you don't need that any more. If you're updating, click "Turn off NVIDIA Instant Replay" in the panel so your PC isn't recording twice.

It has only been tested on an NVIDIA card so far. AMD and Intel should work too. If yours doesn't, please [say so](https://github.com/Sketch494/ClipThat/issues/new/choose).

## Installing

You need Windows 10 or 11 with English (US) speech recognition.

Windows will probably warn you about the installer, because it isn't signed with a paid certificate. Click "More info", then "Run anyway".

When there's a new version, a green bar shows up at the top of the panel. Click it to update.

## Blood version

There's also a test version written in [Blood](https://github.com/anomalyco/blood). It comes with the normal download, and you switch to it on the first page of the panel. More about it on the [blood branch](https://github.com/Sketch494/ClipThat/tree/blood).

## If it isn't working

**It doesn't hear me.** Open the panel and talk. If the green line under Microphone doesn't move, pick your mic by name instead of "Windows default".

**The line moves but it doesn't clip.** Look under Listening, it shows what it thought you said. Turning on Whisper in the settings can help with words like "nvidia". It's a separate download.

**It clips when I didn't ask.** Use a longer phrase. Three words or more is best.

Anything else, [open an issue](https://github.com/Sketch494/ClipThat/issues/new/choose).

---

Made by Sketch494. Not made by or connected to NVIDIA. Free for personal use, but please link here instead of re-uploading it ([license](LICENSE)).


If any of these instructions are unclear, create an issue so I can clarify please. 

## Windows

Windows is not natively supported so you have to use Windows Subsystem for Linux.

[See how to install WSL Here](https://github.com/MicrosoftDocs/WSL/blob/main/WSL/setup/environment.md#set-up-your-linux-username-and-password)

After installing WSL, create a user account, then follow the steps for Linux.

## Linux

### Dependencies:
- FFmpeg
- Python >=3.10
- Python Development Headers
- Linux (or WSL)

1. Install dependencies:

```sh
sudo apt-get python3-dev ffmpeg libavcodec-dev git
```

2. Clone or download the repository.

```sh
git clone https://github.com/appleappleapplenanner/hydrus-video-deduplicator.git
```

3. Install with [pip](https://pip.pypa.io)

```sh
cd hydrus-video-deduplicator
pip install -U .
```

---

4. Now if you run `python3 -m hydrus_video_deduplicator` there should be no errors.

See usage page for further instructions.

## macos

I don't own a mac so I can't test it. If you own a mac and have time let me know what is broken.

My code is not tied to any platform so only dependencies need modification.

I know there is issues with [building vpdq with default clang g++ for dependencies pdq and vpdq](https://github.com/facebook/ThreatExchange/tree/main/vpdq/cpp) so some work will have to be done.
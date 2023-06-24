
If any of these instructions are unclear or wrong, create an issue so I can clarify please. 

## Windows

Windows is not natively supported so you have to use Windows Subsystem for Linux.

[See how to install WSL Here](https://github.com/MicrosoftDocs/WSL/blob/main/WSL/setup/environment.md#set-up-your-linux-username-and-password)

After installing WSL, create a user account, then follow the steps for Linux.

## Linux

#### Dependencies:
- FFmpeg
- Python >=3.10
- Python Development Headers

#### Steps:

1. Install dependencies:

```sh
sudo apt-get python3-dev ffmpeg libavcodec-dev git
```

2. Install program:

```sh
pip install hydrus_video_deduplicator
```

---

## Development

Regular users don't need to read further.

1. Clone or download the repository.

```sh
git clone https://github.com/appleappleapplenanner/hydrus-video-deduplicator.git
```

2. Install with [pip](https://pip.pypa.io)

```sh
cd hydrus-video-deduplicator
pip install -U .
```

---

3. Now if you run `python3 -m hydrus_video_deduplicator` there should be no errors.

## macos

I don't own a mac so I can't test it. If you own a mac and have time let me know what is broken.

My code is not tied to any platform so only dependencies need modification.

I know there is issues with [building vpdq with default clang g++ for dependencies pdq and vpdq](https://github.com/facebook/ThreatExchange/tree/main/vpdq/cpp) so some work will have to be done.
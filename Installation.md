
If any of these instructions are unclear or wrong, create an issue so I can clarify please. 

## Windows

Windows is not natively supported so you have to use Windows Subsystem for Linux.

[See how to install WSL Here](https://learn.microsoft.com/en-us/windows/wsl/install)

After installing WSL, create a user account, then follow the steps for Linux.

## Linux

Steps are written for Ubuntu, but the program will work on other distros if you install all the dependencies.

#### Dependencies:
- Python >=3.10
- Python Development Headers
- FFmpeg
- SQlite3
- make

#### Steps:

0. Update

```
sudo apt-get update && sudo apt-get upgrade
```

1. Install dependencies:

```sh
sudo apt-get install -y python3-dev python3-pip git make sqlite3 ffmpeg libavcodec-dev libavfilter-dev
```

2. Install program:

```sh
pip install hydrusvideodeduplicator
```

You should now be good to go. Proceed to [usage.](https://github.com/appleappleapplenanner/hydrus-video-deduplicator/wiki/Usage)

<br>

---

## Development

Regular users don't need to read further.

1. Clone or download the repository.

```sh
git clone https://github.com/appleappleapplenanner/hydrus-video-deduplicator.git
```

2. Install local editable package with pip and venv.

```sh
cd hydrus-video-deduplicator
python3 -m venv venv
source venv/bin/activate
pip install -e .
```

---

3. Now if you run `python3 -m hydrusvideodeduplicator` there should be no errors.

## macos

I don't own a mac so I can't test it. If you own a mac and have time let me know what is broken.

My code is not tied to any platform so only dependencies need modification.

I know there is issues with [building vpdq with default clang g++ for dependencies pdq and vpdq](https://github.com/facebook/ThreatExchange/tree/main/vpdq/cpp) so some work will have to be done.
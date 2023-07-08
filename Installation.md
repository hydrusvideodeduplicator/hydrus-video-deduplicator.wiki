
If any of these instructions are unclear or wrong, create an issue so I can clarify please. 

## Windows
#### Dependencies:
- Python >=3.10
- FFmpeg

```Powershell
python3 -m pip install hydrusvideodeduplicator
```

## Linux

Steps are written for Ubuntu, but the program will work on other distros if you install all the dependencies.

#### Dependencies:
- Python >=3.10
- FFmpeg

#### Steps:

0. Update

```
sudo apt-get update && sudo apt-get upgrade
```

1. Install dependencies:

```sh
sudo apt-get install -y python3-pip git ffmpeg
```

2. Install program:

```sh
pip install hydrusvideodeduplicator
```

You should now be good to go. Proceed to [usage.](https://github.com/hydrusvideodeduplicator/hydrus-video-deduplicator/wiki/Usage)

<br>

---

## Development

Regular users don't need to read further.

1. Clone or download the repository.

```sh
git clone https://github.com/hydrusvideodeduplicactor/hydrus-video-deduplicator.git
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

I don't own a mac so I can't test it, but it should work.
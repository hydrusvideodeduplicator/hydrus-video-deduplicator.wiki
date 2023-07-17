## Windows
#### Dependencies:
- [Python](https://www.python.org/downloads/) >=3.10

Run in PowerShell:
```Powershell
python3 -m pip install hydrusvideodeduplicator
```

You should now be good to go. Proceed to [usage.](https://github.com/hydrusvideodeduplicator/hydrus-video-deduplicator/wiki/Usage)

## Linux

Steps are written for Ubuntu, but it should work on any popular distro.

#### Dependencies:
- Python >=3.10

#### Steps:

0. Update

```
sudo apt-get update && sudo apt-get upgrade
```

1. Install dependencies:

```sh
sudo apt-get install -y python3-pip
```

2. Install program:

```sh
pip install hydrusvideodeduplicator
```

You should now be good to go. Proceed to [usage.](https://github.com/hydrusvideodeduplicator/hydrus-video-deduplicator/wiki/Usage)

## macos

Same directions as Linux and Windows but using your preferred package manager (brew?).

<br>

---


## Development

Regular users don't need to read further.

1. Clone or download the repository.

```sh
git clone https://github.com/hydrusvideodeduplicator/hydrus-video-deduplicator.git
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
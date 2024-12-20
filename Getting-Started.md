## Requirements

This program requires a working installation of [Python 3](https://www.python.org/). Tools such as [FFmpeg](https://ffmpeg.org/) and [OBS Studio](https://obsproject.com/) are recommended.

## Installation

### Option 1. Download and install a release

Download the [latest release](https://github.com/ychalier/beatviewer/releases) from the release page. Install it with:

```console
pip install beatviewer-X.X.X.tar.gz
```

### Option 2. Install from a package server

Install the module directly from my package server:

```console
pip install beatviewer --extra-index-url="https://packages.chalier.fr/"
```

### Option 3. Install from source

Clone the repository:

```console
git clone https://github.com/ychalier/beatviewer.git
```

Then install the module with:

```console
cd beatviewer
python setup.py install
```

### Option 4. Use without installation

Clone the repository:

```console
git clone https://github.com/ychalier/beatviewer.git
```

Manually install the dependencies:

```console
cd beatviewer
pip install -r requirements.txt
```

Then, instead of calling the module with `python -m beatviewer <args>`, you may execute the `beatviewer.py` script file instead with:

```console
python beatviewer.py <args>
```

### Installation Check

To check whether your installation really was successful, execute the following command:

```console
python -m beatviewer dummy 60 galaxy
```

If everything is setup correctly, you should get a metronome beating everything second.

## Usage

You can get a detailed summary of available options with the `-h` or `--help` flag. Basically, it boils down to:

```console
python -m beatviewer <Beat Tracking Args> <Handler Args>
```

- For more details about **beat tracking** arguments, please refer to the [Beat Tracking](Beat-Tracking) wiki
- For more details about **handler** arguments, please refer to the [Visuals](Visuals) and [Tools](Tools) wikis
- Fore more details about the **rendering** utility, please refer the [Rendering](Rendering) wiki
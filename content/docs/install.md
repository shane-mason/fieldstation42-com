Title: Install FieldStation42
Slug: docs/install
Summary: Get FieldStation42 running on your system in about ten minutes.

You'll need a Linux computer (including Raspberry Pi) with an internet connection. If you're using Windows, FieldStation42 can be used under [WSL](https://learn.microsoft.com/en-us/windows/wsl/install) for experimenting, though video performance is limited.

<div class="callout callout-tip">
<strong>New to Linux?</strong> Check out <a href="https://docs.google.com/document/d/1SuhWGHZ0qCLkS23DFLHndt3QxuvK2_LqV-8r33BBL5s/edit?tab=t.0">FieldStation42 For Dummies</a>, a community-written guide that walks through everything from scratch.
</div>


## Install Dependencies

Open a terminal and run the following commands. When prompted for your password, that's normal. `sudo` runs commands with administrator privileges.

**MPV** handles video playback:

```bash
sudo apt-get install mpv
```

Quick test to make sure it works. Try playing any video file you have:

```bash
mpv /path/to/any/video.mp4
```

If a video window pops up, you're good. Press `q` to close it.

**Python 3.10 or newer** runs FieldStation42 itself:

```bash
sudo apt-get install python3 python3-pip python3-venv
```

**Ubuntu and Linux Mint users** also need one extra package:

```bash
sudo apt install python3-tk
```

## Download FieldStation42

Run this to download the project:

```bash
git clone https://github.com/shane-mason/FieldStation42
```

This creates a `FieldStation42` folder in your current directory. If you're following along from a fresh terminal, that's your home directory. The full path would be `/home/pi/FieldStation42` on a Raspberry Pi, or `/home/yourusername/FieldStation42` on other Linux systems. You may also see this written as `~/FieldStation42`, where `~` is just a shortcut that means your home folder.

Move into it:

```bash
cd FieldStation42
```

All commands from here on should be run from inside this folder.

## Run the Installer

Make sure you're inside your `FieldStation42` directory before continuing. All commands from here on should be run from there.

```bash
bash install.sh
```

The installer sets up everything FieldStation42 needs to run. When it finishes, you'll see `runtime` and `catalog` folders appear. Those are for later steps.

On a new install, the installer also turns on [API security](/docs/reference/api-security/): it creates an API key, saves it as `api_key` in `confs/main_config.json`, and prints it at the end. You'll need that key to log in to the web console. If you'd rather not use one, remove `api_key` from that file.

If you see *"Virtual environment does not contain activate script"*, double-check that the Python packages from the first step installed correctly, then run `bash install.sh` again.

## Before You Run FieldStation42

Every time you sit down to use FieldStation42, you'll need to activate its environment first. This is a one-line command that tells your terminal to use FieldStation42's software:

```bash
source env/bin/activate
```

You'll know it worked when you see `(env)` appear at the start of your terminal prompt.

If you'd rather not type this every time, you can make it happen automatically when you open a terminal:

```bash
echo '. ~/FieldStation42/env/bin/activate' >> ~/.bashrc
```

To update FieldStation42 later, run this from inside the `FieldStation42` folder:

```bash
git pull
```

## Raspberry Pi Tips

Raspberry Pi works great with FieldStation42. A few things to know:

- Use Raspberry Pi OS **Trixie version** for best results. A fresh install is recommended. When using the Raspberry Pi Imager, click **Choose OS**, then select **Raspberry Pi OS (64-bit)**. Trixie is now the default. 
- **Bookworm version** of the Raspberry Pi works fine if you want to use it instead. You'll just need to take an extra step to install web channel requirements.

- Note that early versions of Trixie had some MPV configuration issues. If video won't display, run these commands to create a config file that fixes it:

```bash
mkdir -p ~/.config/mpv
echo -e "vo=gpu\ngpu-api=opengl" > ~/.config/mpv/mpv.conf
```

## Using a Different Python (Optional)

By default, the installer builds FieldStation42's environment with your system's `python3`. To use a different Python, set `FS42_PYTHON` when you run the installer:

```bash
FS42_PYTHON=python3.13 bash install.sh
```

Any command that runs Python works, including tools like [uv](https://docs.astral.sh/uv/):

```bash
FS42_PYTHON="uv run --python 3.15" bash install.sh
```

FieldStation42 supports Python 3.10 and newer. After installing, `source env/bin/activate` works the same as always. To switch Python versions later, delete the `env` folder and run the installer again.

## Next Step

You're all set up. Head over to [Step 2: Add Station Content](/docs/add-content/) to start loading your videos.

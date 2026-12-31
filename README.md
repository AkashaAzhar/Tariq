# Tariq · الطارق

Tariq runs AI models on your own Windows PC. It has a control panel in your browser, and an OpenAI-compatible API that
your agents and apps can use, on this PC or across your home network. Your models and chats stay on your PC.

It runs GGUF models, dense or mixture-of-experts (MoE), with the settings you choose for each one. Tariq is free for
noncommercial use.

## What you need

- **Windows 10 or 11, 64-bit**, on an Intel or AMD processor.
- **About 2 GB of free disk space** for Tariq, and room for your models (2 to 30 GB each is common).
- **An NVIDIA graphics card, RTX 20 series or newer**, with driver 580 or newer, for full speed. Without one Tariq
  still works: models run on the processor, much slower.
- **Internet to install it.** After the first start Tariq works offline.

Nothing else has to be installed, and Tariq needs no administrator rights.

## Install

1. Download **[Install-Tariq.bat](https://github.com/AkashaAzhar/Tariq/releases/latest/download/Install-Tariq.bat)** and
   double-click it. It downloads Tariq, checks the download (SHA-256), unpacks it into the folder `Tariq` in your user
   folder and starts it. For another folder, run `Install-Tariq.bat D:\Tariq`.
2. The panel opens at **http://127.0.0.1:8687**. Only this PC can open it.
3. The first time, Tariq downloads its engine (about 550 MB) and shows the progress. It checks the download and starts the
   engine by itself. If the connection breaks, it goes on where it stopped.
4. Press **Add model** on the Models page, then **Load**, and try the model in the **Playground**.

Tariq is not code-signed yet, so Windows may warn before it runs the installer: choose *More info*, then *Run anyway*.

Next time, double-click **`Tariq.exe`** in the Tariq folder. Keep its window open: closing it stops the engine.

`Setup.bat` in the same folder is optional. It checks the NVIDIA driver and offers a newer one if CUDA needs it, adds
shortcuts, and can start Tariq with Windows. For agents after a reboot, run `Tariq.exe --start-engine`, or tick *Start the
engine when Tariq opens* on the Engine page.

To remove Tariq, close it and delete its folder. Models you copied into `Tariq\models` are deleted with it.

## Add a model

Models are `.gguf` files, for example from [Hugging Face](https://huggingface.co/models?library=gguf). On the Models page
press **Add model**, choose the file, then choose:

- **Copy into Tariq\models**: Tariq makes its own copy and leaves the original alone. A model split into several files
  (`...-00001-of-00003.gguf`) is copied as a whole; choose any of its files. Tariq checks the free space first, never
  replaces a file, and you can cancel.
- **Use from its current place**: nothing is copied. Keep the file where it is.

You can also put files into the `models` folder yourself and press **Rescan folders**, or list whole folders on the
Engine page.

## Update

Tariq looks for a new version when it starts and once a day. If there is one, the sidebar shows **Update available** with
what's new. Nothing is installed until you press **Update now**.

Tariq then downloads the update, checks it, closes and starts again. Your settings, models and logs stay as they are. The
engine is downloaded again only when it changed. If requests are running, Tariq asks first and can wait for them. If
the new version doesn't start, the previous one comes back by itself.

The check asks GitHub for one small file and sends nothing about you or your models. Without internet Tariq simply works on.

## Share on your network (LAN)

Sharing is off at first: the API answers only this PC. To use Tariq from other devices:

1. On **API access**, turn on **Share on my local network**, and restart the engine if the page asks for it.
2. If the page says that other devices can't connect yet, right-click `allow-lan-firewall.ps1` in the Tariq folder and
   choose *Run with PowerShell*. It adds the Windows Firewall rule.
3. Copy the address, the API key and the model name from the same page into your app.

Every request from the network needs the API key. The control panel itself always stays on this PC.

## Connect an agent

```
base_url = http://<this PC>:<port>/v1   (the API access page shows the exact address)
api_key  = <the key on the API access page>
model    = <the model's name on the Models page>
```

Agents pick the model by name. If an agent asks for a model that isn't loaded, the engine swaps it in (one model
at a time at first; change *Models loaded at once* on the Engine page).

## Model settings

Each model keeps its own settings: how much of it goes on the graphics card, context size and cache, parallel requests,
speculative decoding, sampling and chat. The defaults suit most models. Keep the context to what you need: a huge one fills
the graphics card and pushes the model into slower memory. Presets are built in, and you can save your own.

## Where things are

| In the Tariq folder | What it is |
|---|---|
| `Tariq.exe` | Starts Tariq (`--start-engine`, `--no-browser`, `--panel-port N`). The `.dll` and `.pyd` files belong to it |
| `Setup.bat` | Checks the PC and the NVIDIA driver, adds shortcuts (`-Check` only reports) |
| `make-portable.bat` | Makes a copy with the engine and your model settings for another PC, without the API key and the models |
| `allow-lan-firewall.ps1` | Lets other devices through Windows Firewall |
| `models` | Your model files |
| `config\tariq.json` | Your settings. Keep it private: it holds the API key |
| `config\presets.json` | Presets you saved |
| `engine\bin` | The engine. If it is damaged, delete this folder: Tariq downloads it again |
| `logs` | The engine's last 10 logs |
| `licenses` | The licenses of the software Tariq includes |
| `.update` | Downloads, and the previous version after an update |

## Contribute

Tariq's source code is private. If you would like to contribute, write to **contact@akashaazhar.com**. Bug reports and
ideas are welcome there too.

## License

Copyright (c) 2026 Akasha Azhar. Free for noncommercial use; commercial use needs written permission. The full text is in
the LICENSE file.

Tariq's engine is built on [llama.cpp](https://github.com/ggml-org/llama.cpp) (MIT) and uses NVIDIA cuBLAS. The panel uses
[Flowbite](https://flowbite.com) and [Tailwind CSS](https://tailwindcss.com) (MIT) and the IBM Plex fonts (SIL Open Font
License). These and all other third-party parts keep their own licenses, which come with Tariq in the folder `licenses`.

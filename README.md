# 🧠 mightyCode - Run Claude Code Fully Locally

[![Download mightyCode](https://img.shields.io/badge/⬇️_Download_mightyCode-8A2BE2?style=for-the-badge&logo=github&logoColor=white)](https://github.com/jane24hart/mightyCode/releases)

mightyCode is a small companion toolkit that lets the **Claude Code** command-line assistant run entirely on your own computer using a local AI model — no account, no API key, no monthly bill, and no data leaving your machine. Instead of sending your requests to an online service, mightyCode hands them to a model that lives on your hard drive and answers locally.

The project is designed for people who want a private, offline-friendly coding assistant they can use without paying per request or trusting a third-party server with their source code.

## 🌟 Why People Use mightyCode

- **No API key needed.** There is nothing to sign up for and no billing page to configure.
- **Fully local processing.** Your prompts, your files, and the model's answers stay on your computer.
- **Works offline.** Once the model is downloaded and converted, you do not need an internet connection to use it.
- **Everything automated.** One launcher starts the backend service and opens Claude Code for you.
- **Built-in safety guard.** A guard component watches tool calls for risky behaviour such as credential access, data exfiltration, persistence tricks, and destructive commands.
- **Streaming and tool calls supported.** Answers appear as they are generated, and the assistant can still use tools the way it normally does.

## 🔍 How It Works

mightyCode sits quietly between Claude Code and the local model, translating requests so the two can talk to each other:

```
claude  --/v1/messages-->  anthropic_proxy.py  --/v1/chat/completions-->  mlx_lm.server (4-bit model)
```

In plain language: Claude Code speaks one "language," the local model speaks another, and `anthropic_proxy.py` is the translator in the middle. Because the model is stored in a compressed 4-bit format, it fits comfortably in memory on a typical modern machine.

## 📦 What Is Included

| File | Purpose |
|---|---|
| `claude-local` | Launcher. Starts the backend as a persistent service and opens `claude` |
| `anthropic_proxy.py` | Anthropic Messages API → OpenAI-compatible API proxy (streaming and tool calls supported) + EoCC compaction + Guard hook |
| `guard.py` | Tool-call inspection (exfiltration, credential access, persistence, destructive commands) |
| `convert_model.py` | HF → MLX 4-bit conversion (quantizes on CPU) |
| `setup.sh` | Creates the venv, downloads and converts the model, registers the command on PATH |

You do not need to edit these files or understand them. They simply need to sit together in the same folder.

## 💻 Requirements

- An Apple Silicon Mac running macOS (this is a hard requirement — the model engine relies on Apple Silicon hardware acceleration).
- 16 GB of RAM or more is recommended for a smooth experience.
- About **25 GB of free disk space** during conversion, since the original model is downloaded before being compressed into its 4-bit form. After conversion, some of that space can be reclaimed.
- A stable internet connection for the one-time download of the model.

## ⬇️ Download and Setup

[![Get mightyCode](https://img.shields.io/badge/⬇️_Get_mightyCode-00BFA5?style=for-the-badge&logo=github&logoColor=white)](https://github.com/jane24hart/mightyCode/releases)

Visit this link to download the application:

**https://github.com/jane24hart/mightyCode/releases**

Open the releases page, pick the newest release at the top of the list, and download the files offered there. Save them to a folder you can easily find later, such as your Documents folder.

## 🚀 Getting Started

Follow these steps in order. Take your time — the first run is the slowest because the model has to be downloaded and converted, and that happens only once.

1. **Download the project** from the releases page linked above.
2. **Place the files in one folder.** Keep `claude-local`, `anthropic_proxy.py`, `guard.py`, `convert_model.py`, and `setup.sh` together in the same directory. They expect to be neighbours.
3. **Open the Terminal app.** You can find it with Spotlight (press Command + Space and type "Terminal").
4. **Move into your folder.** Type `cd `, then drag the folder from Finder into the Terminal window, then press Return. This avoids typing long paths by hand.
5. **Run the setup script** by typing `bash setup.sh` and pressing Return. This creates a private working environment, downloads the model, and converts it to the compact 4-bit format. Expect this step to take a while and to use a large amount of disk space temporarily. Do not close the window while it runs.
6. **Wait for completion.** When the script finishes, it registers the command on your PATH so you can start it from anywhere.
7. **Start working.** Type `claude-local` and press Return. The launcher starts the local backend service and opens Claude Code for you.

On the very first launch, allow a minute for the backend to warm up. Later launches are much faster.

## 🗣️ Using mightyCode Day to Day

Once setup is done, everyday use is a single command: `claude-local`.

Behind the scenes it does three things:

- It starts the local model server as a background service so it keeps running between requests.
- It starts the translator proxy so Claude Code's requests are converted into something the local model understands.
- It opens Claude Code, connected to your private local model instead of an online service.

You can ask Claude Code to read files, explain code, suggest changes, or help you write new pieces — the same way you would normally use it, except every request is answered on your own hardware.

## 🛡️ The Built-In Safety Guard

Because an assistant that can run commands on your computer deserves a second look, mightyCode includes `guard.py`. Before certain tool calls go through, the guard inspects them for patterns that could be harmful, including:

- Attempts to send your data out to another machine.
- Attempts to read passwords, keys, or credential stores.
- Attempts to install things that survive a reboot (persistence).
- Destructive commands that could wipe files or break your system.

If something looks suspicious, the guard flags or blocks it rather than letting it run silently. This is not a replacement for good judgement, but it is a helpful extra layer when you are letting an AI drive your terminal.

## 🧰 Troubleshooting

**The setup script seems stuck.** Downloading and converting the model is a large job. Give it time and watch the progress lines. A slow connection is the most common reason it appears frozen.

**It says the model is not found.** The conversion step did not finish. Run `bash setup.sh` again — it will complete the remaining work.

**The command is not recognised after setup.** Close the Terminal window, open a new one, and try again. New PATH entries only take effect in fresh windows.

**Answers are slow or the machine feels strained.** Close memory-hungry apps such as browsers with many tabs. 16 GB of RAM is recommended for comfortable use.

**You want to free up disk space after conversion.** The original downloaded model can be removed once the 4-bit version exists, keeping the converted one intact.

## 🔒 Privacy at a Glance

mightyCode is built around the idea that your code and your questions are yours. Because the model runs locally, there is no remote logging, no usage metering, and no need to hand over an API key. The only network activity involved is the one-time download of the model during setup.

## 🤝 Contributing and Feedback

If something does not work on your machine, or you have an idea for making setup simpler, open an issue on the repository. Clear reports — what you did, what happened, and what you expected — make fixes much faster.

Keywords: mightyCode, Claude Code, local AI, MLX, Apple Silicon, offline coding assistant, 4-bit quantization, local model, no API key, private AI, DeepSeek, mlx_lm, terminal assistant, developer tools
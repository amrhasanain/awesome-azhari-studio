<div align="center">
    
# Awesome Azhari Studio

[![Download ZIP](https://img.shields.io/badge/Download-Repo%20ZIP-2EA44F?logo=github&logoColor=white)](https://github.com/amrhasanain/awesome-azhari-studio/archive/refs/heads/main.zip)

[![Claude](https://img.shields.io/badge/Claude-Plugin-D97757?logo=claude&logoColor=white)](https://claude.ai/plugins)
[![Claude Code](https://img.shields.io/badge/Claude_Code-Plugin-D97757?logo=claude&logoColor=white)](https://code.claude.com/docs/en/plugins/install)
[![Codex](https://img.shields.io/badge/Codex-Skill-10A37F?logo=openai&logoColor=white)](https://openai.com/codex/)
[![Google Antigravity](https://img.shields.io/badge/Google_Antigravity-Skill-4285F4?logo=google&logoColor=white)](https://antigravity.google/docs/skills/)
[![HyperFrames](https://img.shields.io/badge/HyperFrames-Rendering-6D28D9)](https://github.com/heygen-com/hyperframes)
[![Node.js](https://img.shields.io/badge/Node.js-22%2B-339933?logo=nodedotjs&logoColor=white)](https://nodejs.org/)
[![Python](https://img.shields.io/badge/Python-3-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![FFmpeg](https://img.shields.io/badge/FFmpeg-Required-007808?logo=ffmpeg&logoColor=white)](https://ffmpeg.org/)
</div>
Turn an audio recording into an animated film with Claude, Claude Code, Antigravity, or Codex and HyperFrames. The studio builds scenes around the recording, supports Arabic captions, and keeps the finished film the same length as the audio.

Music is turned off by default and must not be added to the final film. Subtle sound effects are welcome when they match the action. If the recording already contains music, the skill attempts to isolate the voice while preserving its timing. If the separation affects the voice or leaves audible music behind, provide a clean voice track.

## What’s in the folder

```text
Awesome-azhari-studio/
├── README.md
├── .gitignore
├── LICENSE
├── .claude-plugin/
│   └── marketplace.json
└── plugins/
    └── awesome-azhari-studio/
        ├── .antigravity-plugin/
        │   └── plugin.json
        ├── .claude-plugin/
        │   └── plugin.json
        ├── logo.png
        └── skills/
            └── awesome-azhari-studio/
                └── SKILL.md
```

Claude loads `SKILL.md` when you install the plugin.

## Before you start

For local video rendering, install Node.js 22 or later, Python 3, and FFmpeg with ffprobe. Node.js should include npm and npx. You can get them from [Node.js](https://nodejs.org/), [Python](https://www.python.org/downloads/), and [FFmpeg](https://ffmpeg.org/download.html).

On Windows, make sure the tools are on your PATH. Open a new PowerShell window and check that each command works.

```powershell
node --version
npm --version
npx --version
python --version
ffmpeg -version
ffprobe -version
```

The plugin doesn’t include the rendering tools or transcription models. Claude may need to download additional dependencies for your first project. Review any installation commands before running them.


## Install in Claude Desktop

1. Open **Customize → Plugins**.
2. Select **Add → Add marketplace → Add from a repository**.
3. Enter `github.com/amrhasanain/awesome-azhari-studio/`.
4. Add **Awesome Azhari Studio** from the marketplace.

## Claude Code on Windows

If Claude Code isn’t installed yet, follow the [official setup guide](https://code.claude.com/docs/en/setup). One Windows option is WinGet.

```powershell
winget install Anthropic.ClaudeCode
```

Open a new PowerShell window and check the installation with `claude --version`. Then add the marketplace from GitHub and install the plugin.

```powershell
claude plugin marketplace add https://github.com/amrhasanain/awesome-azhari-studio
claude plugin install awesome-azhari-studio@awesome-azhari-studio-marketplace
claude plugin list
```

The plugin installs at user scope by default, so you can use it across projects.

Open your video project folder in PowerShell and run `claude`. If a session was already open during installation, run `/reload-plugins` or start a new session. You can invoke the skill with

```text
/awesome-azhari-studio:awesome-azhari-studio
```

Then give Claude the path to your audio file.

### Use the skill in one project

For a project-only setup, copy `SKILL.md` from the folder shown above into `.claude/skills/awesome-azhari-studio/SKILL.md` inside your project. You can then use `/awesome-azhari-studio` in that project. There’s no need to install the plugin as well.

## Install in Google Antigravity
### Install with Antigravity CLI (`agy`)
Install directly from this branch in PowerShell:
```powershell
agy plugin install https://github.com/amrhasanain/awesome-azhari-studio/tree/antigravity
```
## Use

Start an Antigravity conversation, invoke `/awesome-azhari-studio`, and provide your audio file.

For example:

> /awesome-azhari-studio
> 
> Turn audio.wav into a 9:16 animated video. Preserve the voice and timing, add subtle sound effects where appropriate, and show me the preview before rendering.

The skill prepares a preview for review before the final render by default. The final delivery includes an MP4 and quality checks.

### Install from the GitHub ZIP on Windows

1. [Download the repository ZIP](https://github.com/amrhasanain/awesome-azhari-studio/archive/refs/heads/main.zip), or open the repository and select **Code → Download ZIP**.
2. Extract the ZIP. Open the extracted folder, then open `plugins`.
3. Copy the entire `awesome-azhari-studio` folder from inside `plugins`.
4. Press **Win + R**, enter the path below, and press Enter. Create the `plugins` folder if it doesn’t exist.

```text
%USERPROFILE%\.gemini\config\plugins
```

5. Paste `awesome-azhari-studio` into that folder. Make sure it contains `.antigravity-plugin/plugin.json` and `skills/awesome-azhari-studio/SKILL.md`.
6. Reopen Antigravity Desktop and look for **Awesome Azhari Studio** under **Plugins → Installed**.

To use it in chat, type `/awesome-azhari-studio` and provide your audio file.

This installs the plugin locally across your workspaces. It won’t appear in the public Marketplace unless it has been published there.

## Example prompt

```powershell
/awesome-azhari-studio
Turn audio.wav into a 9:16 animated video.
Keep the original voice and timing. Don’t add music. Use subtle sound
effects where they fit the action. Show me the preview before the final render.
```

By default, the studio pauses after preparing the preview. Reply with `go` to continue or send your notes. The final delivery should include an MP4 and a report on duration and quality checks.

## Troubleshooting

- **The plugin doesn’t appear.** Start a new session or run `/reload-plugins` in Claude Code. Check `claude plugin list` to confirm it’s installed.
- **Claude can’t find the marketplace.** Make sure the repository URL is accessible and contains `.claude-plugin/marketplace.json`.
- **A tool isn’t found.** Check your PATH and open a new terminal after installing the tool. For local rendering, use a local Code session.
- **Music remains in the voice track.** Voice separation can introduce artifacts. If the result isn’t clean, provide a music-free recording.
- **The ZIP won’t upload.** Use the plugin ZIP for the plugin uploader or the skill ZIP for the skill uploader. Check whether your account allows custom uploads.

## Official references

- [Install and manage Claude Code plugins](https://code.claude.com/docs/en/plugins/install)
- [Claude Code skills](https://code.claude.com/docs/en/skills)
- [Use plugins in Claude](https://support.claude.com/en/articles/13837440-use-plugins-in-claude)
- [Use skills in Claude](https://support.claude.com/en/articles/12512180-use-skills-in-claude)

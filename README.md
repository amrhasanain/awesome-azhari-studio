# Awesome Azhari Studio

[![Claude](https://img.shields.io/badge/Claude-Plugin-D97757?logo=claude&logoColor=white)](https://claude.ai/plugins)
[![Claude Code](https://img.shields.io/badge/Claude_Code-Plugin-D97757?logo=claude&logoColor=white)](https://code.claude.com/docs/en/plugins/install)
[![Google Antigravity](https://img.shields.io/badge/Google_Antigravity-Skill-4285F4?logo=google&logoColor=white)](https://antigravity.google/docs/skills/)
[![HyperFrames](https://img.shields.io/badge/HyperFrames-Rendering-6D28D9)](https://github.com/heygen-com/hyperframes)
[![Node.js](https://img.shields.io/badge/Node.js-22%2B-339933?logo=nodedotjs&logoColor=white)](https://nodejs.org/)
[![Python](https://img.shields.io/badge/Python-3-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![FFmpeg](https://img.shields.io/badge/FFmpeg-Required-007808?logo=ffmpeg&logoColor=white)](https://ffmpeg.org/)

Turn an audio recording into an animated film with Claude and HyperFrames. The studio builds scenes around the recording, supports Arabic captions, and keeps the finished film the same length as the audio.

Music is turned off by default and must not be added to the final film. Subtle sound effects are welcome when they match the action. If the recording already contains music, the skill attempts to isolate the voice while preserving its timing. If the separation affects the voice or leaves audible music behind, provide a clean voice track.

## What’s in the folder

```text
Awesome-azhari-studio/
├── README.md
├── LICENSE
├── .claude-plugin/marketplace.json
└── plugins/awesome-azhari-studio/
    ├── .claude-plugin/plugin.json
    └── skills/awesome-azhari-studio/SKILL.md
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

The original skill was written for Google Antigravity. When using it in Claude, ask Claude to use the appropriate Claude skill locations and adapt the setup steps to your environment.

## Claude Desktop

### Upload the plugin

1. Open **Plugins** in the sidebar. Depending on your version, you may find it under **Customize → Plugins**.
2. Choose **Add → Upload plugin** and select `awesome-azhari-studio-plugin.zip`.
3. Enable the plugin if prompted. If file creation is unavailable, check that **Create and edit files** or **Code execution and file creation** is enabled in Settings. Your organization may manage these settings.
4. Start a new conversation, attach your audio, and ask Claude to use Awesome Azhari Studio. Choose a screen format when prompted.

If you only want the skill, upload `awesome-azhari-studio-skill.zip` through **Skills → Create skill → Upload a skill**, if that option is available. You only need one of the two ZIP files.

Uploading a plugin to your account doesn’t give a chat automatic access to files on your computer. For local rendering, open the **Code** tab in Claude Desktop, start a local session, and select your project folder. Make sure the session can access the audio and the tools listed above.

## Claude Code on Windows

If Claude Code isn’t installed yet, follow the [official setup guide](https://code.claude.com/docs/en/setup). One Windows option is WinGet.

```powershell
winget install Anthropic.ClaudeCode
```

Open a new PowerShell window and check the installation with `claude --version`. Then add the local marketplace and install the plugin.

```powershell
claude plugin marketplace add "C:\Users\khali\Desktop\Awesome-azhari-studio"
claude plugin install awesome-azhari-studio@awesome-azhari-studio-marketplace
claude plugin list
```

If you move the folder, replace the path in the first command. The plugin installs at user scope by default, so you can use it across projects.

Open your video project folder in PowerShell and run `claude`. If a session was already open during installation, run `/reload-plugins` or start a new session. You can invoke the skill with

```text
/awesome-azhari-studio:awesome-azhari-studio
```

Then give Claude the path to your audio file.

### Use the skill in one project

For a project-only setup, copy `SKILL.md` from the folder shown above into `.claude/skills/awesome-azhari-studio/SKILL.md` inside your project. You can then use `/awesome-azhari-studio` in that project. There’s no need to install the plugin as well.

## Example prompt

```text
Use Awesome Azhari Studio to turn audio.wav into a 9:16 animated video.
Keep the original voice and timing. Don’t add music. Use subtle sound
effects where they fit the action. Show me the preview before the final render.
```

By default, the studio pauses after preparing the preview. Reply with `go` to continue or send your notes. The final delivery should include an MP4 and a report on duration and quality checks.

## Troubleshooting

- **The plugin doesn’t appear.** Start a new session or run `/reload-plugins` in Claude Code. Check `claude plugin list` to confirm it’s installed.
- **Claude can’t find the marketplace.** Make sure the path points to the folder containing `.claude-plugin/marketplace.json`.
- **A tool isn’t found.** Check your PATH and open a new terminal after installing the tool. For local rendering, use a local Code session.
- **Music remains in the voice track.** Voice separation can introduce artifacts. If the result isn’t clean, provide a music-free recording.
- **The ZIP won’t upload.** Use the plugin ZIP for the plugin uploader or the skill ZIP for the skill uploader. Check whether your account allows custom uploads.

## Official references

- [Install and manage Claude Code plugins](https://code.claude.com/docs/en/plugins/install)
- [Claude Code skills](https://code.claude.com/docs/en/skills)
- [Use plugins in Claude](https://support.claude.com/en/articles/13837440-use-plugins-in-claude)
- [Use skills in Claude](https://support.claude.com/en/articles/12512180-use-skills-in-claude)
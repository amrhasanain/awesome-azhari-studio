<div align="center">

# Awesome Azhari Studio
  
</div>

Create animated films from audio with HyperFrames, including Arabic captions, subtle sound effects, and quality checks.

## Install in Antigravity

Install directly from this branch in PowerShell:

```powershell
agy plugin install https://github.com/amrhasanain/awesome-azhari-studio/tree/antigravity
agy plugin list
```

For a local copy, validate and install the plugin directory:

```powershell
agy plugin validate .
agy plugin install .
```

## Requirements

For local rendering, install Node.js 22 or later with npm and npx, Python 3, and FFmpeg with ffprobe. The skill may need additional packages, fonts, and transcription models for the first project.

## Use

Start an Antigravity conversation, invoke `/awesome-azhari-studio`, and provide your audio file.

For example:
>/awesome-azhari-studio
> Turn audio.wav into a 9:16 animated video. Preserve the voice and timing, add subtle sound effects where appropriate, and show me the preview before rendering.

The skill prepares a preview for review before the final render by default. The final delivery includes an MP4 and quality checks.

## Marketplace

This branch supports installation from GitHub. A public Marketplace listing requires publication by Google after submitting the partner interest form.

## License

Apache-2.0. See [LICENSE](LICENSE).

# scoop-bucket

[Scoop](https://scoop.sh) bucket for [iLoveVideoEditor](https://ilovevideoeditor.com) tools.

## Install

```powershell
scoop bucket add ilovevideoeditor https://github.com/ilovevideoeditor/scoop-bucket
scoop install ilovevideoeditor
```

## Manifests

| Manifest          | Description                                                     |
| ----------------- | --------------------------------------------------------------- |
| `ilovevideoeditor` | Render videos from VideoJSON specs in your terminal or CI |

The manifest tracks [ilovevideoeditor/cli releases](https://github.com/ilovevideoeditor/cli/releases)
and is updated automatically by the Excavator workflow (checkver against GitHub
releases, hash from the published `.sha256` files).

# 🧰 Developer Tools

💡 **Good to know:** the repository has its own tools for making the product better, not only tests. They are WPF apps under [`tools/`](https://github.com/atc-net-apps/atc-soft-video-surveillance/tree/main/tools), built with the solution and never shipped. Use them when you change motion detection or the bounding boxes, or when a field test shows something the tests did not.

## 🗂️ The tools

| Tool | Folder | For | Use it to |
|---|---|---|---|
| 🔬 **Motion Lab** | `tools/AtcSoft.Video.Surveillance.Tools.MotionLab` | Developers | Step through a storybook scene or a recording picture by picture with the real detector and box overlay, the truth and the score; tune the settings live; play it as a live camera; sweep the settings over all scenes |
| 🟨🟥 **Detection Review** | `tools/AtcSoft.Video.Surveillance.Tools.DetectionReview` | Developers and testers | Make a picture every few seconds of a real recording with the detector's boxes (yellow), draw where they should be (red) or judge them quickly (Good, Okay, Bad, Skip), and compare the two |

```powershell
# Motion Lab: a storybook scene, a recording, or a sweep of the settings
dotnet run --project tools/AtcSoft.Video.Surveillance.Tools.MotionLab -- --storybook test/AtcSoft.Video.Surveillance.Storybook.Tests/Scenes/s05-car-human-cat.storybook.json --rate 15
dotnet run --project tools/AtcSoft.Video.Surveillance.Tools.MotionLab -- --recording path/to/recording.mkv
dotnet run --project tools/AtcSoft.Video.Surveillance.Tools.MotionLab -- --sweep test/AtcSoft.Video.Surveillance.Storybook.Tests/Scenes

# Detection Review: a recording, or a review folder made before
dotnet run --project tools/AtcSoft.Video.Surveillance.Tools.DetectionReview -c Release -- "tools-data\v1.5-short1\TAPO-C210-03_20261103_223244_113.mkv"
```

More on each: [Motion Lab](Motion-Detection-Storybook#%EF%B8%8F-motion-lab) and [Where the boxes should be](Motion-Detection-Storybook#-where-the-boxes-should-be) in the storybook page, and Detection Review's [README](https://github.com/atc-net-apps/atc-soft-video-surveillance/blob/main/tools/AtcSoft.Video.Surveillance.Tools.DetectionReview/README.md).

## 📁 `tools-data/`: the recordings the tools work on

Copies of real recordings (with their logs, settings and the reviews made of them) go in `tools-data/` at the root of the repository, one folder per test run (`v1.4`, `v1.5-short1`). Git ignores the folder: the recordings show someone's cameras and never go into the repository. Point the recording report at it with `ATCSOFT_BBOX_SAMPLES` (see [Motion detection storybook](Motion-Detection-Storybook)).

## 🔁 Improving the boxes, step by step

1. 🎥 **Record in the field.** Run CameraWall on a test PC with [diagnostics](Diagnostics) on, for hours or days.
2. 📥 **Copy what you need** into `tools-data/{run}`: the recordings, their companion files, the logs and `settings.json`.
3. 🟨🟥 **Review.** Open a recording in Detection Review and draw or judge the boxes. *Compare* writes `compare.md`: how far each box is off.
4. 🔬 **Find the cause and change the detector.** Step through the recording in Motion Lab; `--masks` in Detection Review shows what the detector saw.
5. 🔁 **Measure again.** *Run detector again* in Detection Review (or `--rerun`) runs the changed detector over every review: each review is a test of the next change.
6. 🎬 **Keep it.** A case worth keeping becomes a storybook scene or joins the corpus, so the [storybook tests](Motion-Detection-Storybook) fail if it ever gets worse; the [E2E walks](E2E-Smoke-Tests) cover the tools themselves.

## ➕ A new tool

A new tool goes under `tools/` as `AtcSoft.Video.Surveillance.Tools.{Name}`, joins the solution's `/tools/` folder and gets a line here. It follows the repository's rules (Atc controls, one dialog at a time) but is not translated. Each tool has a walk in the [E2E tests](E2E-Smoke-Tests) (`MotionLabSmokeTests`, `DetectionReviewSmokeTests`); a new tool gets one too, and writes its log to `{data}\logs` so the walk fails on a binding error.

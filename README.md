# ComfyUI Desktop Workflows

Six ComfyUI workflows for photo retouching, image-to-video, 3D reconstruction, clothing edits, and pose-guided editing.

| Shortcut | Opens |
| --- | --- |
| Retouch | [Qwen Image 2.1 Local Retouch HQ](workflows/retouch/local-retouch-hq.json) |
| Video | [Wan 2.2 Image-to-Video](workflows/video/wan-2.2-image-to-video.json) |
| 3D | [Pixal3D HQ with 1 to 4 views](workflows/3d/pixal3d-hq.json) |
| Clothing | [Clothes Swap by reference image](workflows/clothing/clothes-swap.json) |
| Pose | [Automatic Pose Guide](workflows/pose/automatic-pose-guide.json) |
| Pose Picker | [AI Pose Gallery](https://github.com/anhao/ai-pose-gallery-zh), a separate app for browsing pose references |
| Prompt | [Clothing Edit by Prompt](workflows/clothing/clothes-prompt-with-photo.json) |

## Quick start

1. Drag a workflow JSON onto the ComfyUI canvas.
2. Upload your own images in the **Load Image** nodes and select the model files shown in the loaders.
3. Set the prompt or other workflow parameters and click **Run**.

## Requirements

- **Retouch HQ** uses Qwen Image 2.1, the restoration LoRA, and SeedVR2.
- **Image-to-Video** uses Wan 2.2 I2V.
- **3D** uses Pixal3D and TRELLIS.
- **Automatic Pose Guide** uses DWPose, OpenPose Studio, and the local `PoseGuideSelector` extension from the original setup.

The repository contains workflow JSONs and this guide. The workflow files include the original node labels and prompts.

## Credits

The graphs use [ComfyUI](https://github.com/Comfy-Org/ComfyUI) and components from [Comfy-Org workflow templates](https://github.com/Comfy-Org/workflow_templates).

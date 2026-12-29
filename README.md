# ComfyUI Qwen Image 2.1 Workflows

Nine ComfyUI graphs for photo retouching, clothing edits, and pose transfer. [Local Retouch HQ](workflows/retouch/local-retouch-hq.json) is the graph opened by the LocalRetouch launcher. It supports masked compositing and an optional SeedVR2 restoration pass.

## Workflow gallery

- [Local Retouch HQ](workflows/retouch/local-retouch-hq.json)
- [Automatic Pose Guide](workflows/pose/automatic-pose-guide.json)
- [Clothes Prompt with Photo](workflows/clothing/clothes-prompt-with-photo.json)
- [Clothes Swap](workflows/clothing/clothes-swap.json)
- [Edit by Prompt](workflows/clothing/edit-by-prompt.json)
- [Local Retouch + SeedVR2](workflows/retouch/local-retouch-seedvr2.json)
- [Local Retouch](workflows/retouch/local-retouch.json)
- [Pose ControlNet](workflows/pose/pose-controlnet.json)
- [Pose Transfer from Sketch](workflows/pose/pose-transfer-from-sketch.json)

## Quick start

1. Drag a JSON onto the ComfyUI canvas.
2. Upload your own files in the **Load Image** nodes. Clothing swap uses a garment reference, and pose graphs use a pose reference.
3. Enter your edit prompt. In **Local Retouch HQ**, paint the desired area in **Mask Editor** and enable the mask compositing switch to apply it.
4. Select the models and click **Run**. The graph labels are primarily in Russian.

## Models

| Folder under ComfyUI/models | Checkpoints |
| --- | --- |
| diffusion_models | qwen_image_2.1_int8_convrot.safetensors |
| text_encoders | qwen3vl_8b_int8_convrot.safetensors and qwen3.5_9b_qwen_image_2.1_pe_i2i.int8_convrot.safetensors (prompt enhancer) |
| vae | qwen_image_2.1_vae_bf16.safetensors |
| loras | qwen-image-2.1-restore.safetensors (retouch graphs) |
| diffusion_models and vae | seedvr2_7b_sharp_int8_convrot.safetensors and seedvr2_ema_vae_fp16.safetensors (HQ and SeedVR2 graphs) |
| model_patches | qwen_image_2.1_fun_controlnet_union_int8_convrot.safetensors (Pose ControlNet and Automatic Pose Guide) |

See the [Comfy-Org Qwen Image 2.1 model repository](https://huggingface.co/Comfy-Org/Qwen-Image-2.1) for the base Qwen checkpoints.

## Pose extensions

Pose ControlNet and Automatic Pose Guide require `DWPreprocessor` from [comfyui_controlnet_aux](https://github.com/Fannovel16/comfyui_controlnet_aux) and `OpenPoseStudio` from ComfyUI-OpenPose-Studio. Automatic Pose Guide additionally needs the local `PoseGuideSelector` extension from the original setup.

## Credits

The graphs build on [ComfyUI](https://github.com/Comfy-Org/ComfyUI) and [Comfy-Org workflow templates](https://github.com/Comfy-Org/workflow_templates). Models and extensions are distributed by their respective upstream projects.

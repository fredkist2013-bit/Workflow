# ComfyUI Workflows: Wan 2.1 Video & Flux Nunchaku Image Generation

This repository contains two ComfyUI workflows:

1.  **WAN 2.1 Video Generation & Upscale**: Generates video using the Wan 2.1 Image-to-Video model (GGUF version), upscales the result, and performs frame interpolation.
2.  **Flux Nunchaku Image Generation**: Generates images using the Flux model accelerated with Nunchaku, including options for upscaling and inpainting.

## Loading Workflows

You can load these workflows directly into ComfyUI by dragging and dropping the `.png` files below onto the ComfyUI canvas.

### 1. WAN 2.1 Video Generation & Upscale

![WAN 2.1 Video Workflow](wan2.1+upscale+framegen-gguf-video.png)

*Workflow file: `wan2.1+upscale+framegen-gguf-video.json`*

### 2. Flux Nunchaku Image Generation

![Flux Nunchaku Image Workflow](flux-nunchaku-image.png)

*Workflow file: `flux-nunchaku-image.json`*

## Prerequisites

### 1. ComfyUI

Ensure you have a working installation of ComfyUI. You can find it here:
*   [ComfyUI GitHub Repository](https://github.com/comfyanonymous/ComfyUI)

### 2. ComfyUI Manager

It is highly recommended to install the [ComfyUI Manager](https://github.com/ltdrdata/ComfyUI-Manager) to easily install the required custom nodes.

### 3. Custom Nodes

Install the following custom nodes using the ComfyUI Manager or manually:

**Required for Both Workflows:**
*   `ComfyUI-KJNodes` (kijai)
*   `rgthree-comfy`

**Required for WAN 2.1 Video Workflow:**
*   `ComfyUI-VideoHelperSuite`
*   `ComfyUI-GGUF` (city96)
*   `ComfyUI Frame Interpolation`

**Required for Flux Nunchaku Image Workflow:**
*   `ComfyUI-Detail-Daemon`
*   `cg-use-everywhere`
*   `ComfyUI-Impact-Pack`
*   `ComfyUI-Custom-Scripts`
*   `ComfyUI-Image-Saver`
*   `ComfyUI-Easy-Use`
*   `Mikey Nodes`
*   `ComfyUI-CustomScheduler`
*   `sd-dynamic-thresholding`
*   `ComfyUI-nunchaku` (mit-han-lab)
*   `Comfyroll Custom Nodes`
*   `ComfyUI_ExtraModels` (city96)
*   `SDXL Prompt Styler` (hylarucoder/ComfyUI-Eagle-PNGInfo)

*If any nodes are missing upon loading the workflow, you can usually install them using the "Install Missing Custom Nodes" button in the ComfyUI Manager.*

### 4. Models

Download the required models and place them in the specified directories within your `ComfyUI/models/` folder:

*   **Wan 2.1 Image-to-Video Model (GGUF - Choose one quantization):**
    *   Save in: `ComfyUI/models/gguf/` (Create this folder if it doesn't exist)
    *   Download from: [https://huggingface.co/city96/Wan2.1-I2V-14B-480P-gguf/tree/main](https://huggingface.co/city96/Wan2.1-I2V-14B-480P-gguf/tree/main)
    *   *Note: The workflow uses `wan2.1-i2v-14b-480p-Q6_K.gguf`.*

*   **Wan 2.1 Text Encoder:**
    *   Save in: `ComfyUI/models/text_encoders/wan/` (Create the `wan` subfolder)
    *   Download `umt5_xxl_fp8_e4m3fn_scaled.safetensors` from: [https://huggingface.co/Comfy-Org/Wan_2.1_ComfyUI_repackaged/tree/main/split_files/text_encoders](https://huggingface.co/Comfy-Org/Wan_2.1_ComfyUI_repackaged/tree/main/split_files/text_encoders)

*   **Wan 2.1 VAE:**
    *   Save in: `ComfyUI/models/vae/wan/` (Create the `wan` subfolder)
    *   Download `wan_2.1_vae.safetensors` from: [https://huggingface.co/Comfy-Org/Wan_2.1_ComfyUI_repackaged/tree/main/split_files/vae](https://huggingface.co/Comfy-Org/Wan_2.1_ComfyUI_repackaged/tree/main/split_files/vae)

*   **Wan 2.1 Image Encoder (CLIP Vision):**
    *   Save in: `ComfyUI/models/clip_vision/`
    *   Download `clip_vision_h.safetensors` from: [https://huggingface.co/Comfy-Org/Wan_2.1_ComfyUI_repackaged/tree/main/split_files/clip_vision](https://huggingface.co/Comfy-Org/Wan_2.1_ComfyUI_repackaged/tree/main/split_files/clip_vision)

*   **Upscale Models (Examples used in workflows):**
    *   Save in: `ComfyUI/models/upscale_models/`
    *   `RealESRGAN_x2plus.pth` (Used in WAN workflow)
    *   `x1_ITF_SkinDiffDetail_Lite_v1.pth` (Used in Flux workflow)
    *   *Note: You can find these and other upscalers online.*

*   **Flux Models (Required for Flux Image Generation Workflow):**
    *   **Text Encoders:**
        *   Save in: `ComfyUI/models/text_encoders/flux/` (Create the `flux` subfolder)
        *   `t5xxl_fp16.safetensors`:
            *   Download from: [https://huggingface.co/comfyanonymous/flux_text_encoders/blob/main/t5xxl_fp16.safetensors](https://huggingface.co/comfyanonymous/flux_text_encoders/blob/main/t5xxl_fp16.safetensors)
        *   `Long-ViT-L-14-BEST-GmP-smooth-ft.safetensors`:
            *   Download from: [https://huggingface.co/zer0int/LongCLIP-GmP-ViT-L-14/blob/main/Long-ViT-L-14-BEST-GmP-smooth-ft.safetensors](https://huggingface.co/zer0int/LongCLIP-GmP-ViT-L-14/blob/main/Long-ViT-L-14-BEST-GmP-smooth-ft.safetensors)
    *   **DiT Model (Flux Image Generation):**
        *   Save in: `ComfyUI/models/diffusion_models/jib-mix-svdq/` (or adjust path in workflow)
        *   Model used: `jib-mix-svdq` (4-bit SVDQuant version for Nunchaku)
        *   Download from: [https://civitai.com/models/686814/jib-mix-flux](https://civitai.com/models/686814/jib-mix-flux)
        *   *Note: Follow the download/extraction instructions on the CivitAI page. This model is specifically for image generation via Nunchaku.*
    *   **VAE:**
        *   Save in: `ComfyUI/models/vae/`
        *   `ae.sft` (or compatible Flux.1 VAE):
            *   Download from: [https://huggingface.co/camenduru/FLUX.1-dev/blob/refs%2Fpr%2F1/ae.sft](https://huggingface.co/camenduru/FLUX.1-dev/blob/refs%2Fpr%2F1/ae.sft)

*   **ControlNet Model (Required for Flux Workflow - ControlNet path):**
    *   Save in: `ComfyUI/models/controlnet/`
    *   `Flux1_Dev_Controlnet_Union_Pro.safetensors` (Rename `diffusion_pytorch_model.safetensors` to this if needed):
        *   Download from: [https://huggingface.co/Shakker-Labs/FLUX.1-dev-ControlNet-Union-Pro/blob/main/diffusion_pytorch_model.safetensors](https://huggingface.co/Shakker-Labs/FLUX.1-dev-ControlNet-Union-Pro/blob/main/diffusion_pytorch_model.safetensors)

### 5. LoRAs (Required for Flux Workflow)

Download and place them in `ComfyUI/models/loras/` (or subfolders as specified in the workflow):

*You may search for LoRAs on platforms like Civitai or HuggingFace.*

### 6. Nunchaku Compilation (Flux Workflow)

The Flux workflow utilizes Nunchaku for acceleration. Depending on your GPU architecture (especially newer ones like Ada or Hopper), you might need to compile a custom Python wheel for Nunchaku.

*   **Nunchaku GitHub:** [https://github.com/mit-han-lab/nunchaku](https://github.com/mit-han-lab/nunchaku)
*   Follow the instructions on the Nunchaku GitHub page to compile the wheel specific to your GPU setup. Install the custom wheel in your ComfyUI's Python environment.

## Usage

1.  Ensure all prerequisites (ComfyUI, custom nodes, models, LoRAs) are installed and placed in the correct directories.
2.  Launch ComfyUI.
3.  Drag and drop either `wan2.1+upscale+framegen-gguf-video.png` or `flux-nunchaku-image.png` onto the ComfyUI interface.
4.  Verify that all nodes load correctly. If nodes are red, double-check that the required custom nodes are installed and that ComfyUI has been restarted.
5.  Adjust prompts, seeds, model paths (if different from defaults), and other settings as desired.
6.  Click "Run" to run the workflow.

Enjoy! 
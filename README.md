<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <img alt="IxMxAMAR" src="assets/banner-light.svg" width="100%">
</picture>

I build tools that run AI on the computer you already own, and GPU code that makes it faster. I'm a freelance developer, open to remote work: [officialamrendrasingh@gmail.com](mailto:officialamrendrasingh@gmail.com)

<table>
<tr>
<td width="50%" valign="top">

### [Rigma](https://github.com/IxMxAMAR/rigma)

Runs AI chat models on your own PC. It checks your graphics card and memory, works out which model and settings fit, and opens a chat window in your browser.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/rigma-dark.svg">
  <img alt="Rigma's plan for a 35B model on a 16 GB RX 9070 XT: expert weights of 32 layers on the card, 8 in system RAM" src="assets/rigma-light.svg" width="100%">
</picture>

What Rigma chose for my RX 9070 XT. Each square is one layer's expert weights.

Install it with `pip install rigma`, then run `rigma up`.

</td>
<td width="50%" valign="top">

### [Raggity](https://github.com/IxMxAMAR/raggity)

Answers questions from your own notes, documents and PDFs, and cites its sources. It can run fully on your own PC through Ollama.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/raggity-dark.svg">
  <img alt="Asked who won the 2032 FIFA World Cup, Raggity answers: I don't have enough information in your knowledge base to answer that." src="assets/raggity-light.svg" width="100%">
</picture>

Raggity's real answer to a question that the files it searched didn't cover.

Install it with `pip install raggity`, then run `rag init`.

</td>
</tr>
</table>

## [SageAttention-RDNA4](https://github.com/IxMxAMAR/SageAttention-RDNA4)

Faster attention for image and video models on AMD's RX 9070 and 9070 XT. Windows wheels are prebuilt, and ComfyUI switches it on with `--use-sage-attention`.

<picture>
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="assets/chart-phone-dark.svg">
  <source media="(max-width: 600px)" srcset="assets/chart-phone-light.svg">
  <source media="(prefers-color-scheme: dark)" srcset="assets/chart-dark.svg">
  <img alt="SageAttention-RDNA4 takes 42 to 94 percent of comfy-kitchen's time per call across all twelve head sizes from 32 to 256" src="assets/chart-light.svg" width="100%">
</picture>

A full Krea2 render takes 2.13 seconds per step with it, 2.17 with comfy-kitchen and 2.45 with PyTorch's own attention. Everything was measured on an RX 9070 XT, and the chart is against comfy-kitchen 0.2.43. [All results and how they were measured](https://github.com/IxMxAMAR/SageAttention-RDNA4#results)

## ComfyUI node packs

Eight packs with more than 6,600 downloads on the [Comfy Registry](https://registry.comfy.org/publishers/ixmxamar).

| Pack | What it adds to ComfyUI |
|:---|:---|
| [NanoBanana2](https://github.com/IxMxAMAR/ComfyUI-NanoBanana2) | Google Gemini: images, text, vision, speech, music and video |
| [ElevenLabs-Pro](https://github.com/IxMxAMAR/ComfyUI-ElevenLabs-Pro) | Speech, voice cloning, sound effects, music and transcription |
| [NanoBanana-FaceSwap](https://github.com/IxMxAMAR/ComfyUI-NanoBanana-FaceSwap) | Face and head replacement from reference photos |
| [Kling-Direct](https://github.com/IxMxAMAR/ComfyUI-Kling-Direct) | Kling video, image and audio with your own API key |
| [API-Toolkit](https://github.com/IxMxAMAR/ComfyUI-API-Toolkit) | Kling, ElevenLabs and Gemini in one install, 77 nodes |
| [Utility-MegaPack](https://github.com/IxMxAMAR/ComfyUI-Utility-MegaPack) | 167 everyday operations in 7 nodes |
| [Masterworks](https://github.com/IxMxAMAR/ComfyUI-IxMxAMAR-Masterworks) | 12 ready-made workflows that combine the packs above |
| [MOSS-Image DyPE-M](https://github.com/IxMxAMAR/comfyui-mossdype) | Renders MOSS-Image past the 4 MP it was trained on |

## More projects

- [ComfyUI-Ultimate](https://github.com/IxMxAMAR/ComfyUI-Ultimate): a RunPod image that starts with ComfyUI and 29 node packs installed. [ComfyUI-Ultimate-ST](https://github.com/IxMxAMAR/ComfyUI-Ultimate-ST) adds SillyTavern chat.
- [LoRA-Dataset-Forge](https://github.com/IxMxAMAR/LoRA-Dataset-Forge): turns two photos of a character into a captioned training set.
- [Research and Innovation](https://github.com/IxMxAMAR/Research-and-Innovation): three papers on the physical limits of PCIe, memory and interconnects.
- [Aria](https://github.com/IxMxAMAR/Aria): an experimental UEFI hypervisor in C. It builds, but it hasn't been run on hardware yet.

## Fixes sent upstream

These pull requests are open and waiting for review.

- bitsandbytes: [load ROCm builds on Windows](https://github.com/bitsandbytes-foundation/bitsandbytes/pull/2102) and [use the right warp size on each AMD GPU](https://github.com/bitsandbytes-foundation/bitsandbytes/pull/2101)
- ComfyUI: [stop the 403 error when another site links to it](https://github.com/Comfy-Org/ComfyUI/pull/16584)
- SD.Next: [leave the GPU version alone on RX 9000 cards](https://github.com/vladmandic/sdnext/pull/5351)

You can also find me on [Hugging Face](https://huggingface.co/IxMxAMAR).

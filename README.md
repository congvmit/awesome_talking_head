# Awesome Talking Head Generation [![Awesome](https://cdn.rawgit.com/sindresorhus/awesome/d7305f38d29fed78fa85652e3a63e154dd8e8829/media/badge.svg)](https://github.com/sindresorhus/awesome)

A comprehensive curated list of papers, codes, datasets, and resources for **Talking Head Generation** research. This collection covers audio-driven, image-driven, text-driven methods, as well as NeRF, 3D Gaussian Splatting, and other cutting-edge techniques.

> 🔆 **Last Updated:** January 2026  
> 📩 **Contributions Welcome:** Feel free to submit PRs for missing papers, new papers, or corrections!

---

## 📑 Table of Contents

- [Surveys](#surveys)
- [Datasets](#datasets)
- [Audio-Driven Methods](#audio-driven-methods)
  - [2025](#audio-2025)
  - [2024](#audio-2024)
  - [2023](#audio-2023)
  - [2022](#audio-2022)
  - [2021 and Earlier](#audio-2021-and-earlier)
- [Image-Driven Methods](#image-driven-methods)
  - [2025](#image-2025)
  - [2024](#image-2024)
  - [2023](#image-2023)
  - [2022](#image-2022)
  - [2021 and Earlier](#image-2021-and-earlier)
- [Text-Driven Methods](#text-driven-methods)
- [NeRF & 3D Gaussian Splatting](#nerf--3d-gaussian-splatting)
  - [3D Gaussian Splatting](#3d-gaussian-splatting)
  - [NeRF-based Methods](#nerf-based-methods)
  - [3D Mesh & Avatar](#3d-mesh--avatar)
- [Evaluation Metrics](#evaluation-metrics)
- [Tools & Software](#tools--software)
- [Related Research Groups](#related-research-groups)

---

## Surveys

| Year | Title | Venue | Links |
|------|-------|-------|-------|
| 2025 | Advancing Talking Head Generation: A Comprehensive Survey of Multi-Modal Methodologies, Datasets, Evaluation Metrics, and Loss Functions | arXiv | [Paper](http://arxiv.org/abs/2507.02900v1) |
| 2024 | A Comparative Study of Perceptual Quality Metrics for Audio-driven Talking Head Videos | arXiv | [Paper](http://arxiv.org/abs/2403.06421v1) [Code](https://github.com/zwx8981/ADTH-QA) |
| 2024 | Deepfake Generation and Detection: A Benchmark and Survey | arXiv | [Paper](https://arxiv.org/abs/2403.17881v1) [Code](https://github.com/flyingby/Awesome-Deepfake-Generation-and-Detection) |
| 2024 | A Survey on 3D Human Avatar Modeling — From Reconstruction to Generation | arXiv | [Paper](http://arxiv.org/abs/2406.04253v1) |
| 2024 | Neural Radiance Fields: Past, Present, and Future | arXiv | [Paper](https://arxiv.org/pdf/2304.10050.pdf) |
| 2024 | A Survey on 3D Gaussian Splatting | arXiv | [Paper](https://arxiv.org/pdf/2401.03890.pdf) |
| 2023 | From Pixels to Portraits: A Comprehensive Survey of Talking Head Generation Techniques and Applications | arXiv | [Paper](https://arxiv.org/abs/2308.16041) |
| 2024 | A Comprehensive Taxonomy and Analysis of Talking Head Synthesis: Techniques for Portrait Generation, Driving Mechanisms, and Editing | arXiv | [Paper](https://arxiv.org/abs/2406.10553) |
| 2023 | Human-Computer Interaction System: A Survey of Talking-Head Generation | IEEE | [Paper](https://www.mdpi.com/2079-9292/12/1/218) |
| 2022 | Deep Learning for Visual Speech Analysis: A Survey | arXiv | [Paper](https://arxiv.org/abs/2205.10839) |
| 2020 | What comprises a good talking-head video generation?: A Survey and Benchmark | arXiv | [Paper](https://arxiv.org/abs/2005.03201) |

---

## Datasets

### Audio-Visual Datasets

| Dataset | Description | Download |
|---------|-------------|----------|
| **VoxCeleb1** | Over 100,000 utterances from 1,251 celebrities extracted from YouTube videos | [Link](https://www.robots.ox.ac.uk/~vgg/data/voxceleb/vox1.html) |
| **VoxCeleb2** | Largest public audio-visual dataset, primarily for speaker recognition. Requires 300GB+ storage | [Link](https://www.robots.ox.ac.uk/~vgg/data/voxceleb/vox2.html) |
| **HDTF** | High-definition Talking-Face Dataset with ~362 videos totaling 15.8 hours at 720P/1080P | [Link](https://github.com/MRzzm/HDTF) |
| **TalkingHead-1KH** | 500k video clips, ~80k at 512x512+ resolution under permissive licenses | [Link](https://github.com/tcwang0509/TalkingHead-1KH) |
| **CelebV-HQ** | 35,666 high-quality clips (512x512+), 15,653 identities, 83 facial attributes | [Link](https://github.com/CelebV-HQ/CelebV-HQ) |
| **MEAD** | Emotional talking head dataset with 8 emotions at 3 intensity levels | [Link](https://github.com/uniBruce/Mead) |
| **LRW** | Lip Reading in the Wild - 1000+ speakers, 29-frame clips with diverse speaking styles | [Link](https://www.robots.ox.ac.uk/~vgg/data/lip_reading/lrw1.html) |
| **AVSpeech** | Large-scale audio-visual speech dataset | [Link](https://looking-to-listen.github.io/avspeech/) |
| **CREMA-D** | 7,442 clips from 91 actors expressing 6 emotions at 4 intensity levels | [Link](https://github.com/CheyneyComputerScience/CREMA-D) |
| **Hallo3** | Training data for Hallo3 model | [Link](https://huggingface.co/datasets/fudan-generative-ai/hallo3_training_data) |

### Specialized Datasets

| Dataset | Description | Download |
|---------|-------------|----------|
| **MultiTalk** | 420+ hours across 20 languages, 293,812 clips at 512x512, 25fps | [Link](https://github.com/postech-ami/MultiTalk/tree/main/MultiTalk_dataset) |
| **VFHQ** | 16,000+ high-fidelity clips for video face super-resolution | [Link](https://liangbinxie.github.io/projects/vfhq) |
| **Faceforensics++** | Deepfake detection benchmark dataset | [Link](https://github.com/ondyari/FaceForensics) |
| **ObamaSet** | Specialized dataset focused on Barack Obama's visual speech | [Link](https://github.com/supasorn/synthesizing_obama_network_training) |
| **CN-CVS** | Large-scale Mandarin Chinese visual-speech dataset | [Link](https://cnceleb.org) |
| **DH-FaceVid-1K** | 1,200 hours, 270,043 clips from 20,000+ individuals with multi-ethnic coverage | [Link](https://luna-ai-lab.github.io/DH-FaceVid-1K/) |

### 3D Datasets

| Dataset | Description | Download |
|---------|-------------|----------|
| **MMFace4D** | 35,000+ sequences from 431 subjects for audio-driven 3D facial animation | [Link](https://wuhaozhe.github.io/mmface4d/) |
| **VOCA** | 4D-face dataset with ~29 minutes of 4D face scans and synchronized audio | [Link](https://voca.is.tue.mpg.de/) |
| **Multiface** | 65TB high-quality multi-view recordings from 13 people with various expressions | [Link](https://github.com/facebookresearch/multiface) |
| **BIWI** | 3D Audiovisual Corpus of Affective Communication | [Link](https://data.vision.ee.ethz.ch/cvl/datasets/b3dac2.en.html) |

---

## Audio-Driven Methods

### Audio 2025

| Name | Title | Venue | Links |
|------|-------|-------|-------|
| **OmniHuman-1** | Rethinking the Scaling-Up of One-Stage Conditioned Human Animation Models | ICCV 2025 | [Paper](https://arxiv.org/abs/2502.01061) [Project](https://omnihuman-lab.github.io/) |
| **MoDA** | Multi-modal Diffusion Architecture for Talking Head Generation | arXiv | [Paper](https://arxiv.org/abs/2507.03256) [Project](https://lixinyyang.github.io/MoDA.github.io/) | 🔥 *Trending*
| **DiTalker** | A Unified DiT-based Framework for High-Quality and Speaking Styles Controllable Portrait Animation | arXiv | [Paper](https://arxiv.org/abs/2508.06511) [Project](https://thenameishope.github.io/DiTalker/) | 🔥 *Trending*
| **MVPortrait** | Text-Guided Motion and Emotion Control for Multi-view Vivid Portrait Animation | arXiv | [Paper](https://arxiv.org/abs/2503.19383) | 🔥 *Trending*
| **ACTalker** | Audio-visual Controlled Video Diffusion with Masked Selective State Spaces Modelling | arXiv | [Paper](https://arxiv.org/abs/2504.02542) [Project](https://harlanhong.github.io/publications/actalker/index.html) | 🔥 *Trending*
| **OmniAvatar** | Efficient Audio-Driven Avatar Video Generation with Adaptive Body Animation | arXiv | [Paper](https://arxiv.org/abs/2506.18866) [Code](https://github.com/Omni-Avatar/OmniAvatar) |
| **EchoMimicV2** | Towards Striking, Simplified, and Semi-Body Human Animation | CVPR 2025 | [Paper](https://arxiv.org/abs/2411.10061) [Code](https://github.com/antgroup/echomimic_v2) |
| **Sonic** | Shifting Focus to Global Audio Perception in Portrait Animation | CVPR 2025 | [Paper](http://arxiv.org/abs/2411.16331v3) |
| **HunyuanPortrait** | Implicit Condition Control for Enhanced Portrait Animation | CVPR 2025 | [Paper](https://arxiv.org/abs/2503.18860) [Code](https://github.com/kkakkkka/HunyuanPortrait) |
| **Teller** | Real-Time Streaming Audio-Driven Portrait Animation with Autoregressive Motion Generation | CVPR 2025 | [Paper](http://arxiv.org/abs/2503.18429v1) |
| **Loopy** | Taming Audio-Driven Portrait Avatar with Long-Term Motion Dependency | ICLR 2025 (Oral) | [Paper](https://arxiv.org/abs/2409.02634) [Project](https://loopyavatar.github.io/) |
| **FADA** | Fast Diffusion Avatar Synthesis with Mixed-Supervised Multi-CFG Distillation | CVPR 2025 | [Paper](http://arxiv.org/abs/2412.16915v2) |
| **MobilePortrait** | Real-Time One-Shot Neural Head Avatars on Mobile Devices | CVPR 2025 | [Paper](http://arxiv.org/abs/2407.05712v3) |
| **KeyFace** | Expressive Audio-Driven Facial Animation for Long Sequences via KeyFrame Interpolation | CVPR 2025 | [Paper](http://arxiv.org/abs/2503.01715v1) |
| **MuseTalk** | Real-Time High-Fidelity Video Dubbing via Spatio-Temporal Sampling | arXiv | [Paper](https://arxiv.org/abs/2410.10122) [Code](https://github.com/TMElyralab/MuseTalk) |
| **LatentSync** | Audio Conditioned Latent Diffusion Models for Lip Sync | arXiv | [Paper](https://arxiv.org/abs/2412.09262) [Code](https://github.com/bytedance/LatentSync) |
| **InsTaG** | Learning Personalized 3D Talking Head from Few-Second Video | CVPR 2025 | [Paper](https://arxiv.org/abs/2502.20387) |

### Audio 2024

| Name | Title | Venue | Links |
|------|-------|-------|-------|
| **EMO** | Emote Portrait Alive - Generating Expressive Portrait Videos with Audio2Video Diffusion Model | arXiv | [Paper](https://arxiv.org/abs/2402.17485) [Project](https://humanaigc.github.io/emote-portrait-alive/) [Code](https://github.com/HumanAIGC/EMO) |
| **VASA-1** | Lifelike Audio-Driven Talking Faces Generated in Real Time | NeurIPS 2024 (Oral) | [Paper](https://arxiv.org/abs/2404.10667) [Project](https://www.microsoft.com/en-us/research/project/vasa-1/) |
| **Real3D-Portrait** | One-shot Realistic 3D Talking Portrait Synthesis | ICLR 2024 | [Paper](https://arxiv.org/abs/2401.08503) [Project](https://real3dportrait.github.io/) [Code](https://github.com/yerfor/Real3DPortrait) |
| **Hallo** | Hierarchical Audio-Driven Visual Synthesis for Portrait Image Animation | arXiv | [Paper](https://arxiv.org/abs/2406.08801) [Code](https://github.com/fudan-generative-vision/hallo) |
| **Hallo2** | Long-Duration and High-Resolution Audio-Driven Portrait Image Animation | ICLR 2025 | [Paper](https://arxiv.org/abs/2410.07718) |
| **EchoMimic** | Lifelike Audio-Driven Portrait Animations through Editable Landmark Conditions | AAAI 2025 | [Paper](https://arxiv.org/abs/2407.08136) [Code](https://github.com/BadToBest/EchoMimic) |
| **AniPortrait** | Audio-Driven Synthesis of Photorealistic Portrait Animations | arXiv | [Paper](https://arxiv.org/abs/2403.17694) [Code](https://github.com/Zejun-Yang/AniPortrait) |
| **EDTalk** | Efficient Disentanglement for Emotional Talking Head Synthesis | ECCV 2024 (Oral) | [Paper](https://arxiv.org/abs/2404.01647) [Code](https://github.com/tanshuai0219/EDTalk) |
| **V-Express** | Conditional Dropout for Progressive Training of Portrait Video Generation | Tech Report | [Paper](https://arxiv.org/abs/2406.02511) |
| **SadTalker** | Learning Realistic 3D Motion Coefficients for Stylized Audio-Driven Talking Head Animation | CVPR 2023 | [Paper](https://arxiv.org/abs/2211.12194) [Code](https://github.com/OpenTalker/SadTalker) |
| **LivePortrait** | Efficient Portrait Animation with Stitching and Retargeting Control | arXiv | [Paper](https://arxiv.org/abs/2407.03168) [Code](https://github.com/KwaiVGI/LivePortrait) |
| **MEMO** | Memory-Guided Diffusion for Expressive Talking Video Generation | arXiv | [Paper](https://arxiv.org/abs/2412.04448) [Code](https://github.com/memoavatar/memo) |
| **FLOAT** | Generative Motion Latent Flow Matching for Audio-driven Talking Portrait | ICCV 2025 | [Paper](https://arxiv.org/abs/2412.01064) [Project](https://deepbrainai-research.github.io/float/) |
| **LetsTalk** | Latent Diffusion Transformer for Talking Video Synthesis | arXiv | [Paper](https://arxiv.org/abs/2411.16748) [Code](https://github.com/zhang-haojie/letstalk) |
| **DAWN** | Dynamic Frame Avatar with Non-autoregressive Diffusion Framework | arXiv | [Paper](https://arxiv.org/abs/2410.13726) [Code](https://github.com/Hanbo-Cheng/DAWN-pytorch) |
| **JoyVASA** | Portrait and Animal Image Animation with Diffusion-Based Audio-Driven Generation | arXiv | [Paper](https://arxiv.org/abs/2411.09209) [Code](https://github.com/jdh-algo/JoyVASA) |
| **VQTalker** | Multilingual Talking Avatars through Facial Motion Tokenization | arXiv | [Paper](https://arxiv.org/abs/2412.09892) |
| **PortraitTalk** | Towards Customizable One-Shot Audio-to-Talking Face Generation | arXiv | [Paper](https://arxiv.org/abs/2412.07754) |
| **IF-MDM** | Implicit Face Motion Diffusion Model for High-Fidelity Realtime Talking Head Generation | arXiv | [Paper](https://arxiv.org/abs/2412.04000) |
| **INFP** | Audio-Driven Interactive Head Generation in Dyadic Conversations | arXiv | [Paper](https://arxiv.org/abs/2412.04037) [Project](https://grisoon.github.io/INFP/) |
| **Hallo3** | Highly Dynamic and Realistic Portrait Image Animation with Diffusion Transformer Networks | arXiv | [Paper](https://arxiv.org/abs/2412.00733) |
| **Ditto** | Motion-Space Diffusion for Controllable Realtime Talking Head Synthesis | arXiv | [Paper](https://arxiv.org/abs/2411.19509) |
| **EmotiveTalk** | Expressive Talking Head Generation through Audio Information Decoupling and Emotional Video Diffusion | arXiv | [Paper](https://arxiv.org/abs/2411.16726) |
| **LES-Talker** | Fine-Grained Emotion Editing for Talking Head Generation in Linear Emotion Space | arXiv | [Paper](https://arxiv.org/abs/2411.09268) [Project](https://peterfanfan.github.io/LES-Talker/) |
| **HelloMeme** | Integrating Spatial Knitting Attentions to Embed High-Level and Fidelity-Rich Conditions in Diffusion Models | arXiv | [Paper](https://arxiv.org/abs/2410.22901) [Code](https://github.com/HelloVision/HelloMeme) |
| **Takin-ADA** | Emotion Controllable Audio-Driven Animation with Canonical and Landmark Loss Optimization | arXiv | [Paper](https://arxiv.org/abs/2410.14283) |
| **LaDTalk** | Latent Denoising for Synthesizing Talking Head Videos with High Frequency Details | arXiv | [Paper](https://arxiv.org/abs/2410.00990) |
| **TalkinNeRF** | Animatable Neural Fields for Full-Body Talking Humans | ECCVW 2024 | [Paper](https://arxiv.org/abs/2409.16666) |
| **JoyHallo** | Digital Human Model for Mandarin | arXiv | [Paper](https://arxiv.org/abs/2409.13268) [Code](https://github.com/jdh-algo/JoyHallo) |
| **JEAN** | Joint Expression and Audio-guided NeRF-based Talking Face Generation | BMVC 2024 | [Paper](https://arxiv.org/abs/2409.12156) |
| **StyleTalk++** | A Unified Framework for Controlling the Speaking Styles of Talking Heads | TPAMI 2024 | [Paper](https://arxiv.org/abs/2409.09292) |
| **DiffTED** | One-shot Audio-driven TED Talk Video Generation with Diffusion-based Co-speech Gestures | CVPRW 2024 | [Paper](https://arxiv.org/abs/2409.07649) |
| **EMOdiffhead** | Continuously Emotional Control in Talking Head Generation via Diffusion | arXiv | [Paper](https://arxiv.org/abs/2409.07255) |
| **SVP** | Style-Enhanced Vivid Portrait Talking Head Diffusion Model | arXiv | [Paper](https://arxiv.org/abs/2409.03270) |
| **SegTalker** | Segmentation-based Talking Face Generation with Mask-guided Local Editing | arXiv | [Paper](https://arxiv.org/abs/2409.03605) |
| **PoseTalk** | Text-and-Audio-based Pose Control and Motion Refinement for One-Shot Talking Head Generation | arXiv | [Paper](https://arxiv.org/abs/2409.02657) |
| **CyberHost** | Taming Audio-driven Avatar Diffusion Model with Region Codebook Attention | arXiv | [Paper](https://arxiv.org/abs/2409.01876) [Project](https://cyberhost.github.io/) |
| **TalkLoRA** | Low-Rank Adaptation for Speech-Driven Animation | arXiv | [Paper](https://arxiv.org/abs/2408.13714) |
| **S3D-NeRF** | Single-Shot Speech-Driven Neural Radiance Field for High Fidelity Talking Head Synthesis | arXiv | [Paper](https://arxiv.org/abs/2408.09347) |
| **FD2Talk** | Towards Generalized Talking Head Generation with Facial Decoupled Diffusion Model | arXiv | [Paper](https://arxiv.org/abs/2408.09384) |
| **LinguaLinker** | Audio-Driven Portraits Animation with Implicit Facial Control Enhancement | arXiv | [Paper](https://arxiv.org/abs/2407.18595) [Code](https://github.com/TencentQQGYLab/LinguaLinker) |
| **RealTalk** | Real-time and Realistic Audio-driven Face Generation with 3D Facial Prior-guided Identity Alignment Network | arXiv | [Paper](https://arxiv.org/abs/2406.18284) |
| **Let's Go Real Talk** | Spoken Dialogue Model for Face-to-Face Conversation | arXiv | [Paper](https://arxiv.org/abs/2406.07867) [Project](https://multidialog.github.io/) |
| **MyTalk** | Make Your Actor Talk: Generalizable and High-Fidelity Lip Sync with Motion and Appearance Disentanglement | arXiv | [Paper](https://arxiv.org/abs/2406.08096) [Project](https://ingrid789.github.io/MyTalk/) |
| **Faces that Speak** | Jointly Synthesising Talking Face and Speech from Text | arXiv | [Paper](https://arxiv.org/abs/2405.10272) [Project](https://mm.kaist.ac.kr/projects/faces-that-speak/) |
| **SwapTalk** | Audio-Driven Talking Face Generation with One-Shot Customization in Latent Space | arXiv | [Paper](https://arxiv.org/abs/2405.05636) [Project](http://swaptalk.cc/) |
| **AniTalker** | Animate Vivid and Diverse Talking Faces through Identity-Decoupled Facial Motion Encoding | arXiv | [Paper](https://arxiv.org/abs/2405.03121) [Code](https://github.com/X-LANCE/AniTalker) |
| **NeRFFaceSpeech** | One-shot Audio-driven 3D Talking Head Synthesis via Generative Prior | CVPRW 2024 | [Paper](https://arxiv.org/abs/2405.05749) [Code](https://github.com/rlgnswk/NeRFFaceSpeech_Code/) |
| **THQA** | A Perceptual Quality Assessment Database for Talking Heads | arXiv | [Paper](https://arxiv.org/abs/2404.09003) [Code](https://github.com/zyj-2000/THQA) |
| **Talk3D** | High-Fidelity Talking Portrait Synthesis via Personalized 3D Generative Prior | arXiv | [Paper](https://arxiv.org/abs/2403.20153) [Code](https://github.com/KU-CVLAB/Talk3D) |
| **MoDiTalker** | Motion-Disentangled Diffusion Model for High-Fidelity Talking Head Generation | arXiv | [Paper](https://arxiv.org/abs/2403.19668) [Project](https://ku-cvlab.github.io/MoDiTalker/) |
| **Style2Talker** | High-Resolution Talking Head Generation with Emotion Style and Art Style | arXiv | [Paper](https://arxiv.org/abs/2403.06365) |
| **FlowVQTalker** | High-Quality Emotional Talking Face Generation through Normalizing Flow and Quantization | arXiv | [Paper](https://arxiv.org/abs/2403.06375) |
| **FaceChain-ImagineID** | Freely Crafting High-Fidelity Diverse Talking Faces from Disentangled Audio | arXiv | [Paper](https://arxiv.org/abs/2403.01901) [Code](https://github.com/modelscope/facechain) |
| **DynTet** | Learning Dynamic Tetrahedra for High-Quality Talking Head Synthesis | CVPR 2024 | [Paper](https://arxiv.org/abs/2402.17364) [Code](https://github.com/zhangzc21/DynTet) |
| **G4G** | A Generic Framework for High Fidelity Talking Face Generation with Fine-grained Intra-modal Alignment | arXiv | [Paper](https://arxiv.org/abs/2402.18122) |
| **EmoSpeaker** | One-shot Fine-grained Emotion-Controlled Talking Face Generation | arXiv | [Paper](https://arxiv.org/abs/2402.01422) [Code](https://github.com/PeterFanFan/Emospeaker_code) |
| **GPAvatar** | Generalizable and Precise Head Avatar from Image(s) | ICLR 2024 | [Paper](https://arxiv.org/abs/2401.10215) [Code](https://github.com/xg-chu/GPAvatar) |
| **EmoTalker** | Emotionally Editable Talking Face Generation via Diffusion Model | ICASSP 2024 | [Paper](https://arxiv.org/abs/2401.08049) |
| **CVTHead** | One-shot Controllable Head Avatar with Vertex-feature Transformer | WACV 2024 | [Paper](https://arxiv.org/abs/2311.06443) [Code](https://github.com/HowieMa/CVTHead) |

### Audio 2023

| Name | Title | Venue | Links |
|------|-------|-------|-------|
| **DiffTalk** | Crafting Diffusion Models for Generalized Talking Head Synthesis | CVPR 2023 | [Paper](https://arxiv.org/abs/2301.03786) [Code](https://github.com/sstzal/DiffTalk) |
| **Diffused Heads** | Diffusion Models Beat GANs on Talking-Face Generation | arXiv | [Paper](https://mstypulkowski.github.io/diffusedheads/diffused_heads.pdf) [Project](https://mstypulkowski.github.io/diffusedheads/) |
| **GeneFace++** | Generalized and Stable Real-Time Audio-Driven 3D Talking Face Generation | arXiv | [Paper](https://arxiv.org/abs/2305.00787) [Code](https://github.com/yerfor/GeneFacePlusPlus) |
| **VividTalk** | One-Shot Audio-Driven Talking Head Generation Based on 3D Hybrid Prior | arXiv | [Paper](https://arxiv.org/abs/2312.01841) [Code](https://github.com/HumanAIGC/VividTalk) |
| **StyleSync** | High-Fidelity Generalized and Personalized Lip Sync in Style-based Generator | CVPR 2023 | [Paper](https://arxiv.org/abs/2305.05445) [Code](https://github.com/guanjz20/StyleSync) |
| **TalkLip** | Seeing What You Said: Talking Face Generation Guided by a Lip Reading Expert | CVPR 2023 | [Paper](https://arxiv.org/abs/2303.17480) [Code](https://github.com/Sxjdwang/TalkLip) |
| **IP_LAP** | Identity-Preserving Talking Face Generation with Landmark and Appearance Priors | CVPR 2023 | [Paper](https://arxiv.org/abs/2305.08293) [Code](https://github.com/Weizhi-Zhong/IP_LAP) |
| **EAT** | Efficient Emotional Adaptation for Audio-Driven Talking-Head Generation | ICCV 2023 | [Paper](https://arxiv.org/abs/2309.04946) [Code](https://github.com/yuangan/EAT_code) |
| **ER-NeRF** | Efficient Region-Aware Neural Radiance Fields for High-Fidelity Talking Portrait Synthesis | ICCV 2023 | [Paper](https://openaccess.thecvf.com/content/ICCV2023/html/Li_Efficient_Region-Aware_Neural_Radiance_Fields_for_High-Fidelity_Talking_Portrait_Synthesis_ICCV_2023_paper.html) [Code](https://github.com/Fictionarry/ER-NeRF) |
| **VectorTalker** | SVG Talking Face Generation with Progressive Vectorisation | arXiv | [Paper](https://arxiv.org/abs/2312.11568) |
| **DreamTalk** | When Expressive Talking Head Generation Meets Diffusion Probabilistic Models | arXiv | [Paper](https://arxiv.org/abs/2312.09767) [Project](https://dreamtalk-project.github.io/) |
| **GMTalker** | Gaussian Mixture based Emotional talking video Portraits | arXiv | [Paper](https://arxiv.org/abs/2312.07669) [Project](https://bob35buaa.github.io/GMTalker) |
| **DiT-Head** | High-Resolution Talking Head Synthesis using Diffusion Transformers | arXiv | [Paper](https://arxiv.org/abs/2312.06400) |
| **R2-Talker** | Realistic Real-Time Talking Head Synthesis with Hash Grid Landmarks Encoding | arXiv | [Paper](https://arxiv.org/abs/2312.05572) |
| **FT2TF** | First-Person Statement Text-To-Talking Face Generation | arXiv | [Paper](https://arxiv.org/abs/2312.05430) |
| **GAIA** | Zero-shot Talking Avatar Generation | arXiv | [Paper](https://arxiv.org/abs/2311.15230) |
| **MODA** | Mapping-Once Audio-driven Portrait Animation with Dual Attentions | ICCV 2023 | [Paper](https://arxiv.org/abs/2307.10008) [Project](https://liuyunfei.net/projects/iccv23-moda/) |
| **ToonTalker** | Cross-Domain Face Reenactment | ICCV 2023 | [Paper](https://openaccess.thecvf.com/content/ICCV2023/papers/Gong_ToonTalker_Cross-Domain_Face_Reenactment_ICCV_2023_paper.pdf) |
| **EMMN** | Emotional Motion Memory Network for Audio-driven Emotional Talking Face Generation | ICCV 2023 | [Paper](https://openaccess.thecvf.com/content/ICCV2023/papers/Tan_EMMN_Emotional_Motion_Memory_Network_for_Audio-driven_Emotional_Talking_Face_ICCV_2023_paper.pdf) |
| **MetaPortrait** | Identity-Preserving Talking Head Generation with Fast Personalized Adaptation | CVPR 2023 | [Paper](https://arxiv.org/abs/2212.08062) [Code](https://github.com/Meta-Portrait/MetaPortrait) |
| **LipFormer** | High-fidelity and Generalizable Talking Face Generation with A Pre-learned Facial Codebook | CVPR 2023 | [Paper](https://openaccess.thecvf.com/content/CVPR2023/papers/Wang_LipFormer_High-Fidelity_and_Generalizable_Talking_Face_Generation_With_a_Pre-Learned_CVPR_2023_paper.pdf) |
| **GANHead** | Towards Generative Animatable Neural Head Avatars | CVPR 2023 | [Paper](https://arxiv.org/abs/2304.03950) [Code](https://github.com/wsj-sjtu/GANHead) |
| **OTAvatar** | One-shot Talking Face Avatar with Controllable Tri-plane Rendering | CVPR 2023 | [Paper](https://arxiv.org/abs/2303.14662) [Code](https://github.com/theEricMa/OTAvatar) |
| **HiDe-NeRF** | One-Shot High-Fidelity Talking-Head Synthesis with Deformable Neural Radiance Field | CVPR 2023 | [Paper](https://arxiv.org/abs/2304.05097) [Project](https://www.waytron.net/hidenerf/) |
| **DAE-Talker** | High Fidelity Speech-Driven Talking Face Generation with Diffusion Autoencoder | arXiv | [Paper](https://arxiv.org/abs/2303.17550) [Project](https://daetalker.github.io/) |
| **DisCoHead** | Audio-and-Video-Driven Talking Head Generation by Disentangled Control of Head Pose and Facial Expressions | ICASSP 2023 | [Paper](https://arxiv.org/abs/2303.07697) [Code](https://github.com/deepbrainai-research/discohead) |
| **StyleTalk** | One-shot Talking Head Generation with Controllable Speaking Styles | AAAI 2023 | [Paper](https://arxiv.org/abs/2301.01081) [Code](https://github.com/FuxiVirtualHuman/styletalk) |

### Audio 2022

| Name | Title | Venue | Links |
|------|-------|-------|-------|
| **VideoReTalking** | Audio-based Lip Synchronization for Talking Head Video Editing In the Wild | SIGGRAPH 2022 | [Paper](https://arxiv.org/abs/2211.14758) |
| **EAMM** | One-Shot Emotional Talking Face via Audio-Based Emotion-Aware Motion Model | SIGGRAPH 2022 | [Paper](https://arxiv.org/abs/2205.15278) |
| **RAD-NeRF** | Real-time Neural Talking Portrait Synthesis via Audio-spatial Decomposition | arXiv | [Paper](https://arxiv.org/abs/2211.12368) [Code](https://github.com/ashawkey/RAD-NeRF) |
| **SPACEx** | Speech-driven Portrait Animation with Controllable Expression | arXiv | [Paper](https://arxiv.org/abs/2211.09809) [Project](https://deepimagination.cc/SPACEx/) |
| **GC-AVT** | Expressive Talking Head Generation with Granular Audio-Visual Control | CVPR 2022 | [Paper](https://openaccess.thecvf.com/content/CVPR2022/papers/Liang_Expressive_Talking_Head_Generation_With_Granular_Audio-Visual_Control_CVPR_2022_paper.pdf) |

### Audio 2021 and Earlier

| Name | Title | Venue | Links |
|------|-------|-------|-------|
| **PC-AVS** | Pose-Controllable Talking Face Generation by Implicitly Modularized Audio-Visual Representation | CVPR 2021 | [Paper](https://arxiv.org/abs/2104.11116) [Code](https://github.com/Hangz-nju-cuhk/Talking-Face_PC-AVS) |
| **AD-NeRF** | Audio Driven Neural Radiance Fields for Talking Head Synthesis | ICCV 2021 | [Paper](https://arxiv.org/abs/2103.11078) [Code](https://github.com/YudongGuo/AD-NeRF) |
| **Wav2Lip** | A Lip Sync Expert Is All You Need for Speech to Lip Generation In The Wild | ACM MM 2020 | [Paper](http://arxiv.org/abs/2008.10010) [Code](https://github.com/Rudrabha/Wav2Lip) |
| **MakeItTalk** | Speaker-Aware Talking-Head Animation | SIGGRAPH Asia 2020 | [Paper](https://arxiv.org/abs/2004.12992) [Code](https://github.com/adobe-research/MakeItTalk) |
| **Neural Voice Puppetry** | Audio-driven Facial Reenactment | ECCV 2020 | [Paper](https://arxiv.org/abs/1912.05566) [Project](https://justusthies.github.io/posts/neural-voice-puppetry/) |
| **DAVS** | Talking Face Generation by Adversarially Disentangled Audio-Visual Representation | AAAI 2019 | [Paper](https://arxiv.org/abs/1807.07860) [Code](https://github.com/Hangz-nju-cuhk/Talking-Face-Generation-DAVS) |
| **ATVGnet** | Hierarchical Cross-modal Talking Face Generation with Dynamic Pixel-wise Loss | CVPR 2019 | [Paper](http://www.cs.rochester.edu/~cxu22/p/cvpr2019_facegen_paper.pdf) [Code](https://github.com/lelechen63/ATVGnet) |
| **Synthesizing Obama** | Learning Lip Sync From Audio | SIGGRAPH 2017 | [Paper](http://grail.cs.washington.edu/projects/AudioToObama/siggraph17_obama.pdf) [Project](http://grail.cs.washington.edu/projects/AudioToObama/) |

---

## Image-Driven Methods

### Image 2025

| Name | Title | Venue | Links |
|------|-------|-------|-------|
| **HunyuanPortrait** | Implicit Condition Control for Enhanced Portrait Animation | CVPR 2025 | [Paper](https://arxiv.org/abs/2503.18860) [Code](https://github.com/kkakkkka/HunyuanPortrait) |

### Image 2024

| Name | Title | Venue | Links |
|------|-------|-------|-------|
| **X-Portrait** | Expressive Portrait Animation with Hierarchical Motion Attention | arXiv | [Paper](https://arxiv.org/abs/2403.15931) |
| **LivePortrait** | Efficient Portrait Animation with Stitching and Retargeting Control | arXiv | [Paper](https://arxiv.org/abs/2407.03168) [Code](https://github.com/KwaiVGI/LivePortrait) |
| **EMOPortraits** | Emotion-enhanced Multimodal One-shot Head Avatars | CVPR 2024 | [Paper](https://arxiv.org/abs/2404.19110) [Code](https://github.com/neeek2303/EMOPortraits) |
| **SMA** | Synergizing Motion and Appearance: Multi-Scale Compensatory Codebooks | CVPR 2024 | [Paper](https://arxiv.org/abs/2412.00719) |

### Image 2023

| Name | Title | Venue | Links |
|------|-------|-------|-------|
| **AVFR-GAN** | Audio-Visual Face Reenactment | WACV 2023 | [Paper](https://arxiv.org/abs/2210.02755) [Code](https://github.com/mdv3101/AVFR-Gan/) |
| **TS-Net** | Cross-identity Video Motion Retargeting with Joint Transformation and Synthesis | WACV 2023 | [Paper](https://arxiv.org/abs/2210.01559) [Code](https://github.com/nihaomiao/WACV23_TSNet) |
| **MCNET** | Implicit Identity Representation Conditioned Memory Compensation Network | ICCV 2023 | [Paper](https://arxiv.org/abs/2307.09906) [Code](https://github.com/harlanhong/ICCV2023-MCNET) |

### Image 2022

| Name | Title | Venue | Links |
|------|-------|-------|-------|
| **DaGAN** | Depth-Aware Generative Adversarial Network for Talking Head Video Generation | CVPR 2022 | [Paper](https://arxiv.org/abs/2203.06605) [Code](https://github.com/harlanhong/CVPR2022-DaGAN) |
| **TPSM** | Thin-Plate Spline Motion Model for Image Animation | CVPR 2022 | [Paper](https://arxiv.org/abs/2203.14367) [Code](https://github.com/yoyo-nb/Thin-Plate-Spline-Motion-Model) |
| **StyleHEAT** | One-Shot High-Resolution Editable Talking Face Generation via Pretrained StyleGAN | ECCV 2022 | [Paper](https://arxiv.org/abs/2203.04036) [Code](https://github.com/FeiiYin/StyleHEAT/) |
| **MegaPortraits** | One-shot Megapixel Neural Head Avatars | ACM MM 2022 | [Paper](https://arxiv.org/abs/2207.07621) [Project](https://samsunglabs.github.io/MegaPortraits/) |
| **LIA** | Latent Image Animator: Learning to Animate Images via Latent Space Navigation | ICLR 2022 | [Paper](https://arxiv.org/abs/2203.09043) [Code](https://github.com/wyhsirius/LIA) |

### Image 2021 and Earlier

| Name | Title | Venue | Links |
|------|-------|-------|-------|
| **face-vid2vid** | One-Shot Free-View Neural Talking-Head Synthesis for Video Conferencing | CVPR 2021 Oral | [Paper](https://nvlabs.github.io/face-vid2vid/main.pdf) [Project](https://nvlabs.github.io/face-vid2vid/) |
| **PIRenderer** | Controllable Portrait Image Generation via Semantic Neural Rendering | ICCV 2021 | [Paper](https://arxiv.org/abs/2109.08379) [Code](https://github.com/RenYurui/PIRender) |
| **HeadGAN** | One-shot Neural Head Synthesis and Editing | ICCV 2021 | [Paper](https://arxiv.org/abs/2012.08261) [Project](https://michaildoukas.github.io/HeadGAN/) |
| **FOMM** | First Order Motion Model for Image Animation | NeurIPS 2019 | [Paper](http://papers.nips.cc/paper/8935-first-order-motion-model-for-image-animation.pdf) [Code](https://github.com/AliaksandrSiarohin/first-order-model) |
| **fs-vid2vid** | Few-shot Video-to-Video Synthesis | NeurIPS 2019 | [Paper](https://nvlabs.github.io/few-shot-vid2vid/main.pdf) [Code](https://github.com/NVlabs/few-shot-vid2vid) |
| **X2Face** | A network for controlling face generation by using images, audio, and pose codes | ECCV 2018 | [Paper](http://www.robots.ox.ac.uk/~vgg/publications/2018/Wiles18/wiles18.pdf) [Code](https://github.com/oawiles/X2Face) |
| **Face2Face** | Real-time face capture and reenactment of RGB videos | CVPR 2016 | [Paper](http://openaccess.thecvf.com/content_cvpr_2016/html/Thies_Face2Face_Real-Time_Face_CVPR_2016_paper.html) |

---

## Text-Driven Methods

| Year | Name | Title | Venue | Links |
|------|------|-------|-------|-------|
| 2025 | **When Words Smile** | Generating Diverse Emotional Facial Expressions from Text | EMNLP 2025 | [Paper](https://arxiv.org/abs/2412.02508) [Code](https://github.com/WalkerMitty/EmoAva) |
| 2024 | **HeadStudio** | Text to Animatable Head Avatars with 3D Gaussian Splatting | ECCV 2024 | [Paper](https://www.ecva.net/papers/eccv_2024/papers_ECCV/papers/04681.pdf) [Code](https://github.com/ZhenglinZhou/HeadStudio) |
| 2024 | **T3M** | Text Guided 3D Human Motion Synthesis from Speech | arXiv | [Paper](http://arxiv.org/abs/2408.12885v1) [Code](https://github.com/Gloria2tt/T3M) |
| 2024 | **STAR** | Skeleton-aware Text-based 4D Avatar Generation with In-Network Motion Retargeting | Tech Report | [Paper](http://arxiv.org/abs/2406.04629v1) [Project](https://star-avatar.github.io) |
| 2024 | **InstructAvatar** | Text-Guided Emotion and Motion Control for Avatar Generation | arXiv | [Paper](https://arxiv.org/abs/2405.15758) [Project](https://wangyuchi369.github.io/InstructAvatar/) |
| 2023 | **TalkCLIP** | Talking Head Generation with Text-Guided Expressive Speaking Styles | arXiv | [Paper](https://arxiv.org/abs/2304.00334) |
| 2022 | **Text2Video** | Text-driven Talking-head Video Synthesis with Phonetic Dictionary | ICASSP 2022 | [Paper](https://arxiv.org/abs/2104.14631) [Code](https://github.com/sibozhang/Text2Video) |
| 2021 | **Write-a-speaker** | Text-based Emotional and Rhythmic Talking-head Generation | AAAI 2021 | [Paper](https://arxiv.org/abs/2104.07995) [Code](https://github.com/FuxiVirtualHuman/Write-a-Speaker) |

---

## NeRF & 3D Gaussian Splatting

### 3D Gaussian Splatting

| Year | Name | Title | Venue | Links |
|------|------|-------|-------|-------|
| 2025 | **TaoAvatar** | Real-Time Lifelike Full-Body Talking Avatars for Augmented Reality | CVPR 2025 (Highlight) | [Paper](http://arxiv.org/abs/2503.17032v1) [Project](https://pixelai-team.github.io/TaoAvatar/) |
| 2025 | **LAM** | Large Avatar Model for One-shot Animatable Gaussian Head | arXiv | [Paper](http://arxiv.org/abs/2502.17796v1) [Code](https://github.com/lam-avatar/lam) |
| 2025 | **Avat3r** | Large Animatable Gaussian Reconstruction Model for High-fidelity 3D Head Avatars | arXiv | [Paper](http://arxiv.org/abs/2502.20220v2) [Project](https://tobias-kirschstein.github.io/avat3r/) |
| 2024 | **GaussianAvatars** | Photorealistic Head Avatars with Rigged 3D Gaussians | CVPR 2024 | [Paper](http://arxiv.org/abs/2312.02069v1) [Code](https://github.com/ShenhanQian/GaussianAvatars) |
| 2024 | **GaussianTalker** | Real-Time High-Fidelity Talking Head Synthesis with Audio-Driven 3D Gaussian Splatting | ACM MM 2024 | [Paper](https://arxiv.org/abs/2404.16012) |
| 2024 | **TalkingGaussian** | Structure-Persistent 3D Talking Head Synthesis via Gaussian Splatting | ECCV 2024 | [Paper](https://arxiv.org/abs/2404.15264) |
| 2024 | **GSTalker** | Real-time Audio-Driven Talking Face Generation via Deformable Gaussian Splatting | arXiv | [Paper](https://arxiv.org/abs/2404.19040) |
| 2024 | **HeadGaS** | Real-Time Animatable Head Avatars via 3D Gaussian Splatting | arXiv | [Paper](http://arxiv.org/abs/2312.02902v1) |
| 2024 | **3DGS-Avatar** | Animatable Avatars via Deformable 3D Gaussian Splatting | arXiv | [Paper](http://arxiv.org/abs/2312.09228v2) [Code](https://github.com/mikeqzy/3dgs-avatar-release) |
| 2024 | **SplattingAvatar** | Realistic Real-Time Human Avatars with Mesh-Embedded Gaussian Splatting | CVPR 2024 | [Paper](https://arxiv.org/abs/2403.05087) [Code](https://github.com/initialneil/SplattingAvatar) |
| 2024 | **MeGA** | Hybrid Mesh-Gaussian Head Avatar for High-Fidelity Rendering and Head Editing | arXiv | [Paper](http://arxiv.org/abs/2404.19026v1) [Code](https://github.com/conallwang/MeGA) |

### NeRF-based Methods

| Year | Name | Title | Venue | Links |
|------|------|-------|-------|-------|
| 2024 | **SyncTalk** | The Devil is in the Synchronization for Talking Head Synthesis | CVPR 2024 | [Paper](https://arxiv.org/abs/2311.17590) [Code](https://github.com/ziqiaopeng/SyncTalk) |
| 2023 | **ER-NeRF** | Efficient Region-Aware Neural Radiance Fields for High-Fidelity Talking Portrait Synthesis | ICCV 2023 | [Paper](https://openaccess.thecvf.com/content/ICCV2023/papers/Li_Efficient_Region-Aware_Neural_Radiance_Fields_for_High-Fidelity_Talking_Portrait_Synthesis_ICCV_2023_paper.pdf) [Code](https://github.com/Fictionarry/ER-NeRF) |
| 2023 | **GeneFace** | Generalized and High-Fidelity Audio-Driven 3D Talking Face Synthesis | ICLR 2023 | [Paper](https://arxiv.org/abs/2301.13430) [Code](https://github.com/yerfor/GeneFace) |
| 2022 | **RAD-NeRF** | Real-time Neural Talking Portrait Synthesis via Audio-spatial Decomposition | arXiv | [Paper](https://arxiv.org/abs/2211.12368) [Code](https://github.com/ashawkey/RAD-NeRF) |
| 2022 | **DFRF** | Learning Dynamic Facial Radiance Fields for Few-Shot Talking Head Synthesis | ECCV 2022 | [Paper](https://arxiv.org/abs/2207.11770) [Code](https://github.com/sstzal/DFRF) |
| 2022 | **HeadNeRF** | A Real-time NeRF-based Parametric Head Model | CVPR 2022 | [Paper](https://openaccess.thecvf.com/content/CVPR2022/papers/Grassal_Neural_Head_Avatars_From_Monocular_RGB_Videos_CVPR_2022_paper.pdf) [Code](https://github.com/CrisHY1995/headnerf) |
| 2021 | **AD-NeRF** | Audio Driven Neural Radiance Fields for Talking Head Synthesis | ICCV 2021 | [Paper](https://arxiv.org/abs/2103.11078) [Code](https://github.com/YudongGuo/AD-NeRF) |
| 2021 | **NerFACE** | Dynamic Neural Radiance Fields for Monocular 4D Facial Avatar Reconstruction | CVPR 2021 Oral | [Paper](https://arxiv.org/abs/2012.03065) [Code](https://github.com/gafniguy/4D-Facial-Avatars) |

### 3D Mesh & Avatar

| Year | Name | Title | Venue | Links |
|------|------|-------|-------|-------|
| 2024 | **FaceTalk** | Audio-Driven Motion Diffusion for Neural Parametric Head Models | CVPR 2024 | [Paper](https://arxiv.org/abs/2312.08459) [Code](https://github.com/shivangi-aneja/FaceTalk) |
| 2024 | **DiffSpeaker** | Speech-Driven 3D Facial Animation with Diffusion Transformer | arXiv | [Paper](http://arxiv.org/abs/2402.05712v1) [Code](https://github.com/theEricMa/DiffSpeaker) |
| 2023 | **CodeTalker** | Speech-Driven 3D Facial Animation with Discrete Motion Prior | CVPR 2023 | [Paper](https://arxiv.org/abs/2301.02379) [Project](https://doubiiu.github.io/projects/codetalker/) |
| 2023 | **EmoTalk** | Speech-Driven Emotional Disentanglement for 3D Face Animation | ICCV 2023 | [Paper](https://arxiv.org/abs/2303.11089) [Project](https://ziqiaopeng.github.io/emotalk/) |
| 2022 | **FaceFormer** | Speech-Driven 3D Facial Animation with Transformers | CVPR 2022 | [Paper](https://arxiv.org/abs/2112.05329) [Code](https://github.com/EvelynFan/FaceFormer) |
| 2021 | **MeshTalk** | 3D Face Animation from Speech using Cross-Modality Disentanglement | ICCV 2021 | [Paper](https://openaccess.thecvf.com/content/ICCV2021/papers/Richard_MeshTalk_3D_Face_Animation_From_Speech_Using_Cross-Modality_Disentanglement_ICCV_2021_paper.pdf) |
| 2024 | **MimicTalk** | Mimicking a Personalized and Expressive 3D Talking Face in Few Minutes | NeurIPS 2024 | [Paper](https://arxiv.org/abs/2410.06734) [Code](https://github.com/yerfor/MimicTalk) |
| 2024 | **ScanTalk** | 3D Talking Heads from Unregistered Scans | ECCV 2024 | [Paper](https://arxiv.org/abs/2403.10942) [Code](https://github.com/miccunifi/ScanTalk) |
| 2024 | **3DFacePolicy** | Speech-Driven 3D Facial Animation with Diffusion Policy | arXiv | [Paper](https://arxiv.org/abs/2409.10848) |
| 2024 | **ProbTalk3D** | Non-Deterministic Emotion Controllable Speech-Driven 3D Facial Animation Synthesis Using VQ-VAE | arXiv | [Paper](https://arxiv.org/abs/2409.07966) [Code](https://github.com/uuembodiedsocialai/ProbTalk3D/) |
| 2024 | **KMTalk** | Speech-Driven 3D Facial Animation with Key Motion Embedding | ECCV 2024 | [Paper](https://arxiv.org/abs/2409.01113) [Code](https://github.com/ffxzh/KMTalk) |
| 2024 | **EmoFace** | Emotion-Content Disentangled Speech-Driven 3D Talking Face with Mesh Attention | arXiv | [Paper](https://arxiv.org/abs/2408.11518) |
| 2024 | **DEEPTalk** | Dynamic Emotion Embedding for Probabilistic Speech-Driven 3D Face Animation | arXiv | [Paper](https://arxiv.org/abs/2408.06010) |
| 2024 | **JambaTalk** | Speech-Driven 3D Talking Head Generation Based on Hybrid Transformer-Mamba Model | arXiv | [Paper](https://arxiv.org/abs/2408.01627) |
| 2024 | **GLDiTalker** | Speech-Driven 3D Facial Animation with Graph Latent Diffusion Transformer | arXiv | [Paper](https://arxiv.org/abs/2408.01826) |
| 2024 | **UniTalker** | Scaling up Audio-Driven 3D Facial Animation through A Unified Model | arXiv | [Paper](https://arxiv.org/abs/2408.00762) |
| 2024 | **EmoTalk3D** | High-Fidelity Free-View Synthesis of Emotional 3D Talking Head | arXiv | [Paper](https://arxiv.org/abs/2408.00297) |
| 2024 | **MultiTalk** | Enhancing 3D Talking Head Generation Across Languages with Multilingual Video Dataset | InterSpeech 2024 | [Paper](https://arxiv.org/abs/2406.14272) [Project](https://multi-talk.github.io/) |
| 2024 | **3D Gaussian Blendshapes** | 3D Gaussian Blendshapes for Head Avatar Animation | SIGGRAPH 2024 | [Paper](https://arxiv.org/abs/2404.19398) |
| 2024 | **CSTalk** | Correlation Supervised Speech-driven 3D Emotional Facial Animation Generation | arXiv | [Paper](https://arxiv.org/abs/2404.18604) |
| 2024 | **Learn2Talk** | 3D Talking Face Learns from 2D Talking Face | arXiv | [Paper](https://arxiv.org/abs/2404.12888) [Project](https://lkjkjoiuiu.github.io/Learn2Talk/) |
| 2024 | **AnimateMe** | 4D Facial Expressions via Diffusion Models | arXiv | [Paper](https://arxiv.org/abs/2403.17213) |
| 2024 | **EmoVOCA** | Speech-Driven Emotional 3D Talking Heads | arXiv | [Paper](https://arxiv.org/abs/2403.12886) |
| 2024 | **AVI-Talking** | Learning Audio-Visual Instructions for Expressive 3D Talking Face Generation | arXiv | [Paper](https://arxiv.org/abs/2402.16124) |
| 2024 | **Media2Face** | Co-speech Facial Animation Generation With Multi-Modality Guidance | arXiv | [Paper](https://arxiv.org/abs/2401.15687) [Project](https://sites.google.com/view/media2face) |
| 2024 | **One Shot One Talk** | Whole-body Talking Avatar from a Single Image | arXiv | [Paper](https://arxiv.org/abs/2412.01106) [Project](https://ustc3dv.github.io/OneShotOneTalk/) |
| 2024 | **Stereo-Talker** | Audio-driven 3D Human Synthesis with Prior-Guided Mixture-of-Experts | arXiv | [Paper](https://arxiv.org/abs/2410.23836) |
| 2023 | **EMOTE** | Emotional Speech-Driven Animation with Content-Emotion Disentanglement | SIGGRAPH Asia 2023 | [Paper](https://arxiv.org/abs/2306.08990) [Project](https://emote.is.tue.mpg.de/) |
| 2023 | **PMMTalk** | Speech-Driven 3D Facial Animation from Complementary Pseudo Multi-modal Features | arXiv | [Paper](https://arxiv.org/abs/2312.02781) |
| 2023 | **3DiFACE** | Diffusion-based Speech-driven 3D Facial Animation and Editing | arXiv | [Paper](https://arxiv.org/abs/2312.00870) [Code](https://github.com/bala1144/3DiFACE) |
| 2023 | **DiffusionTalker** | Personalization and Acceleration for Speech-Driven 3D Face Diffuser | arXiv | [Paper](https://arxiv.org/abs/2311.16565) |
| 2023 | **DiffPoseTalk** | Speech-Driven Stylistic 3D Facial Animation and Head Pose Generation via Diffusion Models | arXiv | [Paper](https://arxiv.org/abs/2310.00434) [Code](https://github.com/DiffPoseTalk/DiffPoseTalk) |
| 2023 | **Imitator** | Personalized Speech-driven 3D Facial Animation | ICCV 2023 | [Paper](https://arxiv.org/abs/2301.00023) [Code](https://github.com/bala1144/Imitator) |
| 2023 | **Speech4Mesh** | Speech-Assisted Monocular 3D Facial Reconstruction for Speech-Driven 3D Facial Animation | ICCV 2023 | [Paper](https://openaccess.thecvf.com/content/ICCV2023/papers/He_Speech4Mesh_Speech-Assisted_Monocular_3D_Facial_Reconstruction_for_Speech-Driven_3D_Facial_ICCV_2023_paper.pdf) |
| 2023 | **FaceXHuBERT** | Text-less Speech-driven Expressive 3D Facial Animation Synthesis Using Self-Supervised Speech Representation Learning | arXiv | [Paper](https://arxiv.org/abs/2303.05416) [Code](https://github.com/galib360/FaceXHuBERT) |

---

## Evaluation Metrics

| Metric | Description | Paper |
|--------|-------------|-------|
| **PSNR** | Peak Signal-to-Noise Ratio - measures reconstruction quality | - |
| **SSIM** | Structural Similarity Index Measure - evaluates structural similarity | Image quality assessment: from error visibility to structural similarity |
| **LPIPS** | Learned Perceptual Image Patch Similarity - perceptual similarity metric | [The Unreasonable Effectiveness of Deep Features as a Perceptual Metric](https://arxiv.org/abs/1801.03924) |
| **FID** | Fréchet Inception Distance - measures quality and diversity of generated images | - |
| **LMD** | Landmark Distance - measures facial landmark accuracy | - |
| **Sync** | Audio-Visual Sync Score - evaluates lip-sync quality | - |
| **CPBD** | Cumulative Probability of Blur Detection - measures image sharpness | A no-reference image blur metric based on the cumulative probability of blur detection |
| **NIQE** | Natural Image Quality Evaluator - blind image quality assessment | Making a 'Completely Blind' Image Quality Analyzer |
| **AV Offset** | Audio-Visual Offset - measures temporal alignment | - |
| **FVD** | Fréchet Video Distance - measures video generation quality | - |

---

## Tools & Software

### Open Source Implementations

| Tool | Description | Link |
|------|-------------|------|
| **Wav2Lip** | Accurate lip-sync from audio | [GitHub](https://github.com/Rudrabha/Wav2Lip) |
| **SadTalker** | Stylized audio-driven talking head from single image | [GitHub](https://github.com/OpenTalker/SadTalker) |
| **LivePortrait** | Efficient portrait animation | [GitHub](https://github.com/KwaiVGI/LivePortrait) |
| **MuseTalk** | Real-time high-quality lip synchronization | [GitHub](https://github.com/TMElyralab/MuseTalk) |
| **Hallo** | Audio-driven visual synthesis | [GitHub](https://github.com/fudan-generative-vision/hallo) |
| **EchoMimic** | Audio-driven portrait animations with editable landmarks | [GitHub](https://github.com/BadToBest/EchoMimic) |
| **AniPortrait** | Audio-driven photorealistic portrait animations | [GitHub](https://github.com/Zejun-Yang/AniPortrait) |

### Commercial APIs & Platforms

| Platform | Description |
|----------|-------------|
| **D-ID** | AI video creation platform with talking avatar generation |
| **HeyGen** | AI-powered video generation with avatars |
| **Synthesia** | AI video generation platform |
| **Colossyan** | AI video creator with diverse AI avatars |

---

## Useful Links & Resources

| Resource | Description | Link |
|----------|-------------|------|
| **Hugging Face Trending Papers** | Search for latest talking head papers on HF | [Link](https://huggingface.co/papers/trending?q=talking+head) |
| **arXiv cs.CV** | Latest computer vision papers | [Link](https://arxiv.org/list/cs.CV/recent) |

---

## Related Research Groups

| Group | Affiliation | Focus |
|-------|------------|-------|
| [MMLab@NTU](https://www.mmlab-ntu.com) | Nanyang Technological University | Computer Vision, Deep Learning |
| [Alibaba TongYi XR](https://github.com/HumanAIGC) | Alibaba | Human-AI Interaction, Avatar Generation |
| [NVIDIA Research](https://research.nvidia.com/) | NVIDIA | Neural Rendering, 3D Generation |
| [Microsoft Research](https://www.microsoft.com/en-us/research/) | Microsoft | VASA-1, AI Avatars |
| [Meta AI Research](https://ai.meta.com/research/) | Meta | Codec Avatars, VR/AR |

---

## 🌟 Highlight Papers (Must-Read)

### 🔥 Currently Trending on Hugging Face
1. **MoDA** (Jul 2025) - Multi-modal Diffusion Architecture with flow matching for efficient talking head generation
2. **DiTalker** (Jul 2025) - Unified DiT-based framework for speaking style controllable portrait animation
3. **MVPortrait** (Mar 2025) - First text-guided multi-view portrait animation with FLAME representation
4. **ACTalker** (Apr 2025) - Audio-visual controlled video diffusion with Mamba architecture

### Breakthrough Works
1. **VASA-1** (Microsoft, 2024) - Real-time lifelike talking faces with unprecedented quality
2. **EMO** (Alibaba, 2024) - Emote Portrait Alive with weak condition diffusion
3. **OmniHuman-1** (ByteDance, 2025) - Scalable one-stage human animation
4. **LivePortrait** (Kuaishou, 2024) - Efficient stitching and retargeting control

### Foundational Works
1. **FOMM** (2019) - First Order Motion Model, seminal work in image animation
2. **Wav2Lip** (2020) - Expert lip-sync that remains widely used
3. **AD-NeRF** (2021) - Pioneer in NeRF-based talking heads
4. **SadTalker** (2023) - Accessible 3D-aware audio-driven generation

### 3D & Gaussian Splatting
1. **GaussianAvatars** (2024) - Rigged 3D Gaussians for head avatars
2. **ER-NeRF** (2023) - Efficient region-aware neural rendering
3. **TaoAvatar** (2025) - Real-time AR avatars with 3DGS

---

## 📈 Trends & Future Directions

### Current Hot Topics (2024-2025)
- 🔥 **Diffusion Models** - EMO, VASA-1, Hallo series
- 🔥 **3D Gaussian Splatting** - Real-time rendering, animatable avatars
- 🔥 **Long-form Generation** - Extended video synthesis with temporal consistency
- 🔥 **Emotional Control** - Fine-grained emotion and expression control
- 🔥 **Real-time Synthesis** - Mobile deployment, VR/AR applications

### Emerging Directions
- Multi-character interaction and conversation
- Full-body talking avatar generation
- Cross-lingual and multilingual synthesis
- Privacy-preserving avatar generation
- Hybrid 2D-3D representations

---

## 📝 Citation

If you find this resource helpful, please consider citing:

```bibtex
@misc{awesome-talking-head,
  title={Awesome Talking Head Generation},
  author={Community Contributors},
  year={2025},
  howpublished={\url{https://github.com/awesome-talking-head}}
}
```

---

## 📜 License

This project is licensed under the MIT License.

---

**⭐ If you find this repository useful, please give it a star!**

**🤝 Contributions are welcome! Feel free to submit PRs or open issues.**

# Awesome Look-Up Tables

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)
![Update](https://img.shields.io/github/last-commit/whut09/Awesome-Look-Up-Tables)
![Papers](https://img.shields.io/badge/papers-94-blue)
![Last updated](https://img.shields.io/badge/last%20updated-2026-12-04-green)

A curated list of deep-learning papers whose central method is a look-up table
(LUT). The collection covers image enhancement, restoration, super-resolution,
fusion, style transfer, model quantization, and efficient neural inference.
Papers are grouped by year, with peer-reviewed venues listed before arXiv
preprints; a confirmed formal publication replaces its duplicate preprint
record. Each update is logged in [CHANGELOG.md](CHANGELOG.md).

## Table of Contents

- [Paper List](#paper-list)
- [Changelog](CHANGELOG.md)
- [Contributing](#contributing)
- [License](#license)

## Paper List

<!-- PAPER_TABLES:START -->
### 2026

**Peer-reviewed**

| Venue | Title | Links | Topic | Added |
|:---:|:---|:---:|:---:|:---:|
| AAAI | **CAST-LUT: Tokenizer-Guided HSV Look-Up Tables for Purple Flare Removal** | [[paper](https://doi.org/10.1609/aaai.v40i12.37966)] | Image restoration | 2026-07-24 |
| AAAI | **DCA-LUT: Deep Chromatic Alignment with 5D LUT for Purple Fringing Removal** | [[paper](https://doi.org/10.1609/aaai.v40i9.37696)] | Image restoration | 2026-07-24 |
| CVPR | **Memory Matters: Boosting Training-Free Zero-Shot Temporal Action Localization with a Learnable Lookup Table** | [[paper](https://openaccess.thecvf.com/content/CVPR2026/html/Jiang_Memory_Matters_Boosting_Training-Free_Zero-Shot_Temporal_Action_Localization_with_a_CVPR_2026_paper.html)] | Temporal action localization | 2026-07-24 |
| CVPR | **ShiftLUT: Spatial Shift Enhanced Look-Up Tables for Efficient Image Restoration** | [[paper](https://openaccess.thecvf.com/content/CVPR2026/html/Zeng_ShiftLUT_Spatial_Shift_Enhanced_Look-Up_Tables_for_Efficient_Image_Restoration_CVPR_2026_paper.html)] [[code](https://github.com/Sailor-t/ShiftLUT)] | Image restoration | 2026-07-24 |
| ECCV | **Hybrid-LUT: Channel-Aware Hybrid Lookup Table and Filtering for Efficient Image Denoising** | [[paper](https://doi.org/10.1007/978-3-032-37556-8_21)] [[code](https://github.com/Ai-ZL/Hybrid-LUT)] | Image denoising | 2026-09-15 |
| ECCV | **UHD-MFF: Shattering Barriers in Multi-Focus Ultra-High-Definition Image Fusion via Learnable Lookup Tables** | [[paper](https://doi.org/10.1007/978-3-032-37362-5_16)] [[code](https://github.com/zyb5/UHD-MFF)] | Image fusion | 2026-07-24 |
| NeurIPS | **GLUT: 3D Gaussian Lookup Table for Continuous Color Transformation** | [[paper](https://openreview.net/forum?id=H76r1dCvUV)] [[code](https://github.com/CVC-Color/glut)] | Color transformation | 2026-07-24 |
| ICASSP | **Dylut-UIE: A Dynamic Lookup Table Paradigm for Efficient Underwater Image Enhancement** | [[paper](https://doi.org/10.1109/ICASSP55912.2026.11464974)] | Underwater image enhancement | 2026-09-15 |
| ICASSP | **IQ-LUT: Interpolated and Quantized LUT for Efficient Image Super-Resolution** | [[paper](https://doi.org/10.1109/ICASSP55912.2026.11461965)] | Image super-resolution | 2026-07-24 |
| ICASSP | **SFLUT: Efficient Style Fusion Lookup Table for Image Enhancement** | [[paper](https://doi.org/10.1109/ICASSP55912.2026.11463213)] | Image enhancement | 2026-09-15 |
| ICASSP | **WGIP: Low-Light Image Enhancement with 4D LUT by Wavelet-Guided Intensity Prior** | [[paper](https://doi.org/10.1109/ICASSP55912.2026.11462439)] | Low-light enhancement | 2026-09-15 |
| ISPASS | **Hardware Generation and Exploration of Lookup Table-Based Accelerators for 1.58-bit LLM Inference** | [[paper](https://doi.org/10.1109/ISPASS69572.2026.00048)] | Efficient LLM inference | 2026-10-09 |
| IEEE TC | **Mitigating Scalability Challenges in LUT-Based Neural Networks via Pruning Optimisations** | [[paper](https://doi.org/10.1109/TC.2026.3703350)] | Efficient neural networks | 2026-09-15 |
| Neurocomputing | **LUTFormer: Lookup Table Transformer for Image Enhancement** | [[paper](https://doi.org/10.1016/j.neucom.2025.131863)] [[code](https://github.com/Jinwon-Ko/LUTFormer)] | Image enhancement | 2026-07-24 |
| Pattern Recognition | **Self-Distilled Learning of Adaptive Interval 3D Lookup Tables on Real-Time Image Enhancement** | [[paper](https://doi.org/10.1016/j.patcog.2025.112599)] | Image enhancement | 2026-07-24 |
| TCSVT | **UVE-LUT: Learnable Attenuation-Aware Lookup Table for Underwater Video Enhancement** | [[paper](https://doi.org/10.1109/TCSVT.2026.3672920)] | Video enhancement | 2026-07-24 |
| TIP | **Toward Robust Alignment for Video Dehazing With Temporal Lookup Table** | [[paper](https://doi.org/10.1109/TIP.2026.3689423)] | Video dehazing | 2026-07-24 |
| TMM | **Optimizing a 4D Lookup Table for Low-Light Video Enhancement via Wavelet Priori** | [[paper](https://doi.org/10.1109/TMM.2026.3651020)] | Video enhancement | 2026-07-24 |
| TPAMI | **Deep Lookup Network** | [[paper](https://doi.org/10.1109/TPAMI.2025.3605660)] | Efficient vision inference | 2026-07-24 |

**Preprints**

| Venue | Title | Links | Topic | Added |
|:---:|:---|:---:|:---:|:---:|
| arXiv | **ConvLUT: Rethinking Convolutional Architectures for Ultra-Low-Latency LUT-Based Inference** | [[paper](https://arxiv.org/abs/2611.11507)] | Efficient neural networks | 2026-11-12 |
| arXiv | **CodeQuant2: Enhanced Outlier Mitigation and Adaptive Clustering for Low-Precision LRMs** | [[paper](https://arxiv.org/abs/2611.09868)] | Model quantization | 2026-12-04 |
| arXiv | **SHq: Learnable Grids for LLM Weight Quantization** | [[paper](https://arxiv.org/abs/2611.02966)] | Model quantization | 2026-12-04 |
| arXiv | **Implementation Note 2: Approximating a Smooth Three-Dimensional Function on a Coarse Lattice** | [[paper](https://arxiv.org/abs/2610.00203)] | LUT representation | 2026-11-12 |
| arXiv | **Lossless Compression of Lookup Tables for Hardware Applications** | [[paper](https://arxiv.org/abs/2609.36634)] | LUT representation | 2026-10-09 |
| arXiv | **PrefLUT: Reusable and Refinable Personalized Color Editing from Pairwise Preferences** | [[paper](https://arxiv.org/abs/2609.34133)] | Image enhancement | 2026-10-09 |
| arXiv | **LoopLUT: 3D Lookup Tables with Progressive Region Refinement for Real-Time 4K Image Enhancement** | [[paper](https://arxiv.org/abs/2609.33593)] | Image enhancement | 2026-10-09 |
| arXiv | **ScaleLUT: A Fully-Parallel Configurable LUT-Based Accelerator for Real-Time Multi-Scale Super-Resolution** | [[paper](https://arxiv.org/abs/2609.16508)] | Image super-resolution | 2026-11-12 |
| arXiv | **DiffLUT-Net: Differentiable Training of FPGA LUT Networks with Learnable Connectivity** | [[paper](https://arxiv.org/abs/2609.09254)] | Efficient neural networks | 2026-09-15 |
| arXiv | **FluxBin: Flexible LUT-based Ultra-low-bit LLM Inference by Algorithm-Kernel Synergy** | [[paper](https://arxiv.org/abs/2608.15602)] | Efficient LLM inference | 2026-09-15 |
| arXiv | **Deep Analog: Open-Set Film Emulation with Reference-Conditioned 3D LUTs** | [[paper](https://arxiv.org/abs/2608.14702)] | Style transfer | 2026-09-15 |
| arXiv | **Unified Lookup-Table Inference with Signed-Digit K/V Caches for Ternary LLMs** | [[paper](https://arxiv.org/abs/2608.03229)] | Efficient LLM inference | 2026-09-15 |
| arXiv | **DY-LUT: Depth-Aware YCbCr Lookup Tables for Real-Time Underwater Image Enhancement** | [[paper](https://arxiv.org/abs/2607.22801)] | Underwater image enhancement | 2026-09-15 |
| arXiv | **Illuminant-Adaptive 3D Lookup Tables for Camera Color Correction** | [[paper](https://arxiv.org/abs/2607.11681)] | Color correction | 2026-07-24 |
| arXiv | **Fully Trainable Deep Differentiable Logic Gate Networks and Lookup Table Networks** | [[paper](https://arxiv.org/abs/2607.09399)] | Efficient neural networks | 2026-07-24 |
| arXiv | **FPGN: Redefining Ultra-Fast Programmable Gate-based Neural Acceleration with Differentiable LUTs** | [[paper](https://arxiv.org/abs/2607.08427)] | ML acceleration | 2026-09-15 |
| arXiv | **Multimodal 3D LUT Generation via StatLUT with Statistical Features for Photorealistic Style Transfer** | [[paper](https://arxiv.org/abs/2607.08227)] | Style transfer | 2026-07-24 |
| arXiv | **MxGLUT: A Reconfigurable LUT-Centric Broadcast Dataflow Accelerator for Mixed-Precision GEMM** | [[paper](https://arxiv.org/abs/2607.01607)] | ML acceleration | 2026-09-15 |
| arXiv | **PALUTE: Processing-In-Memory Acceleration via Lookup Table for Edge LLM Inference** | [[paper](https://arxiv.org/abs/2606.08891)] | Efficient LLM inference | 2026-09-15 |
| arXiv | **HGQ-LUT: Fast LUT-Aware Training and Efficient Architectures for DNN Inference** | [[paper](https://arxiv.org/abs/2604.22293)] | Efficient neural networks | 2026-09-15 |
| arXiv | **LoR-LUT: Learning Compact 3D Lookup Tables via Low-Rank Residuals** | [[paper](https://arxiv.org/abs/2602.22607)] | Image enhancement | 2026-07-24 |

### 2025

**Peer-reviewed**

| Venue | Title | Links | Topic | Added |
|:---:|:---|:---:|:---:|:---:|
| AAAI | **DPLUT: Unsupervised Low-Light Image Enhancement with Lookup Tables and Diffusion Priors** | [[paper](https://doi.org/10.1609/aaai.v39i5.32565)] | Low-light enhancement | 2026-07-24 |
| AAAI | **Efficient Neural Network Encoding for 3D Color Lookup Tables** | [[paper](https://doi.org/10.1609/aaai.v39i9.33059)] | LUT representation | 2026-07-24 |
| AAAI | **Multi-Frame Deformable Look-Up Table for Compressed Video Quality Enhancement** | [[paper](https://doi.org/10.1609/aaai.v39i3.32351)] | Video enhancement | 2026-07-24 |
| CVPR | **AutoLUT: LUT-Based Image Super-Resolution with Automatic Sampling and Adaptive Residual Learning** | [[paper](https://openaccess.thecvf.com/content/CVPR2025/html/Xu_AutoLUT_LUT-Based_Image_Super-Resolution_with_Automatic_Sampling_and_Adaptive_Residual_CVPR_2025_paper.html)] [[code](https://github.com/SuperKenVery/AutoLUT)] | Image super-resolution | 2026-07-24 |
| CVPR | **DnLUT: Ultra-Efficient Color Image Denoising via Channel-Aware Lookup Tables** | [[paper](https://openaccess.thecvf.com/content/CVPR2025/html/Yang_DnLUT_Ultra-Efficient_Color_Image_Denoising_via_Channel-Aware_Lookup_Tables_CVPR_2025_paper.html)] [[code](https://github.com/Stephen0808/DnLUT)] | Image denoising | 2026-07-24 |
| ICCV | **IM-LUT: Interpolation Mixing Look-Up Tables for Image Super-Resolution** | [[paper](https://openaccess.thecvf.com/content/ICCV2025/html/Park_IM-LUT_Interpolation_Mixing_Look-Up_Tables_for_Image_Super-Resolution_ICCV_2025_paper.html)] | Image super-resolution | 2026-07-24 |
| ICCV | **Lightweight and Fast Real-Time Image Enhancement via Decomposition of the Spatial-Aware Lookup Tables** | [[paper](https://openaccess.thecvf.com/content/ICCV2025/html/Kim_Lightweight_and_Fast_Real-time_Image_Enhancement_via_Decomposition_of_the_ICCV_2025_paper.html)] | Image enhancement | 2026-07-24 |
| ICCV | **LUT-Fuse: Towards Extremely Fast Infrared and Visible Image Fusion via Distillation to Learnable Look-Up Tables** | [[paper](https://openaccess.thecvf.com/content/ICCV2025/html/Yi_LUT-Fuse_Towards_Extremely_Fast_Infrared_and_Visible_Image_Fusion_via_ICCV_2025_paper.html)] [[code](https://github.com/zyb5/LUT-Fuse)] | Image fusion | 2026-07-24 |
| ICCV | **SA-LUT: Spatial Adaptive 4D Look-Up Table for Photorealistic Style Transfer** | [[paper](https://openaccess.thecvf.com/content/ICCV2025/html/Gong_SA-LUT_Spatial_Adaptive_4D_Look-Up_Table_for_Photorealistic_Style_Transfer_ICCV_2025_paper.html)] | Style transfer | 2026-07-24 |
| ICCV | **Video Color Grading via Look-Up Table Generation** | [[paper](https://openaccess.thecvf.com/content/ICCV2025/html/Shin_Video_Color_Grading_via_Look-Up_Table_Generation_ICCV_2025_paper.html)] | Video color grading | 2026-07-24 |
| NeurIPS | **Pan-LUT: Efficient Pan-Sharpening via Learnable Look-Up Tables** | [[paper](https://proceedings.neurips.cc/paper_files/paper/2025/hash/b7e80990ff6268f8572eab63b7b7da05-Abstract-Conference.html)] | Pan-sharpening | 2026-07-24 |
| HPCA | **FIGLUT: An Energy-Efficient Accelerator Design for FP-INT GEMM Using Look-Up Tables** | [[paper](https://doi.org/10.1109/HPCA61900.2025.00085)] | ML acceleration | 2026-07-24 |
| HPCA | **LUT-DLA: Lookup Table as Efficient Extreme Low-Bit Deep Learning Accelerator** | [[paper](https://doi.org/10.1109/HPCA61900.2025.00057)] | ML acceleration | 2026-07-24 |
| IJCV | **Learning Extensible Series-Parallel Lookup Tables for Efficient Image Super-Resolution** | [[paper](https://doi.org/10.1007/s11263-025-02516-1)] | Image super-resolution | 2026-07-24 |
| TMM | **WV-LUT: Wide Vision Lookup Tables for Real-Time Low-Light Image Enhancement** | [[paper](https://doi.org/10.1109/TMM.2025.3535342)] | Low-light enhancement | 2026-07-24 |

**Preprints**

| Venue | Title | Links | Topic | Added |
|:---:|:---|:---:|:---:|:---:|
| arXiv | **Anisotropic Pooling for LUT-Realizable CNN Image Restoration** | [[paper](https://arxiv.org/abs/2510.21437)] | Image restoration | 2026-07-24 |
| arXiv | **Receptive Field Expanded Look-Up Tables for Vision Inference: Advancing from Low-Level to High-Level Tasks** | [[paper](https://arxiv.org/abs/2510.10522)] | Efficient vision inference | 2026-07-24 |
| arXiv | **FlowLUT: Efficient Image Enhancement via Differentiable LUTs and Iterative Flow Matching** | [[paper](https://arxiv.org/abs/2509.23608)] | Image enhancement | 2026-07-24 |
| arXiv | **In-Loop Filtering Using Learned Look-Up Tables for Video Coding** | [[paper](https://arxiv.org/abs/2509.09494)] | Video coding | 2026-07-24 |
| arXiv | **A Survey on LUT-Based Deep Neural Networks Implemented in FPGAs** | [[paper](https://arxiv.org/abs/2506.07367)] | Survey | 2026-07-24 |

### 2024

**Peer-reviewed**

| Venue | Title | Links | Topic | Added |
|:---:|:---|:---:|:---:|:---:|
| AAAI | **Efficient Look-Up Table from Expanded Convolutional Network for Accelerating Image Super-Resolution** | [[paper](https://doi.org/10.1609/aaai.v38i7.28495)] | Image super-resolution | 2026-07-24 |
| AAAI | **NILUT: Conditional Neural Implicit 3D Lookup Tables for Image Enhancement** | [[paper](https://doi.org/10.1609/aaai.v38i2.27901)] [[code](https://github.com/mv-lab/nilut)] | Image enhancement | 2026-07-24 |
| ACM MM | **Expanded Convolutional Neural Network Based Look-Up Tables for High Efficient Single-Image Super-Resolution** | [[paper](https://doi.org/10.1145/3664647.3681255)] | Image super-resolution | 2026-07-24 |
| ACM MM | **Prompt-Guided Image-Adaptive Neural Implicit Lookup Tables for Interpretable Image Enhancement** | [[paper](https://doi.org/10.1145/3664647.3680743)] | Image enhancement | 2026-07-24 |
| CVPR | **Look-Up Table Compression for Efficient Image Restoration** | [[paper](https://openaccess.thecvf.com/content/CVPR2024/html/Li_Look-Up_Table_Compression_for_Efficient_Image_Restoration_CVPR_2024_paper.html)] [[code](https://github.com/leenas233/DFC)] | Image restoration | 2026-07-24 |
| ECCV | **Image-Adaptive 3D Lookup Tables for Real-Time Image Enhancement with Bilateral Grids** | [[paper](https://www.ecva.net/papers/eccv_2024/papers_ECCV/html/6517_ECCV_2024_paper.php)] | Image enhancement | 2026-07-24 |
| ECCV | **Online Video Quality Enhancement with Spatial-Temporal Look-Up Tables** | [[paper](https://www.ecva.net/papers/eccv_2024/papers_ECCV/html/9175_ECCV_2024_paper.php)] | Video enhancement | 2026-07-24 |
| ECCV | **Taming Lookup Tables for Efficient Image Retouching** | [[paper](https://www.ecva.net/papers/eccv_2024/papers_ECCV/html/7541_ECCV_2024_paper.php)] [[code](https://github.com/Stephen0808/ICELUT)] | Image retouching | 2026-07-24 |
| ICLR | **LUT-GEMM: Quantized Matrix Multiplication Based on LUTs for Efficient Inference in Large-Scale Generative Language Models** | [[paper](https://openreview.net/forum?id=gLARhFLE0F)] [[code](https://github.com/naver-aics/lut-gemm)] | Efficient LLM inference | 2026-07-24 |
| NeurIPS | **TinyLUT: Tiny Look-Up Table for Efficient Image Restoration at the Edge** | [[paper](https://proceedings.neurips.cc/paper_files/paper/2024/hash/9b01c4a7d3fc49875dad3c13848bcd9e-Abstract-Conference.html)] [[code](https://github.com/Jonas-KD/TinyLUT)] | Image restoration | 2026-07-24 |
| ICASSP | **AttentionLUT: Attention Fusion-Based Canonical Polyadic LUT for Real-Time Image Enhancement** | [[paper](https://doi.org/10.1109/ICASSP48485.2024.10445905)] | Image enhancement | 2026-07-24 |
| IJCAI | **Hundred-Kilobyte Lookup Tables for Efficient Single-Image Super-Resolution** | [[paper](https://www.ijcai.org/proceedings/2024/95)] | Image super-resolution | 2026-07-24 |
| TIP | **Online Streaming Video Super-Resolution with Convolutional Look-Up Table** | [[paper](https://doi.org/10.1109/TIP.2024.3374104)] [[code](https://github.com/quzefan/ConvLUT)] | Video super-resolution | 2026-07-24 |
| TPAMI | **Toward DNN of LUTs: Learning Efficient Image Restoration with Multiple Look-Up Tables** | [[paper](https://doi.org/10.1109/TPAMI.2024.3401048)] [[code](https://github.com/ddlee-cn/MuLUT)] | Image restoration | 2026-07-24 |

**Preprints**

| Venue | Title | Links | Topic | Added |
|:---:|:---|:---:|:---:|:---:|
| arXiv | **Pixel Embedding: Fully Quantized Convolutional Neural Network with Differentiable Lookup Table** | [[paper](https://arxiv.org/abs/2407.16174)] | Model quantization | 2026-07-24 |
| arXiv | **WB LUTs: Contrastive Learning for White Balancing Lookup Tables** | [[paper](https://arxiv.org/abs/2404.10133)] | White balance | 2026-07-24 |

### 2023

**Peer-reviewed**

| Venue | Title | Links | Topic | Added |
|:---:|:---|:---:|:---:|:---:|
| ACM MM | **FastLLVE: Real-Time Low-Light Video Enhancement with Intensity-Aware Look-Up Table** | [[paper](https://doi.org/10.1145/3581783.3611933)] | Video enhancement | 2026-07-24 |
| ICCV | **MEFLUT: Unsupervised 1D Lookup Tables for Multi-Exposure Image Fusion** | [[paper](https://openaccess.thecvf.com/content/ICCV2023/html/Jiang_MEFLUT_Unsupervised_1D_Lookup_Tables_for_Multi-exposure_Image_Fusion_ICCV_2023_paper.html)] [[code](https://github.com/Hedlen/MEFLUT)] | Image fusion | 2026-07-24 |
| ICCV | **Reconstructed Convolution Module Based Look-Up Tables for Efficient Image Super-Resolution** | [[paper](https://openaccess.thecvf.com/content/ICCV2023/html/Liu_Reconstructed_Convolution_Module_Based_Look-Up_Tables_for_Efficient_Image_Super-Resolution_ICCV_2023_paper.html)] | Image super-resolution | 2026-07-24 |
| NeurIPS | **Lookup Table Meets Local Laplacian Filter: Pyramid Reconstruction Network for Tone Mapping** | [[paper](https://proceedings.neurips.cc/paper_files/paper/2023/hash/b3a08d179347e33414badadf100e4e8d-Abstract-Conference.html)] | Tone mapping | 2026-07-24 |
| TIP | **4D LUT: Learnable Context-Aware 4D Lookup Table for Image Enhancement** | [[paper](https://doi.org/10.1109/TIP.2023.3290849)] | Image enhancement | 2026-07-24 |

**Preprints**

| Venue | Title | Links | Topic | Added |
|:---:|:---|:---:|:---:|:---:|
| arXiv | **LUT-GCE: Lookup Table Global Curve Estimation for Fast Low-Light Image Enhancement** | [[paper](https://arxiv.org/abs/2306.07083)] | Low-light enhancement | 2026-07-24 |
| arXiv | **NLUT: Neural-Based 3D Lookup Tables for Video Photorealistic Style Transfer** | [[paper](https://arxiv.org/abs/2303.09170)] | Style transfer | 2026-07-24 |

### 2022

**Peer-reviewed**

| Venue | Title | Links | Topic | Added |
|:---:|:---|:---:|:---:|:---:|
| ACM MM | **CLUT-Net: Learning Adaptively Compressed Representations of 3DLUTs for Lightweight Image Enhancement** | [[paper](https://doi.org/10.1145/3503161.3547879)] | Image enhancement | 2026-07-24 |
| CVPR | **AdaInt: Learning Adaptive Intervals for 3D Lookup Tables on Real-Time Image Enhancement** | [[paper](https://openaccess.thecvf.com/content/CVPR2022/html/Yang_AdaInt_Learning_Adaptive_Intervals_for_3D_Lookup_Tables_on_Real-Time_CVPR_2022_paper.html)] [[code](https://github.com/ImCharlesY/AdaInt)] | Image enhancement | 2026-07-24 |
| CVPR | **Learnable Lookup Table for Neural Network Quantization** | [[paper](https://openaccess.thecvf.com/content/CVPR2022/html/Wang_Learnable_Lookup_Table_for_Neural_Network_Quantization_CVPR_2022_paper.html)] | Model quantization | 2026-07-24 |
| ECCV | **Learning Series-Parallel Lookup Tables for Efficient Image Super-Resolution** | [[paper](https://www.ecva.net/papers/eccv_2022/papers_ECCV/html/6698_ECCV_2022_paper.php)] [[code](https://github.com/zhjy2016/SPLUT)] | Image super-resolution | 2026-07-24 |
| ECCV | **MuLUT: Cooperating Multiple Look-Up Tables for Efficient Image Super-Resolution** | [[paper](https://www.ecva.net/papers/eccv_2022/papers_ECCV/html/1756_ECCV_2022_paper.php)] [[code](https://github.com/ddlee-cn/MuLUT)] | Image super-resolution | 2026-07-24 |
| ECCV | **SepLUT: Separable Image-Adaptive Lookup Tables for Real-Time Image Enhancement** | [[paper](https://www.ecva.net/papers/eccv_2022/papers_ECCV/html/1740_ECCV_2022_paper.php)] [[code](https://github.com/ImCharlesY/SepLUT)] | Image enhancement | 2026-07-24 |
| TPAMI | **Learning Image-Adaptive 3D Lookup Tables for High Performance Photo Enhancement in Real-Time** | [[paper](https://doi.org/10.1109/TPAMI.2020.3026740)] [[code](https://github.com/HuiZeng/Image-Adaptive-3DLUT)] | Image enhancement | 2026-07-24 |

### 2021

**Peer-reviewed**

| Venue | Title | Links | Topic | Added |
|:---:|:---|:---:|:---:|:---:|
| CVPR | **Practical Single-Image Super-Resolution Using Look-Up Table** | [[paper](https://openaccess.thecvf.com/content/CVPR2021/html/Jo_Practical_Single-Image_Super-Resolution_Using_Look-Up_Table_CVPR_2021_paper.html)] [[code](https://github.com/yhjo09/SR-LUT)] | Image super-resolution | 2026-07-24 |
| ICCV | **Real-Time Image Enhancer via Learnable Spatial-Aware 3D Lookup Tables** | [[paper](https://openaccess.thecvf.com/content/ICCV2021/html/Wang_Real-Time_Image_Enhancer_via_Learnable_Spatial-Aware_3D_Lookup_Tables_ICCV_2021_paper.html)] | Image enhancement | 2026-07-24 |

### 2019

**Preprints**

| Venue | Title | Links | Topic | Added |
|:---:|:---|:---:|:---:|:---:|
| arXiv | **LUTNet: Speeding Up Deep Neural Network Inferencing via Look-Up Tables** | [[paper](https://arxiv.org/abs/1905.10601)] | Efficient neural networks | 2026-07-24 |

### 2018

**Preprints**

| Venue | Title | Links | Topic | Added |
|:---:|:---|:---:|:---:|:---:|
| arXiv | **Iteratively Training Look-Up Tables for Network Quantization** | [[paper](https://arxiv.org/abs/1811.05355)] | Model quantization | 2026-07-24 |

<!-- PAPER_TABLES:END -->

## Contributing

Contributions are welcome. Please:

1. Add only papers whose central contribution is LUT-based.
2. Prefer the final publication year and an official proceedings or DOI link;
   use arXiv only when no formal version is confirmed.
3. Add an official code link when one is publicly available.
4. Keep the list grouped by descending year, peer-reviewed entries before
   arXiv preprints, with preprints ordered by descending arXiv ID.
5. Set the `Added` column to the date the paper was first added to the list;
   record later upgrades and code links in [CHANGELOG.md](CHANGELOG.md).

## License

Released under the [MIT License](LICENSE).

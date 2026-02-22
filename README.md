# Applied ML Projects

This repository contains selected technical reports accompanying applied machine learning and signal processing projects.

## 1. ALS / Dysarthria Speech Classification Model

**Focus**

Automated classification of ALS and dysarthria severity from speech recordings using deep representation learning. The objective is to detect subtle acoustic biomarkers in a non-invasive, subject-level prediction framework.

**Approach**

Leveraged pretrained Wav2Vec2 embeddings with LoRA fine-tuning to adapt representations under limited data conditions. Aggregated multiple utterances per subject using attention-based temporal pooling, followed by lightweight MLP classification. Addressed class imbalance via weighted cross-entropy and controlled ablation studies.

**Results**

The best-performing model achieved:

+ 0.824 Macro-F1
+ 1.9× improvement over baseline (0.437)

Ablations showed attention pooling and class-weighted loss were critical to performance, while alternatives such as mean pooling and focal loss were less effective. Results demonstrate the effectiveness of pretrained speech representations combined with careful imbalance handling for clinical audio modeling.

📄 [Technical Report](https://raw.githubusercontent.com/dominicdimambro/Cognitive-Echo-Detecting-Neurodegenerative-Disorders-from-Speech/main/Detecting_Neurodegenerative_Disorders_from_Speech.pdf)

💻 [Code Repository](https://github.com/dominicdimambro/Cognitive-Echo-Detecting-Neurodegenerative-Disorders-from-Speech)

## 2. Multi-Channel NMF Blind Source Separation

**Focus**

Blind source separation of stereo music mixtures using a fully unsupervised, model-based approach. The goal is to improve separation quality and reduce reconstruction artifacts relative to mixture and harmonic–percussive baselines, without relying on supervised training data.

**Approach**

Built a complex STFT-based multi-channel NMF (MC-NMF) pipeline modeling inter-channel phase and magnitude relationships. Replaced hard component assignment with a weighted scoring framework, introduced adaptive per-track component selection, and refined reconstruction using soft Wiener masking to improve robustness and reduce musical noise.

**Results**

Evaluated on 100 MUSDB18 tracks, the proposed pipeline achieved:

+ −6.64 dB mean SDR
+ +5.71 dB over the raw mixture
+ +3.65 dB over HPSS baseline
+ Improved SDR on 92% of tracks
+ Improved SAR by +5.23 dB over mixture

Gains were consistent across diverse material, though performance remains limited by the fully blind setting, with residual leakage in dense harmonic mixes.

📄 [Technical Report](https://raw.githubusercontent.com/dominicdimambro/MLSP_BSS/main/MCNMF_BSS_Pipeline.pdf)

💻 [Code Repository](https://github.com/dominicdimambro/MLSP_BSS)

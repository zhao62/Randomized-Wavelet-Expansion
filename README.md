# Data Augmentation via Randomized Wavelet Expansion and Its Application in Few-Shot Fault Diagnosis of Aviation Hydraulic Pumps

*Minghang Zhao, Xuyun Fu, Yongjian Zhang, Linghui Meng, and Shisheng Zhong*  
*Harbin Institute of Technology and China Electronic Product Reliability and Environmental Testing Institute*

[![DOI](https://img.shields.io/badge/DOI-10.1109%2FTIM.2021.3130300-blue)](https://doi.org/10.1109/TIM.2021.3130300)
[![Free PDF](https://img.shields.io/badge/PDF-Author's_Manuscript-brightgreen)](https://zhao62.github.io/Randomized-Wavelet-Expansion/Randomized-Wavelet-Expansion-Few-Shot-Fault-Diagnosis-Zhao-2022.pdf)
[![Project Page](https://img.shields.io/badge/Website-Project_Page-informational)](https://zhao62.github.io/Randomized-Wavelet-Expansion/)
[![Journal](https://img.shields.io/badge/IEEE_TIM-2022-orange)](https://doi.org/10.1109/TIM.2021.3130300)
[![Google Scholar](https://img.shields.io/badge/Google_Scholar-Profile-4285F4)](https://scholar.google.com/citations?user=k82TzLwAAAAJ&hl=en)

---

### 📄 Free Full-Text Access (Author's Manuscript)

* **Download Free PDF:** **[Randomized-Wavelet-Expansion-Few-Shot-Fault-Diagnosis-Zhao-2022.pdf](https://zhao62.github.io/Randomized-Wavelet-Expansion/Randomized-Wavelet-Expansion-Few-Shot-Fault-Diagnosis-Zhao-2022.pdf)**
* **Publisher Version (Version of Record):** [IEEE Xplore](https://doi.org/10.1109/TIM.2021.3130300)

> *Copyright Notice: © 2021 IEEE. Personal use of this material is permitted. Permission from IEEE must be obtained for all other uses, in any current or future media, including reprinting/republishing this material for advertising or promotional purposes, creating new collective works, for resale or redistribution to servers or lists, or reuse of any copyrighted component of this work in other works.*

---

## 🔍 Research Problem: Class Imbalance & Few-Shot Vibration Diagnostics

In **Prognostics and Health Management (PHM)** of critical mechanical systems such as aviation hydraulic pumps, bearings, and gearboxes, healthy operational records are abundant whereas labeled fault samples are extremely scarce (often fewer than ten samples per fault class). This severe **class imbalance** causes deep learning models to overfit and misclassify faulty states as healthy.

Unlike computer vision—where flips, crops, and rotations preserve object labels—mechanical vibration signals are governed by subtle frequency, amplitude, and phase characteristics that are easily distorted by naive Euclidean interpolation or unstable Generative Adversarial Networks (GANs). To overcome this, we propose **Randomized Wavelet Expansion (RWE)**, a lightweight, purely signal-processing-based data augmentation method.

---

## ⚙️ Methodology Overview (RWE)

<p align="center">
  <img src="fig3.png" alt="Fig. 3. Three-level wavelet packet tree and corresponding frequency ranges" width="85%">
</p>
<p align="center">
  <em>Fig. 3. Three-level wavelet packet decomposition tree partitioning vibration signals into distinct frequency bands.</em>
</p>

1. **Frequency-Preserving Decomposition (WPD):** Unlike Euclidean-space oversampling, RWE decomposes raw vibration signals into multi-band wavelet packet coefficients, preserving the fault-characteristic frequency structure of the original sample.

<p align="center">
  <img src="fig4.png" alt="Fig. 4. Detailed procedure of the developed RWE for data augmentation" width="85%">
</p>
<p align="center">
  <em>Fig. 4. Eight-step workflow of Randomized Wavelet Expansion (RWE) for synthesizing class-preserving vibration samples.</em>
</p>

2. **Randomized Coefficient Expansion:** A wavelet packet node is randomly selected at each epoch and expanded via a controlled uniform range (`τ ∈ [0, α · max(|W|))`), generating diverse synthetic faulty signals without requiring adversarial generator–discriminator training.
3. **Statistical Consistency Enforcement:** Before and after wavelet packet reconstruction (WPR), samples are zero-averaged and rescaled to preserve the exact mean (`0`) and standard deviation (`σ₁ = σ₂`) of the original real sample, ensuring synthetic signals remain faithful to their true fault category.

---

## 🌐 Key Findings & Cross-Disciplinary Relevance

Evaluated under extreme few-shot imbalance scenarios (only five faulty training samples per class) across an **aviation hydraulic pump** test rig, the **Case Western Reserve University (CWRU) bearing** dataset, and a **drivetrain gearbox** dataset:

Qualitative Takeaways (see full paper for detailed experiments & t-SNE visualizations):
* **Effective Few-Shot Generalization Without GANs:** Augmenting minority faulty classes during each training epoch diversifies decision boundaries, substantially mitigating overfitting without the optimization instability of generative adversarial models.
* **Cross-Machine Transferability:** Experiments across hydraulic pumps, rolling bearings, and planetary/parallel gearboxes confirm that frequency- and statistic-preserving wavelet expansion generalizes effectively across diverse rotating and reciprocating machinery.
* **Controllable Diversity via `α`:** Adjusting the expansion coefficient `α` systematically balances sample diversity against class fidelity alongside network capacity.

**Cross-Disciplinary Applicability:**  
Because RWE operates directly as a lightweight signal-level augmentation step, it can be plugged into virtually any **1D CNN, Transformer, or time-series classifier** for **imbalanced vibration, acoustic emission, sound, and industrial sensor analytics**.

---

## 🔗 Related Work in Our Group (PHM & Intelligent Diagnostics)

* **CAAN (Ships and Offshore Structures, 2026):** *Control-aware affine network: a novel framework for reliable fault diagnosis of marine diesel engines in dynamic maneuvers* — [Project Page & Free PDF](https://zhao62.github.io/Control-Aware-Affine-Network/)
* **CA-DANN (Transactions of the Institute of Measurement and Control, 2026):** *Fault diagnosis of marine diesel engine via control-aware domain adversarial network: A control-diagnosis collaboration perspective* — [Project Page & Free PDF](https://zhao62.github.io/Control-Aware-Domain-Adversarial-Network/)
* **TSRF (Measurement, 2025):** *Thermodynamic Simulation-assisted Random Forest: Towards explainable fault diagnosis of combustion chamber components of marine diesel engines* — [Project Page & Free PDF](https://zhao62.github.io/Thermodynamic-Simulation-Assisted-Random-Forest/)
* **SDTL (Journal of Power Sources, 2025):** *Deep transfer learning enabled online state-of-health estimation of lithium-ion batteries under small samples across different cathode materials, ambient temperature and charge-discharge protocols* — [Project Page & Free PDF](https://zhao62.github.io/SDTL-Battery-SOH/)
* **BMSFormer (Energy, 2024):** *BMSFormer: An efficient deep learning model for online state-of-health estimation of lithium-ion batteries under high-frequency early SOC data with strong correlated single health indicator* — [Project Page & Free PDF](https://zhao62.github.io/BMSFormer/)
* **WPD (Advanced Engineering Informatics, 2022):** *Highly Imbalanced Fault Diagnosis of Mechanical Systems Based on Wavelet Packet Distortion and Convolutional Neural Networks* — [Project Page & Free PDF](https://zhao62.github.io/Wavelet-Packet-Distortion/)
* **EMR (Computers in Industry, 2022):** *Empirical Mode Reconstruction: Preserving Intrinsic Components in Data Augmentation for Intelligent Fault Diagnosis of Civil Aviation Hydraulic Pumps* — [Project Page & Free PDF](https://zhao62.github.io/Empirical-Mode-Reconstruction/)
* **ResNet-APReLU (IEEE TIE, 2021):** *Deep Residual Networks With Adaptively Parametric Rectifier Linear Units for Fault Diagnosis* — [Project Page & Free PDF](https://zhao62.github.io/Adaptively-Parametric-ReLU/)

---

## 📝 Citation

If you find this method or paper helpful for your research, please consider citing:

```bibtex
@article{zhao2022rwe,
  title={Data Augmentation via Randomized Wavelet Expansion and Its Application in Few-Shot Fault Diagnosis of Aviation Hydraulic Pumps},
  author={Zhao, Minghang and Fu, Xuyun and Zhang, Yongjian and Meng, Linghui and Zhong, Shisheng},
  journal={IEEE Transactions on Instrumentation and Measurement},
  volume={71},
  pages={1--13},
  year={2022},
  publisher={IEEE},
  doi={10.1109/TIM.2021.3130300}
}
```

---

## 📬 Contact

For academic inquiries or full-text PDF requests for personal, non-commercial academic use, please feel free to contact the corresponding author: Minghang Zhao (`zhaomh@hit.edu.cn`). I am always happy to share a personal copy.

* **Google Scholar:** [Minghang Zhao's Google Scholar](https://scholar.google.com/citations?user=k82TzLwAAAAJ&hl=en)

---

**Topics:** `Data Augmentation` · `Few-Shot Learning` · `Fault Diagnosis` · `Wavelet Packet Transform` · `Class Imbalance` · `Vibration Signal Processing` · `Aviation Hydraulic Pump` · `PHM`

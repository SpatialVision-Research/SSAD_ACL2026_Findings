<div align="center">

# From Mimesis to Metamorphosis: <br> Evolving VLM Judges via In-Context Comparing and Knowledge Internalization

<p align="center">
  <strong>Juntuo Wang</strong><sup>1,2*</sup> &nbsp;&nbsp;
  <strong>Yuming Qiao</strong><sup>1*</sup> &nbsp;&nbsp;
  <strong>Yifan Yang</strong><sup>1*</sup> &nbsp;&nbsp;
  <strong>Lunxi Yuan</strong><sup>1</sup> &nbsp;&nbsp;
  <strong>Liang Luo</strong><sup>1†</sup> &nbsp;&nbsp;
  <strong>Dan Meng</strong><sup>1†</sup>
</p>

<p align="center">
  <sup>1</sup>OPPO AI Center &nbsp;&nbsp;&nbsp; <sup>2</sup>Brown University <br>
  <sup>*</sup>Equal contribution &nbsp;&nbsp; <sup>†</sup>Corresponding authors
</p>

<p align="center">
  <a href="https://github.com/SpatialVision-Research/SSAD_ACL2026_Findings"><img src="https://img.shields.io/badge/Project-Page-blue?style=flat-square" alt="Project"></a>
  <a href="#"><img src="https://img.shields.io/badge/Paper-ACL%202026%20Findings-b31b1b?style=flat-square" alt="Paper"></a>
  <a href="#"><img src="https://img.shields.io/badge/Code-Coming%20Soon-green?style=flat-square" alt="Code"></a>
  <a href="https://github.com/SpatialVision-Research/SSAD_ACL2026_Findings/stargazers"><img src="https://img.shields.io/github/stars/SpatialVision-Research/SSAD_ACL2026_Findings?style=flat-square" alt="Stars"></a>
</p>

<p align="center">
  <img src="assets/First.png" alt="S²AD Teaser" width="95%">
</p>

</div>

---

## 🌟 Highlights

> **TL;DR.** We reframe subjective assessment as **comparative placement on a contextual ruler**, evolving a VLM judge from **Mimesis** (learning by comparing against exemplars) to **Metamorphosis** (internalizing comparison into semantic *Language Buttons*) — enabling **rank-invariant**, **scale-steerable**, and **retrieval-free** inference.

- 🧭 **Scale-aware comparative training.** A reference-conditioned paradigm with **Dynamic Soft Positioning (DSP)** + **Dynamic Rescale** supervises *relative placement* rather than pointwise regression.
- 🔘 **Language Buttons for retrieval-free judging.** Five discrete semantic levels (*Poor → Excellent*) + a **Standard Table** replace the visual reference pack at inference time.
- 🎚️ **Scale-steerability.** Transfer across benchmarks via a lightweight non-test numeric anchoring step — **no parameter updates required**.

---

## 🎨 Updates

- 🔥 `2026/04`: Our **S²AD paper** is accepted by **ACL 2026 Findings**.

---

## 🔍 Overview

Subjective assessment is context-sensitive: the meaning of an absolute score is often underdetermined without a reference scale. Humans rarely score in isolation — they *compare* a target against exemplars on an implicit ruler. Motivated by this, we propose **S²AD** (*Semantic-Anchored Scale-Agnostic Distillation*), a two-stage framework organized around the progression from **Mimesis** to **Metamorphosis**.

<div align="center">
  <img src="assets/methods_training.png" alt="S²AD Framework" width="98%">
  <p><em>Overview of the S²AD framework. <b>Left:</b> Stage 1 (Mimesis) trains a retrieval-augmented teacher to place a query on a contextual ruler defined by scored references via Dynamic Soft Positioning. <b>Right:</b> Stage 2 (Metamorphosis) distills the comparative logic into retrieval-free Language Buttons + a Standard Table, enabling rubric-aware, scale-steerable scoring without reference images.</em></p>
</div>

### Stage 1 — Mimesis: Retrieval-Augmented Comparative Training

For each query image, we retrieve `N=4` reference images spanning diverse quality ranges via **hybrid multimodal retrieval** + **score-bin coverage sampling**. The teacher VLM is then trained to place the query on this contextual ruler using:

- **Dynamic Soft Positioning (DSP):** maps a score to a soft position relative to the reference set via a sharpness-controlled sigmoid.
- **Dynamic Rescale:** applies an instance-wise affine transform `s̃ = a·s + b` to both query and anchor scores, forcing the model to learn *relative logic* rather than memorizing absolute values.
- **Interval consistency reward:** refines local calibration between the two nearest bracketing references.
- Optimized end-to-end with **GRPO**.

### Stage 2 — Metamorphosis: Retrieval-Free Internalization

The student (initialized from the Stage-1 teacher) internalizes the comparative ruler via:

- **Language Buttons:** five discrete semantic levels (*Poor / Fair / Good / Very Good / Excellent*) instantiated through a **Standard Table** of level-to-score anchors.
- **Fidelity Reward (Bhattacharyya Coefficient):** aligns the student's pairwise comparison profile with the teacher's across a shared virtual ruler.
- **Virtual DSP:** a retrieval-free rank reward computed over uniform anchors in the rescaled range.
- Multi-objective GRPO: `R_total = w₁·R_fidelity + w₂·R_rank + w₃·R_level`

At inference, the student scores a query image **alone** — no reference images, no retrieval overhead.

---

## 🌏 Code Release

Thank you all for your attention. We are actively cleaning our code and will open source the inference code soon.

---

## 🖋️ Acknowledgement

We sincerely thank the authors and contributors of [visualquality-r1](https://github.com/TianheWu/VisualQuality-R1) and [Q-Insight](https://github.com/lwq20020127/Q-Insight) for their inspiring open-source efforts, which have provided valuable references for our project.
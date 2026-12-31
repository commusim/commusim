# Wenzhe Li (李文哲)

PhD student at Tongji University, jointly trained with Shanghai AI Laboratory.
My research asks how reliable multimodal LLMs are under high information density, using scientific figures as the medium: image quality assessment, error detection and repair, and evidence selection when a figure and its text disagree.

**[Homepage](https://commusim.github.io/)** · [Hugging Face](https://huggingface.co/commusim-hf) · [Email](mailto:liwenzhe@pjlab.org.cn)

## Benchmarks

| | Project | What it measures | Links |
|---|---|---|---|
| <a href="https://commusim.github.io/SIUA/"><img src="https://commusim.github.io/SIUA/assets/logos/siua_emblem.png" height="64" alt="SIU2A"></a> | **SIU2A / SIUA**<br>NeurIPS 2026 ED Track | Can a model spot a deliberate error in a scientific figure and repair it? 1,615 annotated samples from 526 source figures; results of 11 diagnostic and 9 image-editing models. | [Page](https://commusim.github.io/SIUA/) · [Dataset](https://huggingface.co/datasets/commusim-hf/SIUA) · [Results](https://huggingface.co/datasets/commusim-hf/SIUA-Results) · [Code](https://github.com/commusim/SIUA-Eval) · [Paper](https://arxiv.org/abs/2606.03401) |
| <a href="https://commusim.github.io/SIRA/"><img src="https://commusim.github.io/SIRA/assets/logos/sira_logo.png" height="64" alt="SIRA"></a> | **SIRA: Towards Scientific Image Reliable Reasoning Assessment** | Which side does a model trust when a figure and its text disagree? 720 samples from 682 papers; results of 11 models on 4,977 items each. | [Page](https://commusim.github.io/SIRA/) · [Dataset](https://huggingface.co/datasets/commusim-hf/SIRA-Bench) · [Results](https://huggingface.co/datasets/commusim-hf/SIRA-Bench-Results) · [Code](https://github.com/commusim/SIRA-Eval) · [Paper](https://arxiv.org/abs/2612.42332) |
| | **SIQA** | Scientific image quality assessment: 106,261 questions (SIQA-U) and 10,500 expert-rated figures (SIQA-S), plus 9 fine-tuned models that score a figure directly. | [Page](https://commusim.github.io/siqa/) · [Dataset](https://huggingface.co/datasets/SIQA/TrainSet) · [Models](https://huggingface.co/commusim-hf/SIQA-Finetune) · [Code](https://github.com/commusim/SIQA-Eval) · [Paper](https://arxiv.org/abs/2603.06700) |

## Recent

- **2026-12-25** — SIRA preprint released on arXiv: *Towards Scientific Image Reliable Reasoning Assessment*.
- **2026-12** — SIUA evaluation results released: per-sample outputs and judge scores of 11 diagnostic and 9 image-editing models.
- **2026-12** — SIRA-Bench v1.0 released: 720 samples, four text conditions and 710 reviewed image variants.
- **2026** — SIU2A accepted at NeurIPS 2026 ED Track.

## Contact

- Email: liwenzhe@pjlab.org.cn
- Homepage: https://commusim.github.io/
- Hugging Face: https://huggingface.co/commusim-hf
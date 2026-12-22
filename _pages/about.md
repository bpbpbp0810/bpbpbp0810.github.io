---
permalink: /
title: ""
excerpt: ""
author_profile: true
redirect_from:
  - /about/
  - /about.html
---

{% if site.google_scholar_stats_use_cdn %}
{% assign gsDataBaseUrl = "https://cdn.jsdelivr.net/gh/" | append: site.repository | append: "@" %}
{% else %}
{% assign gsDataBaseUrl = "https://raw.githubusercontent.com/" | append: site.repository | append: "/" %}
{% endif %}
{% assign url = gsDataBaseUrl | append: "google-scholar-stats/gs_data_shieldsio.json" %}

<span class='anchor' id='about-me'></span>
# 👋 About Me

Hi! I'm Beomchan Park, a Ph.D. candidate at [KAIST](https://www.kaist.ac.kr/en/), advised by [Prof. Yong Man Ro](https://www.ivllab.kaist.ac.kr/people/professor) at the [Integrated Vision and Language (IVL) Lab](https://www.ivllab.kaist.ac.kr/). I received my B.S. in Electrical Engineering from Korea University.

I'm broadly interested in computer vision and multimodal AI, with a particular focus on **3D/4D visual understanding** and **robust training** in MLLMs/LVLMs. My research aims to develop AI models that can understand the 3D world and perform reliably in real-world environments.

<!-- <a href="https://scholar.google.com/citations?user=8r2twQYAAAAJ&hl=en"><img src="https://img.shields.io/endpoint?url={{ url | url_encode }}&logo=Google%20Scholar&labelColor=f6f6f6&color=9cf&style=flat&label=citations" alt="Google Scholar Citations"></a> -->


# 📖 Education

- *2023 – Present*, **KAIST**, Daejeon, Republic of Korea  
  Ph.D. Candidate in Electrical Engineering (M.S.–Ph.D. Integrated Program)  
  Advisor: Prof. Yong Man Ro

- *2017 – 2023*, **Korea University**, Seoul, Republic of Korea  
  B.S. in Electrical Engineering


# 🎖 Honors and Awards

- *2025*, **Bronze Prize**, 31st Samsung HumanTech Paper Awards (Computer Science & Engineering).  
  Paper: [Meteor: Mamba-based Traversal of Rationale for Large Language and Vision Models](https://arxiv.org/abs/2405.15574)

- *2024*, **Best Paper Award**, KCC Explainable AI (XAI) Workshop.  
  Paper: [CoLLaVO: Crayon Large Language and Vision mOdel](https://aclanthology.org/2024.findings-acl.66/)  
  [KAIST News](https://news.kaist.ac.kr/news/html/news/?mode=V&mng_no=38170) · [INEEJI News](https://www.ineeji.com/en/html/press/press_view.php?idx=249)

- *2023 – Present*, **Government Scholarship**, KAIST.

- *2021*, **Honorable Mention**, The World Embedded Software Contest (Intelligent Humanoid Division).  
  [Demo Video](https://www.youtube.com/watch?v=iA-TCOKYVdk)


# 📝 Publications

<small>* Equal contribution.</small>

## 2026

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">arXiv 2026</div><img src='images/publications/tars.png' alt="TARS" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[TARS: Extending Reinforcement Learning Gains to the Long Tail under Limited Data for Domain-Specific Visual Recognition](https://arxiv.org/abs/2611.37281)

**Beomchan Park**<sup>*</sup>, Seongho Kim<sup>*</sup>, Yong Man Ro

*arXiv preprint, 2026.*

[**Paper**](https://arxiv.org/abs/2611.37281)

- Tailness-aware advantage rescaling for improving long-tail visual recognition through reinforcement learning under limited and imbalanced training data.

</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">ICASSP 2026</div><img src='images/publications/robust-grounding.png' alt="Robust Grounding" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[Robust Grounding with MLLMs Against Occlusion and Small Objects via Language-Guided Semantic Cues](https://arxiv.org/abs/2604.24036)

**Beomchan Park**<sup>*</sup>, Seongho Kim<sup>*</sup>, Hyunjun Kim, Sungjune Park, Yong Man Ro

*2026 IEEE International Conference on Acoustics, Speech and Signal Processing (ICASSP).*

[**Paper**](https://arxiv.org/abs/2604.24036)

- Enhancing the grounding robustness of MLLMs for occluded and small objects through language-guided semantic cues.

</div>
</div>

## 2025

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">arXiv 2025</div><img src='images/publications/lango.png' alt="LANGO" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[Language-guided Learning for Object Detection Tackling Multiple Variations in Aerial Images](https://arxiv.org/abs/2505.23193)

Sungjune Park, Hyunjun Kim, **Beomchan Park**, Yong Man Ro

*arXiv preprint, 2025.*

[**Paper**](https://arxiv.org/abs/2505.23193)

- Language-guided semantic reasoning and relation learning for robust aerial object detection under diverse scene and instance variations.

</div>
</div>

## 2024

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">arXiv 2024</div><img src='images/publications/phantom.png' alt="Phantom" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[Phantom of Latent for Large Language and Vision Models](https://arxiv.org/abs/2409.14713)

Byung-Kwan Lee, Sangyun Chung, Chae Won Kim, **Beomchan Park**, Yong Man Ro

*arXiv preprint, 2024.*

[**Paper**](https://arxiv.org/abs/2409.14713) · [**Code**](https://github.com/ByungKwanLee/Phantom)

- Enhancing vision-language learning through temporary expansion of latent hidden dimensions for efficient multimodal models.

</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">EMNLP 2024</div><img src='images/publications/trol.png' alt="TroL" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[TroL: Traversal of Layers for Large Language and Vision Models](https://aclanthology.org/2024.emnlp-main.633/)

Byung-Kwan Lee, Sangyun Chung, Chae Won Kim, **Beomchan Park**, Yong Man Ro

*2024 Conference on Empirical Methods in Natural Language Processing (EMNLP).*

[**Paper**](https://aclanthology.org/2024.emnlp-main.633/) · [**Code**](https://github.com/ByungKwanLee/TroL)

- Improving vision-language modeling capabilities through token-wise layer reuse without substantially increasing model size.

</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">NeurIPS 2024</div><img src='images/publications/meteor.png' alt="Meteor" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[Meteor: Mamba-based Traversal of Rationale for Large Language and Vision Models](https://arxiv.org/abs/2405.15574)

Byung-Kwan Lee, Chae Won Kim, **Beomchan Park**, Yong Man Ro

*2024 Conference on Neural Information Processing Systems (NeurIPS).*

[**Paper**](https://arxiv.org/abs/2405.15574) · [**Code**](https://github.com/ByungKwanLee/Meteor)

- Incorporating multifaceted rationales through Mamba to improve the reasoning capabilities of vision-language models efficiently.

</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">ECCV 2024</div><img src='images/publications/moai.png' alt="MoAI" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[MoAI: Mixture of All Intelligence for Large Language and Vision Models](https://arxiv.org/abs/2403.07508)

Byung-Kwan Lee, **Beomchan Park**, Chae Won Kim, Yong Man Ro

*2024 European Conference on Computer Vision (ECCV).*

[**Paper**](https://arxiv.org/abs/2403.07508) · [**Code**](https://github.com/ByungKwanLee/MoAI)

- Integrating complementary visual knowledge from specialized computer vision models to enhance real-world scene understanding.

</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">ACL Findings 2024</div><img src='images/publications/collavo.png' alt="CoLLaVO" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[CoLLaVO: Crayon Large Language and Vision mOdel](https://aclanthology.org/2024.findings-acl.66/)

Byung-Kwan Lee, **Beomchan Park**, Chae Won Kim, Yong Man Ro

*2024 Findings of the Association for Computational Linguistics (ACL Findings).*

[**Paper**](https://aclanthology.org/2024.findings-acl.66/) · [**Code**](https://github.com/ByungKwanLee/CoLLaVO)

- Improving object-level visual understanding and zero-shot vision-language performance through Crayon Prompts and Dual QLoRA.

</div>
</div>


# 🤝 Academic Service

**Conference and Workshop Reviewer**

- International Conference on Learning Representations (ICLR), 2027
- ACL Rolling Review (ARR), May 2025, October 2026
- IEEE International Conference on Image Processing (ICIP) Workshops, 2024, 2025

**Journal Reviewer**

- IEEE Transactions on Circuits and Systems for Video Technology (TCSVT)
- IEEE Transactions on Image Processing (TIP)
- IEEE Signal Processing Letters (SPL)


# 📚 Teaching

**Teaching Assistant, KAIST**

- EE.93200 Ph.D. Seminar - EE Colloquium (Fall 2026)
- EE.30005 Introduction to Electronics Design Lab (Fall 2023, Spring 2024, Spring 2026)
- EE.20002 Signals and Systems (Fall 2025)
- EE.40074 Introduction to Multimedia (Spring 2025)
- EE.89907 Special Topics in Signal Processing: Multimedia Processing and Learning (Fall 2024)

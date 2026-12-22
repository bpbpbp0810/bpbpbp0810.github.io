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

Hi! I'm Beomchan Park, a Ph.D. student at [KAIST](https://www.kaist.ac.kr/en/), advised by [Prof. Yong Man Ro](https://www.ivllab.kaist.ac.kr/people/professor) at the [Integrated Vision and Language (IVL) Lab](https://www.ivllab.kaist.ac.kr/). I received my B.S. in Electrical Engineering from Korea University.

I'm broadly interested in computer vision and multimodal AI, with a particular focus on **3D/4D visual understanding** and **robust training** in MLLMs/LVLMs. My research aims to develop AI models that can understand the 3D world and perform reliably in real-world environments.

<a href="https://scholar.google.com/citations?user=8r2twQYAAAAJ&hl=en"><img src="https://img.shields.io/endpoint?url={{ url | url_encode }}&logo=Google%20Scholar&labelColor=f6f6f6&color=9cf&style=flat&label=citations" alt="Google Scholar Citations"></a>

<!-- Lorem ipsum dolor sit amet, consectetur adipiscing elit. Vivamus ornare aliquet ipsum, ac tempus justo dapibus sit amet. Suspendisse condimentum, libero vel tempus mattis, risus risus vulputate libero, elementum fermentum mi neque vel nisl. Maecenas facilisis maximus dignissim. Curabitur mattis vulputate dui, tincidunt varius libero luctus eu. Mauris mauris nulla, scelerisque eget massa id, tincidunt congue felis. Sed convallis tempor ipsum rhoncus viverra. Pellentesque nulla orci, accumsan volutpat fringilla vitae, maximus sit amet tortor. Aliquam ultricies odio ut volutpat scelerisque. Donec nisl nisl, porttitor vitae pharetra quis, fringilla sed mi. Fusce pretium dolor ut aliquam consequat. Cras volutpat, tellus accumsan mattis molestie, nisl lacus tempus massa, nec malesuada tortor leo vel quam. Aliquam vel ex consectetur, vehicula leo nec, efficitur eros. Donec convallis non urna quis feugiat.

My research interest includes neural machine translation and computer vision. I have published more than 100 papers at the top international AI conferences with total <a href='https://scholar.google.com/citations?user=DhtAFkwAAAAJ'>google scholar citations <strong><span id='total_cit'>260000+</span></strong></a> (You can also use google scholar badge <a href='https://scholar.google.com/citations?user=DhtAFkwAAAAJ'><img src="https://img.shields.io/endpoint?url={{ url | url_encode }}&logo=Google%20Scholar&labelColor=f6f6f6&color=9cf&style=flat&label=citations"></a>). -->


<!-- # 🔥 News
- *2022.02*: &nbsp;🎉🎉 Lorem ipsum dolor sit amet, consectetur adipiscing elit. Vivamus ornare aliquet ipsum, ac tempus justo dapibus sit amet. 
- *2022.02*: &nbsp;🎉🎉 Lorem ipsum dolor sit amet, consectetur adipiscing elit. Vivamus ornare aliquet ipsum, ac tempus justo dapibus sit amet.  -->

# 📝 Publications 

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">CVPR 2016</div><img src='images/500x300.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">
# 📝 Publications

## 2026

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">arXiv 2026</div><img src='https://arxiv.org/html/2611.37281v1/pipeline.png' alt="TARS" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[TARS: Extending Reinforcement Learning Gains to the Long Tail under Limited Data for Domain-Specific Visual Recognition](https://arxiv.org/abs/2611.37281)

**Beomchan Park**<sup>*</sup>, Seongho Kim<sup>*</sup>, Yong Man Ro

*arXiv preprint, 2026.*

[**Paper**](https://arxiv.org/abs/2611.37281)

- Tailness-aware advantage rescaling for improving long-tail visual recognition through reinforcement learning under limited and imbalanced training data.

</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">ICASSP 2026</div><img src='https://arxiv.org/html/2604.24036v2/method_crop.png' alt="Robust Grounding" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[Robust Grounding with MLLMs Against Occlusion and Small Objects via Language-Guided Semantic Cues](https://arxiv.org/abs/2604.24036)

**Beomchan Park**<sup>*</sup>, Seongho Kim<sup>*</sup>, Hyunjun Kim, Sungjune Park, Yong Man Ro

*2026 IEEE International Conference on Acoustics, Speech and Signal Processing (ICASSP).*

[**Paper**](https://arxiv.org/abs/2604.24036)

- Enhancing the grounding robustness of MLLMs for occluded and small objects through language-guided semantic cues.

</div>
</div>

## 2025

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">arXiv 2025</div><img src='https://arxiv.org/html/2505.23193v1/fig2.png' alt="LANGO" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[Language-guided Learning for Object Detection Tackling Multiple Variations in Aerial Images](https://arxiv.org/abs/2505.23193)

Sungjune Park, Hyunjun Kim, **Beomchan Park**, Yong Man Ro

*arXiv preprint, 2025.*

[**Paper**](https://arxiv.org/abs/2505.23193)

- Language-guided semantic reasoning and relation learning for robust aerial object detection under diverse scene and instance variations.

</div>
</div>

## 2024

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">NeurIPS 2024</div><img src='https://arxiv.org/html/2405.15574v4/Figure3.png' alt="Meteor" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[Meteor: Mamba-based Traversal of Rationale for Large Language and Vision Models](https://arxiv.org/abs/2405.15574)

Byung-Kwan Lee, Chae Won Kim, **Beomchan Park**, Yong Man Ro

*2024 Conference on Neural Information Processing Systems (NeurIPS).*

[**Paper**](https://arxiv.org/abs/2405.15574) | [**Code**](https://github.com/ByungKwanLee/Meteor)

- Incorporating multifaceted rationales through Mamba to improve the reasoning capabilities of vision-language models efficiently.

</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">EMNLP 2024</div><img src='https://arxiv.org/html/2406.12246v3/Figure1.png' alt="TroL" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[TroL: Traversal of Layers for Large Language and Vision Models](https://aclanthology.org/2024.emnlp-main.633/)

Byung-Kwan Lee, Sangyun Chung, Chae Won Kim, **Beomchan Park**, Yong Man Ro

*2024 Conference on Empirical Methods in Natural Language Processing (EMNLP).*

[**Paper**](https://aclanthology.org/2024.emnlp-main.633/) | [**Code**](https://github.com/ByungKwanLee/TroL)

- Improving vision-language modeling capabilities through token-wise layer reuse without substantially increasing model size.

</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">ECCV 2024</div><img src='https://arxiv.org/html/2403.07508v3/figure_moai_arch.png' alt="MoAI" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[MoAI: Mixture of All Intelligence for Large Language and Vision Models](https://arxiv.org/abs/2403.07508)

Byung-Kwan Lee, **Beomchan Park**, Chae Won Kim, Yong Man Ro

*2024 European Conference on Computer Vision (ECCV).*

[**Paper**](https://arxiv.org/abs/2403.07508) | [**Code**](https://github.com/ByungKwanLee/MoAI)

- Integrating complementary visual knowledge from specialized computer vision models to enhance real-world scene understanding.

</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">ACL Findings 2024</div><img src='https://arxiv.org/html/2402.11248v4/figure_two_steps.png' alt="CoLLaVO" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[CoLLaVO: Crayon Large Language and Vision mOdel](https://aclanthology.org/2024.findings-acl.66/)

Byung-Kwan Lee, **Beomchan Park**, Chae Won Kim, Yong Man Ro

*2024 Findings of the Association for Computational Linguistics (ACL Findings).*

[**Paper**](https://aclanthology.org/2024.findings-acl.66/) | [**Code**](https://github.com/ByungKwanLee/CoLLaVO)

- Improving object-level visual understanding and zero-shot vision-language performance through Crayon Prompts and Dual QLoRA.

</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">arXiv 2024</div><img src='https://arxiv.org/html/2409.14713v1/figure3a.png' alt="Phantom" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[Phantom of Latent for Large Language and Vision Models](https://arxiv.org/abs/2409.14713)

Byung-Kwan Lee, Sangyun Chung, Chae Won Kim, **Beomchan Park**, Yong Man Ro

*arXiv preprint, 2024.*

[**Paper**](https://arxiv.org/abs/2409.14713) | [**Code**](https://github.com/ByungKwanLee/Phantom)

- Enhancing vision-language learning through temporary expansion of latent hidden dimensions for efficient multimodal models.

</div>
</div>

<small>* Equal contribution.</small>

<!-- [Deep Residual Learning for Image Recognition](https://openaccess.thecvf.com/content_cvpr_2016/papers/He_Deep_Residual_Learning_CVPR_2016_paper.pdf)

**Kaiming He**, Xiangyu Zhang, Shaoqing Ren, Jian Sun

[**Project**](https://scholar.google.com/citations?view_op=view_citation&hl=zh-CN&user=DhtAFkwAAAAJ&citation_for_view=DhtAFkwAAAAJ:ALROH1vI_8AC) <strong><span class='show_paper_citations' data='DhtAFkwAAAAJ:ALROH1vI_8AC'></span></strong>
- Lorem ipsum dolor sit amet, consectetur adipiscing elit. Vivamus ornare aliquet ipsum, ac tempus justo dapibus sit amet.  -->
</div>
</div>

- [Lorem ipsum dolor sit amet, consectetur adipiscing elit. Vivamus ornare aliquet ipsum, ac tempus justo dapibus sit amet](https://github.com), A, B, C, **CVPR 2020**

# 🎖 Honors and Awards
- *2021.10* Lorem ipsum dolor sit amet, consectetur adipiscing elit. Vivamus ornare aliquet ipsum, ac tempus justo dapibus sit amet. 
- *2021.09* Lorem ipsum dolor sit amet, consectetur adipiscing elit. Vivamus ornare aliquet ipsum, ac tempus justo dapibus sit amet. 

# 📖 Educations
- *2019.06 - 2022.04 (now)*, Lorem ipsum dolor sit amet, consectetur adipiscing elit. Vivamus ornare aliquet ipsum, ac tempus justo dapibus sit amet. 
- *2015.09 - 2019.06*, Lorem ipsum dolor sit amet, consectetur adipiscing elit. Vivamus ornare aliquet ipsum, ac tempus justo dapibus sit amet. 

<!-- # 💬 Invited Talks
- *2021.06*, Lorem ipsum dolor sit amet, consectetur adipiscing elit. Vivamus ornare aliquet ipsum, ac tempus justo dapibus sit amet. 
- *2021.03*, Lorem ipsum dolor sit amet, consectetur adipiscing elit. Vivamus ornare aliquet ipsum, ac tempus justo dapibus sit amet.  \| [\[video\]](https://github.com/) -->

<!-- # 💻 Internships
- *2019.05 - 2020.02*, [Lorem](https://github.com/), China. -->

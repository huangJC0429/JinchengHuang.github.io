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

Hi~ I am Jincheng Huang (黄金诚). I am currently a Research Scientist at the School of Computing and Information Systems, Singapore Management University (SMU), working with Prof. [Shengfeng He](https://shengfenghe.github.io/index). I received my Ph.D. degree in Computer Science and Technology from the University of Electronic Science and Technology of China (UESTC), under the supervision of Prof. [Xiaofeng Zhu](https://scholar.google.com/citations?user=-bk1CrcAAAAJ&hl=zh-CN). During my Ph.D. study, I was also a visiting Ph.D. student at the Singapore University of Technology and Design (SUTD), advised by Prof. [Lei Feng](https://scholar.google.com/citations?user=KomQOFkAAAAJ&hl=zh-CN&oi=ao). Before that, I received my Master's degree from Southwest Petroleum University in 2023, supervised by Prof. [Ping Li](https://scholar.google.com/citations?user=TwSm5CUAAAAJ&hl=zh-CN), and worked as a research intern at Microsoft Research Asia (MSRA), supervised by Dr. [Lun Du](https://scholar.google.com/citations?user=3XUANDAAAAAJ&hl=zh-CN). I am deeply grateful to all the mentors and collaborators who have supported and inspired me throughout my academic journey.

My current research interests include AI-generated image and video detection, with a particular focus on improving the generalization and robustness of detection models, as well as trustworthy graph representation learning. ***I am always open to research discussions and potential collaborations***.  If you are interested in our research topics or just want to have a chat, please feel free to contact me via Email or [<a href="{{ '/images/wechat.jpg' | relative_url }}" target="_blank">Wechat</a>]

**My close collaborators**: [Liang Peng](https://scholar.google.com/citations?user=GuKZfakAAAAJ&hl=en), [Jie Xu](https://submissionsin.github.io/JIEXU.github.io/), [Yujie Mo](https://yujiemo.github.io/), [Mengmeng Zhan](), [Lu Zeng](), [Zongqian Wu](https://zongqianwu.github.io/), [Yonghua Zhu](https://scholar.google.com/citations?user=CVP8vGEAAAAJ&hl=en&oi=ao), [Rongyao Hu](https://yjsjy.uestc.edu.cn/gmis/jcsjgl/dsfc/dsgrjj/21524?yxsh=09), [Jiangzhang Gan](https://scholar.google.com/citations?user=FMVDBN0AAAAJ&hl=en&oi=ao), [Acong Zhang](), [Honghao Wang]().

<!--
I am currently working on trustworthy graph learning, with a focus on calibration. In the future, I plan to explore trustworthy outputs of LLMs and MLLMs. ***I am also looking for collaborators***. If you're interested, feel free to contact me via email.
-->

# 🤗 News
- *2026.12*: &nbsp;🎉🎉🎉 One paper is accepted by ICLR 2027！
- *2026.11*: &nbsp;🎉🎉🎉 One paper is accepted by AAAI 2027！
- *2026.09*: &nbsp;🎉🎉🎉 One paper is accepted by NeurIPS 2026！
- *2026.05*；&nbsp;🎉🎉🎉 Awarded the ICML 2026 Silver Reviewer Award！
- *2026.01*: &nbsp;🎉🎉🎉 One paper is accepted by ICLR 2026！
- *2026.01*: &nbsp; Invited to serve as an Area Chair for IJCNN 2026.
- *2025.05*: &nbsp;🎉🎉🎉 One paper is accepted by ICML 2025！
- *2024.12*: &nbsp; Invited to serve as an Area Chair for IJCNN 2025.
- *2024.11*：&nbsp;🎉🎉🎉 Honored to receive the Tencent Scholarship！


# 📖 Selected Publications

\# indicates corresponding author, \* indicates equal contribution

Does AI-Generated Video Detection Really Need Temporal Modeling? **ICLR 2027** [[Paper]]() [[Code]]()

**Jincheng Huang**, Wei Shang, Dongliang Zhu, Zhiyuan Li, Shengfeng He

Understanding and Mitigating Under-Confidence in GNNs from the Final Layer. **NeurIPS 2026** [[Paper]]() [[Code]]()

**Jincheng Huang**, Jie Xu, Xiaoshuang Shi, Ping Hu, Lei Feng, Xiaofeng Zhu
	
Revisiting Confidence Calibration for Misclassification Detection in VLMs.  **ICLR 2026.** [[Paper]](https://openreview.net/forum?id=d8WMoi571f) [[Code]]()

**Jincheng Huang**, Jie Xu, Xiaoshuang Shi, Ping Hu, Lei Feng, Xiaofeng Zhu

Enhancing the Influence of Labels on Unlabeled Nodes in Graph Convolutional Networks. **ICML 2025.** [[Paper]](https://arxiv.org/pdf/2411.02279) [[Code]](https://github.com/huangJC0429/label-utilize-GCN)

**Jincheng Huang**, Yujie Mo, Xiaoshuang Shi, Lei Feng, Xiaofeng Zhu

Adaptive node-level weighted learning for directed graph neural networks. **Neural Networks 2025.** [[Paper]](https://www.sciencedirect.com/science/article/abs/pii/S0893608025002722) [[Code]]()

**Jincheng Huang**, Xiaofeng Zhu

On Which Nodes Does GCN Fail? Enhancing GCN From the Node Perspective. **ICML 2024.** [[Paper]](https://openreview.net/pdf?id=dcwUGaK9sQ) [[Code]](https://github.com/huangJC0429/DaGCN)

**Jincheng Huang**, Jialie Shen, Xiaoshuang Shi, Xiaofeng Zhu

Exploring the Role of Node Diversity in Directed Graph Representation Learning. **IJCAI 2024.** [[Paper]](https://www.ijcai.org/proceedings/2024/0229.pdf) [[Code]](https://github.com/huangJC0429/NDDGNN)

**Jincheng Huang**, Yujie Mo, Ping Hu, Xiaoshuang Shi, Shangbo Yuan, Zeyu Zhang, Xiaofeng Zhu

Robust Mid-Pass Filtering Graph Convolutional Networks. **TheWebConf(WWW) 2023.** [[Paper]](https://dl.acm.org/doi/abs/10.1145/3543507.3583335) [[Code]](https://github.com/huangJC0429/Mid-GCN)

**Jincheng Huang**, Lun Du, Xu Chen, Qiang Fu, Shi Han, Dongmei Zhang

Revisiting the role of heterophily in graph representation learning: An edge classification perspective. **ACM TKDD 2023.** [[Paper]](https://dl.acm.org/doi/abs/10.1145/3603378) [[Code]]()

**Jincheng Huang**, Ping Li, Rui Huang, Na Chen, Acong Zhang

Semantic consistency for graph representation learning. **IJCNN 2022.** [[Paper]]([https://dl.acm.org/doi/abs/10.1145/3603378](https://ieeexplore.ieee.org/abstract/document/9892167/)) [[Code]]()

**Jincheng Huang**, Ping Li, Kai Zhang

Generalized Graph Structure Learning. **AAAI 2027.**

Jiayang Su, Mengmeng Zhan, Tao Tong, Jiangzhang Gan, **Jincheng Huang**\#

Building Shortcuts between Distant Nodes with Biaffine Mapping for Graph Convolutional Networks. **ACM TKDD 2023.** [[Paper]](https://dl.acm.org/doi/abs/10.1145/3650113) [[Code]]()

Acong Zhang, **Jincheng Huang**\*, Ping Li, Kai Zhang



# 🏆 Honors and Awards

- *2022.04* National Scholarship.
- *2023.01* Outstanding Graduate Student.
- *2023.05* Outstanding Master's Thesis.
- *2024.07* China Scholarship Council.
- *2024.09* First-class Scholarship.
- *2024.11* Tencent Scholarship.
- *2026.04* “Academic Newcomer” Graduate Student Honor Award.
- *2026.05* ICML Silver Reviewer Award.
- *2026.10* NeurIPS 2026 Financial Assistance Award.

# ✨ Internship

- Microsoft Research Asia (MSRA) 2022.5~2022.12, supervised by [Lun Du](https://scholar.google.com/citations?user=3XUANDAAAAAJ&hl=zh-CN). Focus on Adversarial Robustness of Graph Neural Networks.

# 🏫 Educations

- *2023.09 - 2026.06*, University of Electronic Science and Technology of China, Chengdu, China, Ph.D. student of Computer Science and Technology.
- *2020.09 - 2023.06*, Southwest Petroleum University, Chengdu, China, Master of Computer Technology, Master of Computer Science and Technology. 
- *2016.09 - 2020.06*, Suzhou University of Technology, Suzhou, China, Bachelor of Computer Science and Technology (Internet of Things Engineering). 

# 💬 Services

- Area Chair: IJCNN 2025-2026, ICLR 2027.
- Program Committee Member for ICML 2024-2026, ICLR 2024-2026, NeurIPS 2024-2026, AAAI 2024-2027, ACM MM 2025-2026, AISTATS 2025-2026 etc. 
- Reviewer for TNNLS, TKDE, TIP, TMLR, IPM, NeuralComputing, etc.

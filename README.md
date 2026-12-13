---
title: 范涛（dylanfan）
permalink: /
---

## 关于我

- 微众银行人工智能资深研究员，香港科技大学人工智能博士，师从[杨强教授](https://scholar.google.com/citations?user=1LxWZLQAAAAJ)。早期在腾讯、百度从事风控与金融大数据算法；加入微众银行后从事联邦学习的产品研发与开源，并通过 FATE-LLM 把联邦学习延伸到大模型。目前聚焦大小模型协同，包括大模型与小模型之间的知识迁移与压缩、多模型路由，以及金融场景的智能体应用。
- FATE 及其开源社区的联合创始人。曾领导微众银行联邦学习产品研发团队，主导全球首个工业级联邦学习框架 [FATE](https://github.com/FederatedAI/FATE) 的研发和开源。FATE 让多家机构在原始数据不出本地的前提下联合建模，2019 年捐赠 Linux 基金会。据北京金融科技产业联盟[《FATE 隐私计算开源框架金融行业技术应用报告》](https://www.bfia.org.cn/sites/home/MsgView.jsp?msgId=28297)调研，银行业基于开源项目研发的隐私计算平台中，75% 基于 FATE。
- 围绕大模型与联邦学习，在 ACL、EMNLP、COLING、ECAI、ACM CCS、IEEE TKDE、IEEE TIFS、ACM TIST、IEEE Intelligent Systems、JMLR 等会议和期刊上发表学术论文近 30 篇，总被引 2400+。授权国内和国际专利 100+ 项，参与制定多项联邦学习和金融风控大模型相关的国内国际标准。

## 近期动态

- 2026.11 · 开源 [ChatDify](https://github.com/OpenAgentis/chatdify)，从自然语言自动生成可运行 Dify 工作流的多智能体系统，[论文](https://arxiv.org/abs/2611.01563)同步发布于 arXiv
- 2026.10 · [FedPSA](https://doi.org/10.1109/TIFS.2026.3744523) 发表于 IEEE TIFS：通过投毒敏感的提示层，对联邦大模型实施自适应后门攻击
- 2026.07 · 两篇论文发表于 ACL 2026：[FedProxy](https://aclanthology.org/2026.acl-long.794/) 用从大模型压缩出的代理小模型进行联邦微调，再免训练融合回大模型；[InferenceDynamics](https://aclanthology.org/2026.acl-long.383/) 基于模型的能力与知识画像，为每个查询选择合适的大模型
- 2025.11 · 两篇论文发表于 EMNLP 2025：[PPC-GPT](https://aclanthology.org/2025.emnlp-main.747/) 借助大模型生成的合成数据与推理过程，通过剪枝把大模型压缩成任务专用小模型；[FedCoT](https://aclanthology.org/2025.findings-emnlp.454/) 通过思维链蒸馏，把大模型的推理能力迁移给小模型
- 2025.09 · 受聘为深圳大学微众银行金融科技学院业界导师
- 2025.07 · 参与制定的国际标准 [IEEE 3410-2025](https://standards.ieee.org/ieee/3410/11382/)《IEEE Guide for Large-Scale Financial Risk Management Models》发布

## 关注方向

- 大小模型协同：大模型与小模型之间的知识迁移与压缩，以及多模型路由
- 金融智能体：面向金融场景的智能体技术与应用
- 联邦学习：开源生态建设与商业化落地

## 工作经历

- **微众银行**，人工智能资深研究员，2018 – 至今
- **百度**，高级算法工程师，2015 – 2018
- **腾讯**，风控算法工程师，2013 – 2015

## 代表性论文

### 大模型

- **Fan T**, Ma G, Song Y, et al. [FedProxy: Federated Fine-Tuning of LLMs via Proxy SLMs and Heterogeneity-Aware Fusion](https://aclanthology.org/2026.acl-long.794/). *ACL*, 2026.
- Shi H, Zheng T, Wang W, Xu B, Li C, Chan C, **Fan T**, Song Y. [InferenceDynamics: Adaptive LLM Routing through Structured Capability and Knowledge Profiling](https://aclanthology.org/2026.acl-long.383/). *ACL*, 2026.
- Wang C, Ye D, **Fan T**, Zhang Y. [FedPSA: Adaptive Backdoor Attacks on Federated Large Language Models via Poisoning Sensitive Prompt Layers](https://doi.org/10.1109/TIFS.2026.3744523). *IEEE TIFS*, 2026.
- **Fan T**, Ma G, Song Y, et al. [PPC-GPT: Federated Task-Specific Compression of Large Language Models via Pruning and Chain-of-Thought Distillation](https://aclanthology.org/2025.emnlp-main.747/). *EMNLP*, 2025.
- **Fan T**, Chen W, Kang Y, et al. [FedCoT: Federated Chain-of-Thought Distillation for Large Language Models](https://aclanthology.org/2025.findings-emnlp.454/). *EMNLP Findings*, 2025.
- **Fan T**, Ma G, Kang Y, et al. [FedMKT: Federated Mutual Knowledge Transfer for Large and Small Language Models](https://aclanthology.org/2025.coling-main.17/). *COLING*, 2025.
- **Fan T**, Gu H, Cao X, et al. [Ten Challenging Problems in Federated Foundation Models](https://doi.org/10.1109/TKDE.2025.3555328). *IEEE TKDE*, 2025.
- Kang Y, **Fan T**, Gu H, et al. [Grounding Foundation Models through Federated Transfer Learning: A General Framework](https://doi.org/10.1145/3742788). *ACM TIST*, 2025.
- Chen G, Qin Z, Yang M, Zhou Y, **Fan T**, et al. [Unveiling the Vulnerability of Private Fine-Tuning in Split-Based Frameworks for Large Language Models: A Bidirectionally Enhanced Attack](https://doi.org/10.1145/3658644.3690295). *ACM CCS*, 2024.
- **Fan T**, Kang Y, Ma G, et al. [FATE-LLM: A Industrial Grade Federated Learning Framework for Large Language Models](https://arxiv.org/abs/2310.10049). *IJCAI Symposium on LLMs (LLM@IJCAI'23)*, 2023.

### 联邦学习

- **Fan T**, Chen W, Ma G, et al. [SecureBoost+: Large Scale and High-Performance Vertical Federated Gradient Boosting Decision Tree](https://doi.org/10.1007/978-981-97-2259-4_18). *PAKDD*, 2024.
- Liu Y, **Fan T**, Chen T, et al. [FATE: An Industrial Grade Platform for Collaborative Learning with Data Protection](https://jmlr.org/papers/v22/20-815.html). *JMLR*, 2021.
- Cheng K, **Fan T**, Jin Y, et al. [SecureBoost: A Lossless Federated Learning Framework](https://doi.org/10.1109/MIS.2021.3082561). *IEEE Intelligent Systems*, 2021.

完整论文列表见 [Google Scholar](https://scholar.google.com/citations?user=Yinu9owAAAAJ&hl=zh-CN)。

## 参与标准

- [IEEE 3410-2025《IEEE Guide for Large-Scale Financial Risk Management Models》](https://standards.ieee.org/ieee/3410/11382/)，国际标准，微众银行代表
- [YD/T 4961.1-2024《隐私计算 跨平台互联互通 第1部分：总体框架》](https://std.samr.gov.cn/hb/search/stdHBDetailed?id=2001448F0DDB32F5E06397BE0A0AAD9C)，行业标准，主要起草人
- [T/BFIA 031-2024《金融业隐私计算互联互通平台技术规范》](https://www.ndls.org.cn/standard/detail/39d0fe7af6e8b2e154c9cb3a2ceab878)，团体标准，主要起草人

## 开源项目

- <a href="https://github.com/FederatedAI/FATE"><img class="logo" src="/assets/img/fate-logo.png" alt="FATE"></a> <a href="https://github.com/FederatedAI/FATE/stargazers"><img src="https://img.shields.io/github/stars/FederatedAI/FATE?style=social" alt="GitHub stars"></a>：全球首个工业级联邦学习开源框架，Linux 基金会项目。工行、农行、中行、银联和三大运营商等 30+ 机构共建，1300+ 企业、500+ 高校参与。已在工行、建行、银联、广发银行等机构落地，覆盖银行、保险、证券的联合风控与联合营销，包括企业信用评估、反洗钱、反欺诈、交叉营销等场景
- <a href="https://github.com/FederatedAI/FATE-LLM"><strong>FATE-LLM</strong></a> <a href="https://github.com/FederatedAI/FATE-LLM/stargazers"><img src="https://img.shields.io/github/stars/FederatedAI/FATE-LLM?style=social" alt="GitHub stars"></a> <a href="https://arxiv.org/abs/2310.10049"><img src="https://img.shields.io/badge/arXiv-2310.10049-b31b1b.svg" alt="arXiv"></a>：基于 FATE 的联邦大模型框架，支持大模型与小模型的参数高效联邦微调、知识迁移与压缩，并保护数据隐私与模型知识产权；FedMKT、FedCoT 等论文的代码均在其中开源
- <a href="https://github.com/OpenAgentis/chatdify"><img class="logo" src="/assets/img/chatdify-logo.png" alt="ChatDify"></a> <a href="https://github.com/OpenAgentis/chatdify/stargazers"><img src="https://img.shields.io/github/stars/OpenAgentis/chatdify?style=social" alt="GitHub stars"></a> <a href="https://arxiv.org/abs/2611.01563"><img src="https://img.shields.io/badge/arXiv-2611.01563-b31b1b.svg" alt="arXiv"></a>：从自然语言自动生成可运行 Dify 工作流的多智能体系统

## 公开分享

<figure class="talk-photo"><img src="/assets/img/aicon-2021.jpg" alt="范涛在 AICon 北京 2021 演讲"><figcaption>AICon 北京 2021</figcaption></figure>

- 2024.09 · [CCF 秀湖会议「大小模型协同的边缘智能」](https://bls.ccf.org.cn/posts/calendar/19.html)：FATE-LLM：联邦大模型助力大模型落地
- 2023.05 · [DataFun 用户隐私与数据安全峰会](https://www.sohu.com/a/677177727_121124371)：FATE-LLM：开源助力联邦大模型建设
- 2022.04 · [A2M 人工智能与机器学习创新峰会](https://a2m.msup.com.cn/course/16142?aid=2699)：FATE：联邦学习技术落地与应用
- 2021.11 · [AICon 北京 2021](https://aicon.infoq.cn/2021/beijing/presentation/3710)：联邦学习在金融领域的落地和应用
- 2020.07 · [DataFunCon 2020](https://mp.weixin.qq.com/s/T9HIrsel7-pnOtyAWBSUzA)：FATE：联邦学习技术落地与应用实践
- 2020.04 · [雷锋网《金融联邦学习公开课》](https://www.leiphone.com/openCourse/view/s/5e996717d75c2)：FATE：联邦学习技术落地与应用实践
- 2019.10 · [CCF TF 第 23 期「AI 联邦学习的最新应用落地」](https://www.ccf.org.cn/Activities/Training/TF/Speakers/TF23/tyjz/2019-10-22/669523.shtml)：FATE：新一代联邦学习技术及应用实战
- 2019.09 · [LF AI Day 上海站](https://events19.linuxfoundation.cn/events/lf-ai-day-shanghai-2019/program/agenda/)：FATE：新一代联邦学习技术及应用实践

## 荣誉奖项

- [中国人工智能学会 2020 年度优秀科技成果奖](https://www.caai.cn/site/content/880.html)
- [中国信通院 2022 年度「OSCAR 尖峰开源项目及开源社区」](https://www.qbitai.com/2022/09/37906.html)（FATE）
- [中国科协、中国计算机学会等「2023 开源创新榜」优秀开源社区](https://cccst.org.cn/zxyw/tzgg/art/2023/art_748b3428e4184ccc825ea6de1a2d273f.html)（FATE）

<div class="certs">
  <a href="/assets/img/honors/caai.jpg"><img src="/assets/img/honors/caai-s.jpg" alt="中国人工智能学会 2020 年度优秀科技成果奖证书"></a>
  <a href="/assets/img/honors/oscar.jpg"><img src="/assets/img/honors/oscar-s.jpg" alt="中国信通院 OSCAR 尖峰开源项目及开源社区奖牌"></a>
  <a href="/assets/img/honors/ieee.jpg"><img src="/assets/img/honors/ieee-s.jpg" alt="IEEE 3410-2025 标准贡献证书"></a>
</div>

## 社会兼职

- [深圳大学微众银行金融科技学院 金融科技本科专业业界导师](https://swift.szu.edu.cn/szdw/yjzj.htm)，2025 – 至今

<div class="certs">
  <a href="/assets/img/honors/szu.jpg"><img src="/assets/img/honors/szu-s.jpg" alt="深圳大学微众银行金融科技学院业界导师聘书"></a>
</div>

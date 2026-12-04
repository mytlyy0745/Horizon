---
layout: default
title: "Horizon Summary: 2026-12-04 (ZH)"
date: 2026-12-04
lang: zh
---

> 从 48 条内容中筛选出 17 条重要资讯。

---

**科技新闻**
1. [Google 详述 Chrome 弃用 ECDSA P-256 密钥的安全更新与时间表](#item-tech-news-1) ⭐️ 8.0/10
2. [开源与闭源大模型之间的性能差距分析](#item-tech-news-2) ⭐️ 8.0/10
3. [Qwen4-35B-A3B 模型发布](#item-tech-news-3) ⭐️ 8.0/10
4. [Tailscale v1.106 引入后量子密钥交换功能](#item-tech-news-4) ⭐️ 8.0/10
5. [Prelude 9B 是一个基于 Apache 2.0 许可证发布的欧洲开源大模型](#item-tech-news-5) ⭐️ 8.0/10
6. [MiniMax 发布开源多模态混合专家模型 MiniMax-M4](#item-tech-news-6) ⭐️ 8.0/10
7. [Amazon 推出 Trainium3SR 及开源大模型 Ergo 并推进芯片外部销售](#item-tech-news-7) ⭐️ 8.0/10
8. [MiniMax 发布 M4 模型：总参数 2.74 万亿](#item-tech-news-8) ⭐️ 8.0/10
9. [千问团队开源多模态模型 Qwen4-35B-A3B](#item-tech-news-9) ⭐️ 8.0/10
10. [Google Chrome 将于 2027 年停止信任 ECDSA P-256 证书](#item-tech-news-10) ⭐️ 8.0/10
11. [前大厂工程师使用 AI 代理独立开发物理引擎的实践反思](#item-tech-news-11) ⭐️ 7.0/10
12. [在单张 RTX 4090 上运行未修改的 DeepSeek-v4.1-Flash](#item-tech-news-12) ⭐️ 7.0/10
13. [Superlogical 向所有人开放 Rex](#item-tech-news-13) ⭐️ 7.0/10
14. [生成式 AI 时代的技术决策与知识负债](#item-tech-news-14) ⭐️ 7.0/10
15. [以太坊社区探讨应对量子计算紧急情况的硬分叉方案](#item-tech-news-15) ⭐️ 7.0/10
16. [Anthropic 推出 Terraform provider 公测版](#item-tech-news-16) ⭐️ 7.0/10

**科技博客**
1. [Qwen4-35B-A3B vLLM Day-0 Optimization](#item-tech-blog-1) ⭐️ 9.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [Google 详述 Chrome 弃用 ECDSA P-256 密钥的安全更新与时间表](https://blog.google/security/keeping-https-connections-safe-in-chrome/) ⭐️ 8.0/10

谷歌详细介绍了 Chrome 浏览器在证书颁发机构（CA）密钥和密码学标准过渡方面的安全更新及时间表。根据社区讨论中引用的计划，Chrome 计划自 2027 年 3 月 15 日起停止信任使用 ECDSA P-256（secp256r1）的 CA 密钥。这一变动标志着浏览器在面对密码学标准演进和后量子过渡时正在逐步收紧安全策略。

hackernews · arwt · 12月4日 05:16 · [社区讨论](https://news.ycombinator.com/item?id=50756729)

**「背景」** Google Chrome 通过可信证书颁发机构（CA）的根密钥和中间密钥来验证网站的身份与 HTTPS 连接的安全性，从而确保用户访问的是真实的目标网站。此前，浏览器生态广泛依赖 ECDSA P-256（secp256r1）等椭圆曲线密码学标准来进行数字签名和证书链验证。

**「社区讨论」** 评论者们围绕 ECDSA P-256 密钥被弃用的原因展开了讨论，部分用户将其与密码学界的最新动向及后量子过渡（如混合密钥交换机制的选择）联系起来，并对不同椭圆曲线的安全边界及实际网络限制进行了探讨。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://blog.google/security/keeping-https-connections-safe-in-chrome/">Keeping HTTPS Connections Safe in Chrome</a></li>
<li><a href="https://vc.ru/id744127/3297671-chrome-perestanet-doverjat-nekotorym-https-sertifikatam">Chrome перестанет доверять части HTTPS -сертификатов</a></li>

</ul>
</details>

**标签**: `#cybersecurity`, `#chrome`, `#cryptography`, `#https`, `#browser`

---

<a id="item-tech-news-2"></a>
### [开源与闭源大模型之间的性能差距分析](https://sebastianraschka.com/blog/2026/how-far-behind-are-open-weight-models.html) ⭐️ 8.0/10

Sebastian Raschka 发布了一项关于开源权重模型与闭源人工智能模型之间性能差距与动态的分析。该文章探讨了当前不同类型模型在能力上的实际落后程度，引发了社区对模型评估指标及行业追赶速度的讨论。由于未提供文章正文的具体细节，具体的数据对比和结论以原链接为准。

hackernews · ModelForge · 12月3日 16:22 · [社区讨论](https://news.ycombinator.com/item?id=50748168)

**「背景介绍」** 大语言模型领域长期存在开源权重（Open-weight）与闭源（Closed-source）模型的技术路线之争，双方在训练资源、信息透明度以及商业部署上存在显著差异。

**「社区讨论」** 评论者指出，开源模型在资源和信息不对称的情况下仍然紧跟闭源模型的发展，且闭源实验室也常从开源创新（如 DeepSeek R1 提出的 GRPO）中受益。但也有观点认为基准测试存在局限性，且西方顶尖实验室近期表现出超指数级的性能增长。

**标签**: `#artificial intelligence`, `#machine learning`, `#open source`, `#large language models`

---

<a id="item-tech-news-3"></a>
### [Qwen4-35B-A3B 模型发布](https://huggingface.co/Qwen/Qwen4-35B-A3B) ⭐️ 8.0/10

Qwen 团队发布了 Qwen4-35B-A3B 人工智能模型，相关基准测试数据已在 Artificial Analysis 上线。该模型在 Artificial Analysis 智能指数 v5.0.2 上获得了 25 分的评分。其性能表现引发了社区对其推理速度、编码能力以及多模态处理潜力的关注。

hackernews · Philpax · 12月4日 02:12 · [社区讨论](https://news.ycombinator.com/item?id=50755448)

**「背景」** Qwen 系列是由阿里云等开发者推动并广泛应用于开源及本地部署领域的系列大型语言模型。前代模型（如 Qwen3.8-27B）由于其性能和体量，曾在开源微调和本地化部署社区中获得广泛采用。

**「影响」** 对于在本地硬件上运行开源模型的开发者而言，Qwen4-35B-A3B 提供了一个新的中等体量模型选择。但部分用户在实际运行中遇到了推理速度较慢或复杂任务提示词遵循能力不足的问题。

**「社区讨论」** 社区用户测试表明，该模型在图像转 HTML 等任务中表现出较好的本地运行潜力，但其推理速度在部分本地运行框架（如 llama.cpp）中不及前代模型。另有用户指出，其量化版本的精度损失在可接受范围内，但复杂任务的提示词遵循能力仍逊于某些日常主力模型。

**标签**: `#artificial intelligence`, `#machine learning`, `#open source`, `#language models`

---

<a id="item-tech-news-4"></a>
### [Tailscale v1.106 引入后量子密钥交换功能](https://tailscale.com/blog/pqc-key-exchange) ⭐️ 8.0/10

Tailscale 发布了 v1.106 版本，引入了后量子密钥交换功能，旨在保护传输中的数据免受未来的量子解密威胁。该功能专注于防范“现在收集，以后解密”类型的攻击，为底层协议提供量子抗性密钥交换。此次更新由 Tailscale 在 v1.106 版本中正式推出。

hackernews · tatersolid · 12月3日 18:29 · [社区讨论](https://news.ycombinator.com/item?id=50750276)

**「背景」** 传统加密协议在面对能够运行大规模量子计算机的未来攻击者时，其基于离散对数或大整数分解的密码算法可能会被破解。因此，在现代虚拟专用网络和传输协议中引入后量子密码学以实现抗量子攻击已成为行业关注的焦点。

**「影响」** 升级到 v1.106 版本的用户可以在非抗量子基础设施中通过 Tailscale 隧道传输不具备抗量子能力的应用程序流量，从而有效防范“现在收集，以后解密”的潜在威胁。

**「社区讨论」** 评论者讨论了该实现如何在 WireGuard 类协议中工作，并指出它提供的是量子抗性的临时密钥交换以防范“现在收集，以后解密”攻击，但同时也伴随着对隐私政策和自动启用分析及广告设置的批评。

**标签**: `#post-quantum cryptography`, `#networking`, `#Tailscale`, `#WireGuard`, `#security`

---

<a id="item-tech-news-5"></a>
### [Prelude 9B 是一个基于 Apache 2.0 许可证发布的欧洲开源大模型](https://openeurollm.eu/blog/prelude-announcement) ⭐️ 8.0/10

Prelude 9B 是一个新发布的欧洲开源大语言模型，在 Apache 2.0 许可证下提供了极高的透明度。该发布包含了基础模型、预退火和后退火检查点、中间检查点、训练数据、训练配置与代码、W&amp;B 训练日志以及评估结果。该项目由欧洲高性能计算联合企业（EuroHPC JU）支持的超级计算机（如 Leonardo 和 LUMI）提供算力支撑。

hackernews · magru · 12月3日 17:32 · [社区讨论](https://news.ycombinator.com/item?id=50749376)

**「背景」** 欧洲高性能计算联合企业（EuroHPC JU）是欧洲委员会推动的一项重要倡议，旨在汇集欧洲资源以发展世界领先的高性能计算和人工智能基础设施，从而提升欧洲的技术主权。

**「社区讨论」** 评论者对该模型实现完全开源和训练过程高度透明表示赞赏，认为其为真正的开源大模型树立了典范。不过，也有评论者指出其整体影响可能受限，且有人担忧此类项目的主要动机是为了获取欧洲资助。

**标签**: `#artificial intelligence`, `#machine learning`, `#open source`, `#large language models`, `#hardware`

---

<a id="item-tech-news-6"></a>
### [MiniMax 发布开源多模态混合专家模型 MiniMax-M4](https://github.com/MiniMax-AI/MiniMax-M4) ⭐️ 8.0/10

MiniMax 发布了全新开源的混合专家（MoE）模型 MiniMax-M4，该模型采用原生多模态架构，并附带了技术细节丰富的技术报告。根据官方博客与社区讨论，该模型支持在华为 950DT 等国产芯片上部署，其在特定测试中的服务吞吐效率引发了广泛关注。

hackernews · cmrdporcupine · 12月3日 15:52 · [社区讨论](https://news.ycombinator.com/item?id=50747624)

**「背景」** 混合专家（MoE）模型通过在每次前向传播中仅激活部分参数，能够在保持较大总体参数规模的同时显著降低计算成本，是当前大语言模型架构的重要发展方向。

**「社区讨论」** 社区讨论主要集中在 M4 对国产芯片的支持及其声称的高吞吐表现上，但也有开发者指出，MiniMax 以往型号在实际编码任务中的真实表现曾与基准测试存在差距，建议对新版本保持谨慎态度。

**标签**: `#artificial intelligence`, `#machine learning`, `#open source`, `#mixture of experts`, `#hardware`

---

<a id="item-tech-news-7"></a>
### [Amazon 推出 Trainium3SR 及开源大模型 Ergo 并推进芯片外部销售](https://newsletter.semianalysis.com/p/the-everything-store-now-sells-annapurna) ⭐️ 8.0/10

亚马逊在 Re:Invent 2026 大会上公布了多项硬件与模型进展，其中包括基于 SRAM 的低延迟推理芯片 Trainium3SR，使其正式进入快速推理市场。同时，亚马逊 Frontier Model Research 发布了其首个开源权重、总参数达 1.1 万亿的 Mixture-of-Experts 模型 Amazon Ergo。此外，在 Annapurna 部门重组为独立盈亏组织后，亚马逊计划自明年起在云服务 AWS 之外以商用模式向外部直接销售 Trainium3 等自研芯片。

rss · Semianalysis · 12月4日 04:01

**「背景」** 亚马逊此前通过持续迭代 Trainium 机器学习芯片与 Graviton 处理器构建了内部硬件产品线。2025 年 12 月，亚马逊将内部硅片研发部门 Annapurna 重组至直接向 CEO Andy Jassy 汇报的独立组织，为其独立于 AWS 开展外部商用芯片销售奠定了基础。

**「影响」** 随着 Trainium 系列芯片开启外部商用售卖，云服务客户及企业在采购机器学习硬件时将拥有来自亚马逊的替代选项，并对现有商用芯片厂商的价格体系构成竞争压力。

**标签**: `#Hardware`, `#Artificial Intelligence`, `#Semiconductors`, `#Cloud Computing`, `#Machine Learning`

---

<a id="item-tech-news-8"></a>
### [MiniMax 发布 M4 模型：总参数 2.74 万亿](https://github.com/MiniMax-AI/MiniMax-M4) ⭐️ 8.0/10

MiniMax 于 12 月 3 日发布了原生多模态 MoE 模型 M4 的技术报告。该模型总参数达 2.74 万亿，每 token 激活 660 亿，支持 100 万 token 的上下文窗口，目前模型权重尚未公布。官方称其在华为升腾 950DT 上单芯片解码吞吐可达 1589 tps、每用户 100 tps。

telegram · zaihuapd · 12月3日 15:09

**「背景」** 混合专家模型（MoE）通过在每次计算时仅激活模型的一部分参数，能够在保持较大总参数规模的同时降低计算成本。大语言模型和多模态模型近年来正不断扩展参数规模与上下文窗口长度，以处理更复杂的编程和智能体任务。

**「影响」** 由于该模型权重尚未公开，开发者和研究人员目前尚无法直接下载或本地部署该模型进行测试和验证。

**标签**: `#artificial intelligence`, `#machine learning`, `#large language models`, `#multimodal`, `#hardware`

---

<a id="item-tech-news-9"></a>
### [千问团队开源多模态模型 Qwen4-35B-A3B](https://mp.weixin.qq.com/s/Mbuj_B5_cB-M-ZEtW_3_Ug) ⭐️ 8.0/10

千问团队于 12 月 4 日在魔搭社区和 Hugging Face 开源了多模态模型 Qwen4-35B-A3B，开发者可依据 Apache 2.0 协议免费下载、部署和商用。该模型采用混合专家架构，支持百万词元上下文，每次推理仅激活 30 亿个参数。官方称其量化版本能够在单张显卡上运行。

telegram · zaihuapd · 12月4日 02:50

**「背景」** 混合专家架构（MoE）通过在每次推理时仅激活模型的一部分参数，能够在保持较大总参数规模的同时显著降低计算开销。多模态模型则扩展了传统大语言模型的输入处理能力，能够同时处理图像和文本等多种类型的数据。

**「影响」** 开发者和企业用户可以在单张显卡上部署支持百万词元上下文的开源多模态模型，从而降低大模型在复杂多模态任务中的硬件门槛和推理成本。

**标签**: `#Artificial Intelligence`, `#Open Source`, `#Multimodal Models`, `#Machine Learning`

---

<a id="item-tech-news-10"></a>
### [Google Chrome 将于 2027 年停止信任 ECDSA P-256 证书](https://blog.google/security/keeping-https-connections-safe-in-chrome/) ⭐️ 8.0/10

Google Chrome 安全团队宣布，自 2027 年 3 月 15 日起，浏览器将停止信任使用 ECDSA P-256 密钥的证书颁发机构（CA）。受此影响，证书链挂这类 CA 下的网站必须更换证书，否则访问时将触发全屏警告页。同日，Mozilla 也宣布 Firefox 将调整密钥共享配置，在无法使用混合后量子方案时优先选择 P-384 而非 P-256。

telegram · zaihuapd · 12月4日 06:27

**「背景」** 随着量子计算对传统密码学体系构成的潜在威胁，各大浏览器厂商正积极推进向后量子密码的过渡。美国国家安全局（NSA）近期建议业界立即向后量子密码迁移，促使浏览器厂商调整底层的密码学策略和信任层级。

**「影响与建议」** 使用 ECDSA P-256 密钥证书的网站管理员和运维团队需要在 2027 年 3 月 15 日前完成证书迁移与更新，以避免用户在访问网站时遭遇全屏安全警告，导致业务中断。

**标签**: `#security`, `#cryptography`, `#browsers`, `#infrastructure`, `#google-chrome`

---

<a id="item-tech-news-11"></a>
### [前大厂工程师使用 AI 代理独立开发物理引擎的实践反思](https://drawsolve.com/blog/building-with-ai) ⭐️ 7.0/10

一名拥有 23 年经验的机械与产品设计工程师离开大厂，在 2026 年 4 月后利用大语言模型编码代理独立开发了一款第一性原理的工程物理引擎。在经历 1,000 多次会话、编写约 30 万行代码后，作者发现更新的推理模型使原本耗时 5 个月构建的 89 步无状态流水线在大约第二周时便大面积过时，从而成功精简至 15 步并删除了约 10 万行代码。该项目采用大模型生成符号残差方程，并由独立的确定性求解器处理数学与目标搜索计算。

hackernews · James\_Stryker\_D · 12月4日 00:55 · [社区讨论](https://news.ycombinator.com/item?id=50754860)

**「背景」** 随着大语言模型及自主编码代理能力的快速提升，非专业软件开发者也能够借助 AI 独立开展复杂系统的从零构建。这种开发模式正在将传统软件工程中的日常编码负担转变为高密度的架构决策和持续的代码重构。

**「影响」** 开发者在使用 AI 代理进行大规模项目开发时，代码生成的加速并不等于整体工作量的减轻，反而会将主要心智负担集中在应对频繁的模型升级带来的架构重构以及高强度的决策权衡上。

**「社区讨论」** 评论者普遍认同 AI 代理开发会带来密集的决策压力和心理负担，使日常开发充满艰难的取舍。有软件工程师指出，由于缺乏传统软件开发经验，初学者在使用 AI 时往往容易产生冗余的复杂性和测试代码，而经验丰富的开发者能够更好地通过规范加以管理。

**标签**: `#artificial intelligence`, `#software engineering`, `#agentic coding`, `#physics simulation`

---

<a id="item-tech-news-12"></a>
### [在单张 RTX 4090 上运行未修改的 DeepSeek-v4.1-Flash](https://axel-labs.com/research/deepseek-v4-1-flash-on-one-rtx-4090) ⭐️ 7.0/10

Axel Labs 的一项研究展示了如何在单张消费级 RTX 4090 GPU 上借助庞大的系统内存卸载来运行未经修改的 DeepSeek-v4.1-Flash 大语言模型。社区讨论表明，该方法需要高昂的系统内存配置，其推理速度和硬件瓶颈因具体的主机内存与卸载策略而异。

hackernews · bobbitybobob · 12月3日 20:30 · [社区讨论](https://news.ycombinator.com/item?id=50751970)

**「背景」** 大语言模型的参数量通常远超单个消费级显卡的显存容量，因此研究人员常通过将部分模型权重卸载到系统内存或 NVMe 存储中，以实现在普通硬件上加载和运行大模型。

**「社区讨论」** 评论者指出，这种极端的内存卸载方案往往需要数百 GB 的系统内存（如 500GB 以上）才能良好运行，部分用户则分享了使用量化模型或多卡配置以提升解码速度的实际经验。

**标签**: `#artificial intelligence`, `#machine learning`, `#hardware`, `#inference optimization`, `#computer systems`

---

<a id="item-tech-news-13"></a>
### [Superlogical 向所有人开放 Rex](https://www.superlogical.com/updates/rex-available-to-everyone) ⭐️ 7.0/10

Superlogical 宣布将其开发的 Rex 工具向所有用户公开提供。联合创始人 Mitchell Hashimoto 在 Hacker News 上参与了讨论并回答了相关常见问题，其客户端支持 Android、Windows 和 Linux 等平台。然而，部分社区用户对这款终端工具的具体定位、实际使用场景以及闭源特性表示困惑和担忧。

hackernews · kylebarron · 12月3日 17:20 · [社区讨论](https://news.ycombinator.com/item?id=50749139)

**「背景」** Superlogical 由 Mitchell Hashimoto 等人创立，此前曾宣布专注于构建结合终端仿真与复用功能的工具，以实现跨设备会话持久化和组织多个终端区块。

**「社区讨论」** Hacker News 社区对 Rex 的实际用途和目标用户群体展开了讨论，部分用户将其类比为带有移动端版本的 tmux 并希望有更直观的演示视频。同时，也有用户对该工具采用闭源模式表示顾虑，认为在终端中输入所有内容存在安全风险。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://mitchellh.com/writing/superlogical">Superlogical – Mitchell Hashimoto</a></li>
<li><a href="https://www.superlogical.com/">Superlogical</a></li>
<li><a href="https://www.bitdoze.com/superlogical-rex/">Superlogical Rex: Ghostty Creator&#x27;s Terminal Multiplexer</a></li>

</ul>
</details>

**标签**: `#software engineering`, `#developer tools`, `#terminal`, `#artificial intelligence`, `#industry news`

---

<a id="item-tech-news-14"></a>
### [生成式 AI 时代的技术决策与知识负债](https://www.noemamag.com/intellectual-debt-after-generative-ai/) ⭐️ 7.0/10

随着生成式人工智能的普及，文章探讨了将批判性思维与技术决策外包给语言模型所带来的知识负债风险。这种趋势引发了关于人类是否在软件开发中逐渐丧失核心思考能力的讨论。

hackernews · theanonymousone · 12月4日 07:24 · [社区讨论](https://news.ycombinator.com/item?id=50757517)

**「背景」** 长期以来，软件工程领域一直面临“技术负债”的概念，即为了追求短期交付而牺牲代码长期可维护性的代价。随着大语言模型在代码生成中的广泛应用，这一概念进一步延伸到了开发者的认知层面。

**「影响」** 若团队盲目接受未经深入理解的 AI 生成代码，将导致代码库的可维护性下降，并在未来面对复杂缺陷时缺乏足够的排查能力。

**「社区讨论」** 社区讨论普遍认为，虽然委托 AI 编写代码是可以接受的，但不应将核心的技术决策和思考过程外包。有开发者指出，代码作者必须完全理解提交的代码以便后续维护，而另有观点则认为高效的 AI 工具也可能带来积极的技术红利。

**标签**: `#artificial intelligence`, `#software engineering`, `#generative ai`, `#technical debt`, `#industry analysis`

---

<a id="item-tech-news-15"></a>
### [以太坊社区探讨应对量子计算紧急情况的硬分叉方案](https://ethresear.ch/t/how-to-hard-fork-to-save-most-users-funds-in-a-quantum-emergency/18901) ⭐️ 7.0/10

一项发布于 ethresear.ch 的技术研究探讨了在遭遇突发量子计算威胁时，如何通过执行硬分叉来挽救用户资金的策略。该方案针对区块链网络可能面临的密码学安全危机，提出了具体的应急设想。由于公开交易会暴露公钥，这类潜在威胁对整个密码货币生态构成了独特的挑战。

hackernews · olaird25 · 12月3日 20:15 · [社区讨论](https://news.ycombinator.com/item?id=50751763)

**「背景」** 区块链网络广泛依赖椭圆曲线数字签名算法等密码学基础，而足够强大的量子计算机理论上能够通过公开的公钥推导并破解私钥。这种潜在风险促使研究人员提前探索各种极端防御和灾难恢复机制。

**「社区讨论」** 社区成员对回滚交易或实施硬分叉的可行性提出了质疑，指出早期以太坊虽有过回滚先例，但如今资产跨链流转及生态复杂性使这种操作极具法律与技术风险。同时，有评论者疑惑为何加密货币受量子威胁的影响备受关注，并探讨了公钥在交易时暴露的固有风险。

**标签**: `#quantum-computing`, `#cryptography`, `#blockchain`, `#ethereum`, `#security`

---

<a id="item-tech-news-16"></a>
### [Anthropic 推出 Terraform provider 公测版](https://x.com/ClaudeDevs/status/2128621163396088106) ⭐️ 7.0/10

Anthropic 推出了 Terraform provider 的公开测试版，允许开发者使用基础设施即代码（IaC）方式来管理 Claude 托管智能体、工作区和成员。通过将 \`anthropics/anthropic\` 设置为 provider，开发者可以将配置代码与其他基础设施一同进行版本管理，并在改动生效前通过预览进行审查。根据演示，执行一次命令即可同时建立工作区、成员和智能体。

telegram · zaihuapd · 12月4日 04:35

**「背景」** Terraform 是由 HashiCorp 开发的开源基础设施即代码工具，允许用户通过声明式配置文件定义和管理云服务及资源。在此之前，管理 AI 平台资源通常依赖专有的 API 或 Web 控制台操作，缺乏统一的版本控制和自动化编排能力。

**「影响」** 使用 Claude 的开发团队现在可以将 AI 基础设施配置纳入现有的 DevOps 流程中，实现自动化部署与审计。

**标签**: `#Anthropic`, `#Terraform`, `#AI Infrastructure`, `#DevOps`, `#Artificial Intelligence`

---

## 科技博客

<a id="item-tech-blog-1"></a>
### [Qwen4-35B-A3B vLLM Day-0 Optimization](https://vllm.ai/blog/2026-12-04-qwen4-35b-a3b) ⭐️ 9.0/10

rss · vLLM Blog · 12月4日 00:00

**「背景」** Qwen4-35B-A3B 作为一个拥有 350 亿总参数、30 亿激活参数以及 1M 原生上下文的多模态 MoE 模型，其复杂的架构（包括 Gated DeltaNet、稀疏注意力、主机内存中的 N-gram 嵌入和多步预测模块）给低延迟推理带来了严峻的系统工程挑战。

**「方案」** 为了实现高效的 Day-0 支持，vLLM 与 Inferact 团队针对该模型的混合架构实施了一系列底层优化。他们将 20B 的 N-gram 嵌入表保留在固定主机内存中，并通过侧边流异步抓取，同时仅在 NVFP4 中保留稀疏注意力层的 KV 缓存，从而将 1M 上下文的内存占用压缩至 8 GiB。针对 3B 激活参数带来的严重 CPU 与内核开销，作者通过将多步预测（MTP）草稿步骤合并至单个 CUDA 图、跨 SM 并行分摊采样掩码以及利用程序化依赖启动（PDL）重叠执行短依赖内核，显著减少了启动延迟。此外，通过开启 \`VLLM\_BATCH\_INVARIANT=1\`，vLLM 在 NVIDIA GB200 集群上成功实现了与 Megatron-LM 训练的零不匹配强化学习 rollout，在保留各项加速特性的同时达到了标准 rollout 92.7% 的吞吐量。

**「启示」** 通过针对复杂子层和硬件特性的深度内核优化、内存分流以及精确的批处理不变性控制，vLLM 成功为拥有混合架构的小激活参数模型提供了高性能且生产就绪的 Day-0 支撑。

**标签**: `#vLLM`, `#LLM Serving`, `#CUDA Optimization`, `#Reinforcement Learning`, `#Model Architecture`

---
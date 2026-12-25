---
title: MoE 训练终极手册（中文版）
short_description: 大规模混合专家（MoE）模型训练实战指南（完整中文汉化与交互动画）
thumbnail: https://huggingface-moe-blogpost.hf.space/thumb.auto.jpg
emoji: 🧩
colorFrom: blue
colorTo: indigo
sdk: docker
app_port: 8080
header: mini
pinned: false
---

# MoE 训练终极手册（中文完整汉化版）

> 原作：[The Ultimate MoE Training Handbook](https://huggingface.co/spaces/huggingface/moe-blogpost)（Nouamane Tazi, Leandro von Werra, Thomas Wolf — Hugging Face）

大规模训练混合专家（MoE）模型的实战指南：从路由器打分、路由策略、负载均衡、专家架构、模块布局到训练稳定性、集群系统优化与推理服务部署，逐项拆解关键配置，并完整汉化全部 **56 个原版交互式可视化动画**。

## 本地运行

```bash
cd app
npm ci
npm run build
npm run preview
```

启动后在浏览器访问：`http://localhost:8080/#s-1`

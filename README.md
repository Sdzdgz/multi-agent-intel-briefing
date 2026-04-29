# 多Agent协作·智能竞品舆情监控与自动简报系统

> 小米MIMO 申请演示项目 | Multi-Agent Competitive Intelligence Briefing System

---

## 项目概述

本系统模拟了一个基于多 Agent 协作的智能竞品舆情监控与自动简报生成流程，核心解决产品团队手动收集竞品动态效率低、信息滞后且分析浅层的问题。

---

## 核心架构：三层 Agent 协作

| Agent 角色 | 职责 |
|---|---|
| 🕵️ **信息抓取 Agent** | 每日扫描竞品动态，执行去噪和去重 |
| 🧠 **长链推理分析 Agent** | 结合历史背景，深度推理竞品战略意图并预估影响 |
| 📊 **简报生成与分发 Agent** | 按优先级生成结构化日报，自动推送至协作平台 |

---

## 运行方式

```bash
# 克隆仓库
git clone https://github.com/你的用户名/multi-agent-intel-briefing.git

# 进入目录
cd multi-agent-intel-briefing

# 运行演示
python demo.py

---
name: openclaw-permanent-memory
description: 配置 OpenClaw 实现永久记忆功能，解决间歇性失忆和 token 消耗问题。适用于：(1) 希望龙虾跨对话保持记忆 (2) 需要全局知识库 (3) 配置 DM scope 为 main
---

# OpenClaw 永久记忆配置

## 问题概述

龙虾（OpenClaw）存在两个问题：
- **费 token**：上下文累积导致 token 消耗大
- **间歇性失忆**：不同对话之间数据不共享

## 核心概念

- **context**：上下文
- **DM scope**：记忆模式，决定数据共享范围

## 龙虾大脑四重境界

1. peer channel - 单频道
2. 跨频道追踪
3. 全局打通
4. （最高级别）

## 配置步骤

### 方法一：修改 DM scope 为 main

1. 找到 OpenClaw 配置文件
2. 修改 `DM scope` 为 `main`
3. 重启 OpenClaw 网关

### 方法二：高级配置（人人外卖闭环）

1. 设置 `scope` 为 `main`
2. 配置 `SKLight`
3. 启用本地优先的 IG 知识库闭环

## 验证方法

配置完成后，测试跨对话记忆是否生效：
- 新开对话后，之前的信息是否保留
- 全局知识是否可访问

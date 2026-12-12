+++
date = '2026-12-12T23:03:46+08:00'
draft = false
title = 'SleepyToken 使用教程：AI Token 用不完？开源工具自动调度智能体，榨干订阅额度'
tags = ['SleepyToken', 'AI工具', 'AI智能体', '开源工具', '效率工具', 'Token优化', 'AI Agent', 'Open Source', 'Codex', 'Automation']
description = '相关指令请参考下面内容'
categories = ['ai相关']
+++

订阅了 Codex 等 AI 服务，每月额度总用不完？SleepyToken 是一个开源工具，可以自动调度智能体把任务排满，在你休息的时候持续消耗订阅额度、榨干每一分 Token。本文整理它的安装、常用指令和提示词，方便直接取用。

## 一、项目地址

```text
https://github.com/erkamyaman/sleepytoken
```

## 二、安装

```bash
npm install -g sleepytoken
```

## 三、指令

### 1. 查看智能体状态

```bash
sleepytoken status
```

### 2. 运行单个任务

仅完成 1 个任务，最晚运行到下一个 8 点。

```bash
sleepytoken run "请用中文写一篇约500字的文章，主题是：人工智能正在如何改变普通人的工作方式。要求：1. 标题吸引人但不要标题党；2. 开头用一个生活化的场景引入；3. 中间通过具体例子展开；4. 结尾总结观点；5. 语言自然、通俗易懂，不要堆砌专业术语；6. 直接将最终文案保存为 article.md 文件。不要只给出写作建议，要实际完成写作并保存文件。" --max-tasks 1 --until 08:00
```

### 3. 挖掘想法

从配置的待办文件夹中汇总任务。

```bash
sleepytoken ideas
```

### 4. 批量执行任务（指定截止时间）

```bash
sleepytoken run --until 08:00
```

### 5. 批量执行任务（指定时长）

```bash
sleepytoken run --for 2h
```

### 6. 查看任务报告

```bash
sleepytoken report
```

## 四、提示词

```text
请用中文写一篇约500字的文章，主题是：人工智能正在如何改变普通人的工作方式。
要求：
1. 标题吸引人但不要标题党；
2. 开头用一个生活化的场景引入；
3. 中间通过具体例子展开；
4. 结尾总结观点；
5. 语言自然、通俗易懂，不要堆砌专业术语；
6. 直接将最终文案保存为 article.md 文件。
不要只给出写作建议，要实际完成写作并保存文件。
```

---

以上就是本期分享，感谢阅读。

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:667eea,100:764ba2&height=200&section=header&text=VSCode%20Remote%20Proxy&fontSize=40&fontColor=ffffff"/>
</p>

![GitHub stars](https://img.shields.io/github/stars/你的用户名/vscode-remote-ssh-proxy-codex?style=social)
![GitHub forks](https://img.shields.io/github/forks/你的用户名/vscode-remote-ssh-proxy-codex?style=social)
![License](https://img.shields.io/github/license/你的用户名/vscode-remote-ssh-proxy-codex)
![VSCode](https://img.shields.io/badge/VSCode-RemoteSSH-blue)
![OpenAI](https://img.shields.io/badge/OpenAI-Codex-green)

# VS Code Remote SSH Proxy for Codex/OpenAI
\# 🚀 VS Code Remote SSH 代理配置全指南（解决 Codex / OpenAI 无法登录问题）



> ✅ 适用于：公司/学校服务器无法访问外网

> ✅ 一步打通：VS Code Remote SSH + 本地代理

> ✅ 支持：Codex / OpenAI / 扩展联网问题



\---



\# 📌 目录（TOC）



\* \[📖 背景与问题](#-背景与问题)

\* \[🧠 原理讲解（必须理解）](#-原理讲解必须理解)

\* \[🔧 配置步骤](#-配置步骤)



&#x20; \* \[1️⃣ 确认本地代理端口](#1️⃣-确认本地代理端口)

&#x20; \* \[2️⃣ SSH 反向端口转发](#2️⃣-ssh-反向端口转发)

&#x20; \* \[3️⃣ 同步 Codex 登录信息](#3️⃣-同步-codex-登录信息)

&#x20; \* \[4️⃣ 远程环境变量](#4️⃣-远程环境变量)

&#x20; \* \[5️⃣ VS Code Remote 设置](#5️⃣-vs-code-remote-设置)

\* \[🧪 验证是否成功](#-验证是否成功)

\* \[❌ 常见错误](#-常见错误)

\* \[🎯 总结](#-总结)

\* \[🔍 SEO关键词](#-seo关键词)



\---



\# 📖 背景与问题



在以下场景中，你一定遇到过：



\* VS Code Remote SSH 可以连接服务器

\* 但 Codex / OpenAI 扩展无法登录 ❌

\* 扩展市场打不开 ❌

\* API 请求失败 ❌



👉 原因：



> \*\*远程服务器无法访问外网\*\*



虽然 VS Code 在本地运行，但扩展运行在远程。



\---



\# 🧠 原理讲解（必须理解）



核心思想：



👉 \*\*让远程服务器“借用”本地代理\*\*



\---



\## 🌐 网络链路图（关键）



```mermaid

graph LR

A\[远程服务器 Codex扩展] --> B\[127.0.0.1:yyyy]

B --> C\[SSH反向端口转发]

C --> D\[本地 127.0.0.1:xxxx]

D --> E\[本地代理软件]

E --> F\[OpenAI API]

```



\---



\## 📌 参数说明



| 参数   | 含义             |

| ---- | -------------- |

| xxxx | 本地代理端口（如 7890） |

| yyyy | 远程映射端口（自定义）    |



\---



\# 🔧 配置步骤



\---



\## 1️⃣ 确认本地代理端口



以 Clash 为例：



\* ✅ HTTP Port：7890

\* ❌ API Port：9090（不要用）



\---



\## 2️⃣ SSH 反向端口转发



编辑：



```bash

\~/.ssh/config

```



添加：



```ssh

Host myserver

&#x20;   HostName 你的服务器IP

&#x20;   User 用户名

&#x20;   RemoteForward 12345 127.0.0.1:7890

```



\---



\## 3️⃣ 同步 Codex 登录信息



本地：



```bash

tar -cf codex.tar \~/.codex

scp codex.tar user@server:\~/

```



远程：



```bash

tar -xf codex.tar -C \~/

```



\---



\## 4️⃣ 远程环境变量



```bash

export http\_proxy=http://127.0.0.1:12345

export https\_proxy=http://127.0.0.1:12345

export HTTP\_PROXY=http://127.0.0.1:12345

export HTTPS\_PROXY=http://127.0.0.1:12345

```



👉 写入 `.bashrc` 持久化



\---



\## 5️⃣ VS Code Remote 设置（关键）



打开：



```bash

Ctrl + Shift + P

```



输入：



```bash

Open Remote Settings (JSON)

```



添加：



```json

{

&#x20; "http.proxy": "http://127.0.0.1:12345",

&#x20; "http.proxyStrictSSL": false

}

```



\---



📌 为什么要这一步？



\* VS Code 默认用系统代理 (\[Visual Studio Code]\[1])

\* 但\*\*扩展不一定继承代理\*\*

\* 必须手动设置 proxy (\[RapidSeedbox]\[2])



\---



\# 🧪 验证是否成功



```bash

curl -I https://api.openai.com/

```



👉 正常返回 HTTP 头 = 成功



\---



\# ❌ 常见错误



| 错误              | 原因                 |

| --------------- | ------------------ |

| 用 9090 端口       | 这是控制端口             |

| 写成 LocalForward | 必须是 RemoteForward  |

| 只配本地 settings   | 必须 Remote Settings |

| 没设环境变量          | 扩展仍无法联网            |



\---



\# 🎯 总结



只做三件事：



1\. SSH 建立代理隧道

2\. 远程设置 http\_proxy

3\. VS Code Remote 设置 proxy



\---



\# 🔍 SEO关键词



VS Code proxy

Remote SSH proxy

VSCode 无法联网

Codex 登录失败

OpenAI API 代理

Linux 服务器 代理配置

SSH RemoteForward 教程



\---



\# ⭐ 项目地址



👉 https://github.com/zenggs05/DFT/tree/main/Script



\---



\# 💬 交流



QQ群：960385428



\---



如果这篇对你有帮助，欢迎 Star ⭐



\[1]: https://code.visualstudio.com/docs/setup/network?utm\_source=chatgpt.com "Network Connections in Visual Studio Code"

\[2]: https://www.rapidseedbox.com/visual-studio-code-proxy?utm\_source=chatgpt.com "VS Code Proxy Configuration - HTTP/HTTPS Setup Guide"




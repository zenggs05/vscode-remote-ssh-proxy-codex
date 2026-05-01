```md
🌐 [English Version](./README_EN.md)

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:667eea,100:764ba2&height=200&section=header&text=VSCode%20Remote%20Proxy&fontSize=40&fontColor=ffffff"/>
</p>

![GitHub stars](https://img.shields.io/github/stars/你的用户名/vscode-remote-ssh-proxy-codex?style=social)
![GitHub forks](https://img.shields.io/github/forks/你的用户名/vscode-remote-ssh-proxy-codex?style=social)
![License](https://img.shields.io/github/license/你的用户名/vscode-remote-ssh-proxy-codex)
![VSCode](https://img.shields.io/badge/VSCode-RemoteSSH-blue)
![OpenAI](https://img.shields.io/badge/OpenAI-Codex-green)

# 🚀 VS Code Remote SSH Proxy Guide (Fix Codex/OpenAI Connection Issues)

## 📌 Overview

If your remote Linux server cannot access the internet,  
but your local machine can, this guide helps you:

> ✅ Use your local proxy inside VS Code Remote SSH  
> ✅ Fix Codex / OpenAI login issues  
> ✅ Enable extensions to work remotely  

---

## 🧠 How it works

```text
Remote Extension
→ Remote 127.0.0.1:yyyy
→ SSH Tunnel
→ Local 127.0.0.1:xxxx
→ Local Proxy
→ OpenAI API
🔧 Setup Steps
1. Confirm local proxy port

Example:

7890 (HTTP proxy)
2. Configure SSH
Host myserver
    HostName your-ip
    User your-user
    RemoteForward 12345 127.0.0.1:7890
3. Copy login data
tar -cf codex.tar ~/.codex
scp codex.tar user@server:~/
4. Set environment variables
export http_proxy=http://127.0.0.1:12345
export https_proxy=http://127.0.0.1:12345
5. VS Code Remote Settings
{
  "http.proxy": "http://127.0.0.1:12345"
}
✅ Test
curl -I https://api.openai.com/
⭐ Keywords

VS Code proxy
Remote SSH proxy
OpenAI connection fix
Codex login issue
Linux proxy setup

💬 Community

QQ Group: 960385428


\[1]: https://code.visualstudio.com/docs/setup/network?utm\_source=chatgpt.com "Network Connections in Visual Studio Code"

\[2]: https://www.rapidseedbox.com/visual-studio-code-proxy?utm\_source=chatgpt.com "VS Code Proxy Configuration - HTTP/HTTPS Setup Guide"




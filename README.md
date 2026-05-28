# 🔍 Google Retro Search Simulator

> 一个 2000 年代风格的 Google 搜索模拟器，使用 [Serper.dev](https://serper.dev) API 提供真实搜索结果。

![Google Retro](https://img.shields.io/badge/style-2000s%20Retro-blue)
![License](https://img.shields.io/badge/license-MIT-green)

---

## ⚠️ 免责声明（必读）

**本项目仅为技术演示和学习用途，与 Google LLC 无任何关联。**

1. **商标声明**："Google"、Google Logo 及相关标识均为 **Google LLC** 的注册商标。本项目中的视觉元素仅为还原历史界面风格，不代表 Google 官方产品。
2. **数据来源**：搜索结果由第三方服务 **[Serper.dev](https://serper.dev)** 提供，本项目不对搜索结果的准确性、完整性或时效性负责。
3. **API 使用**：用户需自行注册 Serper.dev 账号并获取 API Key。使用 API 产生的任何费用或限制由用户自行承担。
4. **无商业用途**：本项目**禁止**用于任何商业目的，包括但不限于冒充 Google 服务、钓鱼欺诈、数据爬取等违法或不当行为。
5. **责任限制**：作者不对因使用本项目导致的任何直接或间接损失承担责任。

---

## ✨ 功能特性

- 🎨 **2000 年代复古界面** — 经典彩色 Logo、蓝色标题链接、绿色 URL、灰色摘要
- 🔍 **真实搜索结果** — 通过 Serper.dev Google Search API 获取实时数据
- 🔐 **登录系统** — 输入 API Key 即可"登录"，支持用户名显示和头像
- 📄 **分页导航** — 支持多页结果翻页
- 🍀 **手气不错** — 一键直达第一个搜索结果
- 💾 **本地持久化** — 登录状态保存在浏览器 localStorage
- 📱 **响应式设计** — 适配桌面和移动端

---

## 🚀 快速开始

### 1. 获取 API Key

前往 [serper.dev](https://serper.dev) 注册账号，免费获得 **2500 次/月** 搜索额度。

### 2. 下载文件

直接下载 `google-retro-search.html`，用浏览器打开即可使用。

### 3. 登录使用

点击右上角「登录」按钮，输入你的 Serper.dev API Key，即可开始搜索。

---

## 🛠️ 本地代理（解决 CORS）

由于浏览器安全策略，直接调用 Serper.dev API 可能遇到 CORS 错误。建议使用本地代理：

### Node.js 代理

```javascript
// proxy.js
const http = require('http');
const https = require('https');

const PORT = 3000;
const API_KEY = '你的_serper_api_key';

const server = http.createServer(async (req, res) => {
    res.setHeader('Access-Control-Allow-Origin', '*');
    res.setHeader('Access-Control-Allow-Methods', 'GET, POST, OPTIONS');
    res.setHeader('Access-Control-Allow-Headers', 'Content-Type, X-API-KEY');

    if (req.method === 'OPTIONS') {
        res.writeHead(200);
        res.end();
        return;
    }

    if (req.url === '/search' && req.method === 'POST') {
        let body = '';
        req.on('data', chunk => body += chunk);
        req.on('end', () => {
            const proxyReq = https.request({
                hostname: 'google.serper.dev',
                path: '/search',
                method: 'POST',
                headers: {
                    'X-API-KEY': API_KEY,
                    'Content-Type': 'application/json',
                    'Content-Length': Buffer.byteLength(body)
                }
            }, proxyRes => {
                let data = '';
                proxyRes.on('data', chunk => data += chunk);
                proxyRes.on('end', () => {
                    res.writeHead(proxyRes.statusCode, { 'Content-Type': 'application/json' });
                    res.end(data);
                });
            });
            proxyReq.write(body);
            proxyReq.end();
        });
        return;
    }

    // 提供静态文件
    const fs = require('fs');
    const path = require('path');
    const filePath = req.url === '/' ? 'google-retro-search.html' : req.url.slice(1);
    const ext = path.extname(filePath);
    const contentType = {
        '.html': 'text/html',
        '.js': 'application/javascript',
        '.css': 'text/css'
    }[ext] || 'text/plain';

    try {
        const content = fs.readFileSync(filePath);
        res.writeHead(200, { 'Content-Type': contentType });
        res.end(content);
    } catch (e) {
        res.writeHead(404);
        res.end('Not Found');
    }
});

server.listen(PORT, () => {
    console.log(`代理服务器运行在 http://localhost:${PORT}`);
});
```

运行：
```bash
node proxy.js
```

然后将 HTML 中的 API 端点改为 `http://localhost:3000/search`。

---

## 📂 文件结构

```
google-retro-search.html    # 单文件完整应用（HTML + CSS + JS）
proxy.js                    # Node.js 代理服务器（可选）
README.md                   # 本文件
```

---

## 🔧 技术栈

- **前端**：原生 HTML5 + CSS3 + JavaScript（无框架依赖）
- **API**：Serper.dev Google Search API
- **存储**：浏览器 localStorage

---

## 📝 使用说明

| 操作 | 说明 |
|------|------|
| 登录 | 点击右上角「登录」，输入 Serper.dev API Key |
| 搜索 | 输入关键词，点击「Google 搜索」或按回车 |
| 手气不错 | 直接跳转到第一个搜索结果 |
| 翻页 | 点击底部页码或上一页/下一页 |
| 退出 | 点击用户名旁的「退出」链接 |

---

## ⚠️ 已知问题

1. **CORS 限制**：浏览器直接调用 Serper.dev 可能被阻止，建议使用代理
2. **API 配额**：免费版每月 2500 次查询，超额需付费
3. **无后端验证**：登录仅为前端模拟，API Key 明文存储在 localStorage

---

## 📜 许可证

[MIT License](LICENSE)

---

## 🙏 致谢

- [Serper.dev](https://serper.dev) — 提供搜索 API 服务
- Google — 经典搜索界面的设计灵感（非官方关联）

---

> **再次声明**：本项目仅为技术学习和怀旧展示，请勿用于任何可能误导用户认为是 Google 官方服务的场景。

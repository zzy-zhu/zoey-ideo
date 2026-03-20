# Zoey × IDEO AI — Deploy Guide

## 文件结构
```
my-site/
├── index.html                  ← 主页面（zoey_complete.html 重命名）
└── netlify/
    └── functions/
        └── chat.js             ← API 中转函数
```

## 部署步骤

### 1. 整理文件
把下载的文件按上面的结构放好：
- `zoey_complete.html` → 重命名为 `index.html`
- `netlify/functions/chat.js` → 放在对应目录

### 2. 注册 Netlify
去 https://netlify.com 免费注册

### 3. 部署
方法一（最简单）：
- 进入 https://app.netlify.com
- 把整个 `my-site` 文件夹拖进去

方法二（用 Netlify CLI）：
```bash
npm install -g netlify-cli
cd my-site
netlify deploy --prod
```

### 4. 添加 API Key ⚠️ 重要
部署完成后：
1. 进入 Netlify Dashboard → 你的 site
2. **Site configuration → Environment variables**
3. 点 "Add a variable"
4. Key: `ANTHROPIC_API_KEY`
5. Value: `sk-ant-xxxxxxxxxxxxxxxx`（你的 Anthropic API key）
6. 保存后 **重新 deploy 一次**（Deploys → Trigger deploy）

### 5. 获取 API Key
如果还没有：
- 去 https://console.anthropic.com
- 注册并创建 API key
- 注意：需要充值才能使用（最低 $5）

## 完成
访问 Netlify 给你的域名，Chat with Zoey 就可以用了。
自定义域名：Site configuration → Domain management

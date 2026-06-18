# 🚀 SimpleChat - 实时聊天网站

一个简洁易用的实时聊天应用，支持多频道、用户在线状态、消息历史和实时通信。

## ✨ 功能特性

- 📝 **简单注册** - 仅需用户名和密码
- 💬 **多频道聊天** - 支持多个独立的聊天频道
- 👥 **在线用户列表** - 实时显示在线用户
- 💾 **消息历史** - 保存所有聊天记录
- ⚡ **实时更新** - WebSocket 实时通信
- 📱 **移动友好** - 在手机上也能流畅使用

## 🛠️ 技术栈

- **后端**: Node.js + Express + WebSocket
- **前端**: 原生 HTML5 + CSS3 + JavaScript
- **数据库**: SQLite3
- **实时通信**: ws (WebSocket)

## 📦 安装步骤

### 前置要求
- Node.js 14+ 
- npm

### 安装依赖
```bash
npm install
```

### 启动服务器
```bash
npm start
```

服务器将在 `http://localhost:3000` 启动

## 🎯 使用说明

1. 打开浏览器访问 `http://localhost:3000`
2. 输入用户名和密码进行注册
3. 登录后选择频道开始聊天
4. 实时看到在线用户和消息更新

## 📂 项目结构

```
.
├── server.js              # 主服务器文件
├── package.json           # 项目配置
├── public/
│   ├── index.html         # 登录/注册页面
│   ├── chat.html          # 聊天页面
│   ├── style.css          # 样式文件
│   └── app.js             # 前端逻辑
└── chat.db                # SQLite 数据库（自动创建）
```

## 💡 默认频道

- #general - 综合讨论
- #random - 随意聊天
- #tech - 技术话题

## 📝 License

MIT

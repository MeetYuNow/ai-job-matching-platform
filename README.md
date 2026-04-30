# 真实岗位双向匹配平台

用 AI 解决虚假招聘和求职低效两大问题，让每一个真实的公司找到真实的人，让每一个迫切需要机会的人不再被辜负。

## 项目目标

当前求职市场存在三大痛点：虚假岗位泛滥、求职者单向被动等待、迫切需求被忽视。
本平台通过 AI 驱动的多 Agent 协作体系，构建一个真实、主动、有温度的求职平台。

## 核心功能

### 1. 企业真实性筛选
- 多源信息交叉验证（工商注册、社保规模、历史经营状态）
- 岗位描述语义分析，识别薪资虚标、职责模糊、疑似引流等异常模式
- 企业可信度评分，未通过门槛的企业无法发布岗位

### 2. 求职者真实度与迫切度评估
- 简历解析与信息一致性校验
- 综合求职状态、期望到岗时间、投递频率等信号评估迫切程度
- 迫切度高的求职者优先推荐给匹配企业

### 3. 双向即时匹配
- 企业需求标签与求职者供给标签自动比对
- 匹配成功时双方同时收到通知
- 结构化问答模板，几分钟内完成初步了解

## 技术栈

| 层级 | 技术 |
|------|------|
| AI 推理 | Xiaomi MiMo API |
| Agent 编排 | OpenClaw |
| 后端框架 | Node.js + Express |
| 数据库 | SQLite (better-sqlite3) |
| 实时通信 | WebSocket |
| 前端开发 | Cursor |
| 用户端 | 微信小程序 |

## 项目结构


job-matching-platform/
├── server.js # 主服务入口
├── package.json # 项目配置
├── .env # MiMo API 配置
│
├── models/
│ └── database.js # SQLite 数据库模型
│
├── services/
│ └── mimo.js # MiMo API 调用封装
│
├── agents/
│ ├── enterprise-agent.js # Agent 1: 企业验证
│ ├── job-analysis-agent.js # Agent 2: 岗位分析
│ ├── seeker-agent.js # Agent 3: 求职者评估
│ ├── matching-agent.js # Agent 4: 双向匹配引擎
│ └── dialogue-agent.js # Agent 5: 对话服务
│
├── middleware/
│ └── auth.js # 认证中间件
│
├── routes/
│ ├── auth.js # 认证路由
│ ├── enterprise.js # 企业端路由
│ ├── seeker.js # 求职者端路由
│ ├── matching.js # 匹配路由
│ └── dialogue.js # 对话路由
│
├── websocket/
│ └── index.js # WebSocket 实时消息推送
│
└── miniprogram/ # 微信小程序前端
├── app.js # 小程序入口
├── app.json # 页面路由配置
├── app.wxss # 全局样式
└── pages/
├── index/ # 首页（登录、角色选择）
│ ├── index.wxml
│ ├── index.js
│ ├── index.wxss
│ └── index.json
├── seeker/ # 求职者端（简历填写）
│ ├── seeker.wxml
│ ├── seeker.js
│ ├── seeker.wxss
│ └── seeker.json
├── enterprise/ # 企业端（企业信息、岗位发布）
│ ├── enterprise.wxml
│ ├── enterprise.js
│ ├── enterprise.wxss
│ └── enterprise.json
├── match/ # 匹配结果页
└── chat/ # 聊天页

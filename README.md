## 项目结构
├── server.js              # 主服务入口
├── models/database.js     # 数据库模型
├── services/mimo.js       # MiMo API 调用封装
├── agents/
│   ├── enterprise-agent.js    # Agent 1: 企业验证
│   ├── job-analysis-agent.js  # Agent 2: 岗位分析
│   ├── seeker-agent.js        # Agent 3: 求职者评估
│   ├── matching-agent.js      # Agent 4: 双向匹配引擎
│   └── dialogue-agent.js      # Agent 5: 对话服务
└── routes/
    ├── auth.js            # 认证路由
    ├── enterprise.js      # 企业端路由
    ├── seeker.js          # 求职者端路由
    ├── matching.js        # 匹配路由
    └── dialogue.js        # 对话路由

# 通用前端（Vue3）项目初始化 Prompt

## 需求分析
{{ 需求分析 }}

## 主要功能
{{ 主要功能 }}

## 核心流程梳理
{{ 核心流程梳理 }}

## 技术栈
- Vue3 + Vite + Element Plus + TailwindCSS + Pinia + TypeScript

## 项目结构（推荐）
```
front/
├── src/
│   ├── pages/           # 页面组件，建议以业务功能命名，采用大驼峰命名法（如 XxxPage.vue）
│   ├── components/      # 复用型UI组件，建议以功能或通用性命名，采用大驼峰命名法（如 XxxCard.vue、XxxForm.vue）
│   ├── api/             # API 封装，文件名建议与业务领域相关（如 user.ts、order.ts）
│   ├── stores/          # 状态管理，Pinia store，建议以业务领域命名（如 userStore.ts）
│   ├── types/           # TypeScript 类型声明，建议以领域或用途命名（如 user.d.ts、api.d.ts）
│   ├── utils/           # 工具函数，建议以功能命名（如 date.ts、format.ts）
│   ├── App.vue          # 路由壳组件
│   ├── main.ts          # 入口文件
│   └── index.css        # 全局样式
├── public/
├── .env                 # 环境变量（如 VITE_API_URL）
├── package.json
├── tailwind.config.js
├── postcss.config.cjs
└── ...
```

## 开发最佳实践
- 页面只负责布局和业务流转，具体UI和交互拆分为复用型组件。
- 组件 props/emit 明确，类型强校验，避免隐式依赖。
- 业务逻辑与视图分离，API、store、utils 不直接耦合到组件，组件只通过 props/emit、inject/useStore/useApi 等方式获取数据和触发操作。
- API 请求统一封装在 src/api/ 下，便于维护和 mock。
- 全局状态管理用 Pinia，类型声明集中管理。{{ 业务全局数据说明 }}
- 工具函数统一放在 src/utils/ 下。
- 组件样式优先 TailwindCSS，局部细节可用 scoped CSS。
- 推荐 TypeScript，提升类型安全和开发体验。
- 统一 .gitignore，忽略 node_modules、dist、环境变量、日志等。
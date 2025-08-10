# 通用前端开发最佳实践手册

本手册适用于所有现代前端项目（如 Vue3/Vite/TypeScript），为团队开发、协作、代码质量和可维护性提供统一规范。

---

## 1. 组件化与项目结构
- 推荐结构：pages/components/api/stores/types/utils/tests
- 页面只负责布局和业务流转，具体UI和交互拆分为复用型组件。
- 业务相关的 API 请求统一封装在 src/api/ 下，便于维护和 mock。
- 推荐使用 Pinia 进行全局状态管理，适合管理如用户、全局配置等全局数据。
- 所有数据结构、接口响应、表单等类型统一在 src/types/ 下声明，前后端类型强校验。
- 工具函数统一放在 src/utils/ 下。
- 组件样式优先用 TailwindCSS，局部细节可用 scoped CSS。
- 路由采用 history 模式，App.vue 仅为路由壳。

## 2. 类型安全与开发体验
- 推荐使用 TypeScript，提升类型安全和开发体验。
- 组件 props/emit 明确，类型强校验，避免隐式依赖。
- 复用型组件拆分粒度适中，UI与业务解耦。
- 业务逻辑与视图分离，API、store、utils 不直接耦合到组件。
- 适当使用组合式 API（setup、ref、computed、watch、provide/inject 等）。
- 复杂表单建议用 Element Plus 表单组件，配合类型声明和校验。

## 3. 命名规范与文档
- 文件命名建议统一采用大驼峰（PascalCase）或小驼峰（camelCase），与团队约定保持一致。
- 详细开发文档见 README.md。

## 4. 团队协作与扩展
- 推荐接口、业务、测试分模块协作。
- 友好的加载、错误提示，mock数据支持前端独立开发。
- .gitignore 完善，忽略 node_modules、dist、环境变量、日志等。

> ⚠️ 测试体系、mock、CI等请结合《通用前端测试最佳实践 Prompt》独立生成。 
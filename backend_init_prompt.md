# 通用后端（Python FastAPI）项目初始化 Prompt

## 需求分析
{{ 需求分析 }}

## 主要功能
{{ 主要功能 }}

## 核心流程梳理
{{ 核心流程梳理 }}

## 技术栈
- FastAPI + Pydantic + {{ AI/大模型/业务相关依赖 }} + Loguru + python-dotenv + pytest

## 推荐项目结构
```
backend/
├── app/
│   ├── main.py              # FastAPI 入口，含CORS、lifespan事件、路由注册、全局异常处理
│   ├── core/                # 配置与日志
│   ├── routers/             # 路由分组（如 drug.py）
│   ├── models/              # Pydantic 数据模型
│   ├── schemas/             # 请求/响应模型
│   ├── services/            # 业务逻辑（drug_info_process, medicine_box_service, mock_service）
│   ├── utils/               # 工具函数（file_io, field_map）
│   └── prompts/             # LLM prompt 模板
├── requirements.txt
├── .env                    # 环境变量
├── tests/                  # 测试用例（结构建议见测试最佳实践）
└── ...
```

## 开发最佳实践
- 分层解耦，单一职责，便于维护和扩展。
- 类型安全，Pydantic 全面校验。
- 多环境支持，.env 管理。
- 友好日志，Loguru 分级输出。
- RESTful接口，统一 BaseRequest/BaseResponse（code/msg/data结构）。
- 全局异常处理，日志记录异常。
- mock与真实数据解耦，便于前端开发和接口联调。
- 测试友好，tests 目录下分模块编写测试用例（具体见测试最佳实践）。
- .gitignore 完善，忽略 venv、__pycache__、日志、环境变量、测试缓存等。

> ⚠️ 测试体系、mock、CI等请结合《通用前端/后端测试最佳实践 Prompt》独立生成。
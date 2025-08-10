# 项目构建与迭代 Prompt 使用指南

本指南提供完整的项目构建和迭代流程，整合了 `@/init_prompts` 目录下所有 prompt 的使用场景和最佳实践。适用于从零开始构建高质量全栈项目，以及现有项目的持续优化迭代。

---

## 📋 Prompt 体系概览

### 核心 Prompt 文件

```
init_prompts/
├── 项目初始化
│   ├── frontend_init_prompt.md          # 前端项目初始化
│   └── backend_init_prompt.md           # 后端项目初始化
├── 开发规范
│   ├── frontend_best_practice.md        # 前端开发最佳实践
│   └── backend_best_practice.md         # 后端开发最佳实践
├── 测试体系
│   ├── frontend_test_best_practice.md   # 前端测试最佳实践
│   └── backend_test_best_practice.md    # 后端测试最佳实践
├── 用户体验设计
│   └── ux_design_best_practice.md       # UX设计最佳实践
└── 使用指南
    ├── frontend_prompt_usage_guide.md   # 前端Prompt使用说明
    ├── backend_prompt_usage_guide.md    # 后端Prompt使用说明
    └── fullstack_ux_prompt_usage_guide.md # 全栈UX Prompt使用说明
```

---

## 🚀 完整项目构建流程

### 阶段一：项目规划与设计

#### 1.1 需求分析与用户研究

使用 `ux_design_best_practice.md` 进行用户研究。

##### 用户画像构建

- 目标用户特征分析
- 使用场景定义
- 痛点和需求识别
- 用户旅程地图绘制

##### 竞品分析

- 功能对比分析
- 用户体验评估
- 技术架构调研
- 市场定位确定

#### 1.2 技术架构设计

##### 技术选型决策

###### 前端技术栈
- 框架选择：Vue3/React/Angular
- 构建工具：Vite/Webpack
- UI组件库：Element Plus/Ant Design
- 状态管理：Pinia/Redux
- 测试框架：Vitest/Jest

###### 后端技术栈
- 框架选择：FastAPI/Django/Express
- 数据库选择：PostgreSQL/MySQL/MongoDB
- 缓存方案：Redis/Memcached
- 消息队列：RabbitMQ/Apache Kafka
- 部署方案：Docker/Kubernetes

#### 1.3 项目结构规划

##### 项目结构设计

###### 目录结构

```
project-name/
├── frontend/                 # 前端项目
│   ├── src/
│   │   ├── components/      # 组件
│   │   ├── pages/          # 页面
│   │   ├── stores/         # 状态管理
│   │   ├── api/            # API接口
│   │   ├── utils/          # 工具函数
│   │   └── types/          # 类型定义
│   ├── tests/              # 测试文件
│   └── docs/               # 文档
├── backend/                 # 后端项目
│   ├── app/
│   │   ├── routers/        # 路由
│   │   ├── services/       # 业务逻辑
│   │   ├── models/         # 数据模型
│   │   ├── schemas/        # 数据验证
│   │   └── utils/          # 工具函数
│   ├── tests/              # 测试文件
│   └── docs/               # 文档
└── docs/                   # 项目文档
    ├── api/                # API文档
    ├── design/             # 设计文档
    └── deployment/         # 部署文档
```

---

### 阶段二：项目初始化

#### 2.1 后端项目初始化

使用 `backend_init_prompt.md` 生成后端项目。

**执行步骤：**
1. 创建项目目录结构
2. 初始化Python虚拟环境
3. 安装依赖包
4. 配置环境变量
5. 创建基础代码文件
6. 设置开发环境

**生成的核心文件：**
- main.py                    # 应用入口
- requirements.txt           # 依赖管理
- .env.example              # 环境变量模板
- README.md                 # 项目说明
- app/                      # 应用代码目录
    - __init__.py
    - routers/              # API路由
    - services/             # 业务服务
    - models/               # 数据模型
    - schemas/              # 数据验证
    - core/                 # 核心配置

#### 2.2 前端项目初始化

使用 `frontend_init_prompt.md` 生成前端项目。

**执行步骤：**
1. 创建Vue3项目
2. 配置TypeScript
3. 安装UI组件库
4. 设置路由和状态管理
5. 配置构建工具
6. 创建基础组件

**生成的核心文件：**
- package.json              # 项目配置
- vite.config.ts            # 构建配置
- tsconfig.json             # TypeScript配置
- src/                      # 源代码目录
    - main.ts              # 应用入口
    - App.vue              # 根组件
    - components/          # 组件目录
    - pages/               # 页面目录
    - stores/              # 状态管理
    - api/                 # API接口
    - utils/               # 工具函数

#### 2.3 前后端接口设计

使用 `ux_design_best_practice.md` 优化API设计。

**API设计原则：**
- RESTful设计规范
- 统一的响应格式
- 完善的错误处理
- 版本控制策略
- 文档自动生成

**接口契约定义：**

```typescript
// 统一响应格式
interface ApiResponse<T> {
  code: number;
  msg: string;
  data: T;
  timestamp: string;
}

// 错误响应格式
interface ApiError {
  code: number;
  msg: string;
  details?: any;
}
```

---

### 阶段三：开发规范建立 (持续)

#### 3.1 代码规范配置

使用 `frontend_best_practice.md` 和 `backend_best_practice.md`。

**前端代码规范：**
- ESLint + Prettier 配置
- TypeScript 严格模式
- Vue3 Composition API 规范
- 组件命名和文件组织
- Git提交规范

**后端代码规范：**
- Black + isort 代码格式化
- Pylint + Flake8 代码检查
- Type hints 类型注解
- 函数和类命名规范
- 文档字符串规范

#### 3.2 开发流程建立

**开发工作流：**

**Git分支策略：**
- main: 主分支，生产环境
- develop: 开发分支
- feature/*: 功能分支
- hotfix/*: 热修复分支

**代码审查流程：**
1. 功能开发完成
2. 自测通过
3. 创建Pull Request
4. 代码审查
5. 测试通过
6. 合并到develop分支

---

### 阶段四：核心功能开发

#### 4.1 后端核心功能

使用 `backend_best_practice.md` 开发。

**核心模块开发：**
- 用户认证模块
- 数据模型定义
- 业务逻辑服务
- API接口实现
- 数据验证和错误处理

**示例：用户服务**

```python
# app/services/user_service.py
from app.models.user import User
from app.schemas.user import UserCreate, UserUpdate
from app.core.security import get_password_hash

class UserService:
    async def create_user(self, user_data: UserCreate) -> User:
        """创建用户"""
        hashed_password = get_password_hash(user_data.password)
        user = User(
            email=user_data.email,
            hashed_password=hashed_password,
            full_name=user_data.full_name
        )
        # 保存到数据库
        return user
    
    async def get_user_by_id(self, user_id: int) -> User:
        """根据ID获取用户"""
        return await User.get(user_id)
```

#### 4.2 前端核心功能

使用 `frontend_best_practice.md` 开发。

**核心组件开发：**
- 页面布局组件
- 表单组件
- 数据展示组件
- 导航组件
- 状态管理

**示例：用户管理页面**

```vue
<!-- src/pages/UserManagement.vue -->
<template>
  <div class="user-management">
    <el-card>
      <template #header>
        <div class="card-header">
          <span>用户管理</span>
          <el-button type="primary" @click="showCreateDialog">
            新增用户
          </el-button>
        </div>
      </template>
      <el-table :data="users" v-loading="loading">
        <el-table-column prop="id" label="ID" width="80" />
        <el-table-column prop="fullName" label="姓名" />
        <el-table-column prop="email" label="邮箱" />
        <el-table-column prop="createdAt" label="创建时间" />
        <el-table-column label="操作" width="200">
          <template #default="{ row }">
            <el-button size="small" @click="editUser(row)">编辑</el-button>
            <el-button size="small" type="danger" @click="deleteUser(row)">
              删除
            </el-button>
          </template>
        </el-table-column>
      </el-table>
    </el-card>
  </div>
</template>

<script setup lang="ts">
import { ref, onMounted } from 'vue'
import { useUserStore } from '@/stores/user'
import type { User } from '@/types/user'

const userStore = useUserStore()
const users = ref<User[]>([])
const loading = ref(false)

onMounted(async () => {
  await loadUsers()
})

const loadUsers = async () => {
  loading.value = true
  try {
    users.value = await userStore.fetchUsers()
  } finally {
    loading.value = false
  }
}
</script>
```

---

### 阶段五：用户体验优化

#### 5.1 设计系统建立

使用 `ux_design_best_practice.md` 建立设计系统。

**设计令牌定义：**

```css
:root {
  /* 色彩系统 */
  --color-primary: #3b82f6;
  --color-success: #10b981;
  --color-warning: #f59e0b;
  --color-error: #ef4444;
  /* 字体系统 */
  --font-size-xs: 0.75rem;
  --font-size-sm: 0.875rem;
  --font-size-base: 1rem;
  --font-size-lg: 1.125rem;
  --font-size-xl: 1.25rem;
  /* 间距系统 */
  --spacing-1: 0.25rem;
  --spacing-2: 0.5rem;
  --spacing-4: 1rem;
  --spacing-8: 2rem;
}
```

**组件库开发：**
- 基础组件：按钮、输入框、卡片
- 复合组件：表单、表格、模态框
- 布局组件：导航、侧边栏、页脚

#### 5.2 交互体验优化

**微交互实现：**

```typescript
class MicroInteractionManager {
  // 加载状态反馈
  showLoadingState(element: HTMLElement, message?: string) {
    element.classList.add('loading');
    if (message) {
      this.showLoadingMessage(message);
    }
  }
  // 成功反馈
  showSuccessFeedback(message: string) {
    this.showToast(message, 'success');
  }
  // 错误反馈
  showErrorFeedback(error: Error) {
    this.showToast(error.message, 'error');
  }
}
```

---

### 阶段六：测试体系建立

#### 6.1 后端测试体系

使用 `backend_test_best_practice.md` 建立测试。

**测试文件结构：**

```
tests/
├── __init__.py
├── conftest.py              # 测试配置
├── test_api/                # API测试
│   ├── test_auth.py
│   ├── test_users.py
│   └── test_main.py
├── test_services/           # 服务测试
│   ├── test_user_service.py
│   └── test_auth_service.py
└── test_utils/              # 工具测试
    └── test_helpers.py
```

**示例测试用例：**

```python
# tests/test_api/test_users.py
import pytest
from fastapi.testclient import TestClient
from app.main import app

client = TestClient(app)

def test_create_user():
    """测试创建用户"""
    user_data = {
        "email": "test@example.com",
        "password": "testpassword",
        "full_name": "Test User"
    }
    response = client.post("/api/v1/users/", json=user_data)
    assert response.status_code == 201
    data = response.json()
    assert data["email"] == user_data["email"]
    assert data["full_name"] == user_data["full_name"]
    assert "id" in data

def test_get_user():
    """测试获取用户"""
    response = client.get("/api/v1/users/1")
    assert response.status_code == 200
    data = response.json()
    assert "id" in data
    assert "email" in data
```

#### 6.2 前端测试体系

使用 `frontend_test_best_practice.md` 建立测试。

**测试文件结构：**

```
src/
├── __tests__/              # 集成测试
│   ├── AppFlow.spec.ts
│   └── UserFlow.spec.ts
├── components/
│   ├── UserForm.vue
│   └── UserForm.spec.ts    # 组件测试
├── pages/
│   ├── UserManagement.vue
│   └── UserManagement.spec.ts
└── stores/
    ├── user.ts
    └── user.spec.ts        # 状态测试
```

**示例测试用例：**

```typescript
// src/components/UserForm.spec.ts
import { describe, it, expect, vi } from 'vitest'
import { mount } from '@vue/test-utils'
import { ElForm, ElInput, ElButton } from 'element-plus'
import UserForm from './UserForm.vue'

describe('UserForm', () => {
  it('should render form fields', () => {
    const wrapper = mount(UserForm)
    expect(wrapper.find('[data-testid="email-input"]').exists()).toBe(true)
    expect(wrapper.find('[data-testid="name-input"]').exists()).toBe(true)
    expect(wrapper.find('[data-testid="submit-button"]').exists()).toBe(true)
  })
  it('should emit submit event with form data', async () => {
    const wrapper = mount(UserForm)
    await wrapper.find('[data-testid="email-input"]').setValue('test@example.com')
    await wrapper.find('[data-testid="name-input"]').setValue('Test User')
    await wrapper.find('[data-testid="submit-button"]').trigger('click')
    expect(wrapper.emitted('submit')).toBeTruthy()
    expect(wrapper.emitted('submit')[0]).toEqual([{
      email: 'test@example.com',
      fullName: 'Test User'
    }])
  })
})
```

---

### 阶段七：部署与监控

#### 7.1 部署配置

**docker-compose.yml 示例：**

```yaml
version: '3.8'
services:
  frontend:
    build: ./frontend
    ports:
      - "3000:3000"
    environment:
      - VITE_API_BASE_URL=http://localhost:8000/api/v1
    depends_on:
      - backend
  backend:
    build: ./backend
    ports:
      - "8000:8000"
    environment:
      - DATABASE_URL=postgresql://user:password@db:5432/app
    depends_on:
      - db
      - redis
  db:
    image: postgres:13
    environment:
      - POSTGRES_DB=app
      - POSTGRES_USER=user
      - POSTGRES_PASSWORD=password
    volumes:
      - postgres_data:/var/lib/postgresql/data
  redis:
    image: redis:6-alpine
    ports:
      - "6379:6379"
volumes:
  postgres_data:
```

#### 7.2 监控体系

使用 `ux_design_best_practice.md` 建立监控。

**性能监控示例：**

```typescript
class PerformanceMonitor {
  // 页面加载性能
  trackPageLoadPerformance() {
    const observer = new PerformanceObserver((list) => {
      for (const entry of list.getEntries()) {
        if (entry.entryType === 'navigation') {
          this.sendMetrics({
            type: 'page_load',
            fcp: entry.firstContentfulPaint,
            lcp: entry.largestContentfulPaint,
            fid: entry.firstInputDelay
          });
        }
      }
    });
    observer.observe({ entryTypes: ['navigation'] });
  }
  // 用户行为追踪
  trackUserBehavior(action: string, data?: any) {
    this.sendMetrics({
      type: 'user_action',
      action,
      data,
      timestamp: Date.now()
    });
  }
}
```

---

## 🔄 项目迭代优化流程

#### 迭代一：基础功能完善

**目标：完善核心功能**
- 用户认证系统
- 基础CRUD操作
- 数据验证和错误处理
- 基础UI组件

**使用Prompt**
1. backend_best_practice.md - 完善后端业务逻辑
2. frontend_best_practice.md - 优化前端组件
3. ux_design_best_practice.md - 改进用户体验

#### 迭代二：性能优化

**目标：提升系统性能**
- 数据库查询优化
- 前端资源优化
- 缓存策略实现
- 加载性能优化

**使用Prompt**
1. ux_design_best_practice.md - 性能监控和优化
2. backend_best_practice.md - 后端性能优化
3. frontend_best_practice.md - 前端性能优化

#### 迭代三：测试完善

**目标：建立完整测试体系**
- 单元测试覆盖
- 集成测试
- E2E测试
- 性能测试

**使用Prompt**
1. backend_test_best_practice.md - 后端测试体系
2. frontend_test_best_practice.md - 前端测试体系

#### 迭代四：用户体验优化

**目标：提升用户体验**
- 界面设计优化
- 交互体验改进
- 响应式适配
- 可访问性优化

**使用Prompt**
1. ux_design_best_practice.md - 用户体验优化
2. frontend_best_practice.md - 前端体验改进

---

## 📊 项目质量评估

### 代码质量指标

**前端质量指标**
- TypeScript覆盖率: >90%
- 组件测试覆盖率: >80%
- 代码复杂度: <10
- 构建时间: <30s

**后端质量指标**
- 代码覆盖率: >85%
- API响应时间: <200ms
- 错误率: <1%
- 文档完整性: 100%

### 用户体验指标

**核心UX指标**
- 页面加载时间: <2s
- 任务完成率: >95%
- 用户满意度: >4.5/5
- 错误率: <2%

### 业务指标

**业务成功指标**
- 用户注册转化率: >20%
- 用户留存率: >60%
- 功能使用率: >80%
- 用户反馈评分: >4.0/5

---

## 🛠️ 工具链配置

### 开发工具

```json
{
  "editor": "VS Code",
  "extensions": [
    "Vue.volar",
    "ms-python.python",
    "ms-python.black-formatter",
    "esbenp.prettier-vscode",
    "ms-vscode.vscode-typescript-next"
  ],
  "linters": {
    "frontend": ["eslint", "prettier"],
    "backend": ["black", "isort", "pylint"]
  }
}
```

### CI/CD配置

```yaml
# .github/workflows/ci.yml
name: CI/CD Pipeline

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main, develop]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - name: Setup Python
        uses: actions/setup-python@v4
        with:
          python-version: '3.11'
      - name: Setup Node.js
        uses: actions/setup-node@v3
        with:
          node-version: '18'
      - name: Install dependencies
        run: |
          cd backend && pip install -r requirements.txt
          cd ../frontend && npm install
      - name: Run backend tests
        run: cd backend && python -m pytest
      - name: Run frontend tests
        run: cd frontend && npm run test
      - name: Build frontend
        run: cd frontend && npm run build
```

---

## 📚 文档体系

### 项目文档结构

```
docs/
├── README.md                    # 项目总览
├── api/                         # API文档
│   ├── overview.md
│   ├── authentication.md
│   └── endpoints.md
├── design/                      # 设计文档
│   ├── architecture.md
│   ├── database.md
│   └── ui-design.md
├── development/                 # 开发文档
│   ├── setup.md
│   ├── coding-standards.md
│   └── testing.md
├── deployment/                  # 部署文档
│   ├── environment.md
│   ├── docker.md
│   └── monitoring.md
└── user/                        # 用户文档
    ├── user-guide.md
    ├── admin-guide.md
    └── faq.md
```

---

## 🎯 成功标准

### 项目交付标准

- [ ] 功能完整性：所有核心功能正常工作
- [ ] 代码质量：通过所有代码审查和测试
- [ ] 性能要求：满足性能指标要求
- [ ] 用户体验：通过用户验收测试
- [ ] 文档完整：所有文档编写完成
- [ ] 部署就绪：生产环境部署配置完成

### 团队协作标准

- [ ] 代码审查：所有代码经过同行审查
- [ ] 测试覆盖：达到测试覆盖率要求
- [ ] 文档更新：及时更新相关文档
- [ ] 知识分享：定期进行技术分享
- [ ] 持续改进：建立反馈和改进机制

---

本指南提供了完整的项目构建和迭代流程，整合了所有prompt的最佳实践。根据具体项目需求，可以灵活调整和扩展相关内容。通过系统性地使用这些prompt，可以显著提升项目质量和开发效率。
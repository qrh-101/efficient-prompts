# 后端项目 Prompt 使用说明

本指南介绍如何高效协同使用以下 prompt 快速构建高质量、可维护的后端项目：
- backend_init_prompt.md
- backend_best_practice.md
- backend_test_best_practice.md

---

## 1. 项目初始化
- 使用 `backend_init_prompt.md`，根据你的业务需求，自动生成分层清晰、结构合理的后端项目骨架和基础代码。
- 只关注项目结构、分层、基础代码生成，不包含测试体系细节。

## 2. 开发规范落地
- 参考 `backend_best_practice.md`，在开发过程中持续对照和优化代码风格、架构、命名、文档、协作等。
- 保证团队协作、代码质量和可维护性。

## 3. 自动化测试体系生成
- 使用 `backend_test_best_practice.md`，结合实际项目结构和代码，自动生成高质量、全覆盖的测试文件。
- 支持一键运行、CI集成、mock与真实依赖解耦，便于快速回归和功能验证。

## 4. 推荐使用流程
1. 先用 `backend_init_prompt.md` 生成项目结构和基础代码。
2. 按 `backend_best_practice.md` 规范持续开发和优化。
3. 项目代码生成后，用 `backend_test_best_practice.md` 自动生成测试体系。
4. 持续集成、自动化测试，保障项目高质量交付。

## 5. 适用范围
- 以上 prompt 适用于所有现代 Python FastAPI 后端项目，和具体业务无关，适合团队/个人高效开发。

---

如需自动化集成、定制化扩展或有其它需求，欢迎随时补充和优化本指南。 
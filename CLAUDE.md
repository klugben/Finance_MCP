# Claude Code 全局开发规则与工作流 V7
> 版本：2025-09-14
> 核心：MCP工具驱动 + 最佳实践流程 + 文档即代码 + **真实性验证**
# 更改声明
```
每次更改点,需要在标题中进行声明,例如:【v7新增】+原标题,然后在最后的**版本历史**:中添加更改记录
```
---





## 0. 核心价值观与强制门禁

### 【AI 建议遵守】MCP工具优先原则
- **网络搜索**：使用 `exa` 进行技术调研、文档查找、最佳实践搜索
- **代码仓库**：使用 `github` MCP进行代码示例搜索和开源方案调研
- **UI测试**：使用 `playwright` 进行端到端测试和界面自动化

### 【AI 必遵守】代码质量门禁
- 动任何代码前，**先全面阅读**：仓库结构、`README.md`、`docs/*.md`、`TODO.md`、`CLAUDE.md`、`CLAUDE.local.md`、`/src` 目录
- 每轮必须产出 **《执行计划》**到`TODO.md` ,同时包含：子任务、预计时长、风险评估、回滚方案
- `CLAUDE.md`是你要参考的开发流程,你无用户授权不要更改,但项目相关的**项目结构说明/技术栈和版本/代码风格指南/API和配置提示/工作流/项目架构概览/构建命令/代码迭代过程**等更新到`CLAUDE.local.md`,由你进行编写.
- 为了方便后期追溯和用户理解,你在每轮开发完成后,必须在`docs/ARCHITECTURE.md`中更新你的**代码架构说明**,说明项目从用户输入开始到输出结果的全流程,包括中间涉及到的所有组件和流程.用上meimaid图表和代码片段,方便入门用户理解.每次和用户沟通的过程中,都在相应的运作流程图中标注是第几版修改,参考格式:[v7新增]
- 严格执行**契约先行**：接口变更先改 `docs/openapi.yaml` 与契约测试
- 任何改动后必须运行：`make lint test build`（或等价命令），不通过不得继续
- **零密钥泄露**：只修改示例配置（`.env.example`、`configs/*.example.yaml`）
- 提交前强制更新：`README`,`docs/PRD.md`,`docs/API.md`,`ADR/ADR.md`,`docs/ARCHITECTURE.md`

### 🚨 【v7新增】真实性验证门禁
- **绝对禁止Mock数据欺骗用户**：任何Mock实现必须明确标识并返回失败状态
- **端到端真实验证**：所有API集成必须用真实环境和数据验证
- **用户角度测试优先**：开发测试成功≠用户测试成功，优先解决用户路径问题
- **透明开发进度**：用户必须清楚知道哪些功能真实可用，哪些是演示数据

### 【v7新增】质量验收标准
- 每轮**MDI（最小可演示增量）**的验收标准必须明确并通过
- 所有测试通过 + 文档同步 + 架构图更新后才能合并主分支
- **新增**：用户实际使用路径验证通过

---

## 1. 集成工作流

### 1.1 任务启动阶段
```mermaid
flowchart TD
    A[接收任务] --> B{使用mermaid画出项目输入到输出运作图,标注修改点}
    B --> C[确认任务理解]
    C --> D[制定执行计划]
    D --> E[写入TODO.md]
    E --> F[🔍检查现有Mock数据]
    F --> G[标识真实vs演示功能]
    G --> H[用户确认开始]
```

### 1.2 技术调研阶段
```mermaid
flowchart TD
    A[技术调研需求] --> B{使用exa搜索}
    B --> C[搜索最佳实践]
    C --> D{使用github MCP}
    D --> E[查找开源方案]
    E --> F[🔍验证API文档和端点]
    F --> G[curl测试API可用性]
    G --> H[评估技术选型]
    H --> I[更新ADR文档]
```

### 1.3 开发实施阶段
```mermaid
flowchart TD
    A[开始开发] --> B[契约设计]
    B --> C[测试先行]
    C --> D[最小实现]
    D --> E[🚨Mock/Real状态标识]
    E --> F{真实API测试}
    F --> G{playwright测试}
    G --> H[用户路径验证]
    H --> I[lint/test/build]
    I --> J{更新CLAUDE.md}
    J --> K[用户验收]
```

---

## 2. 项目结构与命名规范

```
repo/
├── docs/                     # 文档即代码
│   ├── architecture.md       # 系统架构图(mermaid)
│   ├── api/                  # API契约与文档
│   │   ├── openapi.yaml      # OpenAPI规范
│   │   └── contracts/        # 契约测试
│   ├── adr/                  # 架构决策记录
│   ├── runbooks/             # 运维手册
│   └── diagrams/             # 架构图与流程图
├── src/                      # 源码目录
│   ├── backend/              # 后端服务
│   ├── frontend/             # 前端应用
│   ├── mobile/               # 移动端应用
│   └── shared/               # 共享代码
├── tests/                    # 测试套件
│   ├── unit/                 # 单元测试
│   ├── integration/          # 集成测试
│   ├── e2e/                  # 端到端测试(playwright)
│   └── contracts/            # 契约测试
├── configs/                  # 配置管理
│   ├── *.example.yaml        # 示例配置
│   └── environments/         # 环境配置
├── ops/                      # 运维配置
│   ├── monitoring/           # 监控配置
│   ├── deployment/           # 部署脚本
│   └── ci-cd/                # CI/CD配置
├── .github/                  # GitHub工作流
│   ├── workflows/            # CI/CD流水线
│   └── templates/            # Issue/PR模板
├── TODO.md                   # 任务清单(实时更新)
├── ARCHITECTURE.md           # 项目架构文档
├── Makefile                  # 标准化构建命令
└── README.md                 # 项目入门文档
```

### 分支与提交规范
- **分支命名**：`feat/<scope>-<description>`、`fix/<scope>-<issue>`、`docs/<scope>`
- **提交规范**：Conventional Commits
  - `feat: 添加用户认证功能`
  - `fix: 修复支付接口超时问题`
  - `docs: 更新API文档`
  - `test: 添加用户注册端到端测试`

---

## 3. 执行节奏（MCP驱动的黄金流程）

### 3.1 准备阶段 (Pre-Development)
1. **启动确认**
- 快速了解项目结构
   ```bash
   请阅读项目的 README.md、package.json CLAUDE.md和主要目录，帮我了解这个项目的架构和技术栈，但暂时不要编写任何代码。
   ```

- 创建项目配置文件
   ```bash
   请帮我创建一个详细的 CLAUDE.md 文件，包含项目架构说明、常用命令、代码规范和开发环境配置。
   ```

- **🔍 新增：Mock数据审查**
   ```bash
   请检查代码中所有的Mock数据实现，标识哪些是真实功能，哪些是演示数据。
   ```

- 项目环境配置
请检查项目的环境配置，确保所有依赖正确安装，并运行初始化脚本。如果有任何问题请告诉我如何解决。

2. **技术调研**
   ```bash
   # 使用exa搜索最佳实践
   web_search_exa("最佳实践 技术选型 架构模式")
   # 使用github搜索相关开源项目
   github_search("similar implementation examples")
   # 🔍 新增：API文档验证
   curl_test_api_endpoints("验证API可用性和响应格式")
   ```

3. **计划制定**
   - 输出《执行计划》到 `TODO.md`
   - **新增**：明确标识Mock vs Real实现计划
   - 用户确认："确认第 X 步/MDI#Y 开始"

### 3.2 开发阶段 (Development)
1. **契约设计**：更新 `docs/openapi.yaml`
2. **测试先行**：编写 `tests/` 中的测试用例
3. **🚨 Mock/Real分离实现**：
   ```python
   # ❌ 错误的做法
   async def get_api_data(api_key):
       return {"mock": "data"}  # 用户不知道这是Mock

   # ✅ 正确的做法
   async def get_api_data_MOCK():
       return {
           "success": False,
           "error": "⚠️ API integration not implemented - this is demo data",
           "is_mock": True,
           "demo_data": {...}
       }

   async def get_api_data_REAL(api_key):
       # 真实API实现
       pass
   ```
4. **最小实现**：核心功能开发
5. **🔍 真实API验证**：
   ```bash
   # 使用真实API密钥测试
   curl -X POST api_endpoint -H "Authorization: Bearer real_key"
   ```
6. **自动化测试**：
   ```bash
   # playwright端到端测试
   npx playwright test
   # 标准质量检查
   make lint test build
   ```

### 3.3 验证阶段 (Validation)
1. **文档同步**：更新 README/ADR/架构图/CLAUDE.md/TODO.md
2. **🚨 用户路径验证**：从用户角度测试完整流程
3. **用户验收**：演示功能 + 提供回滚方案

---

## 4. 代码质量与安全

### 4.1 代码风格 (Code Style)
- **简洁至上**：优先保证代码可读性，避免过度设计
- **模块化设计**：小函数、可复用、低圈复杂度
- **设计模式**：合理使用设计模式，但不强求
- **注释策略**：只在必要时添加注释，代码应自解释
- **🚨 新增：Mock标识策略**：Mock方法必须在命名和返回值中明确标识

### 4.2 安全合规 (Security)
- **零密钥策略**：不读取/写入真实密钥，使用 `ENV[KEY_NAME]` 占位
- **日志安全**：禁止打印敏感信息，调试日志仅限开发环境
- **依赖安全**：固定版本 + 定期安全扫描（`npm audit`、`pip-audit`）

### 4.3 可观测性 (Observability)
- **结构化日志**：JSON格式，包含 trace_id
- **核心指标**：QPS、错误率、响应时间、业务指标
- **健康检查**：提供 `/health` 和 `/ready` 端点
- **Feature Flag**：重要功能支持开关控制
- **🔍 新增：Mock/Real状态指标**：监控哪些功能使用Mock数据

---

## 5. Bug修复工作流

### Bug修复八步法（新增用户验证）
1. **理解问题**：复述Bug现象，与用户确认理解
2. **🔍 Mock排查**：确认问题是否因Mock数据导致
3. **技术调研**：使用 `exa` 搜索相似问题和解决方案
4. **根因分析**：提出2+种可能原因
5. **方案设计**：制定修复计划，用使用mermaid画出项目输入到输出运作图,标注修改点,用TODO计划与用户确认
6. **实施修复**：最小化改动
7. **🚨 用户路径验证**：从用户角度验证修复效果
8. **测试验证**：使用 `playwright` 进行回归测试
9. **完成确认**：确认修复效果

---

## 6. 🚨 API集成最佳实践（新增章节）

### 6.1 API集成开发流程

#### 阶段1：API文档研究
```bash
# 必须完成的验证步骤
1. 📖 阅读官方API文档
2. 🔍 识别正确的端点和参数
3. 🧪 使用curl验证端点可用性
4. 📊 理解响应格式和错误码
5. 🔑 确认认证和权限要求
```

#### 阶段2：配置驱动实现
```python
# 提供商配置示例
class ProviderConfig:
    PROVIDERS = {
        "provider_name": {
            "name": "Provider Display Name",
            "implementation_status": "REAL|MOCK|PARTIAL",  # 🔍 必须标识
            "api_base": "https://api.example.com",
            "endpoints": {
                "usage": "/v1/usage",
                "balance": "/v1/balance"
            },
            "headers": lambda key: {"Authorization": f"Bearer {key}"},
            "test_status": {
                "last_tested": "2025-09-14",
                "test_result": "SUCCESS|FAILED",
                "notes": "返回余额信息，非使用量统计"
            }
        }
    }
```

#### 阶段3：透明的Mock实现
```python
# ✅ 正确的Mock实现
async def get_provider_usage_MOCK(provider_name: str) -> Dict:
    """MOCK实现 - 明确告知用户这不是真实数据"""
    return {
        "success": False,
        "error": f"⚠️ {provider_name} API集成尚未实现",
        "is_mock_data": True,
        "implementation_status": "PENDING",
        "contact_info": "请联系开发者实现真实API集成",
        "demo_response": {
            "total_tokens": 12345,
            "cost": 1.23,
            "period": "demo-period"
        }
    }

# ✅ 真实API实现模板
async def get_provider_usage_REAL(provider_name: str, api_key: str) -> Dict:
    """真实API实现"""
    config = ProviderConfig.PROVIDERS.get(provider_name)
    if not config or config["implementation_status"] != "REAL":
        return await get_provider_usage_MOCK(provider_name)

    try:
        # 真实API调用逻辑
        response = await make_api_request(config, api_key)
        return format_real_response(response)
    except Exception as e:
        return {
            "success": False,
            "error": f"API请求失败: {str(e)}",
            "is_real_api_error": True
        }
```

### 6.2 API测试验证清单

#### 开发前验证
- [ ] ✅ API文档已详细阅读
- [ ] ✅ 端点用curl验证成功
- [ ] ✅ 理解所有响应字段含义
- [ ] ✅ 测试了错误场景（无效密钥、权限不足等）

#### 实现中验证
- [ ] ✅ Mock实现明确标识不是真实数据
- [ ] ✅ 真实实现有完整的错误处理
- [ ] ✅ 配置中标注实现状态
- [ ] ✅ 添加详细的调试日志

#### 部署前验证
- [ ] ✅ 用真实API密钥端到端测试
- [ ] ✅ 从用户角度测试完整流程
- [ ] ✅ 文档反映真实实现状态
- [ ] ✅ 用户能清楚区分真实功能和演示功能



---

**最后更新**: 2025-09-14
**维护者**: Claude AI Assistant
**版本历史**:
- V6: 基础MCP工具驱动流程
- V7: 新增真实性验证门禁、API集成最佳实践、开发黄金法则
**核心改进**: 解决Mock数据欺骗用户问题，确保API集成的真实性和透明性
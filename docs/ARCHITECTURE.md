# 项目架构文档

**版本**: v7 (2025-09-14)
**项目**: Finance MCP - 智能金融数据分析系统

---

## 🎯 系统概览

智能金融数据分析系统是一个基于MCP协议的金融数据服务平台，通过多数据源集成和AI大模型分析，为用户提供专业的投资决策支持。

### [v7新增] 双数据源架构愿景
基于MCP协议实现多数据源无缝切换，用户可以根据需求选择Tushare（专业级）或AkShare（免费开源）数据源，确保数据获取的灵活性和可靠性。

### 核心架构图

```mermaid
graph TD
    A[用户输入股票代码] --> B[Fin.py主程序]
    B --> C{数据源选择}

    C -->|选择Tushare| D[FinanceMCP服务器]
    C -->|选择AkShare| E[AkShare-One-MCP服务器]

    D --> F[Tushare API调用]
    E --> G[AkShare库调用]

    F --> H[数据标准化处理]
    G --> H

    H --> I{AI模型分析}
    I -->|优先| J[DeepSeek API]
    I -->|备用| K[DashScope API]

    J --> L[生成分析报告]
    K --> L

    L --> M[保存到output/目录]

    style A fill:#e1f5fe
    style B fill:#f3e5f5
    style C fill:#fff3e0
    style D fill:#e8f5e8
    style E fill:#e8f5e8
    style H fill:#fff8e1
    style I fill:#fce4ec
    style L fill:#f1f8e9
```

---

## 🏗️ [v7新增] 双数据源对比

### 数据源特性对比
| 特性 | FinanceMCP (Tushare) | AkShare-One-MCP |
|------|---------------------|-----------------|
| 数据源 | Tushare Pro API | 多数据源聚合 |
| 费用 | 需要积分/付费 | 完全免费 |
| 数据质量 | 官方标准化 | 开源社区维护 |
| 更新频率 | 实时 | 准实时 |
| 技术指标 | ✅ 支持 | ✅ 支持 |
| API限制 | 有限制 | 相对宽松 |

### 功能对标表
| 功能模块 | FinanceMCP | AkShare-One-MCP | 实现状态 |
|---------|------------|-----------------|----------|
| 股票行情 | ✅ stock_data | ✅ get_hist_data | 对等 |
| 指数数据 | ✅ index_data | ✅ get_index_data | [v7新增] |
| 财经新闻 | ✅ finance_news | ✅ get_finance_news | [v7新增] |
| 公司业绩 | ✅ company_performance | ✅ get_financial_metrics | 对等 |
| 基金数据 | ✅ fund_data | ✅ get_fund_data | [v7新增] |
| 宏观经济 | ✅ macro_econ | ✅ get_macro_data | [v7新增] |
| 可转债 | ✅ convertible_bond | ✅ get_convertible_bond_data | [v7新增] |
| 大宗交易 | ✅ block_trade | ✅ get_block_trade_data | [v7新增] |
| 资金流向 | ✅ money_flow | ✅ get_money_flow_data | [v7新增] |
| 融资融券 | ✅ margin_trade | ✅ get_margin_trade_data | [v7新增] |

---

## 📊 系统组件详解

### 1. 数据源层 (Data Source Layer)

#### 1.1 FinanceMCP服务器
**位置**: `/mcp-servers/FinanceMCP/`
**技术栈**: Node.js + TypeScript + Tushare API

核心工具：
- stock_data: 股票行情数据（支持A股/美股/港股等）
- index_data: 指数数据
- finance_news: 财经新闻
- company_performance: 公司业绩分析
- 其他10+专业工具

#### 1.2 [v7新增] AkShare-One-MCP服务器
**位置**: `/mcp-servers/akshare-one-mcp/`
**技术栈**: Python + FastMCP + AkShare

新增工具（v7版本）：
- get_index_data: 指数历史数据
- get_finance_news: 财经新闻数据
- get_macro_data: 宏观经济数据
- get_fund_data: 基金数据
- get_convertible_bond_data: 可转债数据
- get_block_trade_data: 大宗交易数据
- get_money_flow_data: 资金流向数据
- get_margin_trade_data: 融资融券数据
- get_hot_stocks_data: 热门股票数据

### 2. 数据处理层

#### 2.1 数据标准化
所有数据源输出统一格式：
```json
{
  "success": true,
  "data": [...],
  "source": "tushare|akshare",
  "timestamp": "2025-09-14T10:00:00Z",
  "indicators": {...},
  "count": 100
}
```

#### 2.2 技术指标计算
支持MACD、RSI、KDJ、BOLL、SMA等技术指标计算，两个数据源保持算法一致性。

### 3. AI分析层

优先使用DeepSeek API，备用DashScope API，提供：
- 技术分析
- 基本面分析
- 市场情绪分析

### 4. 应用层

主程序Fin.py提供用户交互入口，自动生成markdown格式的分析报告。
        G --> H[测试验证]
        H --> I[部署发布]
        
        D -.-> C1
        E -.-> C2
        E -.-> C3
        F -.-> C6
        G -.-> C5
        H -.-> C4
        I -.-> C8
    end
    
    subgraph "质量保障体系"
        J[代码质量] --> K[测试覆盖]
        K --> L[安全合规]
        L --> M[可观测性]
        
        J -.-> C5
        K -.-> C4
        M -.-> C9
    end
    
    style C1 fill:#ff6b6b
    style C2 fill:#ff6b6b  
    style C3 fill:#ff6b6b
    style C4 fill:#4ecdc4
    style C5 fill:#4ecdc4
    style C6 fill:#4ecdc4
    style C7 fill:#4ecdc4
    style C8 fill:#95a5a6
    style C9 fill:#95a5a6
    style C10 fill:#95a5a6
```

## 2. MCP工具链架构

### 2.1 工具分层设计

```mermaid
graph LR
    subgraph "交互层 (Interactive Layer)"
        A1[mcp-feedback-enhanced<br/>实时用户反馈]
    end
    
    subgraph "搜索层 (Search Layer)"
        B1[exa<br/>智能网络搜索]
        B2[github<br/>代码搜索]
        B3[web-search<br/>通用搜索]
    end
    
    subgraph "开发层 (Development Layer)"
        C1[git<br/>版本控制]
        C2[filesystem<br/>文件操作]
        C3[shell<br/>命令执行]
        C4[memory<br/>上下文管理]
    end
    
    subgraph "测试层 (Testing Layer)"
        D1[playwright<br/>E2E测试]
        D2[sequential-thinking<br/>逻辑推理]
    end
    
    subgraph "运维层 (Operations Layer)"
        E1[docker<br/>容器管理]
        E2[sqlite<br/>数据管理]
        E3[markdownify<br/>文档转换]
        E4[zotero<br/>文献管理]
    end
    
    A1 --> B1
    A1 --> B2
    B1 --> C1
    B2 --> C1
    B3 --> C1
    C1 --> D1
    C2 --> D1
    C3 --> D1
    D1 --> E1
    C4 --> E2
```

### 2.2 工具调用优先级

```mermaid
pie title MCP工具使用优先级分布
    "高优先级(核心工具)" : 40
    "中优先级(开发工具)" : 35  
    "低优先级(辅助工具)" : 25
```

## 3. 开发工作流架构

### 3.1 完整开发流程

```mermaid
flowchart TD
    A[项目启动] --> B{mcp-feedback-enhanced<br/>确认需求}
    B --> C[技术调研阶段]
    
    subgraph "调研阶段"
        C --> D{exa搜索<br/>最佳实践}
        D --> E{github搜索<br/>开源方案}
        E --> F[技术选型决策]
    end
    
    F --> G[架构设计]
    G --> H{mcp-feedback-enhanced<br/>方案确认}
    H --> I[开发实施]
    
    subgraph "开发阶段"
        I --> J[契约设计<br/>API First]
        J --> K[测试先行<br/>TDD]
        K --> L[最小实现<br/>MVP]
        L --> M{playwright<br/>E2E测试}
        M --> N{git<br/>版本控制}
    end
    
    N --> O[质量检查]
    
    subgraph "质量保障"
        O --> P[Lint检查]
        P --> Q[单元测试]
        Q --> R[集成测试]
        R --> S[安全扫描]
    end
    
    S --> T{mcp-feedback-enhanced<br/>用户验收}
    T --> U[部署发布]
    
    subgraph "部署阶段"
        U --> V{docker<br/>容器化}
        V --> W[监控配置]
        W --> X[文档更新]
    end
    
    X --> Y[项目完成]
    
    style B fill:#ff6b6b
    style D fill:#ff6b6b
    style E fill:#ff6b6b
    style H fill:#ff6b6b
    style M fill:#4ecdc4
    style N fill:#4ecdc4
    style T fill:#ff6b6b
    style V fill:#95a5a6
```

### 3.2 Bug修复流程

```mermaid
flowchart TD
    A[Bug报告] --> B{mcp-feedback-enhanced<br/>问题确认}
    B --> C[问题理解]
    C --> D{exa搜索<br/>相似案例}
    D --> E[根因分析]
    E --> F[解决方案设计]
    F --> G{mcp-feedback-enhanced<br/>方案确认}
    G --> H[修复实施]
    H --> I{git<br/>代码提交}
    I --> J{playwright<br/>回归测试}
    J --> K[修复验证]
    K --> L{mcp-feedback-enhanced<br/>完成确认}
    L --> M[Bug关闭]
    
    style B fill:#ff6b6b
    style D fill:#ff6b6b
    style G fill:#ff6b6b
    style I fill:#4ecdc4
    style J fill:#4ecdc4
    style L fill:#ff6b6b
```

## 4. 数据流架构

### 4.1 信息流向图

```mermaid
graph LR
    subgraph "输入源"
        A1[用户需求]
        A2[代码仓库]
        A3[外部API]
        A4[文档资料]
    end
    
    subgraph "MCP处理层"
        B1[mcp-feedback-enhanced]
        B2[exa + github]
        B3[git + filesystem]
        B4[memory + sqlite]
    end
    
    subgraph "处理引擎"
        C1[Claude AI<br/>核心推理]
        C2[任务规划器]
        C3[质量控制器]
    end
    
    subgraph "输出结果"
        D1[代码实现]
        D2[测试用例]
        D3[文档更新]
        D4[架构决策]
    end
    
    A1 --> B1
    A2 --> B3
    A3 --> B2
    A4 --> B4
    
    B1 --> C1
    B2 --> C1
    B3 --> C2
    B4 --> C3
    
    C1 --> D1
    C2 --> D2
    C3 --> D3
    C1 --> D4
    
    D1 --> E1[playwright测试]
    D2 --> E2[CI/CD流水线]
    D3 --> E3[知识库更新]
    D4 --> E4[ADR记录]
```

## 5. 安全架构

### 5.1 安全边界

```mermaid
graph TB
    subgraph "安全边界"
        A[Claude AI Assistant]
        
        subgraph "受信任区域"
            B1[本地文件系统]
            B2[本地Git仓库]
            B3[本地开发环境]
        end
        
        subgraph "网络边界"
            C1[GitHub API<br/>只读访问]
            C2[Exa搜索API<br/>查询访问]
            C3[外部文档API<br/>读取访问]
        end
        
        subgraph "隔离区域"
            D1[生产环境<br/>禁止直接访问]
            D2[敏感凭证<br/>环境变量保护]
            D3[用户隐私数据<br/>禁止访问]
        end
    end
    
    A --> B1
    A --> B2
    A --> B3
    A -.->|API调用| C1
    A -.->|搜索查询| C2
    A -.->|文档获取| C3
    A -.-x|禁止访问| D1
    A -.-x|禁止读取| D2
    A -.-x|禁止处理| D3
    
    style D1 fill:#ff6b6b
    style D2 fill:#ff6b6b
    style D3 fill:#ff6b6b
```

### 5.2 权限控制矩阵

| MCP工具 | 本地文件 | 网络访问 | 系统命令 | 敏感数据 | 自动审批 |
|---------|----------|----------|----------|----------|----------|
| mcp-feedback-enhanced | ✅ | ❌ | ❌ | ❌ | ✅ |
| exa | ❌ | ✅ | ❌ | ❌ | ✅ |
| github | ❌ | ✅ | ❌ | ❌ | ✅ |
| git | ✅ | ❌ | ✅ | ❌ | ✅ |
| playwright | ✅ | ✅ | ✅ | ❌ | ❌ |
| shell | ✅ | ❌ | ✅ | ❌ | ❌ |
| filesystem | ✅ | ❌ | ❌ | ❌ | ❌ |

## 6. 可观测性架构

### 6.1 监控体系

```mermaid
graph TB
    subgraph "数据收集层"
        A1[应用日志]
        A2[系统指标]
        A3[业务指标]
        A4[用户行为]
    end
    
    subgraph "数据处理层"
        B1[日志聚合]
        B2[指标计算]
        B3[异常检测]
        B4[趋势分析]
    end
    
    subgraph "可视化层"
        C1[实时仪表板]
        C2[告警系统]
        C3[报表生成]
        C4[根因分析]
    end
    
    subgraph "决策层"
        D1[性能优化]
        D2[容量规划]
        D3[故障处理]
        D4[产品改进]
    end
    
    A1 --> B1
    A2 --> B2
    A3 --> B3
    A4 --> B4
    
    B1 --> C1
    B2 --> C2
    B3 --> C3
    B4 --> C4
    
    C1 --> D1
    C2 --> D3
    C3 --> D2
    C4 --> D4
```

## 7. 扩展性设计

### 7.1 插件架构

```mermaid
graph LR
    subgraph "核心系统"
        A[Claude Core Engine]
        B[MCP Protocol Layer]
        C[Plugin Manager]
    end
    
    subgraph "官方插件"
        D1[开发工具套件]
        D2[测试工具套件]
        D3[运维工具套件]
    end
    
    subgraph "第三方插件"
        E1[自定义MCP工具]
        E2[企业内部工具]
        E3[社区贡献工具]
    end
    
    subgraph "插件市场"
        F1[插件仓库]
        F2[版本管理]
        F3[安全审计]
    end
    
    A --> B
    B --> C
    C --> D1
    C --> D2
    C --> D3
    C --> E1
    C --> E2
    C --> E3
    
    E1 --> F1
    E2 --> F2
    E3 --> F3
```

## 8. 部署架构

### 8.1 环境分层

```mermaid
graph TB
    subgraph "开发环境"
        A1[本地开发]
        A2[单元测试]
        A3[代码调试]
    end
    
    subgraph "测试环境"
        B1[集成测试]
        B2[端到端测试]
        B3[性能测试]
    end
    
    subgraph "预发布环境"
        C1[用户验收测试]
        C2[生产数据验证]
        C3[发布演练]
    end
    
    subgraph "生产环境"
        D1[负载均衡]
        D2[微服务集群]
        D3[数据持久化]
        D4[监控告警]
    end
    
    A1 --> B1
    A2 --> B2
    A3 --> B3
    
    B1 --> C1
    B2 --> C2
    B3 --> C3
    
    C1 --> D1
    C2 --> D2
    C3 --> D3
    C3 --> D4
```

---

**文档版本**: 1.0
**最后更新**: 2025-09-13
**维护团队**: Claude AI Development Team
**审核状态**: ✅ 已审核
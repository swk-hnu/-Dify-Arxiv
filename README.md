# ArXIV 学术论文检索助手

基于 Dify AI 工作流的 ArXIV 论文搜索前端应用，输入中文关键词即可自动检索最新学术论文。

## 功能特性

- 🔍 中文关键词输入，AI 自动生成英文检索关键词
- 📄 调用 ArXIV API 获取最新论文
- 📊 展示论文标题、作者、摘要和链接
- 🎨 现代化深色主题 UI，响应式设计
- ⚡ 支持回车搜索和快速关键词标签

## 技术架构

```
用户输入(中文关键词) → LLM生成英文关键词 → 迭代搜索ArXIV → 解析结果 → 前端展示
                              ↓
                     Dify Workflow API
```

- **前端**: 纯 HTML/CSS/JS 单页面应用
- **后端**: [Dify](https://dify.ai) Workflow API
- **数据源**: [ArXIV](https://arxiv.org) 学术论文库
- **AI 模型**: LLM 关键词生成与结果汇总

## 快速开始

### 1. 配置 Dify Workflow

在 Dify 平台创建 Workflow，工作流节点如下：

| 节点 | 说明 |
|------|------|
| 开始 | 输入变量 `keyword`（String） |
| LLM1 | 根据中文关键词生成英文检索关键词 |
| 代码执行 | 提取英文关键词数组 |
| 迭代 | 遍历每个关键词 |
| ArXIV 搜索 | 在迭代内使用 `{{#item#}}` 逐个搜索 |
| LLM2 | 汇总搜索结果 |
| 结束 | 返回论文列表 |

> **注意**: ArXIV 搜索节点设置"错误响应方法"为"忽略错误并继续"，避免单个关键词搜不到导致整个流程中断。

### 2. 获取 API Key

1. 在 Dify 中发布 Workflow
2. 进入「API 访问」页面
3. 复制 API Key

### 3. 修改配置

编辑 `index.html`，替换 API Key：

```javascript
const API_KEY = 'app-你的API密钥';
```

### 4. 运行

直接用浏览器打开 `index.html`，或使用本地服务器：

```bash
python -m http.server 8080
```

访问 `http://localhost:8080`

## API 请求格式

```
POST https://api.dify.ai/v1/workflows/run
Authorization: Bearer {API_KEY}
Content-Type: application/json

{
  "inputs": {
    "keyword": "深度学习"
  },
  "response_mode": "blocking",
  "user": "web-user-{timestamp}"
}
```

## 项目文件

```
.
├── index.html    # 前端页面（包含完整的 CSS/JS）
└── README.md     # 项目说明
```

## 许可证

MIT License

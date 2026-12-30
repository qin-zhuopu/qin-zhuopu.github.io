---
layout: post
title: "CodeBuddy / WorkBuddy 自定义大模型配置指南（附官方文档勘误）"
date: 2026-12-30 09:46:14 +0800
categories: ["技术笔记"]
tags: ["CodeBuddy", "WorkBuddy", "LLM", "配置"]
---

给 AI 编程助手接入自己的模型服务，看起来只是填一个 URL 和 API Key，但真正动手时会发现：官方文档分散在好几个站点，配置文件路径和 JSON 结构在不同版本之间还不一致。这篇文章把配置流程、字段含义和几个容易踩的坑一次讲清楚。

## 一、最快路径：图形界面配置

桌面端进入 **头像 → 设置 → 模型**（部分版本写作「头像 → 系统设置 → 模型」），在自定义模型列表里添加即可，无需手改配置文件：

1. **提供商接入**：从列表选「腾讯云 Token Plan」「Coding Plan」或内置主流厂商预设，URL、模型列表、能力标记会自动填充，只需补 API Key。
2. **本地部署（Ollama）**：选 Ollama，填已安装模型的准确名称，默认地址 `http://localhost:11434/v1/chat/completions`，本机预设无需 API Key。
3. **自定义 / Custom**：服务不在预设列表时，手动填接口地址、API Key、模型名，并按需勾选工具调用、图片输入、推理模式等能力。

保存后建议先点「测试连接」，再用一个简单任务验证工具调用等能力——**测试连接成功只代表接口有响应，不等于模型支持 Agent 所需的全部能力**。

## 二、配置文件到底在哪

这是最容易迷路的一步。不同产品线与不同时期，文档给出的路径并不相同：

| 文档来源 | 给出的配置文件路径 |
|---|---|
| WorkBuddy 用户文档 | `workbuddy/models.json`（未写 `~`，易误解为相对路径） |
| WorkBuddy 用户文档 TIP | `~/.codebuddy/models.json`（旧版兼容路径） |
| WorkBuddy AI 文档 | `~/.workbuddy-ai/models.json`（Windows 为 `%USERPROFILE%\.workbuddy-ai\models.json`） |
| CodeBuddy / 开发者文档 | 用户级 `~/.codebuddy/models.json`；项目级 `<workspace>/.codebuddy/models.json` |

实践结论：**以模型设置页显示的路径为准**。当前 WorkBuddy 桌面端实际读写的是用户主目录下的 `~/.workbuddy/models.json`；老版本通过 `~/.codebuddy/models.json` 写入的模型仍可兼容读取。开发者文档还描述了项目级配置（优先级高于用户级，按 `id` 覆盖、由 `availableModels` 控制下拉可见性），但用户版文档未提及。

## 三、JSON 结构：新旧两代不兼容

如果打算手写配置文件，先确认你的客户端用的是哪一代结构。在一台经历过界面升级的机器上，对比当前配置与升级前备份可以看到明显差异：

**旧结构（CodeBuddy 开发者文档至今仍在描述）**

```json
{
  "models": [
    {
      "id": "my-model",
      "name": "My Model",
      "vendor": "user",
      "url": "https://api.example.com/v1/chat/completions",
      "apiKey": "<your-api-key>",
      "maxInputTokens": 200000,
      "maxOutputTokens": 8192,
      "supportsToolCall": true,
      "supportsImages": true,
      "supportsReasoning": true
    }
  ],
  "availableModels": ["my-model"]
}
```

**新结构（当前桌面端实际格式）**

```json
[
  {
    "id": "my-model",
    "name": "My Model",
    "vendor": "user",
    "url": "https://api.example.com/v1/chat/completions",
    "apiKey": "<your-api-key>",
    "supportsToolCall": true,
    "contextWindow": {
      "supportedLengths": [780000, 390000],
      "defaultLength": 780000
    }
  }
]
```

变化有三处：顶层从对象变成**数组**；`maxInputTokens` / `maxOutputTokens` / `supportsImages` / `supportsReasoning` 换成了 `contextWindow: { supportedLengths, defaultLength }`；`availableModels` 不再单独列出，数组里有哪些模型就展示哪些。照抄开发者文档的老字段，上下文窗口档位很可能读不到。

字段要点：

- `id`：必须是模型服务端接受的 model 参数值，不是自己起的展示名（有些网关用 `vendor/model-name` 形式）。
- `name`：界面展示名，可与 `id` 不同。
- `vendor`：自定义模型填 `user`。
- `url`：OpenAI 兼容 Chat Completions 的完整地址，一般以 `/v1/chat/completions` 结尾。
- `apiKey`：实际密钥明文，不是环境变量名；仅保存在本地，不要提交到公开仓库。
- `supportsToolCall`：执行类任务的关键开关，模型不支持工具调用时务必设为 `false`。
- `contextWindow`：可选档位与默认档位，填更大数值不会扩大模型真实容量。

## 四、自定义协议与 URL 规范化

高级配置里有个「自定义协议」开关，与「自定义 / Custom」接入方式不是一回事，它只控制 URL 处理方式：

- **关闭（默认）**：对地址做规范化，确保路径指向 `/chat/completions`；不同文档对「能否只填 `/v1` 基础地址」的说法不一致，最稳妥的做法是直接填完整地址。
- **开启**：跳过路径校验与自动补全，按填写的完整 URL 发起请求。经过网关或代理层封装、路径非标准时用它。

需要注意：**它不是任意 API 协议转换器**，开启后服务仍需满足 OpenAI 兼容的请求/响应格式，也不会绕过鉴权。

## 五、官方文档里的几处遗漏与矛盾

对照多个官方站点后，以下问题值得提前知道：

| 位置 | 问题 |
|---|---|
| 配置文件路径 | 三份文档给出 `~/.codebuddy/models.json`、`~/.workbuddy-ai/models.json`、`workbuddy/models.json` 三种写法，与当前 `~/.workbuddy/models.json` 不一致 |
| models.json 字段 | 用户版文档既不提供完整 JSON 结构，又在「使用建议」里让用户手动清理 `models.json`；开发者版字段已与当前客户端不匹配 |
| 自定义协议开关 | 关闭时「自动补全」与「url 必须是完整路径」在同一页内自相矛盾，各站点细则不同 |
| 错误码 4100 | 模型配置页写「若仍发出了请求」，错误码页写「请求不会发出」，措辞冲突；两站对触发条件的口径也不同 |
| Ollama 与内网地址 | 通用指南大篇幅推荐 localhost 本地模型，但未提示部分企业/专享版本会拦截指向内网的地址 |
| 计费与数据流向 | 声称「输入直达第三方模型」，但未在同一章节说明辅助任务（提示词增强、标题、摘要、记忆筛选）与联网搜索汇总默认仍走内置模型并可能消耗积分；测试连接也可能产生用量 |
| 内置模型清单 | 多个站点分别停留在 Hy3/GLM-5.2、Hy4 preview/GLM-5.3、Hy4/GLM-5.4 等不同代次，只能以客户端实际展示为准 |

## 六、故障速查

- **模型在下拉列表置灰、带异常图标，提示错误码 4100**：接口地址或 API Key 没填全。点「前往配置」补全并保存即可恢复，无需重启；本机 Ollama 预设不需要 API Key。
- **测试连接失败**：依次核对完整 URL（含 `/v1`）、密钥、模型 `id` 是否为服务端接受的参数值、账户额度与代理设置。
- **能回文本但工具调用不工作**：检查 `supportsToolCall` 及服务端是否兼容工具调用格式，不能只凭「能回复文本」判断可用性。
- **改了 JSON 不生效**：确认改的是设置页显示的那个配置文件，且结构符合当前客户端版本；优先通过界面保存。

## 小结

接入自定义模型的最短路径是：**头像 → 设置 → 模型 → 选提供商预设或自定义 → 补 API Key → 测试连接**。只有需要批量录入、多档位上下文窗口或迁移旧配置时，才直接编辑 `models.json`，并注意新旧结构差异与敏感信息保护。API Key 只留在本地，示例和博客里一律用占位符。

参考文档：[WorkBuddy 模型配置](https://www.workbuddy.cn/docs/workbuddy/From-Beginner-to-Expert-Guide/Function-Description/Model) · [错误码处理说明](https://www.workbuddy.cn/docs/workbuddy/From-Beginner-to-Expert-Guide/Error-Code)


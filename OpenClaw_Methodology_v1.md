# 🦞 OpenClaw 多智能体协作方法论 (v1.0)

**核心哲学**：先单体，后拆分；边界靠配置硬约束，表现靠角色软引导；协作默认传引用，不传全文；失败按链路分层处理；上线必须过评测门。

---

## 一、 十一条方法论总纲

1. **先单体，后拆分**：默认先做单体 baseline。仅在上下文污染、任务并行、工具域过载时拆分。
2. **按上下文边界拆分**：Agent 划分标准是目标、上下文、工具集和输出物的独立性，而非人类岗位名。
3. **四层架构隔离**：
   * **配置层** (`openclaw.json`)：物理隔离与硬约束。
   * **规程层** (`AGENTS.md`)：协作协议与运行逻辑。
   * **风格层** (`SOUL.md`)：价值观与语气。
   * **身份层** (`IDENTITY.md`)：外显锚点。
4. **区分平台事实与团队规范**：明确哪些是 OpenClaw 原生能力，哪些是自定义协议（如 Artifact 引用）。
5. **失败策略分层**：同步链路 `fail-fast`；异步链路有界重试，严禁无限套娃。
6. **安全边界硬化**：明确 `workspace` 仅为目录，`sandbox`（Docker/Wasm）才是真沙箱。
7. **最小授权原则**：工具权限按 Agent 隔离，禁止创建"全能型"风险 Agent。
8. **引用优先 (Ref-First)**：对象超标（如 2KB）仅传递 `Handover Object`，正文留存 workspace。
9. **文件职责清晰**：严格遵守 `AGENTS` (规则)、`SOUL` (风格)、`BOOTSTRAP` (引导) 的文件分工。
10. **路由逻辑分层**：外部渠道由 `bindings` 处理，业务内容路由由内部 Router Agent 或插件处理。
11. **评测驱动上线**：无 sandbox 验收、无 tool policy 验证、无 eval 效果对比，严禁投产。

---

## 二、 核心资产：配置层 (`openclaw.json`)

```json
{
  "agents": {
    "defaults": {
      "sandbox": "docker",
      "subagents": {
        "runTimeoutSeconds": 300,
        "maxConcurrent": 3
      },
      "tools": {
        "deny": ["shell_exec", "fs_delete_root"]
      }
    },
    "list": [
      {
        "name": "RouterAgent",
        "agentDir": "./agents/router",
        "default": true,
        "bindings": [{ "channel": "wechat", "guildId": "ops_group" }]
      }
    ]
  },
  "session": {
    "agentToAgent": {
      "maxPingPongTurns": 10
    }
  }
}
```

---

## 三、 数据面协议：`Handover Object` (Schema)

```json
{
  "title": "OpenClaw Handover Object",
  "type": "object",
  "required": ["ref", "digest", "producer"],
  "properties": {
    "ref": { "type": "string", "description": "URI (如 artifact://data/report.pdf)" },
    "digest": { "type": "string", "description": "内容核心摘要" },
    "checksum": { "type": "string", "description": "SHA-256 校验值" },
    "size_bytes": { "type": "integer" },
    "producer": { "type": "string", "description": "产生该数据的 Agent ID" },
    "ttl_seconds": { "type": "integer", "default": 3600 }
  }
}
```

---

## 四、 规程层：Agent 引导模版

### 📄 `AGENTS.md` (协作宪法)

```markdown
# 协作规程
1. 严禁在 Session 中发送超过 2KB 的正文。
2. 必须封装为标准 `Handover Object` (JSON) 并存入 `workspace/artifacts/`。
3. 若子 Agent 连续失败两次，必须生成 `FAIL_STATE.json` 向上级汇报，严禁死循环。
```

### 📄 `SOUL.md` (灵魂特质)

```markdown
# 灵魂特质
- 风格：极简、严谨、分布式架构师视角。
- 价值观：引用胜于拷贝 (References over Copies)，结构胜于散文。
```

### 📄 `BOOTSTRAP.md` (冷启动引导)

```markdown
# 初始引导
1. 检查 `workspace/artifacts/` 目录是否存在。
2. 运行 `tools.get_system_time` 校准时钟。
3. 同步全局 `AGENTS.md` 协议。
```

---

## 五、 落地 Checklist (上线前必看)

- [ ] `openclaw doctor` 检查环境是否健康？
- [ ] 敏感 Agent 的 `sandbox` 是否已强制开启？
- [ ] `maxPingPongTurns` 是否已配置以防止 Token 熔断？
- [ ] 所有的工具调用是否都在 `tools.allow` 的白名单内？
- [ ] 是否已定义好 `Handover Object` 的存储清理策略？

---

**龙虾专业户 备注**：此文档为团队内部工程规范，请根据实际业务复杂度动态调整阈值。

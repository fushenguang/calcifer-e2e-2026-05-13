---
schema_version: v1
doc_type: change-request-greenfield
last_reviewed: 2026-05-13
refs:
  - vision.md
  - constraints.md
---

## 业务意图

构建一个命令行计算器工具 calc-cli，支持加减乘除四则运算，从命令行参数接受表达式，输出结果到 stdout。供 calcifer Phase-2 干跑 E2E 流水线验证使用（throwaway 项目）。

## 边界

**In scope:**
- Node.js CLI 工具，可通过 node dist/index.js "2 + 3" 调用
- 支持 +, -, *, / 四则运算和括号嵌套
- 除零时输出错误信息并以 exit code 1 退出
- 单文件实现无外部运行时依赖

**Out of scope:**
- GUI 界面
- 变量/函数/科学计算

## 技术栈

| 层级 | 技术 / 工具 | 版本 |
|------|------------|------|
| Runtime | Node.js | >=24 <25 |
| Language | TypeScript | ^5 |
| Test runner | Vitest | ^3 |

## 禁止与必须

- MUST: 所有公开函数有单元测试
- MUST: pnpm test 全通过
- MUST NOT: 引入 eval 或 Function() 执行任意代码

## 接口

```typescript
export function evaluate(expr: string): number;
```

## 模块拆分

- src/index.ts — CLI 入口 + evaluate() 实现
- tests/evaluate.test.ts — 单元测试

## 验收标准

- pnpm test 全通过（至少 5 个测试用例）
- node dist/index.js "2 + 3" 输出 5
- node dist/index.js "10 / 0" exit code 1

## ADR 候选

- ADR-001: 选择 recursive-descent parser 而非 eval

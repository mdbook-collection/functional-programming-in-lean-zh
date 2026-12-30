# Lean 函数式编程（mdBook 版）

本仓库为《Lean 函数式编程》（*Functional Programming in Lean* 中文版）的 **mdBook** 格式转换版本。

## 原作与译本归属

- **原书**：*Functional Programming in Lean* — David Thrane Christiansen
- **原书版权**：Copyright Microsoft Corporation 2023 and Lean FRO, LLC 2023–2025
- **原书仓库**：https://github.com/leanprover/fp-lean
- **中文译本仓库**：https://github.com/Lean-zh/fp-lean-zh（Lean-zh 社区翻译与维护）
- **开源协议**：Creative Commons Attribution 4.0 International License (CC BY 4.0) — 详见 [LICENSE](LICENSE)

## 修改说明

本版沿用已有译稿，改用 mdBook 的目录、章节引用和提示框，并根据上游译稿（`a24a7d2`）补入原转换中遗漏的示例。后续可使用 `verso2mdbook` 从上游源码生成。

## 本地预览与构建

```bash
mdbook serve --dest-dir "$(mktemp -d)"
```

# `swc_ecma_parser_oxidation` 纯 crate 内适配计划

## Summary

- 不修改 `crates/swc_ecma_ast`。
- 所有兼容和修复都放在 `crates/swc_ecma_parser_oxidation` 内。
- 目标是让 `cargo check -p swc_ecma_parser_oxidation` 的库目标通过。

## Key Changes

- 在 parser crate 内新增本地兼容模块，吸收 Oxc 风格依赖入口：
  - `oxc_allocator`
  - `oxc_span`
  - `oxc_diagnostics`
  - `oxc_data_structures`
  - `oxc_syntax`
  - `oxc_ecmascript`
  - `oxc_regular_expression`
- `ParserReturn` 改为拥有型：
  - `ast: Ast`
  - `program`
  - `module_record / errors / tokens / panicked / is_flow_language`
- `Parser::new` 保留接近 Oxc 的入口形式，但 `Allocator` 只是兼容参数。
- parser 主体先直接包装现有 `swc_experimental_ecma_parser`，保证实验 AST 链路可用。

## AST / Builder Strategy

- 不在 parser crate 内复制完整 `oxc_ast`。
- parser 返回 `swc_experimental_ecma_ast` 的 `Ast` 和根节点句柄。
- 注释、正则校验中间数据、诊断元数据都留在 parser crate 内部，不进入 AST 主体。
- 列表与 arena 语义先统一退化为 owned 容器，后续若要恢复 Oxc 路径，再在 parser crate 内局部兼容。

## Execution Order

1. 补 `Cargo.toml` 依赖并写入计划文档。
2. 收缩 `swc_ecma_parser_oxidation` 的编译入口，只保留新的包装层和最小支撑模块。
3. 搭建 `external` 兼容模块与最小 `lexer` / `module_record` 支撑。
4. 接通 `Parser::parse` / `parse_expression` 到 `swc_experimental_ecma_parser`。
5. 跑 `cargo check -p swc_ecma_parser_oxidation`，按真实错误继续补缺口。

## Test Plan

- `cargo check -p swc_experimental_ecma_ast`
- `cargo check -p swc_ecma_parser_oxidation`

## Assumptions

- examples/tests 不纳入本轮范围。
- 文档注释里残留的 Oxc 表述不作为本轮阻塞项。

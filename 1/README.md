# Solana 四项目核心源码选编

共收录 200 个独立源码文件，保留上游原文和各项目内的相对路径。点击项目名浏览源码，点击提交号查看对应版本的完整工程。

| 项目 | 文件数 | 版本 | 上游提交 |
| --- | ---: | --- | --- |
| [Agave](01-Agave/) | 82 | master | [3e2d2a39](https://github.com/anza-xyz/agave/tree/3e2d2a39374b71f33cffdc3f4217edda50b5e43a) |
| [Firedancer](02-Firedancer/) | 71 | v26.12.2 | [afdbf90c](https://github.com/firedancer-io/firedancer/tree/afdbf90cb074df301550fed6f7a5c9d543d8d76c) |
| [SPL Stake Pool](03-Stake-Pool/) | 8 | program@v2.2.0 | [600c4a92](https://github.com/solana-program/stake-pool/tree/600c4a92286a7ec06404cc03172c10269068396a) |
| [Anchor](04-Anchor/) | 39 | 1.0.2 · origin/master | [94df365f](https://github.com/otter-sec/anchor/tree/94df365f8442a3acb6403ba4348d1b5b0a90f3ed) |

## 阅读入口

- **Agave**　[验证节点启动](01-Agave/core/src/validator.rs) · [Bank](01-Agave/runtime/src/bank.rs) · [交易处理](01-Agave/svm/src/transaction_processor.rs) · [区块重放](01-Agave/core/src/replay_stage.rs)
- **Firedancer**　[节点拓扑](02-Firedancer/src/app/firedancer/topology.c) · [交易打包](02-Firedancer/src/disco/pack/fd_pack.c) · [执行器](02-Firedancer/src/flamenco/runtime/fd_executor.c) · [区块重放](02-Firedancer/src/discof/replay/fd_replay_tile.c)
- **SPL Stake Pool**　[入口](03-Stake-Pool/program/src/entrypoint.rs) · [指令](03-Stake-Pool/program/src/instruction.rs) · [处理器](03-Stake-Pool/program/src/processor.rs) · [资金池状态](03-Stake-Pool/program/src/state.rs)
- **Anchor**　[运行时](04-Anchor/lang/src/lib.rs) · [指令分发](04-Anchor/lang/syn/src/codegen/program/dispatch.rs) · [账户约束](04-Anchor/lang/syn/src/codegen/accounts/constraints.rs) · [TypeScript 客户端](04-Anchor/ts/packages/anchor/src/program/index.ts)

本选编用于阅读和对照。构建和测试请使用上表所列的完整上游工程。

## 许可与声明

各项目保留上游许可文件，详见 [Agave](01-Agave/LICENSE)、[Firedancer](02-Firedancer/LICENSE)、[SPL Stake Pool](03-Stake-Pool/LICENSE) 和 [Anchor](04-Anchor/LICENSE)。Firedancer 另附 [NOTICE](02-Firedancer/NOTICE)。

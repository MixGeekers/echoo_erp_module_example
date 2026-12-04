# Echoo 示例模块

本仓库收集可直接参照的 Echoo 示例模块。每个模块目录下的 README 说明它演示什么、如何构建验证，以及改成自有模块时需要替换的内容。

| 模块 | 说明 |
| --- | --- |
| [locale-zh-hant](modules/locale-zh-hant/README.md) | 繁体中文语言包：为部署增加 `zh-Hant` 界面语言 |

## SDK 绑定

模块只通过 owner 的公开 package exports 使用 Root 模块与平台包，不用相对路径进入其他仓库或模块的源码。

1. 在主仓根目录执行 `pnpm launcher sdk export --consumer ../echoo_erp_module_example` 取得 SDK。
2. 在本仓根目录执行 `node <SDK目录>/tools/sdk.mjs use .`。工具把各模块的 `@echoo/*` 依赖改写为指向 `.echoo/sdk/<摘要>/` 副本的 `file:` 依赖，并写入 `echoo.sdk.json` 与 `sdk:check`、`sdk:capture`。
3. `pnpm install`、`pnpm build`、`pnpm test`、`pnpm sdk:check`。

发布经所属模块池接入文件执行，接入文件与凭据不进 Git。

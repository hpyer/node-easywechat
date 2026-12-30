# AGENTS.md

## 项目概览

`node-easywechat`（v3.x，对应 PHP EasyWeChat 6.x）是面向 Node.js（`>=15.6.0`）的微信 TypeScript SDK。该项目有意只提供底层基础原语（认证、`access_token` 管理、服务端回调与加解密、HTTP 客户端等），不内置具体业务 API 的封装。

`src/` 下的主要模块：
- `Core/`：共享基础设施（`Config`、`Encryptor`、`Message`、`Cache/FileCache`、`Http/` 请求响应对象、`HttpClient/` 中的 `AccessTokenAwareClient`、`Mixins/`、`Support/` 加解密与工具函数、`Contracts/`）。
- `OfficialAccount/`：微信公众号（`Application`、`AccessToken`、`Account`、`Config`、`JsApiTicket`、`Message`、`Server`、`Utils`）。
- `MiniApp/`：微信小程序（包含 `Decryptor` 和 `Utils`）。
- `Pay/`：微信支付 v2/v3（`Client`、`Merchant`、`Signature`、`LegacySignature`、`Validator`、`Encryptor`、`Server`、`Utils`）。
- `OpenPlatform/`：微信开放平台（component/authorizer token、`Authorization`、`VerifyTicket`、`Authorizer/MiniApp/`）。
- `Work/`：企业微信（`Encryptor`、`JsApiTicket`、`Server`、`Utils`）。
- `OpenWork/`：企业微信开放平台（`ProviderAccessToken`、`SuiteAccessToken`、`SuiteEncryptor`、`SuiteTicket`、`Authorization`）。
- `Channel/`：视频号（`Application`、`AccessToken`、`Account`、`Message`、`Server`）。
- `Types/`：手写类型声明文件（`global.d.ts`、`shim-axios.d.ts`），构建时原样复制到 `dist/Types/`。
- `index.ts`：公共包入口，导出所有应用类、配置与处理器 `define*` 辅助函数、`CacheInterface`、`ServerRequest`、`PublicKey`、`PrivateKey`、`FormData` 及类型定义。

主要依赖：TypeScript 5.9、`axios` + `axios-retry`、`form-data`、`merge`、`node-socialite`、`qs`、`raw-body`、`xml2js`。

## 环境与安装命令

- 安装依赖：`npm install`（CI 使用 `npm install`；本地也保留了 `pnpm-lock.yaml`）。
- 构建 TypeScript 并复制类型声明：`npm run build`
- 运行完整测试套件：`npm test`

不需要 `.env` 文件、数据库或后台服务。

## 开发流程

`package.json` 中未配置开发服务器或 watch 脚本。标准修改循环：

1. 修改 `src/` 下的 TypeScript 文件。
2. 重新构建：`npm run build`（执行 `rm -rf dist && npx tsc && cp -r src/Types dist/`）。
3. 运行测试：`npm test`。

重要：测试直接从 `dist/`（而非 `src/`）导入编译产物。修改 `src/` 后务必先执行 `npm run build` 再运行测试。

## 测试说明

- 测试框架：Mocha（`mocha`）、Node 内置 `assert`，以及用于模拟 HTTP 请求的 `axios-mock-adapter`。
- 位置与命名：`test/<Module>/<ClassName>.test.js`（扩展名必须为 `.test.js`）。
- 运行全部测试：
  ```bash
  npm test
  ```
  （执行 `npx mocha ./test/ --recursive --extension .test.js`）
- 运行单个测试文件：
  ```bash
  npx mocha ./test/OfficialAccount/Application.test.js
  ```
- 按名称过滤测试：
  ```bash
  npx mocha ./test/ --recursive --extension .test.js --grep "<pattern>"
  ```
- 测试基类：测试套件继承自 `test/BaseTestUnit.js` 中的 `BaseTestUnit`，它会自动注册 `describe(module, ...)` 并提供：
  - `this.assert`（Node 的 `assert`）
  - `this.getMockedHttpClient(client)`（通过 `axios-mock-adapter` 为 `client` 附加 `client.mock(method, url, data)`）
  - `this.getMockedCacheClient()`（内存版 `CacheInterface` mock）
  - `this.createEncryptedMessageRequest(plainMessage, encryptor, query)` / `this.decryptMessage(body, encryptor)`
- 测试夹具（证书、私钥、图片）位于 `test/temp/`。部分测试会在仓库根目录或 `test/temp/` 生成 `*.cache` 文件（`.gitignore` 已忽略 `*.cache`）。
- 完成修改前，确保 `npm run build && npm test` 无错误通过。

## 代码风格规范

- 格式规范（见 `.editorconfig`；仓库未配置 ESLint 或 Prettier）：
  - UTF-8 编码、2 空格缩进、LF 换行、文件末尾保留空行、去除行尾空白。
- TypeScript 编译配置（`tsconfig.json`）：
  - `target: "ES2020"`、`module: "node16"`、`declaration: true`、`allowJs: true`、`esModuleInterop: true`、`forceConsistentCasingInFileNames: true`、`skipLibCheck: false`、`strict: false`。
  - 源码/输出目录：`rootDir: "./src/"`、`outDir: "./dist/"`。
- 模块与 mixin 模式：
  - 模块文件顶部使用 `'use strict';`，通过 `export = ClassName;` 导出单个类（与 `dist/index.js` 的 CommonJS 兼容输出保持一致）。
  - 共享行为通过声明合并 + `src/Core/Support/Utils.ts` 中的 `applyMixins(Target, [...Mixins])` 组合（参考 `src/OfficialAccount/Application.ts`）。
  - 抽象类与接口契约放在各模块的 `Contracts/` 目录下。
- 文档与语言：
  - JSDoc 注释与 README 主要使用中文，新增代码请与周边文件风格保持一致。
- 公共类型：
  - 共享配置项与回调处理器类型在 `src/Types/global.d.ts` 中新增或更新（`npm run build` 会直接复制到 `dist/Types/`）。
  - 新增的公共类、类型或 `define*` 辅助函数需在 `src/index.ts` 中重新导出。

## 构建与发布

- 构建产物：`dist/`（已在 `.gitignore` 中忽略；通过 `.npmignore` 包含在发布的 npm 包中）。
- CI（`.github/workflows/build-3.yml`）：
  - 每次推送到 `3.x` 分支时，在 Node.js `16.x`、`18.x`、`20.x`、`22.x`、`24.x` 上执行。
  - 步骤：`npm install`、`npm run build`、`npm test`。
- 发布流程（`.github/workflows/publish-npm-3.yml`）：
  - 由推送 `v3.*` tag 触发。
  - 在 Node.js 22 上构建与测试，通过 `--provenance --access public` 发布到 npm，从 `CHANGELOG.md` 提取对应版本的更新日志并创建/更新 GitHub Release。
  - 本地发布辅助命令：`npm run release`（`npx package-release`）。

## PR 与提交规范

- 提交信息遵循 Conventional Commits（例如：`fix: ...`、`ci: ...`、`chore(release): v3.x.y`）。
- 遵循 `3.x` 分支约定，不要新增具体业务 API 封装方法（本 SDK 仅封装底层基础原语）。
- 提交前确保 `npm run build` 与 `npm test` 全部通过。
- 行为变更需在 `test/<Module>/` 下同步更新或补充测试。

## 补充说明与注意事项

- **保留既有拼写（兼容现有引用与公共 API）**：
  - `src/Core/Http/Minxins/` 的目录名拼写为 `Minxins`（非 `Mixins`）。
  - `src/index.ts` 中的 `defineOfficeAccountServerHandler` 拼写为 `OfficeAccount`（非 `OfficialAccount`）。在没有主版本/破坏性变更计划前不要重命名。
- **保持 `src/Types` 同步**：`tsc` 仅编译 `src/**/*.ts`，不会自动复制未被直接输出的 `.d.ts` 文件，`npm run build` 依赖 `cp -r src/Types dist/`。
- **缓存默认路径**：`FileCache` 默认将 `.cache` 文件写入 `./`（`process.cwd()`）。在测试中建议传入 `file_cache: { path: './test/temp/' }` 或调用 `app.setCache(this.getMockedCacheClient())`，避免在仓库根目录留下 `.cache` 文件。
- **Node 22+ 弃用警告**：在较新 Node 版本上运行测试会输出 `DEP0169`（`url.parse()`）警告，这是既有现象，不影响测试结果。

# IT Toolbox

简体中文 · [English](README.en.md) | [上游在线工具箱](https://ittool.pp.ua)

开发者常用工具集合，基于 React、Vite、TypeScript、Cloudflare Pages Functions。多数格式化、编码、文本、图片工具可在浏览器运行；网络查询及 AI 功能需要后端，不要把敏感信息提交给这些工具。

## 快速开始

建议 Node.js 22、pnpm 9（packageManager 固定 9.0.0）。

```bash
git clone https://github.com/NornsInteractive/it-toolbox.git
cd it-toolbox
pnpm install
pnpm dev
```

访问 http://localhost:5173，按分类或 Ctrl/Cmd+K 搜索，输入示例数据并查看结果；收藏常用工具、查看历史、切换中英文和主题。在 JSON 格式化工具输入 `{"hello":"world"}` 即可测试本地功能。PWA 可缓存部分资源，联网功能仍需要网络。

调试后端：复制 `wrangler.example.toml` 为本地 `wrangler.toml`，使用自己的测试资源；先 `pnpm build`，再在另一个终端 `pnpm pages:dev`。Vite 将 /api 代理到 127.0.0.1:8788。

```bash
pnpm typecheck
pnpm lint
pnpm build
pnpm preview
```

## 配置与部署

自有 Cloudflare Pages 项目设置：构建 `pnpm build`，输出 `dist`，根目录 /，绑定 `CACHE` (KV)、`AI` (Workers AI)，汇率功能可选运行时 Secret `EXCHANGE_API_KEY`。本地配置文件已忽略，生产使用 Dashboard；不要改动现有绑定或将机密放入前端。AI 输入会传往后端模型，生成的代码/SQL/命令需人工核验；第三方网络工具结果可能变化。部署前核对账户和现有站点，避免直接运行会发布到 `it-toolbox` 项目的 `pnpm deploy`，应先检查独立预览环境。费用以实际用量为准。

## 工具目录与维护

以下为原文档的功能目录和路线图（历史数量、版本不代表每次构建的实际注册数）。实际工具以 `src/registry.ts` 为准。


### 已实现工具（v2.0.0）

#### 格式化

| 工具 | 说明 |
|------|------|
| JSON 格式化 | 格式化、压缩、校验 JSON 数据，支持语法高亮 |
| Markdown 预览 | 实时渲染，支持 GFM、数学公式、代码高亮 |
| YAML ↔ JSON | YAML 与 JSON 格式互转 |
| SQL 格式化 | 格式化和美化 SQL 语句，支持多种数据库方言 |
| XML 格式化 | 格式化、压缩、校验 XML 文档 |
| CSS 格式化 | CSS/SCSS/Less 格式化与压缩 |
| JS/TS 格式化 | JavaScript/TypeScript/JSON5 格式化与压缩 |
| TOML ↔ JSON | TOML 与 JSON 格式互转 |
| CSV 查看器 | CSV 数据可视化查看与转换 |

#### 编码解码

| 工具 | 说明 |
|------|------|
| Base64 编解码 | 文本/文件 Base64/Base64URL 编解码 |
| URL 编解码 | encodeURIComponent/完整 URL 编解码与解析 |
| JWT 解析 | 解析 Header/Payload，高亮过期时间 |
| HTML 实体编解码 | HTML 实体编码与解码 |
| Hex 编解码 | 文本与十六进制互转 |
| Unicode 转换 | 字符与 Unicode 码点互转 |
| 摩斯密码 | 文本与摩斯电码互转 |
| 二进制文本 | 文本与二进制字符串互转 |
| ROT13/Caesar | ROT13 及 Caesar 移位密码 |
| Punycode 转换 | 国际化域名 IDN Punycode 编解码 |
| ASCII 码表 | 完整 ASCII/Unicode 字符查询 |

#### 加密安全

| 工具 | 说明 |
|------|------|
| Hash 计算器 | MD5/SHA-1/SHA-256/SHA-384/SHA-512 哈希计算 |
| AES 加密解密 | AES-GCM 对称加密与解密 |
| RSA 密钥生成 | 生成 RSA 密钥对，导出 PEM 格式 |
| HMAC 计算 | HMAC-SHA256/512 签名计算 |
| Bcrypt 哈希 | Bcrypt 密码哈希与验证 |
| SSH 密钥生成 | 生成 Ed25519/RSA SSH 密钥对 |
| JWT 生成 | 填写 Payload/Header，选择算法生成 Token |
| TLS 证书解析 | 解析 PEM 证书，显示域名/有效期/指纹/SAN |

#### 网络 HTTP

| 工具 | 说明 |
|------|------|
| IP 地址查询 | 查询 IP 地理位置、ASN 信息 |
| DNS 查询 | A/AAAA/MX/TXT/CNAME 记录查询 |
| URL 解析 | 解析 URL 的各个组成部分 |
| HTTP 状态码 | 查询 HTTP 状态码的含义和说明 |
| HTTP 请求头 | 常见请求/响应头说明，安全头建议 |
| MIME 类型 | 文件扩展名与 MIME 类型对照查询 |
| IP 子网计算 | CIDR 计算网络地址/广播地址/主机数 |
| UA 解析 | 解析 User-Agent 字符串，识别浏览器/OS/设备 |
| cURL 转换 | cURL 命令转换为 fetch/axios/Python/Go 代码 |

#### 文本处理

| 工具 | 说明 |
|------|------|
| 命名规范转换 | camelCase/snake_case/kebab-case 等 |
| 占位文本生成 | 英文 Lorem/中文乱数假文 |
| 正则表达式测试 | 实时匹配高亮，分组提取 |
| 文本统计 | 字符数/单词数/行数/阅读时间 |
| 文本 Diff | 对比两段文本的差异，高亮显示 |
| 文本变换 | 去重/排序/反转/去空行等批量操作 |
| 字符串转义 | JS/Python/Java/C 字符串转义与反转义 |
| Cron 表达式解析 | 解析和生成 Cron 表达式 |
| 文本相似度 | 计算两段文本的相似度 |
| 行处理工具 | 排序/去重/随机打乱/提取第N行 |
| JSON 转类型定义 | JSON 一键生成 TypeScript/Go/Python/Kotlin 类型 |

#### 颜色设计

| 工具 | 说明 |
|------|------|
| 颜色选择器 | HEX/RGB/HSL/HSV/CMYK 互转 |
| CSS 渐变生成器 | 可视化生成 CSS 渐变代码 |
| 配色方案生成 | 输入主色生成类比/互补/三角配色方案 |
| WCAG 对比度 | 前景/背景色对比度检测 |
| 色盲模拟 | 模拟 8 种色觉缺陷显示效果 |
| Tailwind 色板 | 完整 Tailwind v3/v4 色板 |
| Box Shadow 生成 | 可视化调整 box-shadow |

#### 时间日期

| 工具 | 说明 |
|------|------|
| 时间戳转换 | Unix 时间戳与日期时间互转 |
| 日期计算器 | 日期加减/两日期差值，工作日计算 |
| 时区转换 | 全球时区对照，多时区同屏显示 |
| 时长格式化 | 秒数与 hh:mm:ss/人话描述互转 |
| 日历生成 | 生成指定年月日历，支持导出 iCal |

#### 生成器

| 工具 | 说明 |
|------|------|
| UUID 生成器 | UUID v4 批量生成 |
| 密码生成器 | 可配置字符集，强度可视化 |
| NanoID 生成器 | 自定义字符集和长度，批量生成 |
| ULID 生成器 | 时间有序唯一 ID |
| MongoDB ObjectID | 生成/解析 ObjectID |
| 假数据生成 | 姓名/邮箱/手机/地址等假数据生成 |
| 二维码生成 | 生成二维码，支持文本、URL、WiFi 等格式 |
| 占位图生成 | 生成指定尺寸/颜色/文字的占位图 |

#### 单位换算

| 工具 | 说明 |
|------|------|
| 进制转换 | 二/八/十/十六进制互转 |
| 汇率换算 | 实时汇率换算，支持 150+ 货币 |

#### AI 增强

| 工具 | 说明 |
|------|------|
| AI 代码解释 | 智能解释代码逻辑 |
| AI 生成正则 | 自然语言生成正则表达式 |
| AI 生成 SQL | 自然语言生成 SQL 语句 |
| AI 代码 Review | 安全漏洞、性能、可读性三维分析 |

#### 图片处理

| 工具 | 说明 |
|------|------|
| 图片压缩 | JPEG/PNG/WebP 图片压缩 |
| 图片格式转换 | 图片格式互转 |
| 图片尺寸调整 | 调整图片尺寸 |
| SVG 优化 | SVG 文件优化压缩 |
| SVG 转 Data URI | SVG 转换为 Data URI |
| Favicon 生成 | 生成网站 Favicon |
| EXIF 读取 | 读取图片 EXIF 信息 |
| 颜色提取 | 从图片中提取主色调 |

#### 开发规范

| 工具 | 说明 |
|------|------|
| .gitignore 生成 | 生成 .gitignore 文件 |
| 许可证生成 | 生成开源许可证文件 |
| README 生成 | 生成 README 文件 |
| Commit 规范 | Conventional Commit 格式化 |
| SemVer 计算 | 语义版本号计算 |
| OpenAPI 查看器 | OpenAPI/Swagger 文档查看 |
| JSON Schema 生成 | JSON 数据生成 Schema |
| Meta 标签生成 | 生成 SEO 友好的 Meta 标签 |

#### JSON 数据工具

| 工具 | 说明 |
|------|------|
| JSONPath 查询 | JSONPath 表达式查询 JSON |
| JSON 转 CSV | JSON 数组转 CSV 格式 |

#### 文本计算工具

| 工具 | 说明 |
|------|------|
| 数学表达式计算 | 复杂数学表达式计算，支持函数、常量、单位换算 |

#### HTML 工具

| 工具 | 说明 |
|------|------|
| HTML 实时预览 | 实时预览 HTML/CSS/JS 代码 |

#### 二维码工具

| 工具 | 说明 |
|------|------|
| 二维码生成 | 生成二维码，支持文本、URL、WiFi 等格式 |
| 二维码识别 | 上传图片或摄像头扫码识别二维码 |

#### 网络 HTTP 工具（补充）

| 工具 | 说明 |
|------|------|
| HTTP API 测试 | 类 Postman 界面，发送 HTTP 请求测试 API |

---


## 开发路线图

根据 [IT-Toolbox-开发路线图-v3.md](./docs/IT-Toolbox-开发路线图-v3.md) 规划：

### Phase 1（已完成 ✅）
- 框架搭建 + 15 个高频工具
- JSON格式化、Base64编解码、URL编解码、JWT解析、UUID生成、Hash计算、密码生成、时间戳转换、命名转换、占位文本、颜色选择器、Markdown预览、正则测试、进制转换、文本统计

### Phase 2（已完成 ✅）
- 核心工具矩阵 + 52 个工具
- 编码全家桶（HTML实体、Hex、Unicode、摩斯密码、二进制、ROT13、Punycode、ASCII表）
- 加密套件（AES、RSA、HMAC、Bcrypt、SSH密钥、JWT生成、证书解析）
- 格式化工具（YAML、XML、SQL、CSS、JS、TOML、CSV）
- 文本处理（Diff、变换、转义、JSON转类型、Cron、行处理、相似度）
- 颜色设计（渐变、配色、对比度、色盲模拟、Tailwind色板、Box Shadow）
- 网络工具（IP查询、DNS、URL解析、HTTP状态码、请求头、MIME、子网计算、cURL转换）
- 时间工具（日期计算、时区转换、时长格式化、日历生成）
- 生成器（NanoID、ULID、ObjectID、假数据、二维码、占位图）

### Phase 3（已完成 ✅）
- 进阶工具 + 51 个工具
- ✅ 图片处理（压缩、格式转换、尺寸调整、SVG优化、Data URI、Favicon、EXIF、取色）
- ✅ 开发规范（.gitignore、许可证、README、Commit规范、SemVer、OpenAPI、JSON Schema）
- ✅ 单位换算扩展（数字单位、数据存储、色彩空间、CSS单位、宽高比、罗马数字、扩展进制）
- ✅ 网络进阶（WHOIS查询、SSL证书检测、HTTP安全头检测、常用端口参考、邮箱格式验证）
- ✅ 数字&数学（质数检测、GCD/LCM计算、浮点数可视化、扩展进制转换）
- ✅ JSON&数据工具扩展（JSON表格视图、JSON深度合并、JSON Schema验证）
- ✅ HTML&CSS工具扩展（CSS clip-path生成、Flexbox生成器）
- ✅ 二维码&条形码（条形码生成）
- ✅ 数据生成&测试（随机JSON生成、SQL测试数据生成、正则从样本生成、文件完整性校验、JWT签名验证、密码强度分析）

### Phase 4（已完成 ✅）
- AI增强工具扩展（12个）
  - AI结构化提取、AI翻译、AI报错解释、AI命名助手、AI生成Mock数据、AI Shell命令生成
  - AI代码解释、AI正则生成、AI SQL生成、AI代码Review、AI生成Schema、AI生成提交信息
- 效率&协作工具（7个）
  - 快捷键系统、环境变量Diff、Changelog生成、JSON-RPC测试、Webhook测试、批量处理模式、工具对比模式
- 前端工具扩展（7个）
  - CSS Grid生成器、CSS动画生成、字体搭配、图标搜索、Sitemap生成、robots.txt生成、.htaccess生成

---


## 代码结构与贡献

`src/tools/` 工具组件和元信息，`src/registry.ts` 注册表，`src/pages/ToolPage.tsx` 懒加载，`packages/core/` 共享逻辑，`functions/api/` Hono API。新增工具在独立分支创建 meta.ts 和 index.tsx、注册及懒加载映射，再提交 PR。详细见：

- [快速开始](docs/QUICKSTART.md)
- [架构设计](docs/ARCHITECTURE.md)
- [API](docs/API.md)
- [部署](docs/DEPLOYMENT.md)
- [更新日志](docs/changelog/)
- [开发路线图](docs/IT-Toolbox-开发路线图-v3.md)

上游 [Zoroaaa/it-toolbox](https://github.com/Zoroaaa/it-toolbox) · [反馈](https://github.com/Zoroaaa/it-toolbox/issues) · [MIT 许可证](LICENSE)（Copyright An）。

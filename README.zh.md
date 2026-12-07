# flop-chat — Technocore DID（.pem）→ Talisman 钱包 JSON

> **作者：** [Soli — X: @solixbt](https://x.com/solixbt)
>
> **其他语言：** [English](README.md) · [فارسی](README.fa.md) · [日本語](README.ja.md)

## 这个工具是用来做什么的

一些 Technocore 聊天机器人的用户之前使用 FLOP 代理 **DID** 和
`identity.pem` 文件进行活动。为了用**同一个身份**继续在 FLOP 测试网上
活动（例如使用水龙头和 FLOP Chat），他们需要把同一个账户导入 **Talisman**
这样的钱包。

这个工具只做这一件事：

```
identity.pem  +  你的 .pem 密码
        ↓  （仅在你的浏览器内）
Polkadot.js 钱包 JSON 文件
        ↓  （在 Talisman 中选择 Import via JSON）
同一个账户，变成 Talisman 钱包
```

这是 **solixbt** 为了让这些用户操作更简单而制作的。

## 使用方法

整个工具就是一个文件 `index.html`，在你自己的电脑上运行：

1. **下载文件** — 打开这个直接链接并保存：
   https://raw.githubusercontent.com/0xsoli/flop-chat/main/index.html

   （右键点击链接 →“链接另存为…”→ 保存为 `index.html`。或者打开仓库
   页面，点击 `index.html`，再点击 **Raw**，然后用 Ctrl+S / Cmd+S
   保存页面。）
2. **检查：** 文件大约 77 KB，使用前可以在任何文本编辑器里打开阅读。
3. **双击 `index.html`。** 它会在浏览器（Chrome、Firefox 或 Edge）中
   打开。不需要注册账号，不需要上传。
4. **下载后甚至不需要联网** — 文件可以离线工作。如果你想更放心，
   打开之前先断开 Wi-Fi，再进行转换。
5. 然后从下面的第 2 步继续操作。

## 使用步骤

1. **打开下载好的 `index.html` 文件。**
2. **上传你的 `identity.pem` 文件**，或把它的文本粘贴到页面中。
   这是创建 DID 时 Technocore 机器人给你的文件。
3. **输入 `.pem` 密码** — 创建 DID 时你自己设置的密码。它只在浏览器内
   用于解密文件。
4. **检查结果。** 页面会显示：
   - 你的 DID，例如 `did:key:z6Mk…`
   - 通用格式的钱包地址，例如 `5Ddk…`
   - Polkadot 格式的同一地址，例如 `12a3…`

   **如果这些与你自己的 DID / 地址不一致，请停下来，不要继续。**
   密码错误或用了另一个 `.pem` 文件都会得到不同的地址。
5. **为 JSON 文件设置一个密码。** 这是一个*新*密码，仅用于钱包备份文件。
   请记住它 — Talisman 之后会要求输入。
6. **下载 JSON 文件。** 这是标准的 Polkadot.js 钱包备份
   （版本 3、ed25519、scrypt + xsalsa20-poly1305）。
7. **导入 Talisman：** Add Account → Import → **Import via JSON** →
   选择下载的文件 → 输入第 5 步设置的 JSON 密码。Talisman 现在应该显示
   同一个 `5Ddk…` 账户。
8. **使用这个账户**（而不是 Talisman 里的其他账户）：
   - 水龙头：https://faucet.flop.network/
   - FLOP Chat：https://chat.flop.network/

## 你的文件不会被保存或发送到任何地方

**使用前请先读这一节 — 这正是公开代码的原因：**

- **没有服务器、没有数据库、没有账号、没有统计。**
  工具只是一个静态文件 `index.html`。
- **你的 `.pem` 文件、密码和种子永远不会离开你的浏览器。**
  不会上传、不会发送到任何服务器、不会保存在任何地方。关闭标签页后
  它们就消失了。
- **什么都不会被保存。** 刷新页面后，需要重新开始。
- 页面需要的加密库（tweetnacl 1.0.3 和 scrypt-js 3.0.1）**内置在
  `index.html` 本身中** — 不从 CDN 加载加密代码，所以即使 CDN 不可用
  也能正常工作。唯一的可选外部请求是 Google Fonts（Vazirmatn 字体）的
  样式表，它不携带你的任何数据，没有它页面也能正常工作。
- **使用前可以阅读全部代码。** 整个工具就是本仓库中的 `index.html` —
  一个文件，约 77 KB。在里面搜索 `fetch(` 或 `XMLHttpRequest`：没有任何
  代码会把你的数据发送到别处。如果你不信任它，请不要使用 — 改用
  Polkadot.js Apps 的手动方法（把 `0x` + 种子作为“Raw seed”，选择
  Edwards/ed25519 粘贴进去，再从那里导出 JSON 备份）。

## 安全规则 — 请务必遵守

- **永远不要把 `.pem` 文件、它的密码、种子或 JSON 密码发给任何人** —
  不管是在聊天中、发给客服，还是发给本仓库的作者。没有任何人需要它们
  来帮助你，本工具也只会在你自己的浏览器内询问它们。
- **请把 `identity.pem` 和下载的 JSON 文件备份在安全的地方，最好离线
  保存。** 如果两个都丢了，账户将无法恢复。
- 导入之前，请把第 4 步显示的 **DID 和地址**与你自己的记录核对。
- 仅支持标准 **PKCS#8** 格式的 `identity.pem`
  （`-----BEGIN ENCRYPTED PRIVATE KEY-----`）。不支持 OpenSSH 格式的
  密钥文件。
- `.pem` 密码错误会报错 — 这是正常的，意思是没有任何内容被解密。

## 仓库中的文件

| 文件 | 说明 |
| ---- | ---- |
| `index.html` | 整个工具。一个文件，完全在浏览器内运行。 |
| `README.md` | 本指南（英文）。 |
| `README.fa.md` | 同一指南（波斯语）。 |
| `README.ja.md` | 同一指南（日语）。 |
| `README.zh.md` | 同一指南（中文）。 |

## 免责声明 — 请阅读

- **本仓库由 [solixbt](https://x.com/solixbt) 制作，目的是让上述步骤
  对用户更简单。它与 FLOP Labs 或 FLOP 团队没有任何关联，也没有得到
  他们的认可、赞助或支持。**
- **本项目仅出于研究和教育目的而制作。** 它不是 FLOP 的官方工具，不
  是钱包，也不是投资建议。
- **使用风险自担。** 本软件按“现状”提供，不作任何保证。作者对因使用
  本工具或本仓库中的说明而造成的资金、代币、密钥、账户或奖励损失
  或任何损害不承担责任。
- 这里的任何内容都不保证你能从 FLOP 或任何人那里获得奖励、凭证、空投
  或分配。测试网的规则、费用和奖励随时可能变化 — 请务必自行查看 FLOP
  官方信息，在花费任何东西之前做好自己的研究（DYOR）。
- 如果本仓库的内容与 FLOP 官方文档冲突，以官方文档为准。

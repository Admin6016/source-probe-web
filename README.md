# 全能签软件源 · 探测解密系统 (GitHub Pages)

识别全能签/轻松签软件源协议类型并解密老版 appstore 加密源。

- 🟢 明文源 → 直接拉取应用列表
- 🔵 老版 `appstore` → 内置 nuosike 密钥流自动 XOR 解密
- 🟣 v1/v2 AES → 标注（需全能签客户端key）
- 🔓 source[...] 链接串 → esign_key XOR 解密出源地址

通过 `https://anynetgate.cn/` 跨域代理拉取源数据。

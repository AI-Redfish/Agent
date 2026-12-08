# 外部文档站抓取需走本机代理

- 内容：本工作空间抓取部分境外文档站时直连失败，需经本机代理。
- 何时读：外部调研、抓取官方文档、curl 报 `http=000` 或 exit 35（SSL connect error）时。
- 适用范围：本机（Windows）网络环境；代理地址可能变化，失效时先探测。
- 来源：2026-12-08 抓取 docs.litellm.ai 实测（LiteLLM 学习会话）。

## 已验证事实

- `docs.litellm.ai`：直连失败（`http=000` / curl exit 35）；走代理成功：
  `curl -s -x http://127.0.0.1:7890 --max-time 60 --retry 2 <url>`
- `github.com`：直连正常，无需代理。
- `raw.githubusercontent.com`：直连不稳定（同批请求时通时不通），失败时重试或改走代理。
- 代理 `127.0.0.1:7890` 本身在跑（git 全局 `http.proxy` 已指向它）；经代理 CONNECT 后偶发 TLS 握手失败，加 `--retry 2` 即可。

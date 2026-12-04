# 智枢 · 智能体实时指挥中心

单文件前端：`index.html`（原生 JS + Canvas 2D，Google Fonts）。

本地预览：

```bash
python3 -m http.server 8765 --bind 127.0.0.1
```

打开 http://127.0.0.1:8765/

官方接口调用方案见 [API.md](./API.md)。默认 `DATA_MODE = "local"`，不请求远端、不创建任务、不写入密钥。

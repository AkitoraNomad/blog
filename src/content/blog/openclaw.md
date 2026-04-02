---
title: "OpenClaw Docker 部署踩坑实录"
description: "OpenClaw Docker 部署踩坑实录"
pubDate: 2026-04-02
---

**环境**：Ubuntu Server (内网环境) + Docker Compose  
**目标**：通过官方 Compose 文件部署 OpenClaw 并通过 Web UI 访问

以下是从拉起容器到最终可用过程中遇到的 5 个坑及解决方案，按遇到顺序整理。

---

## 坑 1：Gateway 启动秒退 —— Missing config

### 现象

```text
openclaw-gateway | Missing config. Run `openclaw setup` or set gateway.mode=local...
openclaw-gateway exited with code 0
```

### 原因

直接 `up -d openclaw-gateway`，但此时 `/srv/runtime/openclaw/` 下还没有 `openclaw.json` 配置文件。Gateway 检测到没配置就优雅退出了。

### 解法

先跑 CLI 容器完成初始化，再启动 Gateway：

```bash
# 1. 交互式初始化
sudo docker compose -f xxx.yaml run --rm openclaw-cli setup

# 2. 初始化完成后再启动 gateway
sudo docker compose -f xxx.yaml up -d openclaw-gateway
```

> **备用方案**：如果只想先把容器跑起来，可以在 compose 的 `command` 里加上 `--allow-unconfigured` 参数跳过检查。

---

## 坑 2：Setup 写入失败 —— EACCES: permission denied

### 现象

在执行 `openclaw-cli setup` 到最后写入配置时报错：

```text
Error: EACCES: permission denied, open '/home/node/.openclaw/openclaw.json.xxx.tmp'
```

### 原因

宿主机上的挂载目录 `/srv/runtime/openclaw` 是用 `sudo mkdir` 创建的，属主是 `root`。而容器内的进程以 `node` 用户（UID 1000）运行，没有写入权限。

### 解法

在宿主机上把目录权限交给容器内的 UID：

```bash
sudo chown -R 1000:1000 /srv/runtime/openclaw

# 如果配了 workspace 也一起改
sudo chown -R 1000:1000 /srv/runtime/openclaw/workspace
```

---

## 坑 3：Web UI 跨域拦截 —— non-loopback Control UI requires allowedOrigins

### 现象

配置文件生成后，Gateway 启动报错：

```text
Gateway failed to start: Error: non-loopback Control UI requires gateway.controlUi.allowedOrigins...
```

### 原因

Compose 默认绑定 `--bind lan`（即 `0.0.0.0`），出于安全考虑，OpenClaw 要求非 loopback 启动时必须显式声明允许哪些前端来源（Origin）访问，防止 CSRF。

### 解法

编辑 `/srv/runtime/openclaw/openclaw.json`，在 `gateway` 下追加配置。内网自用最省事的写法是允许 Host 回退：

```json
{
  "gateway": {
    "controlUi": {
      "dangerouslyAllowHostHeaderOriginFallback": true
    }
  }
}
```

改完后执行：

```bash
docker compose restart openclaw-gateway
```

---

## 坑 4：浏览器安全上下文拦截 —— requires device identity (use HTTPS or localhost secure context)

### 现象

好不容易 Gateway 跑起来了，通过 `http://192.168.x.x:28789` 打开页面，白屏提示上述错误。

### 原因

浏览器的安全策略规定，只有在“安全上下文”（HTTPS 或 localhost）下才允许使用 `crypto.subtle` 等 API。OpenClaw 的 UI 用它来生成设备指纹，内网纯 HTTP 访问直接被浏览器掐断了。这跟服务器配置无关，是浏览器的锅。

### 解法

在内网且没有域名/证书的情况下，最完美的解法是 **SSH 本地端口转发**，把远程端口映射到本机的 localhost：

```bash
# 在你自己的电脑上执行
ssh -L 28789:127.0.0.1:28789 aki@server-local
```

然后在浏览器访问 `http://localhost:28789`，完美绕过，零副作用，不需要改服务器任何配置。

> **备选方案**：强制 Chrome 降级安全策略，启动参数加 `--unsafely-treat-insecure-origin-as-secure="http://192.168.x.x:28789"`，但需要完全关闭浏览器再重开，比较麻烦。

---

## 坑 5：CLI 审批命令找不到 —— unknown command 'approve'

需要手动审批 Agent 的某个操作，拿到 ID 后执行：

```bash
sudo docker compose run --rm openclaw-cli devices list
sudo docker compose run --rm openclaw-cli devices approve 318da9bc-...
```

---

## 总结：内网部署 OpenClaw 的标准 SOP

避开上述所有坑的正确启动顺序应该是：

1. **建目录 & 改权限**：`mkdir -p` 之后务必 `chown -R 1000:1000`
2. **配 .env**：写好 `OPENCLAW_GATEWAY_TOKEN` 和各大厂的 `API_KEY`
3. **跑 Setup**：`docker compose run --rm openclaw-cli setup`
4. **改 Config**：手动在 `openclaw.json` 里加上 `dangerouslyAllowHostHeaderOriginFallback: true`
5. **启 Gateway**：`docker compose up -d openclaw-gateway`
6. **本地访问**：电脑上开 `ssh -L 28789:127.0.0.1:28789`，浏览器打开 `http://localhost:28789`

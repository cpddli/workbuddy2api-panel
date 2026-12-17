# WorkBuddy2API Panel

把腾讯 CodeBuddy 账号变成 OpenAI 兼容 API 的多账号网关，附 Web 管理面板。

## 部署

### 方式一：Docker Compose（推荐）

```bash
# 1. 克隆
git clone https://github.com/cpddli/workbuddy2api-panel.git
cd workbuddy2api-panel

# 2. 准备配置
cp config.example.json config.json
#    按需修改 config.json 里的 api_key（留空则自动生成随机密钥，启动日志打印一次）

# 3. 构建并启动（首次约 1-2 分钟）
docker compose up -d --build

# 4. 健康检查（无可用账号时返回 503）
curl -s http://localhost:7863/healthz
```

启动后打开 `http://<服务器IP>:7863/panel/`，点右上角「添加账号」，浏览器登录 WorkBuddy 账号即可（凭证落盘 `auths/`，热加载进池，无需重启）。

常用运维命令：

```bash
docker compose logs -f     # 跟踪日志
docker compose restart     # 重启
docker compose down        # 停止并移除容器（数据仍在 ./auths 与 ./data）
```

> 登录后若报 `写入 auths/…json.tmp 失败： permission denied`，把挂载目录属主交给容器用户：
> `sudo chown -R 10001:10001 ./auths ./data ./config.json`，或把 `PUID`/`PGID` 写进 `.env`（见 docker-compose.yml 注释）。

### 方式二：单文件二进制（Windows / macOS / Linux，无需 Docker）

```bash
go build -trimpath -ldflags="-s -w" -o wb2api ./cmd/server
./wb2api -config config.json
# 浏览器打开 http://127.0.0.1:7863/panel/
```

首次启动会自动生成 `config.json`（含随机 api_key，日志打印一次）。二进制已内嵌前端资源，只需保证 `auths/` 与 `data/` 目录可写。

### 方式三：Docker 直接运行（免克隆，GHCR 镜像）

```bash
mkdir -p auths data && cp config.example.json config.json
docker run -d --name workbuddy2api \
  -p 7863:7863 -e TZ=Asia/Shanghai \
  -v ./auths:/app/auths -v ./data:/app/data -v ./config.json:/app/config.json \
  ghcr.io/linguo2625469/workbuddy2api-panel:latest
```

> 该镜像由上游仓库发布；如拉取失败或版本不符，请用方式一自行构建。

### 方式四：源码运行（开发调试）

```bash
go build ./...
go test ./...
go run ./cmd/server -config config.json
```

## 卸载

### Docker Compose 部署

```bash
# 1. 停止并移除容器（数据目录保留，见下一步）
docker compose down

# 2. 删除源码与数据（账号凭证、状态、用量记录都在其中，不可恢复）
cd ..
rm -rf workbuddy2api-panel

# 3. 清理残留镜像（可选）
docker image rm workbuddy2api-panel-wb2api
```

### Docker 直接运行（docker run）部署

```bash
docker rm -f workbuddy2api
docker image rm ghcr.io/linguo2625469/workbuddy2api-panel:latest
rm -rf auths data config.json
```

### 单文件 / 源码部署

```bash
# 1. 停止进程（Ctrl+C，或 kill 对应 pid）
# 2. 删除程序与数据目录
rm -rf wb2api auths data config.json
```

> 卸载只影响本机文件与容器；WorkBuddy 账号侧的登录态不受影响。

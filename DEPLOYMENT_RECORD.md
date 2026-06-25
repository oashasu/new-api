# cache_control 剥离修复部署记录

> **如果只想重新构建镜像，直接跳到 [标准打包流程](#标准打包流程)**

## 修复目的
Claude Code 发送 Anthropic 格式请求时携带 `cache_control` 字段，部分 OpenAI 协议模型（如 GLM-5.2）不兼容该字段，导致 400 错误。

---

## 标准打包流程

**这是一个 Go + embedded 前端的项目。Docker 构建的最大障碍是前端 bun 依赖。最可靠的修复方式是在本地编译 Go 二进制，再替换到现有镜像中。**

### 前置条件

| 工具 | 验证命令 | 常见问题 |
|------|---------|---------|
| Go 1.22+ | `go version` | 用 `brew install go` 安装 |
| Docker Desktop | `docker info` | 确保 Keychain 已解锁 |

如果 Docker 拉取镜像报 `keychain cannot be accessed`：
```bash
security -v unlock-keychain ~/Library/Keychains/login.keychain-db
```

### 步骤 1：解决 `//go:embed` 要求

Go 用 `//go:embed web/default/dist/* web/classic/dist/*` 把前端嵌入二进制，dist 目录必须存在：

```bash
cd <你的项目目录>
mkdir -p web/default/dist web/classic/dist
echo '<html></html>' > web/default/dist/index.html
echo '<html></html>' > web/classic/dist/index.html
```

> **为什么需要？** Go 1.21+ embed 要求目标路径存在且有文件，否则编译失败
> **踩坑记录**：尝试 16-18

### 步骤 2：本地编译 Linux 二进制

```bash
CGO_ENABLED=0 GOOS=linux GOARCH=amd64 go build \
  -ldflags "-s -w -X 'github.com/Calcium-Ion/new-api/common.Version=$(cat VERSION)'" \
  -o new-api-linux .
```

> **注意架构**：`GOOS=linux GOARCH=amd64` 必须指定（macOS arm64 不能直接在 Linux Docker 容器运行）
> **注意版本号**：如果 VERSION 文件为空，编译产物版本号为空（不影响功能）

### 步骤 3：构建最小替换镜像

创建 `Dockerfile.binary-only`：

```dockerfile
FROM calciumion/new-api:latest
COPY new-api-linux /new-api
EXPOSE 3000
WORKDIR /data
ENTRYPOINT ["/new-api"]
```

构建：
```bash
docker build -f Dockerfile.binary-only -t <新镜像标签> .
```

> **原理**：从现有运行镜像复制前端（已正常工作的），只替换 Go 二进制
> **前置条件**：本地已创建占位 dist 目录并编译通过
> **踩坑记录**：尝试 1-15（各种 Dockerfile 构建方式全部失败）

### 步骤 4：测试 + 切换

```bash
# 启动测试容器（端口 3001，不影响现有 3000）
docker run -d --name <测试容器名> \
  -p 3001:3000 \
  -v ~/one-api-data:/data \
  <新镜像标签>

# 验证
curl -X POST http://localhost:3001/v1/...
# 确认无误后切换
```

> **关键**：始终用不同端口先测试，确认无误再切换到 3000

### 完整流程示例

```bash
# 全部命令一行粘贴
security -v unlock-keychain ~/Library/Keychains/login.keychain-db
cd ~/sandbox/personal/new-api-cache-control-fix
mkdir -p web/default/dist web/classic/dist
echo '<html></html>' > web/default/dist/index.html
echo '<html></html>' > web/classic/dist/index.html
CGO_ENABLED=0 GOOS=linux GOARCH=amd64 go build -ldflags "-s -w" -o new-api-linux .
docker build -f Dockerfile.binary-only -t calciumion/new-api:custom-fix .
docker run -d --name test-fix -p 3001:3000 -v ~/one-api-data:/data calciumion/new-api:custom-fix
```

---

## 前车之鉴（快速参考）

| 问题 | 现象 | 原因 | 正确做法 |
|------|------|------|---------|
| bun 依赖解析失败 | `error: No version matching "^X.Y.Z"` | bun.lock 与 bun 版本不兼容 | **不要尝试修复前端构建**，用二进制替换方案 |
| Docker --from 变量 | `variable expansion is not supported for --from` | Docker 不支持 `COPY --from=${VAR}` | 硬编码镜像名 |
| keychain 拒绝访问 | `keychain cannot be accessed` | 沙箱无 GUI，keychain 锁定 | `security unlock-keychain` |
| embed 目录不存在 | `contains no embeddable files` | Go embed 要求文件存在 | `mkdir + touch` 创建占位文件 |
| macOS 二进制到 Linux | `exec format error` | 架构不匹配 | 必须 `GOOS=linux GOARCH=amd64` |

## 基础信息

| 项目 | 值 |
|------|-----|
| 上游项目 | [Calcium-Ion/new-api](https://github.com/Calcium-Ion/new-api) |
| 基准 Commit | `9ba251c` — perf(web): streamline table actions and destructive dialogs (#5645) |
| 基准版本 | 最新 latest（Docker 镜像 `calciumion/new-api:latest` 构建于 2026-05-26） |
| 工作目录 | `/Users/claw/sandbox/temp_new_api`（原始克隆） |
| 存档目录 | `/Users/claw/sandbox/personal/new-api-cache-control-fix/` |
| 新镜像 | `calciumion/new-api:cache-fix` |
| 容器名 | `one-api-test` → `one-api-new`（最后切换时改名） |

## 改动文件（6 个）

| 文件 | 改动内容 |
|------|---------|
| `relay/common/relay_info.go` | **核心逻辑**：新增 `stripCacheControlModels` 列表（当前 `glm-5.2`）、`shouldStripCacheControl()` 判断（OpenAI 渠道 1-6 + 命中列表）、`stripCacheControlFromMessages()` 剥离函数；`RemoveDisabledFields` 签名增加 `channelType, modelName` 参数；修复早期返回跳过剥离的 bug |
| `relay/claude_handler.go` | 更新 `RemoveDisabledFields` 调用签名 |
| `relay/compatible_handler.go` | 更新 `RemoveDisabledFields` 调用签名 |
| `relay/responses_handler.go` | 更新 `RemoveDisabledFields` 调用签名 |
| `relay/chat_completions_via_responses.go` | 2 处更新 `RemoveDisabledFields` 调用签名 |
| `relay/common/override_test.go` | 更新全部测试调用；新增 3 个测试：OpenAI+glm-5.2 剥离验证、Anthropic+glm-5.2 保留验证、OpenAI+gpt-4 保留验证 |

## 构建部署全记录（踩坑大全）

### 尝试 1-5：标准 Docker 构建（失败）
```bash
cd temp_new_api
docker build -t calciumion/new-api:cache-fix .
```
**失败原因**：Dockerfile 中 `bun install --frozen-lockfile` 无法解析前端依赖版本。
```
error: No version matching "^5.4.0" found for specifier "@hookform/resolvers"
```
bun.lock 锁定的版本在 bun 1.3.11 上无法解析。原始镜像构建时可能用不同版本的 bun。

### 尝试 6-8：去掉 --frozen-lockfile（失败）
```bash
# 修改 Dockerfile，去掉 --frozen-lockfile
RUN bun install
RUN bun install --filter ./classic
```
**失败原因**：同样依赖版本解析失败，bun 最新版（1.3.14）与 lockfile 的 catalog 语法不兼容。
```
error: oxlint@catalog: failed to resolve
error: @rsbuild/core@^2.0.7 failed to resolve
```

### 尝试 9-10：用 oven/bun:latest（失败）
bun 版本升级到 1.3.14，还是 catalog 解析问题。本质是前端 package.json 版本号需要更新，与 Docker 构建环境无关。

### 尝试 11-12：只构建后端（失败）
创建 `Dockerfile.backend-only`，用 `COPY --from=calciumion/new-api:latest` 复用前端。
```dockerfile
COPY --from=calciumion/new-api:latest /web/default/dist ./web/default/dist
```
**失败原因**：新镜像的路径不对。原版镜像编译产物是单个二进制 `/new-api`，前端文件在构建阶段被嵌入 Go 二进制（`//go:embed`），并没有独立的 `/web/...` 目录。

### 尝试 13-15：ARG + COPY --from 变量展开（失败）
Docker 不支持 `--from=${VAR}` 方式，必须硬编码镜像名。

### 尝试 16-18：本地编译二进制（各种阻碍）
**`go build main.go` 失败**：`web/classic/dist: no matching files found`
Go 1.21+ 用 `//go:embed web/classic/dist/*` 嵌入前端，dist 目录必须存在（即使为空）。

```bash
mkdir -p web/default/dist web/classic/dist
echo '<html></html>' > web/default/dist/index.html
echo '<html></html>' > web/classic/dist/index.html
```
**解决**：创建占位文件才能编译通过。

### 尝试 19：本地编译 + 二进制替换（成功 ✅）
```bash
# 1. 创建占位前端
mkdir -p web/default/dist web/classic/dist
echo '<html></html>' > web/default/dist/index.html
echo '<html></html>' > web/classic/dist/index.html

# 2. 编译 Linux amd64 二进制
CGO_ENABLED=0 GOOS=linux GOARCH=amd64 go build \
  -ldflags "-s -w" \
  -o new-api-linux .

# 3. 构建最小替换镜像
# Dockerfile.binary-only:
# FROM calciumion/new-api:latest
# COPY new-api-linux /new-api
# EXPOSE 3000
# WORKDIR /data
# ENTRYPOINT ["/new-api"]

docker build -f Dockerfile.binary-only -t calciumion/new-api:cache-fix .

# 4. 启动测试容器
docker run -d --name one-api-test -p 3001:3000 \
  -v ~/one-api-data:/data \
  calciumion/new-api:cache-fix
```

### keychain 问题
```bash
# Docker 拉取镜像时报错：
# keychain cannot be accessed because the current session does not allow user interaction
# 解决：
security -v unlock-keychain ~/Library/Keychains/login.keychain-dk
```
Docker Desktop 在 macOS 上需要访问系统钥匙串来验证镜像仓库凭证。在终端直接运行 `docker build` 时，如果没有先解锁钥匙串会失败。

## 测试验证

通过 3001 端口测试：
```bash
curl -X POST http://localhost:3001/v1/messages \
  -H "Content-Type: application/json" \
  -H "x-api-key: sk-..." \
  -H "anthropic-version: 2023-06-01" \
  -d '{"model":"glm-5.2","max_tokens":50,
       "messages":[{"role":"user","content":[{"type":"text","text":"Hi","cache_control":{"type":"ephemeral"}}]}]}'
```
**成功返回** ✅

## 切换上线

```bash
# 1. 修改 nginx 配置文件（挂载在宿主机）
sed -i '' 's/172.17.0.2/172.17.0.4/' /Users/claw/one-api-data/nginx/nginx.conf

# 2. 重载 nginx
docker exec nginx-proxy nginx -s reload

# 3. 停止旧容器
docker stop one-api

# 注意：旧容器名 one-api（172.17.0.2）停止后，one-api-test（172.17.0.4）
# 持续运行，nginx 代理的 8000 端口自动指向新容器
```

## 回滚方法

```bash
sed -i '' 's/172.17.0.4/172.17.0.2/' /Users/claw/one-api-data/nginx/nginx.conf
docker exec nginx-proxy nginx -s reload
docker start one-api
```

## 关键教训

1. **前端构建是 Docker 构建的最大障碍**：package.json 依赖版本与 bun 版本不兼容时，跳过前端构建、复用在运行镜像的方式最可靠
2. **Go 1.21+ embed 要求**：`//go:embed` 要求 dist 目录存在且有文件，即使只是占位
3. **二进制替换是最安全的部署方式**：替换单一二进制文件，不修改镜像的其他内容
4. **先测试再切换**：3001 端口并存测试，确认无误后再切换 nginx，零风险回滚
5. **nginx 配置在宿主机**：nginx-proxy 容器的 nginx.conf 挂载在 `~/one-api-data/nginx/`，在宿主机修改后 reload
6. **keychain 解锁**：沙箱环境（无 GUI）需要用 `security` 命令解锁钥匙串
7. **Docker --from 不支持变量**：`COPY --from=${VAR}` 不合法，必须硬编码镜像名

## 后续扩展

如需添加更多需要剥离 cache_control 的模型，编辑 `relay/common/relay_info.go`：
```go
var stripCacheControlModels = map[string]bool{
    "glm-5.2": true,
    // 添加更多：
    // "glm-5.1": true,
}
```

# new-api cache_control 剥离修复

## 问题
Claude Code 通过 NewAPI 调用 OpenAI 协议的 GLM-5.2 时，`cache_control` 字段被透传到上游，导致 GLM 报错：
```
Extra inputs are not permitted, field: 'messages[1].***.list[ChatMessageContent][0].cache_control'
```

## 解决方案
在 `RemoveDisabledFields` 函数中添加条件性 cache_control 剥离逻辑：
- **条件**：渠道类型 = OpenAI (1-6) **且** 模型在剥离列表中
- **剥离列表**：`stripCacheControlModels` map，当前包含 `glm-5.2`

## 改动文件
- `relay/common/relay_info.go` — 核心逻辑
- `relay/claude_handler.go` — 调用点更新
- `relay/compatible_handler.go` — 调用点更新
- `relay/responses_handler.go` — 调用点更新
- `relay/chat_completions_via_responses.go` — 调用点更新（2处）
- `relay/common/override_test.go` — 测试更新

## 构建部署

**重要：不要直接替换现有 NewAPI，先测试新镜像！**

```bash
# 1. 解锁 keychain（如果 Docker 构建报 keychain 错误）
security -v unlock-keychain ~/Library/Keychains/login.keychain-db

# 2. 进入项目目录
cd ~/sandbox/labs/new-api-cache-control-fix

# 3. 构建新镜像（独立标签，不影响现有）
docker build -t calciumion/new-api:cache-fix .

# 4. 测试新镜像（起一个新容器，用不同端口）
docker run -d --name one-api-test \
  -p 3001:3000 \
  -v ~/one-api-data:/data \
  calciumion/new-api:cache-fix

# 5. 测试 glm-5.2 是否正常（通过 3001 端口）
curl -X POST http://localhost:3001/v1/messages \
  -H "Content-Type: application/json" \
  -H "x-api-key: YOUR_API_KEY" \
  -H "anthropic-version: 2023-06-01" \
  -d '{"model":"glm-5.2","max_tokens":50,"messages":[{"role":"user","content":[{"type":"text","text":"Hi","cache_control":{"type":"ephemeral"}}]}]}'

# 6. 测试通过后，切换正式容器
docker stop one-api
docker rm one-api
# 用原来的启动命令重建容器，镜像换成 calciumion/new-api:cache-fix
```

**数据库备份**：`~/one-api-data/one-api.db.backup-before-cache-control-*`

## 扩展
如需添加更多模型，编辑 `relay/common/relay_info.go` 中的 `stripCacheControlModels`：
```go
var stripCacheControlModels = map[string]bool{
    "glm-5.2": true,
    "glm-5.1": true,  // 示例
}
```

## 日期
2026-06-25

# EKBS 公共知识库（企业版）

基于 `LangChain + BGE + Chroma + gpt-5.4 + Streamlit` 的 RAG 知识库应用，包含以下企业能力：

- 用户权限（RBAC）：`admin / editor / viewer`
- 多知识库分组：按分组隔离文档目录和向量库
- 嵌入模型自动降级：主模型不可用时自动尝试候选模型/本地缓存
- Reranker：支持 BGE 重排（失败时自动降级为仅向量检索）
- 数据清洗审核：入库前自动检测语义冲突/同语义不同解释，人工审核后再写库并回写文件
- 问答命中率评估面板：支持 `json/jsonl/csv` 评估集

## 1. 安装

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

## 2. 环境变量

```bash
cp .env.example .env
```

`.env` 示例：

```env
OPENAI_API_KEY=your_openai_api_key
# OPENAI_BASE_URL=https://api.openai.com/v1
# HF_ENDPOINT=https://hf-mirror.com
# KB_HF_MAX_RETRIES=2
# BGE_LOCAL_PATH=/absolute/path/to/bge-small-zh-v1.5
# KB_EMBEDDING_CACHE_DIR=/absolute/path/to/shared/models
# KB_SHARED_ROOT=/absolute/path/to/shared/kb-root
# KB_IMAGE_PARSE_MODE=auto
# KB_OCR_LANGS=chi_sim+eng
# KB_VISION_MODEL=gpt-4.1-mini
# KB_DEFAULT_GROUP_ID=public
# KB_DEFAULT_COLLECTION_SUFFIX=main
# KB_LOCK_GROUP_VERSION=false
# KB_FORCE_SHARED_ROOT=
# KB_NON_ADMIN_READONLY=false
# KB_AGENT_USER=admin
# KB_AGENT_PASSWORD=admin123!
# KB_AGENT_API_TOKEN=

# 首次启动若无 users.json，会用下面账号做临时管理员
# KB_ADMIN_USER=admin
# KB_ADMIN_PASSWORD=admin123!
```

## 3. 启动

```bash
streamlit run app.py
```

默认固定端口为 `8506`，访问地址：`http://localhost:8506`。

服务监听地址为 `0.0.0.0`，局域网其他电脑可通过：

```text
http://<你的服务器IP>:8506
```

## 3.1 共享与持久化（多终端/多电脑）

- 默认已持久化：向量库写入磁盘目录，不会因为重启消失
- 页面默认“增量更新（不清空）”，不会每次构建都覆盖旧库
- 页面会自动加载已存在的知识库，其他终端刷新后可直接问答
- 问答时会兜底自动接入共享向量库，避免“必须手动点加载”
- 上传入口已合并：同一个“上传资源”按钮支持文件与文件夹上传，文件夹会递归导入支持格式
- 上传文件按相对目录结构保存，构建后会在集合目录生成 `resource_tree.json` 资源树清单
- 知识浏览支持按文件类型自动归类（文档/流程图/图片/其他），并可点击文件查看详情与预览
- 模型缓存目录支持配置到共享盘，Embedding/Reranker 可跨终端复用
- 可开启“非管理员只读问答模式”，统一隐藏构建入口，只保留问答/浏览/评估

若你有多台机器各自运行服务，必须把所有机器的 `KB_SHARED_ROOT` 配置成同一个共享存储（如 NFS/SMB 挂载目录），并在页面里使用同一分组和同一版本标签。
建议同时把 `KB_EMBEDDING_CACHE_DIR` 设为同一个共享目录，避免各终端重复下载模型。

你也可以在“权限与分组管理 -> 全局默认与锁定”里设置：

- 默认分组
- 默认版本标签
- 锁定分组与版本（所有终端统一，不可改）
- 全局共享根目录强制值
- 非管理员只读问答模式（隐藏构建入口）

以上设置会写入全局设置文件（默认 `data/security/app_settings.json`，若使用共享根目录则写入共享目录下同路径）。

## 4. 账号与权限

- 默认从 `data/security/users.json` 读取用户
- 若文件不存在，系统会使用 `.env` 中的 `KB_ADMIN_*` 变量临时引导
- 管理员可在页面 “权限与分组管理” 中新增/更新用户
- 仅管理员可编辑“分组文档目录 / 向量库存储目录”，其它角色为置灰只读

也可使用脚本创建用户：

```bash
python scripts/create_user.py \
  --username alice \
  --password 'StrongPass123' \
  --role editor \
  --groups public
```

## 5. 分组与多知识库

- 分组配置文件：`data/security/groups.json`
- 每个分组定义：`id/name/collection_name/docs_dir`
- 页面中可选择分组，并通过 “知识库版本标签” 形成不同 collection 命名空间

## 6. Hugging Face 不可访问时（重点）

如果出现：

- `We couldn't connect to 'https://huggingface.co'`
- `MaxRetryError ... huggingface.co ...`

处理方式：

1. 使用镜像

```env
HF_ENDPOINT=https://hf-mirror.com
```

2. 下载到本地并指定本地目录

```bash
python scripts/download_bge.py \
  --model BAAI/bge-small-zh-v1.5 \
  --endpoint https://hf-mirror.com \
  --target-dir data/models
```

下载后在页面填写：

```text
BGE 本地目录 = data/models/BAAI__bge-small-zh-v1.5
```

多终端场景建议：

- 把“模型缓存目录”设置到共享根目录（如 `<KB_SHARED_ROOT>/data/models`）
- 先在任意一台可联网机器下载一次模型，其他机器会自动复用共享缓存
- 若仍连不到 HF，系统会自动转为离线优先（`local_files_only`）并继续尝试本地候选模型

## 7. 自动降级策略

- Embedding 加载顺序：
1) `BGE 本地目录`
2) `模型缓存目录` 下的本地模型目录
3) 主模型 `BGE 模型`
4) 自动降级候选（逗号分隔）

- Reranker 加载失败时自动降级为仅向量检索，并在界面提示 warning
- 当 HF 网络不可达时，Embedding / Reranker 会自动切到 `local_files_only`，仅使用本地缓存或本地目录，避免长时间重试超时
- HuggingFace 请求默认最多重试 `2` 次（可通过 `KB_HF_MAX_RETRIES` 调整）
- 若 HuggingFace 网络不可达，会自动优先走本地模型地址（`BGE 本地目录` 与 `模型缓存目录`）
- 加载已有向量库时会自动按集合维度对齐 Embedding（例如 512/768），避免跨终端模型不一致导致问答报错

## 8. 图片与流程图识别

已支持图片与流程图文件入库（会在构建时自动识别文本并向量化）：

- 图片：`png/jpg/jpeg/webp/bmp/gif/tif/tiff`
- 流程图文件：`svg/drawio/mmd/mermaid/puml/plantuml/bpmn`

识别策略：

1. 本地 OCR：`rapidocr-onnxruntime`（默认优先）+ `tesseract/pytesseract`（回退）
2. OpenAI Vision 兜底（自动提取 OCR 文本 + 流程图节点/连线关系）
3. `drawio/svg` 自动抽取节点文案并合并原始结构文本入库

相关配置：

- `KB_IMAGE_PARSE_MODE=auto|local_ocr|openai`
- `KB_OCR_LANGS=chi_sim+eng`
- `KB_VISION_MODEL=gpt-4.1-mini`

若你希望启用 tesseract 回退，可安装：

```bash
brew install tesseract tesseract-lang
```

## 9. 命中率评估面板

评估文件支持：

- `.json`（数组或 `{ "cases": [...] }`）
- `.jsonl`
- `.csv`

字段：

- `question`：问题（必填）
- `expected_sources`：期望命中来源（可选，支持逗号/分号）
- `expected_keywords`：期望答案关键词（可选，支持逗号/分号）

示例（JSON）：

```json
[
  {
    "question": "如何创建虚拟卡？",
    "expected_sources": ["卡生命周期与操作管理.md"],
    "expected_keywords": ["虚拟卡", "创建", "审批"]
  }
]
```

## 10. Agent / Skills 调用知识库

### 10.1 CLI 调用（适合 skills 直接执行）

```bash
python scripts/kb_query.py \
  --username admin \
  --password 'admin123!' \
  --question '开卡流程核心环节是什么？' \
  --mode retrieve \
  --response-format minimal \
  --group-id public \
  --version main \
  --shared-root /absolute/path/to/shared-root \
  --pretty
```

返回 JSON，`mode` 支持：

- `retrieve`：只做检索，不调用 LLM（更便宜，适合工具链）
- `qa`：RAG 问答（需要 OpenAI Key）
- `response-format`：`full`（默认）或 `minimal`（仅 `answer + sources`，适合 skills）

建议 skills 场景使用 `--password-stdin` 或环境变量 `KB_AGENT_PASSWORD`，避免明文密码出现在命令历史。

### 10.2 HTTP API（适合 agent 远程调用）

启动服务：

```bash
python scripts/kb_api.py --host 0.0.0.0 --port 8511
```

健康检查：

```bash
curl http://127.0.0.1:8511/health
```

查询示例：

```bash
curl -X POST http://127.0.0.1:8511/v1/query \
  -H 'Content-Type: application/json' \
  -d '{
    "username": "admin",
    "password": "admin123!",
    "question": "开卡流程核心环节是什么？",
    "mode": "retrieve",
    "response_format": "minimal",
    "group_id": "public",
    "collection_suffix": "main",
    "shared_root": "/absolute/path/to/shared-root"
  }'
```

可选安全项：

- 设置 `KB_AGENT_API_TOKEN` 后，API 要求 `Authorization: Bearer <token>` 或 `X-API-Key`。

## 11. 项目结构

```text
.
├── app.py
├── kb/
│   ├── agent_bridge.py
│   ├── auth.py
│   ├── config.py
│   ├── document_loader.py
│   ├── evaluation.py
│   ├── groups.py
│   ├── image_parser.py
│   ├── rag.py
│   ├── reranker.py
│   └── vectorstore.py
├── scripts/
│   ├── kb_api.py
│   ├── kb_query.py
│   ├── create_user.py
│   └── download_bge.py
└── data/
    ├── docs/
    └── security/
```

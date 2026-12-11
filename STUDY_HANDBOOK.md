# SGLang 学习与开源贡献操作手册（Colab L4 + VS Code 版）

> 本手册基于个人 Fork 仓库 **`https://github.com/lxz2677/sglang`** 的 **`study-v1.0.0`** 分支（固定基于稳定里程碑 tag **`v1.0.0`**）编写，同时包含日常学习流程与向官方 `sgl-project/sglang` 提交 PR 的完整规范。

---

## 一、环境架构与日常开/关机操作手册

### 1.1 资产与目录分工（记住“什么存在哪”）

| 组件 | 位置 | 是否持久 | 用途 |
| :--- | :--- | :---: | :--- |
| **代码与学习笔记** | GitHub Fork `lxz2677/sglang`（`study-v1.0.0` 分支） | ✅ 持久 | 存放你的源码注释、实验脚本、学习笔记；`upstream` 指向官方 `sgl-project/sglang` |
| **模型权重 & 恢复脚本** | Google Drive `/content/drive/MyDrive/colab_sglang/` | ✅ 持久 | 仅放 `hf_cache/`（`HF_HOME` 缓存权重）和 `setup.sh`（一键重装环境） |
| **工作树与虚拟环境** | 远端本地盘 `/content/sglang` & `/content/.venv` | ❌ `colab stop` 后清空 | 本地 SSD 读写快；`/content/.venv`（Python 3.12 + `torch 2.14.1+cu130`）以可编辑模式挂载 `/content/sglang/python` |
| **VS Code 调试配置** | `/content/sglang/.vscode/`（已写入 `.git/info/exclude`） | ♻️ `setup.sh` 自动重建 | 含 `settings.json` 与 `launch.json`，不会污染 `git status` |
| **本地 SSH 配置** | Mac `~/.ssh/config`（`Host colab-l4`） | ✅ 本机持久 | 已开启 `ForwardAgent yes`，VS Code `remote.SSH.connectTimeout` 已设为 `60` |

---

### 1.2 日常开机与恢复流程（每次停表后重开按这 3 步）

1. **在 VS Code 连接 L4**：
   - 按 `Cmd+Shift+P` → 选择 **`Remote-SSH: Connect to Host...`** → 选择 **`colab-l4`**。
   - 若远端正在冷启动首次连接偶发超时，直接点 **Retry**；连接后在 VS Code 打开文件夹 **`/content/sglang`**。
   - 也可以先在 Mac 终端提前拉起机器再连 VS Code：
     ```bash
     colab new -s l4-dev --gpu L4
     ```
2. **在 Mac 本地终端挂载 Google Drive**：
   ```bash
   colab drivemount -s l4-dev
   ```
   浏览器弹窗选择与你 **Google AI Ultra** 相同的账号授权后，回终端按回车完成挂载（挂在远端 `/content/drive/MyDrive`）。
3. **在 VS Code 远端终端一键恢复环境**：
   ```bash
   bash /content/drive/MyDrive/colab_sglang/setup.sh
   ```
   `setup.sh` 会自动完成：写入 `~/.bashrc` 环境变量（`CUDA_HOME`、`PATH`、`HF_HOME`）→ 从你的 Fork 克隆 `study-v1.0.0`（或复用已有目录）→ 校验 `origin` / `upstream` → 安装 Rust 工具链（如缺失）与 Python 3.12 `/content/.venv` → `uv pip install -e /content/sglang/python` → 重建 `.vscode` 调试配置 → 验证 L4 GPU 与 `sglang.__file__`。

---

### 1.3 查看计算单元余额与消耗速率

在 **Mac 本地终端** 随时运行：

```bash
# 查看剩余计算单元与当前每小时消耗速率
colab usage

# 查看当前活跃会话列表与硬件型号
colab sessions
```

*(你当前 L4 速率约为 `2.73` 计算单元/小时；如果只是开着机器没跑实验，依然会按小时扣费。)*

---

### 1.4 VS Code 断点调试方法

已为你预置 `.vscode/launch.json`（均开启 `"subProcess": true` 与 `"justMyCode": false`，可穿透 SGLang 多进程与框架源码）：

1. **调试单测或独立 `.py` 脚本**（最推荐起步用）：
   - 在源码（如 `python/sglang/srt/mem_cache/radix_cache.py`）打好断点；
   - 切换到测试文件（如 `test/registered/unit/mem_cache/test_radix_cache_unit.py`），按 **`F5`** 选择 **`Python: Current File`**。
2. **调试完整推理服务端**：
   - 在 `scheduler.py` / `tp_worker.py` / `radix_cache.py` 打断点；
   - 按 **`F5`** 选择 **`SGLang: Launch Server (Qwen2.5-0.5B, no CUDA graph)`**；
   - 等终端输出 `The server is fired up and ready to roll!` 后，另开一个远端终端发请求即可触发断点。

---

### 1.5 保存代码（免密 `git push`）与关机停表

因为 `Host colab-l4` 开启了 `ForwardAgent yes`，你在远端 `git push` 会直接通过 Mac 本机的 `ssh-agent` 签名，**私钥不会落盘到 Colab 临时虚拟机**：

```bash
# 1. 在远端 /content/sglang 终端保存你的笔记与改动
cd /content/sglang
git status
git add -A
git commit -m "notes: record RadixCache reading notes"
git push
```

```bash
# 2. 调试结束准备休息时，务必在 Mac 本地终端停机停表！
colab stop -s l4-dev

# 停完后可再确认一眼没有残留活跃会话
colab sessions
```

> ⚠️ **注意**：仅仅关掉 VS Code 窗口**不会**停止 Colab 运行时，必须执行 `colab stop -s l4-dev` 才会停止扣计算单元。

---

### 1.6 常见排错指南

| 现象 | 原因 | 解决办法 |
| :--- | :--- | :--- |
| **`git push` 报错 `Permission denied (publickey)`** | ① 本机 `ssh-agent` 未加载 GitHub 密钥；② 当前 VS Code 窗口是在加 `ForwardAgent yes` 之前打开的 | ① Mac 终端运行：`ssh-add --apple-use-keychain ~/.ssh/id_ed25519_hedgy`<br>② 在 VS Code 按 `Cmd+Shift+P` 执行 **`Developer: Reload Window`**（或重连 `colab-l4`），再验证 `ssh -T git@github.com` 看到 `Hi lxz2677!` |
| **`colab ssh` 报错 `HTTP 429`（并发连接满或死连接残留）** | Colab 单台虚拟机最多允许 5 个并发 SSH 会话，异常断线后旧连接可能未立刻释放 | Mac 终端先清掉残留连接：`colab ssh -s l4-dev --force -- true`（或直接 `colab stop -s l4-dev` 重建） |
| **首次连 `colab-l4` 弹出超时** | 全新申请 L4 冷启动超过默认等待时间 | 直接点 **Retry**；如需延长时间可调大 VS Code 设置 `remote.SSH.connectTimeout`（当前已设为 `60`） |
| **`HF_HOME` 没生效或权重下到了系统盘** | 未跑 `setup.sh` 或新开的非登录 shell 未读取 `~/.bashrc` 顶部 | 确认执行过 `bash /content/drive/MyDrive/colab_sglang/setup.sh`，并用 `echo $HF_HOME` 检查输出是否为 `/content/drive/MyDrive/colab_sglang/hf_cache` |

---

## 二、SGLang `v1.0.0` 五阶段源码精读路线

建议遵循 **“先跑通最小闭环 → 从纯算法数据结构切入 → 再走通多进程调度 → 最后下沉到 GPU 执行与进阶特性”** 的顺序，避免一上来被几百个文件淹没。

### 阶段 0：环境冒烟与最小闭环（已完成第 1 站）

1. **无模型纯单测（1 秒级，验证 RadixCache）**：
   ```bash
   /content/.venv/bin/python /content/sglang/test/registered/unit/mem_cache/test_radix_cache_unit.py
   # 或按关键字跑单个用例：
   /content/.venv/bin/python -m pytest /content/sglang/test/registered/unit/mem_cache/test_radix_cache_unit.py -k test_insert -v
   ```
2. **最小离线推理（验证 L4 + 下载 `Qwen2.5-0.5B-Instruct` 到 Drive 缓存）**：
   ```bash
   /content/.venv/bin/python /content/sglang/examples/runtime/engine/offline_batch_inference.py \
     --model-path Qwen/Qwen2.5-0.5B-Instruct \
     --disable-cuda-graph \
     --mem-fraction-static 0.5
   ```
3. **完整在线服务 + 验证前缀缓存命中**：
   - 按 `F5` 启动 `SGLang: Launch Server (Qwen2.5-0.5B, no CUDA graph)`；
   - 用同一段长 `system` prompt 连续发两次请求，对比服务端日志或返回中的 `cached_tokens`：
     ```bash
     curl -s http://127.0.0.1:30000/v1/chat/completions \
       -H "Content-Type: application/json" \
       -d '{
         "model": "Qwen/Qwen2.5-0.5B-Instruct",
         "messages": [
           {"role": "system", "content": "You are an AI Infra assistant explaining LLM serving engines."},
           {"role": "user", "content": "Explain KV cache in one sentence."}
         ],
         "max_tokens": 64
       }'
     ```

---

### 阶段 1：核心基石 —— `RadixCache` 与 KV Cache 显存池（最推荐第 1 块深读）

**学习目标**：看懂 SGLang 如何在 CPU 端用前缀树索引 GPU 显存槽位，并配合引用计数实现“共享复用 + LRU 淘汰”。

- **必读文件（按推荐顺序）**：
  1. `python/sglang/srt/mem_cache/README.md`（先看模块总览）
  2. `python/sglang/srt/mem_cache/base_prefix_cache.py`（前缀缓存抽象接口：`MatchPrefixParams`、`InsertParams`、`EvictParams`）
  3. `python/sglang/srt/mem_cache/radix_cache.py`（核心：`TreeNode`、`RadixKey`、`match_prefix`、`_split_node`、`insert`、`evict`、`inc_lock_ref` / `dec_lock_ref`）
  4. `python/sglang/srt/mem_cache/evict_policy.py`（LRU 等淘汰策略）
  5. `python/sglang/srt/mem_cache/allocator/token.py` 与 `python/sglang/srt/mem_cache/memory_pool.py`（请求到 token 槽位映射 `req_to_token_pool` 与 KV Cache 物理存储池）
  6. *进阶拓展*：`python/sglang/srt/mem_cache/unified_radix_cache.py`
- **带着这 3 个问题去断点单步**：
  1. 当新请求只匹配某条树边的一半前缀时，`_split_node` 如何把旧节点一分为二并维护父子指针与 `lock_ref`？
  2. 为什么节点被正在跑的请求锁住（`lock_ref > 0`）时不能被 `evict`，请求结束减锁后何时才有资格进可淘汰集合？
  3. 页对齐（`page_size > 1`）时，前缀匹配截断为什么必须向下对齐到页边界？

---

### 阶段 2：请求全链路与调度核心 —— `TokenizerManager` → `Scheduler` → `DetokenizerManager`

**学习目标**：看懂一个 HTTP/Engine 请求如何跨越 ZMQ 多进程管道，在 `Scheduler` 的事件循环里完成“排队、前缀感知排序、Chunked Prefill 混批、Overlap 重叠调度”。

- **必读文件（按数据流顺序）**：
  1. `python/sglang/srt/entrypoints/http_server.py` 与 `python/sglang/srt/entrypoints/engine.py`（在线 HTTP 服务入口 & `sgl.Engine` 入口）
  2. `python/sglang/srt/managers/io_struct.py`（进程间通信数据结构：`GenerateReqInput`、`TokenizedGenerateReqInput`、`BatchTokenIDOutput`）
  3. `python/sglang/srt/managers/tokenizer_manager.py`（接请求、分词、发送给 Scheduler、异步收结果）
  4. `python/sglang/srt/managers/scheduler.py`（**引擎心脏**：重点看 `event_loop_normal`、`event_loop_overlap`、`get_next_batch_to_run`、`process_batch_result`）
  5. `python/sglang/srt/managers/schedule_policy.py`（等待队列优先级：`LPM` 最长前缀匹配优先、`FCFS` 等）
  6. `python/sglang/srt/managers/schedule_batch.py`（`Req` 与 `ScheduleBatch` 状态机：`init_next_round_input`、Chunked Prefill 切分、Decode 步进）
  7. `python/sglang/srt/managers/detokenizer_manager.py`（增量反分词输出文本）
- **带着这 3 个问题去断点单步**：
  1. 在 `get_next_batch_to_run()` 中，Waiting Queue 里的 Prefill 请求和 Running Batch 里的 Decode 请求是如何被塞进同一个混合 Batch（Chunked Prefill）的？
  2. `event_loop_overlap` 是如何在 GPU 还在跑第 $N$ 步前向传播时，提前在 CPU 上准备第 $N+1$ 步的 Batch 元数据的？
  3. 如果第 $N$ 步中某个请求突然吐出 `<eos>` 提前结束，Overlap 模式下多算出来的第 $N+1$ 步结果怎么被安全丢弃并回滚状态？

---

### 阶段 3：模型执行层 —— `TpModelWorker` → `ModelRunner` → Attention 后端与 CUDA Graph

**学习目标**：看懂调度器拼出来的抽象 Batch，如何变成 GPU Tensor、经过 FlashInfer / FlashAttention 与 CUDA Graph 算出下一个 token logits。

- **必读文件（按调用栈向下）**：
  1. `python/sglang/srt/managers/tp_worker.py`（`TpModelWorker`：接收 `ModelWorkerBatch`、管理 `RadixCache` 与显存池交互、调用 `ModelRunner`）
  2. `python/sglang/srt/model_executor/forward_batch_info.py` 与 `forward_mode.py`（`ForwardBatch`、`ForwardMode`：`EXTEND` / `DECODE` / `MIXED`）
  3. `python/sglang/srt/model_executor/model_runner.py`（加载权重、初始化 KV Pool、选择 Attention Backend、执行 `forward` 与 `sample`）
  4. `python/sglang/srt/model_executor/cuda_graph_config.py`（CUDA Graph 捕获的 Batch Size 档位与条件）
  5. `python/sglang/srt/layers/attention/base_attn_backend.py`、`flashinfer_backend.py`、`flashattention_backend.py`（Attention 后端抽象及 `init_forward_metadata` / `forward_extend` / `forward_decode`）
  6. `python/sglang/srt/models/` 下挑 1 个熟悉模型（如 `qwen2.py`）对照看 `RadixAttention` 层如何接入模型前向。

---

### 阶段 4：进阶专题（按兴趣挑读）

- **结构化输出（Constrained Decoding）**：`python/sglang/srt/constrained/`（配合 XGrammar / llguidance 掩码采样）
- **投机解码（Speculative Decoding）**：`python/sglang/srt/speculative/`
- **PD 分离（Prefill-Decode Disaggregation）**：`python/sglang/srt/disaggregation/`
- **Multi-LoRA**：`python/sglang/srt/lora/`
- **压测与性能剖析**：参考 `docs/docs/developer_guide/bench_serving.mdx` 与 `docs/docs/developer_guide/benchmark_and_profiling.mdx`

---

### 学习笔记沉淀规范（建议留在 `study-v1.0.0` 分支）

建议直接在仓库根目录建一个 `study_notes/` 目录专门记个人笔记（因为只留在 `study-v1.0.0` 分支，不会影响以后从 `upstream/main` 切干净分支提 PR）：

```text
/content/sglang/study_notes/
├── 01_radix_cache.md      # 阶段 1 笔记：调用栈、数据结构图、调试发现
├── 02_scheduler.md        # 阶段 2 笔记：事件循环与 Overlap 时序
└── 03_model_runner.md     # 阶段 3 笔记：ForwardBatch 与 Attention 后端
```

每次读完一个模块，在笔记里记下 **核心类图/调用链路 + 关键断点截图或日志 + 未解疑问**，然后 `git add study_notes/ && git commit && git push` 即可永久保存在你的 Fork。

---

## 三、向官方 `sgl-project/sglang` 贡献代码标准流程

### 3.1 分支隔离铁律（千万别混！）

1. **绝对不要**直接往 `main` 分支提交代码（仓库的 `.pre-commit-config.yaml` 配了 `no-commit-to-branch` 钩子会直接拦截）；
2. **绝对不要**从 `study-v1.0.0` 直接往官方提 PR（否则会把你的个人笔记、`STUDY_HANDBOOK.md` 和过时 commit 全带进 PR）；
3. **正确姿势**：每个 PR 都必须从最新的 **`upstream/main`** 切一个干净的新分支开发：

```bash
cd /content/sglang
git fetch upstream
git checkout -b fix/radix-cache-typo upstream/main
```

*(提示：如果你只是修改文档/纯 CPU 单测/小 bug，从 `upstream/main` 切分支后直接测试；只有涉及 C++/Rust/CUDA 源码改动时才需要用 `uv pip install -e /content/sglang/python` 重新编译对应扩展。)*

---

### 3.2 适合新人的 3 类稳妥切入点

1. **文档改进（`docs/docs/`）**：补充参数说明、修正过时链接或文档错别字（顺手熟悉代码库最稳的第一步）；
2. **补充单元测试（`test/registered/unit/`）**：对照 `python/sglang/srt/` 中缺少边界覆盖的模块补单测；
3. **明确的小 Bug 修复 / 日志报错优化**：复现 Issue 后给出最小复现单测 + 精准修复。

---

### 3.3 单元测试与精度验证规范（官方硬要求）

#### 1. 单元测试目录与写法要求
- **路径规则**：单测必须放在 **`test/registered/unit/`** 下，目录结构与 `python/sglang/srt/` 镜像对应（例如 `python/sglang/srt/mem_cache/radix_cache.py` → `test/registered/unit/mem_cache/test_radix_cache_unit.py`）。
  - ❌ **禁止放到已废弃的 `test/srt/`**（`.pre-commit-config.yaml` 中的 `forbid-test-srt-path` 钩子会直接报错拦截）。
- **注册与继承规范**（来自 `docs/docs/developer_guide/contribution_guide.mdx`）：
  - 已注册进 CI 的测试类须继承 **`CustomTestCase`**（而非裸 `unittest.TestCase`）；
  - 须调用 `register_cuda_ci(...)` / `register_amd_ci(...)` 等注册函数，并提供标准 `if __name__ == "__main__":` 入口（CI 会通过 `test/run_suite.py` 直接运行单个文件）。
- **本地运行方式**：
  ```bash
  # 最贴近 CI 的单文件运行方式
  python test/registered/unit/mem_cache/test_radix_cache_unit.py

  # 用 pytest 运行目录或指定用例
  pytest test/registered/unit/mem_cache/ -v

  # 运行 CPU 单元测试套件
  python test/run_suite.py --hw cpu --suite base-a-test-cpu
  ```

#### 2. 精度回归检查（改动影响模型输出时必跑）
```bash
# 1. 启动服务
sglang serve --model-path Qwen/Qwen2.5-0.5B-Instruct --port 30000

# 2. 跑 GSM8K 冒烟评估
sgl-eval run gsm8k \
  --base-url http://127.0.0.1:30000/v1 \
  --num-examples 200
```
*(若评估更复杂能力，可参考 `docs/docs/developer_guide/evaluating_new_models.mdx` 与 `test/manual/eval`。)*

---

### 3.4 代码风格与 `pre-commit` 检查（提 PR 前必跑）

SGLang 仓库在 `.pre-commit-config.yaml` 配置了严格检查（含 `isort`、`ruff`、`ruff-format`、`codespell`、`clang-format`、`nbstripout`、`forbid-test-srt-path`、`forbid-docs-new-path` 等）。

提交前在开发环境执行：

```bash
uv pip install --python /content/.venv/bin/python pre-commit
pre-commit install
pre-commit run --all-files
```

*(如果第一次运行触发了自动格式化修改，重新 `git add` 后再跑一遍 `pre-commit run --all-files` 直到全部显示 `Passed`。)*

---

### 3.5 PR 标题格式与提交流程

#### 1. 推送分支并创建 PR
```bash
git push -u origin fix/radix-cache-typo
```
然后到 `https://github.com/lxz2677/sglang` 点击 **Compare & pull request**（目标仓库选 `sgl-project/sglang` 的 `main` 分支）。

#### 2. PR 标题强制格式（CI 会自动校验！）
必须严格遵守以下两种格式之一（开发过程中的 commit message 不限制，但 **PR 标题必须合规**）：

```text
[Type] scope: title
[Type] [Hardware] scope: title
```

- **`Type`** 仅允许：`Feat`、`Fix`、`Refactor`、`Perf`、`Doc`、`Test`、`CI`、`Chore`、`Misc`
- **`scope`**：必选，模块名或模型名（子模块用 `/` 连接，如 `mem_cache/radix_cache`、`diffusion/scheduler`）
- **`Hardware`**（可选，仅限特定硬件改动）：单一大写标签如 `NVIDIA`、`AMD`，或规范拼写 `Intel`、`Apple`、`Huawei`、`Ascend`
- **`title`**：祈使句简短描述，冒号后保留 1 个空格

**正确示例**：
- `[Fix] mem_cache/radix_cache: Fix lock_ref leak on split`
- `[Test] mem_cache: Add edge-case unit test for RadixCache eviction`
- `[Doc] developer_guide: Clarify local unit test command`

#### 3. 触发 CI 与等待 Review
- SGLang 对 CI 机器做了权限控制：PR 必须处于 **非 Draft 状态** 且打上 **`run-ci`** 标签才会运行测试（否则测试全跳过且 `pr-test-finish` 会阻塞合并）；
- 如果你还没有在官方 `.github/CI_PERMISSIONS.json` 权限名单中，请先保证自己本地单测和 `pre-commit` 全绿、在 PR 正文写清楚修改动机与本地测试结果，然后 **@ 相关模块的 Codeowner / Maintainer 帮忙打 `run-ci` 标签并 Review**；
- PR 作者本人在 PR 处于可测状态后，可以直接在评论区发送 **`/rerun-failed-ci`** 重跑失败、超时或之前被跳过的 workflow（完整说明见 `docs/docs/developer_guide/contribution_guide.mdx`）。

---

### 3.6 PR 合入或暂告一段落后的清理

切回你自己的学习分支继续看代码（不要留在临时 PR 分支里）：

```bash
cd /content/sglang
git checkout study-v1.0.0
# 如需确保环境与当前分支代码一致，可重装一次可编辑包（通常只需几秒）：
uv pip install --python /content/.venv/bin/python --prerelease=allow -e /content/sglang/python
```

---

## 四、常用命令速查卡（Cheat Sheet）

| 场景 | 在哪跑 | 命令 |
| :--- | :---: | :--- |
| 开新 L4 运行时 | Mac 终端 | `colab new -s l4-dev --gpu L4` |
| 挂载 Google Drive | Mac 终端 | `colab drivemount -s l4-dev` |
| 一键恢复学习环境 | Colab 终端 | `bash /content/drive/MyDrive/colab_sglang/setup.sh` |
| 查看计算单元余额/速率 | Mac 终端 | `colab usage` |
| 查看活跃会话 | Mac 终端 | `colab sessions` |
| 停止机器停表（防扣费） | Mac 终端 | `colab stop -s l4-dev` |
| 跑 RadixCache 单元测试 | Colab 终端 | `/content/.venv/bin/python /content/sglang/test/registered/unit/mem_cache/test_radix_cache_unit.py` |
| 跑最简离线推理示例 | Colab 终端 | `/content/.venv/bin/python /content/sglang/examples/runtime/engine/offline_batch_inference.py --model-path Qwen/Qwen2.5-0.5B-Instruct --disable-cuda-graph --mem-fraction-static 0.5` |
| 提交学习笔记到 Fork | Colab 终端 | `git add -A && git commit -m "notes: ..." && git push` |
| 从官方同步最新代码开 PR | Colab 终端 | `git fetch upstream && git checkout -b fix/xxx upstream/main` |
| 运行 PR 代码规范检查 | Colab 终端 | `pre-commit run --all-files` |

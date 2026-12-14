# SGLang Colab 操作手册

> 仓库：`https://github.com/lxz2677/sglang`（学习分支 `study-v1.0.0`，`upstream` 为官方 `sgl-project/sglang`）

---

## 1. 每次刚开始学习（打开新环境要执行哪些命令）

1. **创建 L4 运行时并挂载 Google Drive（Mac 本地终端）**（用于复用 `hf_cache` 模型缓存和 `setup.sh`）：
   ```bash
   colab new -s l4-dev --gpu L4
   colab drivemount -s l4-dev
   ```
   看到 `[colab] Session READY.` 后执行挂载，浏览器选同一 Google AI Ultra 账号点允许，回终端按回车。
   > **不要直接让 VS Code 冷启动自动建机或频繁点 Retry**：若遇 Colab 503/超时，容易在服务端残留 `[?]` 孤儿会话占满 GPU 配额，导致后续一直报 `412` 连不上。
2. **VS Code 连接 L4**：在 VS Code 按 `Cmd+Shift+P` → `Remote-SSH: Connect to Host...` → 选 `colab-l4`，打开 `/content/sglang`。（`~/.ssh/config` 已配置 `ControlMaster` 连接复用与保活。）
3. **一键恢复学习环境（Colab 远端终端）**：
   ```bash
   bash /content/drive/MyDrive/colab_sglang/setup.sh
   ```
   自动完成：写 `~/.bashrc`（`CUDA_HOME` / `HF_HOME` / `PATH`）、拉回 `study-v1.0.0`、创建 Python 3.12 `/content/.venv` 并可编辑安装 SGLang、生成 `.vscode` 调试配置（按 `F5` 可直接调试）。
4. **顺手查剩余计算单元（Mac 本地终端）**：
   ```bash
   colab usage
   ```

> **连接异常速查（Mac 本地终端）**：
> - **一直连不上 / 报 `412`**：跑 `colab sessions`，若看到 `[?] gpu-l4-s-...` 孤儿会话，执行 `colab stop -s <endpoint>` 释放配额后再重新 `colab new -s l4-dev --gpu L4`。
> - **报 `HTTP 429`（旧 SSH 通道未释放）**：执行 `colab ssh -s l4-dev --force` 清掉残留 SSH 会话后再连。

---

## 2. 学完之后做什么（保存改动 + 还原销毁环境停表）

1. **保存你的注释/改动到 GitHub Fork（Colab 远端终端）**：
   ```bash
   cd /content/sglang
   git status
   git add -A
   git commit -m "notes: ..."
   git push
   ```
   > 若 `git push` 报 SSH `Permission denied`：在 Mac 终端跑 `ssh-add --apple-use-keychain ~/.ssh/id_ed25519_hedgy`，再在 VS Code 执行 `Developer: Reload Window`。

2. **停止并还原销毁 Colab 运行时（Mac 本地终端，停计费！）**：
   ```bash
   colab stop -s l4-dev
   colab sessions   # 确认已清空，无活跃会话
   ```
   - 仅仅关掉 VS Code 窗口**不会**停机扣费，必须执行 `colab stop -s l4-dev`。
   - `colab stop` 后本次临时虚拟机即彻底销毁还原；下次按 **第 1 节** 3 步几分钟就能重新拉起。

---

## 3. 向官方 `sgl-project/sglang` 贡献代码流程

1. **从官方 `upstream/main` 切干净分支**（禁止往 `main` 提交，也不要直接从 `study-v1.0.0` 提 PR）：
   ```bash
   cd /content/sglang
   git fetch upstream
   git checkout -b fix/my-change upstream/main
   ```
2. **修改代码并补充测试**：
   - 单元测试放 `test/registered/unit/`（镜像 `python/sglang/srt/` 目录，**禁止**放进已废弃的 `test/srt/`）；
   - 注册进 CI 的测试类需继承 `CustomTestCase`、调用 `register_*_ci(...)` 并带 `__main__` 入口；
   - 本地跑通单测（如果改动 C++/Rust/CUDA 需先重新 `uv pip install --python /content/.venv/bin/python --prerelease=allow -e /content/sglang/python`）：
     ```bash
     /content/.venv/bin/python test/registered/unit/mem_cache/test_radix_cache_unit.py
     # 或 /content/.venv/bin/python -m pytest test/registered/unit/mem_cache/ -v
     ```
3. **运行代码规范检查（提 PR 前必过）**：
   ```bash
   uv pip install --python /content/.venv/bin/python pre-commit
   pre-commit install
   pre-commit run --all-files
   ```
4. **推送分支并提交 PR**：
   ```bash
   git push -u origin fix/my-change
   ```
   - 在 GitHub 向 `sgl-project/sglang` 的 `main` 分支创建 PR；
   - **PR 标题必须符合格式**（CI 强制检查）：`[Type] scope: title`（如 `[Fix] mem_cache/radix_cache: Fix lock_ref leak`，`Type` 可选 `Feat`/`Fix`/`Refactor`/`Perf`/`Doc`/`Test`/`CI`/`Chore`/`Misc`）；
   - PR 需处于非 Draft 状态并由维护者打上 `run-ci` 标签才会跑完整 CI（可 @ 相关模块维护者请求打标签与 Review；作者本人可评论 `/rerun-failed-ci` 重跑失败项）。
5. **提完 PR 切回学习分支**：
   ```bash
   git checkout study-v1.0.0
   ```
---

## 4. 源码学习路线（v1.0.0）

> 调试启动：在 VS Code 按 `F5` 运行 `SGLang: Launch Server (Qwen2.5-0.5B, no CUDA graph)`，等终端打印 `The server is fired up and ready to roll!`（首次启动会 JIT 编译 FlashInfer 算子，需 1~3 分钟）后再发请求。

### Day 1：打通单请求全链路 + 精读 `RadixCache`
1. **触发一条最简请求（Colab 远端终端）**：
   ```bash
   curl http://127.0.0.1:30000/generate \
     -H "Content-Type: application/json" \
     -d '{"text": "The capital of France is", "sampling_params": {"max_new_tokens": 16}}'
   ```
2. **沿多进程 + ZMQ 主链路打断点走一遍（HTTP / TokenizerManager ⇄ Scheduler ⇄ DetokenizerManager）**：
   - `python/sglang/launch_server.py`：拉起核心进程的入口
   - `python/sglang/srt/entrypoints/http_server.py`：`/generate` 路由入口
   - `python/sglang/srt/managers/tokenizer_manager.py`：`generate_request`（tokenize 并通过 ZMQ 发给 Scheduler）
   - `python/sglang/srt/managers/scheduler.py`：`event_loop_normal` → `get_next_batch_to_run` → `run_batch`（Prefill / Decode 调度主循环）
   - `python/sglang/srt/managers/tp_worker.py` → `python/sglang/srt/model_executor/model_runner.py`：`forward`（模型前向与采样）
3. **精读 RadixAttention 核心 `python/sglang/srt/mem_cache/radix_cache.py`**：
   - 重点看 4 个方法：`match_prefix`（最长前缀匹配复用 KV Cache）、`insert`（插入与节点分裂）、`evict`（LRU 驱逐叶子节点）、`inc_lock_ref` / `dec_lock_ref`（引用计数防误驱逐）。
   - 验证：连续发两条共享长前缀的请求，在 `match_prefix` 断点观察第二次请求的 prefix 命中情况；顺手跑一个 `test/registered/unit/mem_cache/` 单测熟悉测试写法。

### Day 2：Continuous Batching & Chunked Prefill
- 细看 `python/sglang/srt/managers/scheduler.py`（`get_new_batch_prefill` / `update_running_batch`）与 `ScheduleBatch`，理解新请求如何动态插入运行中的 batch 以及长 prompt 分块预填充。

### Day 3：KV Cache 显存池与 Attention Backend
- 读 `ReqToTokenPool`、`TokenToKVPool`（`python/sglang/srt/mem_cache/`）与 `python/sglang/srt/layers/attention/`，理解分页显存分配和 FlashInfer 调度。

### Day 4+：按兴趣选专题
- Structured Output（FSM / XGrammar）、Speculative Decoding、PD 分离（Disaggregation）或 Rust Router（`rust/`）。

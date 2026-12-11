# SGLang Colab 操作手册

> 仓库：`https://github.com/lxz2677/sglang`（学习分支 `study-v1.0.0`，`upstream` 为官方 `sgl-project/sglang`）

---

## 1. 每次刚开始学习（打开新环境要执行哪些命令）

1. **连接 L4**：在 VS Code 按 `Cmd+Shift+P` → `Remote-SSH: Connect to Host...` → 选 `colab-l4`，打开 `/content/sglang`。（如果第一次冷启动超时，点 Retry 即可；或先在 Mac 终端跑 `colab new -s l4-dev --gpu L4` 再连。）
2. **挂载 Google Drive（Mac 本地终端）**（用于复用 `hf_cache` 模型缓存和 `setup.sh`）：
   ```bash
   colab drivemount -s l4-dev
   ```
   浏览器选同一 Google AI Ultra 账号点允许，回终端按回车。
3. **一键恢复学习环境（Colab 远端终端）**：
   ```bash
   bash /content/drive/MyDrive/colab_sglang/setup.sh
   ```
   自动完成：写 `~/.bashrc`（`CUDA_HOME` / `HF_HOME` / `PATH`）、拉回 `study-v1.0.0`、创建 Python 3.12 `/content/.venv` 并可编辑安装 SGLang、生成 `.vscode` 调试配置（按 `F5` 可直接调试）。
4. **顺手查剩余计算单元（Mac 本地终端）**：
   ```bash
   colab usage
   ```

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

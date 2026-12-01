# Git 双远端配置与同步操作指南

## 1. 远端仓库定义

当前仓库（`Blender-Reaticle`）配置了两个 Git 远端（Remote）：

| 远端名称 | 仓库地址 | 角色定位 | 权限与用途 |
| :--- | :--- | :--- | :--- |
| **`origin`** | `git@github.com:TREYWANGCQU/Blender-Reaticle.git` | 个人开发与归档仓库 | **可读写**。用于保存 Reaticle 历史分支（如 `reaticle_blender-v2.79b`）及新主干移植分支（`reaticle_main`）。 |
| **`upstream`** | `https://github.com/blender/blender.git` | Blender 官方上游镜像 | **只读**。仅用于定期拉取官方 `main` 主干更新作为 rebase 基线，不可推送。 |

---

## 2. 当前分支跟踪关系与风险边界

截至 `2026-12-01`，本地关键分支配置如下（源自 `.git/config` 与系统配置）：

- `reaticle_main`：默认跟踪 **`upstream/main`**（`branch.reaticle_main.remote = upstream`，`branch.reaticle_main.merge = refs/heads/main`）。
- `reaticle_blender-v2.79b`：跟踪 **`origin/reaticle_blender-v2.79b`**（历史 2.79b 归档分支，保持只读不动）。
- `reaticle_clean-v2.79b`：本地去噪拆分后的 2.79b 补丁基线分支。
- `backup/reaticle_blender-v2.79b`：2.79b 原始提交本地备份分支。
- 全局/系统 Pull 策略：`pull.rebase = false`（位于 `C:/Program Files/Git/etc/gitconfig`）。

### 为什么不能直接点击 IDE 的 `Sync Changes`

在 `reaticle_main` 仍以 `upstream/main` 作为默认上游时，直接点击 VS Code / IDE 的 **`Sync Changes`** 会按顺序触发两项非预期操作：

1. **拉取阶段产生 Merge 污染**：由于 `pull.rebase = false`，`git pull` 会执行 `merge` 而非 `rebase`，在本地线性移植提交上生成多余的 merge commit，破坏后续跟进官方主干所需的干净线性历史。
2. **推送阶段目标错误且失败**：`git push` 会尝试向官方只读远端 `upstream`（`blender/blender`）发起推送，因无写权限而被拒绝。

---

## 3. 标准同步与推送工作流

### 3.1 从官方上游 `upstream/main` 同步更新（保持线性历史）

禁止使用普通 `git pull` 或 `Sync Changes` 拉取 `upstream`，统一使用 `fetch + rebase`：

```bash
git fetch upstream main
git rebase upstream/main
```

若 rebase 过程中出现冲突，按文件解决后执行 `git add <file>` 与 `git rebase --continue`；若需中止回退，执行 `git rebase --abort`。

### 3.2 推送 `reaticle_main` 至个人仓库 `origin`

首次将 `reaticle_main` 推送到个人 GitHub 仓库并切换默认跟踪上游：

```bash
git push --no-verify -u origin reaticle_main
```

- `origin` 指向个人仓库 `TREYWANGCQU/Blender-Reaticle`，不会推送到官方 `upstream`。
- 执行 `-u origin reaticle_main` 后，该分支的默认上游将从 `upstream/main` 切换为 `origin/reaticle_main`。
- **为何需要 `--no-verify`**：`upstream/main` 包含大量 Git LFS 跟踪的二进制文件（`.blend`、`.png`、`.exr`、`.dll`、`.lib` 等），直接执行 `git push` 会触发 `.git/hooks/pre-push`（即 `git lfs pre-push`），尝试向 `origin` 上传缺失的 LFS 对象。由于 `origin` 是 GitHub **Public Fork（公开派生仓库）**，GitHub 会拒绝上传请求（`batch response: @TREYWANGCQU can not upload new objects to public fork TREYWANGCQU/Blender-Reaticle`）。当本地提交仅包含源码/文档等纯文本修改（未新增或修改 LFS 文件）时，使用 `--no-verify` 跳过 `pre-push` 钩子即可正常推送代码。

### 3.3 Rebase 后再次推送至 `origin`

每次执行 `git rebase upstream/main` 都会重写 `reaticle_main` 的本地提交哈希。若此前已将 `reaticle_main` 推送到 `origin`，rebase 完成后向个人仓库同步需使用安全强推（同样建议附带 `--no-verify` 跳过 LFS 上传检查）：

```bash
git push --no-verify --force-with-lease origin reaticle_main
```

> **日常使用建议**：
> - 若分支已切换为跟踪 `origin/reaticle_main` 且本地未执行过 rebase，常规纯文本提交可直接推送（若仍触发 LFS `pre-push` 报错，改用 `git push --no-verify origin reaticle_main`）；
> - 只要涉及从 `upstream/main` 同步官方新提交，必须显式使用 `git fetch upstream main && git rebase upstream/main`，再用 `git push --no-verify --force-with-lease origin reaticle_main` 更新 `origin`。

---

## 4. GitHub 个人仓库接收 LFS 的限制与可选方案

1. **跳过 LFS 上传推送源码（推荐，适用于纯源码/文档开发）**
   - 直接使用 `git push --no-verify`，GitHub 个人仓库会正常接收 `reaticle_main` 分支与全部源码提交，LFS 指针文件也会原样保留。
   - 限制：若从 `origin` 单独克隆且不配置 `upstream`，部分未在 GitHub fork 网络中共享的测试用 LFS 二进制资源可能无法通过 `git lfs pull` 下载。
2. **GitHub 网页端同步 Fork（仅当个人仓库与上游共享 LFS 网络时有效）**
   - 打开 `https://github.com/TREYWANGCQU/Blender-Reaticle`，若存在 `main` 分支，尝试通过 **Sync fork** → **Update branch** 先对齐上游 `main` 的 LFS 对象引用，再执行普通 `git push`。
3. **解除 Fork 关系或新建独立仓库（仅当必须在个人仓库新增/修改 LFS 二进制文件时）**
   - GitHub 不允许向 Public Fork 上传新的 LFS 对象，也通常不允许将公开 Fork 直接转为私有仓库；若确需提交新的 LFS 文件，需联系 GitHub Support 将仓库从 fork 网络中剥离（Detach），或新建独立仓库作为 `origin`。
   - **配额风险**：脱离公开 Fork 后，仓库中数千个 Blender LFS 对象将计入个人 GitHub 账号的 Git LFS 存储与流量配额，免费额度极易超限。

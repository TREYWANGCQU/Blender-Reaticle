# Review Report: `docs/guide/2026-12-02-windows-linux-amd64-build-guide.md`

- **Review Date**: 2026-12-02
- **Target File**: `docs/guide/2026-12-02-windows-linux-amd64-build-guide.md`
- **Reviewer Role**: Quality Gate Reviewer (`/reviewer`)
- **FINAL_STATUS**: `FAIL`
- **MERGE_DECISION**: **BLOCK** — 需由 `/builder` 完成全文逻辑重组与工具下载/校验方法补充后再次提交评审（当前缺陷涉及 L2 结构重组与大段内容增补，超出 Reviewer L0/L1 原地微修范围）。

---

## 1. Executive Summary

目标文档准确覆盖了 `Blender-Reaticle`（`BLENDER_VERSION 504` / `5.4.0 alpha`，`reaticle_main` 分支）的核心构建约束：C++20、MSVC `1928` / GCC `14.0.0` / Clang `17.0`、Git LFS 端点重定向至 `projects.blender.org`、`BT_USE_DOUBLE_PRECISION` 与禁止 `lite` 目标等关键本地事实均与仓库源码一致。

但对照本次评审要点（**整理全文逻辑**、**补充工具的下载验证方法**），文档存在以下主要问题：
1. **全文逻辑顺序倒置且存在重复**：先讲双端编译实操、后讲跨平台选型与双机分工，导致读者在选型前被迫阅读冗余细节；`2.2` 与 `3.2` 的 Git LFS 端点配置及资源拉取步骤完全重复。
2. **工具下载与验证方法缺失**：Windows 端缺少各工具的官方下载/安装方式、完整性校验（SHA-256 / 签名）及安装后命令行版本验证；Linux 端缺少 `ninja`、`git-lfs`、`ccache`、`python3` 的版本验证及外部安装包校验说明；双端均缺少 LFS 与预编译库拉取后的落地验证。
3. **局部构建产物路径与环境通用性偏差**：Linux `make release` / `make headless` 会自动为 `BUILD_DIR` 追加 `_release` / `_headless` 后缀，文档未作说明；部分章节硬编码个人内网主机名 `reaticle@linux-dev.reaticle.lan`。

---

## 2. Findings

### 2.1 全文逻辑与结构问题
- **[Defect L2] [N/A] 全文章节顺序倒置（选型后置于实操）**
  - **Evidence**: `docs/guide/2026-12-02-windows-linux-amd64-build-guide.md` L27-L153 先展开 Windows 与 Linux 完整编译步骤，直到 L157（第 4 章）才解释“为何不支持跨 OS 交叉编译”与“方案 0~6 载体对比”，L183（第 5 章）才给出推荐的双机协同工作流。
  - **Impact**: 读者无法在动手前先确定构建载体（双机 / WSL2 / Docker / CI），阅读链路割裂。
- **[Defect L2] [N/A] Git LFS 公共步骤在 Windows 与 Linux 章节重复**
  - **Evidence**: L43-L48（`2.2`）与 L114-L119（`3.2`）重复给出相同的 `git config --local lfs.url https://projects.blender.org/blender/blender.git/info/lfs` 与 `git lfs pull` 指令。
  - **Impact**: 维护两处相同命令易产生后续漂移，应抽离为公共前置步骤。
- **[Defect L1] [N/A] 个人内网主机名硬编码影响仓库通用文档复用**
  - **Evidence**: L173、L185、L187、L192、L193、L200 直接写死 `reaticle@linux-dev.reaticle.lan`。
  - **Impact**: 作为仓库级指南（`docs/guide/`），建议改用通用占位符（如 `<user>@<linux-dev-host>`），将 `reaticle@linux-dev.reaticle.lan` 标注为作者环境示例。

### 2.2 工具下载与验证方法缺失
- **[Defect L2] [Requires /researcher] Windows 前置工具缺少下载渠道、完整性校验与安装后验证**
  - **Evidence**: L32-L36（`2.1`）仅列举了 Visual Studio 2022 Build Tools、CMake（`>= 3.21`）、Git for Windows（含 Git LFS）、Ninja 与可选 `sccache`，未提供：
    1. 官方下载地址或 `winget` 安装命令；
    2. 下载包完整性校验方式（官方 SHA-256 校验 `Get-FileHash` / 安装器数字签名核验）；
    3. 安装后命令行验证与最低版本核对命令（如 `cmake --version`、`git --version`、`git lfs version`、`ninja --version`、`vswhere.exe` / `cl` 核对 MSVC `>= 1928`）。
- **[Defect L2] [Requires /researcher] Linux 工具链缺少完整版本验证与二进制校验说明**
  - **Evidence**: L102-L108（`3.1`）仅验证了 `gcc`、`clang`、`cmake`，遗漏了 `ninja --version`、`git --version`、`git lfs version`、`python3 --version`、`ccache --version`；对于无法直接通过系统默认源满足版本要求而手动下载/使用 PPA 的工具（如 GCC 14、新版 CMake/Ninja），缺少包管理器签名或 `sha256sum -c` 验证指引。
- **[Defect L2] [N/A] LFS 资产与预编译库拉取后缺少验证步骤**
  - **Evidence**: L16 指出 `CMakeLists.txt` 校验 `release/datafiles/startup.blend >= 1024` 字节，但 L43-L56（`2.2`）与 L113-L126（`3.2`）执行拉取后未附带落地检查命令（如检查 `startup.blend` 文件大小、确认 `lib/windows_x64` 或 `lib/linux_x64` 非空指针）。

### 2.3 本地事实一致性与细节偏差
- **[Defect L1] [N/A] Linux `make release` / `make headless` 产物目录说明不准确**
  - **Evidence**: 文档 L153 统一写为 `<BUILD_DIR>/bin/blender`；但仓库 `GNUmakefile` L304 与 L312 会在 `release` 与 `headless` 目标下分别覆盖为 `$(BUILD_DIR)_release` 与 `$(BUILD_DIR)_headless`（默认即 `../build_linux_release/bin/blender` 与 `../build_linux_headless/bin/blender`）。
- **[Defect L2] [Requires /collector] Windows Ninja 与 MSBuild 产物路径差异未区分**
  - **Evidence**: 文档 L82 写 `位于 <BUILD_DIR>\bin\Release\blender.exe（或 Debug\blender.exe）`。经核对 `build_files/windows/configure_ninja.cmd` L7，Ninja 采用单配置 `-DCMAKE_BUILD_TYPE=%BUILD_TYPE%`，建议 `/collector` 核对 Windows CMake 产物输出目录规则后在文档中明确区分 `ninja` 与默认 MSBuild 的实际二进制路径。

---

## 3. Required Actions (Handover to `/builder`)

建议按“**先定选型与基线 → 再做公共准备与工具验证 → 后分平台编译 → 最后双机/容器协同**”重构全文：

- [ ] **Action 1（逻辑重构）**: 调整全文章节顺序，建议结构如下：
  1. **构建架构选型与可行性结论**（原第 4 章：先明确为何不交叉编译 + 方案 0~6 对比，帮助读者选定载体）
  2. **仓库基线与核心构建约束**（原第 1 章：C++20、编译器下限、LFS 端点约束、Reaticle DEM `BT_USE_DOUBLE_PRECISION` 与禁用 `lite` 红线）
  3. **公共前置：工具链下载、校验与 LFS 资产准备**（合并原 `2.2` / `3.2` 重复的 `lfs.url` 配置，并加入拉取后 `startup.blend` 大小核验）
  4. **Windows amd64 原生编译指南**（工具下载/校验/命令验证 + `lib/windows_x64` + `make.bat` 编译与产物路径）
  5. **Linux amd64 原生编译指南**（依赖安装 + 工具链下载/校验/命令验证 + `lib/linux_x64` + `GNUmakefile` 编译与 `_release`/`_headless` 产物路径）
  6. **推荐实践：双机协同、WSL2 避坑与 Rocky 容器构建**（原第 5 章，泛化 `<user>@<linux-dev-host>` 占位符）
- [ ] **Action 2 [Requires /researcher]（补充 Windows 工具下载与验证）**: 核实 Visual Studio 2022 Build Tools、CMake、Git for Windows（含 Git LFS）、Ninja（及可选 `sccache`）的官方下载链接、`winget` 包 ID、官方哈希/签名校验方法，并补充安装后版本验证脚本（含 `vswhere.exe` / `cl` 校验 MSVC `>= 1928`）。
- [ ] **Action 3 [Requires /researcher]（补充 Linux 工具下载与验证）**: 补充 `ninja`、`git`、`git-lfs`、`python3`、`ccache` 的版本验证命令，以及非默认源安装（PPA / 官方二进制包）的 GPG/`sha256sum` 校验方式。
- [ ] **Action 4 [Requires /collector]（核对产物路径）**: 检查 Windows `Ninja` 单配置与 `MSBuild` 多配置下的 `blender.exe` 实际输出路径（`bin\blender.exe` vs `bin\Release\blender.exe`），并同步修正 Linux `make release` / `make headless` 的 `../build_linux_release` / `../build_linux_headless` 路径说明。

---

> 💡 提示：本次审查未发现跨会话级新环境暗坑，无需触发 `/learn`。

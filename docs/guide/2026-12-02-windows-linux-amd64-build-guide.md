# Blender-Reaticle 编译指南（Windows / Linux amd64）与跨平台构建方案对比

本文档面向 `Blender-Reaticle`（基于 Blender `5.4.0 alpha` / `BLENDER_VERSION 504`，分支 `reaticle_main`），先给出跨平台构建选型与仓库核心约束，再规范 **Windows amd64** 与 **Linux amd64** 的工具下载校验、依赖拉取与本地原生编译流程，最后提供双机协同与容器化最佳实践。

---

## 1. 构建架构选型与可行性结论

### 1.1 为什么不建议对 Blender 做“跨 OS 交叉编译”？

与纯 Go/Rust 或轻量 CMake 项目不同，Blender 5.4 在工程上**不支持**“Windows ↔ Linux 跨操作系统交叉编译”，核心阻塞点有三项：

1. **构建期宿主代码生成器（Host Build Tools）**：编译过程中会现场编译并执行 `makesdna`、`makesrna`、`datatoc` 等原生二进制工具生成 C/C++ 源码与 DNA 偏移表；交叉编译需要维护复杂的双套工具链（Host + Target）导出配置，而上游 `CMakeLists.txt` 未提供跨 OS 工具链支持。
2. **预编译库 ABI 硬绑定**：`lib/windows_x64` 为 MSVC C++ ABI（`.lib`/`.dll`），`lib/linux_x64` 为 ELF/glibc 2.28 ABI（`.a`/`.so`），涵盖 Python、USD、OpenVDB、OpenImageIO、Embree、Cycles 等数十个重型 C++ 库。在 Linux 下用 MinGW-w64 无法链接 MSVC C++ 库；在 Windows 下 MSVC 亦无法链接 Linux ELF 库。
3. **重编译全部依赖的成本极高**：若放弃官方 `lib/` 自行交叉编译全部第三方库，任何一项（如 Python、Boost/TBB、USD、LLVM/OSL）的跨平台补丁失败都会导致构建链路不可控。

因此，工程上应当采用 **“各目标平台原生环境编译”**，通过选择最合适的宿主机与虚拟化/容器平台来获得最高的可控性与便利性。

### 1.2 双平台构建载体对比

| 方案 | 构建链路 | 方便程度 | 可控性与稳定性 | 适用场景 | 结论 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **方案 0（项目主推）：Windows 工作站 + 独立 Linux 开发机（`<user>@<linux-dev-host>`）** | Windows 侧 `VS 2022 Build Tools` + Ninja；Linux 开发机侧原生 GCC 14+/Ninja + `lib/linux_x64`（Antigravity IDE Remote-SSH 直连） | **极高**（职责分离，本地无 WSL2 内存与虚拟化损耗） | **极高**（Win 原生调试 3D 视口/UI；Linux 原生硬件跑高负载 DEM 计算） | 频繁调试 Blender 3D 视口/Reaticle UI，同时专注 Linux 端离散元计算性能优化，结果回传 Windows 后处理 | **当前项目首选** |
| **方案 1：Windows 宿主机 + WSL2 (Linux)** | Windows 侧原生 MSVC/Ninja；WSL2 侧原生 GCC 14/Ninja + `lib/linux_x64` | **极高**（单台物理机无需切换设备或双系统） | **高**（两端均使用官方原生预编译库与 ABI，零交叉编译风险） | 无独立 Linux 开发机时，单机同时验证 Win/Linux 双端构建 | **单机备选推荐** |
| **方案 2：Windows 宿主机 + Docker Desktop (Rocky 8/9 容器)** | Windows 侧原生 MSVC/Ninja；容器内挂载固定镜像构建 Linux 版 | **高**（镜像环境可版本化锁定） | **极高**（可精确复刻 Blender 官方 Rocky 8/9 构建环境，避免宿主机包污染） | 需要严格环境一致性、或准备向服务器/超算分发 Linux 二进制 | **单机/标准化最推荐** |
| **方案 3：Linux 宿主机 + Windows VM / 独立 Windows 节点** | Linux 侧原生 GCC/Docker；Windows 侧通过远程桌面/SSH 节点编译 | **中**（需维护两台机器或较大内存的 Windows VM） | **高**（两端均为原生环境） | 主力日常开发在 Linux 上进行的团队 | 适合 Linux 主力开发者 |
| **方案 4：GitHub / Gitea Actions 双 Runner** | 云端或自托管 Windows Runner + Linux (Rocky) 容器 Runner | **极高**（`git push` 自动触发双端构建与产物归档） | **极高**（完全可复现、与本地环境解耦） | 版本发布、PR 门禁验证、团队协作分发 | **自动化发布最推荐** |
| **方案 5：Linux 下 MinGW-w64 / Clang+xwin 交叉编译 Windows** | Linux 宿主尝试交叉编译 Windows PE 二进制 | **低**（需自行魔改 CMake 与全套第三方库） | **极低**（MSVC ABI 不兼容、宿主工具链冲突、无法使用 `lib/windows_x64`） | 无 | **不推荐（工程不可控）** |
| **方案 6：Windows 下 Clang 交叉编译 Linux** | Windows 宿主尝试交叉编译 Linux ELF | **极低**（缺少 Linux sysroot 与对应工具链支持） | **极低**（无法复用 `lib/linux_x64`，`GNUmakefile` 不支持） | 无 | **不推荐（工程不可控）** |

---

## 2. 仓库基线与核心构建约束

在开始搭建环境前，需确认以下仓库基线约束（源自 `CMakeLists.txt` 及各模块构建配置）：

1. **C++ 标准与编译器最低版本**
   - **C++ 标准**：强制要求 `C++20`（`CMAKE_CXX_STANDARD 20`）。
   - **CMake**：最低要求 `>= 3.21`（推荐 3.28+）。
   - **Windows (MSVC)**：最低要求 MSVC `1928`（Visual Studio 2019 16.9+）；`make.bat` 原生支持 VS 2019 / 2022 / 2026 及对应的轻量 **Build Tools**（如 `2022b` 开关，无需安装完整 VS IDE，配合 Antigravity IDE 即可完成编译与调试）。
   - **Linux (GCC / Clang)**：最低要求 **GCC >= `14.0.0`** 或 **Clang >= `17.0`**。
2. **Git LFS 与预编译依赖库（必需）**
   - `CMakeLists.txt` 会校验 `release/datafiles/startup.blend` 文件大小（必须 `>= 1024` 字节）；若仅检出 LFS 指针文件，CMake 配置阶段将直接报错终止。
   - **LFS 端点约束**：GitHub 上的 `blender/blender` 镜像及个人 Fork（`TREYWANGCQU/Blender-Reaticle`）仅保留 LFS 指针文件而不托管 LFS 二进制实体（直接执行 `git lfs pull` 会返回 `404 Object does not exist on the server`）。拉取仓库内 LFS 资产前，必须将本地 `lfs.url` 指向官方主托管端 `https://projects.blender.org/blender/blender.git/info/lfs`。
   - 预编译第三方库以 Git Submodule + Git LFS 形式托管（见 `.gitmodules`）：
     - Windows amd64：`lib/windows_x64`（`https://projects.blender.org/blender/lib-windows_x64.git`）
     - Linux amd64：`lib/linux_x64`（`https://projects.blender.org/blender/lib-linux_x64.git`，基于 **glibc 2.28 ABI**）
3. **Reaticle DEM 物理模块构建红线**
   - `extern/bullet2/CMakeLists.txt` 与 `intern/rigidbody/CMakeLists.txt` 已显式注入 `-DBT_USE_DOUBLE_PRECISION`，启用双精度 Bullet2 求解器与周期边界 / 应力 / 力链扩展。
   - **禁止使用 `lite` 目标编译 Reaticle**：`build_files/cmake/config/blender_lite.cmake` 会强制设置 `WITH_BULLET OFF`，导致 Bullet2 与 Reaticle DEM 刚体功能被完全裁剪。日常开发请使用**默认目标**、`developer`、`full`、`release` 或 `headless`（如需精简功能，请手动关闭非物理模块而非使用 `lite`）。

---

## 3. 公共前置：Git LFS 端点配置与资源拉取验证

无论是 Windows 还是 Linux，拉取仓库内 LFS 二进制资产的步骤一致（以下在仓库根目录执行，需先安装 Git 与 Git LFS）：

```bash
# 1. 初始化当前用户 Git LFS 钩子
git lfs install

# 2. 将本地仓库 LFS 端点指向 Blender 官方主库并拉取 LFS 二进制资源
#    （GitHub 镜像与 Fork 不托管 LFS 实体，直接 git lfs pull 会报 404）
git config --local lfs.url https://projects.blender.org/blender/blender.git/info/lfs
git lfs pull
# 若仅需先满足编译必需资源而暂不拉取全量测试资产，可改用：
# git lfs pull -I "release/datafiles/startup.blend,assets/**"
```

**拉取结果验证（必做）**：
- **Windows (PowerShell)**：
  ```powershell
  (Get-Item .\release\datafiles\startup.blend).Length   # 必须 >= 1024（实际为数百 KB），否则仍为 LFS 指针
  git lfs ls-files | Select-String "startup.blend"      # 指针前缀应为 '*'（已检出实体）而非 '-'
  ```
- **Linux (Bash)**：
  ```bash
  wc -c release/datafiles/startup.blend                 # 必须 >= 1024 字节
  git lfs ls-files | grep startup.blend                 # 前缀应为 '*'
  ```

---

## 4. Windows amd64 原生编译指南

### 4.1 路径约束与工具下载、校验及安装验证

1. **源码与构建路径约束**：源码路径与构建输出路径中**不得包含空格**（`build_files/windows/check_spaces_in_path.cmd` 会强制拦截）。
2. **工具获取与安装（推荐 `winget` 官方源，或手动下载后校验）**：

   | 工具 | 最低要求 | 推荐 `winget` 安装命令 | 官方手动下载地址与完整性校验方式 |
   | :--- | :--- | :--- | :--- |
   | **VS 2022 Build Tools**（无需完整 IDE） | MSVC `>= 1928`（含“使用 C++ 的桌面开发”） | `winget install --id Microsoft.VisualStudio.2022.BuildTools -e --override "--passive --wait --add Microsoft.VisualStudio.Workload.VCTools;includeRecommended"` | [aka.ms/vs/17/release/vs_buildtools.exe](https://aka.ms/vs/17/release/vs_buildtools.exe)（核验 Authenticode 数字签名归属 Microsoft） |
   | **CMake** | `>= 3.21`（推荐 3.28+） | `winget install --id Kitware.CMake -e` | [cmake.org/download](https://cmake.org/download/)（下载对应版本 `cmake-<ver>-SHA-256.txt` 比对哈希） |
   | **Git for Windows**（含 Git LFS） | 含 `git-lfs` | `winget install --id Git.Git -e` | [git-scm.com/download/win](https://git-scm.com/download/win) / [GitHub Releases](https://github.com/git-for-windows/git/releases)（核验安装器数字签名或 Release 页面发布的 SHA-256） |
   | **Ninja**（强烈推荐） | 任意现代稳定版 | `winget install --id Ninja-build.Ninja -e` | [github.com/ninja-build/ninja/releases](https://github.com/ninja-build/ninja/releases)（下载 `ninja-win.zip` 并解压至 `PATH`；可计算 SHA-256 存档） |
   | **sccache**（可选缓存加速） | 任意现代稳定版 | `winget install --id Mozilla.sccache -e` | [github.com/mozilla/sccache/releases](https://github.com/mozilla/sccache/releases)（核验 Release 附带的 `.sha256` 文件） |

   **手动下载安装包校验示例（PowerShell）**：
   ```powershell
   # 1. 计算下载文件的 SHA-256（例如与官方 cmake-<ver>-SHA-256.txt 比对）
   Get-FileHash .\cmake-3.30.5-windows-x86_64.msi -Algorithm SHA256

   # 2. 验证安装器 Authenticode 数字签名（适用于 vs_buildtools.exe、Git 安装包等）
   Get-AuthenticodeSignature .\vs_buildtools.exe | Format-List Status, SignerCertificate
   ```

3. **安装后命令行可用性与版本验证（必做）**：
   重新打开终端（确保 `PATH` 生效）后执行：
   ```powershell
   git --version
   git lfs version
   cmake --version       # 确认 >= 3.21
   ninja --version
   sccache --version     # 若安装

   # 验证 VS 2022 Build Tools（或完整版 VS）及 C++ x64 工具集是否就绪
   & "${env:ProgramFiles(x86)}\Microsoft Visual Studio\Installer\vswhere.exe" `
     -latest -products * `
     -requires Microsoft.VisualStudio.Component.VC.Tools.x86.x64 `
     -property installationVersion
   # 若需显式核对最低版本（>= 16.9 / MSVC 1928），可在 VS Developer Command Prompt 中运行 `cl` 查看编译器版本号
   ```

### 4.2 拉取与验证 Windows 预编译库

在仓库根目录执行：

```powershell
git config --local submodule.lib/windows_x64.update checkout
$env:GIT_LFS_SKIP_SMUDGE = "1"
git submodule update --progress --init lib/windows_x64
$env:GIT_LFS_SKIP_SMUDGE = ""
git -C lib/windows_x64 lfs pull
```

> 注：也可直接运行 `.\make.bat update` 或首次运行 `.\make.bat` 时按交互提示自动下载 `lib/windows_x64`。

**预编译库落地验证**：
```powershell
# 确认子模块目录与关键依赖（如 python）已拉取且非空指针
Get-ChildItem .\lib\windows_x64\python -Recurse -Filter "python.exe" | Select-Object -First 1
git -C lib/windows_x64 lfs status
```

### 4.3 执行编译与产物路径

在仓库根目录（如 `d:\offices\Github\Blender-Reaticle`）下打开 Antigravity IDE 终端执行：

```powershell
# 推荐（VS 2022 Build Tools + Ninja）：默认完整物理支持（含 WITH_BULLET=ON）
.\make.bat 2022b ninja

# 开发与断点调试模式（开启测试、保留 .pdb 调试符号，便于在 Antigravity IDE 中调试 3D 视口与 UI）
.\make.bat 2022b developer debug ninja

# 完整发行版配置（对齐官方 blender.org 发行选项，含 CUDA/OptiX 等，用于高性能后处理显示）
.\make.bat 2022b release ninja
```

**常用附加开关**（可组合传递）：
- `2022b` / `2026b` / `2019b`：显式指定轻量 **Visual Studio Build Tools**（未安装完整 VS IDE 时必需或推荐显式指定）。
- `2022` / `2026` / `2019`：显式指定完整版 Visual Studio IDE 版本。
- `debug`：生成未优化的 Debug 版本（附带 `.pdb` 符号供 Antigravity IDE 调试器附加/启动）。
- `builddir <path>`：自定义构建输出目录（默认输出至同级目录 `../build_windows`）。
- `verbose`：打印完整 CMake 参数与探测信息。

**产物路径差异（依据 `build_files/windows/find_blender.cmd`）**：
- 使用 `ninja` 开关时（单配置生成器 + `ninja install`）：可执行文件位于 `<BUILD_DIR>\bin\blender.exe`（**无** `Release\` / `Debug\` 子目录）。
- 不使用 `ninja`（默认 MSBuild 多配置生成器）时：可执行文件位于 `<BUILD_DIR>\bin\Release\blender.exe`（或 `Debug\blender.exe`）。

---

## 5. Linux amd64 原生编译指南

### 5.1 系统依赖安装、校验与版本验证

Blender 官方 `lib/linux_x64` 预编译库基于 **glibc 2.28 ABI** 构建（对应 Rocky Linux 8 / AlmaLinux 8 基线），兼容所有 glibc `>= 2.28` 的现代 Linux x86_64 发行版（如 Ubuntu 20.04/22.04/24.04、Debian 11/12、Rocky 8/9、Fedora、Arch）。

1. **安装系统基础依赖**：
   仓库内置了跨发行版依赖安装脚本，可直接运行：
   ```bash
   python3 ./build_files/linux/install_linux_packages.py
   ```
   若使用发行版发布级容器（Rocky Linux 8 / 9），可参考官方环境脚本：
   - `build_files/build_environment/linux/linux_rocky8_setup.sh`
   - `build_files/build_environment/linux/linux_rocky9_setup.sh`
   （核心包含 `gcc-toolset-14`、`cmake`、`ninja-build`、`git`、`git-lfs`、`mesa-libGL-devel`、`mesa-libEGL-devel` 等）。

2. **外部下载与安装包完整性校验**：
   - 通过 `apt` / `dnf` 安装时，包管理器会自动校验仓库 GPG 签名；在 Ubuntu 22.04 等默认 GCC 低于 14 的系统上，可通过 `ubuntu-toolchain-r` PPA 安装 `gcc-14 g++-14`（或官方 LLVM 源安装 `clang-17+`）。
   - 若手动从官网下载较新版本的 CMake / Ninja 二进制包，下载后需执行哈希校验：
     ```bash
     # 示例：CMake 官方 SHA-256 校验（需同时下载 cmake-<ver>-SHA-256.txt）
     sha256sum -c --ignore-missing cmake-3.30.5-SHA-256.txt
     ```

3. **安装后命令行可用性与版本验证（必做）**：
   ```bash
   gcc --version       # 必须 >= 14.0.0（若使用 Clang：clang --version 必须 >= 17.0）
   cmake --version     # 必须 >= 3.21
   ninja --version
   git --version
   git lfs version
   python3 --version
   ccache --version    # 若启用 ccache 加速
   ```

### 5.2 拉取与验证 Linux 预编译库

在仓库根目录执行：

```bash
git config --local submodule.lib/linux_x64.update checkout
GIT_LFS_SKIP_SMUDGE=1 git submodule update --progress --init lib/linux_x64
GIT_LFS_SKIP_SMUDGE=""
git -C lib/linux_x64 lfs pull
```

**预编译库落地验证**：
```bash
ls -ld lib/linux_x64/python lib/linux_x64/usd   # 确认核心预编译库目录存在
git -C lib/linux_x64 lfs status                 # 确认无未拉取的 LFS 指针
```

> 备选：若目标环境无法使用官方 `lib/linux_x64`（例如非标准 ABI 或全自研裁剪），可执行 `make deps` 从源码编译全部依赖（耗时数小时，仅推荐平台维护者使用）。

### 5.3 执行编译与产物路径

在仓库根目录执行 `GNUmakefile` 封装命令：

```bash
# 推荐：使用 Ninja + ccache 加速编译
make ninja ccache

# 开发模式（含单元测试支持）
make developer ninja ccache

# 无头模式（适用于超算/服务器批量 DEM 仿真，无 GUI 依赖）
make headless ninja

# 完整发行版配置
make release ninja
```

**常用环境变量**：
- `BUILD_DIR=../build_linux_custom`：覆盖默认构建目录（默认为 `../build_linux`）。
- `BUILD_CMAKE_ARGS="-DCMAKE_C_COMPILER=gcc-14 -DCMAKE_CXX_COMPILER=g++-14"`：显式指定编译器或追加 CMake 参数。
- `NPROCS=16`：限制并行编译线程数（避免大内存链接阶段 OOM）。

**产物路径说明（依据 `GNUmakefile`）**：
- 默认构建与 `developer` 目标：`<BUILD_DIR>/bin/blender`（默认 `../build_linux/bin/blender`）。
- `release` 与 `headless` 目标：`GNUmakefile` 会自动追加后缀，默认输出至 `../build_linux_release/bin/blender` 与 `../build_linux_headless/bin/blender`。

---

## 6. 推荐实践：双机协同、WSL2 避坑与 Rocky 容器构建

针对 **“Windows 侧频繁调试 3D 视口 / Reaticle UI 交互与后处理显示 + Linux 侧专注离散元（DEM）计算性能”** 的分工，推荐采用 **Windows 本地工作站（VS 2022 Build Tools + Antigravity IDE）** 与 **专用 Linux 开发机（`<user>@<linux-dev-host>`，如 `reaticle@linux-dev.reaticle.lan`）** 协同工作流。

### 6.1 双机职责分工与协同流程

1. **Windows 工作站（前端交互、UI 调试与结果后处理）**：
   - 安装轻量 **VS 2022 Build Tools**（不装 VS IDE），在 Antigravity IDE 中使用 `.\make.bat 2022b developer debug ninja` 编译带 `.pdb` 符号的本地版本，用于断点调试 Blender 3D 视口、Reaticle 面板算子与渲染后处理。
   - 正式查看大规模仿真结果时，使用 `.\make.bat 2022b release ninja` 构建高性能发行版加载回传数据。
2. **Linux 开发机（`<user>@<linux-dev-host>`，DEM 核心计算与性能优化）**：
   - 在 Antigravity IDE 中通过 Remote-SSH 连接 `<user>@<linux-dev-host>`，专注 `extern/bullet2`、`intern/rigidbody` 等离散元求解器开发、性能剖析与无头批量仿真：
     ```bash
     # 开发期调试求解器与单元测试
     make developer ninja ccache
     # 无头高性能仿真构建（无 GUI 开销，适合大尺度 DEM 算例与性能压测）
     make headless ninja ccache
     ```
   - 两端通过 `origin`（`TREYWANGCQU/Blender-Reaticle`）的 `reaticle_main` 分支同步代码；Linux 端跑出的 `.blend` 烘焙缓存或导出结果通过共享存储 / `scp` / `rsync` 回传至 Windows 端进行 3D 视口显示与后处理。

### 6.2 单机备选：关键避坑规范（WSL2 场景）

1. **禁止直接在 `/mnt/d/...` 挂载盘中编译 Linux 版本**：
   - 跨 NTFS/9P 协议访问会导致 CMake 与 Ninja 编译速度下降 5~10 倍；
   - Windows 侧的 `core.autocrlf` 或文件权限位容易污染 Linux 侧脚本（如 `.sh` 变成 CRLF 导致无法执行）。
2. **正确做法——双份独立本地克隆（通过本地 Git 路径只读同步）**：
   - Windows 版仓库保留在 NTFS（如 `d:\offices\Github\Blender-Reaticle`），专注 Windows 编译与本地编辑；
   - Linux 版仓库克隆在 WSL2 原生 ext4 文件系统内（如 `~/work/Blender-Reaticle`），在 WSL2 中设置 `core.autocrlf = input`，并拉取 `lib/linux_x64`。
   - 需要验证尚未推送到远端的本地改动时，可直接从 WSL2 通过本地路径拉取 Windows 侧分支（只读 fetch，互不干扰工作区）：
     ```bash
     # 在 WSL2 的 ~/work/Blender-Reaticle 中执行
     git fetch /mnt/d/offices/Github/Blender-Reaticle reaticle_main
     git checkout -B reaticle_main FETCH_HEAD
     make ninja ccache
     ```

### 6.3 Docker 容器可控编译（Rocky Linux 9 示例）

若希望构建出的 Linux 二进制能在任意较新发行版（或超算集群）稳定运行，建议在 WSL2 / Linux 中直接基于 Rocky Linux 9（或 Rocky 8）容器编译：

1. 使用 `build_files/build_environment/linux/linux_rocky9_setup.sh` 准备基础镜像（包含 `gcc-toolset-14`、`cmake`、`ninja-build`、`git-lfs`）。
2. 将 WSL2 ext4 目录中的源码与 `lib/linux_x64` 挂载进容器（`-v ~/work/Blender-Reaticle:/src`），启用 `scl enable gcc-toolset-14` 后执行 `make release ninja` 或 `make headless ninja`。
3. 容器外保留 `build_linux` / `build_linux_release` 缓存目录，即可兼具 **容器级环境可控性** 与 **增量编译秒级响应**。

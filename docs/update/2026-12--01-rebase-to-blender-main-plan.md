# Blender-Reaticle 同步上游 `blender/blender:main` Rebase 与迁移方案

## 1. 目标与硬性边界 (Goal Description)

### 1.1 目标
将当前基于 Blender 2.79b 的本地分支 `reaticle_blender-v2.79b`（`6934d90ab99`）中的 **Reaticle DEM 离散元物理仿真核心特性**，安全、可维护地同步并落地到官方最新主干 `blender/blender:main`。

### 1.2 核心约束与物理边界
- **时间与架构跨度极大**：`HEAD~1`（`32432d91bbe`）为 2018-04-15 的 `v2.79b + 3 commits`，而 `blender/blender:main` 处于 2026 年（跨过 2.80 Depsgraph/Collection/UI 重构、3.x/4.x C→C++ 全面迁移、工具链从 VS2013 升级至 VS2022/C++17+ 等）。
- **单提交高噪声现状**：当前定制代码全部压缩在单个提交 `6934d90ab99` 中，包含 **455 个文件（+144,493 / -81,313 行）**，其中混杂大量构建产物、快捷方式、CRLF 换行符污染与文件权限位变更。
- **直接 `git rebase` 不可行**：若直接对 `6934d90ab99` 执行 `git rebase upstream/main`，将在已删除目录（如 `out/`、`extern/carve`、`doc/python_api/rst/bge.*`、`space_view3d_toolbar.py`）和海量换行符/C→C++ 重命名文件上触发数千处冲突，工程上无法收敛。

---

## 2. 事实锚定与前置依赖 (Fact Grounding & Prerequisites)

### 2.1 已核验的本地仓库事实
| 维度 | 本地实测事实 |
| :--- | :--- |
| **当前分支与提交** | `reaticle_blender-v2.79b` -> `6934d90ab99`（2021-11-02，`Push modification about blender_reaticle`） |
| **基线父提交** | `32432d91bbe`（2018-04-15，`v2.79b-3-g32432d91bbe`） |
| **现有 Remote** | 仅配置了 `origin`（`git@github.com:TREYWANGCQU/Blender-Reaticle.git`），其 `origin/master` 停留在 `59aaf2036ee`（2022-02-17，Blender 3.1 时期） |
| **Git 配置** | `core.autocrlf = true`，`core.filemode = false`（历史上在 Windows 下产生大量 CRLF 与 `100644 <-> 100755` 变更） |
| **实际代码改动量** | 排除 `out/`、`*.lnk`、`doc/`、`LICENSE`、`README.md` 并忽略空白（`-w`）后，**仅约 60+ 个源码/资源文件**有实质改动（`+1,739 / -258` 行） |

### 2.2 尚待执行的前置外部依赖（未执行任何修改前必做）
- **[Requires `git fetch upstream`]**：本地尚未配置 `blender/blender` 官方远端（`https://projects.blender.org/blender/blender.git` 或 GitHub 镜像 `https://github.com/blender/blender.git`），需拉取 `main` 后才能获取目标基线的精确文件布局与签名。
- **[Requires `/collector` & `/researcher`]**：拉取 `upstream/main` 后，需盘点目标基线中以下模块的当前实现与编译环境要求：
  1. `extern/bullet2/` 的当前版本及 `BT_USE_DOUBLE_PRECISION` 兼容性；
  2. `source/blender/blenkernel/intern/rigidbody.cc`、`pointcache.cc`、`unit.cc` 的 C++ 接口与 Depsgraph 评估流；
  3. `source/blender/makesdna/DNA_rigidbody_types.h` 与 `makesrna` 的最新字段布局及已有单位枚举（`PROP_UNIT_*`）；
  4. 着色器节点（`ShaderNode`）在当前 `main` 中的注册与 GPU/Cycles 绑定方式；
  5. Blender 官方当前 Windows 编译依赖库（`make update` / SVN/Git LFS precompiled libs）与 MSVC 版本要求。

---

## 3. 本地分支差异解构 (Current Branch Audit)

对 `6934d90ab99` 按“噪声 vs 核心资产”拆解如下：

### 3.1 必须剥离的噪声（Noise）
1. **构建产物**：`out/build/x64-Debug/...`（约 345 个 CMake/Ninja/MSVC 中间文件）。
2. **无效二进制快捷方式**：`extern/carve/blender - 快捷方式.lnk`。
3. **纯格式/权限噪声**：约 300+ 个仅含 CRLF 换行差异或 `100644 <-> 100755` 权限位变化（`git diff --numstat -w` 显示 `0 0`）的脚本与源码文件（如 `build_files/`、`extern/carve/`、`intern/libmv/`、`tests/`），以及 `extern/glew-es/include/GL/eglew.h`、`glesew.h`、`extern/lzma/history.txt` 的 1 行非业务噪声。
4. **过时文档/声明覆盖**：`LICENSE`、`README.md`、`doc/python_api/rst/bge.logic.rst`、`doc/python_api/rst/info_quickstart.rst`。

### 3.2 Reaticle 核心功能模块清单（需保留并迁移）

| 模块域 | 涉及文件（2.79b 路径） | 核心定制内容 | 迁移至 `main` 冲突/重构风险 |
| :--- | :--- | :--- | :--- |
| **1. 构建与精度** | `CMakeLists.txt` | 全局注入 `-DBT_USE_DOUBLE_PRECISION` | **高**：需与 RBI 桥接层联动确认 `main` 中 Bullet2 及 RigidBody 浮/双精度接口转换无编译错误 |
| **2. Bullet2 内核定制** | `extern/bullet2/src/...`（约 24 个文件，含 `btDbvt*`、`btCollisionDispatcher.cpp`、`btSequentialImpulseConstraintSolver.cpp`、`btDiscreteDynamicsWorld.*`、`btRigidBody.*`） | 镜像增强 AABB 树周期边界检测、ERP/CFM/LSR 求解参数、Christoffel 应力张量、力链（Forcechain）与接触数统计 | **中-高**：Bullet2 上游本身变化较慢，但需核对 `main` 中 Bullet 版本差异，建议以 patch 方式精细移植 |
| **3. RigidBody C-API 桥接** | `intern/rigidbody/RBI_api.h`<br>`intern/rigidbody/rb_bullet_api.cpp` | `RB_dworld_new` 增加周期边界参数、`RB_dworld_set_solver_parameters`、`steps_per_frame`、`RB_body_get_totalforce/totaltorque/chris_stress/Forcechain*`、`RB_body_set_periodic_boundary` | **高**：`main` 中部分接口可能已随 Depsgraph / Bullet 更新微调，需与 `BT_USE_DOUBLE_PRECISION` 同步对齐签名 |
| **4. DNA / 点缓存 / 物理场 / 单位** | `DNA_rigidbody_types.h`、`DNA_object_force.h`<br>`BKE_pointcache.h`、`pointcache.c`、`readfile.c`、`writefile.c`<br>`BKE_unit.h`、`unit.c`、`scene.c`<br>`BKE_effect.h`、`effect.c`、`boids.c`、`dynamicpaint.c`、`particle.c`、`particle_system.c`、`smoke.c`、`softbody.c`、`source/blender/physics/intern/BPH_mass_spring.cpp` | `RigidBodyWorld` 增加 `steps_per_frame`、`erp/cfm/lsr`、周期边界上下限、`length_scale`；`RigidBodyOb` 增加力/力矩/速度/应力/力链数组（注意 8 字节对齐）；`PTCacheMem` 从 8 槽扩至 10 槽（`BPHYS_DATA_TORQUE/CONTACT`）；新增工程物理单位；`pdDoEffectors` 增加 `ob_src` 参数（联动 8 个调用方）；`scene.c` 将默认 `frs_sec` 改为 50 | **极高**：2.80+ 已将 `RigidBodyWorld.group` 改为 `Collection`，`readfile/writefile` 转为 `.cc`，且新版 Blender 已内置部分新单位枚举（需去重避让冲突）；`pdDoEffectors` 签名变更需同步覆盖 `physics/` 模块；`frs_sec = 50` 属于全局默认行为变更，需确认是否沿用 |
| **5. RNA 与场景设置** | `RNA_types.h`、`makesrna.c`、`rna_rna.c`<br>`rna_rigidbody.c`、`rna_scene.c` | 暴露上述单位、周期边界、求解器、力链/应力只读属性与场景参数 | **极高**：`PROP_UNIT_*` 枚举值在 `main` 中已有新增，必须重新分配不冲突的枚举 ID；`makesrna` 内部结构已升级 |
| **6. 着色器节点（未接线草稿）** | `source/blender/nodes/shader/nodes/node_shader_rigidbody_info.c` | 定义 `RigidBody Info` 节点骨架（**注：在 `6934d90ab99` 中未接入 `NOD_shader.h`、`nodes/CMakeLists.txt` 与节点注册表，属孤立未完成文件**） | **可选补全**：若确需在渲染视图输出刚体属性，需按 `main` 的 C++ Shader Node 及 Cycles/EEVEE 属性绑定机制重新设计并注册；不阻塞主干迁移 |
| **7. UI 与操作器** | `release/scripts/startup/bl_operators/rigidbody.py`<br>`bl_ui/properties_physics_rigidbody.py`<br>`bl_ui/properties_scene.py`<br>`bl_ui/space_view3d_toolbar.py` | 刚体物理面板、周期边界与求解器参数面板、场景单位与刚体操作器 | **极高**：2.80+ 删除了 `space_view3d_toolbar.py`，UI 布局与面板类命名（`scripts/startup/bl_ui/`）已大幅调整 |
| **8. 品牌资源（可选）** | `release/datafiles/splash.png`、`splash_2x.png`、`startup.blend` | Reaticle 启动图与默认场景 | **低**（注意旧版 2.79 `startup.blend` 不宜直接覆盖 `main`，建议仅保留 splash 或基于新版重制） |

---

## 4. 方案比选与推荐架构 (Strategy Selection)

面对 `2.79b -> main` 的跨代跃迁，存在两种可执行路径：

| 方案 | 核心做法 | 优点 | 缺点与风险 | 结论 |
| :--- | :--- | :--- | :--- | :--- |
| **方案 A：清洗提取 + 基于 `main` 分层重构移植（Clean-Patch & Modular Port）** | 1. 在 2.79b 上剥离噪声，将 `6934d90ab99` 拆分为 6 个干净的逻辑提交（或 patch 集）；<br>2. 从 `upstream/main` 新建工作分支 `reaticle_main`；<br>3. 按底层到上层依赖顺序（Bullet2 + CMake/RBI → DNA/RNA_types → BKE/Physics/Loader/RNA → UI/可选 Shader）逐层合入并适配新版 API。 | - 彻底清除历史垃圾与 CRLF 污染<br>- 避免在已废弃的中间版本（2.8x/3.x）上重复解决同一冲突<br>- 提交历史清晰，后续可常规 `git rebase upstream/main` | 首次移植时需一次性适配 2.80~4.x/5.x 的 API 演进 | **强烈推荐** |
| **方案 B：多里程碑阶梯 Rebase（2.79b → 2.83 LTS → 3.6 LTS → 4.2 LTS → main）** | 先清洗分支，再依次向各 LTS 标签执行 `git rebase` 并修复编译。 | 每个 LTS 节点可独立验证过渡态 | **工作量放大 3~4 倍**：UI/Depsgraph/C++ 迁移会在多个 LTS 之间反复冲突与返工，无必要消耗 | 不推荐 |

> **关键认知**：真正的 `git rebase` 能力依赖于“干净、原子化的本地提交历史”。**先清洗拆分，再以 `upstream/main` 为新基线分层移植**，完成后即可在未来持续使用标准的 `git pull --rebase upstream main` 跟进官方主干。

---

## 5. 可执行实施计划 (Work Breakdown Structure)

推荐执行拓扑：**`Single`（单会话串行推进）**。由于各层之间存在强编译与符号依赖（Bullet2 → RBI → DNA/RNA → BKE → UI），不建议拆分为并行写任务。

### Wave 0：安全备份与远端初始化（零风险准备）
1. **备份当前分支**：
   ```bash
   git branch backup/reaticle_blender-v2.79b reaticle_blender-v2.79b
   ```
2. **添加官方上游远端并拉取 `main`**：
   ```bash
   git remote add upstream https://projects.blender.org/blender/blender.git
   git fetch upstream main --tags
   ```
   *(若访问受限，可使用 GitHub 官方镜像 `https://github.com/blender/blender.git`。)*
3. **固定本地 Git 换行与权限策略**：在仓库内确认 `.gitattributes` 生效，避免后续移植再次引入大规模 CRLF/mode 污染。

### Wave 1：本地 2.79b 分支去噪与原子化拆分
目标：产出一个**无构建产物、无换行/权限噪声、按模块切分**的干净基线分支 `reaticle_clean-v2.79b`，并导出对应 `.patch` 序列作为移植蓝本。
1. 基于 `32432d91bbe` 创建临时清洗分支：
   ```bash
   git checkout -b reaticle_clean-v2.79b 32432d91bbe
   ```
2. 从 `6934d90ab99` 仅检出实质改动文件（排除 `out/`、`*.lnk`、`LICENSE`、`README.md`、`doc/`、`extern/glew-es/`、`extern/lzma/history.txt` 及 `git diff --numstat -w` 中 `0 0` 纯权限变更文件），统一转换为 LF 并保持 `core.filemode=false` 后分域提交。
3. 按编译依赖顺序拆分为 **6 个原子提交**：
   - `commit 1`: `[Bullet2] Add periodic boundary AABB, stress & forcechain solver extensions` (`extern/bullet2/`)
   - `commit 2`: `[Build/RigidBody] Enable BT_USE_DOUBLE_PRECISION and extend RBI_api / rb_bullet_api` (`CMakeLists.txt`, `intern/rigidbody/`)
   - `commit 3`: `[DNA] Extend RigidBodyWorld/Ob, object_force structs and RNA unit types` (`source/blender/makesdna/`, `source/blender/makesrna/RNA_types.h`)
   - `commit 4`: `[BKE/Physics/Loader] Extend PointCache(10 slots), RigidBody, units, pdDoEffectors and scene FPS` (`source/blender/blenkernel/`, `source/blender/physics/intern/BPH_mass_spring.cpp`, `source/blender/blenloader/`)
   - `commit 5`: `[RNA] Expose DEM properties, units and scene settings` (`source/blender/makesrna/`)
   - `commit 6`: `[UI/Assets/Drafts] Add Reaticle rigidbody operators, panels, splash and unlinked shader draft` (`release/scripts/`, `release/datafiles/splash*.png`, `source/blender/nodes/shader/nodes/node_shader_rigidbody_info.c`)
4. 使用 `git format-patch 32432d91bbe..reaticle_clean-v2.79b -o docs/update/patches/` 导出干净补丁集（后续仅作参考移植依据，不直接盲目 `am`）。

### Wave 2：基于 `upstream/main` 搭建新基线与编译环境验证
1. 基于 `upstream/main` 创建目标分支：
   ```bash
   git checkout -b reaticle_main upstream/main
   ```
2. 按照 `upstream/main` 官方构建指南拉取预编译依赖库并完成**纯上游基线编译验证**（确保后续任何编译失败都能 100% 归因于 Reaticle 移植代码）。
3. 调用 `/collector` 盘点 `reaticle_main` 中对应模块的当前路径与签名变化（重点确认 `.c` → `.cc` 重命名与 Depsgraph 接口）。

### Wave 3：自底向上分层移植与适配
严格按依赖顺序逐层移植（与 Wave 1 依赖拓扑对齐），每完成一层必须通过独立编译：
1. **Layer 1 — Bullet2 + Build & RBI Bridge**：
   - 移植 `extern/bullet2/` 的周期边界与应力/力链扩展；
   - 同步移植 `intern/rigidbody/RBI_api.h`、`rb_bullet_api.cpp` 并启用 `-DBT_USE_DOUBLE_PRECISION`（两者绑定在同一编译门禁内，避免全局开启双精度后尚未适配的 `rb_bullet_api.cpp` 触发 `float`/`btScalar` 编译失败）。
2. **Layer 2 — DNA & `RNA_types.h`**：
   - 对比 `main` 的 `DNA_rigidbody_types.h` 与 `DNA_object_force.h`，按当前 DNA 对齐规则（`DNA_DEFINE_STRUCT` / 8 字节对齐）合入新字段；
   - 核对 `RNA_types.h` 枚举 ID，跳过或映射上游已新增的单位（如 Temperature/Power），仅保留缺失的 DEM 专用单位。
3. **Layer 3 — BKE / Physics / Loader / RNA**：
   - 移植 `BKE_unit.h` / `unit.cc`；
   - 将 `PTCacheMem` 扩展至 10 槽并适配 `blenkernel/intern/pointcache.cc`、`readfile.cc`、`writefile.cc`；
   - 将 `BKE` 刚体同步逻辑适配到 `main` 的 **Depsgraph (`DEG_get_evaluated_object` / CoW)** 架构；
   - 移植 `BKE_effect.h` / `effect.cc` 的 `pdDoEffectors(..., ob_src)` 签名变更及 `boids.cc`、`dynamicpaint.cc`、`particle.cc`、`particle_system.cc`、`smoke.cc`、`softbody.cc`、`source/blender/physics/intern/BPH_mass_spring.cpp` 全部 8 个调用方；
   - 经人工确认后按需合入 `scene.cc` 默认 FPS=50；
   - 更新 `rna_rigidbody.cc`、`rna_scene.cc`、`rna_rna.cc`、`makesrna.cc`。
4. **Layer 4 — UI & 可选 Shader Node**：
   - 弃用已删除的 `space_view3d_toolbar.py`，将 UI 面板与操作器移植至当前 `scripts/startup/bl_ui/` 与 `bl_operators/`；
   - **可选扩展**：`node_shader_rigidbody_info.c` 在 2.79b 原分支未完成注册与接线，仅当明确需要 Cycles/EEVEE 刚体属性节点时，按 `main` 的 C++ Shader Node 规范重新实现并注册。

### Wave 4：后续常态化跟进 `blender/blender:main` 机制
完成 `reaticle_main` 落地并保持提交按上述 6 层结构整洁组织后，日常同步上游只需执行：
```bash
git fetch upstream main
git rebase upstream/main
```
若需同步至个人 GitHub 仓库：
- 保留 `reaticle_blender-v2.79b` 作为历史归档分支不动；
- 将新分支推送至 `origin/reaticle_main`（或经确认后替换默认开发分支）。

---

## 6. 验证与质量门禁 (Verification Plan)

1. **基线门禁**：`reaticle_clean-v2.79b` 仅保留有效源码与资源改动，`git diff --stat -w` 中零 `out/`、零 `.lnk`、零 `0 0` 纯权限变更、零 `extern/glew-es/` 与 `extern/lzma/history.txt` 噪声。
2. **分层编译门禁**：Wave 3 每一层合入后，Blender 全量编译（含 `makesdna`、`makesrna` 代码生成阶段）零错误通过。
3. **功能回归验证**：
   - 周期性边界（X/Y/Z 开关与上下限）下颗粒穿越边界碰撞连续性；
   - `steps_per_frame`、ERP/CFM/LSR 参数调节及 PointCache（10 槽力/力矩/接触数据）烘焙与读取；
   - Python API 读取颗粒速度、受力、力矩、Christoffel 应力、力链 ID/法向/力值；
   - 物理场（`pdDoEffectors`）对粒子、布料（`BPH_mass_spring.cpp`）、柔体、流体调用方无行为回归；
   - **可选扩展门禁**（仅当确认启用时）：`RigidBody Info` 着色器节点在渲染视图中正常输出数据。

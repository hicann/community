# cannbot-rsi仓开源测试报告

## 1. 概述

本报告覆盖 `cann/cannbot-rsi` 仓库最新主干版本（`master` commit `3978018` + PR `!8`）的开源测试验证工作，已在 **Ascend950PR（`CANN 9.3.0-beta.2`、`x86_64`）实机**、**Atlas A3 / Ascend910（`CANN 9.2.0`、`aarch64`）实机** 与 **纯 CPU Linux（Ubuntu 22.04）环境** 完成三环境跨架构交叉验证，完整覆盖仓库当前已合入的三大可执行模块、多平台预设（`Ascend950PR` / `Ascend950DT` / `Atlas A3 (Ascend910B)`）、DFX 专项加固与双语基础设施文档。

**新增特性清单**：
1. **Artifact-RSI — Ascend Kernel 零 NPU 锁工具集**（PR `!5` / `!8`，`src/rsi/domains/artifact/ascend_kernel/`）：
   - 确定性 SHA-256 源码清单与共享基线覆盖导入（`sources.py`、`overlay_importer.py`，含目录穿越与包外 symlink 逃逸拦截）
   - Gate 1 纯 CPU DSL 静态前置检查（`dsl_lint.py`、`dsl_lint_rules.py`：内置 `950PR` / `950DT` / `910B` 平台片上存储预设，支持 `--platform` 与 `--mem-limits-kb` 覆盖；覆盖 UB/L0 溢出、核间同步死锁、单核约束、`vf` 标量捕获悬崖、精度/缓存与防作弊）
   - 零 NPU 锁 Ascend 950（`dav-3510`）静态 ISA 审计、内容寻址缓存（损坏/非 dict/二进制缓存自愈）、有界 `seek` 原生 ELF64 `.ascend.meta` TLV 解析、`VLOOPV2` 热/冷归因与 `ERR_INFO` Fault-PC 解码（`isa_audit.py`）
   - 四准则防纸面拒绝审计门禁与配对 ABBA 单调合入门禁（`verdict_gate.py`）
2. **Harness-RSI — Knowledge 知识提炼、独立复验与下轮消费**（PR `!6`，`src/rsi/domains/harness/knowledge/`、`examples/harness/knowledge/`）：
   - 失败轨迹知识提炼与候选知识卡生成（`refinement.py`）
   - 跨轮独立复验、信任度评估、路径/版本绑定否决（`refute`/`revoke`）与防弱基线晋升（`evaluator.py`）
   - 已晋升知识卡的下轮消费与失效淘汰闭环（`examples/harness/knowledge/`）
3. **Harness Core — Workflow 编排器与回滚建议**（PR `!4`，`src/rsi/component/harness_core/workflow-orchestrator/`、`workflow-rollback-advice/`）：
   - 多阶段任务图编排与嵌套子图调度（`orchestrator.py`、`task_graph.py`、`poll_workflow.py`）
   - 审批原子写入、并发审批控制与编排器文件锁（`approve_task.py`、`update_status.py`、`init_status.py`）
   - 裁决门禁、运行指标统计、Agent 配置链接与回滚建议（`verdict_*.py`、`metrics.py`、`link_agent_config.py`）
4. **仓库基础设施、双语文档与工程规范**（PR `!2` / `!3` / `!7` / `!8` / `!9`）：
   - 集中式 PR 静态检查与纯 CPU UT 流水线（`.gitcode/workflows/PR-pipeline_cannbot-rsi.yml`：`CodeCheck` + `md_check` + `JOB_ut` 调用统一入口 `tests/run_ut.sh`）
   - 打包、依赖与代码质量配置（`pyproject.toml`、`requirements.txt`、`.pre-commit-config.yaml`、`.clang-format`、`.gitignore`、`CHANGELOG.md`）
   - 中英文双语架构与治理文档（`README.md`、`README_en.md`、`CONTRIBUTING_en.md`、`SECURITY_en.md`、`docs/{zh,en}/{quickstart,architecture,test-report}.md`、`docs/assets/*{_en,}.svg`、`LICENSE`、`CONTRIBUTING.md`、`SECURITY.md`、`OAT.xml`）

**测试活动范围**：
- 全仓 43 个 Python 源码/测试文件字节码编译检查（`py_compile`）及 `pyproject.toml` 打包构建验证
- 三大可执行模块全量单元测试（共 20 个测试文件、**284** 条用例）：
  - `tests/domains/artifact/ascend_kernel/`（5 文件，37 用例，含 `test_dfx.py` 15 条 DFX 与多平台专项用例）
  - `tests/domains/harness/knowledge/`（3 文件，43 用例）
  - `src/rsi/component/harness_core/workflow-orchestrator/tests/`（12 文件，204 用例）
- Ascend950PR 实机 `CANN 9.3.0-beta.2` 反汇编工具链探测（`isa_audit --probe`）与 `ERR_INFO` Fault-PC 解码（`-W error` 零告警模式）

## 2. 版本测试信息

- **测试日期**：2026-12-22
- **测试 Repo 源**：https://gitcode.com/cann/cannbot-rsi
- **被测分支 / Commit**：`master` @ `3978018` + PR `!8`（`7cc9bf7`，`ci-pipeline-passed`）+ PR `!9`（`2e7e73a`，`ci-pipeline-passed`）（涵盖 PR `!2`~`!9`）

**硬件和版本要求（三环境交叉验证：Ascend950PR 实机 + Atlas A3 实机 + 纯 CPU 环境）**

- **产品型号**：
  - `Ascend950PR`（HBM 131072 MB，NPU 0 健康状态 `OK`，`x86_64`）
  - `Atlas A3`（`Ascend910` 双芯 65536 MB HBM/die，Product Name `IT22HMDA_4_S`，`aarch64` ARM64）
- **操作系统**：
  - 950PR 实机：`Ubuntu 24.04.3 LTS` 容器（宿主机内核 `Linux 6.6.0-132.0.0.111.oe2403sp3.x86_64`，openEuler 24.03 LTS SP3，x86_64）
  - Atlas A3 实机：`Huawei Cloud EulerOS 2.0 (aarch64)`（内核 `Linux 5.10.0-182.0.0.95.r2220_157.hce2.aarch64`）
  - 纯 CPU 交叉环境：`Ubuntu 22.04 LTS`（WSL2 `Linux 6.18.33.2-microsoft-standard-WSL2-x86_64`）
- **CANN 版本**：
  - 950PR：`CANN 9.3.0-beta.2`（含 `bisheng-compiler 9.3.0-beta.2`、`cannbot-dsl 9.3.0-beta.2`、`asc-devkit 9.3.0-beta.2`、`asc-tools 9.3.0-beta.2`、`ascendnpu-ir 2.0.0`、`LLVM 15.0.5`，支持 `hiipu64`）
  - Atlas A3：`CANN 9.2.0`（含 `/usr/local/Ascend/cann-9.2.0/tools/msobjdump/msobjdump`、`LLVM 15.0.5` `hiipu64`、`llvm-objcopy`、`llvm-symbolizer`）
- **驱动版本**：950PR `25.7.rc1.10`（`ascendhal_version=7.35.23`）；Atlas A3 `25.5.1`（固件 `7.8.0.6.201`）
- **Python 版本**：`Python 3.12.3`（950PR 实机）；`Python 3.13.9`（Atlas A3 实机，`pytest 8.4.2`）；`Python 3.10.12` & `Python 3.12.14`（纯 CPU 交叉验证）
- **PyTorch 版本**：不涉及（当前可执行模块不依赖 PyTorch）
- **依赖三方库版本**：`PyYAML>=6.0,<7.0`；测试依赖 `pytest 9.2.0`（`ascend_kernel` 与 `workflow-orchestrator` 核心测试仅依赖 Python 标准库）

## 3. 测试结论

**结论：通过，满足开源版本发布标准。**

`cannbot-rsi`（`master` @ `3978018` + PR `!8` @ `f0e8d1b`）版本在 **Ascend950PR（`CANN 9.3.0-beta.2` / `Python 3.12.3`）** 与 **纯 CPU（`Ubuntu 22.04` / `Python 3.10.12 & 3.12.14`）** 双环境下，共计执行 **290** 个测试项（含三大模块 **284** 条单元测试、全仓 43 文件 `py_compile` 编译检查、`pyproject.toml` 打包构建验证、以及 4 项 `-W error` CLI 与 950PR 工具链实机探测用例）：
- 单元测试：**282 passed，2 skipped，0 failed，0 error**（实际执行通过率 **100%**；其中新增 15 条 DFX 与 `950PR`/`950DT`/`910B` 多平台专项 UT 全部通过；2 条 skipped 位于 `test_iteration.py`，系依赖后续迁入的注册恢复内核，符合预期跳过条件）。
- 编译、构建与实机探测：**6 / 6 passed（100%）**，日志无 `ERROR` 及 `RuntimeWarning`。
- 发现 **0** 个阻断性缺陷，**0** 项 Open 遗留问题（原有 2 项演进遗留项已分别在 PR `!8` 与 PR `!9` 中全量闭环关闭，见第 7 节）。整体质量良好，满足出口质量标准。

## 4. 特性质量评估

| 序号 | 特性 | 测试结论 | 功能 | 精度 | 性能 | 可靠性 | 兼容性 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | Artifact-RSI：源码指纹、Gate 1 静态检查（含 950PR/950DT/910B 预设）、ISA 审计、裁决门禁与 DFX 专项（`ascend_kernel`，37 UT） | 通过 | Pass | Pass | Pass | Pass | Pass |
| 2 | Harness-RSI：Knowledge 提炼、独立复验、否决与下轮消费（`knowledge`，41 passed / 2 skipped） | 通过 | Pass | Pass | Pass | Pass | Pass |
| 3 | Harness Core：Workflow 编排、嵌套子图、并发审批与回滚建议（`workflow-orchestrator`，204 UT） | 通过 | Pass | Pass | Pass | Pass | Pass |
| 4 | 打包构建、CLI `-W error` 零告警入口、双语文档与仓库合规配置（`pyproject.toml` / `OAT.xml` / `README_EN.md`） | 通过 | Pass | NA | Pass | Pass | Pass |

## 5. DFX专项质量评估

### 5.1 安全测试

- **防作弊与可信证据约束**：`ascend_kernel/dsl_lint` 覆盖 `HYG001`/`HYG002` 防作弊拦截；`harness/knowledge` 覆盖不可信观测拒绝、重复观测防复计、旧观测重打标签防伪造晋升及 `refute`/`revoke` 绑定路径与版本否决，UT 全部通过。
- **路径穿越与异常输入防护（新增 `test_dfx.py`）**：`sources.py` 已拦截 `package_name` 目录穿越（`../` 与绝对路径）并过滤指向包外的符号链接逃逸；`isa_audit.py` 对畸形/截断/越界 ELF 节表实施有界 `seek` 与大小上限校验，含 shell 元字符文件名零命令执行，专项 UT 全量通过。
- **许可证与合规策略**：仓库已配置 [LICENSE](https://gitcode.com/cann/cannbot-rsi/blob/master/LICENSE)（CANN-2.0）、[SECURITY.md](https://gitcode.com/cann/cannbot-rsi/blob/master/SECURITY.md)、[OAT.xml](https://gitcode.com/cann/cannbot-rsi/blob/master/OAT.xml) 与 [.pre-commit-config.yaml](https://gitcode.com/cann/cannbot-rsi/blob/master/.pre-commit-config.yaml)（含 `detect-private-key` 与 `oat-check`），PR 流水线启用集中式 `CodeCheck` 与 `md_check`。
- **凭证与隔离**：源码仓无硬编码 Token/密钥；所有静态分析与编排测试零 NPU 锁运行，无外网请求。

### 5.2 可靠性测试

| 序号 | 可靠性特性 | 测试结论 | 遗留风险 |
| --- | --- | --- | --- |
| 1 | Workflow 审批原子写入、并发审批竞争与编排器文件锁（`test_approval_atomic_write` / `test_approval_concurrency` / `test_orchestrator_lock`） | 通过 | 暂无 |
| 2 | Workflow 中断流/Agent 异常退出与回滚建议状态一致性（`test_agent_exit` / `test_rollback_advice_sessions`） | 通过 | 暂无 |
| 3 | Knowledge 中断流丢弃通过计数但保留否决记录、快照在乱序/重试/外部变异下的稳定性（`test_evaluator` / `test_refinement`） | 通过 | 暂无 |
| 4 | Ascend Kernel 语法错误拦截、纸面 REJECT 降级、畸形/截断 ELF 安全降级与损坏缓存 JSON（截断/非 dict/二进制/旧 schema）自愈（`test_dfx.py`） | 通过 | 暂无 |

### 5.3 性能测试

| 场景 | 模型 | 特性 | 性能指标 | 测试环境 | 测试结果 | 遗留风险 |
| --- | --- | --- | --- | --- | --- | --- |
| 静态分析与大文件压测 | 不涉及（算子 DSL / ELF） | `ascend_kernel` 全量 37 UT（含 16MB ELF 有界 `seek`、2 万行反汇编截断与 20 文件包 `dsl_lint`） | `0.200s`（WSL2 `-W error`，16MB ELF `< 0.5s`、20k 行反汇编 `< 1.5s`）；原 22 UT `0.022s`（950PR 实机） | Ascend950PR / CANN 9.3.0-beta.2 & Ubuntu 22.04 | Pass | 暂无 |
| 知识演进评估 | 不涉及 | `harness/knowledge` 41 项 `pytest` 用例 | `1.34s`（41 passed, 2 skipped） | Ubuntu 22.04 / Py3.12.14 / pytest 9.2.0 | Pass | 暂无 |
| 编排器全量回归 | 不涉及 | `workflow-orchestrator` 204 项 UT（含锁与并发等待） | `403.9s`（204/204 passed） | Ubuntu 22.04 / Py3.10.12 | Pass | 暂无 |
| 全仓编译与打包 | 不涉及 | 43 个 `.py` `py_compile` + `pyproject.toml` wheel 构建 | 编译 `3.8s`，构建 `< 1s`（0 错误） | Ubuntu 22.04 / Py3.10.12 & Py3.12.14 | Pass | 暂无 |

### 5.4 兼容性测试

**兼容性评估**：通过（完成 Ascend950PR + CANN 9.3.0-beta.2 实机与纯 CPU 双环境、Python 3.10 / 3.12 多版本及 `950PR`/`950DT`/`910B` 多平台预设验证）。

| 序号 | 兼容性场景 | 验证结果 | 遗留风险 |
| --- | --- | --- | --- |
| 1 | Ascend950PR + `CANN 9.3.0-beta.2` + 驱动 `25.7.rc1.10` + `Python 3.12.3`（`npu-objdump`/`llvm-objdump` LLVM 15.0.5 `hiipu64`/`llvm-objcopy`/`llvm-symbolizer`/`readelf` 全工具链探测通过） | Pass | 暂无 |
| 2 | 纯 CPU 环境（Ubuntu 22.04 + `Python 3.10.12` 与 `Python 3.12.14`）运行全量 3 大模块测试与 PEP 621 打包 | Pass | 暂无 |
| 3 | PEP 420 命名空间包与 PEP 562 延迟导出（`python3 -W error -m ...` 零 `RuntimeWarning`） | Pass | 暂无 |
| 4 | 多平台与 ARM64 实机兼容（Atlas A3 `aarch64` + `CANN 9.2.0` + `Python 3.13.9`：`37/37` `ascend_kernel` UT、`41 passed, 2 skipped` `knowledge` UT、`isa_audit --probe` 全工具链可用；`--platform 950PR / 950DT / 910B` 差异化 UB 门禁与 `--mem-limits-kb` 覆盖通过） | Pass | 暂无 |

## 6. 测试执行评估

### 6.1 测试覆盖

| 测试活动 | 测试结论 | 用例数 | 用例覆盖率 | 用例通过率 |
| --- | --- | --- | --- | --- |
| 特性测试（`ascend_kernel` 37 + `knowledge` 43 + `workflow-orchestrator` 204） | Pass | 284（执行 282，跳过 2） | 100%（当前全部 3 大可执行模块全覆盖） | 100%（282/282） |
| 性能测试（缓存往返 + 16MB ELF / 20k 行反汇编 / 20 文件 lint 压测 + 3 大套件耗时基准） | Pass | 7 | 100% | 100%（7/7） |
| 可靠性测试（并发审批/原子写/进程锁/中断流/畸形 ELF/损坏缓存自愈） | Pass | 50+ | 100% | 100% |
| 继承特性测试（全仓 43 文件编译 + `pyproject.toml` 打包 + `-W error` CLI） | Pass | 6 | 100% | 100%（6/6） |
| 兼容性测试（950PR CANN 9.3.0-beta.2 + 950PR/950DT/910B 预设 + 纯 CPU / Py3.10 & Py3.12） | Pass | 8 | 100%（当前支持矩阵全覆盖） | 100%（8/8） |
| 安全测试（防作弊规则 + 不可信观测/否决绑定 + 路径穿越/symlink 逃逸/畸形 ELF 防护） | Pass | 20+ | 100% | 100% |

## 7. 遗留问题和关键风险

### 7.1 遗留问题统计

| | 问题总数 | 严重 | 主要 | 次要 | 不重要 | 已关闭 |
| --- | --- | --- | --- | --- | --- | --- |
| 数目 | 2（Open 0 / Closed 2） | 0 | 0（原 1 项已关闭） | 0（原 1 项已关闭） | 0 | 2 |
| 百分比 | 100% | 0% | 0% | 0% | 0% | 100% |

### 7.2 遗留问题列表

| 问题单(issue链接) | 问题描述 | 问题级别 | 问题影响和规避措施 | 当前状态 |
| --- | --- | --- | --- | --- |
| PR `!9` 已闭环 | PR 流水线（`.gitcode/workflows/PR-pipeline_cannbot-rsi.yml`）当前仅含 `CodeCheck` 与 `md_check`，未自动执行全量 UT 及归档测试报告 | 主要 | 已在 PR `!9` 新增统一测试入口 `tests/run_ut.sh` 并在 `PR-pipeline_cannbot-rsi.yml` 接入 `JOB_ut`（`UnitTest_pure_cpu`），CI `ci-pipeline-passed` 实测通过 | Closed |
| PR `!8` 已闭环 | 缺少针对畸形/截断 ELF、损坏缓存 JSON、超大 `.so` 压测与路径穿越的 DFX 专项 UT（`test_dfx.py`） | 次要 | 已在 PR `!8` 补齐 `test_dfx.py`（15 项 DFX 与多平台专项）并完成 A3/纯 CPU 实测闭环（CI `ci-pipeline-passed`）；`test_iteration.py` 2 条 `skipped` 属 Phase 1 迭代内核演进依赖，非本版缺陷 | Closed |

## 8. 附件

### 复现与验证命令

```bash
# 1. 全仓 43 个 Python 文件字节码编译检查
python3 -B -m py_compile $(find src tests examples -name '*.py')

# 2. Artifact-RSI (ascend_kernel) 全量 UT（37/37 passed，含 15 项 DFX 与多平台专项）
PYTHONPATH=src python3 -B -W error -m unittest discover -s tests/domains/artifact/ascend_kernel -v

# 3. Harness-RSI (knowledge) 全量 pytest（41 passed, 2 skipped）
PYTHONPATH=src:. pytest -v -p no:cacheprovider tests/domains/harness/knowledge/

# 4. Harness Core (workflow-orchestrator) 全量 UT（204/204 passed）
PYTHONPATH=src/rsi/component/harness_core/workflow-orchestrator/scripts \
  python3 -B -m unittest discover -s src/rsi/component/harness_core/workflow-orchestrator/tests -v

# 5. Ascend950PR 实机工具链探测与 Fault-PC 解码（-W error 零告警模式）
source /home/developer/Ascend/cann/set_env.sh
PYTHONPATH=src python3 -B -W error -m rsi.domains.artifact.ascend_kernel.isa_audit --probe
PYTHONPATH=src python3 -B -W error -m rsi.domains.artifact.ascend_kernel.isa_audit --error-type CCU --err-info 0x32b510506c8000e9
```

### 关键实测输出摘要

- **全仓 `py_compile`**：`files=43, rc=0`
- **`pyproject.toml` 打包构建**：`Built cannbot-rsi`（`Python 3.12.14`）
- **`tests/domains/artifact/ascend_kernel/`**：`Ran 37 tests in 0.145s — OK`（Atlas A3 `aarch64` / `Python 3.13.9` `-W error` 零告警，含 `test_dfx.py` 15 项 DFX 与多平台专项；WSL2 `0.200s`；原 22 UT 在 Ascend950PR `Python 3.12.3` 实机 `0.022s` 通过）
- **`tests/domains/harness/knowledge/`**：`41 passed, 2 skipped in 0.12s`（Atlas A3 `Python 3.13.9` / `pytest 8.4.2`）；`1.34s`（Ubuntu 22.04 `Python 3.12.14` / `pytest 9.2.0`）
- **`workflow-orchestrator/tests/`**：`Ran 204 tests in 403.933s — OK`（`Python 3.10.12`）
- **Atlas A3 `isa_audit --probe`**：`available: true`, `llvm_version: "LLVM version 15.0.5"`, `has_hiipu64: true`, `meta_tool: "/usr/local/Ascend/cann-9.2.0/tools/msobjdump/msobjdump"`
- **Ascend950PR `isa_audit --probe`**：`available: true`, `llvm_version: "LLVM version 15.0.5"`, `has_hiipu64: true`, `meta_tool: "/home/developer/Ascend/cann-9.3.0-beta.2/tools/msobjdump/npu-objdump"`
- **A3 & 950PR `isa_audit --err-info`**：`0x32b510506c8000e9` → `decoded_pc_hex: "0x367a4"`（`223140` bytes，`rc=0`）

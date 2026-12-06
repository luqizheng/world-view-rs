# PRA-03 G2 独立设计审查报告

- 日期：2026-12-06
- 审查对象：luqizheng/worldview PR #118（`docs/pra-03-g2-design-preparation`），新增 `docs/map-engine/PRA-03-G2-DESIGN-REVIEW-AND-IMPLEMENTATION-PREP-v0.1.md`（174 行）与 `plan.md` §10.69（13 行）。纯文档 PR，未触及生产代码——与授权边界一致。
- 审查基线：master @ `9f540ed7a8df7704eb5ed2e7f044841c442d5b48`，PR 分支 HEAD `75500b0`。
- 审查方式：fresh clone + 全量源码比对（Scene/Presentation/Publication/Desktop Rendering 全部关键类型逐行核验）。

## A. 总体结论

**APPROVED_WITH_FOLLOW_UP**

PR #118 的设计文档与源码事实高度吻合（逐条核实见下表），架构方向正确、克制，未发现事实性错误。但有 2 项设计内容（异步构建、ViewportGeneration 二次校验）在当前证据下属于超前设计，建议在 G2 实施授权前收窄；Taskbook V0.5 的 G2/G5 验收重复已由文档正确识别，需在 G2 开工前以文档修订落定。

**源码事实核验（全部通过）**：

| 设计文档声明 | 源码证据 | 结论 |
|---|---|---|
| SceneSnapshot/SceneLayer/SceneContentItem 不可变 | `SceneSnapshot.cs:41-158`、`SceneLayers.cs`、`SceneItems.cs:35-83`，私有 ImmutableArray 复制 | ✓ |
| SnapshotVersion 是发布器生命周期计数，非内容版本 | `SceneSnapshot.cs:52`；`SceneSnapshotPublisher.cs:125-143` 唯一分配点 | ✓ |
| RenderBounds 已含 marker/stroke 余量 | `SceneItems.cs:69` `RenderBounds = geometryBounds.Expand(renderMargin)`；margin 计算含 `MarkerRadius + StrokeWidth/2`（Point, :107）与 `StrokeWidth/2`（Line/Polygon） | ✓ |
| SceneBounds 无矩形相交操作 | `SceneContentModel.cs:17-101` 仅 Empty/FromCorners/Expand/Union | ✓ |
| 渲染器遍历 MapGeometry 层、按 Order 排序、Polygon→Line→Point | `MapSceneRenderer.cs:60-72` | ✓ |
| Publisher.Current 原子引用、Dispose 不清空快照 | `SceneSnapshotPublisher.cs:51`（Volatile.Read）、`:344-350` | ✓ |
| Detach 临时、RequestClose 终态三阶段 | `MapViewportBinding.cs:626-629`、`:234-309` | ✓ |
| 相机为轴对齐 pan+uniform zoom、无旋转/非均匀缩放 | `ViewportTransform.cs:49-57`：`w/2 + (x-cx)*zoom` 线性轴对齐式 | ✓ |
| 装配/发布在协调器锁内、异步 Asset 加载经 `ConfigureAwait(false)` | `PresentationRequestCoordinator.cs`（19 处 gate/ConfigureAwait 命中） | ✓ |
| 生产树中无任何空间索引/culling 实现 | 全源码检索确认 | ✓ |

## B. 发现的问题

### P1-1 — Taskbook V0.5 G2 Gate 与 G5 Gate 验收重复（文档缺陷，已正确识别，需在 G2 开工前修订）

- **位置**：`PRA-03-IMPLEMENTATION-TASKBOOK-v0.5.md:205`（G2 Gate："renderer pixels match the uncullled reference renderer for identical frames"）vs `:254`（G5 Gate 同语义）；另 §6 测试矩阵 `:274`「indexed vs uncullled pixel equivalence」未标注归属阶段。
- **影响**：按字面执行会把测试用渲染器接入（非生产接入）提前拖入 G2，扩大 G2 范围并引入不必要的渲染集成工作。
- **修正**：采纳 PR #118 §8 的划分——G2 = 索引/查询正确性 + 线性 Oracle 等价 + 保守候选完整性 + 精确快照绑定 + 生命周期；G5 = 生产渲染器接入 + indexed/unculled 像素等价。修订时同步给 §6 矩阵的 Rendering 行标注「G5」。**文档-only 修订，阻止 G2 实施启动（不阻止 PR #118 本身批准）。**
- **是否阻止 G2 实现**：是（开工前需完成该文档修订）。

### P2-1 — §4.6「结果携带 ViewportGeneration、消费方按代拒绝」是多余机制

- **位置**：设计文档 §4.6 末条（`:123`）。
- **实际问题**：culling 查询只发生在单帧绘制内部，输入是 `CaptureFrame` 捕获的不可变值拷贝（`ViewportFrameInput`，`MapViewportBinding.cs:811-827`）。索引派生自快照引用，与视口代无关；帧内相机/快照不会中途变化。代校验在 G2 查询契约中没有任何可命中的失效场景（代语义属于快照请求新鲜度，已有 Presentation 指纹机制消费，见 `MapViewportBinding.cs:631-641` 注释）。
- **影响**：给每个查询结果附加代号并要求消费方校验，徒增类型负担与测试面。
- **推荐修正**：G2 查询契约只要求**精确快照引用**（`ReferenceEquals(frame.Snapshot, index.Source)`，每帧绘制入口校验一次）+ ContentIdentity 一致性。ViewportGeneration 留在帧输入里（现状即有），不进入索引/查询结果。G5/G3 若实测需要再加。
- **是否阻止 G2 实现**：否，但应在实施前从设计中删除。

### P2-2 — §4.6 条件性异步构建（cancellable background task）在 G2 无实际必要性

- **位置**：设计文档 §4.6（`:118-121`）及实施序列第 6 步（`:134`）。
- **实际问题**：索引构建是对已在内存中的不可变快照做一次 O(n) 扫描（复制 RenderBounds + ItemId 引用），无 I/O。设计文档自己也要求先测量 1k/10k/100k——在拿到测量证据前就预设「at most one in-flight build + cancel + install race + ReferenceEquals 复验」这一整套生命周期机制，是本文档中唯一一处「机制先于证据」的段落。100k 项的 O(n) 数组构建在桌面机上为毫秒级；即使线性查询，60fps 下每帧 100k 次 AABB 判断亦在毫秒级。
- **影响**：异步构建引入 install 竞态、取消语义、Detach/Close 交互（文档已为此写了整节测试要求），复杂度显著超过当前已知收益。
- **推荐修正**：G2 按此顺序做——①先实现线性查询 + Oracle；②同步构建（首次查询时惰性构建或发布后同步构建，快照小、成本可忽略）；③测量矩阵跑完。**仅当**测量显示构建/查询超出帧预算且慢索引被选中时，才在 G5 前的后续修订中引入异步构建。对应测试要求（cancel/supersede/detach-install）随异步一并推迟。
- **是否阻止 G2 实现**：否，但应把 §4.6 异步部分改为「测量触发的后续项」。

### P3-1 — 四角推导说明与 N5 决议的措辞存在轻微张力

- **位置**：设计文档 §4.4（`:95`）vs Taskbook `:205`（G0 决议：无旋转时「explicitly assert/reject any non-zero rotation input」）。
- **实际问题**：当前 `ViewportTransform` 根本没有旋转输入可拒绝（构造参数只有 camera/width/height），设计文档说「四角推导避免烘焙两角假设」——四角推导本身正确且成本为零，不是问题；只是文档未点明当前实现无旋转输入、断言项不存在。
- **推荐修正**：实施时在视口查询 helper 注释中写明：当前 transform 无旋转参数，四角推导是面向未来旋转的保守形态；无需新增运行时旋转断言。
- **是否阻止 G2 实现**：否。

### P3-2 — 基线声明「No open pull requests were returned」易误读

- **位置**：设计文档 §2（`:24`）与 plan.md §10.69。
- **实际问题**：该审计先于本 PR #118 开启，表述无错但读者易困惑。
- **推荐修正**：无需改文档；在 PR 描述/合并说明中注明该行审计时点即可。
- **是否阻止 G2 实现**：否。

除上述外：**无 P0 发现**。ContentIdentity 使用正确（SCID/2 权威、未把 SnapshotVersion 混入身份元组、未发明合成内容版本字段——§4.2 明确禁止，且与 `SceneSnapshot.cs:52` 及 `SceneContentIdentity` 校验链一致）；「不需要新建程序集」判断正确——`WorldView.Presentation` 已承载 Scene 全部类型，索引是纯派生数据，放同项目零分层破坏。

## C. 过度设计审查

| 设计项 | 结论 |
|---|---|
| **Sorted-X 区间索引** | **推迟，非现在必需**。无任何实测证明线性不足；目标规模 1k–100k、单机桌面。采纳文档 §4.5 的「先测后选、无实质收益则保留线性」立场即可。删除不影响正确性。 |
| **BVH** | **不必要**。Taskbook 允许评估（`:206`），但 packed immutable BVH 在此规模与更新频率（每快照一次构建）下无已证明收益。若 Sorted-X 已推迟，BVH 更应推迟。删除不影响正确性。 |
| **异步构建** | **当前不必要**（见 P2-2）。构建是纯内存 O(n)；「索引就绪前走线性/全量路径」的 fail-open 已保证无异步也正确。删除仅损失潜在延迟优化，不影响正确性。 |
| **取消机制** | **随异步一并推迟**。同步构建无取消语义；Close 后索引随 Binding 引用丢弃即可。 |
| **ViewportGeneration 二次校验** | **删除**（见 P2-1）。帧内不可变值拷贝使代校验无可命中场景。 |
| **每视口索引缓存** | **保留（但不叫缓存）**。Binding 持有「当前已发布快照的单一索引引用」是最小形态，非跨快照缓存框架、非全局缓存，与 §7 非目标一致。 |
| **抗锯齿 guard** | **保留，但保持最简**。`IsAntialias = true`（`MapSceneRenderer.cs:103/161`）确有约半设备像素外溢，RenderBounds 不含此 fringe；map-space ε = 1 设备像素 / (zoom × scaling) 一行换算 + 不安全即回退全量，是正确性所需的最小防护。注意：ε 换算须防 zoom×scaling 下溢（除零/非有限），文档 §4.4 的 fail-open 已覆盖。**不要**做成多层 guard 体系。 |
| **多层 fallback** | **不需要**。唯一 fallback = 无法可靠推导视口矩形时返回全量候选（fail-open）。一层足够；更多层只会增加不可测分支。 |

## D. 推荐的最小实现架构

- **新增类型（仅 2 个，均在 `WorldView.Presentation` 现有项目内）**：
  1. `SnapshotSpatialIndex`（或同类命名）：不可变；字段 = 源快照引用（internal，供 `ReferenceEquals` 校验）、`ContentIdentity`、按 ItemId 序数排序的 `(ItemId, RenderBounds, item)` 紧凑数组。查询 = inclusive AABB overlap，返回排序去重候选。空场景 → 空索引、空结果。
  2. 视口查询 helper（可以是 index 上的静态/实例方法）：输入 `ViewportFrameInput` 的标量 + 快照，四角逆变换（`ViewportTransform.ScreenToWorld`，异常/非有限即 fail-open 全量）→ map-space AABB → ε 扩张 → 查询。
- **修改现有类型**：`SceneBounds` 增加 inclusive 的 `Overlaps(SceneBounds)`/相交判定（纯数据层，round-trip 无影响）；**不修改** Snapshot/Publisher/Coordinator/Binding/Renderer 任何行为（G5 才动 Binding 安装点与 Renderer）。
- **异步构建**：否（G2 不做；测量触发后再议）。
- **缓存**：否——Binding 持有当前快照的单一索引引用即全部生命周期；无跨快照、无全局。
- **索引算法**：**G2 交付线性扫描实现本身**，作为正确实现而非仅 oracle（同数据结构可同时当 oracle 用：随机夹具上与自身及简单独立实现互证）；Sorted-X/BVH 仅在测量矩阵（1k/10k/100k × uniform/clustered/long-extent + 密集真实类型夹具）显示实质收益时进入后续修订。
- **留给 G5**：Binding 安装点接线、Renderer 过滤既有有序遍历（保持 Order + Polygon→Line→Point）、indexed vs unculled CPU 像素等价验收、（若届时需要）异步构建安装。

## E. G2 验收标准（可自动化验证）

1. 空 SCID/1 与空 SCID/2 快照：索引构建成功，任意矩形查询返回空集。
2. RenderBounds 正确性：Point/Line/Polygon 的索引 bounds 与 `item.RenderBounds` 逐项相等（含长线/大面夹具）。
3. Inclusive 语义：查询矩形与某 bounds 恰好边贴边（`==` 比较）时该项入选。
4. Oracle 等价：≥3 组确定性随机夹具（uniform/clustered/long-extent）上，索引查询集合与独立线性扫描逐项相等（ItemId 集合 + 顺序）。
5. 确定性顺序：同一夹具在不同插入顺序/字典实现下重建索引，查询结果序列逐位相同。
6. 身份绑定：`ReferenceEquals` 不同但 SCID 相同的两个快照对象，查询前者时不得命中后者的索引；SCID 相等性单独不构成复用依据；断言 SnapshotVersion 不参与身份判定。
7. 数值安全：NaN/∞ 相机、zoom→0⁺、超大坐标（≥1e300）、zoom×scaling 溢出场景下查询不抛异常且回退全量候选（或空快照空集）。
8. 视口矩形：对给定 (camera, w, h, zoom) 断言查询 AABB == 手算中心 ± (w/2)/zoom、(h/2)/zoom；ε 扩张按 1 设备像素 / (zoom×scaling) 断言。
9. 无假阴性：夹具中所有 RenderBounds 与视口矩形相交（含边贴、含 ε fringe）的项全部出现在候选集。
10. 空矩形/空层过滤：查询矩形退化（宽或高 0 → 按点/线判定 inclusive）行为明确定义；非 MapGeometry 层（BlankBackground）不入索引。

（原 §6 中 cancel/supersede/detach-install 生命周期测试随异步构建一并推迟至实际引入异步时。）

## F. 最终建议

- **PR #118 是否可以批准？** **可以**（APPROVED_WITH_FOLLOW_UP）。文档事实核验全部通过，非目标清单（§7）完备且方向正确。
- **是否需要先修改 Taskbook？** **需要**——按 §8/P1-1 做文档-only 修订（G2/G5 验收去重 + §6 矩阵标注归属），作为 G2 生产实施的前置条件，可与 G2 实施授权同批处理。
- **是否可以进入 G2 生产实现？** **修订 Taskbook 后、并按 P2-1/P2-2 收窄设计（删 ViewportGeneration 校验、异步构建改为测量触发的后续项）即可进入**。G2 交付物 = 线性索引 + 视口查询 + 身份绑定 + 测量矩阵 + 算法决议记录；Renderer 保持未接入。
- **可直接删除的过度设计**：ViewportGeneration 二次校验（删）；异步构建 + 取消机制（推迟至测量证明需要）；BVH（删，Sorted-X 一并推迟）；多层 fallback（删，仅保留单层 fail-open）。保留：每视口单一索引引用、抗锯齿 guard（最简形态）、线性扫描本身。

---
name: "yolo-halcon-small-charging-box"
description: "实现和排查小充电盒的 YOLO26 初筛、HALCON 标记精查、位置校验及 3/5 连续帧投票。用户提到大小充电盒区分、YOLO+HALCON 级联识别或误检漏检调参时调用。"
---

# YOLO + HALCON 小充电盒识别

## 目标

指导在摄像头视频流中实现以下固定主链路：

```text
OpenCV 取帧
→ YOLO26 初筛
→ 按检测框裁剪 ROI
→ HALCON 标记精查
→ 标记位置判断
→ 最近 5 帧完整结果投票
→ 最终确认小充电盒
→ 执行业务动作
```

核心规则：

```text
YOLO 置信度 >= 0.50
并且 HALCON 标记匹配分数 >= 0.70
并且标记位置合理
并且最近 5 帧中至少 3 帧完整通过
才确认小充电盒
```

## 适用范围

- OpenCV 摄像头取帧和 ROI 裁剪。
- Ultralytics YOLO26 小充电盒候选框检测。
- HALCON 形状模板或标记匹配。
- 大、小充电盒的二次区分。
- 标记位置、角度和相对几何关系校验。
- 视频流中的连续帧去抖和最终确认。
- 误检、漏检、匹配分数波动和响应延迟调试。

## 开始前必须确认

实现或修改代码前，先读取现有项目并确认：

1. 编程语言、YOLO26 调用接口、HALCON 版本及其语言绑定。
2. YOLO 模型路径、目标类别 ID、类别名称和训练输入尺寸。
3. HALCON 使用的模型类型、模型文件、创建模板时允许的角度和尺度范围。
4. “标记位置合理”的实际数值范围，包括中心位置、角度、尺寸和相对关系。
5. 场景中是否可能同时出现多个充电盒，目标是否会移动或离开画面。
6. 后续业务动作接口及重复触发是否会造成副作用。

不得虚构项目中不存在的模型路径、类别 ID、HALCON 句柄、位置阈值、业务函数或硬件接口。关键信息缺失时先询问；不影响主链路时，可使用明确标注的待配置项继续搭建框架。

## 可配置宏及默认值

以下参数必须集中使用宏定义，不得把数值散落硬编码在业务函数中。宏可以按实际测试结果修改，当前先使用以下默认值：

```c
#define YOLO_CONF_THRESHOLD              (0.50F)  /* YOLO 置信度阈值 */
#define HALCON_MARKER_THRESHOLD          (0.70)   /* HALCON 标记分数阈值 */
#define VOTE_WINDOW_SIZE                 (5U)     /* 连续帧投票窗口大小 */
#define MIN_PASS_COUNT                   (3U)     /* 窗口内最少完整通过帧数 */
#define TRIGGER_ON_CONFIRM_EDGE_ONLY     (1U)     /* 仅在未确认变为确认时触发业务动作 */
#define INCLUDE_FAILED_FRAME_IN_VOTE     (1U)     /* 失败帧是否作为 false 加入投票 */
#define ENABLE_PER_TARGET_VOTING         (1U)     /* 是否按同一目标分别维护投票窗口 */
```

所有阈值比较都包含边界值，即使用 `>=`。必须保证 `MIN_PASS_COUNT <= VOTE_WINDOW_SIZE`；修改投票宏后应同步验证确认延迟和误触发率。后三个行为宏默认保持为 `1U`，若要关闭必须先确认不会造成重复触发、投票失真或多目标混投。

标记位置、角度和相对关系的上下限也必须集中定义为项目配置宏，具体数值应根据已标注样本确定，不得凭空填写。建议采用相对于 YOLO ROI 的归一化量：

```text
marker_x_ratio = marker_center_x / roi_width
marker_y_ratio = marker_center_y / roi_height
marker_width_ratio = marker_width / roi_width
marker_height_ratio = marker_height / roi_height
```

这样可以减少不同分辨率和目标远近对位置规则的影响。

## 每帧固定判定顺序

每一帧必须按以下顺序短路判断：

1. 调用 OpenCV 读取当前帧；读取失败时记录失败日志，不进入模型推理。
2. YOLO26 只保留目标类别候选框，并执行正常的 NMS/IoU 去重。
3. 没有目标时，本帧完整结果为 `false`。
4. 有多个候选框时，逐个走完整链路，不得把一个框的 YOLO 结果和另一个框的 HALCON 结果拼在一起。
5. 对当前候选框检查 YOLO 置信度是否 `>= YOLO_CONF_THRESHOLD`；不足时该候选框失败。
6. 对候选框做边界钳制，再按少量比例扩边后裁剪 ROI；空 ROI 或非法 ROI 直接失败。
7. 将 OpenCV ROI 按当前 HALCON 接口要求转换为 HALCON 图像，明确处理 BGR/RGB、通道数、步长和内存生命周期。
8. 在 ROI 内执行 HALCON 标记匹配，取得 `Row`、`Column`、`Angle` 和 `Score`。
9. 没有匹配结果，或最佳分数 `< HALCON_MARKER_THRESHOLD` 时，该候选框失败。
10. 将 HALCON 返回的位置换算到 ROI 归一化坐标，使用位置、角度和相对关系宏检查合理性。
11. 只有 YOLO、HALCON 和位置三项全部通过，当前候选框才通过。
12. 当前帧只要存在一个候选框完整通过，则本帧通过；否则本帧不通过。
13. 根据 `INCLUDE_FAILED_FRAME_IN_VOTE` 将当前帧完整结果压入长度为 `VOTE_WINDOW_SIZE` 的滑动窗口；默认失败帧作为 `false` 加入。
14. 窗口中通过数 `>= MIN_PASS_COUNT` 时确认，否则暂不确认。
15. 根据 `TRIGGER_ON_CONFIRM_EDGE_ONLY` 控制业务动作；默认仅在最终状态从未确认变为确认时触发一次。多目标窗口由 `ENABLE_PER_TARGET_VOTING` 控制，默认按同一目标分别维护。

## 连续帧投票约束

投票值必须是完整条件：

```text
frame_passed =
    yolo_confidence_passed
    and halcon_marker_passed
    and marker_position_valid
```

禁止只统计 YOLO 成功次数，也禁止跨不同目标混投。

### 窗口启动规则

默认采用“冷启动满 5 帧再确认”：窗口未收满 5 帧前仅输出暂不确认。这样可避免程序刚启动时用 3 帧就触发，与“最近 5 帧至少 3 帧”保持严格一致。

如果业务明确要求更快响应，可以改成窗口内已有 3 帧且 3 帧全部通过时提前确认，但必须由用户确认，并在日志中区分冷启动策略。

### 同一目标约束

- 单目标且相机、工件固定时，可使用一个全局 5 帧窗口。
- 多目标或目标会移动时，必须按同一目标维护独立窗口。优先复用项目已有 tracker；没有 tracker 时，可依据连续帧 ROI 的 IoU 或中心距离做最小关联。
- 目标丢失、目标 ID 改变、相机重连、检测场景切换时，应清空对应投票窗口，防止旧结果确认新目标。

## HALCON 匹配要求

- 模板模型应初始化一次并复用，禁止每帧重复创建或读取模型。
- YOLO ROI 是 HALCON 的搜索区域；应限制搜索域、角度和尺度范围，减少耗时及误匹配。
- `find_shape_model` 的 `Score` 作为标记分数；只需最佳结果时将匹配数量限制为 1。
- HALCON 模板靠近 ROI 边界时可能因模型无法完整落入搜索图像而漏检，因此裁剪前应给 YOLO 框增加小幅边距并钳制到原图边界。边距必须基于样本验证，不得设置过大导致重新引入大充电盒背景干扰。
- `Greediness` 越高通常越快，但可能漏掉本可见模板；初始值应遵循现有项目或通过验证集选择，不能为了速度直接设为极端值。
- 搜索角度必须与创建模型时的角度范围有真实交集；HALCON 接口要求弧度时不得误传角度值。
- 若大小充电盒都有相似标记，仅靠 `Score` 不足时，应优先收紧标记位置、角度、尺寸比例或相对关系，而不是破坏主链路。

## 位置合理性

位置判断至少应支持以下已配置规则，按项目实际标记选用：

- 标记中心在 ROI 中的归一化横纵坐标范围内。
- 标记角度在允许范围内，并正确处理角度周期和正负方向。
- 标记尺寸与 ROI 尺寸的比例合理。
- 标记与充电盒边缘、中心或其他结构的相对距离合理。
- HALCON 匹配结果没有落在扩边产生的无效背景区域。

位置判断应集中在一个已有或新增的单一函数中，避免规则散落。新增或修改函数必须有中文注释，明确：函数名称、参数、返回值和用途。

## 英文日志要求

新增运行日志统一使用英文，并至少带帧序号；多目标时还要带目标 ID 或候选框序号。正常主链路日志示例：

```text
[INFO] Frame 128 captured.
[INFO] Frame 128 YOLO detection found. Candidate count: 1.
[INFO] Frame 128 candidate 0 YOLO confidence: 0.72.
[INFO] Frame 128 candidate 0 YOLO confidence passed: true.
[INFO] Frame 128 candidate 0 HALCON marker matching started.
[INFO] Frame 128 candidate 0 HALCON marker score: 0.81.
[INFO] Frame 128 candidate 0 HALCON marker score passed: true.
[INFO] Frame 128 candidate 0 marker position valid: true.
[INFO] Frame 128 passed.
[INFO] Frame voting result: 3/5 passed.
[INFO] Final decision: SMALL_CHARGING_BOX_CONFIRMED.
```

不通过时必须给出明确原因：

```text
[INFO] Frame 129 candidate 0 YOLO confidence too low. Current confidence: 0.43.
[INFO] Frame 129 rejected. Reason: YOLO_CONFIDENCE_TOO_LOW.
```

```text
[INFO] Frame 130 candidate 0 HALCON marker score too low. Current score: 0.55.
[INFO] Frame 130 rejected. Reason: HALCON_MARKER_SCORE_TOO_LOW.
```

```text
[INFO] Frame 131 candidate 0 marker position invalid.
[INFO] Frame 131 rejected. Reason: MARKER_POSITION_INVALID.
```

还应记录以下异常边界：

```text
[ERROR] Camera frame capture failed.
[ERROR] Invalid ROI after boundary clipping.
[ERROR] HALCON marker matching failed: <error details>.
[INFO] Voting window reset. Reason: TARGET_LOST.
```

禁止只输出“failed”而不说明失败阶段。高帧率生产环境如日志量过大，可以降低逐帧成功日志级别，但失败原因和最终状态变化必须保留。

## 推荐实现骨架

实现时优先复用项目已有函数。若项目尚无对应职责，可按以下最小职责拆分，名称应服从原项目命名风格：

```text
capture_frame()               读取一帧
run_yolo_detection(frame)     返回目标候选框
crop_roi(frame, box)          扩边、钳制并裁剪 ROI
match_halcon_marker(roi)      返回标记位置、角度和分数
is_marker_position_valid(...) 判断归一化位置和几何关系
evaluate_candidate(...)       汇总单候选框完整条件
evaluate_frame(...)           汇总当前帧结果
update_vote(frame_passed)     更新固定长度窗口
handle_decision_transition()  仅在状态变化时触发业务动作
```

不要为了套用骨架重复创建已有功能。不要改变原有线程、节点、状态机或主循环框架，除非用户明确要求。

## 参数调优顺序

初始参数不变，先用带真值的数据记录每帧 YOLO 分数、HALCON 分数、位置结果、投票结果和最终结果。测试集至少分别包含：

- 正常小充电盒。
- 易误检的大充电盒。
- 不同角度、距离、光照、反光、模糊和部分遮挡。
- ROI 靠近画面边缘的情况。
- 无充电盒和相似背景干扰物。

调参顺序：

1. 如果大充电盒仍通过，先检查误检样本的 HALCON 分数和位置规则。
2. 优先将 `HALCON_MARKER_THRESHOLD` 从 `0.70` 小步提高到 `0.75`，仍不够再验证 `0.80`。
3. 同时比较小充电盒召回率，避免只看误检下降。
4. 如果大小盒标记分数高度重叠，改进标记位置、角度或尺寸比例规则，或重做更有区分度的 HALCON 模板。
5. 不要一开始大幅提高 YOLO 阈值；YOLO 是候选初筛，过早抬高阈值容易增加小充电盒漏检。
6. 若 5 帧投票响应过慢，先测量实际相机帧率、推理帧率和端到端延迟，再与用户确认是否调整窗口策略，不能只凭主观感觉修改。

评估至少统计：小充电盒召回率、大充电盒误通过率、无目标误触发率、最终确认延迟，以及各失败原因数量。不要只观察平均置信度，因为阈值会先过滤结果；还要记录零检测帧数和候选数量。

## 可选优化，不默认改变主链路

只有遇到对应问题并取得用户确认时才启用：

- **按目标跟踪投票**：使用 YOLO 跟踪模式及持久化目标 ID，避免多目标混投。
- **确认/解除滞回**：确认使用 3/5，解除可要求连续多帧失败，减少最终状态来回抖动。
- **框坐标平滑**：目标框明显抖动导致 HALCON ROI 不稳定时，再对同一目标框做轻量平滑。
- **负样本模板或分类**：大小盒标记过于相似且几何规则不足时，再评估增加大盒反例模型；不得直接替换当前级联流程。
- **性能优化**：模型只加载一次，复用缓冲区；先用耗时日志定位 YOLO、图像转换或 HALCON 的瓶颈，再针对瓶颈优化。

## 代码约束

1. 保持最小改动，遵循原有程序框架并复用已有函数。
2. 不使用 `goto`。
3. 不引入未知变量、函数、模型、参数或接口。
4. 每个新增或修改函数都使用中文注释，写清函数名称、参数、返回值和作用。
5. 新增日志使用英文，包含阶段、关键数值和失败原因。
6. 摄像头、YOLO 和 HALCON 的资源初始化一次并正常释放。
7. 后续业务动作必须防重复触发，除非原业务明确要求持续触发。
8. 只处理当前需求，不顺便重构无关代码。

## 修改与复核流程

1. 读取相关代码、配置、模型调用和日志。
2. 标出可复用函数和最小修改位置。
3. 实现 YOLO、HALCON、位置判断、完整帧结果和 3/5 投票。
4. 增加必要的英文日志和中文函数注释。
5. 执行与改动直接相关的语法检查、构建或测试。
6. 逐项复核：
   - 所有阈值、窗口、计数、位置、角度、相对关系和行为开关是否集中使用宏定义，业务函数中是否仍有散落硬编码。
   - `MIN_PASS_COUNT <= VOTE_WINDOW_SIZE`，阈值的 `>=` 边界是否正确。
   - `INCLUDE_FAILED_FRAME_IN_VOTE` 默认开启时，失败帧是否作为 `false` 进入投票窗口。
   - 投票是否统计完整条件而非仅 YOLO。
   - `ENABLE_PER_TARGET_VOTING` 默认开启时，多框和多目标是否发生结果串用。
   - ROI 是否扩边、钳制且非空。
   - OpenCV/HALCON 图像格式和内存生命周期是否正确。
   - HALCON 位置是否正确换算到 ROI 坐标。
   - 目标丢失或场景重置时窗口是否清空。
   - 业务动作是否只在确认状态变化时触发。
   - 是否出现未定义变量、函数、模型句柄或配置项。
7. 用大白话详细总结：改了什么、为什么这样改、实测了什么、未实测什么、还有哪些现场风险。

不得声称未实际运行的相机、模型、HALCON 授权或硬件测试已经通过。

## 参考资料

- Ultralytics YOLO Predict：<https://docs.ultralytics.com/modes/predict/>
- Ultralytics YOLO Track：<https://docs.ultralytics.com/modes/track/>
- Ultralytics 配置参数：<https://docs.ultralytics.com/usage/cfg/>
- MVTec HALCON `find_shape_model`：<https://www.mvtec.com/doc/halcon/2005/en/find_shape_model.html>

使用参考资料时以项目实际安装版本为准；接口或默认值不一致时，优先查对应版本文档，不得照搬其他版本示例。

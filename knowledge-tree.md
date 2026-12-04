# AI 与具身智能产品知识树

以产品视角理解 AI 和机器人系统：能画出数据与控制链路、说清模块交接、提出可验证的验收标准。不以实现感知、运控或导航算法为目标。

## 知识地图

| 主线 | 学什么 | 能用它回答什么 | 公开起点 |
| --- | --- | --- | --- |
| 产品经理方法 | 用户访谈、需求与问题定义、产品发现、PRD、优先级、指标与验收 | 这个功能解决谁的问题？先做哪条最小闭环？上线后怎么知道有改善？ | [Product Talk：机会－方案树](https://www.producttalk.org/opportunity-solution-tree/) |
| 数据集与数据平台 | LeRobot Dataset、Episode / Frame、观测与动作对齐、数据版本；任务、遥操作采集、预检、质检、回放和交付 | 哪些数据能训练？一帧、一条 Episode、一个数据集分别怎么追溯？预检通过和动作成功有什么区别？ | [LeRobotDataset](https://huggingface.co/docs/lerobot/lerobot-dataset-v3) · [公开仿真数据集示例](https://huggingface.co/datasets/lerobot/aloha_sim_transfer_cube_human) |
| 训练与评测平台 | 固定数据集版本、训练作业、算力队列、产物和日志、仿真评测、模型登记与部署 | 一次训练怎样复现？一个模型版本能不能追到用的数据和评测？ | [智元 Genie Studio：采、训、测、推](https://www.agibot.com.cn/news/company/genie-studio-61) |
| π₀ 与 VLA | 视觉、语言与机器人状态输入；动作输出；预训练、微调与评测的区别 | π₀ 是一个 VLA 模型；它能完成哪些动作，哪些场景不能只靠模型？ | [Physical Intelligence：openpi](https://github.com/Physical-Intelligence/openpi) |
| Agent 与 Harness/VLA 分层 | Agent 拆任务、选技能；VLA 负责局部动作；执行层反馈结果；Harness 负责衔接、监控、重试和人工接管 | 一次执行失败，谁先发现？谁能重试、换策略或停止？ | [Harness VLA 论文](https://arxiv.org/abs/2607.08448) · [OpenAI：Agent 构建指南](https://openai.com/business/guides-and-resources/a-practical-guide-to-building-ai-agents/) |
| Isaac Sim 仿真程序 | 场景、机器人与传感器、仿真步进、脚本化执行、多次运行、记录与回放 | 怎样用同一场景配置复跑？仿真回放能验证什么，哪些仍得上真机？ | [NVIDIA Isaac Sim 文档](https://docs.isaacsim.omniverse.nvidia.com/latest/index.html) |
| ROS 2 与模块协同 | Node、Topic、Service、Action；感知、运控和自动导航只看输入输出、异常与交接 | 感知给什么观测？导航给什么目标或路径？运控怎样反馈执行或失败？ | [ROS 2 基础概念](https://docs.ros.org/en/rolling/Concepts/Basic.html) |
| 具身 SaaS 产品化 | 面向采集员、算法工程师、运维和管理员的工作台；多租户、权限、配额、审计、成本 | 谁能访问设备、数据和模型？任务失败谁能处理？怎么解释用量和成本？ | [Genie Studio 产品案例](https://www.agibot.com.cn/news/company/genie-studio-61) |

## 建议从这里开始

优先沿着 **一条 Episode → 一个可版本化的数据集 → 一次训练与评测 → 一次执行和失败回传** 学。这样每周补的概念都能接到同一条产品链路上。

1. **第 1 周：看一条 LeRobot Episode。** 选公开数据集，先记下数据版本，找到视频帧、时间戳、`observation` 和 `action` 各在哪里；画一张十分钟能讲完的小图。版本不同，文件组织和字段以该数据集元数据为准。
2. **第 2 周：画采集到训练。** 用 Genie Studio 作参照，画出任务 → 录制 → 质检 → 数据集版本 → 训练作业 → 评测。标出每次交接留下的证据，再选一个可衡量的产品指标。
3. **第 3 周：画 Agent 与 VLA 的交接。** 选一个日常操作场景，用四格标出拆任务、调用动作、回传结果、失败后处理；对照 Harness VLA 论文，注明哪些是论文方案、哪些是自己的假设。
4. **第 4 周：理解仿真与真机的分工。** 用 Isaac Sim 和 ROS 2 文档画一条简化消息链，写出一个仿真能测的用例和一个必须真机验证的用例。

## 每周一条知识卡

用 25 分钟写一条即可，不追求一次读完。

- **问题**：想解决哪个产品决策？
- **概念与交接**：它是什么、输入输出是什么、上下游是谁？
- **验证**：记录一个公开例子、失败场景或可复现的小实验。
- **结论**：能决定什么、还有什么没验证？附公开来源和版本。

本仓库只收公开资料与可公开的示例，不放内部文档、私有数据或真实部署信息。

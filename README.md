# 具身智能面试八股

[在线复习手册](https://loulouzy.github.io/Embodied-AI-Interview/) · [双臂机器人开源项目 Bimanual-Pi](https://github.com/loulouzy/Bimanual-Pi)

跟着双臂倒水、整理工具台、积木拼字、端红碗、开炉放锅和中途换饮料的例子，复习动作生成、工具调用、长程任务、仿真强化学习和编程智能体。八节共 129 个知识点、137 张图卡，支持交互练习和闭卷自测。

| 章节 | 内容 | 面试题 | 图卡 |
| --- | --- | ---: | ---: |
| [第一节 · π0.5](https://loulouzy.github.io/Embodied-AI-Interview/#ch1) | 模型架构、输入输出、动作专家、注意力掩码、KV Cache | 13 | 14 |
| [第二节 · RUA](https://loulouzy.github.io/Embodied-AI-Interview/#ch2) | 工具调用、反馈与恢复、SFT 与 GRPO、双臂标定、规划与判停 | 17 | 18 |
| [第三节 · π1 长程任务](https://loulouzy.github.io/Embodied-AI-Interview/#ch3) | 上篇讲 π1 的视觉定位、优势条件、记忆与推理，下篇在同一个工具台任务中练习阶段划分、提示词切换与失败恢复 | 14 | 15 |
| [第四节 · Ora](https://loulouzy.github.io/Embodied-AI-Interview/#ch4) | 整体架构、两级记忆与延迟补偿、112 轮真机回放、实验与量化误差 | 17 | 18 |
| [第五节 · PEAR](https://loulouzy.github.io/Embodied-AI-Interview/#ch5) | 红碗抓取、相对动作、GRPO、三阶段训练、30 次真机记录与推理开销 | 17 | 18 |
| [第六节 · OpenRUA](https://loulouzy.github.io/Embodied-AI-Interview/#ch6) | 动机、工作区、提示词、数据与信息流、29 条仿真操作、实验与局限 | 17 | 18 |
| [第七节 · Ora 输入输出](https://loulouzy.github.io/Embodied-AI-Interview/#ch7) | 三路图像、状态分箱、文本计划、动作解码、104 组动作与关节目标 | 17 | 18 |
| [第八节 · XR-RUA](https://loulouzy.github.io/Embodied-AI-Interview/#ch8) | 从点单到关节指令、中断双臂动作、继续持杯与换罐 | 17 | 18 |

## 第三节怎么读

[上篇 · π1 论文解读](https://loulouzy.github.io/Embodied-AI-Interview/#ch3)用整理工具台的例子，讲动作原生预训练、[视觉定位](https://loulouzy.github.io/Embodied-AI-Interview/#ch3-vision)、视频联合训练、[优势条件](https://loulouzy.github.io/Embodied-AI-Interview/#ch3-advantage)、视觉与文字记忆、分层推理，以及[如何理解 6 分 53 秒](https://loulouzy.github.io/Embodied-AI-Interview/#ch3-horizon)。

[下篇 · 继续整理工具台](https://loulouzy.github.io/Embodied-AI-Interview/#ch3-case)把 Bimanual-Pi 的方法用在同一项任务上。先判断[阶段该拆多细](https://loulouzy.github.io/Embodied-AI-Interview/#ch3-granularity)，再试试[逐帧判断螺丝刀是否入盘](https://loulouzy.github.io/Embodied-AI-Interview/#ch3-grasp)，决定[何时切换到收小锯的提示词](https://loulouzy.github.io/Embodied-AI-Interview/#ch3-instructions)。切换后再看[迟到的动作预测如何处理](https://loulouzy.github.io/Embodied-AI-Interview/#ch3-freshness)。下篇为方法迁移例题，采用模拟输入，未进行该场景的真机验证。

## 第四节怎么读

[Ora 模型精读](https://loulouzy.github.io/Embodied-AI-Interview/#ch4)从摘要和[交互架构图](https://loulouzy.github.io/Embodied-AI-Interview/#ch4-architecture)开始，依次讲动机、架构、训练、样本、输入输出、真机拼字和仿真实验。先[逐位拆开动作码 65](https://loulouzy.github.io/Embodied-AI-Interview/#ch4-q5)，再[切换六组输入](https://loulouzy.github.io/Embodied-AI-Interview/#ch4-q6)，观察五个码、左臂轨迹和 100 项重建值。练习采用人工输入和 [Ora-BF16 动作权重](https://huggingface.co/Amazon-FAR/Ora-BF16/tree/main)的预计算结果，浏览器无需加载模型。

[真机案例 · Spell AGI](https://loulouzy.github.io/Embodied-AI-Interview/#ch4-spell)跟着一次真机部署看 Ora 如何定位积木、伸出左手、摆放 A 与 G，再换右手拿 I。[拖动 112 轮时间轴](https://loulouzy.github.io/Embodied-AI-Interview/#ch4-timeline)，可以逐轮查看动作码、耗时和规划摘要。图示依据 [Spell AGI 原始记录](https://ora-omni.github.io/demos/spell-agi-2/episode.json)绘制，首个动作块的目标位移由公开权重解码复算。

[实验结果](https://loulouzy.github.io/Embodied-AI-Interview/#ch4-q11)按评测范围展示仿真成功率与主动报停率，区分完成任务和报告完成。

[两道面试追问](https://loulouzy.github.io/Embodied-AI-Interview/#ch4-interview)用两种假设的抓法讲解自回归选码，再用 18 和 19 毫米的目标对照展示量化误差。原理和实验背景见 [Ora 官方主页](https://ora-omni.github.io/)和[推理源码](https://github.com/amazon-far/Ora)。

## 第五节怎么读

[PEAR 模型精读](https://loulouzy.github.io/Embodied-AI-Interview/#ch5)用一个教学例题串起观察、推理和执行。先[调一调夹爪高度](https://loulouzy.github.io/Embodied-AI-Interview/#ch5-q4)，再试试[第一次就抓稳和第一次抓空](https://loulouzy.github.io/Embodied-AI-Interview/#ch5-q7)会怎样影响下一步。把[同一组 8 局的成功次数](https://loulouzy.github.io/Embodied-AI-Interview/#ch5-q9)从 0 拖到 8，观察哪些组能提供训练信号。

[真机记录](https://loulouzy.github.io/Embodied-AI-Interview/#ch5-q15)按物体与积木摆法列出了最终模型的 30 次结果，可对照 [PEAR 论文表 7](https://arxiv.org/pdf/2611.18562v2#page=19) 查阅。最后练习[估算每轮的推理耗时](https://loulouzy.github.io/Embodied-AI-Interview/#ch5-q16)，再用一句话[区分 PEAR、Fast-RUA 和 Ora](https://loulouzy.github.io/Embodied-AI-Interview/#ch5-q17)。

## 第六节怎么读

[论文摘要](https://loulouzy.github.io/Embodied-AI-Interview/#ch6)与[整体架构图](https://loulouzy.github.io/Embodied-AI-Interview/#ch6-q2)之后，按精读顺序复习[动机](https://loulouzy.github.io/Embodied-AI-Interview/#ch6-motivation)、[工作区与 ROS 2](https://loulouzy.github.io/Embodied-AI-Interview/#ch6-q4)、[训练与提示词](https://loulouzy.github.io/Embodied-AI-Interview/#ch6-prompt)、[回合数据](https://loulouzy.github.io/Embodied-AI-Interview/#ch6-q5)和[输入输出](https://loulouzy.github.io/Embodied-AI-Interview/#ch6-q7)。

[厨房仿真](https://loulouzy.github.io/Embodied-AI-Interview/#ch6-q3)分四步。先查机器，再[量坐标](https://loulouzy.github.io/Embodied-AI-Interview/#ch6-q6)、[拧开关](https://loulouzy.github.io/Embodied-AI-Interview/#ch6-q9)、[搬锅并验证](https://loulouzy.github.io/Embodied-AI-Interview/#ch6-q11)。可对照[官方命令记录](https://github.com/terminalworld/OpenRUA/blob/main/docs/media/libero10-stove-pan-commands.sh)逐项查看 29 条操作。接着用[开抽屉](https://loulouzy.github.io/Embodied-AI-Interview/#ch6-q12)理解程序内部的反馈。

最后看[仿真成绩](https://loulouzy.github.io/Embodied-AI-Interview/#ch6-q14)、[基准比较条件](https://loulouzy.github.io/Embodied-AI-Interview/#ch6-q16)、[失败分析](https://loulouzy.github.io/Embodied-AI-Interview/#ch6-q13)和[时间与代价](https://loulouzy.github.io/Embodied-AI-Interview/#ch6-q15)，再练习[区分 OpenRUA 和 PEAR](https://loulouzy.github.io/Embodied-AI-Interview/#ch6-q17)。架构图依据[论文图 1 和图 2](https://arxiv.org/pdf/2610.02459v1#page=2)重绘。

## 第七节怎么读

[逐行看懂一次伸手](https://loulouzy.github.io/Embodied-AI-Interview/#ch7)跟着左手去拿红色 A。先读[首轮输入](https://loulouzy.github.io/Embodied-AI-Interview/#ch7-q2)，再[拆开动作码 25](https://loulouzy.github.io/Embodied-AI-Interview/#ch7-q10)，最后[切换 104 组动作](https://loulouzy.github.io/Embodied-AI-Interview/#ch7-q13)，对照每步双手的末端与关节目标。

动作编号、关节目标和耗时来自 [Spell AGI 公开日志](https://ora-omni.github.io/demos/spell-agi-2/episode.json)。末端目标用 [Ora 的解码实现](https://github.com/amazon-far/Ora/tree/271f4018608ea1419305c42513d46b7802dfeba5/ora/models/tokenizers)和 [Ora-BF16 动作权重](https://huggingface.co/Amazon-FAR/Ora-BF16)离线复算。分箱和分词练习使用示例输入。

## 第八节怎么读

[逐行看懂 XR-RUA](https://loulouzy.github.io/Embodied-AI-Interview/#ch8)用 [VGDXHan/XR-RUA 的换饮料演示](https://github.com/VGDXHan/XR-RUA/tree/5283d9e1e1a7d8feb0b5f67fd26a0fddf7d8e995#demos)讲解从输入到运动的过程。先看[全双工架构图](https://loulouzy.github.io/Embodied-AI-Interview/#ch8-q2)，再追踪[右手抓杯的工具调用](https://loulouzy.github.io/Embodied-AI-Interview/#ch8-q5)，看看[每一拍发送了什么](https://loulouzy.github.io/Embodied-AI-Interview/#ch8-q7)。

中途改口要可乐时，试着[切换插话时刻](https://loulouzy.github.io/Embodied-AI-Interview/#ch8-q10)，再解释[为什么右手还握着杯子](https://loulouzy.github.io/Embodied-AI-Interview/#ch8-q11)。接着看[四项目对比](https://loulouzy.github.io/Embodied-AI-Interview/#ch8-compare)，了解 XR-RUA 如何在运动中持续观测、提前起草下一步。最后用[两张图](https://loulouzy.github.io/Embodied-AI-Interview/#ch8-q16)回顾换单。

内容对照版本 5283d9e。示意图和命令用于教学。插话练习基于部分源码的离线测试，硬件与外部依赖由测试替身模拟，未复现演示的逐拍控制日志。

## 怎么复习

- 打开「闭卷练习」，先口述思路，再逐题查看答案。点击「标为掌握」记录本节进度。
- 按 `/` 或点击放大镜，搜索「KV Cache」对照两节的前缀缓存机制。
- [试着读一行注意力掩码](https://loulouzy.github.io/Embodied-AI-Interview/#ch1-q6)，或[逐轮回放一次双臂倒水](https://loulouzy.github.io/Embodied-AI-Interview/#ch2-q12)。

掌握进度保存在当前浏览器中。下载仓库后保留 `index.html` 和 `cards/` 的相对位置，即可离线阅读。资料来源见各节末尾，公式使用 [KaTeX](KaTeX-LICENSE.txt) 排版。

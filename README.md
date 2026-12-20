# 具身智能面试八股

[在线复习手册](https://loulouzy.github.io/Embodied-AI-Interview/) · [双臂机器人开源项目 Bimanual-Pi](https://github.com/loulouzy/Bimanual-Pi)

从双臂倒水任务出发，复习模型如何生成动作、调用工具和判断任务结束。每节都有面试题、追问、交互练习和可保存的图卡。

| 章节 | 内容 | 面试题 | 图卡 |
| --- | --- | ---: | ---: |
| [第一节 · π0.5](https://loulouzy.github.io/Embodied-AI-Interview/#ch1) | 模型架构、输入输出、动作专家、注意力掩码、KV Cache | 13 | 14 |
| [第二节 · RUA](https://loulouzy.github.io/Embodied-AI-Interview/#ch2) | 工具调用、反馈与恢复、SFT 与 GRPO、双臂标定、规划与判停 | 17 | 18 |
| [第三节 · π1 与状态机](https://loulouzy.github.io/Embodied-AI-Interview/#ch3) | π1 的记忆与分层推理、因果状态机、π0.5 阶段提示词、示教回放评估 | 10 | 11 |

## 怎么复习

瓶子都是竖直的，怎么区分刚举起和刚倒完？[查看三个阶段的提示词](https://loulouzy.github.io/Embodied-AI-Interview/#ch3-q4)，再[逐拍回放状态机](https://loulouzy.github.io/Embodied-AI-Interview/#ch3-q6)。切到“右手中途松开”，观察什么时候才能进入倾倒阶段。回放用教学输入运行 Bimanual-Pi 的 StageTracker，仓库报告的示教一致率与真机任务成功率分开讲解。

- 打开「闭卷练习」，先口述思路，再逐题查看答案。点击「标为掌握」记录本节进度。
- 按 `/` 或点击放大镜，搜索「KV Cache」对照两节的前缀缓存机制。
- [试着读一行注意力掩码](https://loulouzy.github.io/Embodied-AI-Interview/#ch1-q6)，或[逐轮回放一次双臂倒水](https://loulouzy.github.io/Embodied-AI-Interview/#ch2-q12)。

掌握进度保存在当前浏览器中。下载仓库后保留 `index.html` 和 `cards/` 的相对位置，即可离线阅读。资料来源见各节末尾，公式使用 [KaTeX](KaTeX-LICENSE.txt) 排版。

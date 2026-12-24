# AI Infra 面试 & 学习资料

> 面向 AI Infra 岗位的中文复习清单：按「并行训练 / 推理引擎 / 编译器与算子 / 通信 / 集群调度 / 搜广推」6 个模块整理高频题与答题要点，附公开学习资料。
>
> 说明：题目与要点来自公开论文、官方文档和社区讨论的整理，仅供学习交流；欢迎 Issue / PR 补充。

## 目录

1. [并行训练与分布式](#1-并行训练与分布式)
2. [LLM 推理引擎](#2-llm-推理引擎)
3. [AI 编译器与算子](#3-ai-编译器与算子)
4. [通信与网络](#4-通信与网络)
5. [集群调度与稳定性](#5-集群调度与稳定性)
6. [搜广推 Infra](#6-搜广推-infra)
7. [公开学习资料](#7-公开学习资料)

## 1. 并行训练与分布式

- 数据并行、张量并行、流水线并行有什么区别？各自解决什么问题？
  - 要点：显存 / 计算怎么切、通信量多大、适合多大规模、Megatron 的 TP + DP + PP 组合。
- ZeRO-1 / 2 / 3 分别切了什么？和 FSDP 是什么关系？
  - 要点：优化器状态 / 梯度 / 参数的分片；显存与通信的 trade-off。
- 流水线并行的 bubble 怎么算？1F1B、interleaved 1F1B 是什么？
  - 要点：bubble 比例 ≈ (p - 1) / (m + p - 1)，p 为 stage 数，m 为 micro-batch 数。
- 梯度检查点（activation checkpointing）省了什么、多花什么？
- 混合精度训练里 FP16 / BF16 / FP8 的区别？为什么需要 loss scale？
- 估算一下：100B 参数的模型，用 8 张卡怎么切？

## 2. LLM 推理引擎

- Prefill 和 Decode 的区别？为什么 Decode 阶段是 memory-bound？
- KV Cache 显存怎么估算？（层数 × KV heads × head dim × 2 × seq_len × batch × dtype）
- PagedAttention 解决了什么问题？
- Continuous Batching 为什么能提升吞吐？
- Chunked Prefill、Prefix Caching、Speculative Decoding 分别是什么？
- 权重量化（INT8 / INT4 / FP8 / W4A16）与 KV Cache 量化的取舍？
- 如何计算 TTFT、TPOT 和吞吐量？怎么定位推理性能瓶颈？

## 3. AI 编译器与算子

- 图优化里常见的 pass 有哪些？（常量折叠、算子融合、内存复用、死代码消除…）
- 算子融合为什么能提速？什么情况下反而变慢？
- 什么是算子 bound？如何判断 memory-bound 还是 compute-bound？
- Triton、TVM、MLIR 各自的定位是什么？
- CUDA 的线程层级、shared memory、warp 是什么？
- 讲一个 CUDA / Ascend C 算子的优化思路：从 naive 到 tile、向量化、pipeline。

## 4. 通信与网络

- AllReduce、AllGather、ReduceScatter、Send/Recv 的区别与通信量？
- Ring 和 Tree 两种 AllReduce 算法各自的适用场景？
- NCCL 和 HCCL 是什么关系？
- RDMA、RoCE、InfiniBand 的区别？为什么大模型训练离不开 RDMA？
- NVLink / NVSwitch 是什么？节点内带宽和跨机网络差多少？
- 如何用计算通信重叠（overlap）隐藏通信开销？

## 5. 集群调度与稳定性

- K8s 里怎么调度 GPU / NPU？（Device Plugin、GPU Operator、Ascend Device Plugin）
- Gang Scheduling 是什么？Volcano 解决什么问题？
- 训练任务挂了怎么办？断点续训、Checkpoint 保存策略、故障定位？
- 算力利用率 MFU 怎么算？8 卡 A100 跑 LLM 训练 MFU 大概什么水平？
- 数据加载和存储怎么不拖慢训练？（数据预处理、缓存、并行文件系统）

## 6. 搜广推 Infra

- 推荐系统训练和 LLM 训练的区别？为什么推荐模型强调稀疏 / Embedding？
- Embedding table 怎么切分？参数服务器和 AllReduce 怎么取舍？
- 特征与样本链路里常见的问题？（特征穿越、样本延迟、在线离线一致）
- 生成式推荐（Generative Recommendation）是什么？
- 搜广推推理为什么对延迟要求这么高？怎么压 P99 延迟？

## 7. 公开学习资料

- vLLM 文档：https://docs.vllm.ai/
- PagedAttention 论文：https://arxiv.org/abs/2309.06180
- FlashAttention 论文：https://arxiv.org/abs/2205.14135
- Megatron-LM：https://github.com/NVIDIA/Megatron-LM
- ZeRO 论文：https://arxiv.org/abs/1910.02054
- Triton 文档：https://triton-lang.org/
- NCCL 文档：https://docs.nvidia.com/deeplearning/nccl/
- 昇腾开源文档中心：https://ascend.github.io/docs/
- CUDA C++ Programming Guide：https://docs.nvidia.com/cuda/cuda-c-programming-guide/

## 8. 写在最后

准备 AI Infra 面试，光背题不够：最好把简历里的一个项目讲成「背景 - 难点 - 方案 - 数字结果」。需要聊方向、模拟面试或者看机会，都可以找我：

- 📮 563416618@qq.com
- 💻 [@wangshuangshaung-jin](https://github.com/wangshuangshaung-jin)

---

**关于我**：Yara ｜ 10 年高端猎头经验，深耕 AI 人才寻访 ｜ 8 年互联网大厂 HR 经验，擅长帮人选做职业规划

*最后更新：2026-12-24*

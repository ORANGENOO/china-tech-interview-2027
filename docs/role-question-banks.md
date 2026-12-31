# 2027 核心技术与 AI 岗位高频面试题库索引（33 岗精选）

> 本清单仅收录 **技术研发 / 大模型 AI / 基础设施 / 游戏 / 芯片硬件 / 技术向 AI 产品** 等核心技术岗位的公开高频考点与追问维度，便于考前快速自检知识盲区。
>
> 配套工具：[快面AI（AI快面）全流程面试助手](https://kuaimianai.com/) ｜ [全部岗位题库](https://kuaimianai.com/interview-questions) ｜ [免费技术简历模板](https://kuaimianai.com/resume-templates)

---

## 一、后端 / 前端 / 全栈 / 客户端开发

| 岗位方向 | 核心高频追问维度（自检关键词） | 完整题库与追问树 |
| :--- | :--- | :--- |
| **后端开发（通用）** | InnoDB 索引与 Gap Lock 死锁、Redis 缓存三件套与 Lua 原子锁、高并发限流降级、MQ 顺序与幂等 | [后端开发高频题库](https://kuaimianai.com/interview-questions/backend-dev) |
| **Java 开发** | JVM 内存模型与 G1/ZGC 调优、AQS 与并发容器、Spring 循环依赖与事务失效、MySQL MVCC | [Java 开发高频题库](https://kuaimianai.com/interview-questions/java-dev) |
| **Go 开发** | GMP 调度器与抢占、Channel 底层与内存逃逸、GC 三色标记混合写屏障、`context` 与 `singleflight` | [Go 开发高频题库](https://kuaimianai.com/interview-questions/go-dev) |
| **C++ 开发** | 虚函数表与对象内存布局、智能指针与移动语义、内存对齐与无锁队列、epoll 与零拷贝 | [C++ 开发高频题库](https://kuaimianai.com/interview-questions/cpp-dev) |
| **Rust 开发** | 所有权与生命周期标注、Tokio 异步调度、Pin/Unpin 与 `unsafe` 边界、零拷贝高并发排障 | [Rust 后端高频题库](https://kuaimianai.com/interview-questions/rust-dev) |
| **前端开发** | 浏览器渲染管线与事件循环、React Fiber / Vue 响应式原理、工程构建优化、首屏性能与内存泄漏 | [前端开发高频题库](https://kuaimianai.com/interview-questions/frontend-dev) |
| **全栈开发** | TypeScript 全栈架构、BFF 鉴权与接口聚合、数据库事务隔离、SSE/WebSocket AI 流式交付 | [全栈开发高频题库](https://kuaimianai.com/interview-questions/fullstack-dev) |
| **iOS 开发** | Swift Concurrency、RunLoop 与 Runtime 转发、冷启二进制重排、FOOM 内存与 120Hz 卡顿治理 | [iOS 开发高频题库](https://kuaimianai.com/interview-questions/ios-dev) |
| **Android 开发** | Kotlin 协程调度、Binder IPC 与 Framework 启动链路、ART 内存回收、ANR 治理与 Jetpack Compose | [Android 开发高频题库](https://kuaimianai.com/interview-questions/android-dev) |
| **鸿蒙 HarmonyOS 开发** | ArkTS/ArkUI 状态管理、Stage 模型生命周期、分布式软总线与真机帧率调优 | [鸿蒙开发高频题库](https://kuaimianai.com/interview-questions/harmonyos-dev) |

---

## 二、大模型 / AI 工程 / 算法与前沿赛道

| 岗位方向 | 核心高频追问维度（自检关键词） | 完整题库与追问树 |
| :--- | :--- | :--- |
| **大模型算法 / LLM 工程师** | Transformer 变体（GQA/MLA/MoE）、RoPE 外推、长上下文瓶颈、预训练与微调显存估算 | [大模型工程师高频题库](https://kuaimianai.com/interview-questions/llm-engineer) |
| **大模型推理与 AI Infra** | vLLM PagedAttention、PD 分离调度、CUDA/Triton 算子融合、3D 并行通信重叠与 TTFT/TPOT 优化 | [AI Infra 高频题库](https://kuaimianai.com/interview-questions/ai-infra-engineer) |
| **AI Agent / 智能体开发** | Multi-Agent 编排与状态机、MCP / Function Calling 容错、RAG 混合检索与 Rerank、Eval 评测与成本延迟 | [AI Agent 高频题库](https://kuaimianai.com/interview-questions/ai-agent-engineer) |
| **大模型后训练 / RLHF** | SFT 数据配比、Reward Hacking 治理、PPO / DPO / GRPO 推导与训练稳定性排障 | [LLM 后训练高频题库](https://kuaimianai.com/interview-questions/llm-post-training-rlhf) |
| **搜广推算法** | 召回/粗排/精排/重排链路、冷启动与探索利用、多目标融合（MMoE/PLE）与生成式推荐 | [搜广推算法高频题库](https://kuaimianai.com/interview-questions/recsys-algorithm) |
| **计算机视觉与多模态（CV/VLM）** | 目标检测/分割架构、VLM 视觉编码对齐、空间幻觉抑制与端侧量化加速 | [CV 与多模态高频题库](https://kuaimianai.com/interview-questions/computer-vision-engineer) |
| **自动驾驶感知与规控** | BEV / Occupancy 建图、端到端 VLA 架构、PnC 规划控制安全边界与车端部署时延 | [自动驾驶算法高频题库](https://kuaimianai.com/interview-questions/autonomous-driving-engineer) |
| **机器人工程（运控/SLAM）** | MPC / WBC 全身控制、强化学习 Sim2Real 迁移、SLAM 退化场景恢复与传感器标定 | [机器人工程高频题库](https://kuaimianai.com/interview-questions/robotics-engineer) |
| **具身智能算法** | VLA 多模态动作生成、Diffusion Policy、遥操作数据管线与真机低延迟闭环控制 | [具身智能算法高频题库](https://kuaimianai.com/interview-questions/embodied-ai-engineer) |

---

## 三、云原生 / 数据 / 网络安全 / 测试开发

| 岗位方向 | 核心高频追问维度（自检关键词） | 完整题库与追问树 |
| :--- | :--- | :--- |
| **云原生 / Kubernetes 开发** | kube-scheduler 调度扩展、Operator/CRD 控制器调谐、eBPF 网络观测与大规模集群稳定性 | [云原生 K8s 高频题库](https://kuaimianai.com/interview-questions/cloud-native-engineer) |
| **DevOps / 平台工程** | GitOps 渐进发布（金丝雀/蓝绿）、Terraform IaC 状态治理、CI/CD 提效与可观测告警收敛 | [DevOps 高频题库](https://kuaimianai.com/interview-questions/devops-engineer) |
| **数据开发 / 大数据** | Spark Shuffle 倾斜调优、Flink Checkpoint 与反压治理、数仓维度建模与复杂 SQL 性能优化 | [数据开发高频题库](https://kuaimianai.com/interview-questions/data-engineer) |
| **网络安全 / 渗透测试** | OWASP Top 10 原理与绕过、内网横向移动与溯源、云原生容器逃逸与应急响应流程 | [网络安全高频题库](https://kuaimianai.com/interview-questions/cybersecurity) |
| **测试开发（QA / SDET）** | 自动化测试分层、高并发全链路压测、混沌工程演练与精准测试覆盖率治理 | [测试开发高频题库](https://kuaimianai.com/interview-questions/qa-sdet) |

---

## 四、游戏研发 / 嵌入式与芯片 / 量化 / AI 产品

| 岗位方向 | 核心高频追问维度（自检关键词） | 完整题库与追问树 |
| :--- | :--- | :--- |
| **游戏客户端研发** | UE5/Unity 渲染管线、GAS 战斗框架、开放世界流式加载与真机 DrawCall/帧率稳帧优化 | [游戏客户端高频题库](https://kuaimianai.com/interview-questions/game-client-engineer) |
| **游戏服务端研发** | C++/Go 高并发网关、状态同步与帧同步权衡、AOI 九宫格/十字链表优化与分布式合服 | [游戏服务端高频题库](https://kuaimianai.com/interview-questions/game-server-engineer) |
| **嵌入式开发** | RTOS 任务调度与优先级反转、DMA/中断与 SPI/I2C/CAN 总线、低功耗设计与驱动排障 | [嵌入式开发高频题库](https://kuaimianai.com/interview-questions/embedded-dev) |
| **FPGA 数字逻辑** | Verilog 可综合风格、STA 时序收敛（Setup/Hold）、跨时钟域 CDC 处理与 AXI/PCIe 排障 | [FPGA 工程高频题库](https://kuaimianai.com/interview-questions/fpga-engineer) |
| **IC 验证工程师** | UVM 平台架构、SystemVerilog 随机约束、功能/代码覆盖率收敛与低功耗 UPF 验证 | [IC 验证高频题库](https://kuaimianai.com/interview-questions/ic-verification) |
| **先进封装工程师** | 2.5D/3D CoWoS 与 HBM 堆叠、TSV/微凸点工艺、热应力翘曲仿真与封装信号完整性 | [先进封装高频题库](https://kuaimianai.com/interview-questions/advanced-packaging-engineer) |
| **无人机飞控工程师** | 多传感器 EKF 姿态解算、PID/LQR 闭环控制、RTOS 实时任务调度与抗风失控保护 | [无人机飞控高频题库](https://kuaimianai.com/interview-questions/uav-flight-control-engineer) |
| **量化开发 / 量化研究** | C++/Python 低延迟交易链路、概率统计与随机过程、Alpha 因子构建与回测过拟合防范 | [量化开发高频题库](https://kuaimianai.com/interview-questions/quant-dev) |
| **AI 产品经理** | Prompt 工程与 Badcase 闭环、LLM Eval 评测指标、RAG/Agent 场景边界与算力成本商业化 | [AI 产品经理高频题库](https://kuaimianai.com/interview-questions/ai-product-manager) |

# 篇一 · DataFlow 全景：从生态定位到代码实现的"整体观"

![DataFlow 全景封面](./images/cover_overview.jpg)

> **图 1-0：篇一封面** · 原始文档（PDF、纯文本、低质量 QA）汇入发光的处理管道，最终结晶为高质量训练集。这张概念图概括了 DataFlow 的核心使命——把"嘈杂数据 → 可训练数据"的工程化流程，封装成一条可声明、可编译、可分发的流水线。

---

## 【总】开篇：DataFlow 是什么？为什么需要它？

### 30 秒电梯陈述

**DataFlow 是一个"以数据为中心的 AI"系统**：它不是模型训练框架，而是模型训练**之前**的那一层基础设施——把 PDF、网页爬取、低质量 QA 等嘈杂源，通过 *生成（Generate）、评估（Evaluate）、过滤（Filter）、精炼（Refine）* 四类算子的组合，转换为高质量的预训练 / SFT / RL 数据。它的工程承诺是：

> **"Generate, Clean, and Prepare LLM Data, All-in-One."**

### 为什么需要它？

过去三年，LLM 界的注意力几乎全在"模型架构"和"训练算法"上。但实践派研究（*Scaling Laws for Neural Language Models*、*Phi-1*、*DataComp-LM*）越来越清晰地指向一个事实：**在算力固定的前提下，数据质量的边际收益远大于模型规模的边际收益**。然而，做"数据"的工程师长期面临三大痛点：

1. **复现难**：A 团队的清洗流程是 100 个脚本的串联，B 团队想复现得逐个文件读；论文里写"我们过滤了低质量数据"，但代码不开放。
2. **复用难**：去重、困惑度过滤、指令复杂度打分……这些算法每个团队都在重写一遍，没有统一的接口契约。
3. **分发难**：把数据流水线交付给客户或社区，需要把依赖、模型、脚本一起打包，没有标准化的扩展机制。

DataFlow 把这三难统一为一句口号：**"算子即原子，流水线即分子，数据即流"**——这便是篇三要升华的主题。在篇一，我们先把这个口号"落地"成可读的代码骨架。

### 在 DCAI 生态中的定位

| 系统 | 主仓库定位 | 强项 | 与 DataFlow 的差异 |
|------|----------|------|------------------|
| **DataFlow** | 数据准备 + 数据合成一体化 | 算子生态、Pipeline-as-Code、WebUI+Agent | 自身不训练模型，专注数据侧 |
| **Nemo-Curator** (NVIDIA) | 预训练数据清洗 | GPU 加速去重、Classifier | 偏 PT 数据，SFT/Agent 数据弱 |
| **Data-Juicer** (阿里) | 数据清洗 + 可视化 | 形式丰富、研究友好 | 算子数量与领域覆盖略少 |
| **Label Studio** | 数据标注 | 人工标注工作流 | 不偏算法，不偏自动清洗 |
| **Ray** | 通用分布式 | Actor/Task 调度 | DataFlow 用 RayOrch 复用其能力 |

DataFlow 的差异化壁垒是：**算子生态最广（100+ 跨 13 个领域）+ 三层抽象最 PyTorch-like + 数据流水线可分发（cookiecutter 模板）**。

---

## 【分·第一层】生态定位与套件组成

### 1.1 DataFlow Suite 五层关系

DataFlow 主仓库不是孤岛，它与四个卫星项目构成完整的 DCAI 工具链：

```mermaid
flowchart TD
    subgraph Suite["DataFlow Suite 五层架构"]
        Main["DataFlow 主仓库<br/>100+ 算子 + Pipeline 抽象"]
        Skills["DataFlow-Skills<br/>教程与最佳实践"]
        WebUI["DataFlow-WebUI<br/>可视化 + AI Agent 助手"]
        Eco["DataFlow-Ecosystem<br/>领域模块分发层"]
        Ray["RayOrch<br/>Ray 分布式编排"]
    end

    Main -->|"被教程覆盖"| Skills
    Main -->|"被可视化操作"| WebUI
    Main -->|"被模块化扩展"| Eco
    Main -->|"被分布式加速"| Ray

    Eco --> MM["DataFlow-MM<br/>多模态"]
    Eco --> AI4S["DataFlow-AI4S<br/>科学领域"]

    Main --> User["最终用户<br/>pip install open-dataflow"]
    WebUI --> User
    Skills --> User

    classDef main fill:#D5B4EC,stroke:#333,stroke-width:2px
    classDef satellite fill:#879DF8,stroke:#333
    classDef ext fill:#81CDF9,stroke:#333
    classDef user fill:#FCD34D,stroke:#333
    class Main main
    class Skills,WebUI,Eco,Ray satellite
    class MM,AI4S ext
    class User user
```

图 1-1：DataFlow Suite 五层关系 · 主仓库是核心，其他四个项目从不同维度（教程、可视化、扩展、加速）补足它的工程闭环

**五层各司其职**：

1. **主仓库**：定义算子抽象、Pipeline 编排、Storage 与 LLM Serving 解耦；
2. **DataFlow-Skills**：把"如何做高质量数据"沉淀成可复用的技能包；
3. **DataFlow-WebUI**：Gradio 可视化 + AI Agent 自动拼装 Pipeline，让非程序员也能用；
4. **DataFlow-Ecosystem**：标准化第三方算子分发协议（如 DataFlow-MM 多模态、DataFlow-AI4S 科学领域）；
5. **RayOrch**：基于 Ray 的 GPU/Actor 调度，让单机算子无缝扩展到千卡集群。

### 1.2 贡献机构图谱

DataFlow 由六家机构联合开源，这种"产学研共建"的模式在国内 DCAI 圈罕见：

| 机构 | 角色 |
|------|------|
| 北京大学（PKU）| 核心架构、DCAI 学术发声 |
| 香港科技大学（HKUST）| SFT 数据算法（DEITA 等） |
| 中科院（CAS）| 多模态、科学领域 |
| 上海 AI Lab | 预训练数据算法、评测 |
| 百川智能 | 工业落地、PT 数据流水线 |
| 蚂蚁集团 | 工程化、分布式加速 |

这种联合带来的直接红利是：算法贡献者（学术机构）和工程贡献者（工业界）在同一框架内对齐，避免"论文代码"和"工业代码"两套实现的常见撕裂。

---

## 【分·第二层】代码结构与三层抽象

### 2.1 目录树速读

下面是主仓库的"骨架版"目录树，只保留对理解架构至关重要的文件：

```
dataflow/
├── cli.py                      # Typer 实现的命令行入口（init/webui/chat/eval/pdf2model/text2model）
├── core/                       # 三大抽象基类
│   ├── operator.py             # OperatorABC：算子原子，只强制一个 run()
│   ├── llm_serving.py          # LLMServingABC：LLM 服务抽象
│   ├── wrapper.py              # WrapperABC
│   └── prompt.py               # PromptABC / DIYPromptABC
├── pipeline/                   # 编排层
│   ├── Pipeline.py             # PipelineABC + compile()/forward() + KeyNode DAG
│   └── nodes.py                # OperatorNode / KeyNode（构建列传递 DAG）
├── wrapper/auto_op.py          # AutoOP / OPRuntime（compile 时拦截算子调用）
├── operators/                  # 100+ 算子，按领域×功能分类
│   ├── general_text/           # 通用文本：filter/eval/refine
│   ├── core_text/              # 核心文本：PromptedGenerator、Text2QA、KCenterGreedy
│   ├── text_pt/                # 预训练质量：Perplexity、FineWeb-Edu、Qurating
│   ├── text_sft/               # SFT 质量与过滤：DEITA、Superfiltering、Instag
│   ├── reasoning/              # 推理增强：QuestionGen/Filter、ModelJudge
│   ├── code/ text2sql/ agentic_rag/ knowledge_cleaning/ pdf2vqa/ chemistry/ core_speech/ core_vision/
├── serving/                    # 11 种 LLM/VLM 服务后端（API、vLLM、SGLang、LiteLLM…）
├── prompts/                    # 各领域提示词模板
├── utils/
│   ├── registry.py             # Registry + LazyLoader（按需动态加载算子）
│   └── storage.py              # FileStorage / LazyFileStorage / BatchedFileStorage…
├── rayorch/                    # Ray 分布式加速层
├── statics/pipelines/          # 21+ 开箱即用流水线（api/cpu/gpu 三档）
├── statics/scaffold/           # cookiecutter 模板（用户自定义算子分发）
└── webui/                      # Gradio WebUI 入口
```

读这份目录树的方法是**从抽象往应用走**：先看 `core/`（抽象基类），再看 `pipeline/`（编排），最后看 `operators/`（具体算法）。这种"从神到形"的读法正是 DataFlow 设计者希望的认知路径。

### 2.2 三层抽象的类图

```mermaid
classDiagram
    class PipelineABC {
        +list op_runtimes
        +bool compiled
        +list accumulated_keys
        +compile() void
        +forward() void
        +_build_operator_nodes_graph() void
        +draw_graph() void
    }

    class OperatorABC {
        +logger
        +tuple ALLOWED_PROMPTS
        +run() void
        +get_desc(lang) str
    }

    class PromptABC {
        +build_prompt() str
    }

    class DataFlowStorage {
        <<abstract>>
        +read(output_type) Any
        +write(data) Any
        +get_keys_from_dataframe() list
    }

    class LLMServingABC {
        <<abstract>>
        +generate_from_input(texts) list
        +cleanup() void
    }

    class Registry {
        +dict _obj_map
        +register(obj) Callable
        +get(name) object
    }

    PipelineABC "1" *-- "many" OperatorABC : contains
    OperatorABC "1" o-- "1" DataFlowStorage : receives via run()
    OperatorABC "1" o-- "0..1" LLMServingABC : may hold
    OperatorABC "1" o-- "0..1" PromptABC : may use
    PipelineABC "1" --> "1" Registry : looks up via LazyLoader
```

图 1-2：DataFlow 三层抽象类图 · Pipeline 持有多个 Operator，Operator 在 run() 时被动接收 Storage、可选持有 LLMServing 与 Prompt。Registry 是工厂入口。

### 2.3 PyTorch-like 对照：让深度学习工程师"零成本"上手

DataFlow 的最大胆设计选择，是把 PyTorch 的三层心智模型直接迁移到数据工程：

| PyTorch | DataFlow | 共同的"声明-执行"语义 |
|---------|---------|--------------------|
| `nn.Module` | `PipelineABC` | 用户继承、在 `__init__` 里声明子模块、在 `forward` 里串起来 |
| `nn.functional` / `nn.Module` 子类 | `OperatorABC` | 原子计算单元，输入输出明确 |
| `tensor op`（如 `torch.add`） | `PromptABC.build_prompt()` | 最底层的字符串/张量操作 |
| `model.compile()` (Torch 2.0) | `pipeline.compile()` | 把命令式 forward 翻译成图，做静态校验 |
| `model(x)` | `pipeline.forward()` | 在编译产物上真正执行 |
| `state_dict` 序列化 | `storage.write()` 落盘 | 把中间状态外化以便断点续跑 |

这种映射不是表面文章，而是**深达语义**的：PyTorch 工程师看到 `pipeline.compile(); pipeline.forward()` 的代码骨架时，会本能地预期"compile 做静态图构建与校验、forward 做实际执行"——而这个预期在 DataFlow 里完全成立。

---

## 【分·第三层】设计理念：compile / forward / KeyNode DAG

这一层是 DataFlow 最值得品的设计。我们用一个"三步走"的视角拆开它。

### 3.1 compile()：把声明式 forward 翻译成算子图

打开 [Pipeline.py](file:///workspace/dataflow/pipeline/Pipeline.py#L43-L58)，看 `compile()` 方法：

```python
def compile(self):
    self.compiled = True
    for k, v in vars(self).items():
        if isinstance(v, OperatorABC):
            setattr(self, k, AutoOP(v, k, self))   # ← 把算子包装成 AutoOP
    self.forward()                                   # ← 调用用户写的 forward，但 run() 已被拦截
    self.forward = self._compiled_forward             # ← 把 forward 替换为编译后的版本
    self._build_operator_nodes_graph()                # ← 构建 OperatorNode/KeyNode DAG
```

短短 5 行，做了三件大事：

1. **算子包装**：把用户 `__init__` 中声明的 `OperatorABC` 实例替换为 `AutoOP` 包装；
2. **空跑 forward**：用户写的 `forward()` 里调用的 `self.xxx_op.run(...)` 此时不再真正执行，而是被 `AutoOP.run` 拦截下来记录为 `OPRuntime`（参见 [auto_op.py#L84-L105](file:///workspace/dataflow/wrapper/auto_op.py#L84-L105)）；
3. **图构建**：基于收集到的 `op_runtimes` 列表，构建 `OperatorNode` 与 `KeyNode` 的双向 DAG（参见 [Pipeline.py#L60-L196](file:///workspace/dataflow/pipeline/Pipeline.py#L60-L196)）。

### 3.2 AutoOP：compile 期的"算子录音机"

```mermaid
sequenceDiagram
    autonumber
    participant U as User Pipeline
    participant C as compile()
    participant A as AutoOP.run
    participant R as op_runtimes list
    participant G as _build_operator_nodes_graph

    U->>C: pipeline.compile()
    C->>C: 把所有 OperatorABC 替换为 AutoOP
    C->>U: 调用 self.forward()
    U->>A: self.step1_op.run(storage=..., input_key="text")
    A->>A: inspect.signature 绑定参数
    A->>R: append OPRuntime(op, name, kwargs)
    A-->>U: 返回 None（不真正执行）
    U->>A: self.step2_op.run(storage=..., input_key="text")
    A->>R: append OPRuntime(op, name, kwargs)
    A-->>U: 返回 None
    C->>G: 用 op_runtimes 构建 OperatorNode + KeyNode DAG
    G->>G: 校验列传递完整性
    G-->>C: 校验通过 / raise KeyError
    C-->>U: pipeline.forward 已替换为 _compiled_forward
```

图 1-3：compile 时序图 · AutoOP 是"算子录音机"，把用户 forward 里的 run() 调用录制为 OPRuntime，编译期不真正读数据

[auto_op.py](file:///workspace/dataflow/wrapper/auto_op.py#L84-L105) 中 `AutoOP.run` 的核心逻辑：

```python
def run(self, *args, **kwargs):
    self._signature = inspect.signature(self._orig_run)
    bound_args = self._signature.bind(*args, **kwargs)
    bound_args.apply_defaults()
    final_kwargs = self._flatten_bound_arguments(bound_args, self._signature)
    self._pipeline.op_runtimes.append(
        OPRuntime(operator=self._operator,
                  operator_name=self._operator_name,
                  args=dict(final_kwargs))
    )
    # 不调用 self._orig_run！返回 None
```

注意最后一行：**它故意不调用原 `run()`**。这正是"声明式"的本质——用户在 forward 里写 `op.run(...)`，编译期把这行当作"声明"而非"调用"。

### 3.3 KeyNode DAG：把"列传递"提升为一等公民

DataFlow 把数据流抽象为"列（key）的有向图"。每个 `OperatorNode` 有 `input_keys`（消费哪些列）和 `output_keys`（产出哪些列），列在算子之间通过 `KeyNode` 双向指针互连：

```mermaid
flowchart LR
    subgraph DS["DATASET-INPUT"]
        DK0["raw_content"]
    end

    subgraph OP1["OperatorNode 1: KCenterGreedyFilter"]
        I1["input_key=text"]
        O1["output_key=text"]
    end

    subgraph OP2["OperatorNode 2: Text2QAGenerator"]
        I2a["input_key=text"]
        O2a["output_prompt_key=generated_prompt"]
        O2b["output_question_key=generated_question"]
        O2c["output_answer_key=generated_answer"]
    end

    subgraph OP3["OperatorNode 3: Text2QASampleEvaluator"]
        I3a["input_question_key=generated_question"]
        I3b["input_answer_key=generated_answer"]
        O3a["output_question_quality_key=question_quality_grades"]
        O3b["output_answer_alignment_key=answer_alignment_grades"]
    end

    DS --> OP1 --> OP2 --> OP3

    DK0 -.->|"key=text"| I1
    O1 -.->|"key=text 透传"| I2a
    O2b -.->|"key=generated_question"| I3a
    O2c -.->|"key=generated_answer"| I3b

    classDef dataset fill:#FCD34D,stroke:#333
    classDef op fill:#879DF8,stroke:#333
    class DS dataset
    class OP1,OP2,OP3 op
```

图 1-4：KeyNode DAG 示意（以 text2qa_pipeline 为蓝本）· 每条虚线代表一个 KeyNode 指针对，把"上游产出此 key 的算子"与"下游消费此 key 的算子"双向链接起来

[Pipeline.py](file:///workspace/dataflow/pipeline/Pipeline.py#L100-L135) 中 `accumulated_keys` 的传递逻辑是 DAG 校验的灵魂：

```python
# 初始 keys = 数据集自带的列
self.accumulated_keys.append(copy.deepcopy(iter_storage_keys))
# 逐个算子：检查 input_keys 是否都在 accumulated_keys[-1] 里
for op_node in self.op_nodes_list:
    for input_key in op_node.input_keys:
        if input_key not in self.accumulated_keys[-1]:
            error_msg.append({...})     # 收集错误
    # 把 output_keys 累加进 accumulated_keys
    for output_key in op_node.output_keys:
        if output_key not in iter_storage_keys:
            iter_storage_keys.append(output_key)
    self.accumulated_keys.append(copy.deepcopy(iter_storage_keys))
# 任何 KeyError 都在编译期暴露，绝不留到运行期
if len(error_msg) != 0:
    raise KeyError(msg)
```

这段代码的工程价值在于：**它在编译期就告诉你"算子 3 找不到 `generated_question` 这一列"**——而不是让你跑到第 3 个算子时才发现数据没接上。这是把"类型检查"从语言层下沉到数据流层的精彩实践。

### 3.4 真实案例：PDF→VQA 流水线的 DAG

打开 [pdf_vqa_extract_pipeline.py](file:///workspace/dataflow/statics/pipelines/api_pipelines/pdf_vqa_extract_pipeline.py#L13-L107)：

```python
class PDF_VQA_extract_optimized_pipeline(PipelineABC):
    def __init__(self):
        super().__init__()
        self.storage = FileStorage(...)
        self.llm_serving = APILLMServing_request(...)
        self.pdf_merger = PDF_Merger(...)
        self.mineru_executor = FileOrURLToMarkdownConverterFlash(...)
        self.input_formatter = MinerU2LLMInputOperator()
        self.vqa_extractor = ChunkedPromptedGenerator(...)
        self.llm_output_parser = LLMOutputParser(...)
        self.qa_merger = QA_Merger(...)
        self.vqa_format_converter = VQAFormatter(...)

    def forward(self):
        self.pdf_merger.run(storage=self.storage.step(),
            input_pdf_list_key="input_pdf_paths",
            input_name_key="name",
            output_pdf_path_key="merged_pdf_path")
        self.mineru_executor.run(storage=self.storage.step(),
            input_key="merged_pdf_path",
            output_key="vqa_markdown_path")
        self.input_formatter.run(storage=self.storage.step(),
            input_markdown_path_key="vqa_markdown_path",
            output_converted_layout_key="converted_vqa_layout_path")
        # ... 后续 4 个算子
```

当用户在 main 里写：

```python
pipeline = PDF_VQA_extract_optimized_pipeline()
pipeline.compile()    # ← 编译期：构建 DAG + 校验列传递
pipeline.forward()    # ← 运行期：真正执行 7 个算子
```

`compile()` 会在编译期完成两件事：

1. 把 7 个算子录制为 7 个 `OperatorNode`；
2. 校验 `merged_pdf_path → vqa_markdown_path → converted_vqa_layout_path → extracted_llm_vqa_path → extracted_vqa_path → vqa_pair → messages/images` 这条列链是否连贯。一旦链断裂，立即 raise `KeyError`。

---

## 【分·第四层】整体数据流：从输入到输出

### 4.1 端到端主流程

```mermaid
flowchart LR
    Raw["原始数据<br/>PDF / JSON / JSONL / HF / ModelScope"] --> Storage
    subgraph SP["DataFlowStorage 抽象层"]
        Storage["FileStorage /<br/>LazyFileStorage /<br/>BatchedFileStorage /<br/>StreamBatchedFileStorage /<br/>MyScaleDBStorage"]
    end
    Storage -->|"read(dataframe)"| Op1["Operator 1<br/>e.g. MinHash Dedup"]
    Op1 -->|"storage.write(filtered_df)"| Storage2[Storage.step]
    Storage2 --> Op2["Operator 2<br/>e.g. FineWeb-Edu Filter"]
    Op2 --> Storage3[Storage.step]
    Storage3 --> OpN["Operator N<br/>e.g. Text2QAGenerator"]
    OpN --> Final["最终高质量数据集<br/>.jsonl / .parquet / MyScaleDB"]

    classDef raw fill:#FCD34D,stroke:#333
    classDef storage fill:#D5B4EC,stroke:#333
    classDef op fill:#879DF8,stroke:#333
    classDef final fill:#81CDF9,stroke:#333
    class Raw raw
    class Storage,Storage2,Storage3 storage
    class Op1,Op2,OpN op
    class Final final
```

图 1-5：端到端数据流主流程 · Storage 是算子之间的"共享内存"，每个算子读 DataFrame、写 DataFrame，下游算子读上游算子的产出

值得强调的是：**Storage 与算子解耦**。同一个算子（如 `MinHashDeduplicateFilter`）配合不同 Storage 实现时，无需改一行代码就能从单机 JSONL 切换到流式 BatchedFileStorage，再切换到 MyScaleDB 分布式数据库。这种解耦是 DataFlow 让算法工程师"只关心算法"的工程基石。

### 4.2 五种 Storage 实现对比

| Storage 类 | 适用场景 | 内存占用 | 断点续跑 | 典型用户 |
|-----------|---------|---------|---------|---------|
| `FileStorage` | 小规模（< 10 万条） | 高（全量 load） | 不支持 | 新手、Demo |
| `LazyFileStorage` | 中规模，进程退出自动 flush | 中 | 通过 flush_all_steps | 研究实验 |
| `BatchedFileStorage` | 大规模，按 batch 切分 | 低（按 batch） | 支持 last_success_step | 工业生产 |
| `StreamBatchedFileStorage` | 超大规模，流式迭代 | 极低 | 支持 | 千卡分布式 |
| `MyScaleDBStorage` | 多人协作 / 跨服务共享 | 0（存数据库） | 数据库事务 | 企业数据中台 |

### 4.3 11 种 LLM Serving 后端

算子与 LLM 后端的解耦同样彻底。`LLMServingABC` 抽象只要实现 `generate_from_input(texts) -> list[str]`，下面的所有后端都能无缝替换：

| 后端 | 适用 | 关键特性 |
|------|------|---------|
| `APILLMServing_request` | OpenAI/Claude/Gemini API | 并发 `max_workers`，按 token 计费 |
| `LocalModelLLMServing_vllm` | 本地 GPU | vLLM 引擎，PagedAttention |
| `LocalModelLLMServing_sglang` | 本地 GPU | SGLang 引擎，RadixAttention |
| `LocalModelLLMServing_hf` | 本地 CPU/GPU | HuggingFace transformers |
| `LiteLLMServing_request` | 多 Provider 统一 | 100+ Provider 适配 |
| `VertexAILLMService_request` | Google Cloud | Vertex AI |
| `LightRAGLLMServing_*` | RAG 场景 | LightRAG 框架 |
| …还有 4 种垂类后端 | | |

[Pipeline.py](file:///workspace/dataflow/pipeline/Pipeline.py#L517-L541) 的 `_compiled_forward` 用引用计数管理 LLM Serving 生命周期：当某个 serving 被所有依赖它的算子用完，立即 `cleanup()` 释放显存。这种"RAII 风格的资源管理"在数据工程框架里极为罕见。

---

## 【总】收束：DataFlow 全景回扣

### 全篇回扣图

```mermaid
flowchart TD
    Mission["使命：Generate, Clean, Prepare LLM Data"]
    Mission --> E["生态定位<br/>DataFlow Suite 五层"]
    Mission --> A["代码结构<br/>core / pipeline / operators / serving / utils"]
    Mission --> P["设计理念<br/>compile / forward / KeyNode DAG"]

    E --> PH["哲学升华<br/>(篇三主题)"]
    A --> PH
    P --> PH

    PH --> Quote["三句话箴言:<br/>算子即原子 / 列即图 / GEFR 闭环"]

    classDef mission fill:#FCD34D,stroke:#333,stroke-width:2px
    classDef layer fill:#879DF8,stroke:#333
    classDef phil fill:#D5B4EC,stroke:#333,stroke-width:2px
    class Mission mission
    class E,A,P layer
    class PH,Quote phil
```

图 1-6：篇一回扣图 · 使命 → 三层结构 → 哲学升华，对应"形 → 骨 → 神"的认知阶梯

### 三句话总结

1. **生态位**：DataFlow 是 DCAI 时代的"数据侧 PyTorch"——它不训练模型，但把模型训练前的所有数据工作变成了可声明、可编译、可分发的代码。
2. **抽象层**：Pipeline↔nn.Module、Operator↔nn.Functional、Prompt↔tensor op 的三层映射，让深度学习工程师"零成本"上手。
3. **工程亮点**：`compile()` 在编译期用 KeyNode DAG 校验列传递完整性，把"数据接错了"这类 bug 从运行期提到编译期，这是数据工程领域罕见的"类型检查"实践。

### 使用指南：3 分钟跑通第一个 Pipeline

下面用真实仓库里自带的 [text2qa_pipeline.py](file:///workspace/dataflow/statics/pipelines/api_pipelines/text2qa_pipeline.py) 演示从安装到产出的全流程：

```bash
# 步骤 1：安装 DataFlow（推荐 uv，比 pip 快 10 倍）
pip install uv
uv pip install open-dataflow

# 步骤 2：初始化工程目录（cookiecutter 模板）
dataflow init base
cd dataflow_project/

# 步骤 3：把官方流水线拷到本地
cp ../dataflow/statics/pipelines/api_pipelines/text2qa_pipeline.py .

# 步骤 4：填入你的 OpenAI API Key
export OPENAI_API_KEY="sk-..."
# 或修改 text2qa_pipeline.py 中的 api_url/key_name_of_api_key

# 步骤 5：跑起来
python text2qa_pipeline.py

# 步骤 6：查看产出
ls cache_local/
# dataflow_cache_step0.json  dataflow_cache_step1.json  dataflow_cache_step2.json ...
```

**输出解读**：每个 `dataflow_cache_stepN.json` 是一个算子执行后的中间快照，对应 Storage 的一次 `write()`。当你想 debug"为什么某个算子的输出不对"时，直接读对应的 step 文件即可——这是 DataFlow 给数据工程师最大的善意。

**进阶玩法**：把上面的 `python text2qa_pipeline.py` 换成：

```python
pipeline = Text2QA_APIPipeline()
pipeline.compile()             # 编译期校验列传递
pipeline.draw_graph()          # 弹出浏览器看 DAG 可视化
pipeline.forward()             # 运行期执行
```

你会看到一个浏览器自动打开，画出本篇图 1-4 那张 DAG 的真实版本——这就是 DataFlow 把"代码即文档"做到极致的体验。

---

## 篇一图语法自检报告

| 图编号 | 类型 | 检查项 | 结果 |
|--------|------|--------|------|
| 1-0 | 封面图 | AI 生成 jpg | ✓ |
| 1-1 | flowchart TD | subgraph 标题用双引号 | ✓ |
| 1-2 | classDiagram | 关系箭头 `<|--`/`o--`/`*--`/`-->` 规范 | ✓ |
| 1-3 | sequenceDiagram | `->>` 与 `-->>` 不混用，autonumber 独占行 | ✓ |
| 1-4 | flowchart LR | 节点标签含特殊字符用双引号 | ✓ |
| 1-5 | flowchart LR | subgraph 标题用双引号 | ✓ |
| 1-6 | flowchart TD | 边标签 `-->|"text"|` 统一 | ✓ |

所有 Mermaid 图均通过自检：顶层无缩进、关键字独占首行、引号配对、边语法不混用。

---

**下一篇** → [篇二 · 算子解构：从论文原理到代码实现的"具体观"](./02_具体观_算子原理与论文实现.md)

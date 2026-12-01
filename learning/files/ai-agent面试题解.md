# 1、请介绍一下 AI 超级智能体项目的整体架构设计，有哪些模块？
自上而下主要分为5块
最上层是客户端，也就是前端。
请求进来后，会经过 API 接口层，负责接收客户端请求，并与下游服务通信，我使用Spring MVC实现。
然后就到了项目的核心 —— 业务应用层，包含了我开发的 具体AI应用，如‘AI 恋爱大师’ 和 ‘BaiManus 智能体’ 。 
为了支撑这些业务，我构建了一个 AI 能力层。这一层我基于 Spring AI 框架进行了定制，封装了大模型、RAG 知识库，引入了 MCP 协议来标准化工具调用。 
最后最底层就是基础设施，包括向量数据库和各类三方 API。
这套架构最大的好处就是模块解耦，后期想扩展新模型或者加新功能都非常方便。



# 2、什么是Spring AI框架？它有哪些核心特性？
Spring AI 是一个基于 Spring 生态系统的 AI 应用开发框架，主要目标是简化 AI 功能与 Spring 应用的集成。它通过提供统一的 API 和抽象，让 Java 开发者可以更便捷地接入和使用各种 AI 大模型及相关技术，忽略底层实现的差异。通过官网，我们可以了解到 Spring AI 框架有以下核心特性：

- 跨 AI 供应商的可移植 API 支持：为聊天、文本转图像和嵌入模型提供了统一的 API，支持同步和流式调用，支持访问特定模型的功能。
- 广泛的 AI 模型供应商支持：支持包括 OpenAI、微软 Azure、Anthropic、Google、Ollama 在内的主流 AI 模型供应商。
- 结构化输出：能够将 AI 模型的输出自动映射到 POJO，方便在 Java 应用中处理。
- 向量数据库集成：支持与多种主流向量数据库的集成，还提供了跨向量存储的可移植 API。
- 工具/函数调用 (Tool/Function Calling)：支持模型请求执行客户端定义的工具和函数，扩展模型的能力。
- ETL框架：提供了文档抽取、转换和加载（ETL）的组件，用于数据工程和 RAG 知识库的构建。
- Spring Boot 自动配置与启动器：为 AI 模型和向量存储提供了自动配置和 Starter 依赖，简化项目配置。
- ChatClient API：提供了类似于 WebClient 和 RestClient 的流式API，提高与 AI 模型交互的便捷性。
- Advisors API：一种拦截器机制，封装了常见的 AI 功能，如对话记忆、RAG 等，还支持自定义，可以在调用 AI 前后执行额外操作。

这些特性共同构成了 Spring AI 框架的基础，提升 AI 应用的开发效率和可维护性。

## 精简版回答：
Spring AI 是 Spring 官方推出的 AI 应用框架，核心是把 “AI 集成” 变成像 Spring 一样简单。

- 它提供统一的模型调用 API，兼容几乎所有主流大模型；
- 支持结构化输出、工具调用、向量数据库与 RAG、ETL 文档处理、流式对话、拦截器等能力；
- 并通过 Spring Boot Starter 做了自动化集成，让 Java 能轻松构建企业级 AI 应用。





# 3、你在 AI 超级智能体项目中如何利用 Spring AI 开发应用？用到了哪些特性？
1.利用了spring-ai-alibaba-starter来实现与大模型的集成 
2.使用chatmodel和chatclient来实现与大模型的对话 
3.利用他的结构化输出功能将输出转化为java的对象 
4.使用messagechatmemoryadvisor实现上下文记忆功能 
5.利用rag生成，使用了springai自带的etl技术，实现文档抽取，文本切割以及对文档实现关键词总结。 
6.使用tool注解自定义需要用到的工具 
7.通过toolcallbackprovider将外部mcp服务注册到chatclient



# 4、如何实现程序和 AI 大模型的集成？有哪些方式？
程序和 AI 大模型的集成主要有 4 种方式：SDK 接入、HTTP 接入、Spring AI 框架、LangChain4j 框架。

1. SDK 接入：直接用大模型厂商提供的官方 SDK，比如阿里云灵积、OpenAI 的 Java SDK。好处是类型安全、错误处理完善，坏处是跟厂商绑死了，换模型就得改代码。
2. HTTP 接入：自己构造 HTTP 请求调用 REST API。灵活性最高，不挑语言，但得自己处理序列化、重试、异常这些脏活累活。
3. Spring AI 框架：Spring 生态的 AI 抽象层，一套接口对接多个模型厂商。换模型只改配置，代码不动。
4. LangChain4j 框架：Java 版的 LangChain，专门搞复杂 AI 应用的，支持 RAG、Agent、工具调用这些高级玩法。

最终，在项目中我主要使用的是 Spring AI 框架接入：它是 Spring 生态的一部分，社区活跃、文档齐全；通过 Starter 可以快速整合向量数据库、MCP 等组件；API 设计简洁，几行代码就能跑起来。

## 面试回答：
“实现集成主要有三个层次，我会根据业务需求来选择： 第一是简单集成，如果只是做个 Demo，我会直接用官方提供的 SDK 或者 HTTP 接口调用，快速验证。 第二是企业级集成（推荐），在正式生产环境中，我会使用 Spring AI 或 LangChain 这样的编排框架。这样做最大的好处是解耦，通过统一的接口层屏蔽了底层模型的差异（比如从 GPT-4 切换到 DeepSeek 无需改代码），同时也方便集成 RAG 和函数调用等复杂功能。 第三是私有化集成，如果涉及核心敏感数据，我会利用 Ollama 在本地部署开源模型，然后通过框架连接本地服务，确保数据安全。”

补充亮点： “其实这三者不是互斥的，比如在我的项目中，我使用 Spring AI 作为统一入口（第三种），在开发环境连接 Ollama 本地模型省钱（第四种），在生产环境切换配置连接 OpenAI 保证效果（第一/二种）。这正是使用框架集成的优势。”

## 扩展：
提问：如果要在生产环境做模型灰度切换，比如 10% 流量走新模型，怎么实现？

回答：Spring AI 本身不支持灰度，得自己在上层做。可以定义多个 ChatClient Bean，一个绑 OpenAI 一个绑 Ollama，然后写个路由组件根据用户 ID 哈希或者随机数决定走哪个。也可以用 Spring Cloud Gateway 在网关层做流量分发，把请求路由到不同的服务实例。

提问：Spring AI 和 LangChain4j 怎么选？

回答：如果你的项目本身就是 Spring Boot 应用，优先 Spring AI，生态融合好、配置简单。如果要搞复杂的 Agent、多步推理、工具链编排，LangChain4j 的抽象更丰富。两者也可以混用，LangChain4j 有 Spring Boot Starter，可以和 Spring AI 共存。

提问：流式响应的场景下，客户端断开连接了，服务端怎么知道？

回答：Spring WebFlux 的 Flux 在客户端断开时会触发 cancel 信号，可以通过 doOnCancel 回调来处理清理逻辑。实际上大模型 API 调用一旦发出去，钱就扣了，客户端断不断开不影响计费。所以重点不是省钱，而是及时释放服务端资源。



# 5、你在 AI 超级智能体项目中集成了哪些大模型，遇到了什么挑战？
在 AI 超级智能体项目中，我主要集成了通过阿里云百炼平台提供的阿里系大模型（如通义千问系列）以及通过 Ollama 在本地部署的开源大模型。

- 阿里云百炼大模型：主要通过 Spring AI Alibaba 框架接入，这个框架与标准的 Spring AI 兼容，并为阿里系大模型提供了便捷的集成方式。我在项目中实现了直接使用阿里云提供的 DashScope SDK 和通过 HTTP 请求调用其 API 的方式。
- 本地 Ollama 大模型：通过 Spring AI 支持的 spring-ai-ollama-spring-boot-starter 进行整合，配置好模型的 base-url 和模型名称后，即可利用 Spring AI 的 ChatModel 和 ChatClient 对象进行调用。


引入多个大模型时会出现多个EmbeddingModel，自动配置的 VectorStore 就无法识别出要使用哪一个，为此，我采用了手动配置 PgVectorStore Bean 的方式，并在启动类中排除自动配置，明确指定需要使用的 EmbeddingModel，成功解决了冲突。



# 6、如何实现 AI 多轮对话功能？如何解决对话记忆持久化问题？
多轮对话功能的关键在于让 AI 具备“记忆能力”，即能够记住与用户之前的对话内容并保持上下文连贯。在本项目中，我使用了 Spring AI 框架提供的对话记忆 (Chat Memory) 和 Advisor (顾问) 特性来实现这个功能。

具体实现操作上来说，我主要通过构造 ChatClient 来实现功能更丰富、更灵活的 AI 对话。ChatClient 支持使用 Advisors，可以理解为一系列可插拔的拦截器，在调用 AI 前后执行额外操作。其中 MessageChatMemoryAdvisor 就是实现多轮对话的关键 Advisor，它的作用是从对话记忆中检索历史对话，并将对话历史作为消息集合添加到当前的提示词中，实现让 AI 模型能够“记住”之前的交流。

MessageChatMemoryAdvisor 依赖于 ChatMemory 接口的实现来存取对话历史。ChatMemory 接口中定义了保存消息、查询消息和清空历史的方法。

默认情况下会使用 InMemoryChatMemory 实现，从这个类名可以看出对话记忆仅存在于内存中，一旦服务重启，记忆就会丢失。为了解决这个问题，需要将对话记忆持久化。

Spring AI 提供了多种持久化方案，例如 JdbcChatMemory 可以将对话保存在关系型数据库中。但是在本项目中，考虑到 spring-ai-starter-model-chat-memory-jdbc 依赖版本较少且缺乏相关介绍，我选择了自定义实现 ChatMemory 接口的方式：

1. 开发一个 FileBasedChatMemory 类，它实现了 ChatMemory 接口。
2. 使用高性能的 Kryo 序列化库将对话消息（Message 对象及其子类）序列化后保存到本地文件中，读取时再进行反序列化。选择 Kryo 是因为 Message 接口有多种实现，结构不一，且没有无参构造和 Serializable 接口，普通的 JSON 序列化难以处理。

通过这种方式，我将对话的上下文信息持久化到了指定的文件目录，解决了内存记忆丢失的问题。

## 精简回答：
本项目通过spring AI提供的chatmemory和advisor实现对话记忆持久化和多轮对话功能，chatmemory用于存储历史对话，advisor类似拦截器用于在调用AI前后执行额外操作。

具体来说，首先创建chatclient用于调用AI。然后实现chatmemory接口，由于默认的实现类inmemorychatmemory将历史对话存在内存中，重启服务会丢失数据，所以我自定义filebasedchatmemory实现chatmemory接口，使用kryo序列化库将历史对话存到文件中，实现持久化存储。

最后定义messagechatmemoryadvisor，在调用AI前将历史对话作为message拼接到用户问题上。


# 7、你在 AI 超级智能体项目中如何实现对话记忆持久化？

在本项目中，对话记忆持久化是通过自定义一个名为 FileBasedChatMemory 的类来实现的。FileBasedChatMemory 的核心实现思路是将每个对话的聊天记录序列化后存储在单独的文件中，文件名与对话 ID 相关联。它主要依赖 Kryo 序列化库来处理 Message 对象的存取。

几个实现关键：

1.初始化与目录管理：FileBasedChatMemory 在构造时会接收一个文件目录路径（BASE_DIR）作为参数，所有对话记录文件都将存储在该目录下。如果指定的目录不存在，它会自动创建该目录。2.Kryo序列化配置：因为 Spring AI 中的 Message 是一个接口，有多种不同的子类实现（如 UserMessage、SystemMessage），这些子类结构不一致，并且没有无参构造函数或未实现 Serializable 接口，导致直接使用标准 Java 序列化或普通的 JSON 序列化会出现报错。

3.核心方法实现（本质上是增删改查）：

add(String conversationId, List messages)：当需要添加新的消息到某个对话时，这个方法首先会根据 conversationId 获取或创建一个该对话的消息列表（getOrCreateConversation）。然后将新消息追加到列表中，通过 saveConversation 方法将整个更新后的消息列表序列化回文件。

get (String conversationId, int lastN)：根据 conversationId 读取对应的对话文件，反序列化出完整的消息列表（getOrCreateConversation）。然后，根据 lastN 参数返回最近的 N 条消息，如果消息总数少于 lastN，则返回所有消息。

clear (String conversationId)：根据 conversationId 找到对应的对话文件并将该文件删除。




# 8、什么是结构化输出？Spring AI 是怎么实现结构化输出的？
定义：结构化输出是指将大模型返回的文本数据转化为具有特定格式的数据，比如Json、Xml或者Java类。

总体：Spring AI 是两个步骤来实现结构化输出的，分为调用大模型前和调用大模型后的两个操作。

调用前，Spring AI 会将指令添加到提示器里面，明确告诉 AI 我需要你返回什么格式的数据。

调用后，根据返回的数据，一般是Json格式的字符串，使用转化器将其转化为指定格式的数据。Spring AI 内置了很多转换器的实现。

总结：也就是说，首先通过修改提示词告诉 AI 需要转化的特定格式，再调用转化器对返回的字符串进行转化，这样就实现了结构化输出。

回归项目：在项目当中，可以使用ChatClient的 .entity 来快速实现结构化输出，将结果映射到 Java类上。但是结构化输出只能说是尽可能进行转化，模型并不能保证每次都完美实现。



# 9、什么是Re Reading？如何基于 Spring AI 实现 Re Reading Advisor？
Re-Reading (重读)，也称为 Re2，是一种通过让大语言模型重新阅读问题来提高其推理能力的技术。核心思想是，对于复杂问题，重复阅读和审视问题有助于模型更好地理解题意和约束，从而生成更准确、更深入的回答，有文献研究证明这是有一定效果的。不过，这种方法会把用户问题重复一遍，问题部分的输入 Token 翻倍、成本随之增加，所以在面向 C 端开放的应用中需要谨慎使用。

在 Spring AI 中，可以通过自定义 Advisor 来实现 Re-Reading 功能：

1. 创建自定义 Advisor 类：该类需要同时实现 CallAdvisor（用于同步请求）和 StreamAdvisor（用于流式请求）接口，让该类更通用。对应需要实现的方法分别是 adviseCall 和 adviseStream。

注意：Spring AI 1.0 之前的版本使用的是 CallAroundAdvisor / StreamAroundAdvisor 接口和 aroundCall / aroundStream 方法，1.0 正式版已更新为上述新 API。

2. 修改用户提示词：在 Advisor 的处理逻辑中（adviseCall 或 adviseStream 方法内），对用户的原始输入文本进行改写。改写的格式通常是将原始输入重复一遍，并用明确的指令引导模型重新阅读，通过看源码能够看到提示词：

```
{Input_Query}
Read the question again: {Input_Query}
```

其中，`{Input_Query}` 是用户原始的提问内容。

3. 传递给模型：将改写后的提示词传递给大语言模型进行处理。



# 10、在 AI 超级智能体项目中你是如何实现 RAG 知识库构建的？
RAG 分为四步，收集文档并切割，将文档转换成向量并存储到向量数据库，根据查询在向量数据库中检索文档，根据检索结果进行查询增强。

在项目中，我主要通过 Spring AI + 本地知识库的方式来构建和实现 RAG 知识库功能。 首先，我把知识内容整理成 Markdown 文档，然后用 Spring AI 的 MarkdownDocumentReader 读取文件内容，并为每个文档加上元数据，方便后续检索。

接着，这些文档会通过 EmbeddingModel 转换成向量，存入 Spring AI 内置的内存型向量数据库 SimpleVectorStore。它可以直接接收并处理文档列表的写入请求，内部完成向量化和存储过程。

在查询阶段，我用 Spring AI 的 QuestionAnswerAdvisor 做无感集成。它会在用户提问时自动检索最相关的文档片段，把这些内容拼进用户的原始问题中形成增强 Prompt，再交给大模型生成更准确、更有知识支撑的回答。

第二种是直接在阿里云百炼平台构建云知识库。

构建好知识库后，使用 SpringAI 提供的 RetrievalAugmentationAdvisor 进行文档检索与查询增强。具体来说，RetrievalAugmentationAdvisor 接收到用户查询后先调用 querytransfomer 进行查询重写等预处理，再将预处理后的查询交给 DocumentRetriever 进行检索，最后检索结果通过 QueryAugmenter 拼接到用户提示词输入 LLM。


# 11、RAG 的文档处理流程是怎样的？
RAG 文档处理流程的核心目标是把原始文档转成 AI 能检索、能理解的格式，让大模型在回答问题时能参考外部知识，不再只靠自己脑子里那点预训练数据。

整个流程分四个阶段： 1）文档收集和切割 收集阶段从各种数据源拉取原始文档，PDF、Markdown、网页、数据库都行。预处理阶段做清洗工作，把 HTML 标签、广告这些干扰信息剔掉，格式统一之后再把长文档切成小块。切出来多少块、每块多大，取决于文档长度和切割策略。

2）向量转换和存储 用 Embedding 模型把每个文本块转成高维向量，OpenAI 的 text-embedding-3-small 输出 1536 维，国产的 BGE-M3 支持最长8192 token 的输入，输出 1024 维向量。生成的向量连同原始文本和元数据一起塞进向量数据库，Milvus、Pinecone、Chroma 都是常用选择。 这两步走完就是一个完整的 ETL 流程，抽取、转换、加载。

3）文档过滤和检索 用户提问进来，先用同一个 Embedding 模型把问题也转成向量，然后在向量库里做相似度搜索，一般取 Top-K 个最接近的结果。检索时还能根据元数据做过滤，只查某个时间段的文档，或者只查某个来源的内容。

4）查询增强和关联 把检索到的文档块和用户原始问题拼在一起，组成增强后的 prompt 丢给大模型。模型拿着这些外部知识生成回答，准确率比纯靠自己编的高多了。最后还能在回答里标注信息来源，让用户知道哪句话是从哪个文档里捞出来的。

这套流程能有效缓解大模型知识过时和"幻觉"问题，你问它今天的股价，它能从检索到的最新数据里找答案，不会瞎编一个。

## 追问：

提问：检索出来的文档块顺序重要吗？放在 prompt 里的位置会影响模型回答吗？

回答：顺序确实有影响，大模型对 prompt 中间部分的注意力会弱一些，这个现象叫"Lost in the Middle"。相关性最高的文档块最好放在 prompt 开头或结尾，中间塞次要的。有研究（Liu et al., 2023）测过，在多文档问答里把关键信息从开头挪到中间，GPT-3.5-Turbo 的准确率能掉 20% 以上，甚至比不给任何文档时还低。

提问：向量检索的相似度阈值怎么设？设太高会怎样，设太低又会怎样？

回答：阈值设太高，检索不到东西，模型只能干瞪眼，回答"我不知道"或者开始瞎编。设太低，捞回来一堆不相关的内容，噪音太多，模型被带偏。一般做法是先不设阈值，观察 Top-K 结果的分数分布，找一个明显的分数断层点作为阈值。还有一种是动态阈值，根据最高分的比例来定，比如取 Top-1 分数的一定比例作为过滤线。



# 12、什么是 ETL 数据处理？在构建 RAG 知识库时有什么作用？你是如何利用 Spring AI 实现 ETL 的？
ETL（Extract, Transform, Load）数据处理是一种标准的数据集成过程，指的是从各种数据源中抽取（Extract）数据，对数据进行清洗、转换重构等转换（Transform）操作，最后将处理后的数据加载（Load）到目标数据仓库中。这个概念在大数据领域非常流行。


抽取：使用DocumentReader将项目中的文档读取出来
转换：使用DocumentTransformer对加载文档进行拆分，实际上使用的是DocumentReader中的自动拆分功能 
加载：使用DocumentWrier的子类VectorStore将数据存储到基于内存的向量数据库，使用Document列表进行存储


# 13、AI 超级智能体项目中，你是如何实现 RAG 向量存储的？为什么这么实现？
在项目中，我选择使用PostgreSQL这个关系型数据库进行存储，然后安装了PGVector扩展，就可以让PostgreSQL数据库能够存储高维向量数据，并且执行高效的相似性搜索 。
选择原因： 
1.整合现有的基础设施：因为有很多传统业务都会把数据存储在这种关系型数据库中，直接给原有的数据库安装扩展就能实现向量的相似性搜索，而不需要额外搞一个套向量数据库，人力物力成本都很低，所以这种方案很受企业的青睐，而且也是目前实现RAG的主流方案
2.数据一致性和事务支持：将向量和业务数据存储在一个数据库中，有利于保证数据的一致性，并能利用PostgreSQL成熟的事务处理，备份恢复等特性 
3.PostgreSQL具有良好的生态系统，包括各种工具、驱动程序和社区支持 
4.SpringAI对PGVector提供了良好的集成支持，在java和Spring Boot的应用中接入成本非常低




# 14、在 AI 超级智能体项目中，你为什么要设计批处理优化策略？它解决了什么问题？
我在处理大量文档嵌入时踩过这个坑，所以设计了批处理。
核心解决四个问题：
一是嵌入模型有最大 Token 限制，单次塞入超长文本会直接报错，分批能保证每批都在窗口内；
二是大请求会给网络传输和嵌入服务造成压力，拆成小批次后处理时间更可控，吞吐和稳定性都更好；
三是错误隔离，如果某个批次失败只需重试这一小批，不用全盘重来；
四是小批次更省客户端内存。 


# 15、在 AI 超级智能体项目中，你怎么实现自动元信息标注？元信息有什么作用？
我在项目中通过两种方式标注元信息。
自动标注用 Spring AI 的 KeywordMetadataEnricher，让 AI 分析文档并提取最相关的关键词写入 metadata；
手动标注则在 MarkdownDocumentReader 读取时通过 withAdditionalMetadata 补充固定信息，如文件名、文档类别等。

元信息主要有四块价值：
一是增强检索精度，支持按类别、年份等维度做精确过滤；
二是给 LLM 提供上下文，帮助模型判断文档背景和可信度；
三是改善用户体验，检索结果带元信息方便用户快速筛选；
四是可以从多个维度对知识库中的文档进行组织和分析，而不仅仅是基于内容的语义相似性。


# 16、基于 Spring AI 的 KeywordMetadataEnricher 实现的关键词元信息提取器具体是如何工作的？有哪些优势？
KeywordMetadataEnricher 是 Spring AI 中一个用于自动为文档提取关键词并添加到元数据的组件。它的原理是：当它处理一个文档时，会调用一个预先配置的 AI 大模型，比如我们项目中的 dashscopeChatModel，并向模型发出指令，要求从该文档的文本内容中提取指定数量的最相关的关键词。大模型分析文本后返回关键词列表，KeywordMetadataEnricher 随即将这些关键词存入文档的元数据中，通常会使用类似 `{"keywords": ["关键词1", "关键词2"]}` 的结构。

使用它的优点：

- 更高的效率：自动完成关键词提取，对于大量文档处理能显著节省时间和人力。
- 更强的语义相关性：借助大模型的理解能力，它能提取出语义上真正核心的关键词。
- 更好的检索效果：生成的关键词元数据可以用于后续 RAG 流程中的精确过滤，提高检索召回文档的质量和相关性。



# 17、什么是多查询扩展？它有什么作用？如何基于Spring AI实现多查询扩展？
多查询扩展是 RAG 预检索阶段的优化手段。
当用户查询比较模糊，或者知识库⾥的内容表述方式多样时，它通过 AI 把原始查询扩展成多个语义相近但表述不同的变体，从不同角度捕捉用户意图，提高召回率和稳定性。
Spring AI 提供了 MultiQueryExpander，实现时通过 builder 配置 ChatClient 和期望查询数量（如 numberOfQueries(3)），调用 expand() 传入原始 Query，返回包含原始查询及多个扩展查询的列表。之后遍历这个列表分别检索文档，合并所有结果作为上下文喂给大模型，从而扩大搜索空间、提升找到相关信息的概率。


# 18. 什么是查询重写？它有什么作用？如何基于Spring AI实现查询重写？

查询重写是 RAG 预检索阶段的优化方式。
当用户查询模糊、口语化、不完整或者与知识库的语言风格不一致时，通过 AI 将原始查询进行优化改写，生成更规范更专业的新查询，提高后续检索的相关性以及准确性。 
SpringAI 通过 QueryTransform 接口及其实现类来提供支持 
RewriteQueryTransformer 把简单的查询改写的更加具体专业，CompressionTransformer 则用于多轮对话场景，将历史对话与当前问题压缩为包含上下文单独查询。
使用时配置 chatClient 或者 chatmodel，调用 transform 方法传入原始查询即可得到重写结果


# 19. 在 AI 超级智能体项目中，你为什么要使用动态 RAG Advisor 工厂？

在本项目中，我使用动态RAG Advisor工厂（LoveAppRagCustomAdvisorFactory）主要是为了在运行时根据特定条件（比如用户的状态）动态地创建和配置RAG流程中的Advisor，将条件作为文档检索器的过滤条件，实现更精确的文档查询。

在项目中我使用动态RAG Advisor工厂替代了预定义Bean的方法。
如果为“单身”“恋爱中”“已婚”每种状态都单独创建一个Advisor Bean，配置会变得极其繁琐并且缺乏弹性。 工厂模式把创建逻辑集于一身，运行时根据用户传入的特定条件动态创建FilterExpression，并用它初始化VectorStoreDocumentRetrever，把条件作为文档检索的过滤条件。 这样在不同情况下都能从知识库中精准筛选最想挂的文档子集，既简化了配置，又显著提高了AI的回答的针对性以及准确性。




# 20. 什么是上下文查询增强？它有什么作用？如何基于 Spring AI 实现上下文查询增强来处理无关问题？

上下文查询增强是 RAG 流程中的一个核心环节，指的是把用户的原始查询与从知识库中检索到的相关文档进行结合，形成一个信息更丰富的增强提示，然后将这个增强提示提供给 AI，让模型能基于这些特定知识生成回答。主要作用是为大模型提供必要的、实时的陪随知识，这样 AI 的回答就不仅仅依赖于其预训练的通用知识，提高答案的准确性、相关性和时效性。

Spring AI 的 RetrievalAugmentationAdvisor 内部使用 ContextualQueryAugmenter 来实现上下文查询增强。

默认情况下，RetrievalAugmentationAdvisor（查询增强顾问）不允许检索的上下文为空。当没有找到相关文档时，它会指示模型不要回答用户查询。 但在某些场景下，我们可能希望即使在没有相关文档的情况下也能为用户提供回答，比如即使没有特定知识库支持也能回答的通用问题。可以通过配置 ContextualQueryAugmenter 上下文查询增强器来实现。



# 21. 什么是Spring AI提出的模块化 RAG 架构？预检索、检索和后检索阶段各自负责什么？

Spring AI RAG架构将整个检索增强生成过程分解为预检索、检索、检索后三个阶段

Pre-Retrieval 通过各种Transformer优化和转化用户的原始查询，比如 QueryTransformer、RewriteQueryTransformer、TranslationTransformer、CompressionQueryTransformer、MultiQueryExpander

Retrieval 通过 DocumentRetrieval 将优化后的查询从知识库中搜索并召回最相关的文档片段，如果涉及到多源检索，还会用到 DocumentJoiner 合并结果

Post-Retrieval 通过 DocumentPostProcessor 处理和优化检索到的文档筛选出最合适的上下文提供给大模型，可以解决上下文丢失问题、上下文长度限制，并减少冗余内容



# 22. 什么是工具调用 Tool Calling？如何利用 Spring AI 实现工具调用？

工具调用（Function Calling）是 AI 大模型通过请求外部工具完成自身能力范围外任务的机制（如查天气、调 API 等），实际由应用程序执行工具，结果返回模型后生成最终答案。

Spring AI 简化实现步骤： 
定义工具：用 @Tool 注解标记 Java 方法，@ToolParam 说明参数（是否必需、描述等），返回值需可序列化。 
注册工具：支持按需传入（tools() 方法）、全局默认注册（defaultTools()）或集中配置类统一注册（ToolCallbacks.from()）。 
自动调用流程：配置工具的 ChatClient 对话时，模型若需调用工具，Spring AI 会自动解析请求、匹配执行对应方法、返回结果给模型，最终由模型生成回复，全程无需开发者干预。



# 23. 在 AI 超级智能体项目中，你实现了哪些工具调用功能？

在本项目中，我实现了一系列实用的工具调用功能，增强 AI 处理复杂任务的能力。包括：

- 文件操作工具（FileOperationTool）：提供读取文件内容和将内容写入文件的能力。为确保安全，所有文件操作都限定在项目根目录下的 `/tmp/file` 隔离目录中。
- 联网搜索工具（WebSearchTool）：允许 AI 根据关键词从搜索引擎（如百度，通过 SearchAPI 实现）搜索网页列表。我们会提取搜索结果中的标题、链接和摘要等关键信息。
- 网页抓取工具（WebScrapingTool）：能够根据提供的 URL 抓取并解析网页的 HTML 内容，使用了 Jsoup 库。
- 终端操作工具（TerminalOperationTool）：赋予 AI 在服务器终端执行命令的能力，通过 Java 的 Process API 实现，还考虑了 Windows 和非 Windows 系统的兼容性。
- 资源下载工具（ResourceDownloadTool）：可以根据给定的 URL 将网络资源（如图片、音视频文件）下载到本地的指定目录，使用了 Hutool 的 HttpUtil.downloadFile 方法。
- PDF 生成工具（PDFGenerationTool）：能够根据指定的文件名和文本内容生成 PDF 文档，并保存到本地，这个功能中我使用了 iText 库，并考虑了中文字体的支持。

我把这些工具都设计为独立 Java 类，并用 Spring AI 的 @Tool 和 @ToolParam 注解进行标记，并且集中注册到工具注册器中，像插件一样，方便后续的维护。



# 24. 在 AI 超级智能体项目中，你开发的联网搜索工具是如何实现的？

在本项目中，我开发联网搜索工具（WebSearchTool）的目的是让 AI 能够根据用户提供的关键词从互联网上搜索相关信息。具体实现步骤如下：

1. 为了方便，我选用了第三方网页搜索 API 服务 SearchAPI，这类服务通常按量计费，支持从多个搜索引擎获取结果。
2. 使用 SearchAPI 需要注册并获取 API Key。这个 Key 会配置在项目的 application.yml 文件中，并通过 @Value 注解注入到工具类中。
3. WebSearchTool 类包含一个使用 @Tool 注解标记的 searchWeb 方法，接收一个搜索查询关键词作为参数。内部逻辑是构造对 SearchAPI 接口的 HTTP GET 请求，我使用 Hutool 的 HttpUtil.get 方法来发送请求。在收到 API 的 JSON 响应后，解析数据并提取出核心的搜索结果。最后，将这些提取并处理过的搜索结果拼接成一个字符串返回。

通过这种方式，当 AI 需要联网搜索时，它会自动调用 searchWeb 工具，提供搜索词，然后获取到一个包含相关网页信息的字符串，再利用这些信息来回答用户或执行后续任务。



# 25. 在 AI 超级智能体项目中，你开发的 PDF 生成工具是如何实现的？

在本项目中，我实现 PDF 生成工具（PDFGenerationTool）的目的是根据 AI 提供的文件名和文本内容，创建一个 PDF 文档并保存到服务器本地。具体实现步骤如下：

1. 选择库：我选用了流行的 Java PDF 处理库 iText 来实现 PDF 的生成。
2. 添加依赖：在项目的 pom.xml 文件中添加 iText 相关的依赖，如 itext-core 和用于中文字体支持的 font-asian。
3. PDFGenerationTool 类包含一个使用 @Tool 注解标记的 generatePDF 方法。此方法接收两个参数：fileName（希望保存的 PDF 文件名）和 content（要写入 PDF 的文本内容）。

方法的具体内容包含以下部分：

- 文件路径与目录创建：PDF 文件会保存在一个统一的隔离目录。在写入前，会使用Hutool的 FileUtil.mkdir 保证该目录存在。
- PDF 文档创建：使用 PdfWriter 指定输出文件的路径，创建一个 PdfDocument 对象，关联 PdfWriter。然后创建一个 Document 对象，关联 PdfDocument，这是我们向 PDF 中添加内容的主要入口。
- 中文字体处理：为了正确显示中文内容，需要配置中文字体。可以直接使用 iText 内置的中文字体。如果是生产级应用，可以下载并配置所需的字体文件。设置好的字体通过 document.setFont(font) 应用到文档。
- 内容添加：将传入的 content 文本包装在一个 Paragraph（段落）对象中，然后通过 document.add(paragraph) 方法将其添加到 PDF 文档中。
- 资源关闭：使用 try-with-resources 语句保证 PdfWriter、PdfDocument 和 Document 对象在使用完毕后能被正确关闭。
- 返回结果：方法成功执行后，返回一个表示 PDF 已成功生成并保存到指定路径的字符串消息。如果发生异常，则返回对应的异常信息。

通过这个工具，AI 可以将整理好的信息（如约会计划、分析报告）输出为 PDF 格式，方便用户查看和分享。

精简回答：
我是用了iText库来实现PdfGenerationTool，并且用Tool标注标记PdfGenerate方法，接收fileName和content两个参数。
首先先是使用了Hutool里的FileUtil.mkdir来确保隔离目录的存在，然后使用pdfWriter和pdfDocument创建文档对象，配置iText内置中文字体解决中文显示问题，将content转换成Document里面的paragraphs，全程使用try-with-resources来进行资源管理 成功返回文件路径，异常返回错误信息。
这样AI能把约会计划、分析报告等内容直接输出为PDF供用户下载



# 26. 在 AI 超级智能体项目中，你是如何管理多种工具的？如何提高工具管理的可维护性？

在本项目中，我开发了多种工具来扩展 AI 的能力。为了有效管理这些工具并提高系统的可维护性，我采用了集中注册的方式。 具体做法是创建了一个名为 ToolRegistration 的配置类。在这个类中，我使用 Spring 的 @Configuration 注解将其标记为一个配置类，并使用 @Bean 注解定义了一个名为 allTools() 的方法。这个方法负责实例化项目中的所有工具类，例如 FileOperationTool、WebSearchTool、WebScrapingTool、ResourceDownloadTool、TerminalOperationTool 和 PDFGenerationTool。然后，通过调用 ToolCallbacks.from() 方法，将这些工具实例统一转换并封装成一个 ToolCallback[] 数组返回。ToolCallbacks.from 可以看作是一种适配器，它将不同工具类适配成 Spring AI 框架能够统一处理的 ToolCallback 格式。

这种集中注册的方式好处很多：

1. 统一管理：所有工具的创建和配置都集中在一个地方，使得查看、添加、修改或移除工具变得非常方便。
2. 清晰的依赖注入：如果某些工具需要配置（如API密钥），可以在这个配置类中统一处理依赖注入（比如使用 @Value）。
3. 简化使用：其他需要使用这些工具的组件（如 LoveApp）可以直接注入这个 ToolCallback[] 类型的 Bean，而无需关心每个具体工具的实例化细节。
4. 易于扩展：当需要引入新的工具时，只需要在 ToolRegistration 类中实例化新工具并将其添加到 ToolCallbacks.from() 的参数列表中即可。

这种设计其实暗含了多种设计模式的应用，比如工厂模式、依赖注入模式、注册模式以及适配器模式（ToolCallbacks.from），有助于提升代码的组织性和可维护性。



# 27. 什么是 Spring AI 的工具上下文传递机制？它有什么作用？

允许在执行工具方法时，向工具传递一些不想暴露给AI大模型，只在应用程序内部使用的额外上下文信息，包括用户认证信息、会话ID、环境配置参数等，作用就是简单、安全、可靠

Spring AI中通过 ToolContext 实现，通过 .toolContext() 传入一个上下文信息的Map，获取信息时，通过 toolContext.getContext() 获取Map，再从这个Map里根据key调用get获取信息



# 28. 什么是 MCP 模型上下文协议？如何利用 Spring AI 实现 MCP 客户端和服务端？

mcp模型上下文协议是一种标准，他标准化了ai大模型和外部工具的交互标准，他不是一种服务，定义了一种规范，在这个规范下开发的工具我们都可以直接接入。 
mcp服务的核心是客户端-服务端的架构方式，一台客户端主机可以连接多个服务端; 
mcp的客户端是调用服务的人，有多种传输方式：本地stdio和远程sse； 
mcp服务端是提供工具和各种资源功能的 

客户端实现:
1. 引入依赖，配置连接
2. 使用服务：spring AI会自动注入一个ToolCallBackProvider Bean，通过这个provider可以获取到已经连接MCP服务提供的工具，然后绑定给chatclient，就可以像调用普通工具一样使用mcp服务提供的功能了

服务端实现: 
1.引入依赖，配置mcp服务端的基本信息和传输方式（一般为本地stdio和远程sse） 
2.开发工具，在spring的@Service 类中，使用tool注解和 toolparam注解标记java方法，将其定义为mcp服务对外提供的工具 
3.注册工具，在springboot主应用中，通过定义一个ToolCallBackProvider类型的Bean。



# 29. 在 AI 超级智能体项目中，你是怎么集成地图 MCP 服务的？

在 AI 超级智能体项目中，我集成了地图 MCP 服务（以高德地图为例），让 AI 具备了根据位置信息推荐约会地点的能力。

1. 首先需要确保本地环境可以运行 MCP 服务，通常要安装 Node.js 和 npx，因为很多 MCP 服务是用 npx 命令启动的。同时，还要在高德开放平台申请 API Key。
2. 在主后端项目的 resources 目录下，我创建了 mcp-servers.json 文件。在该文件中为高德地图 MCP 服务添加了配置条目，指明了启动命令和运行所需的 API Key。
3. 在客户端 application.yml 文件中，MCP 客户端的 stdio 配置指向了上一步的 mcp-servers.json 文件。
4. 在 LoveApp 类中，我定义了 doChatWithMcp 方法。通过 Spring 框架自动注入的 ToolCallbackProvider，可以获得地图 MCP 服务所提供的所有工具。然后将这个 toolCallbackProvider 传递给 ChatClient 的 .tools() 方法。这样，当用户提出与地理位置相关的请求时，AI 就能够分析并选用地图 MCP 服务中的工具来完成任务。

通过这种方式，AI 应用就能够利用外部地图服务的能力。具体的 API 调用逻辑被封装在 MCP 服务内部，AI 应用本身则通过 MCP 标准接口与之进行交互。

## 精简回答：
我的智能体提供了一个地图的MCP服务，可以根据位置信息提供地点 
1.引入mcp相关依赖 
2.在配置文件中进行相关配置，包括key等信息 
3.在代码中自动注入了一个ToolCallbackProvider Bean 
4.使用ChatClient进行工具绑定，然后就可以按照工具的方式进行调用 
这样AI就能够利用外部地图服务能力



# 30. 在 AI 超级智能体项目中，你是怎么实现图片搜索 MCP 服务的？

图片搜索 MCP 服务让 AI 能够根据关键词从网络上搜索图片，具体实现步骤如下：

1. 创建独立的 MCP 服务端模块：这是一个独立的 Spring Boot 项目，专门负责提供图片搜索服务。
2. 服务端依赖：项目中引入了 `spring-ai-mcp-server-webmvc-spring-boot-starter`，通过 SSE 方式提供服务，同时也兼容 stdio 模式。
3. 多模式配置文件：服务端准备了 `application-stdio.yml` 和 `application-sse.yml` 两套配置，通过主 `application.yml` 中的 `spring.profiles.active` 来切换，以支持不同的启动和传输模式。
4. 工具逻辑开发（ImageSearchTool.java）：创建了一个Spring `@Service` 类 ImageSearchTool，其中包含一个用 `@Tool` 注解标记的 searchImage 方法。这个方法接收搜索关键词作为参数，内部逻辑通过 HTTP 请求调用 Pexels 图片 API 进行图片搜索，然后解析返回的 JSON 数据，提取图片 URL 列表并将其作为字符串返回。
5. 工具注册：在图片搜索 MCP 服务的主应用类中，通过 `@Bean` 定义了一个 ToolCallbackProvider，将 ImageSearchTool 实例注册进去，这样 searchImage 方法就作为MCP服务对外暴露的工具了。
6. 打包：这个 MCP 服务端模块被打包成一个可执行的 jar 包文件。
7. 在主项目（作为MCP客户端）中集成并调用该服务：
8. 配置连接：分别配置 Stdio 模式 和 SSE 模式。

Stdio模式：在主项目的 mcp-servers.json 文件中添加配置，使用 java -jar 命令指向并运行上一步打包好的图片搜索 MCP 服务 JAR 包。通过传递系统属性（如 -Dspring.ai.mcp.server.stdio=true ）来确保MCP服务端以 stdio 模式启动。 SSE 模式：首先需要独立启动图片搜索 MCP 服务 JAR。然后在主项目的 application.yml 的 MCP 客户端部分配置SSE连接，其 URL 指向正在运行的图片搜索 MCP 服务的地址。

把图片搜索功能封装成了一个独立的、可复用的 MCP 服务之后，主 AI 应用可以通过标准化的 MCP 接口来消费这个服务。调用方法如下： 与集成地图 MCP 服务的方式相似，主项目中的 ToolCallbackProvider 会自动发现并加载图片搜索 MCP 服务提供的 searchImage 工具。之后，在 LoveApp 等处的 ChatClient 调用中，AI 就可以按需使用这个图片搜索工具了。

## 精简回答：
我开发了一个独立的图片搜索 MCP 服务端模块。先创建 Spring Boot 项目，引入 spring-ai-mcp-server-webmvc-spring-boot-starter，支持 SSE 并兼容 stdio。准备 application-stdio.yml 和 application-sse.yml 两套配置，通过 spring.profiles.active 切换。开发 ImageSearchTool 服务类，用 @Tool 标记 searchImage 方法，接收关键词参数，内部通过 HTTP 调用 Pexels 图片 API，解析 JSON 提取图片 URL 列表返回。在主应用类中通过 @Bean 定义 ToolCallbackProvider 注册该工具。打包成可执行 JAR 后，主项目通过两种模式集成：stdio 模式在 mcp-servers.json 中用 java -jar 指向 JAR 包并传递系统属性启动；SSE 模式先独立启动服务，再在 application.yml 中配置 SSE 连接地址。主项目的 ToolCallbackProvider 自动发现并加载 searchImage 工具，AI 就能按需调用图片搜索能力。



# 31. 如何利用 Serverless 平台部署 MCP 服务？

使用serverless平台部署MCP服务，可以不用关注服务器，部署效率高，而且按量计算成本可控，适合功能单一或者调用不是特别频繁的MCP服务 

1.服务准备与打包 保证MCP服务可以通过命令行运行，自己开发的Java MCP服务，则需要将其打包成可以执行的JAR文件，或者进一步封装成Docker容器镜像 

2.选择serverless平台 可以选择阿里云或者腾讯云serverless平台或者微信云托管平台 

3.在serverless平台创建新的服务或者函数 

4.根据不同的平台指引配置服务运行命令和运行环境 

5.如果MCP服务需要API等配置信息，可以在serverless中将其作为环境变量注入实例 

6.部署成功后，serverless平台会提供一个可以提供MCP服务的公网Url 

7.在AI的MCP客户端中，将MCP服务URL换成serverless的公网URL



# 32. 什么是 ReAct？如何基于 ReAct 模式构建具备自主规划能力的 AI 智能体？

ReAct 模式是指 Reasoning（思考）+ Acting（行动）模式。
AI 首先对问题进行推理（Reason），将原始问题拆分为多步骤任务，明确当前要执行的步骤。然后，它会调用外部工具执行行动（Act），比如调用搜索引擎或访问网页。最后，它会观察（Observe）工具返回的结果，并将这些结果反馈给智能体，用于下一步的决策。

在本项目中，我实现的拥有自主规划能力的超级智能体就是基于 ReAct 模式，通过 ReActAgent 定义先 think 思考再 act 行动的流程，然后通过 ToolCallAgent 具体实现这两个方法。在 think() 方法中决定使用哪个工具（推理），在 act() 方法中执行工具（行动），并将执行结果作为下一步思考的输入（观察）。



# 33. 什么是 OpenManus？它的实现原理是什么？

OpenManus 是一个开源的自主规划智能体项目。它的核心亮点在于其 “自主执行” 能力，能够自主规划任务，并且在本地工作目录(或可选的 Docker 沙箱) 中调用各种工具 (如编写代码、爬取数据) 来完成用户指定的复杂任务。它的实现原理主要基于以下几点：

1. 分层代理架构：OpenManus 采用了分层的代理架构，不同层次的代理负责不同的功能，方便系统的扩展和维护。主要代理层次包括 BaseAgent（基础代理，管理状态和执行循环）、ReActAgent（实现 ReAct 模式）、ToolCallAgent（扩展了工具调用能力）以及具体的智能体实例（如 Manus）。
2. ReAct 模式：OpenManus 的工作流程遵循 “思考-行动-观察” 的循环，ToolCallAgent 的 think 方法负责与大模型交互、选择工具，act 方法负责执行工具，并将结果反馈给大模型进行下一步决策。
3. 工具系统：OpenManus 拥有一个灵活的工具系统。所有工具都继承自 BaseTool 抽象基类，提供统一的接口和规范化的参数描述，方便大模型理解和调用。ToolCollection 类可以管理多个工具实例，实现了工具系统的可插拔性。
4. 核心组件：包括记忆系统（Memory 类存储对话历史和中间状态）、大模型（LLM 类提供思考和决策能力）以及流程控制（AgentState 和执行循环管理状态转换和任务流程）。
5. 特殊工具设计：比如，Terminate 工具是让智能体自主决定何时结束任务，AskHuman 工具则是让智能体在遇到困难时向人类寻求帮助。
6. MCP 协议：最新版本的 OpenManus 已经支持，通过 MCPClients 类将 MCP 服务集成到其工具系统中，让远程工具能够像本地工具一样被调用。



# 34. 在 AI 超级智能体项目中，你是怎么实现分层智能体架构的？

在本项目中，我参考了 OpenManus 的思想，实现了一个简化的分层智能体架构，主要包含以下几个层次：

1. BaseAgent：这是智能体的基类，定义了智能体的基本属性，比如名称、系统提示词、最大执行步骤、当前步骤、状态、ChatClient以及一个 messageList 用于维护对话上下文。还包含了一个核心的 run 方法，负责整个多步骤执行流程的控制，以及一个抽象的 step 方法，具体的单步执行逻辑交由子类实现。这种设计也是模板方法设计模式的体现。
2. ReActAgent：这个类继承自 BaseAgent，进一步将 step 方法的实现分解为两个核心的抽象方法：think()（思考）和 act()（行动）。它实现了 ReAct 模式的核心逻辑：在每一步中先思考（think），然后根据思考结果决定是否行动（act）。
3. ToolCallAgent：继承自 ReActAgent，作用是实现工具调用的能力。在 think() 方法中，它会根据当前的对话上下文和可用的工具列表，调用大模型决定需要使用哪些工具以及相应的参数，也就是“推理”阶段。在 act() 方法中，实际执行大模型在 think 阶段选定的工具。这里我利用了 Spring AI 提供的 ToolCallingManager 来执行工具调用、获取工具的执行结果。这个过程是“行动”和部分“观察”阶段。工具的执行结果会更新到 messageList 中，作为下一轮 think 的输入。而且，我在 ToolCallAgent 中通过设置 DashScopeChatOptions 的 withProxyToolCalls(true) 禁止 Spring AI 自动托管完整的工具调用流程，方便自行控制和观察 ReAct 的每一步。
4. YuManus：这是我最终实现的、可以直接使用的 AI 超级智能体实例，它继承自 ToolCallAgent。在这个类中，我为智能体设置了具体的名称、系统提示词、下一步提示词、最大执行步数，并注入了所有可用的工具和 ChatModel。

基于这个分层架构，我可以很方便地扩展出各种各样不同领域的智能体，除了通用智能体 YuManus 之外，我只需修改 Prompt，就能定义出软件工程师智能体、数据分析师智能体等等。



# 35. 什么是 CoT 思维链？如何实现 CoT 思维链？

CoT（Chain of Thought）思维链就是让大模型别急着给答案，先把推理过程一步步写出来。这招对数学题、逻辑推理、多步骤问题特别有效，在足够大的模型上提升明显。

实现 CoT 主要有两种方式：

1. Few-shot CoT：给几个带推理过程的例子，让模型照着学
2. System Prompt 引导：在系统提示词里明确要求展示推理过程

**扩展知识** **CoT 的局限性**

1. token 消耗大增：推理过程要写出来，输出 token 量往往是直接回答的好几倍。按 token 计费的 API 成本直线上升
2. 小模型不一定适用：CoT 原论文发现，模型规模不够大时用 CoT 往往效果不好，中间步骤可能写得乱七八糟，反而干扰最终答案；不过专门用推理数据训练过的小模型不在此列
3. 并非所有任务都有效：事实检索类问题比如"美国首都是哪"，CoT 反而画蛇添足；只有需要多步推理的问题才有提升
4. 推理过程可能是"正确答案的反向构造"：有研究发现模型有时先"猜"到答案，再编造看起来合理的推理过程。这说明 CoT 的可解释性可能没想象中那么高


提问：如果模型在 CoT 的中间步骤就推错了，后面的步骤会全跟着错，怎么缓解这个问题？ 

回答：几个方向可以尝试。第一是 Self-Consistency，采样多条路径然后投票，单条路径错了只要多数对就行。第二是 Self-Verification，生成答案后让模型用答案反推验证，不对就重来。第三是 Step-by-Step Verification，每一步都让模型打分评估置信度，置信度低的步骤触发重新生成。OpenAI 公开发表过 PRM 相关研究论文，业界推测其在 GPT-4 等模型的训练中使用了类似技术，对每一步推理打分而不是只看最终答案。实际工程里最简单有效的还是 Self-Consistency，多花几倍成本但稳定性好很多。

提问：Tree of Thoughts 和普通 CoT 有什么区别？什么时候该用 ToT？ 

回答：普通 CoT 是一条路走到黑，生成完整推理链后给答案。Tree of Thoughts 是每一步都生成多个候选分支，形成一棵树，然后用搜索算法找最优路径。ToT 适合那种"中间步骤选错了就完蛋"的问题，比如24点游戏、创意写作大纲规划。代价是计算量指数级上升，4个分支点每个3个候选就是81条路径。实际用的时候通常加剪枝策略，只扩展评分高的分支。一般推理任务用 Self-Consistency 够了，ToT 属于杀鸡用牛刀。

提问：在实际项目里，怎么判断一个任务适不适合用 CoT？ 

回答：看两个指标。第一个是任务是否需要多步推理，如果问题本身一步就能答上来比如"Python 列表怎么排序"，CoT 就是浪费 token。第二个是直接问答的错误率，先不用 CoT 测一批样本，如果准确率已经很高，CoT 提升空间有限；如果准确率偏低、错误主要出在推理环节，CoT 通常更有机会带来明显提升，最好拿同一批样本对比测一下。还有个经验法则是看问题里有没有数字运算或者条件分支，有的话 CoT 收益通常比较明显。



# 36. 在 AI 超级智能体项目中，你如何解决 Agent Loop 可能出现的死循环问题？

在本项目中，我主要通过循环检测和处理机制来解决。具体方法是在智能体的执行逻辑中：

1. 检测重复响应：记录智能体最近的几次交互或产生的消息。
2. 设置重复阈值：定义一个重复次数的上限，比如连续两次或三次出现相同的响应内容，就可能判断为陷入了循环。
3. 主动干预：一旦检测到这种卡顿或循环状态，系统会向智能体的下一步提示词中注入特定的指令，比如：“观察到重复响应。考虑新策略，避免重复已尝试过的无效路径”。这样做的目的是引导 AI 打破当前的执行逻辑，尝试新的解决方案，跳出死循环。当然，也可以在遇到死循环时强制中断当前任务的执行。



# 37. 在 AI 超级智能体项目中，你如何合理地让任务退出？

- 引入了一个终止工具 TerminateTool 实现任务合理退出，让AI智能体自己判断何时结束任务，不只是达到预设最大步骤数、出现错误、陷入循环而强制退出

1. 定义一个终止工具 TerminateTool，描述告诉AI大模型在完成任务或者不能继续时候调用
2. 在智能体 think() 阶段，会根据上下文评估是否调用工具及调用什么工具，如果任务完成或者不能继续，模型会自己选择调用终止工具 TerminateTool
3. 在 act() 阶段，如果判断调用了终止工具 TerminateTool，智能体内部状态 AgentState 更新为 FINISHED - 已完成，之后基类 BaseAgent 里 run() 方法的循环，会因为状态变为FINISHED而结束循环，任务退出

- 这让AI大模型可以自主智能的结束任务，避免资源浪费



# 38. 什么是 SSE？为什么 AI 应用接口选择 SSE 而不是 WebSocket？


SSE 服务器发送事件（Server-Sent Events）是一种用于从服务器到客户端的**单向**数据传输技术，基于 HTTP 协议实现。连接一旦建立，服务器就可以持续地将新的信息流式传输给客户端，不需要客户端重复发起请求，非常适合需要服务器主动更新数据的场景，比如我们 AI 应用中逐步显示大模型生成的回复，实现类似打字机的效果。

不选择 WebSocket 的原因：

1. 实现成本：SSE 基于标准的 HTTP 协议，实现相对简单，前端使用 JavaScript 的 EventSource API 即可轻松接收。WebSocket 则是一个独立的、更复杂的双向通信协议，需要专门的连接管理和握手过程。
2. 通信模式：AI 应用的流式响应通常是服务器向客户端的单向数据推送，跟 SSE 的单向通信模型完美契合。WebSocket 提供的是全双工双向通信，对于 AI 流式输出这类场景，双向能力并不必要，反而增加了复杂性。
3. 内置机制：SSE 规范包含自动重连和事件 ID（lastEventId）机制。如果网络连接意外中断，浏览器可以自动尝试重连，还可以通过上次接收到的事件 ID 告诉服务器从什么地方继续，对于保证数据流的连续性很有用。这些在 WebSocket 需要开发者自行实现。
4. 资源消耗：一般来说，SSE 比 WebSocket 更轻量，WebSocket 需要建立和维护一个持久的 TCP 连接。

WebSocket 在需要真正实时双向交互（比如在线聊天室、协同编辑工具）的场景下是更优的选择，但对于 AI 应用的场景，SSE 更加简单、高效，比 WebSocket 更合适。

## 一句话：
SSE 是基于 HTTP 的单向流式传输，适合 AI 流式输出，因实现简单、轻量且自带重连机制，比 WebSocket 更合适。



# 39. 什么是 SseEmitter？如何使用 SseEmitter 实现 AI 流式响应？

- SseEmitter 是 SpringMVC 提供的一个类，用于在服务端实现SSE，让后端应用在一个长时间HTTP连接上，异步、持续的给客户端发送事件流数据，用来把AI生成的内容实时推送给前端，实现打字机效果

- 实现：

1. 在Controller里，处理SSE请求的方法返回 SseEmitter 对象
2. AI调用耗时，不能阻塞处理HTTP请求的线程，一般需要异步调用AI服务
3. 在异步任务中，每当AI大模型生成一部分响应，就通过 sseEmitter.send(chunk); 把这部分数据块发送给客户端，实现流式输出



# 40. 如何保证 AI 应用的性能和稳定性？

为了保证 AI 应用的性能和稳定性，需要综合考虑很多方面，从应用设计、外部依赖管理到部署策略都需要考虑。一般来说有以下措施：

1. 异步处理：对于耗时的 AI 操作，要采用异步处理，避免阻塞服务器主工作线程，提高并发处理能力和系统响应速度。还可以利用 SSE (Server-Sent Events) 和 SseEmitter 实现流式输出，提高用户体验。
2. 合理的模型选择：选择跟场景、需求相匹配的 AI 模型。不是所有场景都需要最大、最先进的模型；有时候针对特定任务优化的轻量级模型在成本和延迟上更有优势。比如计算向量 Embedding 时，就不必选择深度推理能力强的模型。
3. RAG 系统优化：选择高质量的原始文档和合理的切片策略。以及选择合适的向量数据库，比如使用 PGVector 方案，可以对索引和查询参数调优。
4. 外部依赖管理：对工具调用、MCP 服务及其他外部 API 的调用，实现错误处理和重试机制（比如 Guava Retrying 库）。并且针对所有的外部调用设置合理的超时时间。
5. 对于流量不确定或需要快速迭代的服务，可以考虑 Serverless 部署，按需分配资源、自动伸缩。
6. API 设计：避免在每个数据块中包含过多冗余信息，只传输核心内容，减少网络负载。
7. 可观测性与监控：集成更全面的监控方案，比如使用 Prometheus + Grafana 追踪关键性能指标、延迟、错误率、资源消耗等。



# 41. 如何将AI超级智能体项目的后端部署上线？你选择Serverless部署的原因是什么？

将 AI 超级智能体项目的后端部署上线需要经历下面这些步骤：

1. 准备生产环境配置：创建适用于生产环境的配置文件（如 application-prod.yml），添加数据库连接信息、API 密钥等，然后调整本地开发特有的配置。
2. 构建Docker镜像：通过 Dockerfile 把 Spring Boot后端项目打包成一个标准的、可移植的 Docker 容器镜像。Dockerfile 中会定义构建镜像的步骤：选择基础镜像、复制项目源代码和构建脚本、执行构建命令、暴露应用程序端口、指定容器启动时执行的命令。
3. Serverless 平台部署（以微信云托管为例）：

- 登录选定的 Serverless 平台，创建一个新的服务实例。
- 上传打包好的代码或直接关联代码仓库。
- 平台会根据 Dockerfile 自动构建 Docker 镜像，并将该镜像部署为容器实例。
- 配置服务运行参数，端口映射、环境变量、实例数量和规格等。
- 部署完成后，平台会提供一个公网可访问的 URL，前端应用即可通过这个 URL 跟后端服务通信。

选择 Serverless 部署主要是由于以下原因：

1. 简化运维：Serverless 最大的好处是开发者不需要管理底层服务器硬件和操作系统，开发者可以将精力聚焦在应用逻辑的实现上。
2. 弹性伸缩：Serverless 平台能够根据应用的实际负载自动扩展或缩减计算资源。
3. 按需付费：用户只需为实际消耗的计算资源付费。对初创项目、小型应用来说，这种按量计费模式成本更低。



# 42. 你是如何实现 AI 超级智能体项目前端的？经历了哪些过程？

本项目中，前端的实现是借助 AI 开发工具 Cursor 自动生成的，通过提供详细的需求给 AI 来完成大部分工作。

大致流程如下：

1. 准备一个需求明确的 Prompt：首先梳理了前端的需求，一个主页 + 两个聊天页面。这两个聊天页面都需要支持 SSE 流式调用后端的接口，实时显示对话内容，技术选型为 Vue3 和 Axios。把这些信息和后端的接口代码整理成一段详细的 Prompt。
2. 使用 AI 工具生成代码：把上一步准备好的 Prompt 输入到 Cursor，选择了 Agent 模式并开启深度思考。随后 Cursor 会自动完成项目创建、依赖安装和大部分代码的生成工作。
3. 调试：AI 生成的代码难免会有一些小问题。通过查看浏览器控制台的报错信息，将这些问题反馈给 AI，让 AI 来协助修复。
4. 优化：在基本功能调通后，我用 AI 进一步对页面样式和细节进行了优化，比如调整布局、美化界面、实现响应式设计等。

前端的实现过程充分利用了 AI 的代码生成能力，我主要是一个需求提出者和调试优化者，很大程度地提高了开发效率。



# 43. 前端如何调用 SSE 流式响应的接口？
前端调用 SSE (Server-Sent Events) 流式响应接口，一般要用浏览器内置的 EventSource API。这是一个标准化的 Web API，专门用于处理来自服务器的事件流。

大致流程如下：

1. 创建 EventSource 实例：需要传入 SSE 接口的 URL 来创建一个 EventSource 对象。
2. 监听 message 事件：当服务器发送数据时，EventSource 实例会触发 message 事件。通过 onmessage 属性或 addEventListener('message', ...) 方法注册一个回调函数，处理接收到的数据。
3. 错误处理：通过 onerror 属性或 addEventListener('error', ...) 监听连接错误。如果发生错误，进行相应的处理，比如提示用户、尝试重连。
4. 关闭连接：当不再需要接收事件时，调用 eventSource.close() 方法来关闭 SSE 连接，释放资源。

实际开发中，我借助 Cursor 这一主流的 AI 开发工具快速生成了 SSE 流式接口的调用代码，大幅提高了开发效率。

# 44、AI 超级智能体项目前端如何管理不同的聊天室和会话状态？如何实现会话隔离？
在本项目中，主要是通过会话 ID (chatId) 实现不同会话的管理和会话隔离的，具体措施如下：

1. 指定会话 ID：在 AI 恋爱大师应用里，进入页面后自动生成一个聊天室 id，用于区分不同的会话，每个新的聊天会话都会有一个唯一的标识符。
2. 接口参数传递：前端在调用后端 SSE 接口时，会将这个 chatId 作为参数传递给后端。
3. 后端依据 ID 管理上下文：后端服务接收到请求后，会使用这个 chatId 来查找或创建对应的会话记忆。比如我在使用 MessageChatMemoryAdvisor 处理多轮对话时，会根据 CHAT_MEMORY_CONVERSATION_ID_KEY 存取特定会话的历史消息。



# 45、前端项目是如何处理不同环境的 API 请求地址的？
在这个项目里，我处理不同环境的 API 请求地址是通过环境变量来实现的。

在前端代码中根据 `process.env.NODE_ENV` 这个环境变量的值动态设置 API 的基础 URL：

- 开发环境 (Development)：`process.env.NODE_ENV` 的值为 `development` 时，API 基础 URL 会被设置为指向本地后端服务的地址。
- 生产环境 (Production)：当 `process.env.NODE_ENV` 的值为 `production` 时，API 基础 URL 会被设置为一个相对路径，比如 `/api`。这种设置适用于前后端部署在同一域名下的情况，通过 Nginx 反向代理将 `/api` 前缀的请求转发到后端的实际服务地址。

```
// 根据环境变量设置 API 基础 URL
const API_BASE_URL = process.env.NODE_ENV === 'production'
  ? '/api' // 生产环境使用相对路径
  : 'http://localhost:8123/api'; // 开发环境指向本地后端服务
```

这样前端无需硬编码 API 地址，能够在不同部署环境中自动适配，提高配置的灵活性和项目的可移植性。


# 46、如何将 AI 超级智能体项目的前端部署上线？有哪些可行的部署方式？

- 前端部署就是把项目构建后的静态资源托管到服务器上，用户可以通过浏览器访问，部署方式：

1. 执行 `npm run build` 将项目打包成静态资源，上传到一台配置了Web服务的服务器上
2. Nginx + 服务器部署：在第1种方式的基础上，增加Nginx，实现反向代理、负载均衡、HTTPS配置
3. Serverless平台部署：使用前端项目专用的Serverless平台部署
4. Serverless平台 + 容器部署：写 Dockerfile 文件，里面包含前端项目打包运行的命令，将项目代码及 Dockerfile 文件打成zip压缩包上传到Serverless平台，Serverless平台会根据 Dockerfile 文件里的命令打包镜像并部署容器


47、什么是大模型 Agent？它与传统的 AI 系统有什么不同？



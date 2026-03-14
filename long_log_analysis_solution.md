# 128K 上下文限制下的长日志分析解决方案

## 问题分析

### 128K 上下文意味着什么？
- **英文**: ~100,000 个 token
- **中文**: ~40,000-60,000 个汉字
- **日志条目**: 假设每条日志 200 字符，可处理 ~300 条日志

### 实际场景挑战
| 场景 | 日志量 | 128K 能否处理？ |
|-----|--------|---------------|
| 单设备 1 小时日志 | ~1,000 条 | ❌ 不能 |
| 故障排查（多设备关联） | ~10,000 条 | ❌ 不能 |
| 安全审计（1天日志） | ~100,000 条 | ❌ 不能 |
| 根因分析（跨时段） | 海量日志 | ❌ 不能 |

---

## 解决方案：分层预处理 + 智能摘要

### 架构图

```
┌─────────────────────────────────────────────────────────────────┐
│                    原始日志层 (Raw Logs)                         │
│  交换机 │ 防火墙 │ 服务器 │ 应用 │ 全量日志 (TB级)                │
└─────────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────────┐
│                    采集与预处理层                                │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐              │
│  │ 日志结构化  │  │ 特征提取    │  │ 模式识别    │              │
│  │ (Logstash)  │  │ (Regex/ML)  │  │ (聚类算法)  │              │
│  └─────────────┘  └─────────────┘  └─────────────┘              │
└─────────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────────┐
│                    分层摘要层 (Hierarchical Summary)             │
│                                                                  │
│  L1 实时摘要 ──→ 滑动窗口摘要 (最近5分钟)                        │
│       ↓                                                          │
│  L2 小时摘要 ──→ 每小时关键事件聚合                              │
│       ↓                                                          │
│  L3 日摘要   ──→ 每日异常模式统计                                │
│       ↓                                                          │
│  L4 周/月摘要 ─→ 趋势分析与基线                                  │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────────┐
│                    向量化与索引层                                │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐              │
│  │ 摘要向量化  │  │ 关键日志向量化│  │ 元数据索引  │              │
│  │ (Embedding) │  │ (Embedding) │  │ (ES/Milvus) │              │
│  └─────────────┘  └─────────────┘  └─────────────┘              │
└─────────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────────┐
│                    智能检索层 (Smart Retrieval)                  │
│                                                                  │
│  用户提问 ──→ 意图识别 ──→ 时间范围确定 ──→ 相关摘要检索         │
│                              ↓                                   │
│              语义搜索(Milvus) + 关键词搜索(ES)                   │
│                              ↓                                   │
│              动态组装上下文 (< 128K)                             │
│                              ↓                                   │
│              送入 Qwen 分析                                      │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────────┐
│                    结果生成层                                    │
│  分析结果 │ 根因推断 │ 建议方案 │ 可视化报告                      │
└─────────────────────────────────────────────────────────────────┘
```

---

## 核心策略详解

### 策略 1: 日志结构化与降维

#### 1.1 日志结构化模板
```json
{
  "timestamp": "2024-03-12 14:23:45",
  "device": "core-switch-01",
  "device_type": "switch",
  "severity": "WARNING",
  "event_type": "INTERFACE_DOWN",
  "message": "Interface GigabitEthernet0/1 is down",
  "extracted_fields": {
    "interface": "GigabitEthernet0/1",
    "reason": "link_failure"
  },
  "hash": "a1b2c3d4...",
  "pattern_id": "PATTERN_001"
}
```

#### 1.2 日志模式聚类
```python
# 使用聚类算法识别重复模式
from sklearn.cluster import DBSCAN

# 提取日志模板
patterns = {
    "PATTERN_001": "Interface {interface} is down",
    "PATTERN_002": "BGP neighbor {ip} state changed to {state}",
    "PATTERN_003": "CPU utilization is {percent}%",
    # ...
}

# 统计模式频率
pattern_stats = {
    "PATTERN_001": {"count": 150, "devices": ["sw1", "sw2"], "last_seen": "..."},
    "PATTERN_002": {"count": 23, "devices": ["fw1"], "last_seen": "..."},
}
```

**效果**: 10,000 条原始日志 → 50 个模式摘要 → 大幅压缩

---

### 策略 2: 分层摘要系统

#### L1: 实时滑动窗口摘要 (5分钟)
```python
class SlidingWindowSummarizer:
    def __init__(self, window_size=300):  # 5分钟
        self.window = deque(maxlen=1000)
    
    def add_log(self, log):
        self.window.append(log)
        if self._should_summarize():
            return self._generate_summary()
    
    def _generate_summary(self):
        """生成窗口内摘要"""
        summary = {
            "time_range": f"{start} - {end}",
            "total_logs": len(self.window),
            "error_count": self._count_errors(),
            "warning_count": self._count_warnings(),
            "top_patterns": self._get_top_patterns(5),
            "key_events": self._extract_key_events(),
            "anomaly_score": self._calculate_anomaly()
        }
        # 使用轻量级模型生成自然语言摘要
        return self._llm_summarize(summary)
```

**输出示例**:
```
[14:00-14:05] 核心交换机 core-sw-01 产生 234 条日志，
其中 INTERFACE_DOWN 事件 15 次，涉及端口 Gi0/1-5，
疑似链路故障，建议检查物理连接。
```

#### L2: 小时级摘要
```python
class HourlySummarizer:
    def summarize(self, window_summaries):
        """聚合多个窗口摘要"""
        return {
            "hour": "14:00-15:00",
            "total_events": sum(w['total_logs'] for w in window_summaries),
            "critical_events": self._extract_critical(window_summaries),
            "trend": self._analyze_trend(window_summaries),
            "correlations": self._find_correlations(window_summaries),
            "natural_summary": self._llm_hourly_summary(window_summaries)
        }
```

**输出示例**:
```
14:00-15:00 时段运维摘要：
- 总事件：2,341 条，较上小时 ↑15%
- 关键故障：核心交换机 Gi0/1 链路闪断 3 次
- 关联分析：与防火墙 CPU 高负载存在时间关联
- 建议：检查链路质量，排查防火墙性能瓶颈
```

#### L3: 日/周级摘要
- 异常模式统计
- 基线偏离分析
- 容量趋势预测

---

### 策略 3: 智能上下文组装

#### 3.1 上下文预算分配 (128K)
```
总预算: 128K tokens (~100K 英文 / 60K 中文)

分配策略:
├── 系统提示 + 任务描述: 2K
├── 历史对话: 10K
├── 知识库检索: 20K
├── 实时摘要 (L1): 30K
├── 小时摘要 (L2): 40K
├── 关键原始日志: 20K
└── 生成预留: 6K
```

#### 3.2 动态上下文选择
```python
class ContextAssembler:
    def __init__(self, max_tokens=128000):
        self.max_tokens = max_tokens
        self.budget = {
            "system": 2000,
            "history": 10000,
            "knowledge": 20000,
            "l1_summary": 30000,
            "l2_summary": 40000,
            "raw_logs": 20000,
            "generation": 6000
        }
    
    def assemble(self, query, time_range):
        context = []
        
        # 1. 根据查询意图确定时间范围
        intent = self._parse_intent(query)
        
        # 2. 检索相关摘要 (RAG)
        relevant_summaries = self._retrieve_summaries(
            query, 
            time_range,
            top_k=10
        )
        
        # 3. 根据相关性动态调整预算
        if intent == "root_cause_analysis":
            # 根因分析需要更多原始日志
            self.budget["raw_logs"] = 40000
            self.budget["l2_summary"] = 20000
        
        # 4. 组装上下文
        context.append(self._get_system_prompt())
        context.append(self._get_history())
        context.append(self._get_knowledge(intent))
        context.append(self._format_summaries(relevant_summaries))
        
        # 5. 填充关键原始日志 (如果有空间)
        remaining = self._calculate_remaining(context)
        if remaining > 0:
            key_logs = self._select_key_logs(
                query, 
                time_range,
                max_tokens=remaining
            )
            context.append(self._format_logs(key_logs))
        
        return "\n\n".join(context)
```

---

### 策略 4: 日志切片与递归分析

对于超大规模日志分析，采用 Map-Reduce 模式：

```python
class RecursiveLogAnalyzer:
    """递归日志分析器"""
    
    def analyze(self, logs, query):
        """
        分片 → 并行分析 → 聚合 → 最终推理
        """
        # Step 1: 分片 (每片 < 100K tokens)
        chunks = self._split_logs(logs, chunk_size=50000)
        
        # Step 2: 并行分析每个分片
        chunk_summaries = []
        for chunk in chunks:
            summary = self._analyze_chunk(chunk, query)
            chunk_summaries.append(summary)
        
        # Step 3: 聚合分片摘要
        if len(chunk_summaries) > 1:
            return self._aggregate_summaries(chunk_summaries, query)
        else:
            return chunk_summaries[0]
    
    def _analyze_chunk(self, chunk, query):
        """分析单个分片"""
        prompt = f"""
        分析以下日志分片，提取与问题相关的关键信息：
        
        问题: {query}
        
        日志分片:
        {chunk}
        
        请提供:
        1. 关键事件列表
        2. 异常模式
        3. 可能的原因推测
        4. 建议进一步查看的时间范围
        """
        return self.llm.generate(prompt)
    
    def _aggregate_summaries(self, summaries, query):
        """聚合多个分片的分析结果"""
        combined = "\n\n".join(summaries)
        prompt = f"""
        基于以下多个日志分片的分析结果，给出综合分析：
        
        问题: {query}
        
        各分片分析:
        {combined}
        
        请提供:
        1. 整体情况概述
        2. 根因分析
        3. 影响范围评估
        4. 解决方案建议
        """
        return self.llm.generate(prompt)
```

---

### 策略 5: 关键日志智能选择

不是所有日志都重要，优先选择：

```python
def select_key_logs(logs, query, max_logs=100):
    """智能选择关键日志"""
    
    # 1. 基于查询意图过滤
    intent_keywords = extract_keywords(query)
    filtered = [log for log in logs if any(kw in log for kw in intent_keywords)]
    
    # 2. 基于异常分数排序
    for log in filtered:
        log.anomaly_score = calculate_anomaly(log)
    filtered.sort(key=lambda x: x.anomaly_score, reverse=True)
    
    # 3. 时间分布采样 (避免集中在某一时段)
    selected = []
    time_buckets = split_into_buckets(filtered, n_buckets=10)
    for bucket in time_buckets:
        selected.extend(bucket[:max_logs//10])
    
    # 4. 去重 (相同模式的日志只保留代表性样本)
    selected = deduplicate_by_pattern(selected)
    
    return selected[:max_logs]
```

---

## 实际应用场景示例

### 场景 1: 故障排查 ("为什么昨晚服务中断了？")

```
用户提问: "为什么昨晚 22:00-23:00 服务中断了？"

系统处理流程:
1. 时间范围识别: 昨晚 22:00-23:00
2. 相关设备识别: 负载均衡、应用服务器、数据库
3. 检索摘要:
   - L2 小时摘要: "22:00-23:00 数据库连接池耗尽..."
   - L1 窗口摘要: "22:15 DB 出现大量慢查询..."
4. 关键日志选择:
   - 数据库错误日志 (15 条)
   - 应用超时日志 (10 条)
   - 网络延迟日志 (5 条)
5. 组装上下文 (总长度 < 128K)
6. Qwen 分析 → 输出根因和解决方案
```

### 场景 2: 安全审计 ("过去一周有没有异常登录？")

```
用户提问: "过去一周有没有异常登录？"

系统处理流程:
1. 时间范围: 过去 7 天
2. 检索 L3 周摘要: "本周登录失败次数较基线 ↑200%"
3. 检索每日摘要，定位异常日期
4. 对异常日期检索 L2/L1 摘要
5. 提取关键安全日志
6. Qwen 分析 → 输出安全报告
```

### 场景 3: 容量规划 ("存储什么时候会满？")

```
用户提问: "存储什么时候会满？"

系统处理流程:
1. 检索容量相关摘要 (L3 周/月级)
2. 获取历史增长趋势数据
3. 时序预测模型计算
4. Qwen 分析趋势 → 输出预测报告
```

---

## 技术实现要点

### 1. 摘要存储设计
```json
// 摘要文档结构
{
  "summary_id": "SUM_20240312_1400_1405",
  "level": "L1",
  "time_range": {"start": "2024-03-12T14:00:00", "end": "2024-03-12T14:05:00"},
  "devices": ["core-sw-01", "core-sw-02"],
  "total_logs": 234,
  "patterns": [
    {"pattern_id": "P001", "count": 15, "severity": "WARNING"}
  ],
  "natural_summary": "核心交换机产生 234 条日志...",
  "embedding": [0.1, 0.2, ...],  // 用于语义检索
  "anomaly_score": 0.75,
  "keywords": ["interface", "down", "link"]
}
```

### 2. 检索优化
- **混合检索**: 向量语义搜索 + ES 关键词搜索
- **时间加权**: 最近摘要权重更高
- **设备关联**: 基于拓扑关系扩展检索范围

### 3. 性能优化
- **预计算摘要**: 定时生成各级摘要
- **缓存热点**: 缓存最近查询结果
- **增量更新**: 只处理新增日志

---

## 总结

### 核心解决思路

| 问题 | 解决方案 |
|-----|---------|
| 日志量太大 | 分层摘要 + 模式聚类 |
| 上下文不够 | 智能选择 + 动态组装 |
| 跨时段分析 | 多级摘要聚合 |
| 超大规模 | Map-Reduce 分片分析 |
| 语义理解 | RAG 检索增强 |

### 效果预期

| 指标 | 原始方案 | 优化方案 |
|-----|---------|---------|
| 可处理日志量 | ~300 条 | ~100,000+ 条 (通过摘要) |
| 分析响应时间 | 慢 | 快 (预计算) |
| 分析准确性 | 一般 | 高 (智能选择关键信息) |
| 用户体验 | 受限 | 自然语言交互 |

这套方案可以让 Qwen (128K) 具备分析企业级大规模日志的能力！

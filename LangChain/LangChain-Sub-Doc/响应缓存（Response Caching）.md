---
tags:
  - LangChain
---

**核心原理**：对高重复度业务请求（如标准化问答、代码生成、数据校验）进行缓存，可削减 60%~85% 的 Token 成本与首字延迟。LangChain 缓存基于 `输入Hash + 模型参数 + 系统版本` 生成缓存键。

```python
from langchain_core.caches import InMemoryCache
# 生产环境替换为: from langchain_community.cache import RedisCache
# cache = RedisCache(redis_url="redis://:password@host:6379/0", ttl=86400)

cache = InMemoryCache()
cached_chain = base_chain.with_config({"cache": cache})

# 首次请求：调用模型并写入缓存
res1 = cached_chain.invoke({"tech_stack": "Spring Cloud + Kafka"})
# 二次请求：直接命中缓存，耗时 < 5ms
res2 = cached_chain.invoke({"tech_stack": "Spring Cloud + Kafka"})
```

**🏢 生产注意事项**：

- **TTL 与版本控制**：企业缓存必须设置 `ttl`，并在 Prompt 模板或模型版本号变更时自动清除旧缓存（可通过 Cache Key 注入 `prompt_version: "v2.1"` 实现）。
- **缓存隔离**：多租户场景下，需在 `RunnableConfig` 中注入 `tenant_id`，防止数据越权命中。
- **冷热分层**：热数据（24h内）驻留 Redis，冷数据下沉至对象存储+定时预热，结合 CDN 边缘节点进一步降本。

下一课: [[容错与重试（Fault Tolerance & Retry）.md]]

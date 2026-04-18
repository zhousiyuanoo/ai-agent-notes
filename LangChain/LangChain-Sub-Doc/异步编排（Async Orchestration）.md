---
tags:
  - LangChain
---

**核心原理**：Agent 工作流常包含多个独立子任务（如并行检索、多路摘要、跨模型投票）。利用 Python `asyncio` 与 LCEL 原生异步方法，可充分释放 I/O 并发能力，适配高吞吐网关。

```python
import asyncio
from typing import List, Dict, Any

# 控制并发上限，防 API 限流
semaphore = asyncio.Semaphore(5)

async def safe_ainvoke(chain, input_data: Dict[str, Any]) -> Dict[str, Any]:
    async with semaphore:
        try:
            # 使用 ainvoke 触发底层 aiohttp 异步请求
            result = await chain.ainvoke(input_data)
            return {"status": "success", "input": input_data, "output": result.content}
        except Exception as e:
            return {"status": "failed", "input": input_data, "error": str(e)}

async def parallel_evaluation(stacks: List[str]) -> List[Dict[str, Any]]:
    tasks = [safe_ainvoke(base_chain, {"tech_stack": s}) for s in stacks]
    # gather 保证任务并发执行，return_exceptions 避免单个失败中断全局
    results = await asyncio.gather(*tasks, return_exceptions=True)
    return [r if isinstance(r, dict) else {"status": "critical_error"} for r in results]

# 运行示例
tech_stacks = ["Kubernetes + Istio", "AWS ECS + ALB", "Docker Swarm"]
evaluations = asyncio.run(parallel_evaluation(tech_stacks))
for ev in evaluations:
    print(f"[{ev['status']}] {ev['input']['tech_stack']}")
```

**🏢 生产注意事项**：

- **事件循环管理**：在 FastAPI/Starlette 中切勿混用 `asyncio.run()`，应直接使用 `await chain.ainvoke(...)` 交由框架托管事件循环。
- **背压控制（Backpressure）**：结合 `asyncio.Queue` 与 `Semaphore` 实现生产者-消费者模型，避免瞬时洪峰打满连接池。
- **流式聚合**：对长耗时任务使用 `astream` + `async for` 配合 `SSE` 推送，结合 Redis Pub/Sub 实现跨节点状态同步。

下一课: [[结构化输出（Structured Output）.md]]

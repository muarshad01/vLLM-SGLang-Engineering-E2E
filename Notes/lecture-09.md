## Lecture 09: Multi-GPU and mixture-of-experts (MoE) serving
* Qwen3-30B-A3B, on H100 GPUs
* A3B: Activated 3B

$$
2,048 \rightarrow \underbrace{Router \rightarrow experts \rightarrow \text{weighted sum}}_{MLP \rightarrow MoE } \rightarrow 2,048
$$

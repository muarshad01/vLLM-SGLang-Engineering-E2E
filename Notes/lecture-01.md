## vLLM Architecture

* 5:00

#### Llama3.1 8B
* [Models](https://github.com/muarshad01/5D-Parallelism/blob/main/models.md)

<p align="center">
  <img src="https://github.com/muarshad01/vLLM-SGLang-Engineering-E2E/blob/main/images/lecture1/running-example.png" width="600" height="500" />
</p>

* 12:00
#### PagedAttention Continuous and Batching
* KV cache size for 1 token = 128 KB

| 1 Block ||
|---|---|
| 16 tokens |
| 16 x 128 kB = (2k)kB ~ 2 MB |

* Total KV Memory = 54 GB
* Total blocks = $\frac{54 GB}{2MB}=27K$
* Every user chat has 8,192 tokens = ($\frac{8,192}{16}=512$ blocks allocated per user)


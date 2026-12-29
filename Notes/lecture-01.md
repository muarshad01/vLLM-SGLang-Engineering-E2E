## Lecture1: vLLM Architecture

* 5:00

#### Llama3.1 8B
* [Models](https://github.com/muarshad01/5D-Parallelism/blob/main/models.md)

<p align="center">
  <img src="https://github.com/muarshad01/vLLM-SGLang-Engineering-E2E/blob/main/images/lecture1/running-example.png" width="600" height="500" />
</p>

$$
\begin{align}
\text{KV Cache per token} &= l  \times \underbrace{n_{heads} \times d_{head}}_{d_{model}} \times 2 (\text{KV Cache}) \times 2(BF16)\\
                                  &= 32 \times 1 \times \underbrace{8 \times 128}_{d_{model}} \times 2 \times 2\\
                                  &= 128 KB
\end{align}
$$

* Num of heads (GPA) = $d_{head}=\frac{32}{4}=8$

***

* 12:00

#### PagedAttention Continuous and Batching
* Paged Attention (vLLM paper): Better name is `Paged KV cache`
* Radix Attention (SGLang paper): Better name is `Radix KV cache`
* KV cache size for 1 token = 128 KB

| 1 Block |
|---|
| 16 tokens |
| 16 x 128 kB = (2k)kB ~ 2 MB |

* Total KV Memory = 54 GB
* Total blocks = $\frac{54 GB}{2MB}=27K$
* Every user chat has 8,192 tokens = ($\frac{8,192}{16}=512$ blocks allocated per user)

#### Users
* 1 User chat = 2,500 tokens
* 1 token KV Cache size = 128 KB
* $\frac{54 GB}{2500 \times 128 KB} = \frac{54GB}{320KB(KB)} = \frac{54GB}{320MB}=\frac{54GB}{.3GB} = ~160$

<p align="center">
  <img src="https://github.com/muarshad01/vLLM-SGLang-Engineering-E2E/blob/main/images/lecture1/more-users.png" width="600" height="500" />
</p>

***

* 30:00

#### Continuous Batching
* Static batching versus Continuous batching

<p align="center">
  <img src="https://github.com/muarshad01/vLLM-SGLang-Engineering-E2E/blob/main/images/lecture1/static-continuous-batching.png" width="600" height="500" />
</p>

#### Arithmetic Intensity
* For [H100](https://github.com/muarshad01/Kernel-Engg/blob/main/H100.md)
  * $AI = \frac{FLOPs}{Bytes} = \frac{989 ~TFLOPs}{3.35 ~TB/s} = 295$

* For Llama3.1 8B (FP16 - 2 bytes) [Models](https://github.com/muarshad01/5D-Parallelism/blob/main/models.md), 1 user, 1 forward pass, NO KV cache:
  * $AI = \frac{FLOPs}{Bytes} = \frac{2 \times 8B \times N}{16 ~GB } = N = \text{batch size}$

* For Llama3.1 8B (FP16 - 2 bytes) [Models](https://github.com/muarshad01/5D-Parallelism/blob/main/models.md), 1 user, 1 forward pass, with KV cache:
  * $AI = \frac{FLOPs}{Bytes} = \frac{16B \times N}{16GB + 54GB ~(KV ~Cache)} = \frac{16B \times N}{70 ~GB} = \frac{N}{5}$

***

* 1:55:00

#### Code

```
https://huggingface.co/settings/tokens.

Email: 
Pwd: T..e...8.
```

```
engine = LLM(
  model=MODEL, 
  max_model_len=4096, 
  gpu_memory_utilization=0.5,
  max_num_seqs=256, 
  block_size=16
)
```

* Setting `max_model_len=4096` caps the maximum total sequence length (input prompt + generated output tokens) per request at 4,096 tokens.
* In vLLM, `max_num_seqs=256` sets the upper cap on how many sequences can be in the active running batch at once—it's a ceiling (and a common default), not a guarantee that the GPU will actually run 256 concurrent streams.

*** 

* 2:30:00

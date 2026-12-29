## Lecture 09: Multi-GPU and Mixture-of-Experts (MoE) Serving

#### [Model](https://github.com/muarshad01/5D-Parallelism/blob/main/models.md)
* [Qwen3-30B-A3B](https://huggingface.co/Qwen/Qwen3-30B-A3B)
* Number of Parameters: 30.5B in total and 3.3B activated (A3B)
* 48 layers
* Number of Attention Heads (GQA): 32 for Q and 4 for KV
* 128 total experts (8 active per token)

***

<p align="center">
  <img src="https://github.com/muarshad01/vLLM-SGLang-Engineering-E2E/blob/main/images/lecture9/MLP.png" width="500" height="400" />
</p>

* $d_{model} = 2,048$
* MLP Layers = 128 (parallel experts)
* MoE = 128 experts
* Number of parameters in router = $2,048 \times 128$


$$
2,048 \rightarrow \underbrace{Router \rightarrow experts \rightarrow \text{weighted sum}}_{MLP \rightarrow MoE } \rightarrow 2,048
$$

<p align="center">
  <img src="https://github.com/muarshad01/vLLM-SGLang-Engineering-E2E/blob/main/images/lecture9/moe.png" width="500" height="400" />
</p>

***

#### Router
* Numer of trainable parameters in router = $2,048 \times 128 =$

$$
1 \times 2,048(d_{model}) \rightarrow 2,048 \times 128(\text{experts}) \rightarrow 1 \times 128 (\text{logits}) \rightarrow \text{softmax (probabilities)} \rightarrow \text{select top 8 from this} -> \text{normalize sum}
$$

***

#### Expert

<p align="center">
  <img src="https://github.com/muarshad01/vLLM-SGLang-Engineering-E2E/blob/main/images/lecture9/one-expert.png" width="500" height="400" />
</p>


```
                    1 expert parameters =   1 (experts) x (3 x 768 x 2,048) = 4,718,592 = 4.7 M
Total trainable parameters/layer in MoE = 128 (experts) x (3 x 768 x 2,048) = 604 M 
            During inference parameters =   8 (experts) x (3 x 768 x 2,048) =  38 M
```

#### [Qwen3-30B-A3B](https://huggingface.co/Qwen/Qwen3-30B-A3B), on H100 GPUs
```
Total trainable parameters in MoE = 604 M x 48 (layers) =  29 B
      During inference parameters =  38 M x 48 (layers) = 1.8 B

We can see out of 30.5B total params 29B goes to MLP. Rest of the archiecture has only about 1.5B parameters. 
Therefore, total parameters actively used = 1.8 B + 1.5 B ~ 3.3B out of total of 30.5B
```


<p align="center">
  <img src="https://github.com/muarshad01/vLLM-SGLang-Engineering-E2E/blob/main/images/lecture9/604M-analysisi.png" width="500" height="400" />
</p>

***

* 45:00

<p align="center">
  <img src="https://github.com/muarshad01/vLLM-SGLang-Engineering-E2E/blob/main/images/lecture9/moe-parallel-1.png" width="500" height="400" />
</p>

<p align="center">
  <img src="https://github.com/muarshad01/vLLM-SGLang-Engineering-E2E/blob/main/images/lecture9/moe-parallel-2.png" width="500" height="400" />
</p>


<p align="center">
  <img src="https://github.com/muarshad01/vLLM-SGLang-Engineering-E2E/blob/main/images/lecture9/moe-chats.png" width="500" height="400" />
</p>

***

* 1:35:00

* [DeeEP Library](https://github.com/deepseek-ai/DeepEP)

#### EPLB
* Hot Expert
* Cold Expert
* Exper Parallelism Load Balancing (EPLB)

***

* 1:40:00

#### Code


* 2:00:00

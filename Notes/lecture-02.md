## Lecture 2: SGLang Architecture

* 12:00



#### Llama 3.1 8B has 32 decoder layers
* 1 Token = 128 KB

|| vLLM | SGLang |
|---|---|---|
| slot          | K,V -> 16 tokens -> 32 layers | K,V -> 1 token -> 32 layers |
| mapping table | block_table                   | req_to_table |
| Memory        | 128 KB x 16 = 2MB             | 128 KB|

* 40:00

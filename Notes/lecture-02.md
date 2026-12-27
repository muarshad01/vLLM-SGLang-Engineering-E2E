## Lecture 2: SGLang Architecture

* 12:00

#### Llama 3.1 8B has 32 decoder layers
* 1 Token = 128 KB

|   | vLLM | SGLang |
|---|---|---|
| slot          | - K,V cache -> <br> - 16 tokens -> <br> - 32 layers      | - K,V cache -> <br> -1 token -> <br> - 32 layers |
| mapping table | - `block_table` <br> - `prefix_hash_table` | - `req_to_table` <br> - `Radix tree` |
| Memory        | 128 KB x 16 (tokens) = 2MB                  | 128 KB (1 token)|

***

* 45:00

* `loc x`: how many users are using that node?
* `used t: 4` means used 4 steps ago (lesser thae time means, more recenlty used.)

***

* 2:00:00

#### Code

* 2:40:00

***


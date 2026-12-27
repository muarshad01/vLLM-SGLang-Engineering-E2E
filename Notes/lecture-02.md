## Lecture 2: SGLang Architecture

* 12:00

* LLama3.1 8B

| vLLM | SGLang |
|---|---|
| K,V -> 16 tokens -> 32 layers | K,V -> 1 token -> 32 layers |
| block_table || req_to_table |

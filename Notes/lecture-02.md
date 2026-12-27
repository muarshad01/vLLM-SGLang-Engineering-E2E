## Lecture 2: SGLang Architecture

* 12:00

* LLama3.1 8B

| Model |||
|---|---|---|
| vLLM   | K,V -> 16 tokens -> 32 layers | Block_table |
| SGLang | K,V -> 1 token -> 32 layers | req_to_table |

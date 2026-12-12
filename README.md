# LM-STUDIO-Windows

Local inference endpoint probe and **GGUF** VRAM layer-offload calculator in **Go** for **LM Studio**—estimating KV-cache footprint across `Q4_K_M`, `Q6_K`, and `Q8_0` weights, checking `http://127.0.0.1:1234/v1` OpenAI-compatible server readiness, and managing desktop `llama.cpp` GPU offload profiles.

<p align="center">
<img width="800" height="800" alt="images1" src="https://github.com/user-attachments/assets/ce81d5a0-6840-4659-b448-b936013b6845" />
<img width="1610" height="977" alt="images2" src="https://github.com/user-attachments/assets/b9fadca3-3039-4274-9188-057a070fbeb9" />


## GGUF Offload & Local Server Probe (Go)

- **VRAM Budget Estimator (`internal/gguf/budget.go`)** — computes weight + KV-cache gigabytes for target context lengths (`8K` to `128K`) and recommends exact GPU layer split ratios.
- **Endpoint Profile (`configs/local_server.json`)** — binds CORS, headless server port `1234`, flash-attention flags, and context-window limits.
<img width="1920" height="1044" alt="images3" src="https://github.com/user-attachments/assets/ef48b661-cccd-4b9f-8907-1f314079cb22" />

```bash
go run ./cmd/lms-probe -params-b 32 -quant Q4_K_M -ctx 32768 -vram 24
```

<p align="center">
<img width="755" height="406" alt="images4" src="https://github.com/user-attachments/assets/a38839e4-18ea-4d0b-8593-356b84f28c17" />
<img width="738" height="415" alt="images5" src="https://github.com/user-attachments/assets/93e28bc7-dc77-44ce-a210-fd97f780788e" />


## Local Hub Discovery & OpenAI API Compatibility

Keep chat histories, document RAG embeddings, and structured tool-calling loops completely offline while exposing standard OpenAI endpoints to local coding tools.

<p align="center">
<img width="948" height="284" alt="images6" src="https://github.com/user-attachments/assets/b664b34e-a5b4-4f44-a901-c0b597e6329e" />

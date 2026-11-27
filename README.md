<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&height=180&color=0:0f2027,50:203a43,100:2c5364&text=Aryan%20Mishra&fontColor=ffffff&fontSize=48&fontAlignY=38&desc=Machine%20Learning%20Engineer%20%C2%B7%20Models%20%E2%86%92%20Backends%20%E2%86%92%20Kubernetes&descAlignY=60&descSize=16" width="100%"/>

<a href="https://git.io/typing-svg"><img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=20&pause=1200&color=4FC3F7&center=true&vCenter=true&width=640&lines=Taking+models+from+training+to+production;Fine-tuning+%C2%B7+Quantization+%C2%B7+Serving;Real-time+voice+AI+on+AKS+%2F+EKS;Measure+it%2C+then+ship+it" alt="Typing SVG" /></a>

[![LinkedIn](https://img.shields.io/badge/LinkedIn-aryan--mishra--5456b9242-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/aryan-mishra-5456b9242)
![Location](https://img.shields.io/badge/Gurugram-India-2c5364?style=flat&logo=googlemaps&logoColor=white)
![Role](https://img.shields.io/badge/Machine%20Learning-Engineer-203a43?style=flat)

</div>

---

### 👋 About me

I'm a **Machine Learning Engineer** who takes models from training to production: fine-tuning deep learning and LLM models, building the Python backends that serve them, and deploying them on Kubernetes.
At **WhilterAI** I build real-time voice AI for two major airlines, covering streaming ASR → LLM → TTS with function calling, from the model side down to the infrastructure.

```yaml
model:     PyTorch · Hugging Face · LoRA/QLoRA · Accelerate · quantization (GGUF, AWQ, NF4)
backend:   FastAPI · asyncio · WebSockets · WebRTC · SIP/RTP · PostgreSQL · Redis
devops:    Docker · Kubernetes (AKS, EKS) · Helm · HPA · OpenTelemetry
published: AlphaSecure (ACM IC3-2024) · Hybrid SVM anomaly detection
```

### 🛠️ What I've built

| | Work | Highlights |
|---|---|---|
| 📞 | **Voice AI for airlines** | Streaming ASR, LLM and TTS pipelines with function calling; Arabic/English flight-booking agent with 11 tools covering search, booking, payment and human transfer |
| 👄 | **Per-subject lip-sync fine-tuning** | Full-parameter fine-tuning of a 0.8B latent-UNet on each user's video and voice with Accelerate (fp16, auto batch-size, checkpoint/resume); R&D on VAE, 3DMM and MARLIN fusion |
| 🔌 | **Real-time voice gateway** | Python asyncio backend bridging SIP/RTP (SRTP), WebRTC, WhatsApp Calling and Genesys to realtime LLM backends, with per-turn latency metrics and OpenTelemetry |
| ☸️ | **Inference on Kubernetes** | AKS / EKS with Helm: HPA autoscaling (2–15 replicas), HAProxy load balancing, cert-manager TLS, and a self-healing fix for an AWS VPC CNI networking fault |
| 🦙 | **LLM fine-tuning, quantization & serving** | QLoRA on Llama-3.2-1B in 2.2 GB VRAM, served via OpenAI-compatible vLLM; GGUF Q4_K_M at +5.9% perplexity vs +16.1% for Q4_0, 2.1× faster than FP16 |
| 🛡️ | **ML network anomaly detection** | RandomForest on 20 engineered flow features; leave-one-family-out eval beat a tuned rule baseline on all 4 unseen attack families with 0/36 benign hosts blocked · 57 ms inference · **260 tests** |
| 🔒 | **Serverless P2P voice & chat** | WebRTC with no signaling server: STUN/ICE NAT traversal, DTLS, AES-GCM links compressed from 2.8 KB to 629 bytes, MITM verification words · **200+ tests** |

<sub>Most repositories are private (client and employer work). I'm happy to walk through any of them.</sub>

### 🧰 Toolbox

**ML & Modeling**
![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat&logo=pytorch&logoColor=white)
![HuggingFace](https://img.shields.io/badge/HuggingFace-FFD21E?style=flat&logo=huggingface&logoColor=black)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat&logo=scikitlearn&logoColor=white)
![MLflow](https://img.shields.io/badge/MLflow-0194E2?style=flat&logo=mlflow&logoColor=white)

**LLM & Inference**
![vLLM](https://img.shields.io/badge/vLLM-5A2DAA?style=flat)
![ONNX](https://img.shields.io/badge/ONNX%20Runtime-005CED?style=flat&logo=onnx&logoColor=white)
![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?style=flat&logo=langchain&logoColor=white)
![Azure](https://img.shields.io/badge/Azure%20AI%20Foundry-0078D4?style=flat&logo=microsoftazure&logoColor=white)
![Whisper](https://img.shields.io/badge/Whisper%20%C2%B7%20XTTS-412991?style=flat)

**Backend**
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat&logo=fastapi&logoColor=white)
![WebRTC](https://img.shields.io/badge/WebRTC-333333?style=flat&logo=webrtc&logoColor=white)
![LiveKit](https://img.shields.io/badge/LiveKit-1F1F1F?style=flat)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat&logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat&logo=redis&logoColor=white)

**DevOps & Data**
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat&logo=kubernetes&logoColor=white)
![Helm](https://img.shields.io/badge/Helm-0F1689?style=flat&logo=helm&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat&logo=amazonaws&logoColor=white)
![Azure](https://img.shields.io/badge/Azure-0078D4?style=flat&logo=microsoftazure&logoColor=white)
![Spark](https://img.shields.io/badge/Spark-E25A1C?style=flat&logo=apachespark&logoColor=white)

---

<div align="center">
<sub>“Measure it, then ship it.”</sub>
<img src="https://capsule-render.vercel.app/api?type=waving&height=90&section=footer&color=0:2c5364,100:0f2027" width="100%"/>
</div>

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&height=180&color=0:0f2027,50:203a43,100:2c5364&text=Aryan%20Mishra&fontColor=ffffff&fontSize=48&fontAlignY=38&desc=Data%20Scientist%20%C2%B7%20Real-time%20Voice%20AI%20%C2%B7%20GenAI%20Systems&descAlignY=60&descSize=16" width="100%"/>

<a href="https://git.io/typing-svg"><img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=20&pause=1200&color=4FC3F7&center=true&vCenter=true&width=640&lines=Voicebots+that+answer+real+phone+calls+%F0%9F%93%9E;SIP+%C2%B7+WebRTC+%C2%B7+LiveKit+%C2%B7+Realtime+LLMs;Fine-tuning+%26+quantizing+LLMs+on+a+4+GB+GPU;Agents+with+guardrails%2C+not+vibes" alt="Typing SVG" /></a>

[![LinkedIn](https://img.shields.io/badge/LinkedIn-aryan--mishra--5456b9242-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/aryan-mishra-5456b9242)
![Location](https://img.shields.io/badge/Gurugram-India-2c5364?style=flat&logo=googlemaps&logoColor=white)
![Role](https://img.shields.io/badge/Data%20Scientist-WhilterAI-203a43?style=flat)

</div>

---

### 👋 About me

I build **production voice AI for airlines**: bots that pick up real phone calls, understand Arabic, English and Hindi, search flights, take bookings and hand off to a human agent when needed.
Most of my work sits where **ML meets real-time systems**: low-latency audio pipelines, telephony, Kubernetes, and the models running inside them.

```yaml
currently:   real-time voice agents · SIP/WebRTC gateways · LLM agents with approval gates
exploring:   speech-to-speech models · quantization · verifiable LLM pipelines
published:   AlphaSecure (ACM IC3-2024) · Hybrid SVM anomaly detection
```

### 🛠️ What I've built

| | Project | What it does |
|---|---|---|
| 📞 | **Multi-channel Voice Gateway** | Pure-Python SIP/RTP stack (TLS, SDES/DTLS-SRTP, Opus/G.722/G.711, REFER transfer) bridging **WhatsApp Calling, SIP trunks and Genesys** to realtime LLM voice backends |
| ☸️ | **Voice-AI on Kubernetes** | LiveKit + SIP on **AKS / EKS** with Helm: agent autoscaling, HAProxy SIP load balancing, and an iptables fix for AWS CNI SNAT that was breaking WhatsApp SRTP |
| 🧮 | **MOAP** | The LLM picks *what* to compute and never computes it: deterministic codegen, every result cross-checked against SciPy/NumPy · **898 tests** |
| 🛡️ | **ML Dynamic Firewall** | RandomForest anomaly detection for OPNsense with pre-registered leave-one-family-out evals and a statistical safety gate that blocks rollout if benign-block rate isn't proven under 2% · **260 tests** |
| 🏗️ | **DataSoul** | Self-hosted lakehouse + AI platform with 25 services (Spark, Trino, Delta, Dagster/dbt, MLflow, vLLM, Qdrant) and LangGraph agents behind HMAC-signed approvals |
| 👄 | **Lip-sync R&D** | Per-subject fine-tuning of a ~0.8B latent-UNet talking-head model; 3DMM / MARLIN fusion experiments |
| 🦙 | **LLM efficiency lab** | QLoRA in 2.2 GB VRAM; GGUF Q4_K_M at +5.9% PPL and 2.1× faster than f16; FlashAttention re-implemented from scratch |

<sub>Most repositories are private (client and employer work). I'm happy to walk through any of them.</sub>

### 🧰 Toolbox

**ML / GenAI**
![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat&logo=pytorch&logoColor=white)
![HuggingFace](https://img.shields.io/badge/HuggingFace-FFD21E?style=flat&logo=huggingface&logoColor=black)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat&logo=scikitlearn&logoColor=white)
![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?style=flat&logo=langchain&logoColor=white)
![vLLM](https://img.shields.io/badge/vLLM-5A2DAA?style=flat)
![ONNX](https://img.shields.io/badge/ONNX-005CED?style=flat&logo=onnx&logoColor=white)
![MLflow](https://img.shields.io/badge/MLflow-0194E2?style=flat&logo=mlflow&logoColor=white)

**Voice & Real-time**
![LiveKit](https://img.shields.io/badge/LiveKit-1F1F1F?style=flat)
![WebRTC](https://img.shields.io/badge/WebRTC-333333?style=flat&logo=webrtc&logoColor=white)
![SIP](https://img.shields.io/badge/SIP%20%2F%20RTP%20%2F%20SRTP-444444?style=flat)
![Whisper](https://img.shields.io/badge/Whisper%20%C2%B7%20XTTS%20%C2%B7%20F5--TTS-412991?style=flat)
![Azure](https://img.shields.io/badge/Azure%20AI%20Foundry-0078D4?style=flat&logo=microsoftazure&logoColor=white)

**Infra & Data**
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat&logo=kubernetes&logoColor=white)
![Helm](https://img.shields.io/badge/Helm-0F1689?style=flat&logo=helm&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat&logo=amazonaws&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat&logo=fastapi&logoColor=white)
![Spark](https://img.shields.io/badge/Spark-E25A1C?style=flat&logo=apachespark&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat&logo=postgresql&logoColor=white)

---

<div align="center">
<sub>“Measure it, then claim it.”</sub>
<img src="https://capsule-render.vercel.app/api?type=waving&height=90&section=footer&color=0:2c5364,100:0f2027" width="100%"/>
</div>

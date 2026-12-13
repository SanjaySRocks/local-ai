# Local AI

A self-hosted AI solution running on GPU servers using Ollama and Open WebUI with Retrieval-Augmented Generation (RAG) for secure internal policy queries.

## Screenshot
<img width="1918" height="939" alt="image" src="https://github.com/user-attachments/assets/17bf94f6-fcaf-452b-b290-ad722daf4757" />


## Architecture

```
┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│   Nginx     │────▶│  Open WebUI │────▶│   Ollama    │
│  (SSL/Proxy)│     │   (Port 8080)│     │  (Port 11434)│
└─────────────┘     └──────┬──────┘     └─────────────┘
                           │
                    ┌──────▼──────┐
                    │   ChromaDB  │
                    │  (Vector DB)│
                    └─────────────┘
```

## Prerequisites

- **GPU Server**: NVIDIA GPU with 16GB+ VRAM (RTX 3090/4090, A100, H100)
- **OS**: Ubuntu 22.04+ or RHEL 9+
- **Docker**: 24+ with NVIDIA Container Toolkit
- **Storage**: 100GB+ NVMe for models and vector database
- **RAM**: 32GB+ system RAM recommended

## Quick Start

```bash
# Clone and configure
git clone <this-repo>
cd local-ai
cp .env.example .env
# Edit .env with your domain, SSL paths, and model choices

# Start stack
docker compose up -d

# Verify services
docker compose ps
```

## Directory Structure

```
├── docker-compose.yml
├── .env.example
```

## Monitoring

```bash
# GPU usage
watch -n 2 nvidia-smi

# Container logs
docker compose logs -f ollama
docker compose logs -f openwebui
```

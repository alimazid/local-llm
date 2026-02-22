# 🏠 Local LLM Setup — RTX 5070 Ti

Plan para correr modelos de lenguaje localmente en la PC de Ali y conectarlos a OpenClaw como provider alternativo a Anthropic.

## 🎯 Objetivo

Tener un modelo LLM corriendo 100% local en una PC con NVIDIA RTX 5070 Ti (16GB VRAM), accesible remotamente para que OpenClaw pueda usarlo como provider adicional junto a la API de Anthropic.

---

## 🖥️ Hardware

| Componente | Detalle |
|-----------|---------|
| GPU | NVIDIA RTX 5070 Ti |
| VRAM | 16 GB GDDR7 |
| Arquitectura | Blackwell |
| SO recomendado | Ubuntu 24.04 LTS o Windows 11 con WSL2 |

---

## 📋 Fase 1: Instalación Base

### 1.1 Drivers y CUDA
```bash
# Ubuntu
sudo apt update && sudo apt install -y nvidia-driver-570
sudo apt install -y nvidia-cuda-toolkit

# Verificar
nvidia-smi
```

### 1.2 Instalar Ollama
```bash
curl -fsSL https://ollama.ai/install.sh | sh

# Verificar
ollama --version
```

### 1.3 Descargar Modelos Recomendados

Modelos que corren bien en 16GB VRAM:

| Modelo | Params | Quant | VRAM estimada | Uso ideal |
|--------|--------|-------|---------------|-----------|
| `qwen2.5:32b-instruct-q4_K_M` | 32B | Q4_K_M | ~14 GB | General purpose, mejor calidad |
| `llama3.3:70b-q3_K_M` | 70B | Q3_K_M | ~15 GB | Más capaz, más lento |
| `mistral-small:24b` | 24B | Q4_K_M | ~12 GB | Rápido, buena calidad |
| `deepseek-r1:14b` | 14B | Q4_K_M | ~8 GB | Razonamiento, ligero |
| `phi4:14b` | 14B | Q4_K_M | ~8 GB | Compacto, sorprendentemente capaz |

```bash
# Empezar con estos dos:
ollama pull qwen2.5:32b-instruct-q4_K_M
ollama pull deepseek-r1:14b

# Test rápido
ollama run qwen2.5:32b-instruct-q4_K_M "Hola, ¿cómo estás?"
```

---

## 📋 Fase 2: Exponer el Servidor

Ollama sirve una API compatible con OpenAI en `http://localhost:11434`. Para que OpenClaw (corriendo en un VPS) pueda acceder, necesitamos exponerlo de forma segura.

### Opción A: Tailscale (Recomendada) ⭐
```bash
# Instalar Tailscale en la PC
curl -fsSL https://tailscale.com/install.sh | sh
sudo tailscale up

# Instalar Tailscale en el VPS (si no está)
curl -fsSL https://tailscale.com/install.sh | sh
sudo tailscale up

# Ollama queda accesible en:
# http://<tailscale-ip-pc>:11434
```

**Pros:** Cifrado E2E, sin abrir puertos, red privada  
**Contras:** Requiere cuenta Tailscale (gratis hasta 100 dispositivos)

### Opción B: Cloudflare Tunnel
```bash
# Instalar cloudflared en la PC
sudo apt install cloudflared
cloudflared tunnel create local-llm
cloudflared tunnel route dns local-llm llm.ascaribe.com

# Crear config
cat > ~/.cloudflared/config.yml << EOF
tunnel: local-llm
credentials-file: /root/.cloudflared/<tunnel-id>.json
ingress:
  - hostname: llm.ascaribe.com
    service: http://localhost:11434
  - service: http_status:404
EOF

cloudflared tunnel run local-llm
```

**Pros:** Dominio custom, SSL automático, sin abrir puertos  
**Contras:** Más setup, dependencia de Cloudflare

### Opción C: WireGuard VPN Manual
Para máximo control, pero más complejo de configurar.

---

## 📋 Fase 3: Conectar a OpenClaw

### 3.1 Configurar Provider en OpenClaw

OpenClaw soporta providers compatibles con OpenAI API. Ollama expone exactamente esa API.

```jsonc
// En ~/.openclaw/openclaw.json, agregar al auth.profiles:
{
  "auth": {
    "profiles": {
      "anthropic:default": {
        "provider": "anthropic",
        "mode": "token"
      },
      "ollama:local": {
        "provider": "openai-compatible",
        "baseUrl": "http://<tailscale-ip>:11434/v1",
        "mode": "none"
      }
    }
  }
}
```

### 3.2 Registrar Modelos

```jsonc
{
  "agents": {
    "defaults": {
      "models": {
        "anthropic/claude-opus-4-6": { "alias": "opus" },
        "ollama/qwen2.5:32b": {
          "alias": "qwen",
          "provider": "ollama:local"
        },
        "ollama/deepseek-r1:14b": {
          "alias": "deepseek",
          "provider": "ollama:local"
        }
      }
    }
  }
}
```

### 3.3 Uso

```
# Desde Telegram, Ali puede cambiar el modelo:
/model qwen          # Cambiar a modelo local
/model opus          # Volver a Claude
/model deepseek      # Usar DeepSeek local
```

---

## 📋 Fase 4: Optimización

### 4.1 Configuración de Ollama para Rendimiento
```bash
# /etc/systemd/system/ollama.service.d/override.conf
[Service]
Environment="OLLAMA_NUM_PARALLEL=2"
Environment="OLLAMA_MAX_LOADED_MODELS=1"
Environment="OLLAMA_FLASH_ATTENTION=1"
Environment="OLLAMA_HOST=0.0.0.0:11434"
```

### 4.2 Mantener Modelo en Memoria
```bash
# Evitar que descargue el modelo después de inactividad
curl http://localhost:11434/api/generate -d '{
  "model": "qwen2.5:32b-instruct-q4_K_M",
  "keep_alive": -1
}'
```

### 4.3 Auto-inicio (systemd)
Ollama ya se instala como servicio systemd. Solo verificar:
```bash
sudo systemctl enable ollama
sudo systemctl status ollama
```

---

## 📋 Fase 5: Monitoreo

### Health Check desde OpenClaw
```bash
# Agregar al heartbeat o cron job
curl -s http://<tailscale-ip>:11434/api/tags | jq '.models[].name'
```

### GPU Monitoring
```bash
# En la PC
watch -n 1 nvidia-smi

# Remoto via SSH/Tailscale
ssh ali-pc nvidia-smi --query-gpu=utilization.gpu,memory.used,memory.total,temperature.gpu --format=csv
```

---

## 🗓️ Roadmap

| Fase | Descripción | Tiempo estimado |
|------|-------------|-----------------|
| 1 | Instalación base (drivers + Ollama + modelos) | 1-2 horas |
| 2 | Túnel seguro (Tailscale) | 30 min |
| 3 | Configurar OpenClaw | 15 min |
| 4 | Optimización | 30 min |
| 5 | Monitoreo | 15 min |

**Tiempo total estimado: ~3-4 horas**

---

## ⚠️ Consideraciones

- **La PC debe estar encendida** para que el modelo esté disponible
- **Fallback automático:** Si el modelo local no responde, OpenClaw puede caer a Claude automáticamente
- **Latencia:** Depende de la conexión de la PC. Con Tailscale, típicamente <50ms de overhead
- **Electricidad:** La 5070 Ti consume ~300W bajo carga. En idle con modelo cargado, ~30-50W
- **Actualizaciones de modelos:** `ollama pull <model>` para actualizar cuando salgan nuevas versiones

---

## 📚 Referencias

- [Ollama](https://ollama.ai)
- [Ollama API Docs](https://github.com/ollama/ollama/blob/main/docs/api.md)
- [OpenClaw Docs](https://docs.openclaw.ai)
- [Tailscale](https://tailscale.com)
- [Modelos disponibles](https://ollama.ai/library)

# Mac Studio M5 Ultra – AI fejlesztői setup

**Hardver:** Mac Studio M5 Ultra, 512 GB unified memory  
**Cél:** Helyi AI modellek futtatása + AI-asszisztált programozás + Windows/Linux tesztgépek automatikus terhelése.

## 1. Szoftver stack a Mac Studion

```mermaid
flowchart TD
    subgraph MacStudio["Mac Studio M5 Ultra (512 GB)"]
        A[MLX LM] --> M[Modellek]
        B[LM Studio] --> M
        C[Ollama] --> M
        D[llama.cpp] --> M
        
        E[Claude Code] --> Agents
        F[OpenCode] --> Agents
        G[Grok Build / Cline / Aider] --> Agents
        
        Agents --> M
        H[VS Code + Xcode] --> Agents
        I[ComfyUI / Draw Things] --> Gen[Kép/Videó]
    end
    
    style MacStudio fill:#1a1a2e,stroke:#16213e,color:#fff
```

### Ajánlott modellek (512 GB-ra)
| Modell | Méret (kb.) | Erősség |
|--------|-------------|---------|
| DeepSeek V4.1 Flash FP4 | ~162 GB | Kódolás, agent, 512K kontextus |
| GLM 5.3 Flash Q6 | ~292 GB | Erős kódolás |
| Muse Spark Open 816B | ~nagy | Csak 512 GB-on fér el |
| Qwen 3.8 (27B/122B) | közepes | Agent feladatok |
| gpt-oss-120b | ~nagy | Mély gondolkodás |

## 2. Multi-machine architektúra (Mac Studio + Windows + Linux)

```mermaid
flowchart LR
    subgraph Network["Tailscale VPN (titkosított)"]
        MS[Mac Studio<br/>AI Hub + Orchestrator]
        LNX[Linux tesztgép<br/>SSH + MCP]
        WIN[Windows tesztgép<br/>OpenSSH / WSL + Windows-MCP]
    end

    MS -->|SSH + agent-ssh-access<br/>opencode-remote-ssh| LNX
    MS -->|SSH / MCP HTTP| WIN
    MS -->|Policy / Fleetlayer<br/>Dryade routing| LNX
    MS -->|Policy / Fleetlayer<br/>Dryade routing| WIN

    style MS fill:#0f3460,stroke:#e94560,color:#fff
    style LNX fill:#16213e,stroke:#0f3460,color:#fff
    style WIN fill:#1a1a2e,stroke:#533483,color:#fff
```

### Bekötési rétegek
1. **Hálózat:** Tailscale mindhárom gépen (stabil, titkosított IP-k).
2. **Hozzáférés:**
   - Linux: SSH szerver + `opencode-remote-ssh` vagy `agent-ssh-access`
   - Windows: OpenSSH Server (+ WSL ajánlott) + Windows-MCP vagy Cua Driver
3. **Automatikus átirányítás:**
   - MCP szerverek a tesztgépeken (Claude Code / OpenCode MCP kliensként hívja)
   - Fleetlayer vagy Dryade: szabályalapú routing (pl. "Windows-specifikus teszt → win-test", "konténeres build → linux")
   - Opcionális: A2A protokoll több ügynök között

### Biztonság
- SSH kulcsalapú auth
- MCP szervereken bearer token
- Ollama helyi API elé access layer, ha távolról elérhető
- `agent-ssh-access` plan/go protokoll (emberi jóváhagyás)

## 3. Javasolt telepítési sorrend

1. Tailscale mindhárom gépen
2. SSH config a Macen (`~/.ssh/config`)
3. MLX + LM Studio + Ollama a Studion
4. OpenCode / Claude Code + MCP integráció
5. Linux: SSH + remote stub
6. Windows: OpenSSH + Windows-MCP
7. (Opcionális) Fleetlayer / Dryade a szabályalapú szétosztáshoz

---

*Generálva: 2026-12-14 – Mac Studio M5 Ultra AI + multi-machine setup*

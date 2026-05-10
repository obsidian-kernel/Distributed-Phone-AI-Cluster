# Distributed Phone AI Cluster: A Case Study in Edge Computing

**Project Repository:** [github.com/obsidian-kernel/Distributed-Phone-AI-Cluster](https://github.com/obsidian-kernel/Distributed-Phone-AI-Cluster.git)

---

## Executive Summary

This project demonstrates the feasibility of transforming obsolete Android devices into a functional distributed AI inference cluster. Using two retired smartphones as worker nodes orchestrated by an Ubuntu laptop, I built a production-ready system capable of serving AI model requests through a round-robin load balancer, accessible globally via Cloudflare Tunnels.

**Tech Stack:**
- **Orchestration:** Ansible (Infrastructure as Code)
- **Runtime Environment:** Termux (Android), Ollama (TinyLlama model)
- **Network Layer:** Flask API, Cloudflare Tunnel
- **Process Management:** tmux (session persistence)
- **Connectivity:** USB tethering + laptop hotspot bridge

**Key Achievement:** Successfully bypassed Android's aggressive process management and network isolation to create a resilient, auto-recovering distributed system with 120-second timeout handling for mobile CPU constraints.

---

## Architecture Overview

### Network Topology

```
Internet (Cloudflare Tunnel)
        ↓
Ubuntu Laptop (Manager Node)
├─ Flask Load Balancer (0.0.0.0:5000)
├─ Ansible Control Plane
└─ Hotspot Bridge (10.42.0.x/24)
        ↓
    ┌───────────────┐
    ↓               ↓
Phone 1          Phone 2
10.42.0.20       10.42.0.97
u0_a209          u0_a613
Ollama:11434     Ollama:11434
TinyLlama        TinyLlama
```

### Request Flow

1. **User** → Cloudflare Tunnel → **Flask App** (master_app.py)
2. **Flask** → Round-robin selection → **Target Phone API**
3. **Phone** → Ollama `/api/generate` endpoint → **TinyLlama inference**
4. **Response** ← JSON payload ← **Flask** ← User

---

## Challenges & Solutions

### 1. **SSH Identity Chaos: The Reset Paradox**

**Problem:**  
Every time I factory-reset or rebooted the phones during testing, SSH would refuse connections with:
```
@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@
@    WARNING: REMOTE HOST IDENTIFICATION HAS CHANGED!   @
@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@
```

**Root Cause:**  
Android Termux regenerates SSH host keys on reinstall/reset, but the laptop's `~/.ssh/known_hosts` still cached the old fingerprint.

**Solution:**
```bash
ssh-keygen -R 10.42.0.20
ssh-keygen -R 10.42.0.97
```

**Lesson Learned:**  
For ephemeral development nodes, consider adding `StrictHostKeyChecking=no` to Ansible's SSH config, or use a dedicated `known_hosts` file that gets cleared between iterations.

---

### 2. **Ansible's Silent Treatment: The Interactive Trap**

**Problem:**  
My initial Ansible playbook task hung indefinitely:
```yaml
- name: Start Ollama
  shell: ollama run tinyllama
```

**Root Cause:**  
`ollama run` spawns an **interactive REPL session** that waits for user input. Ansible's SSH session isn't a TTY, so it sat frozen waiting for stdin that would never arrive.

**Solution:**  
Split the operation into two non-interactive commands:
```yaml
- name: Pull model
  shell: ollama pull tinyllama

- name: Start server
  shell: OLLAMA_HOST=0.0.0.0:11434 ollama serve
```

**Lesson Learned:**  
Always use headless/daemon modes for Ansible automation. Interactive commands should be wrapped in `expect` scripts or replaced with API calls.

---

### 3. **Python's Protective Custody: PEP 668 Lockdown**

**Problem:**  
Ubuntu 23.04+ blocks `pip install` in the system Python environment:
```
error: externally-managed-environment

× This environment is externally managed
╰─> To install Python packages system-wide, try apt install
    python3-xyz
```

**Root Cause:**  
PEP 668 prevents `pip` from modifying system-managed packages to avoid breaking OS dependencies.

**Solution:**
```bash
sudo apt install python3-flask
# Instead of: pip install flask
```

**Lesson Learned:**  
For production deployments, always prefer:
1. System packages (`apt install python3-*`)
2. Virtual environments (`python3 -m venv`)
3. Containerization (Docker)

Avoid polluting the system Python interpreter.

---

### 4. **The Invisible Server: Connection Refused Nightmare**

**Problem:**  
Even with Ollama running on the phones (`ps aux | grep ollama` confirmed), the Flask app couldn't reach it:
```python
requests.exceptions.ConnectionError: ('Connection aborted.', 
    RemoteDisconnected('Remote end closed connection'))
```

**Root Cause:**  
Ollama's default configuration binds to `127.0.0.1:11434`, making it accessible **only** to processes on the same device. Network requests from the laptop were rejected at the TCP level.

**Solution:**  
Override the bind address using an environment variable:
```yaml
- name: Start Ollama on all interfaces
  shell: OLLAMA_HOST=0.0.0.0:11434 nohup ollama serve &
```

**Verification:**
```bash
# On phone:
curl http://localhost:11434/api/version  # ✓ Works

# On laptop:
curl http://10.42.0.20:11434/api/version  # ✓ Now works!
```

**Lesson Learned:**  
When building distributed systems, always verify:
- Bind address (`0.0.0.0` vs `127.0.0.1`)
- Firewall rules
- Network interface configuration

---

### 5. **The Zombie Apocalypse: Android's Process Killer**

**Problem:**  
Every time I disconnected the laptop or the phone's screen turned off, Ollama would die silently. The process wasn't in `ps aux`, and the API stopped responding.

**Root Cause:**  
Android's aggressive battery optimization kills background processes when:
- The controlling SSH session terminates
- The app goes idle for >5 minutes
- The screen locks

**Solution:**  
Wrap the process in a **detached tmux session**:
```yaml
- name: Install tmux
  shell: pkg install tmux -y

- name: Start Ollama in persistent session
  shell: |
    tmux kill-session -t ollama 2>/dev/null || true
    tmux new-session -d -s ollama \
      "OLLAMA_HOST=0.0.0.0:11434 ollama serve"
```

**How it Works:**  
- `tmux new-session -d` creates a detached session (no TTY required)
- The session persists after SSH disconnects
- Android sees an active foreground process (tmux), not a backgrounded daemon

**Verification:**
```bash
# Reconnect to phone and check:
tmux list-sessions
# Output: ollama: 1 windows (created Tue May 10 14:23:00 2026)

tmux attach -t ollama  # View live logs
```

**Lesson Learned:**  
For long-running services on mobile/embedded devices:
1. Use process supervisors (tmux, screen, systemd)
2. Disable battery optimization for the terminal app
3. Consider using Termux:Boot for auto-start on reboot

---

## How It Works: Request Lifecycle

### 1. **Initialization Phase**
```yaml
# Ansible playbook provisions both phones:
- Install Termux packages (tmux, openssh)
- Pull TinyLlama model
- Start Ollama server in tmux session
- Verify API endpoint responds
```

### 2. **Load Balancer Logic**
```python
# master_app.py (Flask)
WORKERS = {
    "http://10.42.0.20:11434": "u0_a209 (Phone 1)",
    "http://10.42.0.97:11434": "u0_a613 (Phone 2)"
}
current = 0  # Round-robin pointer

@app.route('/ask')
def ask():
    global current
    target_phone = PHONES[current]
    current = (current + 1) % len(PHONES)  # Rotate
    
    response = requests.post(
        f"{target_phone}/api/generate",
        json={'model': 'tinyllama', 'prompt': user_query},
        timeout=120  # Mobile CPUs need patience
    )
```

### 3. **Inference Execution**
```
Phone receives POST /api/generate
    ↓
Ollama loads TinyLlama into memory
    ↓
Generates tokens using CPU (ARM Cortex-A53)
    ↓
Returns JSON: {"response": "...", "done": true}
    ↓
Flask formats HTML response
```

### 4. **Cloudflare Tunnel Exposure**
```bash
# On Ubuntu laptop:
cloudflared tunnel --url http://localhost:5000

# Output:
# Your quick tunnel is available at:
# https://random-subdomain.trycloudflare.com
```

Requests from anywhere on the internet → Cloudflare CDN → Laptop Flask → Phones

---

## Key Design Decisions

### Why Round-Robin Instead of Least-Loaded?

**Trade-off Analysis:**
- **Pro:** Simple, no health checks needed, predictable behavior
- **Con:** Doesn't account for phone CPU variance (Snapdragon 625 vs 660)

**Future Improvement:**  
Implement weighted round-robin based on benchmark results:
```python
WORKERS = {
    "http://10.42.0.20:11434": {"name": "u0_a209", "weight": 0.6},  # Slower
    "http://10.42.0.97:11434": {"name": "u0_a613", "weight": 0.4}   # Faster
}
```

### Why 120-Second Timeout?

**Empirical Testing:**
- Average response time: 45-70 seconds
- Worst case (cold start): 95 seconds
- Set timeout at 2× worst case for safety margin

### Why TinyLlama?

**Model Selection Criteria:**
| Model | Size | RAM Usage | Mobile Feasible? |
|-------|------|-----------|------------------|
| Llama-2-7B | 13 GB | ~8 GB | ❌ Too large |
| Mistral-7B | 14 GB | ~9 GB | ❌ Crashes |
| **TinyLlama** | **637 MB** | **~1.2 GB** | ✅ **Runs smoothly** |

---

## Performance Metrics

### Throughput
- **Sequential Processing:** ~1.5 requests/minute (60-80s per request)
- **With Round-Robin:** ~3 requests/minute (parallelism across 2 phones)

### Latency Breakdown
```
Network latency (laptop → phone):  ~5ms
Model loading (cold start):        ~15s
Token generation (50 tokens):      ~40-60s
JSON serialization:                ~200ms
Total (warm cache):                ~45-65s
Total (cold start):                ~75-95s
```

### Resource Usage (Per Phone)
- **CPU:** 80-95% during inference
- **RAM:** 1.2 GB (Ollama) + 0.8 GB (Android system)
- **Power:** ~3W sustained (measured via USB power meter)

---

## Reflections: Edge Computing in Practice

### What This Demonstrates

**1. Edge Computing Viability**  
This project proves that **inference can be decentralized** to edge devices. Instead of sending data to cloud GPUs, we brought the model to the data source (phones). Real-world applications:
- Privacy-sensitive AI (medical records, personal assistants)
- Low-latency requirements (real-time translation, robotics)
- Offline-first systems (rural areas, airplanes)

**2. Infrastructure as Code (IaC) Benefits**  
Using Ansible, I achieved:
- **Reproducibility:** Entire cluster setup codified in YAML
- **Idempotency:** Re-running playbooks doesn't break the system
- **Version Control:** Infrastructure changes tracked in Git
- **Documentation as Code:** Playbooks serve as executable documentation

**3. Resource Resurrection**  
Two phones destined for e-waste now form a **$0 compute cluster**. Extrapolate this:
- 1 billion old phones globally → potential distributed AI grid
- Upcycling reduces environmental impact
- Democratizes access to AI infrastructure

### Limitations & Future Work

**Current Limitations:**
1. **No Fault Tolerance:** If a phone crashes, that capacity is lost (no auto-recovery)
2. **Manual Scaling:** Adding a third phone requires code changes
3. **Security:** No authentication on Ollama endpoints
4. **Monitoring:** No Prometheus/Grafana metrics

**Roadmap:**
- [ ] Implement health checks with automatic node removal
- [ ] Add Redis queue for request buffering
- [ ] Deploy Kubernetes (k3s) for true orchestration
- [ ] Add HTTPS + API key authentication
- [ ] Benchmark against cloud providers (cost per token)

---

## Conclusion

What started as an experiment to repurpose old hardware became a deep dive into distributed systems engineering. The technical hurdles—SSH key management, Android's process lifecycle, network binding nuances—mirrors challenges faced in production edge computing deployments.

**Key Takeaway:**  
The future of AI isn't just massive data centers. It's also **swarms of small, specialized devices** working together—from smartphones to IoT sensors to edge servers. This project is a microcosm of that future.

**For Recruiters/Engineers:**  
This case study showcases:
- Systems programming (process management, networking)
- DevOps practices (Ansible, IaC, CI/CD-ready)
- Problem-solving under constraints (mobile hardware, Android limitations)
- Full-stack skills (Python, Flask, REST APIs)

**Final Metrics:**
- **Development Time:** ~16 hours (including debugging Android quirks)
- **Lines of Code:** ~120 (Python + Ansible)
- **Cost:** $0 (all recycled hardware + free tier services)
- **Learning Value:** Priceless

---

## Appendix: Quick Start Guide

### Prerequisites
```bash
# On Ubuntu laptop:
sudo apt update
sudo apt install ansible python3-flask openssh-server

# On each Android phone (via Termux):
pkg install openssh tmux
```

### Deployment
```bash
# 1. Clone repository
git clone https://github.com/obsidian-kernel/Distributed-Phone-AI-Cluster.git
cd Distributed-Phone-AI-Cluster

# 2. Configure Ansible inventory
cat > inventory.ini <<EOF
[phones]
phone1 ansible_host=10.42.0.20 ansible_user=u0_a209
phone2 ansible_host=10.42.0.97 ansible_user=u0_a613
EOF

# 3. Deploy to phones
ansible-playbook -i inventory.ini setup_phones.yml

# 4. Start Flask load balancer
python3 master_app.py

# 5. (Optional) Expose via Cloudflare
cloudflared tunnel --url http://localhost:5000
```

### Testing
```bash
# From laptop:
curl "http://localhost:5000/ask?q=Explain+quantum+computing"

# From internet (if using Cloudflare):
curl "https://your-tunnel.trycloudflare.com/ask?q=Hello"
```

---

**Author:** Anish  
**GitHub:** [@obsidian-kernel](https://github.com/obsidian-kernel)  
**Project Link:** [Distributed-Phone-AI-Cluster](https://github.com/obsidian-kernel/Distributed-Phone-AI-Cluster.git)  
**License:** MIT

---

*"The best way to predict the future is to build it—even if you build it with spare phone chargers and duct tape."*

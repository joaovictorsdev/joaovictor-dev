# joaovictor-# 🔐 Portfólio — Cibersegurança & Python

Projetos práticos de segurança ofensiva e defensiva desenvolvidos em Python.
Cada projeto é funcional, documentado e independente.

---

## 🛠️ Projetos

### 1. [WebScan](./webscan) — Scanner de Vulnerabilidades Web
> Detecta XSS, SQL Injection e headers de segurança ausentes em aplicações web.

**Técnicas:** XSS Refletido, Error-Based SQLi, Security Headers, Cookie Flags  
**Stack:** Python, Requests, BeautifulSoup, Flask  
**Interface:** Terminal + Dashboard web

```bash
pip install -r webscan/requirements.txt
python webscan/main.py -u http://alvo.com
python webscan/dashboard.py  # http://localhost:5000
```

---

### 2. [NetAnalyzer](./netanalyzer) — Analisador de Pacotes de Rede
> Captura e decodifica tráfego TCP/UDP/ICMP/DNS/HTTP em tempo real com gráficos ao vivo.

**Técnicas:** Packet Sniffing, Protocol Decoding, BPF Filters, Shannon Entropy  
**Stack:** Python, Scapy, Flask, Chart.js  
**Interface:** Terminal colorido + Dashboard web

```bash
pip install -r netanalyzer/requirements.txt
sudo python netanalyzer/main.py -i eth0 -f "udp port 53"
sudo python netanalyzer/dashboard.py  # http://localhost:5001
```

---

### 3. [NetGuard IDS](./ids) — Sistema de Detecção de Intrusões
> Monitora tráfego de rede e gera alertas em tempo real para 5 categorias de ataque.

**Detecta:** Port Scan, Brute Force SSH/FTP/RDP, Ping Flood, DNS Tunneling/DGA, Portas Críticas  
**Stack:** Python, Scapy, Flask  
**Interface:** Terminal + Dashboard web com feed ao vivo

```bash
pip install -r ids/requirements.txt
sudo python ids/main.py
sudo python ids/dashboard.py  # http://localhost:5002
```

---

### 4. [MalwareDetector](./malwaredetector) — Detector de Malware por Análise Estática
> Analisa arquivos sem executá-los usando 5 módulos independentes de detecção.

**Módulos:** Hash MD5/SHA256, Strings suspeitas (180+ padrões), Entropia de Shannon, Disfarce de extensão, Macros VBA Office  
**Stack:** Python, Flask  
**Interface:** Terminal + Dashboard web com upload de arquivos

```bash
pip install -r malwaredetector/requirements.txt
python malwaredetector/main.py arquivo.exe
python malwaredetector/dashboard.py  # http://localhost:5003
```

---

## 📚 Conceitos aplicados

| Área | Conceitos |
|------|-----------|
| **Análise de rede** | Packet sniffing, BPF filters, decodificação de protocolos (TCP/UDP/ICMP/DNS/HTTP), entropia de tráfego |
| **Segurança web** | OWASP Top 10, XSS refletido, SQL Injection, headers HTTP de segurança, flags de cookie |
| **Detecção de intrusão** | Janela deslizante, rate limiting, anomalia estatística, MITRE ATT&CK |
| **Análise de malware** | Análise estática, magic bytes, entropia de Shannon, strings em binários, OLE/OOXML |
| **Desenvolvimento** | Arquitetura modular, padrão Strategy, threading, REST API, Flask |

---

## ⚙️ Requisitos gerais

- Python 3.10+
- Scapy requer execução com **sudo** (captura de pacotes RAW)
- Testado em Ubuntu 22.04 / Debian 12

---

## ⚠️ Aviso legal

Todos os projetos são desenvolvidos para fins **educacionais e de estudo**.  
Use apenas em ambientes autorizados ou laboratórios controlados.  
O uso não autorizado contra sistemas de terceiros é crime — Lei nº 12.737/2012 (Lei Carolina Dieckmann).

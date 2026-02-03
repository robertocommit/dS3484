# dS3484 Quick Reference Card

## 🚀 Setup Rapido (5 minuti)

### 1️⃣ Connessione Iniziale
```bash
# Hardware
Mac ──USB + Ethernet──> dS3484

# Software
dScript > Open > examples/dS3484_base.dscript
```

### 2️⃣ Firmware Config (Locale)
```dscript
function Init() 
    System_IP = "192.168.0.123"
    System_Gateway = "0.0.0.0"
    System_EnablePW = 0
endfunction
```
→ Compile → Upload → Power Cycle (60s)  
→ Commenta `Init()` → Ricompila

### 3️⃣ Mac Config
```bash
sudo ifconfig en4 192.168.0.10 netmask 255.255.255.0
ping 192.168.0.123
```

### 4️⃣ Accesso Web (USB collegato!)
```
http://192.168.0.123/_config.htm
```

### 5️⃣ Config Router
In `_config` → Network:
- IP: `192.168.1.123`
- Gateway: `192.168.1.1`
- DNS: `192.168.1.1`
- Enable _pw.htm: ☐ OFF

Save → Ricollega al router

### 6️⃣ Accesso da Rete
```
http://192.168.1.123/index.htm
```

---

## 🔧 Comandi Essenziali

```bash
# Setup Mac IP
sudo ifconfig en4 192.168.0.10 netmask 255.255.255.0

# Cleanup Mac IP
sudo ifconfig en4 delete 192.168.0.10

# Test connessione
ping -c 4 192.168.0.123

# Test HTTP
curl http://192.168.0.123/index.htm

# Debug ARP
arp -an | grep 192.168.0.123

# Monitor traffico
sudo tcpdump -i en4 host 192.168.0.123
```

---

## 🐛 Troubleshooting One-Liners

| Problema | Soluzione |
|----------|-----------|
| Ping timeout | `arp -a \| grep incomplete` → Ricarica firmware con `Init()` attiva |
| "Permission denied" | USB collegato? `System_EnablePW = 0`? |
| Variabili si resettano | Commenta `Init()` dopo primo upload |
| Gateway sbagliato | Locale: `0.0.0.0`, Router: `192.168.1.1` |
| Interfaccia Mac sbagliata | `arp -a` mostra su quale `en` appare la scheda |

---

## 📋 Checklist Pre-Deploy

**Setup Iniziale**
- [ ] USB + Ethernet collegati
- [ ] Firmware caricato (Init NON commentata)
- [ ] Power cycle 60s
- [ ] Init commentata e ricompilato
- [ ] Mac IP configurato
- [ ] Ping OK
- [ ] `_config.htm` accessibile

**Migrazione Router**
- [ ] Gateway/DNS configurati da web
- [ ] `Enable _pw.htm` OFF
- [ ] Saved & rebooted
- [ ] Cavo spostato al router
- [ ] Ping da rete router OK
- [ ] `index.htm` accessibile

---

## 🌐 Configurazioni di Rete

### Connessione Diretta
```
Mac:      192.168.0.10/24
Scheda:   192.168.0.123/24
Gateway:  0.0.0.0
DNS:      0.0.0.0
```

### Connessione Router
```
Router:   192.168.1.1/24
Scheda:   192.168.1.123/24
Gateway:  192.168.1.1
DNS:      192.168.1.1
```

---

## 🔗 Link Utili

- Manuale: https://www.robot-electronics.co.uk/files/ds3484.pdf
- Firmware: https://www.robot-electronics.co.uk/files/ds3484.zip
- dScript: https://www.robot-electronics.co.uk/downloads.html

---

**Versione**: 1.0 | **Data**: 2026-02-03

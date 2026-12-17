# Lab 02: Building a Secure 2-Tier Web Application on Azure

A hands-on lab: I built a web tier and a private database tier in one Azure virtual network, then found and fixed a network fault that stopped the two servers from talking.

**Security goal:** the database server has no public IP, so the internet has no direct path to it.

## 🎥 Video Walkthrough
[▶️ Watch the walkthrough on Loom](https://www.loom.com/share/b0554f2eb69346408220014a7a0b5a0a)

## 📐 Architecture

```mermaid
flowchart LR
    PC["Admin laptop<br/>PowerShell + SSH key"] -->|"SSH 22"| WEB
    NET["Internet"] -.->|"no public IP: no direct path"| DB

    subgraph RG["rg-lab02sh · West US 3"]
        subgraph VNET["vnet-westus3-1"]
            subgraph S1["snet-westus3-1 · 172.16.0.0/24"]
                WEB["vm-web-01<br/>Ubuntu 24.04 · nginx<br/>172.16.0.4 · public IP"]
            end
            subgraph S2["snet-db · 172.16.1.0/24"]
                DB["vm-db-01<br/>Ubuntu 24.04<br/>172.16.1.4 · no public IP"]
            end
        end
    end

    WEB -->|"ping 4/4, 0% loss"| DB

    classDef web fill:#E6F1FB,stroke:#0078D4,color:#0C2D48
    classDef db fill:#E3F4EF,stroke:#0F7B6C,color:#0B3B33
    class WEB web
    class DB db
```

Solid lines are tested connections. The dotted line shows that the internet has no direct path to the database server.

| Resource | Name | Configuration |
|---|---|---|
| Resource group | `rg-lab02sh` | West US 3, Zone 1 |
| Virtual network | `vnet-westus3-1` | Holds both subnets |
| Web subnet | `snet-westus3-1` | 172.16.0.0/24 |
| Database subnet | `snet-db` | 172.16.1.0/24 |
| Web VM | `vm-web-01` | Ubuntu 24.04 LTS, nginx, private IP 172.16.0.4, public IP |
| Database VM | `vm-db-01` | Ubuntu 24.04 LTS, private IP 172.16.1.4, **no public IP** |

**Scope:** this lab covers the network and servers. No database engine was installed on `vm-db-01`.

## 🔐 Security Design
- **Private database tier.** `vm-db-01` was created with no public IP and no public inbound ports.
- **Separate subnets.** Each tier has its own subnet, so each can have its own rules.
- **SSH keys, not passwords.** Both VMs use SSH key sign-in.

## 🛠️ Build Steps
1. Created `vm-web-01` in `rg-lab02sh` with SSH key sign-in
2. Connected from PowerShell over SSH, updated Ubuntu and installed nginx
3. Added `snet-db` (172.16.1.0/24) to the same virtual network as the web server
4. Created `vm-db-01` in `snet-db` with no public IP
5. Tested the private connection from `vm-web-01`

## ✅ Validation

| # | Test | Expected | Result |
|---|---|---|---|
| 1 | nginx service on `vm-web-01` | Active (running) | ✅ Pass |
| 2 | `vm-web-01` → `vm-db-01` over private IP | Replies received | ✅ Pass: 4 of 4, 0% packet loss |

```text
azureuser@vm-web-01:~$ ping -c 4 172.16.1.4
4 packets transmitted, 4 received, 0% packet loss
```

## 🔎 Troubleshooting: the servers couldn't talk

```mermaid
flowchart LR
    A["Ping failed<br/>100% packet loss"] --> B["Listed VM addresses<br/>both were 172.16.0.4"]
    B --> C["Root cause<br/>2 separate virtual networks"]
    C --> D["Rebuilt vm-db-01<br/>in the web server's network"]
    D --> E["Ping passed<br/>0% packet loss"]
```

| Step | What I found |
|---|---|
| **Symptom** | `vm-web-01` could not reach the database server |
| **Clue** | `az vm list-ip-addresses -o table` showed the same private IP on both VMs |
| **Root cause** | The Create VM wizard defaulted to a **new** virtual network, so the VMs were isolated from each other |
| **Why not peering** | The two networks used overlapping address ranges, which Azure can't peer |
| **Fix** | Added `snet-db` to the web server's network and rebuilt `vm-db-01` there |

## 💡 What I Learned
- Create the virtual network and every subnet **before** any VM.
- In the Create VM wizard, check that the virtual network field doesn't say "(new)".
- Two VMs with the same private IP are a sign that they're in different networks.

Bare-Metal Cyber Range: Proxmox Virtualization Environment

專案概述 (Project Overview)

本專案旨在使用閒置的企業級硬體 (iMac 2011, Intel Core i5/i7) 建置一個本地端的虛擬化滲透測試實驗室 (Cyber Range)。

該環境運行 Proxmox VE (Type-1 Hypervisor)，並模擬真實的紅隊/藍隊攻防場景。此基礎建設不依賴雲端服務，旨在強化對實體網路層、虛擬交換器 (vSwitch) 及網路隔離 (Network Segmentation) 的理解。

網路架構 (Network Topology) - Phase 1

目前的架構採用 Bridged Mode (橋接模式)，以利於初始套件更新與環境部署。

graph TD
    ISP((Campus ISP / Internet)) -->|Wall Jack| Switch[TP-Link TL-SG105 Switch]
    
    subgraph "Physical Layer"
        Switch -->|Ethernet| Desktop[Windows Desktop]
        Switch -->|Ethernet| iMac[iMac Server (Proxmox Host)]
    end

    subgraph "Proxmox Virtual Environment"
        iMac -->|vmbr0 Bridge| Kali[Kali Linux (Attacker)]
        iMac -->|vmbr0 Bridge| Ubuntu[Ubuntu Server (Target)]
    end

    style Desktop fill:#f9f,stroke:#333,stroke-width:2px
    style iMac fill:#bbf,stroke:#333,stroke-width:2px


技術挑戰與解決方案 (Troubleshooting Log)

在部署過程中，遇到了一個關鍵的網路層衝突，導致管理介面無法存取。以下是詳細的故障排除報告：

問題描述 (Incident)

症狀： Proxmox 伺服器已設定靜態 IP (192.168.100.200)，但控制端 Desktop 無法存取 Web GUI (Port 8006)。Ping 測試顯示 "Destination Host Unreachable" (100% Packet Loss)。

根本原因 (Root Cause)：

IP 衝突： Desktop 的乙太網卡 (Killer E2400) 設定為 DHCP，自動從上游 ISP 獲取了公網 IP (100.70.x.x)。

子網域不匹配： 伺服器位於 Private Subnet (192.168.100.0/24)，而 Desktop 位於 Public Subnet，導致 Layer 3 路由失敗。

解決方案 (Resolution)

為了在不觸發校園網路安全警報的情況下建立連線，實施了以下修復：

實體隔離驗證： 使用 TP-Link Switch 建立獨立的 Layer 2 廣播域。

強制靜態 IP (Static IP Enforcement)： 將 Desktop 的 IPv4 設定強制更改為 192.168.100.10，子網路遮罩 255.255.255.0。

雙宿主網路 (Dual-Homing)： 配置 Desktop 同時使用 Wi-Fi (存取網際網路) 與 Ethernet (存取 Lab)，成功實現帶外管理 (OOB Management)。

環境配置 (Configuration)

硬體規格 (Hardware)

Host: iMac (Mid-2011)

CPU: Intel Core i5/i7 (Sandy Bridge)

RAM: 16GB DDR3

Storage: 1TB HDD

Network: TP-Link 5-Port Gigabit Switch

虛擬機清單 (Virtual Machines)

VM ID

OS

Role

Specs

Status

100

Kali Linux 2024.x

Red Team / Attacker

2 vCPU, 4GB RAM

🟢 Active

101

Ubuntu Server 24.04

Blue Team / Target

1 vCPU, 2GB RAM

🟢 Active

下一階段計畫 (Roadmap)

[ ] Phase 2: 實施網路隔離 (Air-Gapping)。建立內部虛擬交換器 (vmbr1)，斷開靶場與外部網際網路的連接，以符合 OPSEC 安全標準。

[ ] Phase 3: 部署 Docker 容器化漏洞環境 (DVWA, Juice Shop)。

[ ] Phase 4: 自動化攻擊腳本撰寫 (Python/Bash)。

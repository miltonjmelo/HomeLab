# 🏠 HomeLab

Ambiente de laboratório utilizado para **estudos, pesquisas e validação de tecnologias** relacionadas à Infraestrutura, Administração de Sistemas, Cibersegurança, Redes e Pentest.

O ambiente permite a criação de cenários controlados para testes de segurança, administração de sistemas, virtualização, redes, VPN, hardening, análise de vulnerabilidades e desenvolvimento de laboratórios de segurança.

---

## 📋 Índice

* [Arquitetura](#-arquitetura)
* [Host Principal](#-host-principal)
* [Virtualização](#-virtualização)
* [Kali Linux](#-kali-linux)
* [Servidor Proxmox](#-servidor-proxmox)
* [Máquinas Virtuais](#-máquinas-virtuais)
* [Oracle Cloud](#-oracle-cloud)
* [VPN e Acesso Remoto](#-vpn-e-acesso-remoto)
* [Cenários de Teste](#-cenários-de-teste)
* [Objetivos](#-objetivos)
* [Segurança e Isolamento](#-segurança-e-isolamento)

---

# 🏗️ Arquitetura

O HomeLab é composto atualmente por:

* 💻 **Dell G15 5530** — Windows 11 Pro + VirtualBox
* 🖥️ **HP ProLiant ML150 G6** — Proxmox VE
* ☁️ **Oracle Cloud** — VM Ubuntu Server para VPN e acesso remoto
* 🔐 **VPN** — Conectividade segura entre a infraestrutura externa e o laboratório
* 🧪 **Ambiente de Pentest** — Kali Linux e Windows vulnerável
* 🐧 **Infraestrutura Linux/Unix** — Ubuntu Server e FreeBSD

### Visão geral

```mermaid
flowchart TB
    Internet((Internet))

    Internet --> Oracle["☁️ Oracle Cloud<br/>Ubuntu Server<br/>VPN"]

    Oracle -->|VPN| HomeLab["🏠 Rede HomeLab"]

    HomeLab --> Dell["💻 Dell G15 5530<br/>Windows 11 Pro<br/>VirtualBox"]

    HomeLab --> HP["🖥️ HP ProLiant ML150 G6<br/>Proxmox VE"]

    Dell --> KaliVB["Kali Linux<br/>Pentest"]

    HP --> FreeBSD["FreeBSD 15"]
    HP --> Win10["Windows 10<br/>Vulnerável"]
    HP --> Kali["Kali Linux"]
    HP --> Ubuntu["Ubuntu Server<br/>Infraestrutura"]
    HP --> UbuntuVPN["Ubuntu Server<br/>VPN"]
```

---

# 💻 Host Principal

| Item                    | Especificação               |
| ----------------------- | --------------------------- |
| **Equipamento**         | Dell G15 5530               |
| **Sistema Operacional** | Windows 11 Pro              |
| **Versão**              | 10.0.26200                  |
| **Arquitetura**         | x64                         |
| **Processador**         | Intel Core i7 — 13ª Geração |
| **Memória RAM**         | 32 GB                       |
| **BIOS**                | Dell 1.31.0                 |

---

# 🖥️ Virtualização

O host principal utiliza **VirtualBox** para execução de máquinas virtuais destinadas principalmente a estudos de segurança e desenvolvimento de laboratórios.

| Plataforma     | Utilização                            |
| -------------- | ------------------------------------- |
| **VirtualBox** | Virtualização no Dell G15             |
| **Proxmox VE** | Virtualização no HP ProLiant ML150 G6 |

---

# 🐉 Kali Linux

Máquina virtual utilizada para **Pentest, análise de vulnerabilidades e pesquisa em segurança da informação**.

| Recurso                 | Configuração                    |
| ----------------------- | ------------------------------- |
| **Sistema Operacional** | Kali Linux                      |
| **Memória RAM**         | 6 GB                            |
| **Finalidade**          | Pentest e Pesquisa em Segurança |

### 🛠️ Principais ferramentas

* OpenVAS — Gerenciamento de Vulnerabilidades
* Nessus Essentials
* Nmap
* Burp Suite
* Metasploit Framework
* SQLMap
* Gobuster
* Hydra
* John the Ripper

---

# 🖥️ Servidor Proxmox

Servidor físico dedicado à virtualização dos ambientes de laboratório.

## Hardware

| Item              | Especificação            |
| ----------------- | ------------------------ |
| **Equipamento**   | HP ProLiant ML150 G6     |
| **Plataforma**    | Proxmox VE               |
| **Memória RAM**   | 49 GB                    |
| **Armazenamento** | 2 TB                     |
| **RAID**          | RAID 5                   |
| **Finalidade**    | Virtualização do HomeLab |

O servidor Proxmox concentra máquinas virtuais destinadas a infraestrutura, administração de sistemas, redes, segurança e testes de vulnerabilidades.

---

# 🧪 Máquinas Virtuais

## FreeBSD 15

Servidor destinado a estudos e testes relacionados ao ecossistema FreeBSD.

| Item           | Configuração                      |
| -------------- | --------------------------------- |
| **Sistema**    | FreeBSD 15                        |
| **Plataforma** | Proxmox VE                        |
| **Finalidade** | Infraestrutura, Redes e Segurança |

Principais áreas de estudo:

* Administração de sistemas
* Serviços de rede
* Firewall
* Segurança
* Monitoramento
* Servidores
* Hardening

---

## 🪟 Windows 10 Vulnerável

Máquina virtual destinada exclusivamente a **laboratórios de Pentest e exploração controlada**.

| Item           | Configuração           |
| -------------- | ---------------------- |
| **Sistema**    | Windows 10             |
| **Plataforma** | Proxmox VE             |
| **Finalidade** | Laboratório de Pentest |

Utilizada para:

* Análise de vulnerabilidades
* Exploração controlada
* Testes de ferramentas de segurança
* Simulação de ataques
* Análise pós-exploração
* Hardening após exploração

> ⚠️ Esta máquina faz parte de um ambiente de laboratório controlado e não deve ser utilizada como sistema de produção.

---

## 🐉 Kali Linux

Máquina virtual dedicada a atividades de **Pentest e Cibersegurança**.

| Item           | Configuração             |
| -------------- | ------------------------ |
| **Sistema**    | Kali Linux               |
| **Plataforma** | Proxmox VE               |
| **Finalidade** | Pentest e Cibersegurança |

Utilizada como estação de testes contra os sistemas vulneráveis e serviços disponibilizados no laboratório.

---

## 🐧 Ubuntu Server — Infraestrutura

Servidor Ubuntu utilizado para estudos de infraestrutura Linux e serviços de rede.

| Item           | Configuração                               |
| -------------- | ------------------------------------------ |
| **Sistema**    | Ubuntu Server                              |
| **Plataforma** | Proxmox VE                                 |
| **Finalidade** | Infraestrutura e Administração de Sistemas |

Possíveis utilizações:

* Serviços Linux
* Automação
* Administração de servidores
* Serviços de rede
* Testes de infraestrutura
* Laboratórios de segurança

---

## 🔐 Ubuntu Server — VPN

Servidor Ubuntu dedicado a estudos e implementação de infraestrutura de VPN.

| Item           | Configuração        |
| -------------- | ------------------- |
| **Sistema**    | Ubuntu Server       |
| **Plataforma** | Proxmox VE          |
| **Finalidade** | VPN e Acesso Remoto |

Utilizado para estudos de:

* VPN
* WireGuard
* Roteamento
* Firewall
* Acesso remoto
* Comunicação entre redes

---

# ☁️ Oracle Cloud

O HomeLab possui uma máquina virtual hospedada na **Oracle Cloud**, utilizada como ponto externo de conectividade com a infraestrutura local.

## VM Oracle Cloud

| Item                    | Configuração             |
| ----------------------- | ------------------------ |
| **Plataforma**          | Oracle Cloud             |
| **Sistema Operacional** | Ubuntu Server            |
| **Função**              | VPN / Acesso Remoto      |
| **Conectividade**       | Internet → VPN → HomeLab |

A VM atua como endpoint externo da infraestrutura VPN, permitindo estabelecer uma conexão segura com o ambiente interno do HomeLab.

---

# 🔐 VPN e Acesso Remoto

A infraestrutura utiliza uma VPN para permitir acesso remoto aos recursos do laboratório.

```text
┌──────────────────────┐
│      Internet        │
└──────────┬───────────┘
           │
           ▼
┌──────────────────────┐
│    Oracle Cloud      │
│    Ubuntu Server     │
│        VPN           │
└──────────┬───────────┘
           │
           │ Túnel VPN
           ▼
┌──────────────────────┐
│      HomeLab         │
│    Rede Interna      │
└──────────┬───────────┘
           │
     ┌─────┴─────┐
     │           │
     ▼           ▼
┌─────────┐ ┌──────────────┐
│  Dell   │ │   Proxmox    │
│ G15 5530│ │ HP ML150 G6  │
└─────────┘ └───────┬──────┘
                    │
        ┌───────────┼────────────┐
        │           │            │
        ▼           ▼            ▼
    FreeBSD     Windows 10    Kali Linux
        │        Vulnerável
        │
        ├── Ubuntu Server
        │
        └── Ubuntu Server VPN
```

A VPN possibilita:

* Acesso remoto ao laboratório
* Administração do Proxmox
* Acesso às máquinas virtuais
* Administração dos servidores
* Testes de rede
* Estudos de roteamento
* Testes de firewall
* Simulação de cenários corporativos

---

# 🧪 Cenários de Teste

## Pentest

```text
┌────────────────┐
│   Kali Linux   │
│   Pentest      │
└───────┬────────┘
        │
        │ Testes controlados
        ▼
┌────────────────────┐
│ Windows 10         │
│ Vulnerável         │
└─────────┬──────────┘
          │
          ▼
┌────────────────────┐
│ Serviços / Apps    │
│ Vulneráveis        │
└────────────────────┘
```

## Infraestrutura

```text
                    Proxmox VE
                        │
        ┌───────────────┼───────────────┐
        │               │               │
        ▼               ▼               ▼
   FreeBSD 15      Ubuntu Server    Kali Linux
        │               │               │
        │               │               │
        └───────────────┼───────────────┘
                        │
                        ▼
                 Windows 10
                  Vulnerável
```

---

# 🎯 Objetivos

O HomeLab tem como principais objetivos:

* 🔐 Estudos de Cibersegurança
* 🧪 Laboratórios de Pentest
* 🔎 Testes de Vulnerabilidades
* 💻 Administração de Sistemas
* 🌐 Análise e Segurança de Redes
* 🖥️ Virtualização
* 🔒 Estudos de VPN e Roteamento
* 🛡️ Hardening de Sistemas
* 🔥 Testes de Firewall
* 🐧 Administração Linux
* 👹 Administração FreeBSD
* 🪟 Segurança Windows
* ⚙️ Automação e Infraestrutura
* 🧰 Validação de ferramentas de segurança
* 🎯 Simulação de Ataques Controlados
* 📝 Desenvolvimento de Write-ups Técnicos

---

# 🛡️ Segurança e Isolamento

O HomeLab foi desenvolvido para permitir a realização de **testes de segurança em ambiente controlado**, evitando impactos sobre sistemas de produção ou terceiros.

As máquinas vulneráveis e os testes de exploração são destinados exclusivamente a:

* Estudos
* Pesquisa
* Treinamento
* Validação de ferramentas
* Desenvolvimento de técnicas de segurança
* Simulação de ambientes corporativos

> ⚠️ **Aviso:** todo teste de segurança deve ser realizado somente em sistemas próprios ou com autorização explícita do responsável pelo ambiente.

---

# 📚 Tecnologias Estudadas

| Categoria          | Tecnologias                                         |
| ------------------ | --------------------------------------------------- |
| **Virtualização**  | Proxmox VE, VirtualBox                              |
| **Sistemas**       | Windows, Linux, FreeBSD                             |
| **Segurança**      | Kali Linux, Metasploit, Burp Suite, Nessus, OpenVAS |
| **Pentest**        | Nmap, SQLMap, Gobuster, Hydra, John the Ripper      |
| **Redes**          | TCP/IP, Routing, Firewall, VPN                      |
| **VPN**            | WireGuard                                           |
| **Cloud**          | Oracle Cloud                                        |
| **Infraestrutura** | Linux Server, FreeBSD, Windows Server/Client        |
| **Hardening**      | Windows, Linux, FreeBSD                             |

---

## 📌 Status

> 🚧 **HomeLab em evolução**
>
> Novos servidores, máquinas virtuais, serviços e cenários de segurança serão adicionados conforme a evolução do laboratório.

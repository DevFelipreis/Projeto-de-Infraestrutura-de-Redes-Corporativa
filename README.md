# 🌐 Projeto de Infraestrutura de Redes Corporativa

![Badge Status](https://img.shields.io/badge/Status-Concluído-00e6bc?style=flat-square)
![Badge Área](https://img.shields.io/badge/Área-Infraestrutura_%26_Redes-1e1e1e?style=flat-square)
![Badge Programa](https://img.shields.io/badge/Programa-Potência_Tech_%7C_iFood-red?style=flat-square)

> **Resumo do Projeto:** Planejamento completo de infraestrutura física e lógica para um ambiente corporativo de **15 estações de trabalho** voltadas para design gráfico, edição de vídeo, desenvolvimento web, marketing e administração. Projeto desenvolvido como avaliação prática de **Fundamentos de Redes de Computadores**.

---

## 📋 1. Análise de Necessidades & Hardware

### 💻 Estações de Trabalho (15 Unidades)
Dimensionamento de hardware focado em alta performance para renderização, compilação e multitarefas pesadas:

| Componente | Especificação Técnica | Finalidade |
| :--- | :--- | :--- |
| **Processador** | Intel Core i9 ou AMD Ryzen 9 | Desempenho excepcional em tarefas *multi-core* |
| **Placa-mãe** | Compatível com suporte a **PCIe Gen4** | Maior largura de banda para GPU e armazenamento |
| **Memória RAM** | 32 GB a 64 GB DDR4 ($\ge 3200\text{ MHz}$) | Multitarefas e manipulação de arquivos pesados |
| **Armazenamento** | SSD NVMe de 1 TB | Inicialização rápida do SO e carregamento ágil de softwares |
| **Placa de Vídeo (GPU)** | NVIDIA GeForce RTX ou AMD Radeon RX | Aceleração gráfica para design e edição de vídeo |
| **Fonte de Alimentação** | $\ge 750\text{W}$ (Certificação de alta qualidade) | Estabilidade energética para componentes de alto consumo |
| **Interface de Rede** | Placa de rede Gigabit Ethernet integrada | Conectividade cabeada de alta velocidade ($1\text{ Gbps}$) |

### 🗄️ Armazenamento Centralizado & Redundância
* **Servidor de Arquivos:** Capacidade mínima de **5 TB** com arquitetura escalável para futuras expansões.
* **Tecnologia RAID (*Redundant Array of Independent Disks*):** Implementação de arranjo de discos para garantir redundância, tolerância a falhas e integridade dos dados corporativos.

### 🌍 Conectividade & Acesso à Internet
* **Link de Alta Velocidade com Failover:** Contratação de conexões redundantes com **provedores distintos** (diversidade de rotas/operadoras), assegurando a continuidade das operações caso um dos links sofra queda.

---

## 🏗️ 2. Topologia e Planejamento da Rede

A infraestrutura foi setorizada em quatro ambientes físicos interligados a um **Rack Principal** centralizado:

```mermaid
flowchart TD
    ISP[("🌐 Provedores de Internet\n(Links Redundantes)")] --> FW["🛡️ Roteador / Firewall"]
    FW --> SW_MAIN["🔀 Switch Principal (Core)"]
    FW --> SW_WIFI["📡 Switch / Controladora Wi-Fi"]

    subgraph RACK ["🗄️ Rack Central"]
        FW
        SW_MAIN
        SW_WIFI
    end

    SW_MAIN --> SRV["🖥️ Sala do Servidor\n(File Server 5TB+ RAID)"]
    SW_MAIN --> SW_REUNIAO["🔀 Switch Sala de Reuniões"]
    SW_MAIN --> SW_PRINCIPAL["🔀 Switch Sala Principal"]
    SW_MAIN --> SW_RECEPCAO["🔀 Switch Recepção"]

    subgraph S1 ["🏢 Sala de Reuniões"]
        SW_REUNIAO --- PC_R["💻 1x PC Alta Performance"]
        SW_REUNIAO --- CONF["📹 Videoconferência & Projetor"]
    end

    subgraph S2 ["🏢 Sala Principal"]
        SW_PRINCIPAL --- PC_P["💻 13x PCs Alta Performance"]
        SW_PRINCIPAL --- IMP_P["🖨️ Impressora de Rede"]
    end

    subgraph S3 ["🏢 Recepção"]
        SW_RECEPCAO --- PC_REC["💻 1x PC Média Performance"]
        SW_RECEPCAO --- IMP_REC["🖨️ Impressora Recepção"]
    end

    SW_WIFI -.-> AP1(("📶 AP Reuniões"))
    SW_WIFI -.-> AP2(("📶 AP Sala Principal"))
    SW_WIFI -.-> AP3(("📶 AP Recepção"))
    SW_WIFI -.-> AP4(("📶 AP Servidor"))
```

### Distribuição por Setor
* **Sala Principal:** 13 computadores de alta performance + impressora de rede conectados via switch dedicado.
* **Sala de Reuniões:** 1 computador de alta performance, sistema de videoconferência (monitores/webcam) e projetor conectados via switch local.
* **Recepção:** 1 computador de média performance + impressora conectados via switch local.
* **Sala do Servidor:** Servidor de arquivos dedicado ligado diretamente ao *Switch Principal* do rack.
* **Cobertura Wireless:** Pontos de acesso (*Access Points*) distribuídos estrategicamente nos ambientes e gerenciados pelo *Switch de Rede Sem Fio*.

---

## 🔢 3. Endereçamento IP & Protocolos

* **Atribuição Dinâmica:** Servidor **DHCP** ativo para gerenciamento automatizado de endereços na rede local.
* **Escopo de Rede (LAN):** `192.168.1.10` até `192.168.1.254` *(reservando os IPs iniciais `.1` a `.9` para gateway/roteador, switches gerenciáveis, servidor de arquivos e impressoras)*.

---

## 🔒 4. Segurança da Informação & Políticas de Acesso

* **Proteção de Perímetro (Firewall):** Regras configuradas para bloqueio de tráfego externo não autorizado e monitoramento contínuo contra ameaças.
* **Controle de Acesso (ACL & Permissões):** Restrição de acesso a diretórios sensíveis no servidor de arquivos baseada em perfil e função de cada colaborador.
* **Segurança no Compartilhamento:** Autenticação obrigatória para acesso aos recursos compartilhados na rede interna.

---

## 🚀 5. Boas Práticas & Manutenção Contínua

Para garantir a longevidade, escalabilidade e segurança da operação, o plano contempla:
1. **Monitoramento e Testes Periódicos:** Validação regular de backups, integridade dos discos em RAID e testes de *failover* dos links de internet.
2. **Gestão de Atualizações:** Aplicação contínua de *patches* de segurança nos sistemas operacionais, firmwares de roteadores/switches e firewall.
3. **Conscientização de Usuários:** Treinamento da equipe sobre boas práticas de segurança digital, prevenção contra *phishing* e uso adequado dos recursos corporativos.

---

## 👨‍💻 Autor

**Luiz Felipe Reis** — *Suporte de TI, Infraestrutura & Desenvolvimento de Software*  
[![Portfolio](https://img.shields.io/badge/Portfólio-lfreistech.vercel.app-00e6bc?style=flat-square)](https://lfreistech.vercel.app/)

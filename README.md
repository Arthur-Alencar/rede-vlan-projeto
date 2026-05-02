# 🌐 Rede Corporativa — Cisco Packet Tracer

Projeto 01 — Topologia de rede simulando segmentação de rede com VLANs em ambiente corporativo.

---

## 🧩 Topologia

- Switch L3 (Core) responsável pelo roteamento inter-VLAN  
- Switches L2 de acesso conectados ao core  
- Links trunk entre switches (802.1Q)  
- Segmentação de rede por VLANs (departamentos da instituição)  
- Roteadores WiFi separados por VLAN (acesso sem fio por setor)  
- DHCP configurado por VLAN no Switch L3  
- Comunicação entre redes via Inter-VLAN Routing  

---

## 🧠 Conceitos aplicados

- Criação e gerenciamento de múltiplas VLANs  
- Segmentação de rede por departamentos  
- Configuração de portas access e trunk  
- Roteamento entre VLANs (Switch L3)  
- DHCP por VLAN (endereçamento dinâmico segmentado)  
- Integração de rede WiFi por setor  

---

## 📡 Endereçamento IP

| VLAN | Setor                | Rede               |
|------|---------------------|--------------------|
| 10   | Alunos              | 192.168.10.0/24    |
| 20   | Professores         | 192.168.20.0/24    |
| 30   | Secretaria          | 192.168.30.0/24    |
| 40   | Coordenação         | 192.168.40.0/24    |
| 50   | TI                  | 192.168.50.0/24    |
| 100  | Gerenciamento de Rede | 192.168.100.0/24 |

---

## 🚨 Desafio

Durante o desenvolvimento deste projeto, foi mantida uma inconsistência proposital baseada em um erro real de configuração.

📌 Comportamento observado:
- Um dos dispositivos não recebe IP via DHCP  
- Endereço atribuído: `169.254.x.x`  
- Mensagem: **DHCP request failed**

📌 Observação:
- O DHCP está configurado corretamente no Switch L3  
- As VLANs estão operacionais  
- Outros dispositivos funcionam normalmente  

🎯 Objetivo:
Identificar a causa do problema analisando a topologia e o fluxo da rede.

💡 Dica:
Considere o caminho do tráfego DHCP e o papel dos dispositivos envolvidos na comunicação.

## ⚙️ Como executar o projeto

- Instale o Cisco Packet Tracer na sua máquina  
- Abra o arquivo `.pkt` referente ao projeto  
- Analise a topologia e as configurações aplicadas  
- Realize testes de conectividade entre VLANs diferentes  

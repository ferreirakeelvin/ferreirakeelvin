# Kelvin Ferreira
**Infraestrutura de Redes (TCP/IP) | Linux (Debian/Rocky) & Windows Server AD | Monitoramento Zabbix & Grafana | Observabilidade & Segurança Operacional**

Estudante de Análise e Desenvolvimento de Sistemas (FASUL), com experiência em suporte técnico, troubleshooting de hardware, software e conectividade, redes locais e dispositivos IP. Estou direcionando minha carreira para operações de infraestrutura e Segurança da Informação, com interesse em monitoramento, análise inicial de eventos, investigação e documentação técnica.

Busco oportunidades de entrada em Tecnologia da Informação e Segurança da Informação, especialmente SOC N1, monitoramento de infraestrutura ou suporte técnico. Tenho preferência por oportunidades 100% remotas.

## Competências e tecnologias

| Área | Prática e conhecimentos |
|---|---|
| Sistemas operacionais | Debian 13, Rocky Linux 10, Windows 10 IoT Enterprise LTSC e Windows Server 2025 |
| Redes e troubleshooting | TCP/IP, IPv4/IPv6, DNS, DHCP, SSH, diagnóstico de conectividade e serviços |
| Virtualização | QEMU/KVM, libvirt, virt-manager, imagens QCOW2 e gerenciamento de VMs |
| Monitoramento NOC | Zabbix Server 7.0.32, Zabbix Agent 2, hosts, itens, triggers, coleta de métricas e monitoramento de serviços |
| Infraestrutura e identidade | Active Directory Domain Services (AD DS), DNS integrado, PowerShell e administração básica de Linux/Windows |
| Segurança defensiva | Fundamentos de cibersegurança, análise inicial de eventos, hardening básico e regras de firewall com UFW, firewalld e Windows Defender Firewall |
| Serviços e laboratório | MariaDB, Apache, AdGuard Home e Tailscale |
| Ferramentas de trabalho | Git, GitHub, Bash/Shell Script e terminal Linux |

**Em desenvolvimento no laboratório SOC:** Wazuh All-in-One (instalador executado; validação operacional e acesso ao Dashboard pendentes), integração de agentes Windows/Linux e Sysmon. SNMP, VLANs, IDS/IPS e ferramentas de resposta são temas de estudo e etapas futuras, não serviços apresentados como já implantados.

## Projetos e laboratórios

### 1. Homelab NOC — Infraestrutura e Monitoramento

**Status: ambiente de monitoramento implementado; evolução e validações periódicas em andamento.**

Laboratório virtualizado para praticar monitoramento de disponibilidade, coleta de métricas, administração de agentes, diagnóstico de conectividade e troubleshooting de serviços Linux e Windows.

**Implementado e documentado:**
- Ambiente virtualizado com Debian, Rocky Linux e Windows em QEMU/KVM, libvirt e virt-manager.
- Zabbix Server 7.0.32 em Debian 13, com MariaDB e Apache.
- Zabbix Agent 2 em sistemas Linux e Windows monitorados.
- Monitoramento do Samsung N150P com Debian minimal e AdGuard Home.
- Uso de regras de firewall para restringir a origem de conexões de monitoramento e exercícios de troubleshooting.

**Repositório:** [ferreirakeelvin/homelab-noc](https://github.com/ferreirakeelvin/homelab-noc)

### 2. SOC & Active Directory — Blue Team

**Status: em implementação.**

Laboratório independente voltado à administração de identidades, centralização de eventos, monitoramento de endpoints e investigação inicial de alertas.

**Implementado e validado:**
- Windows Server 2025 promovido a controlador de domínio de laboratório.
- Active Directory Domain Services (AD DS) e DNS integrados.
- Validações de DNS, registros A/SRV, serviços essenciais, SYSVOL e NETLOGON com `dcdiag`, `nltest` e PowerShell.
- VM dedicada Ubuntu Server 24.04.5 LTS para o Wazuh, configurada com 4 vCPUs, 8 GiB de RAM e disco virtual de 50 GB.
- Acesso SSH à VM Wazuh validado e instalador oficial All-in-One da série 4.14 executado.

**Validação e próximas etapas:**
- Confirmar os serviços Wazuh Manager, Indexer e Dashboard e validar o acesso ao painel.
- Rotacionar a senha administrativa inicial.
- Integrar agentes Wazuh nos endpoints Linux e Windows.
- Instalar e configurar Sysmon nos endpoints Windows e validar a coleta de eventos.
- Posteriormente, adicionar pfSense/Suricata, redes isoladas e exercícios ofensivos controlados.

**Repositório:** [ferreirakeelvin/soc-active-directory-lab](https://github.com/ferreirakeelvin/soc-active-directory-lab)

### Outros repositórios

- [Scripts de administração Linux](https://github.com/ferreirakeelvin/scripts-install)
- [TechSegura — laboratório DevSecOps](https://github.com/ferreirakeelvin/techsegura-devsecops-lab)

## Formação acadêmica

- **Análise e Desenvolvimento de Sistemas (ADS)** — FASUL, em andamento; conclusão prevista para 2027.

## Certificações e formação complementar

- Google Cybersecurity Professional Certificate.
- Google IT Support Professional Certificate.
- LPIC-1: exame 101 aprovado; preparação para o exame 102 em andamento.
- Cisco Networking Academy: Network Technician Career Path, Networking Basics, Introduction to Cybersecurity e Learn-A-Thon 2026.
- Hackers do Bem: módulos Básico e Nivelamento.
- NDG Linux Unhatched — Cisco Networking Academy.
- SENAI Bahia: Cloud Computing — Arquitetura e Aplicações (2022).

## Contato

- **LinkedIn:** [linkedin.com/in/ferreirakeelvin](https://www.linkedin.com/in/ferreirakeelvin/)
- **GitHub:** [github.com/ferreirakeelvin](https://github.com/ferreirakeelvin)
- **Localização:** Vitória da Conquista, BA — Brasil

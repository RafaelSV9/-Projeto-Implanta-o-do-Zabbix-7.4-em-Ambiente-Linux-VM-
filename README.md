# 🚀 Projeto: Implantação de Ambiente de Monitoramento com Zabbix (Lab NOC)

<p align="center">
  <img src="https://img.shields.io/badge/Zabbix-7.4-red?style=for-the-badge&logo=zabbix&logoColor=white" />
  <img src="https://img.shields.io/badge/Ubuntu-Server-orange?style=for-the-badge&logo=ubuntu&logoColor=white" />
  <img src="https://img.shields.io/badge/MySQL-Database-blue?style=for-the-badge&logo=mysql&logoColor=white" />
  <img src="https://img.shields.io/badge/Apache-WebServer-lightgrey?style=for-the-badge&logo=apache&logoColor=black" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Status-Operacional-success?style=flat-square" />
  <img src="https://img.shields.io/badge/Ambiente-Laboratório-blue?style=flat-square" />
  <img src="https://img.shields.io/badge/Foco-NOC%20%7C%20Monitoramento-important?style=flat-square" />
</p>

---

## 📌 Visão Geral

Este projeto tem como objetivo a construção de um ambiente completo de monitoramento utilizando o **Zabbix 7.4**, simulando um cenário real de operação de redes (NOC).

A implementação foi realizada em uma máquina virtual Linux, contemplando desde a configuração da infraestrutura base até a criação de alertas proativos.

---

## 🎯 Objetivo

* Implantar um servidor de monitoramento
* Coletar métricas reais do sistema
* Criar alertas baseados em thresholds
* Validar comportamento em cenário de carga
* Simular operação de NOC

---

## 🖥️ Arquitetura do Ambiente

```text
[ Zabbix Server ]
        │
        │ (Agent)
        ▼
[ Host Monitorado - VM Linux ]
```

---

## ⚙️ Configuração da Máquina Virtual

### 🔹 Especificações

| Recurso | Configuração      |
| ------- | ----------------- |
| Sistema | Ubuntu Server LTS |
| CPU     | 2 vCPUs           |
| RAM     | 2 GB              |
| Disco   | 20 GB             |
| Rede    | Bridge / NAT      |

---

### 🔹 Configuração de Rede (IP Fixo)

```yaml
network:
  version: 2
  ethernets:
    ens32:
      dhcp4: no
      addresses:
        - 192.168.5.13/24
      routes:
        - to: default
          via: 192.168.5.1
      nameservers:
        addresses: [8.8.8.8, 1.1.1.1]
```

---

### 🔹 Acesso Remoto (SSH)

```bash
apt install openssh-server -y
systemctl enable ssh
systemctl start ssh
```

---

### 🔹 Firewall

```bash
ufw allow 22/tcp
ufw allow 80/tcp
ufw enable
```

---

## 🧱 Implantação do Zabbix

### 🔹 Instalação

```bash
apt install zabbix-server-mysql zabbix-frontend-php zabbix-apache-conf zabbix-agent -y
```

---

### 🔹 Banco de Dados

```sql
create database zabbix character set utf8mb4 collate utf8mb4_bin;
create user 'zabbix'@'localhost' identified by 'password';
grant all privileges on zabbix.* to 'zabbix'@'localhost';
flush privileges;
```

Importação:

```bash
zcat /usr/share/zabbix/sql-scripts/mysql/server.sql.gz | mysql -uzabbix -p zabbix
```

---

### 🔹 Configuração do Servidor

Arquivo:

```bash
/etc/zabbix/zabbix_server.conf
```

```bash
DBPassword=password
```

---

### 🔹 Inicialização dos Serviços

```bash
systemctl restart zabbix-server zabbix-agent apache2
systemctl enable zabbix-server zabbix-agent apache2
```

---

## 🌐 Acesso Web

```text
http://192.168.5.13/zabbix
```

---

## 🌎 Configuração de Idioma

```bash
locale-gen pt_BR.UTF-8
update-locale LANG=pt_BR.UTF-8
systemctl restart apache2
```

---

## 📊 Monitoramento com Agent

Configuração:

```bash
/etc/zabbix/zabbix_agentd.conf
```

```bash
Server=127.0.0.1
ServerActive=127.0.0.1
Hostname=Zabbix server
```

---

## 🚨 Criação de Alertas

### 🔹 CPU Alta

```text
avg(/Zabbix server/system.cpu.util[,system],1m)>80
```

### 🔄 Recovery

```text
avg(/Zabbix server/system.cpu.util[,system],1m)<60
```

---

## 🧪 Teste de Carga

```bash
apt install stress -y
stress --cpu 2 --timeout 60
```

✔️ Resultado:

* CPU elevada
* Trigger acionada
* Evento exibido no dashboard

---

## 📈 Resultados Obtidos

* Monitoramento em tempo real ativo
* Alertas funcionando corretamente
* Dashboard com métricas dinâmicas
* Integração Server + Agent validada

---

## 🧠 Aprendizados

* Configuração de ambiente Linux para produção
* Conceitos de monitoramento ativo e passivo
* Criação e ajuste de triggers
* Troubleshooting de rede e serviços
* Simulação de ambiente NOC

---

## 🚀 Próximos Passos

* Integração com Telegram (alertas em tempo real)
* Monitoramento de hosts externos
* Implementação de mapas de rede
* Integração com Grafana
* Monitoramento via SNMP

---

## 👨‍💻 Autor

**Rafael dos Santos Vicente**
Analista Técnico | Telecom | NOC

---

## ⭐ Conclusão

Este projeto demonstra a capacidade de construir e operar um ambiente completo de monitoramento, desde a infraestrutura base até a geração de alertas proativos, simulando cenários reais de operação em um NOC.

---

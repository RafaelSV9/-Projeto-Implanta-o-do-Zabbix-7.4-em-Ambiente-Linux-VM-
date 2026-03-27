# 🚀 Projeto: Implantação do Zabbix 7.4 em Ambiente Linux (VM)

## 📌 Visão Geral

Este projeto documenta a instalação, configuração e validação do Zabbix 7.4 em um ambiente virtual Linux (Ubuntu), com foco em monitoramento de infraestrutura e criação de alertas.

O objetivo foi simular um cenário real de NOC, incluindo coleta de métricas, criação de triggers e validação de alertas.

---

## 🖥️ Ambiente Utilizado

* Sistema Operacional: Ubuntu Server
* Plataforma: Máquina Virtual
* Zabbix: 7.4
* Banco de Dados: MySQL
* Web Server: Apache2
* Firewall: UFW

---

## ⚙️ Etapas de Implementação

### 🔹 1. Instalação do Zabbix

Instalação dos pacotes principais:

```bash
apt update
apt install zabbix-server-mysql zabbix-frontend-php zabbix-apache-conf zabbix-agent -y
```

---

### 🔹 2. Configuração do Banco de Dados

Criação do banco:

```sql
create database zabbix character set utf8mb4 collate utf8mb4_bin;
create user 'zabbix'@'localhost' identified by 'senha';
grant all privileges on zabbix.* to 'zabbix'@'localhost';
flush privileges;
```

Importação do schema:

```bash
zcat /usr/share/zabbix-sql-scripts/mysql/server.sql.gz | mysql -uzabbix -p zabbix
```

---

### 🔹 3. Configuração do Zabbix Server

Arquivo:

```bash
/etc/zabbix/zabbix_server.conf
```

Parâmetro configurado:

```bash
DBPassword=senha
```

---

### 🔹 4. Configuração do Firewall

Liberação da porta HTTP:

```bash
ufw allow 80/tcp
ufw status
```

---

### 🔹 5. Inicialização dos Serviços

```bash
systemctl restart zabbix-server zabbix-agent apache2
systemctl enable zabbix-server zabbix-agent apache2
```

---

## 🌐 Acesso Web

Acesso via navegador:

```text
http://<IP_DO_SERVIDOR>/zabbix
```

---

## 🌎 Ajuste de Locale (Idioma)

Geração do locale pt_BR:

```bash
locale-gen pt_BR.UTF-8
update-locale LANG=pt_BR.UTF-8
```

---

## 📊 Configuração Inicial via Interface Web

* Tipo de banco: MySQL
* Host: localhost
* Database: zabbix
* Usuário: zabbix
* Timezone: America/Sao_Paulo

---

## 🔐 Acesso Inicial

* Usuário: Admin
* Senha: zabbix

---

## 📈 Criação de Alerta (Trigger)

### 🔥 Monitoramento de CPU

Trigger criada:

```text
CPU utilization above 80% on {HOST.NAME}
```

Expressão:

```text
avg(/Zabbix server/system.cpu.util[,system],1m)>80
```

Recovery:

```text
avg(/Zabbix server/system.cpu.util[,system],1m)<60
```

---

## 🧪 Teste de Alerta

Ferramenta utilizada:

```bash
apt install stress -y
```

Execução:

```bash
stress --cpu 2 --timeout 60
```

Resultado:

* CPU elevada
* Trigger disparada
* Evento visível em Monitoring → Problems

---

## 📊 Dashboard

* Visualização de CPU
* Status do host
* Eventos ativos
* Métricas em tempo real

---

## 🧠 Conceitos Aplicados

* Monitoramento ativo e passivo
* Criação de triggers
* Threshold tuning
* Coleta de métricas via agent
* Visualização em dashboard
* Simulação de cenário NOC

---

## 🚀 Próximos Passos

* Monitoramento de hosts externos
* Configuração de alertas via Telegram
* Implementação de mapas (Zabbix Maps)
* Monitoramento de rede e serviços
* Integração com Grafana

---

## 👨‍💻 Autor

Rafael dos Santos Vicente
Analista Técnico – Telecom / NOC

---

## 📎 Observações

Este ambiente foi construído com foco em aprendizado prático e simulação de cenários reais de monitoramento utilizados em operações de rede (NOC).

---

# Laboratório de Segurança: Auditoria e Ataques de Força Bruta com Medusa

## 📖 Introdução

Este projeto consiste em um laboratório educacional de segurança da informação projetado para simular testes de intrusão e auditorias de credenciais em um ambiente seguro, controlado e isolado via contêineres Docker.

## 🎯 Objetivo

- Estudar mecanismos de autenticação e seus pontos de vulnerabilidade.
- Simular cenários práticos de auditoria de senhas utilizando ataques de força bruta (*brute-force* / dicionário).
- Praticar o uso da ferramenta **Medusa** contra diferentes protocolos e serviços de rede (FTP e HTTP Form).
- Compreender boas práticas e medidas defensivas para mitigação e prevenção desses ataques.

## 🛠️ Tecnologias e Ambiente

- **Sistema Operacional Base:** Ubuntu 24.04 LTS
- **Gerenciamento de Contêineres:** Docker Engine & Docker Compose
- **Rede do Laboratório:** Rede interna isolada (`medusa-lab-network` / `172.30.0.0/24`)

### Contêineres / Instâncias

| Serviço | Container Name | Endereço IP | Descrição |
| :--- | :--- | :--- | :--- |
| **Kali Linux** | `kali-lab` | `172.30.0.10` | Estação de ataque equipada com Medusa e ferramentas de auditoria |
| **DVWA** | `dvwa-lab` | `172.30.0.20` | Aplicação web propositalmente vulnerável (Damn Vulnerable Web App) |
| **Metasploitable 2** | `metasploitable2` | `172.30.0.30` | Máquina alvo vulnerável contendo diversos serviços (ex: FTP) |

---

## 🚀 Inicialização do Ambiente

As configurações de construção e orquestração do ambiente estão organizadas no diretório `configs/`, nos arquivos [Dockerfile](configs/Dockerfile) e [docker-compose.yml](configs/docker-compose.yml).

### 1. Construir e iniciar os contêineres

Acesse o diretório de configurações ou aponte diretamente o arquivo Compose:

```bash
cd configs
docker compose build
docker compose up -d
```

Para pausar e remover os contêineres do laboratório:

```bash
docker compose down
```

### 2. Acesso aos Contêineres

Para acessar o terminal interativo de cada máquina:

- **Kali Linux (Estação de Ataque):**

```bash
docker exec -it kali-lab bash
```

![Acesso à instância Kali Linux](images/instanciakalil.png)

- **Metasploitable 2 (Alvo - Serviços de Rede):**

```bash
docker exec -it metasploitable2 bash
```

![Acesso à instância Metasploitable 2](images/instanciametasplotaible.png)

- **DVWA (Alvo - Aplicação Web):**

```bash
docker exec -it dvwa-lab bash
```

![Acesso à instância DVWA](images/instanciadvwa.png)

---

## 🔍 Explorações Realizadas

Os testes de auditoria de credenciais foram executados a partir do contêiner **Kali Linux** utilizando a ferramenta **Medusa**, combinada com as wordlists disponibilizadas em:
- Usuários: [files/users.txt](files/users.txt)
- Senhas: [files/passwords.txt](files/passwords.txt)

### Cenário 1: Força Bruta contra Serviço FTP (Metasploitable 2)

Ataque direcionado ao serviço de FTP da máquina Metasploitable 2 (`172.30.0.30`):

```bash
medusa -h 172.30.0.30 -U users.txt -P passwords.txt -M ftp -t 6
```

> **Parâmetros utilizados:**
> - `-h 172.30.0.30`: Endereço IP do host alvo.
> - `-U users.txt`: Dicionário contendo os nomes de usuários.
> - `-P passwords.txt`: Dicionário contendo as senhas a serem testadas.
> - `-M ftp`: Módulo de protocolo FTP.
> - `-t 6`: Quantidade de threads simultâneas para otimização da varredura.

![Execução do Medusa via FTP no Metasploitable 2](images/medusaftp.png)

### Cenário 2: Força Bruta contra Formulário de Autenticação Web (DVWA)

Ataque direcionado ao formulário web de login da aplicação DVWA (`172.30.0.20`):

```bash
medusa -h 172.30.0.20 -U users.txt -P passwords.txt -M http \
  -m PAGE:'/dvwa/login.php' \
  -m FORM:'username=^USER^&password=^PASS^&login=Login' \
  -m 'FAIL=Login failed' -t 6
```

> **Parâmetros utilizados:**
> - `-M http`: Módulo de protocolo HTTP para autenticação web.
> - `-m PAGE:'/dvwa/login.php'`: Endpoint do formulário de autenticação.
> - `-m FORM:'...'`: Estrutura dos parâmetros enviados via requisição POST, onde `^USER^` e `^PASS^` são substituídos dinamicamente pelas wordlists.
> - `-m 'FAIL=Login failed'`: Expressão indicativa de falha de autenticação retornada pela aplicação.

![Execução do Medusa via HTTP no DVWA](images/medusadvwa.png)

---


## 📌 Conclusão

A prática demonstrou a eficácia e velocidade de ferramentas especializadas como o **Medusa** na realização de ataques de força bruta e teste de credenciais tanto em serviços de rede tradicionais (FTP) quanto em aplicações web (HTTP). O laboratório reforça a importância crítica de implementar múltiplos mecanismos de defesa em camadas para proteger sistemas contra tentativas automatizadas de autenticação.

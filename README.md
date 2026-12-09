<div align="center">

# 🚛 Sistema Alcance

### Gestão de riscos no transporte de cargas: consulta de motoristas e veículos em tempo real

![PHP](https://img.shields.io/badge/PHP_8-777BB4?style=for-the-badge&logo=php&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![Bootstrap](https://img.shields.io/badge/Bootstrap_5-7952B3?style=for-the-badge&logo=bootstrap&logoColor=white)
![OAuth2](https://img.shields.io/badge/OAuth2-API_REST-000000?style=for-the-badge&logo=auth0&logoColor=white)

> 🔒 **Código privado**: sistema desenvolvido para um cliente como freelancer. Este repositório apresenta o projeto: problema, solução, arquitetura e telas. Posso demonstrar o código em entrevista.

</div>

---

## 📸 Telas

> Telas capturadas rodando o sistema localmente com dados fictícios. A API da Transvale foi substituída por um simulador local; nomes, CPFs e placas são inventados.

| Consulta de motorista (semáforo de risco) | Consulta em lote: verde, amarelo e vermelho |
|---|---|
| ![Consulta](assets/consulta-motorista.png) | ![Lote](assets/consulta-lote.png) |

| Empresas cadastradas | Login |
|---|---|
| ![Empresas](assets/empresas.png) | ![Login](assets/login.png) |

---

## 🎯 Problema

A Alcance faz gestão de riscos para transportadoras: antes de liberar uma carga, precisa saber se o motorista e o conjunto (cavalo e carretas) estão aptos. O sistema original, em **C# + MongoDB**, era difícil de manter e de hospedar para o cliente.

## 💡 Solução

**Reescrevi o sistema em PHP + MySQL**, mantendo a mesma interface e as mesmas funcionalidades, o que simplificou a hospedagem e a manutenção. Depois acrescentei a **integração em tempo real com a API da Transvale (Torre de Controle)** para consultar o histórico do motorista e o conjunto pela placa.

## 📈 Resultado

- Manutenção e hospedagem mais simples e baratas para o cliente (hospedagem PHP comum, sem .NET nem MongoDB).
- Consulta de **vários CPFs de uma vez**, em vez de um por um.
- Decisão de liberação mais rápida, com um semáforo visual.

---

## ⚡ Funcionalidades

### 🛡️ Gestão de riscos
- Consulta do motorista por CPF, **individual ou em lote**.
- **Semáforo de status:** 🟢 liberado · 🟡 pendência administrativa (também quando o último carregamento passou de 6 meses) · 🔴 impedido.
- Dados do conjunto: placa do cavalo e das carretas.
- Histórico: total de viagens, data e produto da última viagem, rota de origem → destino.

### 🔌 Integração com a API Transvale
- Autenticação **OAuth2** (`grant_type=password`) com **Bearer Token** em cache e renovação automática.
- Endpoints de histórico do motorista e de conjunto por placa.
- Credenciais da integração fora do código.

### 🏢 Empresas e usuários
- CRUD de empresas parceiras com validação de CNPJ, **busca de endereço por CEP (ViaCEP)** e upload de logotipo com proteção contra execução de scripts.
- Perfis de acesso (administrador, usuário, cliente parceiro), status (ativo, inativo, bloqueado) e senhas com `password_hash` (bcrypt).

---

## 🏗️ Arquitetura

```mermaid
graph LR
    U["👤 Usuário"] --> C["Controllers PHP"]
    C --> V["Views (templates)"]
    C --> S["Services<br/>TransvaleAPI"]
    S -->|"OAuth2 + Bearer"| T["API Transvale<br/>(Torre de Controle)"]
    C --> DB[("MySQL<br/>PDO singleton")]
    C --> CEP["ViaCEP"]
```

- Organização em **controllers / services / views**, com páginas de entrada enxutas.
- **PDO com prepared statements** em todas as consultas (proteção contra SQL injection).
- Escape de saída com `htmlspecialchars` (proteção contra XSS).
- Sessão com verificação de IP e User-Agent e expiração por inatividade.
- Controle de permissões por perfil.

---

## 🛠️ Stack

| Categoria | Tecnologia |
|---|---|
| Back-end | PHP 8 · PDO · cURL |
| Banco | MySQL / MariaDB |
| Front-end | Bootstrap 5 · JavaScript · jQuery Mask · FontAwesome |
| Integrações | API Transvale (OAuth2) · ViaCEP |
| Servidor | Apache / Nginx |

---

<div align="center">

Desenvolvido por **Roberto Kantovitz Lara** · [LinkedIn](https://www.linkedin.com/in/robertokantovitzlara) · [GitHub](https://github.com/betolara1)

</div>

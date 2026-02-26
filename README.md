# 🐾 Pet Benefits & Engagement Platform

> Um ecossistema completo que une o engajamento social entre tutores de pets a um robusto Clube de Benefícios (Emissão de Vouchers e Recompensas).

![Visão Geral do Sistema](assets/screenshots/dashboard.png)

## 📄 Sobre o Projeto

### 🎯 Objetivo + Problema
**Problema:** Clínicas veterinárias e pet shops enfrentam dificuldades em reter clientes e manter um canal de comunicação direto e engajador com tutores. A gestão manual de benefícios costuma ser falha, permitindo fraudes e resgates duplicados.

**Objetivo:** Prover uma plataforma centralizada que automatiza a distribuição de recompensas, valida regras de negócio em tempo real (Motor de Prevenção de Fraudes) e facilita a interação via chat, aumentando o LTV (Lifetime Value) do cliente para os parceiros.

---

## 🏗️ Arquitetura do Sistema

O sistema segue uma arquitetura baseada em serviços para garantir a integridade das validações de benefícios.

```mermaid
graph TD
    User((Tutores & Clinicas)) --> WebApp[Frontend Bootstrap/JS]
    WebApp --> Gateway{API Gateway / Router}
    
    subgraph "Backend Services (PHP)"
        Gateway --> Auth[Service: Auth & Compliance]
        Gateway --> Chat[Service: Real-time Messaging]
        Gateway --> Bonus[Motor de Benefícios]
    end
    
    subgraph "Data Layer"
        Bonus --> DB[(MySQL Relacional)]
        Auth --> DB
        Chat --> DB
    end
    
    Bonus -- Validação Assíncrona --> AntiFraud[Rules Engine]
    AntiFraud -- Emitir Voucher --> VoucherGenerator[PDF/Unique Code]
```

---


## 📡 Exemplos de API (Request/Response)

### 🎁 Resgate de Benefício
`POST /api/v1/vouchers/claim`

**Request Body:**
```json
{
  "pet_id": "123",
  "campaign_id": "99",
  "accepted_terms": true
}
```

**Response (Success):**
```json
{
  "status": "success",
  "data": {
    "voucher_code": "PET-ADOPT-2024-XYZ",
    "expires_at": "2024-12-31",
    "instructions": "Apresentar o código na recepção da clínica."
  }
}
```

**Response (Error - Fraude/Regra de Negócio):**
```json
{
  "status": "error",
  "message": "Você já resgatou um benefício desta categoria este mês."
}
```

---

## 🛠️ Stack Tecnológica & Qualidade

*   **Backend:** PHP (APIs RESTful).
*   **Frontend:** HTML5, CSS3, JS Vanilla, Bootstrap 5.
*   **Infra:** Docker & Docker Compose.
*   **Testes:** PHPUnit (Suite de testes unitários e de integração).
*   **CI/CD:** GitHub Actions (Automated Build & Test).
*   **Docs:** Swagger (disponível em `/api/docs` no ambiente de dev).

---

## 📸 Galeria do Sistema

| Painel Principal | Comunicação |
|:---:|:---:|
| ![Dashboard](assets/screenshots/dashboard.png) | ![Chat](assets/screenshots/chat.png) |
| *Painel com métricas e campanhas.* | *Interface de suporte.* |

| Visualização de Dados | Emissão de Recompensas |
|:---:|:---:|
| ![Detalhes](assets/screenshots/detalhes.png) | ![Voucher](assets/screenshots/voucher.png) |
| *Ficha técnica e regras.* | *Cupom gerado com sucesso.* |

---

## 🧪 Testes & Compliance
O projeto conta com uma cobertura inicial de testes para garantir a segurança do motor de benefícios:
```bash
./vendor/bin/phpunit tests
```

---
**Nota:** Este é um repositório de portfólio. O código-fonte integral não está publicado por conter lógicas proprietárias.

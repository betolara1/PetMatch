# 🐾 Pet Benefits & Engagement Platform

> Um ecossistema completo que une o engajamento social entre tutores de pets a um robusto Clube de Benefícios (Emissão de Vouchers e Recompensas).

![Visão Geral do Sistema](assets/screenshots/dashboard.png)

## 📄 Sobre o Projeto

Este software foi projetado para criar uma ponte interativa entre clínicas veterinárias, parceiros comerciais e tutores de animais. A plataforma não apenas facilita a comunicação através de um módulo de mensagens em tempo real, mas também gerencia campanhas de recompensas.

O maior diferencial técnico deste projeto é o seu **Motor de Prevenção de Fraudes em Benefícios**: o sistema valida de forma assíncrona se o usuário já resgatou uma recompensa do mesmo segmento, garantindo a integridade das campanhas dos parceiros e emitindo vouchers únicos após o aceite dos termos legais.

### 🎯 Principais Funcionalidades

* **🎁 Gestão de Vouchers e Recompensas:**
    * Sistema de resgate de brindes condicionado à validação de regras de negócio (ex: limite de resgate por categoria de serviço).
    * Geração de cupons/vouchers exclusivos para os pets cadastrados.
* **💬 Módulo de Comunicação (Chat):**
    * Interface de mensagens para interação direta e suporte, aumentando o engajamento na plataforma.
* **📜 Controle de Termos e Aceites (Compliance):**
    * Fluxo de validação onde a emissão do benefício exige a concordância explícita com os termos de uso da campanha.
* **⚡ Interface Assíncrona (SPA-like):**
    * Processamento de formulários e resgates via `Fetch API`, garantindo fluidez sem a necessidade de recarregar a página.

## 🛠️ Stack Tecnológica

* **Backend:** PHP Nativo (APIs RESTful para validação de resgates e regras de negócio).
* **Frontend:** HTML5, CSS3, Bootstrap 5.
* **Interatividade:** JavaScript Vanilla e `SweetAlert2` para modais dinâmicos e feedbacks visuais instantâneos.
* **Banco de Dados:** MySQL (Controle relacional de histórico de vouchers, pets e parceiros).

---

## 📸 Galeria do Sistema

Abaixo, detalhamos o fluxo de navegação e as principais interfaces da plataforma:

| Painel Principal | Comunicação |
|:---:|:---:|
| ![Dashboard](assets/screenshots/dashboard.png) | ![Chat](assets/screenshots/chat.png) |
| *Painel de controle com as métricas e campanhas ativas.* | *Interface de interação entre tutores e suporte.* |

| Visualização de Dados | Emissão de Recompensas |
|:---:|:---:|
| ![Detalhes](assets/screenshots/detalhes.png) | ![Voucher](assets/screenshots/voucher.png) |
| *Ficha detalhada das regras da campanha e perfil do pet.* | *Cupom gerado com sucesso após validação de regras.* |

| Compliance |
|:---:|
| ![Termo](assets/screenshots/termo.png) |
| *Aceite obrigatório para garantir a segurança jurídica do resgate.* |

---
**Nota Técnica:** Este é um repositório de portfólio. O código-fonte integral não está publicado por conter lógicas proprietárias do motor de benefícios e regras de negócio privadas.

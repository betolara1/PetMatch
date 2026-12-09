<div align="center">

# 🐾 Adota Pets

### Plataforma de adoção que conecta adotantes, ONGs e empresas parceiras, do pedido de adoção ao termo de responsabilidade

![PHP](https://img.shields.io/badge/PHP_8-777BB4?style=for-the-badge&logo=php&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)

> 🔒 **Código privado**: sistema desenvolvido como freelancer, com dados de usuários reais. Este repositório apresenta o projeto: problema, solução, arquitetura e telas. Posso demonstrar o código em entrevista.

</div>

---

## 📸 Telas

| Pets disponíveis | Chat com a ONG |
|---|---|
| ![Painel](assets/dashboard.png) | ![Chat](assets/chat.png) |

| Ficha do pet | Termo de responsabilidade | Voucher de parceiro |
|---|---|---|
| ![Detalhes](assets/detalhes.png) | ![Termo](assets/termo.png) | ![Voucher](assets/voucher.png) |

---

## 🎯 Problema

ONGs de proteção animal divulgam pets em redes sociais e conversam com interessados por vários canais. O pedido de adoção, a conversa e o termo de responsabilidade ficavam espalhados, e não havia nada que incentivasse quem adota.

## 💡 Solução

Uma plataforma web com três tipos de usuário:

- **Adotante:** procura pets por espécie, sexo, porte e proximidade, pede a adoção, conversa com a ONG e assina o **termo de responsabilidade** pelo sistema.
- **ONG:** painel com seus pets, pedidos recebidos e termos assinados.
- **Parceiro (pet shop, clínica):** oferece **vouchers e brindes** para quem adotou, como incentivo à adoção.

Notificações avisam sobre novos pedidos, mensagens e mudanças de status, e as fotos dos pets são **comprimidas no servidor** para carregar rápido e ocupar pouco espaço.

---

## 🏗️ Arquitetura

```mermaid
graph TD
    A["🙋 Adotante"] --> F["Front-end<br/>HTML · CSS · JavaScript"]
    O["🏠 ONG"] --> F
    P["🏪 Parceiro"] --> F
    F -->|"fetch / JSON"| API["API PHP<br/>pets, pedidos, chat,<br/>termos, vouchers"]
    API <--> DB[("MySQL")]
    API --> IMG["Compressão de imagens<br/>(GD)"]
    F --> GEO["Nominatim / ViaCEP<br/>localização"]
```

### Decisões técnicas

- **API única em PHP** respondendo em JSON para todas as telas.
- **Chat e notificações por *polling*** em JavaScript, sem depender de servidor de WebSocket na hospedagem.
- **Senhas com `password_hash`** e perfis de acesso por tipo de usuário.
- **Geolocalização** pelo navegador e pela API Nominatim (OpenStreetMap), com endereço pelo CEP.

---

## 🛠️ Stack

| Categoria | Tecnologia |
|---|---|
| Back-end | PHP 8 · MySQL |
| Front-end | HTML5 · CSS3 · JavaScript (ES6+) |
| Integrações | Nominatim (OpenStreetMap) · ViaCEP |
| Imagens | Biblioteca GD do PHP |

---

<div align="center">

Desenvolvido por **Roberto Kantovitz Lara** · [LinkedIn](https://www.linkedin.com/in/robertokantovitzlara) · [GitHub](https://github.com/betolara1)

</div>

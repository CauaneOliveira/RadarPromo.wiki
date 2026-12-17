# Radar de Ofertas — Wiki

Bem-vindo à documentação do **Radar de Ofertas** (RadarPromo).

O Radar acompanha canais públicos de promoção no Telegram e avisa no seu bot privado quando aparece uma oferta de um produto que você cadastrou, com preço, link de compra e link da publicação.

## Por onde começar

| Página | Para quem | O que tem |
|---|---|---|
| [Visão Geral do Produto](Vis%C3%A3o-Geral-do-Produto) | Todos | O que é, para quem serve, funcionalidades e glossário |
| [Guia de Uso do Painel](Guia-de-Uso-do-Painel) | Usuário | Como usar cada aba do painel |
| [Regras de Negócio](Regras-de-Neg%C3%B3cio) | Produto / QA / Dev | Todas as regras implementadas no código, numeradas |
| [Arquitetura e Modelo de Dados](Arquitetura-e-Modelo-de-Dados) | Dev | Estrutura do código, componentes e banco SQLite |
| [API REST](API-REST) | Dev | Endpoints do painel |
| [Instalação e Implantação](Instala%C3%A7%C3%A3o-e-Implanta%C3%A7%C3%A3o) | Usuário / Dev | PC, Android (Termux) e Railway |
| [Segurança](Seguran%C3%A7a) | Todos | Senhas, criptografia e boas práticas |

## Resumo em 30 segundos

1. Você conecta uma conta do Telegram (que lê os canais) e um bot (que te avisa).
2. Cadastra os **canais** que quer vigiar e os **produtos** que quer encontrar.
3. Cada produto tem **palavras obrigatórias**, **palavras proibidas** e um **preço máximo** opcional.
4. A cada nova mensagem nos canais, o Radar confere as regras e, se bater, salva a oferta e manda no seu bot — uma vez só.

> Esta Wiki foi escrita a partir do código do repositório (commit `b7fb6dd`, dez/2026). Quando o código mudar, revise principalmente a página de [Regras de Negócio](Regras-de-Neg%C3%B3cio).

<h1 align="center">Artur Gabriel</h1>

<p align="center">
  <strong>Desenvolvedor full-stack e designer</strong><br/>
  Natal/RN. Construo sistemas que substituem ferramentas terceirizadas e mantenho no ar a infraestrutura onde eles rodam.
</p>

<p align="center">
  <a href="https://portifolio-pessoal-puce-chi.vercel.app/">Portfólio</a> |
  <a href="https://www.linkedin.com/in/artur-gabriel-4863a9196/">LinkedIn</a> |
  <a href="https://www.behance.net/arturgabriel">Behance</a> |
  <a href="mailto:arturgabriel153@gmail.com">E-mail</a>
</p>

---

## Sobre

Sou o T.I. do Grupo Comercial Maranguape. Cuido do ciclo inteiro: entendo a dor da operação, proponho a solução, construo, apresento para a diretoria e mantenho em produção. Hoje são **9 sistemas em produção e uso diário** na empresa, todos rodando num servidor próprio que eu montei e mantenho.

Venho do design, com anos de identidade visual antes de migrar para produto digital; por isso cuido das duas pontas: o sistema que funciona e a interface que comunica. Curso Engenharia de Software na Estácio.

---

## O que construo

- **Sistemas internos** que trocam planilha, grupo de WhatsApp e ferramenta paga por fluxo rastreável
- **Produtos SaaS** multi-inquilino, com isolamento de dados no próprio banco
- **Aplicativos de desktop** para suporte e monitoramento
- **Infraestrutura própria**: servidor, containers, proxy, backup e observabilidade

---

## Produtos

| Produto | O que é | Stack |
|---|---|---|
| **[ImobAnalytics AI](https://imobanalytics.vercel.app)** | SaaS de intermediação imobiliária em produção, com cobrança real: portal público por imobiliária, CRM, agenda sem conflito, propostas com aceite online, contratos com assinatura eletrônica, gestão de locação, comissões automáticas e um agente de IA que qualifica leads | Next.js, Express, Prisma, PostgreSQL, Stripe |
| **TeamFlow** | SaaS B2B de produtividade e gestão de equipes: quadros kanban, chat em tempo real, controle de tempo e isolamento por empresa via RLS do PostgreSQL | Next.js, Prisma, PostgreSQL RLS, Redis, NextAuth |

---

## Sistemas em uso na empresa

Código privado, com dados e regras internas. Os que têm showcase público estão com link.

| Sistema | O que resolve |
|---|---|
| **GCM Conecta** | Mensageiro corporativo: conversas, grupos, menções, busca e diretório por departamento, com isolamento de dados garantido pelo banco |
| **Trajeto** | Viagem, carro e verba num fluxo só: pedido do veículo, liberação da verba, carona e cinco perfis de acesso; substituiu dois sistemas anteriores |
| **FrotaFlux** | Diária de viagem dos motoristas, com estados independentes e situação sempre calculada |
| **[Sistema de Checklist](https://github.com/ArturGabriel153/Sistema-de-Checklist-Showcase)** | Conformidade entre lojas: a diretoria envia, a equipe responde com foto e as ocorrências são acompanhadas até a resolução |
| **[Inventário de TI](https://github.com/ArturGabriel153/Sistema-de-Inventario-de-TI-Showcase)** | Equipamentos, manutenções e prioridade automática para a equipe de T.I. |
| **[Plataforma de Obras](https://github.com/ArturGabriel153/Sistema-de-Controle-de-Obras-Showcase)** | Construção de novas lojas: 14 módulos, contratos, orçamentos e alertas automáticos |
| **Canal de Denúncias** | Compliance e LGPD: envio anônimo, protocolo, anonimização automática e 2FA para o administrador |
| **Painel de Status** | Tela na T.I. com sondas ponta a ponta de cada aplicação e do fornecimento de energia |
| **Registro** | Diário do servidor: quedas, erros agrupados e uso, alimentando o painel |

Sistemas anteriores, já descontinuados e absorvidos pelo Trajeto: [Controle de Veículos](https://github.com/ArturGabriel153/Controle-de-Veiculos-Showcase) e [TravelLogg](https://github.com/ArturGabriel153/Sistema-de-Despesas-Showcase).

---

## Apps

| App | O que faz | Stack |
|---|---|---|
| **ConectaDesk** | Acesso remoto por código, no estilo AnyDesk, com chat, permissões por sessão e servidor de sinalização próprio | Electron, WebRTC, Node.js |
| **InfraMonitor** | Widget de desktop que acompanha servidor, deploys e bancos e abre o erro já com contexto para correção | Electron, React, TypeScript |
| **[AssinaZap](https://github.com/ArturGabriel153/AssinaZap)** | Assinatura automática em cada mensagem do WhatsApp para Windows, sem rede e sem telemetria | AutoHotkey v2 |
| **DevFlow** | App gamificado de estudos de programação, com XP, ofensiva, ligas e missões diárias | React, PWA, Firebase Auth, Supabase |

---

## Infraestrutura

Servidor próprio dentro da empresa, montado e mantido por mim, hospedando todos os sistemas internos:

- **Proxmox** com container dedicado às aplicações
- **Docker e Caddy**: cada aplicação isolada, proxy reverso compartilhado e HTTPS automático
- **PostgreSQL e Supabase self-hosted**, com papel e limite de conexões por aplicação
- **Tailscale** para acesso externo sem abrir portas no roteador, com vigia que detecta e corrige quedas
- **Backup diário** com retenção de 30 dias
- **Observabilidade própria**: sondas HTTP reais, agrupamento de erros e painel de status

---

## Stack

**Frontend**: React, Next.js, TypeScript, JavaScript, Tailwind, GSAP, Recharts  
**Backend**: Node.js, Express, Prisma, NextAuth, JWT, Socket.io, Firebase Admin  
**Dados**: PostgreSQL (RLS), Supabase, Redis  
**Desktop**: Electron, WebRTC, AutoHotkey  
**Infra**: Proxmox, Docker, Caddy, Tailscale, GitHub Actions, Vercel, Render  
**Integrações**: Stripe, Asaas/PIX, Brevo, Google Gemini, Web Push  
**Design**: Figma, Photoshop, Illustrator

---

## Contato

Aberto a parcerias, projetos freelance e boas conversas sobre produto e tecnologia.

- **E-mail**: [arturgabriel153@gmail.com](mailto:arturgabriel153@gmail.com)
- **LinkedIn**: [artur-gabriel-4863a9196](https://www.linkedin.com/in/artur-gabriel-4863a9196/)
- **Behance**: [arturgabriel](https://www.behance.net/arturgabriel) (portfólio de design)
- **Portfólio pessoal**: [portifolio-pessoal-puce-chi.vercel.app](https://portifolio-pessoal-puce-chi.vercel.app/)

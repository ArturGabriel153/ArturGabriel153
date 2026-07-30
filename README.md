<h1 align="center">Olá, eu sou o Artur Gabriel 👋</h1>

<p align="center">
  <strong>Engenheiro de Software · Desenvolvedor Full-Stack · Designer Gráfico</strong><br/>
  Construindo sistemas internos que substituem ferramentas terceirizadas e otimizam a operação de empresas reais.
</p>

<p align="center">
  <a href="https://portifolio-pessoal-puce-chi.vercel.app/">🌐 Portfólio</a> ·
  <a href="https://www.linkedin.com/in/artur-gabriel-4863a9196/">💼 LinkedIn</a> ·
  <a href="https://www.behance.net/arturgabriel">✦ Behance</a> ·
  <a href="mailto:arturgabriel153@gmail.com">✉ E-mail</a>
</p>

---

## 🧠 Sobre

Desenvolvo a esteira de **sistemas internos** da Comercial Maranguape — hoje **7 sistemas em produção** atendendo diretoria, equipe de T.I, gestão de obras, frota, compliance e a operação multi-loja. Faço o ciclo completo: identifico a dor de negócio, proponho a solução, construo, apresento à diretoria e mantenho em produção.

Também cuido da **infraestrutura**. Em julho de 2026 tirei os sistemas dos serviços de nuvem e migrei todos para um **servidor próprio dentro da empresa** — bancos, arquivos e autenticação — com proxy reverso, HTTPS, restrição por IP, backup diário e monitoramento.

Curso **Engenharia de Software** na Estácio (formando em 2029). Venho do design — anos criando identidades visuais para marcas antes de migrar para o produto digital. Hoje cuido das duas pontas: o sistema que funciona e a interface que comunica.

---

## 🚀 Sistemas em produção

| Sistema | O que faz | Stack |
|---|---|---|
| 🗂️ **[Sistema de Checklist](https://github.com/ArturGabriel153/Sistema-de-Checklist-Showcase)** | Verificação de conformidade entre lojas — diretoria envia, gerentes e equipe respondem com foto, ocorrências viram fluxo rastreável até a resolução. Checklist por equipamento e painéis com gráficos | React · Node.js · Supabase · JWT · Recharts |
| ✈️ **[Travellogg](https://github.com/ArturGabriel153/Sistema-de-Despesas-Showcase)** | Gestão de despesas de viagens corporativas da diretoria — orçamento em tempo real, comprovantes pela câmera e PDF para prestação de contas | React · Node.js · Supabase · Firebase · Recharts |
| 🖥️ **[Inventário TI 2.0](https://github.com/ArturGabriel153/Sistema-de-Inventario-de-t.i-Showcase)** | Operação completa do time de T.I — equipamentos, manutenções, dispositivos, quadro kanban, prioridade automática e relatórios PDF | React · Node.js · Supabase · Firebase |
| 🏗️ **[Plataforma de Obras](https://github.com/ArturGabriel153/Sistema-de-Controle-de-Obras-Showcase)** | Gestão completa da construção de novas lojas — 14 módulos, contratos, orçamentos e alertas automáticos por e-mail | React · Node.js · Supabase · Firebase |
| 🚗 **[Controle de Veículos](https://github.com/ArturGabriel153/Controle-de-Veiculos-Showcase)** | Gestão da frota corporativa — reservas com aprovação, controle de KM, troca de responsável auditada, termo de assinatura e quiosque em tablet com foto na retirada | React · Node.js · PostgreSQL · JWT |
| 🛡️ **Canal de Denúncias** | Compliance e LGPD — envio anônimo, acompanhamento por protocolo, retenção e anonimização automáticas, 2FA no acesso do administrador e liberação restrita aos endereços da empresa | React · Node.js · Supabase · TOTP |
| 💬 **GCM Conecta** | Mensageiro corporativo que substitui o Microsoft Teams no uso diário — conversas, grupos, menções e diretório da empresa, com isolamento de dados garantido pelo próprio banco | Next.js 15 · Prisma · PostgreSQL RLS · Docker |

> Cada showcase tem README detalhado com problema de negócio, arquitetura, stack e trechos de código real.

---

## 💼 Produtos SaaS

Plataformas próprias, pensadas para serem licenciadas por empresas — cada uma com demonstração guiada no portfólio.

| Produto | O que é | Stack |
|---|---|---|
| 🏠 **[ImobAnalytics AI](https://imobanalytics.vercel.app)** | SaaS de intermediação imobiliária **em produção, com cobrança real**: portal público por imobiliária, CRM, agenda anti-conflito, propostas com aceite online, contratos com assinatura eletrônica, financeiro com comissões automáticas e um agente de IA que qualifica leads | Next.js 15 · Express · Prisma · PostgreSQL · MapLibre · Socket.io · Stripe |
| 📋 **TeamFlow** | SaaS B2B multi-inquilino de produtividade e gestão de equipes — quadros kanban sob medida, chat em tempo real, controle de tempo, relatórios e isolamento por empresa via RLS do PostgreSQL | Next.js 15 · Prisma · PostgreSQL RLS · Redis · NextAuth |

---

## 🔧 Infraestrutura

Servidor **Proxmox** próprio hospedando 6 aplicações, montado e mantido por mim:

- **Docker + Caddy** — cada aplicação em containers, proxy reverso compartilhado com HTTPS automático
- **PostgreSQL + Supabase self-hosted** — bancos, storage e API, tudo local
- **Tailscale Funnel** — exposição pública sem domínio próprio e sem abrir portas no roteador
- **Restrição por IP** no Caddy para os sistemas sensíveis
- **Backup diário automatizado** com 30 dias de retenção
- **Monitoramento** — Uptime Kuma, Beszel, painel de TV com sondas HTTP reais e app de desktop próprio

---

## 🛠️ Ferramentas próprias

| Projeto | O que faz | Stack |
|---|---|---|
| 📊 **InfraMonitor** | Widget de desktop que monitora todos os meus sistemas e o servidor — containers, recursos e disponibilidade real, com alerta quando algo cai | Electron · React · TypeScript |
| ✍️ **AssinaZap** | Insere a assinatura de quem está atendendo em cada mensagem do WhatsApp para computador, sem enviar nada para a internet | AutoHotkey v2 |
| 🎮 **Nebula Strike Arcade** | Trabalho escolar de desviar de meteoros transformado em jogo de nave completo, com pixel art desenhada por código | p5.js · Canvas 2D |

---

## 🧩 Stack

**Frontend** — React · Next.js 15 · TypeScript · JavaScript · HTML5/CSS3 · Tailwind · GSAP · Recharts  
**Backend** — Node.js · Express · Prisma · JWT · NextAuth · Firebase Admin SDK · Socket.io  
**Banco de Dados** — PostgreSQL · Supabase · Redis · Firebase Auth  
**Infra e DevOps** — Proxmox · Docker · Caddy · Nginx · Tailscale · GitHub Actions · Vercel · Render  
**Integrações** — Stripe · Asaas/PIX · Brevo · Google Gemini · Web Push  
**Design** — Figma · Photoshop · Illustrator · Canva

---

## 📫 Vamos conversar

Aberto a parcerias, projetos freelance e conversas sobre tecnologia, produto e negócio.

- ✉ **arturgabriel153@gmail.com**
- 💼 [LinkedIn](https://www.linkedin.com/in/artur-gabriel-4863a9196/)
- ✦ [Behance](https://www.behance.net/arturgabriel) — portfólio de design (10+ projetos)
- 🌐 [Portfólio pessoal](https://portifolio-pessoal-puce-chi.vercel.app/)

---

<div align="center">
  <sub>Engenheiro de Software · Comercial Maranguape · Cursando Engenharia de Software na Estácio</sub>
</div>

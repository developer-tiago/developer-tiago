<picture>
  <source media="(max-width: 600px)" srcset="assets/topo-mobile.svg?v=2">
  <img src="assets/topo.svg?v=2" width="100%" alt="Tiago Paulo, Desenvolvedor Full Stack Pleno. SaaS multi-tenant, APIs REST e integrações entre sistemas. PHP, Laravel, Vue.js, Nuxt.js, TypeScript e Node.js.">
</picture>

Desenvolvo aplicações web e plataformas **SaaS B2B** há mais de 3 anos, do banco de dados à interface. Trabalho principalmente com **PHP/Laravel** e **Vue.js/Nuxt.js**, e também com **Node.js (AdonisJS)** e TypeScript.

📍 Marília, SP · [LinkedIn](https://www.linkedin.com/in/tiago-paulo-nascimento/) · [Instagram](https://www.instagram.com/tiaggo_p/)

## Experiência

<picture>
  <source media="(max-width: 600px)" srcset="assets/trajetoria-mobile.svg?v=2">
  <img src="assets/trajetoria.svg?v=2" width="100%" alt="Linha do tempo. Vitale Prime: ago/2023 a jul/2024 e jul/2025 até hoje. Rotik: ago/2024 a jul/2025. Tomazzo: desde dez/2025. Avint: desde abr/2026.">
</picture>

### Vitale Prime · Full Stack Pleno
Sistema de gestão para clínicas, com mais de **219 mil pacientes** e **105 mil agendamentos**.

- APIs REST em Laravel 13 e PHP 8.4, com arquitetura multi-tenant
- Liderança dos módulos financeiro e de estoque
- Criação dos módulos de internação e de ponto eletrônico com reconhecimento facial
- Front-end em Vue.js com mais de 1.000 componentes e sites em Nuxt 4

<details>
<summary>Primeira passagem, de ago/2023 a jul/2024</summary>
<br>

APIs REST em Laravel e telas a partir do Figma: prescrições, convênios, relatórios com exportação CSV, notificações, chat e hotsite.

</details>

### Rotik · Full Stack
Painel administrativo da plataforma, com **70 clientes ativos** e **100% da cobrança automatizada**.

- Checkout e assinaturas recorrentes com Stripe e Iugu, usando filas e jobs agendados
- Emissão automática de notas fiscais (Notazz) e assinatura digital de contratos (Clicksign)
- Automação de cadastro, vendas e cancelamentos com Pipefy (GraphQL) e Huggy
- API pública com chave de API e JWT

## Produtos próprios

<a href="https://avint.com.br">
<picture>
  <source media="(max-width: 600px)" srcset="assets/avint-mobile.svg?v=2">
  <img src="assets/avint.svg?v=2" width="100%" alt="Avint: gestão multi-tenant para funerárias, 10 aplicações, em produção desde nov/2026. Abrir avint.com.br.">
</picture>
</a>

Co-fundador, com dois sócios. São **10 aplicações**, entre APIs, painel, back-office com CRM, portal do associado e sites white-label.

- Planos funerários, assinaturas e contratos com assinatura digital, integrados a 6 gateways e à Clicksign
- Assistente de ajuda com IA: RAG com Cloudflare Workers AI, Vectorize e Mistral Small
- Mais de 300 arquivos de teste com Japa e Vitest, além de E2E com Playwright
- CI/CD com GitHub Actions e deploy na AWS com Docker

**Observabilidade**

- **Sentry:** erros e performance, com o tempo de cada rota e de cada query SQL
- **Better Stack:** logs centralizados, monitor de disponibilidade da API e alerta quando uma rotina agendada não roda
- **PostHog:** análise de uso do produto no painel

**Em desenvolvimento: emissão de NFS-e nacional em um serviço de filas próprio**

- Node.js 24, BullMQ e Redis, com fila de tempo real separada da fila de lotes
- Proteção contra nota duplicada: resposta perdida é conferida na Sefin antes de reenviar
- Circuit breaker, repetição com espera crescente e limite de envios por certificado
- XML assinado (XMLDSig), conexão mTLS com certificado A1 e dados pessoais cifrados na fila

<a href="https://tomazzo.com.br">
<picture>
  <source media="(max-width: 600px)" srcset="assets/tomazzo-mobile.svg?v=2">
  <img src="assets/tomazzo.svg?v=2" width="100%" alt="Tomazzo: gestão e delivery para pizzarias, em produção desde dez/2026. Abrir tomazzo.com.br.">
</picture>
</a>

Fundador, em produto desenvolvido em dupla. Pedidos de balcão, mesa e delivery, cardápio com pizza meio a meio e loja online com checkout.

**O que desenvolvi**

- API em Laravel com arquitetura em camadas, isolamento multi-tenant e PostgreSQL
- Tom, assistente de ajuda com IA: RAG em Cloudflare Workers, com máscara de dados pessoais
- Modo garçom para celular, cupons de desconto, relatórios com exportação para Excel e taxa de entrega por bairro
- Verificação em duas etapas no back-office, por aplicativo autenticador e e-mail
- Mais de 50 arquivos de teste com PHPUnit e 42 suítes E2E com Playwright, executadas a cada push

**O que o produto também tem, feito em equipe**

- Integração com iFood e 99Food, em fase de homologação
- Leitura do cardápio por foto ou PDF com Gemini, com conferência do dono antes de salvar
- Pagamento online com Stripe Connect: cada loja recebe na própria conta
- Aplicativo desktop para impressão térmica em Windows, macOS e Linux

> O código desses projetos é privado. Posso mostrar e explicar em uma conversa técnica.

## Integrações

| Área | Serviços |
|:--|:--|
| **Atendimento e processos** | Huggy, HelpCenter.io, Pipefy (GraphQL), webhooks de WhatsApp |
| **Contratos e notas fiscais** | Clicksign, Notazz |
| **Pagamentos** | Stripe, Iugu, Asaas, Pagar.me, AbacatePay, Vindi |
| **IA** | Cloudflare Workers AI, Vectorize, Gemini |
| **E-mail e arquivos** | Elastic Email, AWS S3 |
| **Dados cadastrais** | Consulta de CNPJ |

## Stack

| Área | Tecnologias |
|:--|:--|
| **Back-end** | PHP, Laravel, Node.js, AdonisJS, APIs REST, GraphQL, filas e jobs (BullMQ), Sanctum/JWT |
| **Front-end** | Vue.js 3, Nuxt.js (SSR/SSG), TypeScript, Pinia, Tailwind CSS, PrimeVue, DaisyUI |
| **Dados** | MySQL, MariaDB, PostgreSQL, MongoDB, Redis |
| **Testes** | PHPUnit, Japa, Vitest, Playwright |
| **Infra** | Docker, AWS (EC2, S3), Vercel, Cloudflare Workers, GitHub Actions |
| **Observabilidade** | Sentry, Better Stack, PostHog |
| **Arquitetura** | Multi-tenant, arquitetura em camadas, SOLID, Clean Code |

## Outros projetos no ar

[Transportadora Almeida](https://transportadoraalmeida.com.br) · [Rocket Notes](https://rocketnotesproject.netlify.app) · [Food Explorer](https://foodexplorerproject.netlify.app)

<sub>Rocket Notes e Food Explorer podem levar alguns segundos para carregar na primeira visita.</sub>

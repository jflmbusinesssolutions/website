# JFLM Business Solutions — Plano de Deploy

> Planejamento do estado atual até o site no ar. Base: estratégia em [COMPANY-PROFILE.md](COMPANY-PROFILE.md), copy aprovada em [COPY.md](COPY.md).
> Atualizado: jun/2026.

---

## 0. Estado atual (diagnóstico técnico — jun/2026)

| Item | Situação |
|---|---|
| **Stack** | Vite 6 + **HTML estático single-page** + Tailwind (via CDN) + Font Awesome + Google Fonts. **Não é React.** |
| **`index.html`** | 1.383 linhas — ainda é o **template da Santa Podóloga** (nicho podologia). Cor teal `#008E8F`, conteúdo de clínica, ~9 botões WhatsApp da clínica antiga. |
| **`public/images/`** | Contém imagens antigas da Santa Podóloga + **3 logos JFLM já adicionados** (`logomarca-jflm-*.jpeg`). |
| **`robots.txt` / `sitemap.xml`** | Existem mas **vazios (0 bytes)**. |
| **`vite.config.ts`** | ✅ já limpo (sem GEMINI_API_KEY). |
| **`package.json` / metadata** | ✅ já renomeados para `jflm-business`. |
| **Git** | Repo local existe; **sem remote configurado**. Pasta no disco com typo (`website-jfml-business`). |
| **Conteúdo/copy** | ✅ Copy completa e aprovada em PT (COPY.md). Falta IMPLEMENTAR no index.html, em inglês. |
| **Idioma** | Site deve ir ao ar em **inglês (principal)** + botão **PT**. Hoje o template é PT only. |

> Conclusão: o projeto está com a **estratégia e copy 100% prontas**, mas o código ainda é o template antigo. O trabalho de deploy é, na prática, **reconstruir o index.html** com a nova copy/identidade e publicar.

---

## 1. Decisões (✅ TRAVADAS)

| Decisão | Definição |
|---|---|
| **Hospedagem** | ✅ **Vercel** (deploy grátis, build Vite nativo, HTTPS automático, CDN global) |
| **Domínio** | ✅ **jflmbusiness.ca** — usar em canonical, og:url, hreflang, e-mail, schema |
| **i18n EN/PT** | ✅ **Mesma página** — JS leve troca textos via `data-i18n` + objetos `en`/`pt`. EN é o padrão; botão alterna sem recarregar. |
| **Formulário de contato** | ✅ **Formspree** (Vercel não tem form nativo). Envia para businesssolutionsjflm@gmail.com. WhatsApp + telefone bem visíveis ao lado, para o cliente que prefere contato direto. |
| **Reescrever vs. adaptar** | ✅ **Reescrever o index.html** do zero (estrutura de 15 seções). Manter só o esqueleto Vite/Tailwind. |

- [ ] **Pendente menor:** renomear pasta/repo (`website-jfml-business` → corrigir typo `jflm`)? Decisão do usuário (não bloqueia).

> Nota sobre o formulário (Formspree): conta grátis (~50 envios/mês). Criar conta → obter endpoint → apontar o `<form action>` para ele → cada envio chega no Gmail. O formulário NÃO substitui WhatsApp/telefone — convivem.
>
> **Decisão registrada (não revisitar):** avaliamos a alternativa de um script próprio (Vercel Serverless Function + Resend/SendGrid) e descartamos. Para site estático, baixo volume e sem manutenção técnica contínua, o Formspree entrega o mesmo resultado ("envia o formulário para o Gmail") sem código a manter e com menor risco de spam/bloqueio. SMTP do Gmail direto foi descartado (instável, bloqueios do Google).

---

## 2. Fase A — Limpeza do template antigo

- [ ] Remover do `public/images/` todas as imagens da Santa Podóloga (`antes-depois-*`, `capa-santa-*`, `clinica-*`, `especialista-*`, `logo-santa-*`, `mapa-*`, `procedimentos.png`).
- [ ] Manter os 3 logos JFLM já presentes.
- [ ] Esvaziar/recriar `index.html` (manter só o boilerplate Vite + head).
- [ ] Limpar qualquer referência a: WhatsApp `5561993708321`, `@santa.podologa`, endereço Samambaia, Google Maps da clínica, cor teal `#008E8F`.

---

## 3. Fase B — Build do site (index.html novo)

> Implementar as 15 seções de [COPY.md](COPY.md), **em inglês**, com a identidade da Fase 3. Dividida em B1/B2/B3.

### Fase B1 — Fundação visual + topo da página
- [ ] **Setup visual:** paleta no Tailwind config inline — `primary: #D60808`, `dark: #0D0D0D`, gradiente `#820405→#D60808`. Fontes: Archivo (títulos) + Inter (corpo) via Google Fonts (`preconnect` + `display=swap`).
- [ ] **Header fixo** + micro-menu âncora + telefone clicável + botão idioma EN/PT + CTA.
- [ ] **Seção 1 Hero** + **2 Trust Bar** + **3-B faixa Projetos** (placeholder Nível B).
- [ ] Base responsiva mobile-first + estrutura de âncoras (scroll suave).

### Fase B2 — Núcleo de conteúdo (o corpo do site)
- [ ] **Seção 4 Problema** + **5 Solução**.
- [ ] **Seção 6 Serviços** (3 pilares: abas no desktop / acordeão no mobile).
- [ ] **Seção 7 ESA Corrections** (faixa de urgência, gradiente).
- [ ] **Seção 8 Why JFLM** (5 objeções).
- [ ] Placeholders visuais marcados: `[[PROJECT-PHOTOS]]`, `[[CLIENTS-PROJECTS]]`.

### Fase B3 — Conversão, rodapé e mecânica
- [ ] **Seção 9 Prova Social** (estrutura SEM depoimentos fictícios visíveis em produção), **10 Processo**, **11 Emergency 24/7**, **12 About**, **13 FAQ**, **14 CTA/Form**, **15 Footer**.
- [ ] **Formulário** (Formspree) → businesssolutionsjflm@gmail.com, com campo de tipo de serviço.
- [ ] **i18n EN/PT:** dicionário `en`/`pt` + botão de troca, EN default, sem reload.
- [ ] **Links:** WhatsApp `https://wa.me/16479813334`, Instagram `https://www.instagram.com/jflm.business.solutions/` (discreto), e-mail, tel: em todos os pontos.

---

## 4. Fase C — SEO (otimização completa — PRIORIDADE)

> Objetivo: o site precisa ser encontrável no Google para buscas locais de eletricista na GTA. SEO bem-feito é o que gera tráfego orgânico além do Instagram.

**On-page / meta:**
- [ ] `<head>`: title e meta description com keywords + cidade (ex: "Licensed Master Electrician in the GTA | JFLM Business Solutions — 24/7 Emergency").
- [ ] As 5 keywords obrigatórias no texto visível + meta (Electrical Services, Residential & Commercial, Emergency Support, Business Solutions, Licensed and Insured).
- [ ] OG + Twitter cards (imagem de preview com logo JFLM) para compartilhamento.
- [ ] `canonical` + `hreflang` (en/pt) apontando para jflmbusiness.ca.
- [ ] Hierarquia de headings correta (1 H1, H2 por seção) com keywords.
- [ ] Alt text descritivo em todas as imagens (com keywords, sem keyword stuffing).

**Arquivos técnicos:**
- [ ] **`robots.txt`** (hoje vazio) — permitir indexação + apontar sitemap.
- [ ] **`sitemap.xml`** (hoje vazio) — gerar com a URL de jflmbusiness.ca.
- [ ] Favicon a partir do logo JFLM (vários tamanhos).

**Dados estruturados (schema.org JSON-LD) — hoje inexistente:**
- [ ] `LocalBusiness` / `Electrician`: nome, área de atendimento (GTA), telefone, e-mail, horário, geo, licença (ME/ECRA-ESA), redes sociais, priceRange.
- [ ] `Service` para os principais serviços (panel upgrade, EV charger, ESA correction…).
- [ ] **Schema FAQ** na seção 13 (rich snippets no Google).

**SEO local (decisivo para eletricista):**
- [ ] Citar cidades da GTA no texto e meta (Mississauga, Brampton, Toronto, Vaughan, Oakville, Markham…).
- [ ] **Google Business Profile** (ver Fase F) — maior alavanca de SEO local para trades.
- [ ] NAP consistente (Name, Address/Area, Phone) em todo o site + GBP.

---

## 4-B. Fase C2 — Performance / velocidade de carregamento (PRIORIDADE)

> Objetivo: carregamento rápido. Impacta diretamente conversão (cliente em emergência não espera página lenta) e ranking no Google (Core Web Vitals são fator de SEO). Meta: **Lighthouse Performance ≥ 90** e LCP < 2.5s.

**Imagens (maior ofensor hoje — as antigas tinham 1–2 MB cada):**
- [ ] Comprimir todas as imagens; converter para **WebP** (ou AVIF) com fallback.
- [ ] `loading="lazy"` em imagens abaixo da dobra; imagem do hero com `fetchpriority="high"`.
- [ ] Definir `width`/`height` para evitar layout shift (CLS).
- [ ] Servir tamanhos responsivos (`srcset`) — não mandar imagem desktop para mobile.

**CSS / JS / fontes:**
- [ ] **Tailwind: sair do CDN.** O CDN do Tailwind é pesado e não recomendado em produção — instalar via build e **purgar** classes não usadas (CSS final mínimo).
- [ ] Carregar Font Awesome só com os ícones usados (ou trocar por SVG inline / ícones leves) — a lib cheia é pesada.
- [ ] Google Fonts: `preconnect` + `display=swap` + só os pesos usados (Archivo + Inter).
- [ ] Minificar HTML/CSS/JS no build (Vite já faz no `build`).
- [ ] JS de i18n leve e sem dependências pesadas.

**Entrega / infra (Vercel ajuda):**
- [ ] Vercel já entrega via CDN + Brotli/Gzip + HTTP/2 — confirmar ativo.
- [ ] Cache headers para assets estáticos.
- [ ] Evitar bibliotecas desnecessárias herdadas do template antigo.

**Validação:**
- [ ] Rodar **Lighthouse** (Performance, SEO, Accessibility, Best Practices) — alvo ≥ 90 em todas.
- [ ] Testar com PageSpeed Insights (mobile + desktop) e checar Core Web Vitals (LCP, CLS, INP).

---

## 5. Fase D — Conteúdo real (🔴 depende de coleta — ver checklist COPY.md)

- [ ] **Depoimentos reais** → substituir/ remover seção 9. **Não publicar fictício.**
- [ ] **Fotos reais** dos trabalhos → substituir stock (`[[PROJECT-PHOTOS]]`).
- [ ] **Projetos de grande porte** → definir Nível A/B/C com o Jason (`[[CLIENTS-PROJECTS]]`).
- [ ] Confirmar que nome "Jason Radeska" NÃO aparece em nenhum lugar (texto, alt, metadados).

---

## 6. Fase E — QA antes do go-live

- [ ] Rodar `npm run build` + `npm run preview` sem erros.
- [ ] Testar em mobile real (iOS + Android) e desktop.
- [ ] Todos os `tel:` e `wa.me` funcionando.
- [ ] Formulário enviando para o e-mail certo (teste real).
- [ ] Botão EN/PT trocando todas as seções.
- [ ] Acessibilidade: contraste (vermelho só em títulos/botões), alt em imagens, navegação por teclado.
- [ ] Performance: comprimir imagens (as antigas tinham 1–2 MB cada — otimizar antes de subir), Lighthouse ≥ 90.
- [ ] Conferir keywords obrigatórias presentes no texto visível + meta.

---

## 7. Fase F — Deploy e pós (Vercel + jflmbusiness.ca)

- [ ] Criar repositório remoto (GitHub) + push.
- [ ] Conectar à **Vercel**, configurar build (`npm run build`, output `dist`).
- [ ] Apontar **jflmbusiness.ca** na Vercel (DNS) + HTTPS automático.
- [ ] Configurar **Formspree** e testar envio real → businesssolutionsjflm@gmail.com.
- [ ] Submeter `sitemap.xml` ao **Google Search Console** (verificar propriedade do domínio).
- [ ] Criar/validar **Google Business Profile** (GTA) — alavanca SEO local nº1 para eletricista.
- [ ] Atualizar link do site na bio do Instagram (jflmbusiness.ca).
- [ ] Manter assinatura/rodapé Resili (resilisevenn.com.br), se padrão da agência.

---

## Ordem recomendada

**A (limpeza)** → **B (build)** → **C SEO + C2 performance** → **E (QA com placeholders)** → publicar **soft launch** na Vercel → **D (conteúdo real conforme chega)** → **F (Search Console + GBP)**.

> O site pode ir ao ar em soft launch com placeholders marcados, MAS sem depoimentos fictícios visíveis. Conteúdo real (fotos, depoimentos, projetos) entra incrementalmente sem bloquear o lançamento da estrutura.

---

*Documento vivo. Atualizar conforme decisões de hospedagem/domínio forem tomadas.*

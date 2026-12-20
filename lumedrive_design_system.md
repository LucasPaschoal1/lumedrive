---
name: "LumeDrive"
description: "Palco escuro em grafite fosco e neutro para criadores audiovisuais espelharem pastas do Google Drive em galerias de entrega com cara de estúdio."
---

## Overview

LumeDrive é uma plataforma SaaS multi-tenant para fotógrafos, videomakers e storytellers que transforma pastas do Google Drive em galerias de entrega com estética de estúdio, sem cobrança dupla de armazenamento.

A interface adota o **Minimalismo Editorial em Palco Escuro** (sala de edição / cinema SaaS): superfícies em grafite fosco e neutro recuam completamente para que a fotografia, o vídeo e o conteúdo vertical ocupem 100% da atenção.

Regras inegociáveis do sistema:
- **100% cores sólidas.** Zero degradês (no gradients), zero brilhos neon, zero `backdrop-blur` e zero sombras pesadas.
- **Hierarquia por camadas tonais e bordas sutis** (`1px solid rgba(244, 245, 247, 0.14)`).
- **Tom de voz direto, calmo, limpo, pragmático e levemente editorial** em Português do Brasil (PT-BR).

## Colors

O sistema opera em modo escuro nativo com grafites neutros de baixo contraste de fundo e alto contraste tipográfico (WCAG AA+), além de um bloco editorial claro (`paper-light`) para respiro pontual e três cores de destaque sólidas por perfil de criador.

- **Background (`bg`):** `#0E1013` — palco escuro principal.
- **Surface (`surface`):** `#14171C` — cards, painéis e molduras de galeria.
- **Elevated (`elevated`):** `#1C2028` — estados ativos, abas selecionadas e elementos elevados.
- **Paper Light (`paper-light`):** `#F5F2EC` — contraste editorial claro pontual.
- **Perfis (Accent Switcher):** Âmbar (`#E59E0D`) para Fotógrafo, Terracota (`#D45B26`) para Videomaker e Petrol (`#0E7F91`) para Storyteller.

```yaml
colors:
  bg: "#0E1013"
  on-bg: "#F4F5F7"
  surface: "#14171C"
  on-surface: "#F4F5F7"
  elevated: "#1C2028"
  on-elevated: "#F4F5F7"
  paper-light: "#F5F2EC"
  on-paper-light: "#121212"
  border-subtle: "#2A2E35"
  ink: "#F4F5F7"
  ink-dark: "#121212"
  ink-secondary: "#D0D5DD"
  ink-muted: "#A3ABB8"
  primary: "#E59E0D"
  on-primary: "#121212"
  accent-photo: "#E59E0D"
  on-accent-photo: "#121212"
  accent-video: "#D45B26"
  on-accent-video: "#121212"
  accent-story: "#0E7F91"
  on-accent-story: "#FFFFFF"
```

## Typography

A tipografia combina precisão geométrica de interface com acento editorial e clareza técnica tabular:
- **Logotipo (`brand`):** `Montserrat` (800 para **LUME**, 300 para **DRIVE**).
- **Títulos de Interface:** `Plus Jakarta Sans` (Bold 700, tracking `-0.03em`).
- **Destaques / Capas Editoriais:** `Instrument Serif` (Italic 400).
- **Corpo e UI:** `Inter` (400 / 500, `15px–17px`).
- **Contadores, preços e metadados:** `JetBrains Mono` (500, `tabular-nums`, `12px–14px`).

```yaml
typography:
  display-lg:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 56px
    fontWeight: 700
    lineHeight: 62px
    letterSpacing: -1.68px
  display-lg-mobile:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 32px
    fontWeight: 700
    lineHeight: 38px
    letterSpacing: -0.96px
  headline-lg:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 36px
    fontWeight: 700
    lineHeight: 42px
    letterSpacing: -1.08px
  headline-lg-mobile:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 28px
    fontWeight: 700
    lineHeight: 34px
    letterSpacing: -0.84px
  headline-md:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 24px
    fontWeight: 700
    lineHeight: 30px
    letterSpacing: -0.72px
  title-lg:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 20px
    fontWeight: 700
    lineHeight: 26px
    letterSpacing: -0.4px
  editorial-lg:
    fontFamily: "Instrument Serif"
    fontSize: 56px
    fontWeight: 400
    lineHeight: 62px
    letterSpacing: -0.5px
  editorial-lg-mobile:
    fontFamily: "Instrument Serif"
    fontSize: 32px
    fontWeight: 400
    lineHeight: 38px
    letterSpacing: -0.25px
  editorial-md:
    fontFamily: "Instrument Serif"
    fontSize: 28px
    fontWeight: 400
    lineHeight: 34px
    letterSpacing: 0px
  body-lg:
    fontFamily: "Inter"
    fontSize: 17px
    fontWeight: 400
    lineHeight: 26px
    letterSpacing: 0px
  body-md:
    fontFamily: "Inter"
    fontSize: 15px
    fontWeight: 400
    lineHeight: 23px
    letterSpacing: 0px
  label-lg:
    fontFamily: "Inter"
    fontSize: 15px
    fontWeight: 500
    lineHeight: 20px
    letterSpacing: 0px
  label-md:
    fontFamily: "Inter"
    fontSize: 14px
    fontWeight: 500
    lineHeight: 18px
    letterSpacing: 0px
  label-sm:
    fontFamily: "Inter"
    fontSize: 12px
    fontWeight: 500
    lineHeight: 16px
    letterSpacing: 0.24px
  mono-md:
    fontFamily: "JetBrains Mono"
    fontSize: 14px
    fontWeight: 500
    lineHeight: 20px
    letterSpacing: 0px
  mono-sm:
    fontFamily: "JetBrains Mono"
    fontSize: 12px
    fontWeight: 500
    lineHeight: 16px
    letterSpacing: 0px
```

## Layout & Spacing

O layout segue um **Grid Fixo Centralizado** no desktop (`max-w-6xl`, `1152px` a `1200px`) com 12 colunas e respiro generoso entre seções, colapsando para coluna única fluida no mobile (`390px`, margem lateral de `20px`). Base de espaçamento estrita de `4px`.

```yaml
spacing:
  base: 4px
  xs: 4px
  sm: 8px
  md: 12px
  lg: 16px
  xl: 24px
  2xl: 32px
  3xl: 48px
  4xl: 64px
  section: 96px
```

## Elevation & Depth

**Camadas tonais e bordas sutis (sem sombras pesadas).** A profundidade é comunicada exclusivamente pela progressão de grafites sólidos (`#0E1013` → `#14171C` → `#1C2028`) e por linhas divisórias de `1px` com `rgba(244, 245, 247, 0.14)`. Não utilize `box-shadow` difuso, brilhos neon ou `backdrop-filter: blur`.

## Shapes

Raios de borda contidos e precisos para manter o caráter técnico de estúdio: `6px` em botões, chips e inputs; `8px` em miniaturas e containers internos; `12px` em cards de plano e molduras de prévia de galeria.

```yaml
rounded:
  sm: 6px
  DEFAULT: 8px
  md: 8px
  lg: 12px
  full: 9999px
```

## Motion & Micro-interaction

Movimento contido, seco e respeitoso a `prefers-reduced-motion: reduce`. Apenas `opacity`, `transform` e `background-color`/`color` são animados. Trocas de aba no Seletor de Perfis e marcação de favoritas (`♥`) respondem em `120ms`.

```yaml
motion:
  state-change:
    duration: 120ms
    delay: 0ms
    timingFunction: ease-out
  surface-enter:
    duration: 220ms
    delay: 0ms
    timingFunction: cubic-bezier(0.2, 0, 0, 1)
  surface-exit:
    duration: 150ms
    delay: 0ms
    timingFunction: cubic-bezier(0.3, 0, 1, 1)
```

## Voice & Content Strategy

- **Tom de voz:** Direto, calmo, limpo, pragmático e levemente editorial. Sem jargão corporativo ("otimize seu workflow", "sinergia"), sem exageros ("revolucionário") e sem vender como ERP/CRM.
- **Capitalização:** Sentence case em títulos, botões e abas.
- **Verbos de ação:** Botões sempre com verbos diretos ("Testar modo demo", "Ver galeria demo", "Começar agora", "Baixar seleção"). Nunca "Clique aqui" ou "Saiba mais".
- **Números e preços:** Sempre em `JetBrains Mono` com `tabular-nums` (`R$ 24,90/mês`, `148 fotos`, `04:18`).

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Button** → `@components/button.html` — `button-primary`, `button-icon`, `button-with-icon`
- **Card** → `@components/card.html` — `card-elevated`, `card-action`, `card-interactive`, `card-interactive-2`
- **Tabs** → `@components/tabs.html` — `tabs-horizontal`, `tabs-with-icon`
- **Typography** → `@components/typography.html` — `typography-display`, `typography-body`, `typography-label`

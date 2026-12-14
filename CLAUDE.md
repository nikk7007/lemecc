# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

Landing page estática para **Leme Contabilidade** — escritório de contabilidade online voltado a PMEs brasileiras. Objetivo: atrair e converter novos clientes.

## Como rodar

Abrir `index.html` diretamente no browser, ou usar um servidor local:

```bash
# Python (qualquer diretório)
python -m http.server 8080

# Node (se npx disponível)
npx serve .
```

Não há build step, bundler, framework, ou dependências de pacote.

## Arquitetura CSS

Todo o CSS está em `css/main.css`, um arquivo só (sem `@import`, para não atrasar o carregamento). As seções são separadas por comentários de cabeçalho, nesta ordem: variáveis, reset, animações, layout, botões, header, hero, contadora, benefícios, passos, planos, contato, rodapé e responsivo.

**Regra:** **todos** os breakpoints ficam no bloco "responsivo", no fim do arquivo. Não adicionar media queries junto dos componentes.

**Cache:** CSS e JS ficam 7 dias em cache. Ao alterar `main.css` ou `main.js`, incrementar o `?v=` no `index.html` e no `404.html`.

## Contato

Não há formulário. A seção de contato (`#contato`) é focada no WhatsApp: três métodos (WhatsApp, e-mail, horário) e um CTA grande para o WhatsApp. Decisão de produto: sem um processo para tratar leads de formulário, toda conversão vai direto para o WhatsApp.

## Identidade visual

Definida em `assets/colors.md` e aplicada via variáveis em `css/main.css`:

- Destaque: `#6ec1e4`
- Hover/escurecido: `#5aaed0`
- Fundo: branco / `#f7f9fb` (seções alternadas)
- Texto: `#111111`

## CTAs e WhatsApp

Todos os botões de conversão apontam para `https://wa.me/5519987834833` — (19) 98783-4833 —, parte deles com mensagem pré-definida via query string.

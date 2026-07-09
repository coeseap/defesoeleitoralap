# Defeso Eleitoral 2026 - Expofeira

Página estática em HTML/CSS para publicação no GitHub Pages.

## Estrutura

- `index.html`: página principal.
- `assets/`: marcas da Expofeira usadas no layout.
- `.nojekyll`: evita processamento pelo Jekyll no GitHub Pages.
- `.github/workflows/deploy-pages.yml`: workflow opcional para publicar automaticamente pelo GitHub Actions.

## Como publicar no GitHub Pages

1. Crie um repositório no GitHub.
2. Envie todo o conteúdo desta pasta para a raiz do repositório.
3. No GitHub, acesse `Settings > Pages`.
4. Em `Build and deployment`, escolha `GitHub Actions`.
5. Faça push na branch `main`.
6. O workflow `Deploy static site to GitHub Pages` publicará a página.

## Observações

Esta página é uma peça visual estática: não usa JavaScript, formulários, botões de interação ou dependências externas.

O conteúdo foi organizado para leitura, revisão e impressão com base na Cartilha de Defeso Eleitoral 2026 da Casa Civil / SECOM-AP e no Guia Rápido da SECOM/AP.

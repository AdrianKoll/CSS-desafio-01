# API Forge — Landing Page (Desafio de CSS · DIO)

Landing page de um curso fictício de **Backend Python com FastAPI**, criada com **HTML e CSS puros** como solução própria para o primeiro desafio da Trilha de CSS da DIO.

Projeto original de referência: [digitalinnovationone/trilha-css-desafio-01](https://github.com/digitalinnovationone/trilha-css-desafio-01)

## O que foi feito

- Header fixo (`position: sticky`) com efeito de blur e links com sublinhado animado
- Hero com gradiente, texto em degradê e janela de terminal desenhada só com CSS
- Seção de benefícios com **CSS Grid** responsivo (`auto-fit` + `minmax`)
- Acordeão sem JavaScript, usando `<details>` e `<summary>`
- Planos de preço com destaque para o plano principal
- Layout 100% responsivo (media queries) e suporte a `prefers-reduced-motion`
- Acessibilidade: link "pular para o conteúdo", `:focus-visible`, HTML semântico e `aria-label`

## Conceitos de CSS aplicados

Variáveis CSS · Flexbox · Grid · `clamp()` · transições · `@keyframes` · pseudo-elementos · pseudo-classes · gradientes · `backdrop-filter`

## Como rodar

Basta abrir o `index.html` no navegador. Não há dependências.

```bash
git clone https://github.com/AdrianKoll/<nome-do-repositorio>.git
cd <nome-do-repositorio>
# abra index.html no navegador
```

## Como publicar

1. Crie o repositório no GitHub e envie os arquivos (`git init`, `git add .`, `git commit`, `git push`)
2. Em **Settings → Pages**, escolha a branch `main` e a pasta raiz para ter o link online

## Ideias de evolução

- Menu hambúrguer no mobile (checkbox hack em CSS)
- Modo claro/escuro com `prefers-color-scheme`
- Seção de depoimentos e FAQ
- Fork do original e comparação com o protótipo do Figma

## Autor

Adrian · [github.com/AdrianKoll](https://github.com/AdrianKoll)

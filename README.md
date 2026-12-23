# Jorge Guilherme — Portfólio

Portfólio pessoal estático em português (Brasil), com direção visual minimalista em branco, preto e tons neutros. Construído com HTML, CSS e JavaScript puro, sem dependências ou etapa de build.

## Conteúdo

- Apresentação pessoal e introdução.
- Sobre, princípios de trabalho e abordagem.
- Projetos PG Tech ADM, Trajeto Web e Eliane Fashion.
- Filtros de projetos e navegação responsiva.
- Acessibilidade básica, página 404, favicon e metadados de compartilhamento.
- Publicação automática no GitHub Pages pelo GitHub Actions.

## Estrutura

```
.
├── .github/workflows/deploy.yml
├── 404.html
├── favicon.svg
├── index.html
├── robots.txt
├── script.js
├── styles.css
└── README.md
```

## Executar localmente

Abra `index.html` ou execute na raiz:

```bash
python -m http.server 8000
```

Acesse http://localhost:8000.

## Publicação

O workflow `.github/workflows/deploy.yml` publica o conteúdo da raiz na branch `main` a cada push e permite execução manual pela aba **Actions**.

O endereço publicado é:
https://wcommnett-gif.github.io/Portfolio.Jorge.Gui/

## Personalização

- Conteúdo e estrutura: `index.html`
- Cores, tipografia e responsividade: `styles.css`
- Menu, filtros e ano automático: `script.js`

Atualize as descrições e os links dos projetos à medida que suas páginas e funcionalidades estiverem prontas.

## Segurança e privacidade

Este é um site estático. Não possui login, banco de dados, formulários de envio ou processamento de credenciais. Não requer segredos ou chaves para ser publicado.

## Antes de divulgar

Revise os textos, confirme os canais de contato e teste a experiência nos dispositivos e navegadores desejados.

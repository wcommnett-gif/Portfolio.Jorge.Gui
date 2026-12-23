# Jorge Guilherme — Portfólio

Site-portfólio estático em português (Brasil), desenvolvido com HTML, CSS e JavaScript puro. Não exige Node.js, instalação de dependências ou etapa de build.

## O que está incluído

- Layout responsivo para desktop, tablet e celular.
- Navegação mobile acessível por teclado.
- Seções de apresentação, sobre, projetos, processo e contato.
- Filtros interativos para os projetos.
- Metadados básicos para compartilhamento e SEO.
- Ícone SVG, página 404 e `.nojekyll`.
- Publicação automatizada no GitHub Pages via GitHub Actions.

## Estrutura

```
.
├── .github/
│   └── workflows/
│       └── deploy.yml
├── 404.html
├── favicon.svg
├── index.html
├── robots.txt
├── script.js
├── styles.css
└── README.md
```

## Executar localmente

Abra `index.html` no navegador. Para uma experiência mais próxima de um servidor web, execute na raiz:

```bash
python -m http.server 8000
```

Depois acesse http://localhost:8000.

## Publicação

O workflow em `.github/workflows/deploy.yml` publica o conteúdo da raiz no GitHub Pages a cada push na branch `main` e também pode ser executado manualmente em **Actions**.

1. Abra **Settings → Pages** no repositório.
2. Em **Build and deployment**, selecione **GitHub Actions** como source, caso ainda não esteja selecionado.
3. Faça merge/publicação na branch `main` e acompanhe o workflow **Deploy portfolio to GitHub Pages** em **Actions**.
4. Quando a publicação terminar, consulte a URL exibida no ambiente **github-pages** ou em **Settings → Pages**.

## Personalização

Edite o conteúdo de `index.html`, as cores e os componentes visuais em `styles.css`, e os comportamentos em `script.js`. Atualize também os metadados de compartilhamento no `<head>` quando definir um domínio próprio.

## Segurança e privacidade

Este é um site estático e não implementa login, banco de dados, formulários de envio ou processamento de credenciais. Nenhuma chave ou segredo é necessário para executar o site. O botão de contato direciona para o perfil público do GitHub.

## Validações

Antes de divulgar, revise os textos e a descrição dos projetos, confirme os links de contato e teste a página nos navegadores e tamanhos de tela que pretende atender.

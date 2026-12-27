# Cores dos Mestres — página de vendas

120 obras clássicas para colorir pelas letras (A–H), PDF para imprimir, 4 a 10 anos.

## Como publicar
- **GitHub Pages:** suba esta pasta para um repositório e ative Settings → Pages → branch `main`, pasta `/ (root)`.
- **Vercel:** importe o repositório; framework "Other", sem build, output na raiz.

## Antes de anunciar
1. Troque os links de checkout no bloco `CORES_CONFIG` do `index.html` (placeholders `#checkout-...`).
2. Confira o e-mail de suporte no rodapé.
3. Revise `privacidade.html` e `termos.html` (modelos simples).

Estrutura: `index.html` (página), `img/` (imagens da página e grades), `obras/` (120 miniaturas do catálogo).

## Subindo no GitHub (importante)
- Extraia o ZIP e suba o **conteúdo extraído** (index.html, img/, obras/, privacidade.html, termos.html) — **não** suba a pasta de fora, senão a página fica dentro de uma subpasta e as imagens quebram.
- Confira no repositório que as pastas `img/` e `obras/` foram junto, com todos os arquivos.
- Arrastar muitos arquivos de uma vez no GitHub pode falhar ou subir incompleto: se faltar imagem, suba em partes (primeiro index.html + img/, depois obras/ em lotes) e confira a contagem de arquivos.

# Pagina-Relacionamento-Vendas

Página de vendas do ebook de relacionamentos **Reconquista Sem Joguinhos** (PDF, 35 páginas), no mesmo estilo visual da Pagina-Saude-Vendas.

- Arquivo único e autossuficiente: `index.html` (CSS inline, responsivo, sem dependências externas).
- Preço exibido: R$19,90 (âncora R$39,90), garantia de 7 dias, bônus digitais incluídos na oferta.

## Como colocar o link de checkout

Os botões de compra apontam para `#oferta` por enquanto. Para ativar as vendas:

1. Abra o `index.html` e procure pelos comentários `CHECKOUT`.
2. Troque cada `href="#oferta"` dos botões pelo link do seu checkout (Kiwify, Hotmart, Eduzz etc.).
3. Faça commit/push da alteração — se o GitHub Pages estiver ativo na branch `main`, a página atualiza sozinha em alguns minutos.

## GitHub Pages

Para deixar a página no ar: no repositório, vá em **Settings → Pages**, selecione **Deploy from a branch**, branch `main`, pasta `/ (root)` e salve. A URL ficará no formato `https://airtoncavalcante-dev.github.io/Pagina-Relacionamento-Vendas/`.

## Observações

- Sem depoimentos inventados, contadores falsos ou promessa de resultado garantido.
- A página inclui aviso de que o material não substitui terapia.

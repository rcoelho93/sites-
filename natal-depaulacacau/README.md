# De Paula Cacau | Natal 2026

Página de vendas estática da Coleção de Natal 2026 (chocolates e sobremesas).

## Estrutura
- `index.html`: página completa (HTML, CSS e JavaScript no mesmo arquivo).
- `img/`: fotos dos produtos e das fundadoras, em WebP.

## Onde alterar
- **Número do WhatsApp:** constante `WHATS` no início do `<script>` (formato `55` + DDD + número).
- **Produtos, preços e descrições:** listas `choc` (chocolates) e `sob` (sobremesas) no mesmo script.
- **Prazo da contagem regressiva:** variável `end` (hoje 18/12/2026, 23h59, horário de Brasília).

## Publicação no GitHub Pages
1. Envie o conteúdo desta pasta para a raiz do repositório.
2. Em Settings > Pages, escolha "Deploy from a branch", branch `main`, pasta `/ (root)`.
3. O endereço fica disponível em `https://<usuario>.github.io/<repositorio>/`.

Não há dependências nem etapa de build. Nenhuma credencial é usada.

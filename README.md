# Atalho · páginas dos e-books

Site estático, grátis, no GitHub Pages. Sem servidor, sem limite de CPU.

```
/                    vitrine da marca (lista os e-books)
/agentes-ia/         e-book 1: Agentes de IA no Dia a Dia
/_modelo/            modelo para o próximo e-book (copiar a pasta)
```

## Lançar um e-book novo

1. Copie `_modelo/` para uma pasta com o nome curto do e-book (sem acento, com hífen).
2. Troque todos os `{{CAMPOS}}` do `index.html` e do `privacidade.html`.
3. Coloque a capa como `capa.jpg` na pasta.
4. Cole o link do checkout da Cakto em `{{CHECKOUT_URL}}`.
5. Ative o pixel da Meta (instruções no topo do `index.html`).
6. Adicione um bloco na vitrine (`/index.html`).
7. Publique (commit na branch main). Em 1 ou 2 minutos a página está no ar.

## Regras

- O PDF do e-book **nunca** entra aqui. O repositório é público; a entrega é da Cakto.
- Nada de senhas, tokens ou dados de clientes neste repositório.

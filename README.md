# Minha Watchlist

Painel pessoal de filmes e séries, publicado pelo GitHub Pages a partir do branch `main`.

- `index.html`: a página, com os cards já montados.
- `data.json`: os mesmos títulos em formato de dados.
- `status.json`: o que já foi assistido. Vale para todos os aparelhos.

## Marcar como assistido

O botão "Quero ver / Assistido" grava a marcação no aparelho onde foi clicado.
Enquanto ela não estiver no `status.json`, a página mostra o aviso
"N marcações estão só neste aparelho" e o botão "Copiar marcações".
O texto copiado termina com um JSON `{"id": "visto"}`; basta juntar essas entradas
em `status.status` e publicar. Depois disso a marcação aparece em qualquer aparelho,
e a cópia local some sozinha porque passa a ser igual à do arquivo.

Uma marcação feita no aparelho sempre prevalece sobre o `status.json` naquele aparelho,
então nada que já foi marcado se perde.

## Filtros

Plataformas e gêneros dos filtros são calculados no navegador a partir da lista
"Onde assistir" e dos gêneros de cada card. Ao adicionar um título novo, basta montar o
card como os outros; os filtros se ajustam sozinhos.

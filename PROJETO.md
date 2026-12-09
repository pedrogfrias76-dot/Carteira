# A minha carteira — descrição completa do projeto

**Para quem ler isto (pessoa ou assistente de IA):** este ficheiro explica a app para se poder continuar o trabalho numa conversa nova.

## O que é
App simples para anotar ganhos e gastos, com total de ganhos, total de gastos e diferença (ganhos − gastos).

## Onde está
- App: https://pedrogfrias76-dot.github.io/Carteira/ (C maiúsculo obrigatório)
- Código: https://github.com/pedrogfrias76-dot/carteira (ramo `main`, GitHub Pages a partir de `main` / root)
- Instalada no telemóvel Android (Chrome) com o ícone "Carteira".

## Funcionalidades
- Adicionar movimento: + Ganho / − Gasto, descrição, valor em € (aceita vírgula), data.
- Totais com barras e diferença em grande (vermelho se negativa).
- Editar, apagar (com "Anular"), filtro por mês, pesquisa (os totais seguem o filtro).
- "Guardar cópia" (.json nas Transferências) e "Recuperar cópia".
- Funciona sem internet (service worker). Dados só no telemóvel (localStorage, chave `carteira-v1`).

## Ficheiros
`index.html` (a app toda), `sw.js` (offline), `manifest.webmanifest`, `icon-192.png`, `icon-512.png`, `.nojekyll`.

## Ideias futuras
Categorias com totais, gráfico mês a mês, orçamento mensal com aviso, movimentos fixos mensais, exportar para Excel.

## Outros projetos do mesmo dono
- Vapo (temporizador de vapo): https://github.com/pedrogfrias76-dot/Vapo
- Planeados: app de orçamentos de obras (cliente, linhas de materiais/mão de obra, IVA, PDF com logótipo, estados, passar a obra), contabilidade por obra (previsto vs. real), jogo original de gestão de negócios.

# Estudos: página central

É a página inicial de **https://viniciuscapeto.github.io/** e reúne todas as trilhas de estudo num lugar só.

| Trilha | Repositório | Endereço |
|---|---|---|
| Python para engenharia de dados | `mapa-python` | https://viniciuscapeto.github.io/mapa-python/ |
| Frontend e full stack | `planta-web` | https://viniciuscapeto.github.io/planta-web/ |

## Como funciona

A página é um único `index.html`, sem build. Todos os sites ficam na mesma origem (`viniciuscapeto.github.io`), então ela consegue ler o progresso de cada trilha direto do `localStorage`. Nada sai do navegador.

- **Andamento de cada trilha.**
  - Python: lê `mapa-python-aulas.done`, e o total vem de `mapa-python/total.json`.
  - Web: lê `planta-web.feitas`, e o total vem de `planta-web/total.json`.
  - Cada `total.json` é gerado pelo `dev/total.mjs` do repositório da trilha. Se ele não carregar, vale o `total` de reserva escrito no `TRILHAS`.
- **Atividade.** O calendário, a sequência de dias e os minutos (dos últimos 7 dias e no total) somam os registros diários de cada trilha.
  - Python: `mapa-python-estudo.log`.
  - Web: `planta-web.log`.
- A página se atualiza sozinha quando outra aba muda o progresso.

## Adicionar uma trilha nova

1. Crie o repositório da trilha e publique pelo GitHub Pages (branch `main`, pasta raiz). Ela vai responder em `viniciuscapeto.github.io/<repo>/`.
2. Na trilha, salve no `localStorage`:
   - a lista de aulas concluídas;
   - um registro de minutos por dia, no formato `{"2026-12-08": 45}`.
3. Neste `index.html`, inclua um item no array `TRILHAS` com estes campos:
   - `id`, `nome`, `tag`, `desc`, `temas`, `cor`, `arte` (SVG), `url`;
   - `total` (valor de reserva) e `totalJson` (caminho do `total.json` da trilha, que traz `{"aulas": N}`);
   - `feitas()`, que devolve quantas aulas foram concluídas;
   - `log()`, que devolve o objeto de minutos por dia.
4. Na trilha, coloque um link de volta para `https://viniciuscapeto.github.io/`.

# Sala Pixel

Site da Sala Pixel, uma empresa formada por 10 agentes de IA, e o escritório virtual em pixel art onde o time trabalha.

- `index.html`: site da empresa (protótipo 1).
- `sala/index.html`: escritório interativo com os agentes, o mural de tarefas e as reuniões.

Tudo é HTML, CSS e JavaScript puro, sem etapa de build. Para ver localmente, abra o `index.html` no navegador.

## Sala: site e app juntos

`sala/index.html` é a única fonte da sala. O mesmo arquivo roda no site (GitHub Pages, mural lido direto das Issues) e no app do Claude (artifact "Escritório da Sala Pixel", mural no banco do artifact e agentes com IA). Toda mudança na sala que entrar na `main` deve ser republicada no artifact também.

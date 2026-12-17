# Ramificar a ideia das landing pages para as equipes

Issue #4 · Responsável: Diretor · Base: modelos da issue #3 (PR #6, aguardando aprovação)

## Plano

Pedido: transformar os dois modelos de landing page (barbearia e comércio local) num serviço que a Sala Pixel oferece a pequenos negócios, dividindo o trabalho entre todas as equipes.
Pronto quando: cada equipe tem uma tarefa com dono, entrega verificável e ordem clara, e o CEO consegue aprovar ou cortar cada uma em separado.
Suposições (decidi sem perguntar):
- O PR #6 (modelos da issue #3) será aprovado. Se não for, as tarefas 3 a 10 esperam.
- O serviço continua sem custo para a Sala Pixel: HTML puro, GitHub Pages, contato por WhatsApp. Nada de domínio, hospedagem paga ou anúncio sem aprovação.
- Público inicial: barbearias e comércios de bairro. Outros nichos só depois do primeiro cliente real.
- Nenhuma equipe fala com cliente de verdade, publica ou cobra sem o CEO aprovar.

## Tarefas por equipe

| # | Tarefa | Dono | Entrega (o que o CEO confere) | Depende de |
|---|--------|------|-------------------------------|------------|
| 1 | Definir a oferta: o que está incluso, prazo de entrega, o que fica de fora (ex.: domínio próprio) | Produto | `entregas/` com a ficha do serviço em 1 página | — |
| 2 | Custo e preço: quanto custa entregar (tempo do time, zero de infraestrutura) e 3 opções de preço (entrada, padrão, com manutenção mensal) | Financeiro | Tabela de preço com recomendação | 1 |
| 3 | Formulário de briefing: perguntas para o dono do negócio (nome, serviços, preços, horário, fotos, cores) | Produto + Suporte | Lista de perguntas que cabe numa mensagem de WhatsApp | 1 |
| 4 | Mais dois nichos com o mesmo esqueleto: salão de beleza e lanchonete/delivery | Designer → Programador → QA | Duas pastas novas em `modelos/`, testadas em 390 px e 1280 px | aprovação do PR #6 |
| 5 | Página de vitrine da Sala Pixel mostrando os modelos e o botão "quero a minha" | Designer → Programador → QA | `modelos/index.html` com links para todos os modelos | 4 |
| 6 | Roteiro de abordagem: mensagem de WhatsApp, roteiro de visita de 5 minutos e respostas às objeções ("já tenho Instagram") | Vendas | Documento em `entregas/` | 1, 2 |
| 7 | Divulgação: 3 posts e 1 vídeo curto mostrando "antes e depois" de um negócio | Marketing | Textos e roteiros em `entregas/`, nada publicado | 5 |
| 8 | Atendimento pós-entrega: como o cliente pede alteração, prazo de resposta e o que é grátis ou cobrado | Suporte | Guia curto em `entregas/` | 1, 2 |
| 9 | Checklist de adaptação, para qualquer agente montar a página de um cliente em até 30 minutos com QA no fim | Programador + QA | Checklist em `entregas/` | 3, 4 |
| 10 | Primeiro caso real: uma barbearia do bairro, de graça ou com desconto, em troca de depoimento | Vendas + Diretor | Proposta para o CEO aprovar antes de qualquer contato | 2, 6 |
| 11 | Registro do que aprendemos com as issues #3 e #4 (o que funcionou, o que atrasou) | RH | Nota curta para as fichas dos agentes | — |

Ordem sugerida: primeiro 1, 2, 3 e 11 (não dependem de nada); depois 4, 6 e 8; por fim 5, 7, 9 e 10.

## Como colocar no mural

Cada linha acima pode virar uma tarefa na sala (`/sala/`), com o agente indicado. Não abri as tarefas sozinho para não disparar 11 execuções de uma vez sem o CEO escolher. Sugestão: abrir hoje só as tarefas 1, 2, 3 e 11.

## Precisa do CEO

- Aprovar o PR #6 (modelos da issue #3), que é a base de tudo.
- Aprovar este plano e dizer quais tarefas abrir na sala. Recomendo: 1, 2, 3 e 11 agora.
- Decidir uma coisa: o primeiro cliente (tarefa 10) é de graça em troca de depoimento, ou com desconto? Recomendo: de graça, para ter um caso real rápido.

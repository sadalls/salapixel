# Landing pages para empreendedores locais

Issue #3 · Responsável: Diretor

## Plano

Pedido: dois modelos de landing page prontos para adaptar, um para barbearias e outro para comércios locais, que a Sala Pixel pode oferecer a pequenos negócios.
Pronto quando: o CEO abre as duas páginas no celular e no computador, os botões levam ao WhatsApp com a mensagem certa e dá para trocar nome, preços e telefone em poucos minutos.
Suposições (decidi sem perguntar):
- O canal de contato é o WhatsApp, porque é como barbearia e comércio de bairro já atendem. Sem formulário, sem cadastro.
- Uma página por negócio, sem agendamento online pago nem sistema de pedidos: custo zero para o cliente.
- Nomes, preços, endereço, telefone e depoimentos são exemplos e estão marcados como tal no topo de cada página.
- Os modelos ficam em `modelos/`, separados do site da Sala Pixel.

| # | Tarefa | Dono | Status |
|---|--------|------|--------|
| 1 | Seções de cada página e o que converte (agendar / pedir) | Produto | feito |
| 2 | Visual: barbearia escura e dourada; comércio claro e alegre | Designer | feito |
| 3 | Páginas em HTML puro, sem build, botões de WhatsApp | Programador | feito |
| 4 | Conferência no celular e no computador | QA | feito |
| 5 | Pacote de venda (preço, abordagem, roteiro de visita) | Vendas + Financeiro | próximo, se aprovado |

## O que tem em cada página

**Barbearia** (`modelos/barbearia/index.html`)
- Topo com chamada "Corte em dia, sem fila" e botão de agendar pelo WhatsApp.
- Tabela de serviços com preço fechado; cada serviço tem seu botão que já manda "Quero agendar um corte", "a barba" etc.
- Galeria de trabalhos (espaços para as fotos do Instagram), depoimentos, horário, endereço e mapa.
- Botão verde flutuante de WhatsApp em todas as telas.

**Comércio local** (`modelos/comercio/index.html`, exemplo: mercadinho)
- Topo "Do balcão para a sua porta" com botão de pedir pelo WhatsApp.
- Faixa de vantagens (entrega, formas de pagamento), "Como pedir" em 3 passos.
- Ofertas da semana com preço de/por e botão de pedir cada item.
- Horário, endereço, mapa e perguntas frequentes.
- Serve para padaria, mercadinho, açougue, loja de roupa, pet shop: é só trocar textos e ofertas.

## Como adaptar para um cliente (5 minutos)

1. Copie a pasta do modelo com o nome do cliente.
2. No fim do arquivo, troque `WHATSAPP = '5500000000000'` pelo número (55 + DDD + número).
3. Troque nome, textos, preços, endereço e horário direto no HTML.
4. As cores ficam no começo do arquivo (`:root`). Troque pelas cores da marca.
5. Troque os quadros de foto pelas fotos reais e cole o mapa do Google no espaço do mapa.
6. Apague a faixa "Modelo de demonstração" do topo.

## QA

- Abertas em celular (390 px) e computador (1280 px): sem rolagem lateral, textos legíveis, botões grandes para o dedo.
- Todos os botões de WhatsApp montam o link `wa.me` com a mensagem certa de cada serviço/oferta.
- Sem erros no console. HTML puro, funciona no GitHub Pages sem build.

## Precisa do CEO

- Aprovar os dois modelos (merge do PR).
- Decidir se quer o próximo passo: Vendas e Financeiro montam o pacote para oferecer aos negócios do bairro. Recomendo: sim, com um preço de entrada baixo e uma barbearia real como primeiro caso.

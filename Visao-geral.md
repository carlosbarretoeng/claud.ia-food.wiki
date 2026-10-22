# Visão geral

## Problema

Lanchonetes pequenas atendem a maior parte dos pedidos pelo WhatsApp, de forma manual. As ferramentas do mercado resolvem isso empurrando o cliente para um cardápio digital, perdendo o atendimento pessoal, e não ajudam o gerente no dia a dia (estoque, compras, caixa).

## Solução

| Parte | O que faz |
| --- | --- |
| Atendimento conversacional | IA chama o cliente pelo nome, oferece o pedido habitual, entende texto e áudio, monta o pedido, cobra no PIX e avisa o status. Humano assume quando precisa. |
| Operação | Fila única (WhatsApp, balcão, mesa), impressão na cozinha, entregadores próprios, taxa por bairro. |
| Clientes | Ficha com histórico e preferências, fidelidade por pontos, campanhas e reativação. |
| Gerente virtual | Entrada de mercadoria por foto/áudio, aviso de falta pausa itens e gera lista de compras, lembretes, caixa e resumo diário. |
| Relatórios | Vendas, itens, desempenho da IA, clientes, estoque e custo de operação. |

## Premissas

- Uma loja, até ~500 pedidos/mês, maioria delivery.
- Um número oficial de WhatsApp (Cloud API) para todos os fluxos.
- IA restrita ao escopo da loja; age só por ferramentas do backend ([ADR-0003](https://github.com/carlosbarretoeng/claud.ia-food/blob/main/docs/decisoes/0003-ia-somente-por-ferramentas.md)).
- No máximo 5 mensagens enviadas por pedido de cliente recorrente (RNF-18).

## Fora de escopo agora

iFood e marketplaces · cardápio digital com carrinho · múltiplas lojas · compra automática sem aprovação.

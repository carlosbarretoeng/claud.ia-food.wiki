# Roadmap

Cada fase só começa quando a anterior cumpre o critério de saída. Estimativas são ordem de grandeza para um desenvolvedor experiente.

| Fase | Escopo | Critério de saída | Estimativa |
| --- | --- | --- | --- |
| Fase 0 — Preparação | Simulador de WhatsApp ([ADR-0004](https://github.com/carlosbarretoeng/claud.ia-food/blob/main/docs/decisoes/0004-gateway-de-mensagens-com-simulador.md)), intermediador PIX, cardápio e fichas técnicas cadastrados, 100 conversas reais para teste, arquitetura técnica e stack definidas | Simulador enviando e recebendo mensagens no formato da Cloud API | 2–3 semanas |
| MVP | Requisitos com prioridade MVP, desenvolvidos sobre o simulador; antes do lançamento, conta Meta, número oficial e verificação da empresa (F0-01): atendimento IA + humano com aprovação, fila e impressão, PIX, entregador, ficha do cliente e pedido habitual, entrada de estoque por foto/áudio, faltas e compras, caixa, resumo diário, relatórios básicos | 2 semanas em produção com ≥ 80% dos pedidos fechados pela IA sem correção e zero pedido perdido | 10–14 semanas |
| v2 | Mesas e comandas, KDS, sugestões, fidelidade por pontos, cupons, campanhas, NF-e por chave, inventário, previsão e envio de compras, NFC-e, cartão online, CMV | Aprovação do atendente desligada; ticket médio e recompra medidos | 10–12 semanas |
| v3 | Compra automática com limites, validade por lote, estações de cozinha, maquininha integrada, DRE | Definir após 3 meses de v2 | A definir |

Acompanhe o andamento pelos [milestones](https://github.com/carlosbarretoeng/claud.ia-food/milestones) e [issues](https://github.com/carlosbarretoeng/claud.ia-food/issues).

## Em aberto

- Regime tributário (loja ainda não aberta): define se a NFC-e entra no MVP.
- Stack tecnológica e hospedagem: a definir no documento de arquitetura técnica.

# Como trabalhar no projeto

## Issues

- Cada requisito do [documento de requisitos](https://github.com/carlosbarretoeng/claud.ia-food/blob/main/docs/requisitos.md) vira um issue com o ID no título: `ATD-04: Interpretar pedido em linguagem natural`.
- Etiquetas de módulo: `atendimento`, `pedidos`, `clientes`, `gerente-virtual`, `pagamentos-fiscal`, `relatorios`, `nao-funcional`, `preparacao`.
- Etiquetas de prioridade: `prioridade:MVP`, `prioridade:v2`, `prioridade:v3`.
- Milestones: `Fase 0 — Preparação`, `MVP`, `v2`, `v3`.
- Bugs pelo modelo "Bug"; novos requisitos pelo modelo "Requisito" (e atualizar o documento de requisitos).

## Branches e commits

- **Fase de construção (atual):** commits direto na `main`, sempre com o CI verde. Branches e PRs voltam quando o sistema entrar em uso.
- Depois disso, branch por issue: `feat/ATD-04-interpretar-pedido`, `fix/PED-05-impressao`.
- Mensagem de commit começa pelo ID: `ATD-04: valida itens contra o cardápio`.
- PR pequeno, com o modelo preenchido e `Closes #N`.

## Decisões

Decisão de arquitetura relevante vira um ADR em `docs/decisoes/NNNN-titulo.md` (contexto, decisão, consequências).

## Segredos (repositório público)

- Proibido commitar ou colar em issues, PRs e Wiki: chaves de API, tokens, senhas, credenciais, certificado A1 e CSC.
- Segredos só em variáveis de ambiente / gerenciador de segredos; no repositório apenas `.env.example` com valores fictícios.
- Revise o diff antes de cada commit. Vazou? Revogue a chave na origem na hora — apagar o commit não basta.
- Detalhes em [SECURITY.md](https://github.com/carlosbarretoeng/claud.ia-food/blob/main/SECURITY.md).

## Dados

Nunca usar dados reais de clientes em código, testes ou logs; conversas de teste são anonimizadas (RNF-10, RNF-17).

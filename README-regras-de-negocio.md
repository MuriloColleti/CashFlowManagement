# Regras de Negócio — Fluxo de Caixa

## 1) Entradas (Receitas)
- Categoria obrigatória.
- Data de competência e data de pagamento obrigatórias.
- Lançamentos conciliados não podem ser editados (apenas estorno).

## 2) Saídas (Despesas)
- Categoria obrigatória.
- Valor sempre > 0.
- Validar limite por categoria ou usuário (quando configurado).

## 3) Saldo e Fluxo
- Atualização de saldo deve ser atômica (transação).
- Saldo consolidado por dia/mês.
- Projeção de saldo futuro considera lançamentos agendados.

## 4) Fechamento
- Fechamento mensal bloqueia lançamentos retroativos.
- Reabertura somente por admin, com auditoria.

## 5) Conciliação
- Lançamentos conciliados ficam imutáveis.
- Divergências geram ajuste com motivo registrado.

## 6) Auditoria
- Registrar quem criou, alterou e estornou.
- Histórico imutável (soft delete + estorno).

## 7) Cadastro
- Usuário desativado não pode lançar.
- Categoria desativada não pode ser usada.

## 8) Estorno
- Estorno não apaga registro original.
- Estorno sempre cria novo lançamento inverso.

## 9) Permissões
- Ações críticas (fechamento, reabertura, estorno) exigem permissão específica.
- Usuário sem permissão recebe bloqueio explícito.

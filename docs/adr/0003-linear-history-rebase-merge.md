# 0003 — Histórico linear: merge por rebase, sem squash

- **Status:** aceito
- **Data:** 2026-12-27

## Contexto
O [ADR 0002](0002-ai-development-foundation.md) escolheu squash merge: cada PR virava um único commit na `main`. Isso apaga da linha do tempo os commits pequenos que o `/implement` produz (um por tarefa, cada um com teste e `just check` verde), e é justamente essa granularidade que queremos manter na `main` para `git log`, `git bisect` e `git blame`.

## Opções consideradas
1. **Squash** — um commit por PR. Histórico enxuto, mas perde os commits individuais.
2. **Merge commit** — preserva os commits, mas cria commits de merge e um histórico não linear.
3. **Rebase merge** — os commits da branch são reaplicados sobre a `main`, sem commit de merge. É o equivalente a fast-forward disponível no botão do GitHub; os SHAs mudam só quando a branch não estava atualizada.

## Decisão
Opção 3. O ruleset da `main` permite só `rebase` e o repositório desabilita squash e merge commit. A regra de status checks estritos obriga a branch a estar atualizada com a `main` antes do merge, então o resultado é uma sequência linear dos commits do PR.

## Consequências
- ✅ Todos os commits do PR aparecem na `main`, em ordem, sem commits de merge.
- ⚠️ Cada commit precisa ser Conventional e se sustentar sozinho (o hook `commit-msg` valida a mensagem); commits de "fix typo" devem ser organizados (fixup/rebase) antes do merge.
- ⚠️ O GitHub reescreve os commits no rebase merge (novo committer/SHA). Para manter os SHAs idênticos aos da branch é preciso fazer o fast-forward localmente (`git merge --ff-only`) por alguém com bypass no ruleset.

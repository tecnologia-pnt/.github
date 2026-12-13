## O que muda
<!-- Uma ou duas frases. -->

## Por quê
<!-- Problema ou card (ex.: PROD-0000). -->

## Como foi testado
<!-- Testes, passos manuais, evidência (saída, print, log). -->

## Risco e volta
<!-- O que pode quebrar? Quais serviços este merge publica? Como voltar (revert, rollback)? -->

## Checklist
- [ ] Branch saiu da `develop` e o PR vai para a `develop` (ou é promoção `develop → staging` / `staging → main`).
- [ ] Commits em Conventional Commits, assunto em minúsculas, corpo até 100 colunas.
- [ ] Sem segredo, senha, token nem dado pessoal.
- [ ] Teste para o código novo.
- [ ] Configuração fora do git (secret, banco, loja de config) já está pronta no ambiente de destino.

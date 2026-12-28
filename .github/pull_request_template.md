## O que muda
<!-- Uma ou duas frases. -->

## Por quê
<!-- O problema. Se houver card, o código. -->

## Como foi testado
<!-- Testes, passos manuais, evidência (saída, print, log). -->

## O que não foi testado
<!-- "Nada" também é resposta. -->

## Risco e volta
<!-- O que pode quebrar? Quais serviços este merge publica? Como voltar (revert, rollback)? -->

## Checklist
- [ ] Branch saiu da `develop` e o PR vai para a `develop` (ou é promoção `develop → staging` / `staging → main`).
- [ ] Commits em Conventional Commits, assunto em minúsculas, corpo até 100 colunas.
- [ ] Sem segredo, senha, token nem dado pessoal.
- [ ] Teste para o código novo.
- [ ] Funcionalidade nova chega desligada, com chave por cliente.
- [ ] Configuração fora do git (secret, banco, loja de config) já está pronta no ambiente de destino.

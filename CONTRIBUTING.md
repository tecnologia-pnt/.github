# Como contribuir

Vale para todos os repositórios da `tecnologia-pnt`. Se o repositório tiver um `CONTRIBUTING.md` próprio, a regra dele
vem primeiro. O manual completo é interno.

## Branches

```
feat/x ──PR──▶ develop ──PR──▶ staging ──PR──▶ main
```

- A branch de trabalho sai da `develop` e volta para a `develop`, por PR. Nunca faça push direto em `develop`,
  `staging` ou `main`.
- `staging` recebe só o PR `develop → staging`. `main` recebe só o PR `staging → main`, com o ok de um dono.
- PR para a `develop`: squash. Promoção: merge commit.
- Merge na `main` é publicação.
- Repositório só com `main`: branch curta e PR para a `main`.
- Nome da branch em minúsculas, com hífens e sem acento: `feat/`, `fix/`, `chore/`, `docs/`, `refactor/`, `test/`,
  `perf/`, `ci/`, `build/` ou `style/`.

## Commits

[Conventional Commits](https://www.conventionalcommits.org/pt-br/), em português: `tipo(escopo): assunto curto em
minúsculas`. Corpo com até 100 colunas. Um commit, uma ideia.

## Pull request

- Uma mudança por PR.
- Diga o que muda, por quê, como foi testado, o que não foi testado, o risco e como voltar. O modelo já traz os campos.
- Revisa quem não escreveu.
- Use rascunho enquanto não estiver pronto.
- Esteira vermelha: leia o log, corrija no mesmo PR e acompanhe até o fim.

## Código

- Escreva um teste para o código novo.
- Função nova nasce desligada, com chave por cliente. Teste os dois estados.
- Mudança de banco ou de contrato funciona com a versão que está no ar.

## Segredo e dado pessoal

- Nunca versione senha, token, chave privada, connection string ou `.env` real. No código vai só o nome da variável.
- Sem dado pessoal em código, teste, log, print ou PR.
- Segredo exposto: avise o time de infraestrutura na hora. Apagar o commit não basta.

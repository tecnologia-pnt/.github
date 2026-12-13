# Manual de boas práticas no GitHub

Leitura de 10 minutos. Vale para todos os repositórios da `tecnologia-pnt`.
Se o repositório tiver um `CONTRIBUTING.md` próprio, a regra dele vem primeiro.

## 1. Fluxo de branches

```
feature/x ──PR──▶ develop ──PR──▶ staging ──PR──▶ main
```

| Branch | Papel |
|---|---|
| `develop` | Integração. É a branch padrão. |
| `staging` | Homologação. |
| `main` | Produção. |

- Toda mudança de código entra **só na `develop`**.
- A `staging` recebe apenas o PR `develop → staging`, que leva tudo o que está na `develop`.
- A `main` recebe apenas o PR `staging → main`, com o OK de quem responde pela produção.
- Nunca faça push direto em `develop`, `staging` ou `main`. Nem para documentação.
- Nunca abra PR de uma branch de trabalho direto para `staging` ou `main`.
- Não repita o mesmo commit à mão em cada branch. Isso cria divergência (drift) e conflito na promoção seguinte.

**Exceção: cherry-pick.** Só de `staging` para `main`, e só quando a `staging` tem coisas que não podem subir junto.

- O commit já precisa estar na `develop` e na `staging`.
- O PR do cherry-pick vai para a `main`, com o OK de produção.

**Repositórios só com `main`** (infra, GitOps) seguem trunk: branch curta, PR para a `main`.

**Conferir drift:** levar a branch de cima para a de baixo não pode mudar nada.

```bash
git merge-tree --write-tree origin/<de-baixo> origin/<de-cima>
```

**Configuração fora do git** (Vault, banco, Keycloak, lojas de configuração) não segue o fluxo. Ela vai de homologação para produção por roteiro escrito.

## 2. Quem mescla a `main`

- A `main` de todos os repositórios tem o ruleset da org `producao-main-so-donos` (desde 09/12/2026).
- Só os donos da org mesclam ou dão push na `main`.
- Os demais abrem o PR. Um dono revisa e mescla.
- Para o dono, o GitHub mostra o PR como `BLOCKED`. Isso é esperado.
- Em `develop` e `staging`, o PR deve ter revisão (seção 8). É regra da casa: na maioria dos repositórios
  o GitHub não obriga, então não pule.

## 3. Merge na `main` é deploy

Em vários repositórios, o merge na `main` publica produção na hora. Não há botão de deploy.

- Antes de mesclar, leia o `on:` do workflow de deploy **da branch `main`**. Ele pode ser diferente do da `develop`.
- Veja o filtro `paths:`. Tocar uma biblioteca compartilhada pode republicar vários serviços de uma vez.
- Em rajada, os deploys entram numa fila só. Mesclar muito de uma vez embaralha o que está no ar.
- Confira a saúde do serviço depois do deploy.
- Para voltar, use o workflow de rollback do repositório ou `git revert` do merge.
- Mudança que depende de configuração fora do git (loja de config, secret, DDL) exige que ela esteja em produção **antes** do merge. Senão o serviço pode não subir.

## 4. Commits

Usamos [Conventional Commits](https://www.conventionalcommits.org/pt-br/):

```
tipo(escopo): assunto curto em minúsculas

Corpo opcional, explicando o porquê.
```

- Tipos: `feat`, `fix`, `docs`, `chore`, `refactor`, `test`, `ci`.
- O assunto começa em **minúscula** depois do `tipo(escopo):`.
- Cada linha do corpo tem **no máximo 100 caracteres**.
- Nos repositórios com commitlint (pasta `.husky`), o hook recusa o que fugir disso. Onde não há, a regra vale igual.
- Cuidado: quando o hook falha, o commit não sai, o push manda a branch igual à base e o `gh pr create` diz "No commits". Reescreva a mensagem e commite de novo.
- Um commit, uma ideia.

## 5. Branches e nomes

Branches de trabalho saem da `develop` e voltam para a `develop`.

| Prefixo | Uso |
|---|---|
| `feature/<descricao>` | Funcionalidade nova |
| `fix/<descricao>` | Correção |
| `chore/<descricao>` | Manutenção, dependências, infra |
| `docs/<descricao>` | Documentação |

- Nome em minúsculas, com hífens, sem acento. Se houver card, ponha o código: `fix/prod-1234-mascara-cpf`.
- Apague a branch depois do merge.

## 6. Pull request

- **Pequeno.** Uma mudança por PR. PR grande não é revisado de verdade.
- A descrição diz **o que muda, por quê, como foi testado, o risco e como voltar**. O modelo em `.github/pull_request_template.md` já traz isso.
- Linke o card (Jira).
- Mostre evidência: saída de teste, print, trecho de log.
- Use PR em rascunho (draft) enquanto não estiver pronto para revisão.
- Resolva os comentários da revisão antes de pedir de novo.

## 7. CI e Sonar

- Todo PR roda a esteira e o SonarQube.
- O check obrigatório se chama `code-quality / Run SonarQube Scanner`. Ele aplica o Quality Gate sobre o **código novo** do PR.
- Alguns repositórios exigem checks a mais. O Hub Core, por exemplo, exige também `secret-scan`, `backend`,
  `Validar direção do PR` e `contracts`. A lista aparece no próprio PR.
- Existem três gates:
  - `planetun-transicao`: o que bloqueia hoje. Reprova por nota de segurança e por issues altas ou bloqueantes no código novo.
  - `planetun-default`: a **meta**. Exige **70% de cobertura em código novo**. Ainda não bloqueia.
  - `planetun-limpo`: para quem já está com zero apontamento e zero duplicação.
- Regra: um repositório só passa a bloquear por cobertura quando **já** cumpre o critério.
- Mesmo sem bloquear, escreva teste para o código novo e mire nos 70%.
- Mover código conta como código novo na duplicação.
- Teste de verdade conta métodos (`[Fact]`, `it(`, `def test_`), não projetos de teste vazios.
- Teste local antes do PR quando o CI não roda o teste. Exemplo: no Hub Core, `dotnet test backend/HubCore.sln`.

## 8. Revisão de código

- Todo PR tem pelo menos uma pessoa revisando, que não seja quem escreveu.
- Quem revisa olha: o porquê está claro, o teste cobre o risco, não há segredo, e o alcance do deploy é conhecido.
- Comente o que importa. Estilo é com o linter.
- Quem revisa responde em até um dia útil. Se não der, avise.
- Push novo pode derrubar aprovação já dada (`dismiss_stale_reviews`). Peça de novo.
- Autor não aprova o próprio PR.

## 9. Segredos

**Nunca versione segredo.** Isso inclui senha, token, chave privada, connection string e arquivo `.env` real.

- Também não versione: valor real em arquivo de configuração de ambiente (`appsettings.Production.json`,
  `appsettings.Staging.json`), plano do Terraform (`*.plan`) e dump de banco. O arquivo leva só a chave;
  o valor vem do cofre.

- Onde guardar: Vault, Google Secret Manager ou Secret do cluster. No código, só o **nome** da variável.
- Exemplos e testes usam valor falso e óbvio.
- Não ponha segredo em log, em print, em descrição de PR nem em chat.
- **Se vazou:** rotacione na hora. Apagar o commit não basta, o histórico guarda. Depois avise o time de infraestrutura.
- Para token de GitHub e de CI, use o menor escopo possível.

## 10. Quando a CI falha

1. Leia o log do job que falhou. Não rode de novo sem ler.
2. Falha de infraestrutura (timeout, `ECONNRESET`, eviction): rode de novo só os jobs que falharam.

   ```bash
   gh run rerun <id> --failed
   ```
3. Falha do seu código: corrija com um commit novo no mesmo PR.
4. Gate do Sonar reprovado: corrija o apontamento. Não marque como falso positivo sem justificar.
5. Falha que já existia na branch (pré-existente): registre num card e diga isso no PR.
6. Não mescle com CI vermelha sem OK de um dono. Se ignorar um check, registre qual, por quê e quem autorizou.
7. Acompanhe o deploy até o fim: `gh run watch <id> --exit-status`. Falha no deploy é falha sua até provar o contrário.

## Resumo

1. PR sempre. Nunca push direto.
2. `develop` → `staging` → `main`. Sem atalhos.
3. `main` é produção. Só os donos mesclam.
4. Commit em minúsculas, corpo até 100 colunas.
5. PR pequeno, com porquê, teste e como voltar.
6. Segredo nunca no git.
7. CI vermelha: leia, corrija, acompanhe.

# Orientações de Desenvolvimento

Este documento define o fluxo de planejamento, desenvolvimento e entrega de tarefas no projeto.

## Planejamento antes do desenvolvimento

Antes de iniciar qualquer implementação:

1. Crie uma Issue descrevendo a tarefa.
2. Defina o objetivo, escopo, critérios de aceite, dependências e testes esperados.
3. Associe a Issue a um Milestone.
4. Adicione a Issue ao Project.
5. Divida tarefas grandes em Issues menores quando necessário.
7. Cada tarefa/feature deve ser planejada e aprovada pelo professor antes do incio do desenvolvimento. 
7. Só depois do planejamento e aprovação crie a branch e inicie o desenvolvimento.

Issues, Milestones e tasks podem ser escritas em português para facilitar a organização e a orientação do time.

## Uso de Issues, Milestones e Projects

Os três recursos devem ser usados em conjunto:

- **Issues**: descrevem tarefas, features, bugs e atividades de manutenção.
- **Milestones**: agrupam Issues por entrega ou objetivo maior.
- **Projects**: acompanham visualmente o fluxo das Issues e Pull Requests.

Use um Project principal para o repositório, com os seguintes status:

```text
Backlog -> Ready -> In Progress -> Review -> Done
```

Não crie um Project separado para cada feature. Use Milestones para separar entregas e objetivos.

## Branches

Nunca desenvolva diretamente nas branches `main` ou `production`.

Cada feature ou tarefa independente deve ter sua própria branch. Os nomes das branches devem ser escritos em inglês e seguir o formato:

```text
<type>/<short-description>
```

Exemplos:

```text
feat/recurring-reservations
fix/unavailable-space-booking
refactor/authorization-policy
chore/update-dependencies
test/reservation-validation
docs/development-guidelines
ci/update-ruby-workflow
```

## Commits

As mensagens de commit devem ser escritas em inglês e seguir Conventional Commits:

```text
<type>(<scope>): <imperative subject>
```

Exemplos:

```text
feat(reservations): add recurring reservation form
fix(spaces): prevent booking unavailable spaces
test(reservations): cover overlapping date validation
chore(dependencies): update Rails dependencies
```

### Allowed Types:
- `feat`: New feature or user-facing capability.
- `fix`: Bug fix.
- `refactor`: Code restructuring without functional behavior changes.
- `test`: Adding or correcting automated tests.
- `chore`: Tooling, configuration, dependencies, or repository maintenance.
- `docs`: Documentation updates only.
- `style`: Formatting, whitespace, or lint-only fixes (no code logic change).
- `perf`: Performance improvements.
- `ci`: Continuous integration scripts or workflows.

Regras para commits:

- Use verbo no imperativo.
- Comece o assunto com letra minúscula.
- Não use ponto final.
- Mantenha o assunto abaixo de 72 caracteres.
- Não use mensagens vagas como `update`, `fixes` ou `WIP`.
- Mantenha cada commit limitado a uma alteração lógica.

Antes de criar um commit, revise o estado completo do repositório:

```bash
git branch --show-current
git status
git diff
git diff --staged
git log --oneline -5
```

Faça staging explícito dos arquivos relacionados e revise o conteúdo com `git diff --staged`. Não use `git add .` quando houver arquivos não relacionados ou desconhecidos.

## Pull Requests

Cada feature deve ter uma Pull Request própria. Também podem existir Pull Requests separadas para `fix`, `chore`, `refactor`, `test`, `docs` e `ci`.

Branches, commits e Pull Requests devem ser escritos em inglês. Isso inclui o nome da branch, a mensagem dos commits, o título, a descrição e as discussões técnicas da Pull Request.

Antes de abrir uma Pull Request, execute:

```bash
git status
git log --oneline origin/main..HEAD
git diff --stat origin/main...HEAD
```

A Pull Request deve:

- Partir de uma branch dedicada.
- Referenciar a Issue correspondente, por exemplo `Closes #123`.
- Pertencer ao mesmo Milestone da Issue.
- Estar adicionada ao Project.
- Conter apenas mudanças relacionadas ao objetivo planejado.
- Não possuir mudanças locais não intencionais.

Use esta estrutura no corpo da Pull Request:

```markdown
## Description
Brief summary of what was implemented.

## Motivation
Why this change is necessary.

## Changes
- Main implementation change.
- Tests or components added.
- Related configuration or migrations.

## Tests
- Commands executed and their results.
- Linters executed and their results.
- Tests that were not executed, if any.

Closes #123
```

## Testes e linters

Toda feature deve incluir testes adequados ao comportamento alterado.

Execute os testes relevantes e os linters definidos no CI:

```bash
bin/rubocop -f github
bundle exec erb_lint --lint-all
```

Para testes de sistema, execute arquivos ou diretórios específicos. Evite executar toda a suíte sem necessidade.

Na Pull Request, declare somente os testes e linters realmente executados e aprovados.

## Idiomas

| Elemento | Idioma |
| --- | --- |
| Branch | Inglês |
| Commit | Inglês |
| Pull Request | Inglês |
| Issue | Português |
| Milestone | Português |
| Task/subtask | Português |
| Status do Project | Inglês |

## Fluxo resumido

```text
Issue planejada
    -> Milestone definido
    -> Issue adicionada ao Project
    -> Branch criada em inglês
    -> Desenvolvimento e testes
    -> Commits em inglês
    -> Pull Request em inglês
    -> Review
    -> Merge
    -> Issue e Pull Request movidas para Done
```

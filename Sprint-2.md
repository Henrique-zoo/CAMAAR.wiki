# Sprint 2

## 1. Objetivo da Sprint

A Sprint 2 tem como objetivo implementar as funcionalidades que foram especificadas na Sprint 1 por meio dos cenários BDD em Cucumber.

Na Sprint 1, o foco foi compreender o domínio, definir histórias de usuário, regras de negócio e critérios de aceitação. Na Sprint 2, o foco passa a ser a implementação funcional dessas histórias no sistema, incluindo código da aplicação, testes automatizados em RSpec, atualização da Wiki e acompanhamento das issues pelo Kanban do GitHub Projects.

As histórias de usuário, regras de negócio e cenários BDD completos não são repetidos nesta página para evitar duplicação de documentação. Eles permanecem documentados nas páginas próprias da Wiki:

- [Histórias de Usuário](./Histórias-de-Usuário)
- [Regras de Negócio](./Regras-de-Negócio)
- [Cenários BDD](./Cenários-BDD)

---

## 2. Diferença entre os grupos da Sprint 1 e da Sprint 2

Os grupos da Sprint 2 não seguem exatamente a mesma divisão usada na Sprint 1.

Na Sprint 1, a divisão foi feita principalmente por domínio funcional. Cada grupo ficou responsável por um conjunto de histórias relacionadas a um mesmo tema, como importação, autenticação, templates, formulários ou avaliações.

Na Sprint 2, a divisão foi ajustada para equilibrar melhor a carga de trabalho entre os integrantes. Como algumas histórias têm maior complexidade e maior pontuação do que outras, manter a divisão puramente por domínio deixaria alguns grupos com carga significativamente maior. Por isso, a organização da Sprint 2 considera os story points estimados e redistribui algumas histórias para manter os grupos mais próximos em esforço total.

---

## 3. Distribuição de trabalho da Sprint 2

| Grupo | Responsável | Responsabilidade na Sprint 2 | Histórias | Pontos |
|---|---|---|---|---:|
| Grupo 1 | Henrique Marques Romeiro França | Importação e atualização SIGAA | HU01, HU02, HU03 | 18 |
| Grupo 2 | Rafael Sapienza Pinheiro | Autenticação, senhas e permissões | HU04, HU05, HU06, HU16 | 16 |
| Grupo 3 | Henrique Morcelles Salum | Templates | HU07, HU08, HU09 | 13 |
| Grupo 4 | Pedro Freitas França | Formulários | HU10, HU11, HU12 | 14 |
| Grupo 5 | Márcio Vieira dos Santos | Avaliações e relatórios | HU13, HU14, HU15 | 18 |

Essa divisão substitui, para fins de implementação da Sprint 2, a divisão temática original da Sprint 1. A mudança não altera o significado das histórias de usuário nem seus cenários BDD; ela apenas reorganiza a responsabilidade de implementação para distribuir melhor o esforço.

---

## 4. Kanban da Sprint 2

O acompanhamento da Sprint 2 será feito usando GitHub Projects, em formato de Kanban.

As lanes utilizadas são:

| Lane | Significado |
|---|---|
| Backlog | Issue planejada para a Sprint 2, mas ainda não iniciada. |
| Doing | Issue em implementação. |
| Done | Implementação e testes concluídos pelo responsável. |
| Accepted | Issue revisada e aceita pelo grupo/Product Owner. |

Cada issue da Sprint 2 deve conter, no mínimo:

- responsável;
- grupo da Sprint 2;
- story points;
- referência à HU correspondente;
- referência à Pull Request relacionada, quando existir.

---

## 5. Organização das issues

As issues da Sprint 2 representam a implementação funcional das histórias especificadas na Sprint 1.

Portanto, uma issue da Sprint 2 não representa a criação do cenário BDD. Os cenários BDD já pertencem à Sprint 1. Na Sprint 2, as issues devem representar a implementação da funcionalidade, os testes RSpec associados e os ajustes necessários para que os cenários definidos anteriormente sejam atendidos.

Exemplo de interpretação:

| Sprint | Tipo de trabalho |
|---|---|
| Sprint 1 | Especificar critérios de aceitação em arquivos `.feature`. |
| Sprint 2 | Implementar a funcionalidade correspondente e seus testes RSpec. |

---

## 6. Testes

As funcionalidades implementadas na Sprint 2 devem possuir testes automatizados em RSpec.

Os testes devem validar os principais comportamentos esperados para cada funcionalidade, incluindo casos de sucesso e casos de falha. Sempre que possível, os testes devem estar alinhados aos cenários BDD definidos na Sprint 1.

A Sprint 2 deve garantir que os testes implementados executem com sucesso antes da entrega final.

---

## 7. Política de branching da Sprint 2

A branch de entrega da Sprint 2 é:

```text
sprint-2
```

O fluxo de trabalho adotado é:

```text
feature/<funcionalidade> → sprint-2 → EngSwCIC/CAMAAR/main
```

As branches de funcionalidade devem ser usadas para desenvolvimento das implementações. Após revisão interna, as alterações são integradas à branch `sprint-2`. A branch `sprint-2` deve conter somente o que foi realizado até a Sprint 2 e não deve ser alterada após a abertura da Pull Request final de entrega.

A política completa de branching está documentada em:

- [Política de Branching](./Política-de-Branching)

---

## 8. Pull Request da Sprint 2

A entrega da Sprint 2 deve ser feita por meio de uma Pull Request da branch `sprint-2` do fork do grupo para a branch `main` do repositório original.

Configuração da Pull Request:

| Campo | Valor |
|---|---|
| Base repository | `EngSwCIC/CAMAAR` |
| Base branch | `main` |
| Head repository | Fork do grupo |
| Compare branch | `sprint-2` |

A descrição da Pull Request deve incluir:

- nome e matrícula dos integrantes;
- resumo das funcionalidades implementadas;
- referência às issues da Sprint 2;
- link para o Kanban;
- link para a Wiki atualizada.

---

## 9. Critérios de conclusão da Sprint 2

Uma issue pode ser movida para `Accepted` quando:

- a funcionalidade foi implementada;
- os testes RSpec relacionados foram criados;
- os testes passam com sucesso;
- os cenários BDD da Sprint 1 foram considerados na implementação;
- a Pull Request relacionada foi revisada;
- a documentação da Wiki foi atualizada quando necessário;
- o grupo/Product Owner aceitou a entrega da funcionalidade.

---

## 10. Observações finais

A Sprint 2 transforma as especificações da Sprint 1 em funcionalidades implementadas. Por isso, esta página evita repetir o conteúdo detalhado das histórias de usuário e mantém apenas a organização da sprint, a distribuição de responsabilidades, o Kanban, a política de branching e os critérios de conclusão.

A documentação detalhada das histórias, regras de negócio e cenários de aceitação permanece nas páginas específicas da Wiki.

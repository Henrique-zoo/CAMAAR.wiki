# Sprint 3

## 1. Objetivo da Sprint

A Sprint 3 teve como foco a **refatoração e a documentação do código**, seguindo as diretrizes de qualidade de software.

Diferente das Sprints 1 e 2, o objetivo não foi implementar novas funcionalidades de negócio, e sim melhorar a qualidade interna do código já existente: reduzir complexidade dos métodos, aumentar a cobertura de testes, completar os cenários Cucumber com Happy Path e Sad Path, e documentar o código com RDoc — mantendo os cenários BDD da Sprint 1 inalterados, garantindo que o comportamento do sistema não regrediu.

As histórias de usuário, regras de negócio e cenários BDD completos permanecem documentados nas páginas próprias da Wiki:

- [Histórias de Usuário](./Histórias-de-Usuário)
- [Regras de Negócio](./Regras-de-Negócio)
- [Cenários BDD](./Cenários-BDD)

---

## 2. Distribuição de trabalho da Sprint 3

A divisão de responsabilidades manteve a mesma organização definida na Sprint 2:

| Grupo | Responsável | Responsabilidade na Sprint 3 |
|---|---|---|
| Grupo 1 | Henrique Marques Romeiro França | Importação e atualização SIGAA |
| Grupo 2 | Rafael Sapienza Pinheiro | Autenticação, senhas e permissões |
| Grupo 3 | Henrique Morcelles Salum | Templates |
| Grupo 4 | Pedro Freitas França | Formulários |
| Grupo 5 | Márcio Vieira dos Santos | Avaliações e relatórios |

Cada integrante ficou responsável por refatorar, testar e documentar o código correspondente à área que já havia implementado na Sprint 2.

---

## 3. O que foi feito

### 3.1 Refatoração de código

O código foi analisado com **Saikuro** (complexidade ciclomática) e **RubyCritic** (ABC Score). Métodos que estavam acima dos limites recomendados foram quebrados em métodos menores, com responsabilidades mais bem definidas, reduzindo tanto a complexidade ciclomática quanto o ABC Score de cada área do sistema.

### 3.2 Barra de pesquisa unificada

Foi implementada uma barra de pesquisa global, com sugestões e filtros por tipo (templates, formulários e avaliações), incluindo também busca por matéria e turma.

### 3.3 Unificação de views e padronização de estilos

As views que haviam sido desenvolvidas de forma independente pelos diferentes grupos na Sprint 2 foram unificadas, com padronização dos estilos de flash messages e do menu dropdown em toda a aplicação.

### 3.4 Cobertura de testes (RSpec/SimpleCov)

Foi configurado o **SimpleCov** para medir a cobertura de testes RSpec. Cada integrante ampliou a cobertura de testes da sua área, garantindo que os controllers e models implementados pelo grupo ficassem acima de 90% de cobertura.

### 3.5 Cucumber — Happy Path e Sad Path

Os cenários BDD já definidos na Sprint 1 não foram alterados. Foram adicionados cenários complementares de Sad Path para as funcionalidades que possuíam apenas Happy Path, cobrindo os principais fluxos de erro e validação de cada área.

### 3.6 Documentação com RDoc

Os métodos criados ou alterados durante a refatoração foram documentados com RDoc, indicando descrição, argumentos, retorno e efeitos colaterais de cada método.

---

## 4. Política de branching da Sprint 3

A branch de entrega da Sprint 3 é:

```text
sprint-3
```

O fluxo de trabalho da Sprint 3 foi organizado por integrante: cada membro do grupo criou sua própria branch a partir de `sprint-3`, aplicou nela as refatorações, testes e comentários RDoc referentes à sua área, e abriu um Pull Request de volta para `sprint-3`.

As branches foram nomeadas seguindo o padrão `arrumando-<área>`:

- `arrumando-autenticacao`
- `arrumando-gerenciamento`
- `arrumando-avaliacao`
- `arrumando-CSV`
- `arrumando-templates`

Fluxo adotado:

```text
arrumando-<área> → sprint-3 → EngSwCIC/CAMAAR/main
```

Após o merge de todas as branches individuais em `sprint-3`, foram realizados ajustes finais de integração sobre as views e alguns testes, para garantir consistência entre as áreas refatoradas por diferentes integrantes.

---

## 5. Critérios de conclusão da Sprint 3

Uma issue pode ser considerada concluída quando:

- O método/arquivo foi refatorado, reduzindo complexidade ciclomática e ABC Score;
- Os testes RSpec relacionados passam, com cobertura acima de 90%;
- Os cenários Cucumber originais continuam passando sem alteração;
- foram adicionados cenários de Sad Path onde faltavam;
- O método está documentado com RDoc;
- A Pull Request relacionada foi revisada e integrada à branch `sprint-3`.

---

## 6. Observações finais

A Sprint 3 não alterou o comportamento funcional do sistema do ponto de vista do usuário — o foco foi inteiramente em qualidade interna do código (complexidade, cobertura de testes e documentação) e em consolidação de experiência de uso já existente (barra de pesquisa unificada, padronização visual de flash e dropdown).
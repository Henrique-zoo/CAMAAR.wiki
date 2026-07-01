# Política de Branching

O grupo adotou uma políticas de branching adaptadas a sprint. No geral, há uma branch principal (a main), branches de sprint e branches baseadas nessas branches de sprint para implementar as demandas esepcíficas deles.

A branch `main` representa a versão principal do projeto. Ela deve conter apenas alterações já integradas e revisadas pelo grupo.

Para cada sprint, será criada uma branch específica a partir da `main`, seguindo o padrão:

```text
sprint-<numero>
```

Exemplos:

```text
sprint-1
sprint-2
sprint-3
```

## Sprint 1
Na sprint 1, cada integrante criou branches própria para cada funcionalidade ou conjunto de issues de sua responsabilidade. Essas branches seguiram o padrão:

```text
feature/<descricao-curta>
```

Exemplos para a Sprint 1:

```text
feature/importacao-sigaa
feature/autenticacao-senhas
feature/templates
feature/formularios
feature/avaliacoes-relatorios
```

## Sprint 2
Na sprint 2, a abordagem foi bastante parecida com a da sprint 1, mas, além das banches de funcionalidade, eventualmente, foram criadas banches auxiliares para intergração de conjuntos de features, de forma a facilitar o merge.

## Sprint 3
Na sprint 3, o fluxo foi bem diferente. Foi criada uma branch `shares-changes` para mudanças e adaptações necessárias para todas as funcionalidades. Além disso, cada integrante criou uma branch na forma `arrumando-*`, para correção, uniformização e melhora geral da qualidade de código de sua responsabilidade. As correções e integração final da aplicação foram feitas diretamente na branch `sprint-3`.

## Visualização da Topologia Final
Ao final, ignorando a exclusão de banches (apenas a main e as branches de sprint não foram excluídas), a organização ficou de acordo com a figura a seguir:

```text
main
└── sprint-1
    ├── feature/importacao-sigaa
    ├── feature/autenticacao-senhas
    ├── feature/templates
    ├── feature/formularios
    └── feature/avaliacoes-relatorios
└── sprint-2
    ├── feature/criar-template
    ├── feature/visualizar-templates
    ├── feature/editar-deletar-template
    ├── ...
    └── integration/templates
└── sprint-3
    ├── arrumando-templates
    ├── ...
    └── arrumando-formularios
```

Cada integrante realizou commits próprios na branch pela qual ficou responsável. Ao concluir sua parte, as branches foram integrada à branch da sprint por meio de Pull Request interna no fork do grupo (com exceção da sprint 3, em que o Scrum Master da sprint decidiu adotar outra abordagem).

Ao final de cada sprint, a branch `sprint-n`, contendo todas as funcionalidades e artefatos da entrega, será usada para abrir uma única Pull Request do grupo para a branch `main` do repositório original.

> **Nota:** Após o merge dos _pull requests_ das _branches_ específicas nas _branches_ dos _sprints_, as específicas foram excluídas por questões de organização; a existência pregressa dessas branches pode ser verificada no histórico de pull requests.

O fluxo de *branching* e *merging*/*pull-requesting* é:

```text
<específica> → sprint-n → EngSwCIC/CAMAAR/main
```

## Regras resumidas

- A branch `main` representa a versão principal do projeto.
- Cada sprint possui uma branch própria, como `sprint-1`.
- Cada funcionalidade ou grupo de issues possui uma branch própria, como `feature/templates`.
- Cada integrante deve fazer seus próprios commits na branch da funcionalidade sob sua responsabilidade.
- As branches de funcionalidade devem ser integradas à branch da sprint.
- O grupo deve abrir apenas uma Pull Request final por sprint para o repositório original.
- A branch da sprint não deve ser alterada após a abertura da Pull Request de entrega, exceto em caso de solicitação de correção.

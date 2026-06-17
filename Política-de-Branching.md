# Política de Branching

O grupo adotou uma política de branching baseada em uma branch principal, branches de sprint e branches de funcionalidade.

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

Dentro de cada branch de sprint, cada integrante ou subgrupo criará uma branch própria para a funcionalidade ou conjunto de issues sob sua responsabilidade. Essas branches seguirão o padrão:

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
Particularmente, na sprint 2, em alguns casos, foram criadas branches específicas para merging de branches de feature associadas, de forma a facilitar o merging dos pull requests.

O fluxo adotado será:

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
```

Cada integrante deverá realizar commits próprios na branch da funcionalidade pela qual ficou responsável. Ao concluir sua parte, a branch de funcionalidade será integrada à branch da sprint por meio de Pull Request interna no fork do grupo.

Ao final de cada sprint, a branch `sprint-n`, contendo todas as funcionalidades e artefatos da entrega, será usada para abrir uma única Pull Request do grupo para a branch `main` do repositório original.

> **Nota:** Após o merge dos _pull requests_ das _branches_ de funcionalidades nas _branches_ dos _sprints_, as de funcionalidades serão excluídas; a existência pregressa dessas branches pode ser verificada no histórico de pull requests.

O fluxo de *branching* e *merging*/*pull-requesting* é:

```text
feature/<funcionalidade> → sprint-n → EngSwCIC/CAMAAR/main
```

## Regras resumidas

- A branch `main` representa a versão principal do projeto.
- Cada sprint possui uma branch própria, como `sprint-1`.
- Cada funcionalidade ou grupo de issues possui uma branch própria, como `feature/templates`.
- Cada integrante deve fazer seus próprios commits na branch da funcionalidade sob sua responsabilidade.
- As branches de funcionalidade devem ser integradas à branch da sprint.
- O grupo deve abrir apenas uma Pull Request final por sprint para o repositório original.
- A branch da sprint não deve ser alterada após a abertura da Pull Request de entrega, exceto em caso de solicitação de correção.

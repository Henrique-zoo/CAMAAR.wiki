# Sprint 1

## 1. Objetivo da Sprint

A Sprint 1 teve como objetivo compreender o domínio do sistema CAMAAR, organizar o grupo, definir as funcionalidades a serem desenvolvidas e especificar os cenários de aceitação das histórias de usuário usando BDD com Cucumber.

Nesta sprint, as funcionalidades ainda não foram implementadas. O foco foi a definição dos artefatos iniciais do projeto, incluindo histórias de usuário, regras de negócio, modelo do sistema, cenários BDD, política de branching e organização das responsabilidades do grupo.

---

## 2. Entregas da Sprint 1

A Sprint 1 foi dividida em duas entregas principais.

### 2.1 Primeira entrega

A primeira entrega teve como foco o estudo inicial do sistema e a elaboração do relatório do modelo entidade-relacionamento.

Itens realizados:

- Fork do repositório do projeto CAMAAR;
- Inclusão dos integrantes do grupo no repositório;
- Estudo das issues e histórias de usuário disponíveis;
- Análise inicial do domínio do sistema;
- Elaboração do modelo de relacionamento das entidades/classes;
- Produção do relatório em PDF explicando o modelo do sistema.

### 2.2 Segunda entrega

A segunda entrega teve como foco a especificação das histórias de usuário e dos testes de aceitação.

Itens realizados:

- Definição das histórias de usuário no padrão Connextra;
- Identificação das regras de negócio de cada funcionalidade;
- Criação dos arquivos `.feature` com cenários BDD em Cucumber;
- Definição de pelo menos um caminho feliz e um caminho triste para as funcionalidades selecionadas;
- Divisão das issues entre os integrantes do grupo;
- Criação da Wiki do projeto;
- Definição da política de branching;
- Criação da branch `sprint-1`;
- Criação das branches de funcionalidade;
- Abertura de uma Pull Request única do grupo para a Sprint 1.

---

## 3. Papéis da Sprint

| Papel | Responsável |
|---|---|
| Scrum Master | Henrique Morcelles Salum |
| Product Owner | Rafael Sapienza Pinheiro |

### Scrum Master

O Scrum Master ficou responsável por acompanhar o andamento da sprint, organizar o fluxo de trabalho, auxiliar na remoção de impedimentos e garantir que os prazos e entregas fossem acompanhados pelo grupo.

### Product Owner

O Product Owner ficou responsável por auxiliar na priorização das funcionalidades, esclarecer regras de negócio e validar se as histórias de usuário e cenários BDD estavam coerentes com as necessidades do sistema.

---

## 4. Funcionalidades trabalhadas

Seguindo a abordagem BDD, as funcionalidades do projeto foram formuladas a partir das Histórias de Usuário, que já estavam bem definidas com *Issues* do projeto. Essas *User Stories* foram separadas por temas e dificuldade prevista de especificação dos cenários BDD em Cucumber e futura implementação das funcionalidades em 5 grupos, a fim de dividir proporcionalmente o trabalho entre os membros do grupo. A divisão foi:

| Grupo | Tema | Funcionalidades |
|---|---|---|
| Grupo 1 | Importação e atualização SIGAA | Importar dados do SIGAA, atualizar base de dados e solicitar definição de senha para usuários importados |
| Grupo 2 | Autenticação e senha | Login, definição de senha e redefinição de senha |
| Grupo 3 | Templates | Criar, visualizar, editar e deletar templates de formulários |
| Grupo 4 | Formulários | Criar formulários a partir de templates, escolher público-alvo e visualizar formulários criados |
| Grupo 5 | Avaliações e relatórios | Visualizar formulários pendentes, responder avaliações, baixar CSV e restringir gerenciamento por departamento |

---

## 5. Integrantes e responsabilidades
Os membros da equipe ficaram responsáveis pelos seguintes grupos de *Issues*/*User Stories*:

| Integrante | Matrícula | Responsabilidade na Sprint 1 |
|---|---|---|
| Nome do integrante 1 | Matrícula | Grupo 1 |
| Rafael Sapienza Pinheiro | 232006215 | Grupo 2 |
| Henrique Morcelles Salum | 232003008 | Grupo 3 |
| Henrique Marques Romeiro França | 242039130 | Grupo 4 |
| Nome do integrante 5 | Matrícula | Grupo 5 |

---

## 6. Histórias de usuário

As histórias de usuário foram escritas no padrão Connextra:

```text
Como [papel]
Quero [funcionalidade]
A fim de [benefício]
```

As histórias completas estão documentadas na página:
[Histórias de Usuário](./Historias-de-Usuario)

Resumo das histórias consideradas:

| Código | História | Grupo |
|---|---| --- |
| HU01 | Administrador importa dados de turmas, matérias e participantes do SIGAA | Grupo 1 |
| HU02 | Administrador atualiza a base de dados com dados atuais do SIGAA | Grupo 1 |
| HU03 | Administrador solicita definição de senha para usuários importados | Grupo 1 |
| HU04 | Usuário acessa o sistema com e-mail ou matrícula e senha | Grupo 2 |
| HU05 | Usuário define senha a partir do e-mail de solicitação de cadastro | Grupo 2 |
| HU06 | Usuário redefine senha a partir do e-mail de recuperação | Grupo 2 |
| HU07 | Administrador cria template de formulário | Grupo 3 |
| HU08 | Administrador visualiza templates criados | Grupo 3 |
| HU09 | Administrador edita ou deleta template sem afetar formulários já criados | Grupo 3 |
| HU10 | Administrador cria formulário baseado em template para turmas escolhidas | Grupo 4 |
| HU11 | Administrador escolhe se o formulário será para docentes ou discentes | Grupo 4 |
| HU12 | Administrador visualiza formulários criados | Grupo 4 |
| HU13 | Participante visualiza formulários não respondidos | Grupo 5 |
| HU14 | Participante responde questionário da turma | Grupo 5 |
| HU15 | Administrador baixa resultados de formulário em CSV | Grupo 5 |
| HU16 | Administrador gerencia somente turmas do próprio departamento | Grupo 5 |

---

## 7. Regras de negócio identificadas

| Código | Regra de negócio |
|---|---|
| RN01 | Dados de turmas, matérias e participantes devem ser importados a partir dos JSONs presentes no repositório. |
| RN02 | A importação não deve duplicar dados que já existam na base. |
| RN03 | A atualização da base deve corrigir registros existentes com dados atuais do SIGAA. |
| RN04 | Usuários importados inicialmente não possuem senha definida. |
| RN05 | O cadastro do usuário só é efetivado após a definição de senha. |
| RN06 | Usuários ativos devem possuir senha cadastrada. |
| RN07 | O usuário pode acessar o sistema usando e-mail ou matrícula. |
| RN08 | Usuários administradores devem visualizar a opção de gerenciamento no menu lateral. |
| RN09 | Apenas administradores podem criar templates de formulário. |
| RN10 | Apenas administradores podem criar formulários a partir de templates. |
| RN11 | Um template pode ser editado ou deletado sem afetar formulários já criados. |
| RN12 | Um formulário deve ser criado a partir de um template. |
| RN13 | Um formulário deve estar associado a uma ou mais turmas. |
| RN14 | Um formulário deve possuir público-alvo: docentes ou discentes. |
| RN15 | Participantes devem visualizar apenas formulários associados às turmas em que participam. |
| RN16 | Formulários já respondidos não devem aparecer como pendentes para o participante. |
| RN17 | Cada participante deve responder um formulário apenas uma vez por turma. |
| RN18 | Administradores só podem gerenciar turmas pertencentes ao próprio departamento. |
| RN19 | Os resultados de um formulário devem poder ser exportados em CSV. |

---

## 8. Cenários BDD

Os cenários BDD foram especificados usando Cucumber. Cada funcionalidade deve possuir pelo menos um caminho feliz e um caminho triste.

Os cenários completos estão documentados na página:

- [Cenários BDD](./Cenarios-BDD)

| Feature | Arquivo `.feature` | Caminho feliz | Caminho triste | Responsável |
|---|---|---|---|---|
| Importação de dados do SIGAA | `features/importar_dados_sigaa.feature` | Sim | Sim | Nome |
| Autenticação e senhas | `features/autenticacao_senhas.feature` | Sim | Sim | Nome |
| Gerenciamento de templates | `features/gerenciar_templates.feature` | Sim | Sim | Nome |
| Gerenciamento de formulários | `features/gerenciar_formularios.feature` | Sim | Sim | Nome |
| Avaliações e respostas | `features/avaliacoes_respostas.feature` | Sim | Sim | Nome |
| Relatórios e CSV | `features/exportar_resultados_csv.feature` | Sim | Sim | Nome |

---

## 9. Modelo do sistema

Durante a Sprint 1, o grupo elaborou um modelo inicial de classes/entidades para representar os principais conceitos do sistema.

Principais entidades identificadas:

- `Usuario`;
- `PerfilDiscente`;
- `PerfilDocente`;
- `PerfilAdmin`;
- `Departamento`;
- `Materia`;
- `Turma`;
- `ParticipacaoTurma`;
- `Template`;
- `Formulario`;
- `Questao`;
- `Opcao`;
- `Avaliacao`;
- `Resposta`.

O modelo completo está documentado na página:

- [Modelo de Classes](./Modelo-de-Classes)

---

## 10. Política de branching usada na Sprint 1

O grupo adotou uma política de branching baseada em uma branch principal, uma branch de sprint e branches de funcionalidade.

A branch principal do projeto é:

```text
main
```

Para a Sprint 1, foi criada a branch:

```text
sprint-1
```

A partir da branch `sprint-1`, foram criadas branches de funcionalidade para os grupos de issues sob responsabilidade dos integrantes.

Branches utilizadas na Sprint 1:

| Branch | Responsável | Funcionalidades |
|---|---|---|
| `feature/importacao-sigaa` | Nome | Importação, atualização e cadastro inicial de usuários |
| `feature/autenticacao-senhas` | Nome | Login, definição e redefinição de senha |
| `feature/templates` | Nome | Criação, visualização, edição e remoção de templates |
| `feature/formularios` | Nome | Criação e visualização de formulários |
| `feature/avaliacoes-relatorios` | Nome | Respostas, CSV e controle departamental |

Fluxo adotado:

```text
main
└── sprint-1
    ├── feature/importacao-sigaa
    ├── feature/autenticacao-senhas
    ├── feature/templates
    ├── feature/formularios
    └── feature/avaliacoes-relatorios
```

Ao final da sprint, as branches de funcionalidade foram integradas à branch `sprint-1`. Em seguida, o grupo abriu uma única Pull Request da branch `sprint-1` do fork para a branch `main` do repositório original.

Fluxo final:

```text
feature/<funcionalidade> → sprint-1 → EngSwCIC/CAMAAR/main
```

A política completa está documentada na página:

- [Política de Branching](./Politica-de-Branching)

---

## 11. Critérios para pontuação das histórias

A pontuação das histórias foi feita usando story points, considerando complexidade, incerteza, quantidade de regras de negócio, número de entidades envolvidas e esforço esperado de implementação e testes. A escala adotada foi:

```text
1, 2, 3, 5, 8, 13
```

Valores menores indicam histórias simples, com pouca lógica, baixo risco, poucas entidades envolvidas e poucos cenários alternativos. Valores maiores indicam histórias mais complexas ou incertas, com mais regras de negócio, validações, dependências e caminhos de erro.

---

## 12. Pontuação das histórias e velocity

As histórias foram pontuadas considerando a complexidade estimada de especificação e futura implementação.

| História | Pontos |
|---|---:|
| HU01 — Importar dados do SIGAA | 8 |
| HU02 — Atualizar base de dados do SIGAA | 5 |
| HU03 — Solicitar definição de senha | 5 |
| HU04 — Login | 5 |
| HU05 — Definir senha | 3 |
| HU06 — Redefinir senha | 3 |
| HU07 — Criar template | 5 |
| HU08 — Visualizar templates | 3 |
| HU09 — Editar/deletar template | 5 |
| HU10 — Criar formulário baseado em template | 8 |
| HU11 — Escolher público-alvo | 3 |
| HU12 — Visualizar formulários | 3 |
| HU13 — Visualizar formulários não respondidos | 5 |
| HU14 — Responder questionário | 8 |
| HU15 — Baixar CSV | 5 |
| HU16 — Gerenciar turmas do departamento | 5 |

**Total de pontos estimados para a Sprint 1**: 79 pontos

---

## 13. Status da Sprint 1

| Item | Status |
|---|---|
| Fork do repositório criado | Concluído |
| Integrantes adicionados ao fork | Concluído |
| Modelo inicial do sistema elaborado | Concluído |
| Histórias de usuário definidas | Concluído |
| Regras de negócio identificadas | Concluído |
| Cenários BDD especificados | Em andamento |
| Branch `sprint-1` criada | Concluído |
| Branches de funcionalidade criadas | Em andamento |
| Pull Request da Sprint 1 aberta | Pendente |
| Wiki criada | Concluído |

---

## 14. Considerações finais

A Sprint 1 estabeleceu a base do projeto CAMAAR. Nela, o grupo compreendeu as funcionalidades esperadas, definiu as histórias de usuário, identificou regras de negócio e especificou os cenários BDD que orientarão a implementação nas próximas sprints.

A implementação das funcionalidades será realizada na Sprint 2, tomando como base os cenários de aceitação definidos nesta sprint.

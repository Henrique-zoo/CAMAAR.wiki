# Modelo de Classes

## 1. Objetivo

Esta página documenta o modelo de classes proposto para o sistema CAMAAR, descrevendo as principais entidades do domínio, seus atributos, relacionamentos e regras de negócio associadas.

O modelo foi elaborado a partir das histórias de usuário do projeto, especialmente aquelas relacionadas à importação de dados do SIGAA, gerenciamento de templates e formulários, submissão de avaliações, exportação de resultados e restrição de acesso por departamento.

---

## 2. Diagrama de classes

<img width="100%" alt="Diagrama de Classes" src="https://github.com/user-attachments/assets/282eac0e-9759-409e-9208-fdc5d0a6443f" />

---

## 3. Visão geral do modelo

O modelo de classes do CAMAAR foi estruturado para representar o fluxo completo de avaliação de turmas, desde a importação dos dados acadêmicos até a submissão e exportação das respostas.

A entidade central do modelo é `Usuario`, que representa qualquer pessoa capaz de acessar o sistema. Um usuário pode possuir perfis específicos, como `PerfilDiscente`, `PerfilDocente` e `PerfilAdmin`. O `PerfilDiscente` representa usuários que participam de turmas como discentes; o `PerfilDocente` representa usuários vinculados à atuação docente; e o `PerfilAdmin` representa usuários com permissão administrativa no sistema.

O administrador, portanto, não foi modelado como uma classe independente de `Usuario`, mas como um perfil associado ao usuário. Essa decisão evita duplicação de dados como nome, e-mail, senha e status de ativação, mantendo a autenticação centralizada em `Usuario`. O `PerfilAdmin` é usado para representar as permissões administrativas, como importar dados do SIGAA, criar templates, criar formulários, visualizar resultados e exportar dados em CSV.

O modelo também representa a estrutura acadêmica por meio de `Departamento`, `Materia` e `Turma`. Um departamento possui matérias, e uma matéria possui turmas ofertadas em determinados anos e semestres. Assim, a turma não se liga diretamente ao departamento; essa relação é obtida por meio da matéria associada. As participações em turmas são registradas por `ParticipacaoTurma`, indicando se o usuário participa daquela turma como docente ou discente.

A criação de avaliações é organizada por meio de `Template`, `Formulario`, `Questao` e `Opcao`. O template representa um modelo reutilizável de formulário; o formulário representa uma avaliação concreta criada a partir de um template e associada a uma turma; e as questões e opções representam o conteúdo respondido pelos participantes.

As respostas dos participantes são representadas por `Avaliacao` e `Resposta`. Uma avaliação corresponde ao preenchimento de um formulário por uma participação específica em uma turma. Cada resposta fica associada a uma questão e pode ser textual ou baseada em opções escolhidas.

---

## 4. Classes principais

### 4.1 `Usuario`

Representa uma pessoa com acesso potencial ao sistema.

Atributos:

| Atributo | Tipo | Descrição |
|---|---|---|
| `id` | `bigint` | Identificador do usuário. |
| `nome` | `string` | Nome do usuário. |
| `email` | `string` | E-mail institucional ou de acesso. |
| `senha_digest` | `string` | Representação segura da senha. Pode ser nula enquanto o usuário estiver pendente. |
| `status` | `StatusUsuario` | Estado da conta do usuário. |

Relacionamentos:

| Relação | Multiplicidade | Descrição |
|---|---:|---|
| `Usuario` — `PerfilDiscente` | `1 — 0..1` | Um usuário pode ter perfil discente. |
| `Usuario` — `PerfilDocente` | `1 — 0..1` | Um usuário pode ter perfil docente. |
| `Usuario` — `PerfilAdmin` | `1 — 0..1` | Um usuário pode ter perfil administrativo. |
| `Usuario` — `ParticipacaoTurma` | `1 — 0..n` | Um usuário pode participar de várias turmas. |

Regras associadas:

- Usuários importados inicialmente podem estar com `status = Pendente`.
- Usuários pendentes podem não possuir senha definida.
- Usuários ativos devem possuir senha definida.

---

### 4.2 `PerfilDiscente`

Representa os dados específicos de um usuário discente.

Atributos:

| Atributo | Tipo | Descrição |
|---|---|---|
| `id` | `bigint` | Identificador do perfil. |
| `usuario_id` | `bigint` | Usuário associado. |
| `matricula` | `string` | Matrícula discente. |

Relacionamentos:

| Relação | Multiplicidade | Descrição |
|---|---:|---|
| `PerfilDiscente` — `Usuario` | `1 — 1` | Cada perfil discente pertence a um usuário. |

Regras associadas:

- Um usuário pode ter no máximo um perfil discente.
- A matrícula discente deve ser única.

---

### 4.3 `PerfilDocente`

Representa os dados específicos de um usuário docente.

Atributos:

| Atributo | Tipo | Descrição |
|---|---|---|
| `id` | `bigint` | Identificador do perfil. |
| `usuario_id` | `bigint` | Usuário associado. |
| `departamento_id` | `bigint` | Departamento ao qual o docente está vinculado. |
| `identificador_funcional` | `string` | Identificador institucional ou funcional do docente. |

Relacionamentos:

| Relação | Multiplicidade | Descrição |
|---|---:|---|
| `PerfilDocente` — `Usuario` | `1 — 1` | Cada perfil docente pertence a um usuário. |
| `PerfilDocente` — `Departamento` | `n — 1` | Vários docentes podem pertencer a um departamento. |

---

### 4.4 `PerfilAdmin`

Representa que um usuário possui permissões administrativas no sistema.

Atributos:

| Atributo | Tipo | Descrição |
|---|---|---|
| `id` | `bigint` | Identificador do perfil administrativo. |
| `usuario_id` | `bigint` | Usuário associado. |
| `departamento_id` | `bigint` | Departamento sob responsabilidade administrativa. |

Relacionamentos:

| Relação | Multiplicidade | Descrição |
|---|---:|---|
| `PerfilAdmin` — `Usuario` | `1 — 1` | Cada perfil administrativo pertence a um usuário. |
| `PerfilAdmin` — `Departamento` | `n — 1` | Vários administradores podem estar vinculados a um departamento. |

Regras associadas:

- Apenas usuários com perfil administrativo podem criar templates e formulários.
- Um administrador só pode gerenciar turmas cujas matérias pertençam ao departamento ao qual está vinculado.

Observação: pode ser que criemos uma figura de `SuperAdmin`, que não está necessariamente vinculado a um departamento, sendo capaz de administrar turmas de vários departamentos.
---

## 5. Estrutura acadêmica

### 5.1 `Departamento`

Representa um departamento acadêmico responsável por matérias e vinculado a perfis docentes e administrativos.

Atributos:

| Atributo | Tipo | Descrição |
|---|---|---|
| `id` | `bigint` | Identificador do departamento. |
| `nome` | `string` | Nome do departamento. |

Relacionamentos:

| Relação | Multiplicidade | Descrição |
|---|---:|---|
| `Departamento` — `Materia` | `1 — 0..n` | Um departamento pode ofertar várias matérias. |
| `Departamento` — `PerfilDocente` | `1 — 0..n` | Um departamento pode ter vários docentes vinculados. |
| `Departamento` — `PerfilAdmin` | `1 — 0..n` | Um departamento pode ter vários administradores vinculados. |

Regras associadas:

- Um departamento pode existir mesmo que ainda não possua matérias importadas.
- A restrição departamental dos administradores é aplicada indiretamente às turmas por meio das matérias vinculadas ao departamento.

---

### 5.2 `Materia`

Representa uma matéria/disciplina acadêmica importada do SIGAA e vinculada a um departamento.

Atributos:

| Atributo | Tipo | Descrição |
|---|---|---|
| `id` | `bigint` | Identificador da matéria. |
| `codigo` | `string` | Código institucional da matéria. |
| `nome` | `string` | Nome da matéria. |
| `departamento_id` | `bigint` | Departamento responsável pela matéria. |

Relacionamentos:

| Relação | Multiplicidade | Descrição |
|---|---:|---|
| `Materia` — `Departamento` | `n — 1` | Cada matéria pertence a um departamento. |
| `Materia` — `Turma` | `1 — 0..n` | Uma matéria pode possuir várias turmas ofertadas em diferentes períodos. |

Regras associadas:

- Uma matéria pertence a exatamente um departamento.
- Uma matéria pode existir mesmo que não possua turmas cadastradas em determinado período.
- O código da matéria deve ser único, ou ao menos único dentro do departamento, conforme o formato dos dados importados do SIGAA.

---

### 5.3 `Turma`

Representa uma oferta concreta de uma matéria em determinado ano e semestre.

Atributos:

| Atributo | Tipo | Descrição |
|---|---|---|
| `id` | `bigint` | Identificador da turma. |
| `numero` | `string` | Número ou código da turma. |
| `ano` | `integer` | Ano de oferta. |
| `semestre` | `Semestre` | Semestre de oferta. |
| `materia_id` | `bigint` | Matéria associada à turma. |

Relacionamentos:

| Relação | Multiplicidade | Descrição |
|---|---:|---|
| `Turma` — `Materia` | `n — 1` | Cada turma pertence a uma matéria. |
| `Turma` — `ParticipacaoTurma` | `1 — 0..n` | Uma turma possui várias participações de docentes e discentes. |
| `Turma` — `Formulario` | `1 — 0..1` | Uma turma pode possuir um formulário de avaliação. |

Regras associadas:

- Uma turma deve estar associada a uma matéria.
- O departamento de uma turma é obtido por meio da matéria associada: `turma.materia.departamento`.
- Um administrador só pode gerenciar uma turma se o departamento da matéria da turma for o mesmo departamento do seu `PerfilAdmin`.
- A combinação entre matéria, número da turma, ano e semestre deve identificar uma oferta específica.

---

## 6. Participação em turmas

### 6.1 `ParticipacaoTurma`

Representa o vínculo de um usuário com uma turma, indicando se ele participa como docente ou discente.

Atributos:

| Atributo | Tipo | Descrição |
|---|---|---|
| `id` | `bigint` | Identificador da participação. |
| `tipo_participacao` | `Participacao` | A participação pode ser como docente ou discente. |
| `usuario_id` | `bigint` | Usuário participante. |
| `turma_id` | `bigint` | Turma associada. |
| `tipo` | `TipoParticipacao` | Tipo da participação: docente ou discente. |

Relacionamentos:

| Relação | Multiplicidade | Descrição |
|---|---:|---|
| `ParticipacaoTurma` — `PerfilDiscente` | `n — 0..1` | Cada participação pode pertencer a um discente. |
| `ParticipacaoTurma` — `PerfilDocente` | `n — 0..1` | Cada participação pertence a um docente. |
| `ParticipacaoTurma` — `Turma` | `n — 1` | Cada participação pertence a uma turma. |
| `ParticipacaoTurma` — `Avaliacao` | `1 — 0..n` | Uma participação pode gerar avaliações. |

Regras associadas:

- O público-alvo de um formulário deve ser compatível com o tipo da participação.
- Um participante só pode responder formulários vinculados às turmas em que participa.

---

## 7. Templates e formulários

### 7.1 `Template`

Representa um modelo reutilizável de formulário.

Atributos:

| Atributo | Tipo | Descrição |
|---|---|---|
| `id` | `bigint` | Identificador do template. |
| `adm_id` | `bigint` | O template é criado por um administrador. |
| `titulo` | `string` | Título do template. |
| `descricao` | `text` | Descrição opcional. |
| `criado_em` | `datetime` | Data e hora da criação. |

Relacionamentos:

| Relação | Multiplicidade | Descrição |
|---|---:|---|
| `Template` — `UtilizacaoQuestao` | `1 — 1..n` | Um template utiliza uma ou mais questões. | 
| `Template` — `Formulario` | `1 — 0..n` | Um template pode originar vários formulários. |

Regras associadas:

- Apenas administradores podem criar templates.
- Templates podem ser editados ou deletados sem afetar formulários já criados.
- As questões de um template devem ser copiadas para todos os formulários derivados dele.

---

### 7.2 `Formulario`

Representa uma avaliação concreta criada a partir de um template e associada a uma turma.

Atributos:

| Atributo | Tipo | Descrição |
|---|---|---|
| `id` | `bigint` | Identificador do formulário. |
| `adm_id` | `bigint` | Um formulário é criado por um administrador. |
| `template_id` | `bigint` | Template de origem. |
| `turma_id` | `bigint` | Turma avaliada. |
| `publico_alvo` | `PublicoFormulario` | Público-alvo: docentes ou discentes. |
| `criado_em` | `datetime` | Data e horário da criação do formulário. |

Relacionamentos:

| Relação | Multiplicidade | Descrição |
|---|---:|---|
| `Formulario` — `PerfilAdmin` | `n — 1` | Cada formulário é criado por um administrador. |
| `Formulario` — `Template` | `n — 1` | Cada formulário pode ter sido criado a partir de um template. |
| `Formulario` — `Turma` | `n — 1` | Cada formulário está associado a uma turma. |
| `Formulario` — `UtilizacaoQuestao` | `1 — 1..n` | Um formulário utiliza uma ou mais questões. |
| `Formulario` — `Avaliacao` | `1 — 0..n` | Um formulário pode receber várias avaliações. |

Regras associadas:

- Apenas administradores podem criar formulários.
- Um formulário deve ter público-alvo definido: docentes ou discentes.
- O formulário deve estar associado a uma turma.
- Se um administrador selecionar várias turmas, o sistema pode criar um formulário separado para cada turma.

---

### 7.3 `Questao`

Representa uma pergunta pertencente a um *template* ou formulário.

Atributos:

| Atributo | Tipo | Descrição |
|---|---|---|
| `id` | `bigint` | Identificador da questão. |
| `enunciado` | `text` | Texto da pergunta. |
| `tipo` | `TipoQuestao` | Tipo da pergunta. |

Relacionamentos:

| Relação | Multiplicidade | Descrição |
|---|---:|---|
| `Questao` — `Formulario` | `n — 0..1` | Cada questão pode pertencer a um formulário. |
| `Questao` — `Template` | `n — 0..1` | Cada questão pode pertencer a um *template*. |
| `Questao` — `Opcao` | `1 — 0..n` | Uma questão pode possuir opções. |
| `Questao` — `Resposta` | `1 — 0..1` | Uma questão pode receber várias respostas (de fato, recebe várias, mas isso é modelado pela cardinalidade das relações `Formulario` — `Avaliacao` e `Avaliacao` — `Resposta`). |

Regras associadas:

- Questões textuais não devem possuir opções.
- Questões de opção devem possuir opções cadastradas.
- Questões podem ser reaproveitadas por vários formulários/templates.

---

### 7.4 `UtilizacaoQuestao`
Representa o vínculo de uma questão com um *template* ou formulário.

Atributos:

| Atributo | Tipo | Descrição |
|---|---|---|
| `id` | `bigint` | Identificador da utilização da questão. |
| `numero` | `integer` | Número da questão na utilização (para exibição em ordem adequada). |
| `parent_id` | `bigint` | Formulário ou *template* ao qual a utilização pertence. |
| `questao_id` | `bigint` | Questão sendo utilizada. |

### 7.4 `Opcao`

Representa uma alternativa de resposta para uma questão objetiva.

Atributos:

| Atributo | Tipo | Descrição |
|---|---|---|
| `id` | `bigint` | Identificador da opção. |
| `questao_id` | `bigint` | Questão associada. |
| `numero` | `int` | Número da opção para correta ordenação. |
| `texto` | `string` | Texto da alternativa. |

Relacionamentos:

| Relação | Multiplicidade | Descrição |
|---|---:|---|
| `Opcao` — `Questao` | `n — 1` | Cada opção pertence a uma questão. |
| `Opcao` — `OpcaoEscolhida` | `1 — 0..n` | Uma opção pode ser escolhida em várias respostas. |

---

## 8. Avaliações e respostas

### 8.1 `Avaliacao`

Representa o preenchimento de um formulário por um participante de uma turma.

Atributos:

| Atributo | Tipo | Descrição |
|---|---|---|
| `id` | `bigint` | Identificador da avaliação. |
| `formulario_id` | `bigint` | Formulário respondido. |
| `participacao_turma_id` | `bigint` | Participação que respondeu o formulário. |
| `respondido_em` | `datetime` | Data e hora da submissão. |

Relacionamentos:

| Relação | Multiplicidade | Descrição |
|---|---:|---|
| `Avaliacao` — `Formulario` | `n — 1` | Cada avaliação responde a um formulário. |
| `Avaliacao` — `ParticipacaoTurma` | `n — 1` | Cada avaliação é feita por uma participação em turma. |
| `Avaliacao` — `Resposta` | `1 — 0..n` | Cada avaliação contém respostas às questões do formulário. |

Regras associadas:

- Uma participação só pode responder um mesmo formulário uma vez.
- A participação deve pertencer à mesma turma do formulário.
- O tipo da participação deve corresponder ao público-alvo do formulário.

---

### 8.2 `Resposta`

Representa a resposta dada a uma questão dentro de uma avaliação.

Atributos:

| Atributo | Tipo | Descrição |
|---|---|---|
| `id` | `bigint` | Identificador da resposta. |
| `avaliacao_id` | `bigint` | Avaliação associada. |
| `questao_id` | `bigint` | Questão respondida. |

Relacionamentos:

| Relação | Multiplicidade | Descrição |
|---|---:|---|
| `Resposta` — `Avaliacao` | `n — 1` | Cada resposta pertence a uma avaliação. |
| `Resposta` — `Questao` | `n — 1` | Cada resposta responde a uma questão. |
| `Resposta` — `Texto` | `1 — 0..1` | Uma resposta textual possui um texto. |
| `Resposta` — `OpcaoEscolhida` | `1 — 0..n` | Uma resposta objetiva pode possuir opções escolhidas. |

Regras associadas:

- Para questão textual, a resposta deve possuir texto e não deve possuir opções escolhidas.
- Para questão objetiva, a resposta deve possuir uma ou mais opções escolhidas e não deve possuir texto.

---

### 8.3 `Texto`

Representa o conteúdo textual de uma resposta a uma questão aberta.

Atributos sugeridos:

| Atributo | Tipo | Descrição |
|---|---|---|
| `id` | `bigint` | Identificador do texto. |
| `resposta_id` | `bigint` | Resposta associada. |
| `conteudo` | `text` | Texto submetido pelo participante. |

---

### 8.4 `OpcaoEscolhida`

Representa uma opção selecionada em uma resposta objetiva.

Atributos sugeridos:

| Atributo | Tipo | Descrição |
|---|---|---|
| `id` | `bigint` | Identificador da escolha. |
| `resposta_id` | `bigint` | Resposta associada. |
| `opcao_id` | `bigint` | Opção selecionada. |

Relacionamentos:

| Relação | Multiplicidade | Descrição |
|---|---:|---|
| `OpcaoEscolhida` — `Resposta` | `n — 1` | Cada escolha pertence a uma resposta. |
| `OpcaoEscolhida` — `Opcao` | `n — 1` | Cada escolha referencia uma opção. |

---

## 9. Tipos enumerados

Os tipos enumerados do diagrama podem ser implementados em Rails como atributos `enum` nos models, normalmente armazenados como `string` ou `integer` no banco.

| Enum | Valores | Classe(s) associada(s) |
|---|---|---|
| `StatusUsuario` | `Pendente`, `Ativo` | `Usuario` |
| `Semestre` | `Primeiro`, `Segundo`, `Verao` | `Turma` |
| `TipoParticipacao` | `Discente`, `Docente` | `ParticipacaoTurma` |
| `PublicoAlvo` | `Discentes`, `Docentes` | `Formulario` |
| `TipoQuestao` | `Objetiva`, `Discursiva` | `Questao` |

---

## 10. Decisões de modelagem

### 10.1 Perfis em vez de herança

O modelo utiliza perfis associados a `Usuario`, em vez de subclasses como `Aluno < Usuario` e `Professor < Usuario`.

Essa escolha evita problemas de herança em ActiveRecord e permite que um mesmo usuário possua mais de um perfil, se necessário.

Exemplo:

- Um usuário pode ter `PerfilDocente`.
- Um usuário pode ter `PerfilAdmin`.
- Um usuário pode ser docente e administrador ao mesmo tempo.

---

### 10.2 `PerfilAdmin` como perfil separado

O administrador foi modelado como perfil associado ao usuário, e não como classe independente.

Isso evita duplicação de dados como nome, e-mail e senha, que pertencem ao `Usuario`, e unifica os possíveis vários perfis de um usuário em uma conta.

---

### 10.3 `ParticipacaoTurma` para representar vínculo com turma

A relação entre usuário e turma foi modelada por meio de `ParticipacaoTurma`, pois o sistema precisa saber se o participante está vinculado à turma como docente ou discente.

Essa informação é necessária para definir quais formulários o usuário pode visualizar e responder.

---

### 10.4 `Materia` entre `Departamento` e `Turma`

A classe `Materia` foi incluída entre `Departamento` e `Turma` para representar melhor o domínio acadêmico descrito nas histórias de usuário.

As issues mencionam a importação de turmas, matérias e participantes do SIGAA. Por isso, o modelo separa a matéria, que representa a disciplina acadêmica, da turma, que representa uma oferta específica dessa matéria em determinado ano e semestre.

Com essa decisão, a relação acadêmica fica organizada assim:

| Relação | Significado |
|---|---|
| `Departamento` — `Materia` | Um departamento é responsável por várias matérias. |
| `Materia` — `Turma` | Uma matéria pode ser ofertada em várias turmas. |

A restrição de gerenciamento por departamento também passa por essa cadeia. Um administrador pode gerenciar uma turma somente quando:

`turma.materia.departamento_id == perfil_admin.departamento_id`

Essa modelagem evita armazenar `departamento_id` diretamente em `Turma`, reduzindo redundância e evitando inconsistências entre a matéria e a turma.

---

### 10.5 Separação entre `Template`, `Formulario` e `Avaliacao`

O modelo separa três conceitos diferentes:

| Classe | Significado |
|---|---|
| `Template` | Modelo reutilizável de formulário. |
| `Formulario` | Avaliação concreta criada a partir de um template e vinculada a uma turma. |
| `Avaliacao` | Submissão feita por um participante ao responder um formulário. |

Essa separação permite que um template origine vários formulários e que cada formulário receba várias avaliações.

---

### 10.6 Respostas textuais e objetivas

Como as questões podem ser textuais ou de opções, a resposta foi modelada de modo flexível:

- `Texto` armazena respostas abertas.
- `OpcaoEscolhida` armazena alternativas selecionadas.

Assim, o sistema pode representar questões abertas, de opção única ou de múltipla escolha.

---

## 11. Regras de integridade

Algumas restrições devem ser garantidas pelo banco ou pela aplicação Rails:

| Regra | Implementação sugerida |
|---|---|
| Um usuário tem no máximo um perfil discente | Índice único em `perfis_discentes.usuario_id` |
| Um usuário tem no máximo um perfil docente | Índice único em `perfis_docentes.usuario_id` |
| Um usuário tem no máximo um perfil admin | Índice único em `perfis_admin.usuario_id` |
| Uma matéria não deve se repetir pelo mesmo código | Índice único em `materias.codigo`, ou em `materias(departamento_id, codigo)` se o código for único apenas dentro do departamento |
| Uma turma não deve se repetir para a mesma matéria, número, ano e semestre | Índice único em `turmas(materia_id, numero, ano, semestre)` |
| Uma participação não deve se repetir para o mesmo usuário, turma e tipo | Índice único em `participacoes_turma(usuario_id, turma_id, tipo)` |
| Uma participação só responde um formulário uma vez | Índice único em `avaliacoes(formulario_id, participacao_turma_id)` |
| Uma avaliação possui no máximo uma resposta por questão | Índice único em `respostas(avaliacao_id, questao_id)` |
| Uma opção não deve ser repetida na mesma resposta | Índice único em `opcoes_escolhidas(resposta_id, opcao_id)` |

---

## 12. Observações finais

O modelo foi elaborado para representar as principais regras de negócio identificadas nas issues do projeto. Ele busca equilibrar clareza conceitual e viabilidade de implementação em Ruby on Rails.

Algumas decisões, como manter `PerfilAdmin` como classe separada ou substituí-lo por um booleano em `Usuario`, podem ser ajustadas durante a implementação, desde que as regras de negócio sejam preservadas. A inclusão de `Materia` torna explícita a diferença entre a disciplina acadêmica e suas turmas ofertadas, o que aproxima o modelo das issues que mencionam matérias importadas do SIGAA.
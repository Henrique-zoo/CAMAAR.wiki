# 📘 Guia de Uso do CAMAAR

Este guia explica, de forma prática, como o sistema CAMAAR funciona do ponto de vista de quem vai utilizá-lo ou avaliá-lo — usuários comuns e administradores.

> ⚠️ **Antes de prosseguir:** para que o envio de e-mails (convites de cadastro e redefinição de senha) funcione durante a avaliação, é necessário configurar a chave da API da Brevo. O passo a passo completo está na subseção **[Documentação do Sistema](./Documentação-do-Sistema)**, da Sprint 2. Recomendamos fortemente a leitura daquela página antes de testar os fluxos descritos aqui.

---

## 1. O que é o CAMAAR

O CAMAAR é um sistema para gerenciamento e acompanhamento de avaliações acadêmicas. Administradores criam modelos de avaliação (templates), publicam formulários para turmas e acompanham as respostas. Alunos e docentes, por sua vez, acessam o sistema para responder às avaliações vinculadas às suas turmas.

---

## 2. Autenticação e acesso

Para entrar no sistema, o usuário informa sua **matrícula ou e-mail**, junto com a senha cadastrada.

Existem dois níveis principais de acesso:

- **Usuário comum:** visualiza e responde avaliações pendentes.
- **Administrador:** além de responder avaliações, gerencia dados acadêmicos, templates, formulários e resultados. A interface exibe uma aba exclusiva de **Gerenciamento** na barra lateral apenas para esse perfil.

O cadastro dos usuários depende dos dados importados do SIGAA. Após a importação, o administrador pode enviar solicitações de cadastro para docentes e discentes ainda pendentes. Cada um recebe um convite por e-mail com um token temporário para concluir o cadastro e definir sua senha.

Também é possível **redefinir a senha**: o usuário solicita a recuperação, recebe um link/token por e-mail e define uma nova senha dentro do prazo permitido.

Independentemente do nível de acesso, um botão circular no canto superior direito (com a inicial do nome do usuário) dá acesso a um menu com matrícula, e-mail e a opção de sair do sistema.

---

## 3. Página inicial

Após o login, o usuário vê suas **avaliações pendentes** — formulários que ainda precisam ser respondidos. Cada avaliação está associada a uma turma e a um formulário publicado por um administrador. Basta clicar em uma avaliação pendente para abrir o formulário e enviar as respostas.

---

## 4. Pesquisa

O sistema tem uma barra de pesquisa unificada, com sugestões e filtros, para localizar avaliações, matérias, turmas, templates e formulários.

- **Usuários comuns** pesquisam apenas avaliações relacionadas a eles.
- **Administradores** também pesquisam templates de outros administradores (de qualquer departamento) e formulários do próprio departamento.

A busca pode ser feita por nome ou código da matéria, título do template, ou identificação da turma (ex.: `"Estruturas de Dados 1"` ou `"CIC0001 A"`).

---

## 5. Templates

Templates são modelos de avaliação criados por administradores, definindo título, descrição, perguntas e opções de resposta. Um template é reutilizável: uma vez criado, pode ser usado para publicar formulários em diferentes turmas.

*Exemplo: um template "Avaliação da disciplina" com perguntas sobre metodologia, conteúdo, material utilizado e desempenho geral da turma.*

---

## 6. Formulários

Um formulário é a aplicação real de um template em uma ou mais turmas. Ao criar um formulário, o administrador escolhe um template e define o público-alvo (a turma). A partir daí, o formulário fica disponível para os usuários vinculados àquela turma responderem, e gera automaticamente uma avaliação pendente para cada participante.

---

## 7. Avaliações

Avaliações são as respostas individuais que cada usuário deve preencher, geradas a partir da publicação de um formulário para uma turma. Elas aparecem na página inicial e na área de avaliações pendentes. Após o envio das respostas, a avaliação deixa de ser pendente.

---

## 8. Gerenciamento (área administrativa)

Acessível apenas para administradores, a área de Gerenciamento permite:

- Importar dados acadêmicos do SIGAA.
- Enviar solicitações de cadastro para usuários pendentes.
- Criar e gerenciar templates.
- Criar formulários a partir de templates.
- Visualizar formulários publicados.
- Acompanhar resultados dos formulários.

A importação de dados atualiza matérias, turmas, docentes e discentes com base no arquivo JSON do SIGAA, mantendo o sistema sincronizado com os dados acadêmicos. Um administrador só gerencia turmas do próprio departamento — os convites de cadastro, por exemplo, são enviados apenas para os pendentes das turmas do seu departamento.

---

## 9. Fluxo geral do sistema

1. O administrador importa os dados acadêmicos do SIGAA.
2. O sistema cadastra ou atualiza matérias, turmas, docentes e discentes.
3. O administrador envia convites para usuários que ainda não concluíram o cadastro.
4. Os usuários acessam o e-mail, concluem o cadastro e criam uma senha.
5. O administrador cria templates de avaliação.
6. O administrador cria formulários a partir desses templates.
7. O formulário é publicado para uma turma.
8. Os usuários da turma recebem avaliações pendentes.
9. Os usuários respondem às avaliações.
10. O administrador acompanha os resultados.

---

## 10. Glossário

| Termo | Significado |
|---|---|
| Usuário | Pessoa que acessa o sistema. |
| Administrador | Usuário com permissão para gerenciar dados, templates e formulários. |
| Matéria | Disciplina cadastrada no sistema. |
| Turma | Oferta de uma matéria em determinado ano, semestre e número. |
| Template | Modelo de perguntas usado para criar formulários. |
| Formulário | Avaliação publicada para uma turma com base em um template. |
| Avaliação | Resposta individual que cada usuário deve preencher. |
| SIGAA | Fonte dos dados acadêmicos importados pelo sistema. |
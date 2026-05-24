# Histórias de Usuário

## 1. Objetivo

Esta página documenta as histórias de usuário consideradas para o desenvolvimento do sistema CAMAAR. As histórias foram escritas no padrão Connextra, relacionando o papel do usuário, a funcionalidade desejada e o benefício esperado.

Modelo adotado:

> Como [papel]  
> Quero [funcionalidade]  
> A fim de [benefício]

As histórias foram agrupadas por área funcional para facilitar a divisão de responsabilidades entre os integrantes do grupo e a posterior especificação dos cenários BDD em Cucumber.

---

## 2. Grupos de histórias

| Grupo | Área | Histórias relacionadas |
|---|---|---|
| Grupo 1 | Importação e atualização SIGAA | HU01, HU02, HU03 |
| Grupo 2 | Autenticação e senhas | HU04, HU05, HU06 |
| Grupo 3 | Templates de formulários | HU07, HU08, HU09 |
| Grupo 4 | Formulários | HU10, HU11, HU12 |
| Grupo 5 | Avaliações, relatórios e controle departamental | HU13, HU14, HU15, HU16 |

---

## 3. Histórias de usuário

### HU01 — Importar dados do SIGAA

**Como** Administrador  
**Quero** importar dados de turmas, matérias e participantes do SIGAA, caso não existam na base de dados atual  
**A fim de** alimentar a base de dados do sistema.

**Observação:** utilizar os JSONs presentes no repositório.

**Grupo responsável:** Grupo 1 — Importação e atualização SIGAA.

---

### HU02 — Atualizar base de dados com dados atuais do SIGAA

**Como** Administrador  
**Quero** atualizar a base de dados já existente com os dados atuais do SIGAA  
**A fim de** corrigir a base de dados do sistema.

**Grupo responsável:** Grupo 1 — Importação e atualização SIGAA.

---

### HU03 — Solicitar definição de senha para usuários importados

**Como** Administrador  
**Quero** cadastrar participantes de turmas do SIGAA ao importar dados de usuários novos para o sistema  
**A fim de** que eles acessem o sistema CAMAAR.

**Observação:** apesar de a issue citar cadastro de usuário, o que é feito inicialmente é a solicitação da definição da senha. O cadastro do aluno/professor como usuário só é realmente efetivado após a definição da senha.

**Grupo responsável:** Grupo 1 — Importação e atualização SIGAA.

---

### HU04 — Acessar o sistema

**Como** Usuário do sistema  
**Quero** acessar o sistema utilizando um e-mail ou matrícula e uma senha já cadastrada  
**A fim de** responder formulários ou gerenciar o sistema.

**Observação:** quando o usuário logado for administrador, deve-se mostrar a opção de gerenciamento no menu lateral.

**Grupo responsável:** Grupo 2 — Autenticação e senhas.

---

### HU05 — Definir senha inicial

**Como** Usuário  
**Quero** definir uma senha para o meu usuário a partir do e-mail do sistema de solicitação de cadastro  
**A fim de** acessar o sistema.

**Grupo responsável:** Grupo 2 — Autenticação e senhas.

---

### HU06 — Redefinir senha

**Como** Usuário  
**Quero** redefinir uma senha para o meu usuário a partir do e-mail recebido após a solicitação da troca de senha  
**A fim de** recuperar o meu acesso ao sistema.

**Grupo responsável:** Grupo 2 — Autenticação e senhas.

---

### HU07 — Criar template de formulário

**Como** Administrador  
**Quero** criar um template de formulário contendo as questões do formulário  
**A fim de** gerar formulários de avaliações para avaliar o desempenho das turmas.

**Grupo responsável:** Grupo 3 — Templates de formulários.

---

### HU08 — Visualizar templates criados

**Como** Administrador  
**Quero** visualizar os templates criados  
**A fim de** poder editar e/ou deletar um template que eu criei.

**Grupo responsável:** Grupo 3 — Templates de formulários.

---

### HU09 — Editar ou deletar template sem afetar formulários já criados

**Como** Administrador  
**Quero** editar e/ou deletar um template que eu criei sem afetar os formulários já criados  
**A fim de** organizar os templates existentes.

**Grupo responsável:** Grupo 3 — Templates de formulários.

---

### HU10 — Criar formulário baseado em template

**Como** Administrador  
**Quero** criar um formulário baseado em um template para as turmas que eu escolher  
**A fim de** avaliar o desempenho das turmas no semestre atual.

**Grupo responsável:** Grupo 4 — Formulários.

---

### HU11 — Escolher público-alvo do formulário

**Como** Administrador  
**Quero** escolher criar um formulário para os docentes ou os discentes de uma turma  
**A fim de** avaliar o desempenho de uma matéria.

**Grupo responsável:** Grupo 4 — Formulários.

---

### HU12 — Visualizar formulários criados

**Como** Administrador  
**Quero** visualizar os formulários criados  
**A fim de** poder gerar um relatório a partir das respostas.

**Grupo responsável:** Grupo 4 — Formulários.

---

### HU13 — Visualizar formulários não respondidos

**Como** Participante de uma turma  
**Quero** visualizar os formulários não respondidos das turmas em que estou matriculado  
**A fim de** poder escolher qual irei responder.

**Grupo responsável:** Grupo 5 — Avaliações, relatórios e controle departamental.

---

### HU14 — Responder questionário da turma

**Como** Participante de uma turma  
**Quero** responder o questionário sobre a turma em que estou matriculado  
**A fim de** submeter minha avaliação da turma.

**Grupo responsável:** Grupo 5 — Avaliações, relatórios e controle departamental.

---

### HU15 — Baixar resultados em CSV

**Como** Administrador  
**Quero** baixar um arquivo CSV contendo os resultados de um formulário  
**A fim de** avaliar o desempenho das turmas.

**Grupo responsável:** Grupo 5 — Avaliações, relatórios e controle departamental.

---

### HU16 — Gerenciar turmas do próprio departamento

**Como** Administrador  
**Quero** gerenciar somente as turmas do departamento ao qual pertenço  
**A fim de** avaliar o desempenho das turmas no semestre atual.

**Grupo responsável:** Grupo 5 — Avaliações, relatórios e controle departamental.

---

## 4. Observações

As histórias de usuário desta página servem como base para os cenários BDD especificados em Cucumber e para a implementação das funcionalidades nas próximas sprints.


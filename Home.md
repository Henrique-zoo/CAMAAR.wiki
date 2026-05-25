# CAMAAR — Wiki do Projeto

## Visão geral

O CAMAAR é um sistema de apoio à avaliação de turmas. Ele permite que administradores importem dados acadêmicos, criem templates e formulários de avaliação, disponibilizem esses formulários para docentes ou discentes e exportem os resultados em CSV.

Participantes de turmas podem acessar o sistema, visualizar avaliações pendentes e responder aos formulários associados às turmas em que participam. O sistema também restringe o gerenciamento administrativo ao departamento de cada administrador.

## Grupo 9 - Integrantes

| Nome | Matrícula |
|---|---|
| Henrique Morcelles Salum | 232003008 |
| Rafael Sapienza Pinheiro | 232006215 |
| Pedro Freitas França | 232006028 |
| Márcio Vieira dos Santos | 232029274 |
| Henrique Marques Romeiro França | 242039130 |

## Escopo

O escopo do projeto compreende as funcionalidades necessárias para gerenciar o processo de avaliação de turmas no CAMAAR, desde a preparação dos dados acadêmicos até a coleta e exportação das respostas.

### Dentro do escopo

- Importação de dados de turmas, matérias e participantes a partir dos arquivos JSON do SIGAA presentes no repositório;
- Atualização da base de dados já existente com dados atuais do SIGAA;
- Cadastro inicial de usuários importados, com solicitação de definição de senha;
- Login de usuários por e-mail ou matrícula e senha;
- Definição e redefinição de senha por meio de fluxo iniciado por e-mail;
- Criação, visualização, edição e remoção de templates de formulários;
- Criação de formulários a partir de templates;
- Associação de formulários a turmas específicas;
- Definição do público-alvo do formulário, isto é, docentes ou discentes;
- Visualização de formulários pendentes pelos participantes das turmas;
- Submissão de respostas aos formulários de avaliação;
- Visualização de formulários criados por administradores;
- Exportação dos resultados de formulários em formato CSV;
- Restrição do gerenciamento administrativo às turmas do departamento do administrador.

## Funcionalidades principais

- **Importação de dados do SIGAA:** importar turmas, matérias e participantes a partir dos arquivos JSON disponíveis no repositório.

- **Atualização da base de dados:** atualizar registros já existentes com dados mais recentes do SIGAA, evitando inconsistências e duplicações.

- **Cadastro e ativação de usuários:** criar usuários a partir dos dados importados e permitir que definam senha para ativar o acesso ao sistema.

- **Autenticação:** permitir que usuários acessem o sistema usando e-mail ou matrícula e senha.

- **Recuperação de senha:** permitir que usuários redefinam a senha a partir de um e-mail de recuperação.

- **Gerenciamento de templates:** permitir que administradores criem, visualizem, editem e removam templates de formulários.

- **Criação de formulários:** permitir que administradores criem formulários de avaliação a partir de templates, associando-os a turmas específicas.

- **Definição do público-alvo:** permitir que o administrador escolha se um formulário será destinado a docentes ou discentes de uma turma.

- **Visualização de formulários pendentes:** permitir que participantes visualizem os formulários ainda não respondidos das turmas em que participam.

- **Resposta de avaliações:** permitir que participantes respondam questionários associados às suas turmas.

- **Visualização de formulários criados:** permitir que administradores consultem os formulários criados para posterior análise dos resultados.

- **Exportação de resultados:** permitir que administradores baixem os resultados de um formulário em formato CSV.

- **Controle por departamento:** restringir o gerenciamento de turmas ao departamento ao qual o administrador pertence.

## Organização da Wiki

- [Sprint 1](./Sprint-1)
- [Sprint 2](./Sprint-2)
- [Sprint 3](./Sprint-3)
- [Histórias de Usuário](./Historias-de-Usuario)
- [Cenários BDD](./Cenarios-BDD)
- [Regras de Negócio](./Regras-de-Negocio)
- [Modelo de Classes](./Modelo-de-Classes)
- [Política de Branching](./Politica-de-Branching)

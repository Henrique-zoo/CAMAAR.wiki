# Cenários BDD

## 1. Objetivo

Esta página documenta a organização dos cenários BDD do projeto CAMAAR. Os cenários foram escritos com Cucumber e representam os testes de aceitação das funcionalidades planejadas.

Cada funcionalidade deve possuir pelo menos um cenário de caminho feliz e um cenário de caminho triste, validando tanto o comportamento esperado quanto situações de erro, dados inválidos ou violação de regra de negócio.

---

## 2. Organização do diretório `features/`

Os arquivos `.feature` foram organizados por domínio funcional, em vez de ficarem todos diretamente na raiz do diretório `features/`.

Estrutura adotada:

```text
features/
├── auth/
│   ├── login_usuario.feature
│   ├── definicao_senha.feature
│   └── redefinicao_senha.feature
│
├── sigaa/
│   ├── importacao_dados.feature
│   ├── atualizacao_base.feature
│   └── solicitacao_definicao_senha.feature
│
├── templates/
│   ├── criar_template.feature
│   ├── visualizar_templates.feature
│   └── editar_deletar_template.feature
│
├── formularios/
│   ├── criar_formulario.feature
│   ├── escolher_publico_alvo.feature
│   └── visualizar_formularios.feature
│
├── avaliacoes/
│   ├── visualizar_formularios_pendentes.feature
│   └── responder_avaliacao.feature
│
├── relatorios/
│   ├── exportar_resultados_csv.feature
│   └── controle_departamental.feature
│
├── step_definitions/
│   ├── auth_steps.rb
│   ├── sigaa_steps.rb
│   ├── templates_steps.rb
│   ├── formularios_steps.rb
│   ├── avaliacoes_steps.rb
│   └── relatorios_steps.rb
│
└── support/
    └── env.rb
```

Essa separação facilita a manutenção dos cenários, a divisão de responsabilidades entre os membros do grupo e a execução seletiva dos testes por domínio.

---

## 3. Execução dos cenários

Para executar todos os cenários:

```bash
bundle exec cucumber
```

Para executar apenas os cenários de um domínio:

```bash
bundle exec cucumber features/auth
bundle exec cucumber features/templates
bundle exec cucumber features/formularios
```

Para executar uma feature específica:

```bash
bundle exec cucumber features/templates/criar_template.feature
```

---

## 4. Critérios adotados

Os cenários foram escritos seguindo os princípios de BDD:

- usar linguagem próxima da regra de negócio;
- descrever comportamento observável pelo usuário;
- evitar detalhes internos de implementação;
- incluir pelo menos um caminho feliz;
- incluir pelo menos um caminho triste;
- relacionar cada cenário às histórias de usuário correspondentes.

---

## 5. Resumo das features

| Domínio | Arquivos `.feature` | Histórias relacionadas |
|---|---|---|
| SIGAA | `features/sigaa/importacao_dados.feature`, `features/sigaa/atualizacao_base.feature`, `features/sigaa/solicitacao_definicao_senha.feature` | Importar dados, atualizar base, solicitar definição de senha para usuários importados |
| Autenticação e senhas | `features/auth/login_usuario.feature`, `features/auth/definicao_senha.feature`, `features/auth/redefinicao_senha.feature` | Login, definição de senha, redefinição de senha |
| Templates | `features/templates/criar_template.feature`, `features/templates/visualizar_templates.feature`, `features/templates/editar_deletar_template.feature` | Criar, visualizar, editar e deletar templates |
| Formulários | `features/formularios/criar_formulario.feature`, `features/formularios/escolher_publico_alvo.feature`, `features/formularios/visualizar_formularios.feature` | Criar formulário, escolher público-alvo, visualizar formulários criados |
| Avaliações | `features/avaliacoes/visualizar_formularios_pendentes.feature`, `features/avaliacoes/responder_avaliacao.feature` | Visualizar formulários não respondidos, responder questionário |
| Relatórios | `features/relatorios/exportar_resultados_csv.feature`, `features/relatorios/controle_departamental.feature` | Baixar resultados em CSV e validar permissões administrativas |

---

## 6. Features especificadas

### 6.1 Importação, atualização e solicitação de definição de senha

**Diretório:** `features/sigaa/`  
**Responsável:** Pedro Freitas França

**Arquivos:**

- `features/sigaa/importacao_dados.feature`
- `features/sigaa/atualizacao_base.feature`
- `features/sigaa/solicitacao_definicao_senha.feature`

**Histórias relacionadas:**

- Administrador importa dados de turmas, matérias e participantes do SIGAA;
- Administrador atualiza a base de dados com dados atuais do SIGAA;
- Administrador solicita definição de senha para novos usuários importados.

**Caminhos felizes:**

- Administrador importa dados válidos do SIGAA;
- Sistema cria turmas, matérias e participantes inexistentes;
- Sistema não duplica registros já existentes;
- Usuários novos ficam pendentes de definição de senha;
- Administrador atualiza dados já existentes com informações atuais.

**Caminhos tristes:**

- Arquivo JSON inválido;
- Dados obrigatórios ausentes;
- Tentativa de importação por usuário não administrador;
- Tentativa de atualização com dados inconsistentes.

---

### 6.2 Autenticação e senhas

**Diretório:** `features/auth/`  
**Responsável:** Rafael Sapienza

**Arquivos:**

- `features/auth/login_usuario.feature`
- `features/auth/definicao_senha.feature`
- `features/auth/redefinicao_senha.feature`

**Histórias relacionadas:**

- Usuário acessa o sistema com e-mail ou matrícula e senha;
- Usuário define senha a partir do e-mail de solicitação de cadastro;
- Usuário redefine senha a partir do e-mail de recuperação.

**Caminhos felizes:**

- Usuário ativo faz login com credenciais válidas;
- Usuário pendente define senha com token válido;
- Usuário redefine senha com solicitação válida.

**Caminhos tristes:**

- Login com senha incorreta;
- Login de usuário pendente;
- Token expirado ou inválido;
- Senha e confirmação divergentes.

---

### 6.3 Gerenciamento de templates

**Diretório:** `features/templates/`  
**Responsável:** Henrique Morcelles

**Arquivos:**

- `features/templates/criar_template.feature`
- `features/templates/visualizar_templates.feature`
- `features/templates/editar_deletar_template.feature`

**Histórias relacionadas:**

- Administrador cria template de formulário;
- Administrador visualiza templates criados;
- Administrador edita ou deleta template sem afetar formulários já criados.

**Caminhos felizes:**

- Administrador cria template com questões válidas;
- Administrador visualiza templates criados;
- Administrador edita ou remove template sem alterar formulários existentes.

**Caminhos tristes:**

- Usuário não administrador tenta criar template;
- Template sem título;
- Questão sem enunciado;
- Tentativa de editar template inexistente.

---

### 6.4 Gerenciamento de formulários

**Diretório:** `features/formularios/`  
**Responsável:** Henrique Marques

**Arquivos:**

- `features/formularios/criar_formulario.feature`
- `features/formularios/escolher_publico_alvo.feature`
- `features/formularios/visualizar_formularios.feature`

**Histórias relacionadas:**

- Administrador cria formulário baseado em template;
- Administrador escolhe turmas;
- Administrador escolhe se o formulário será para docentes ou discentes;
- Administrador visualiza formulários criados.

**Caminhos felizes:**

- Administrador cria formulário a partir de template válido;
- Sistema associa formulário à turma escolhida;
- Sistema define público-alvo como docentes ou discentes;
- Formulário aparece na lista de formulários criados.

**Caminhos tristes:**

- Criar formulário sem template;
- Criar formulário sem turma;
- Criar formulário sem público-alvo;
- Usuário não administrador tenta criar formulário.

---

### 6.5 Avaliações e respostas

**Diretório:** `features/avaliacoes/`  
**Responsável:** Márcio Vieira

**Arquivos:**

- `features/avaliacoes/visualizar_formularios_pendentes.feature`
- `features/avaliacoes/responder_avaliacao.feature`

**Histórias relacionadas:**

- Participante visualiza formulários não respondidos;
- Participante responde questionário da turma.

**Caminhos felizes:**

- Participante visualiza formulário pendente de turma em que participa;
- Participante responde todas as questões obrigatórias;
- Sistema registra a avaliação;
- Formulário deixa de aparecer como pendente.

**Caminhos tristes:**

- Participante tenta responder formulário de turma em que não participa;
- Participante tenta responder formulário já respondido;
- Participante envia resposta incompleta;
- Participante discente tenta responder formulário destinado a docentes, ou vice-versa.

---

### 6.6 Relatórios e controle departamental

**Diretório:** `features/relatorios/`  
**Responsável:** Márcio Vieira

**Arquivos:**

- `features/relatorios/exportar_resultados_csv.feature`
- `features/relatorios/controle_departamental.feature`

**Histórias relacionadas:**

- Administrador baixa CSV com resultados de formulário;
- Administrador gerencia somente turmas do próprio departamento.

**Caminhos felizes:**

- Administrador visualiza formulários de seu departamento;
- Administrador baixa arquivo CSV com respostas de um formulário;
- CSV contém dados esperados das avaliações.

**Caminhos tristes:**

- Administrador tenta acessar turma de outro departamento;
- Administrador tenta baixar um arquivo CSV com respostas de um formulário de uma turma de outro departamento;
- Usuário não administrador tenta baixar CSV.

---

## 7. Relação entre histórias e arquivos `.feature`

| História | Arquivo `.feature` |
|---|---|
| Importar dados do SIGAA | `features/sigaa/importacao_dados.feature` |
| Atualizar base de dados | `features/sigaa/atualizacao_base.feature` |
| Solicitar definição de senha | `features/sigaa/solicitacao_definicao_senha.feature` |
| Login | `features/auth/login_usuario.feature` |
| Definir senha | `features/auth/definicao_senha.feature` |
| Redefinir senha | `features/auth/redefinicao_senha.feature` |
| Criar template | `features/templates/criar_template.feature` |
| Visualizar templates | `features/templates/visualizar_templates.feature` |
| Editar/deletar template | `features/templates/editar_deletar_template.feature` |
| Criar formulário | `features/formularios/criar_formulario.feature` |
| Escolher público-alvo | `features/formularios/escolher_publico_alvo.feature` |
| Visualizar formulários criados | `features/formularios/visualizar_formularios.feature` |
| Visualizar formulários não respondidos | `features/avaliacoes/visualizar_formularios_pendentes.feature` |
| Responder questionário | `features/avaliacoes/responder_avaliacao.feature` |
| Baixar CSV | `features/relatorios/exportar_resultados_csv.feature` |
| Gerenciar turmas do departamento | `features/relatorios/controle_departamental.feature` |

---

## 8. Observações

A separação dos arquivos `.feature` por diretório não altera o funcionamento do Cucumber. O comando `bundle exec cucumber` continua executando todos os cenários encontrados dentro de `features/`.

Essa organização foi adotada apenas para melhorar a legibilidade do projeto, facilitar a divisão de responsabilidades e permitir a execução seletiva dos cenários por domínio funcional.

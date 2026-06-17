# 📖 Documentação do Sistema e Guia de Configuração

Esta documentação é destinada a orientar os avaliadores no processo de configuração e validação do sistema. O documento reúne o guia prático para parametrização de credenciais em ambiente de testes, além de detalhar o funcionamento dos fluxos e a arquitetura de povoamento de dados adotada.

---

## 🛠️ 1. Povoamento Inicial e Arquitetura do Banco (Seeding)

Como o escopo original do projeto não previa uma História de Usuário (US) para a criação e cadastro de administradores, a equipe adotou uma abordagem pragmática de engenharia de software para garantir a segurança e a viabilidade do sistema.

* **O Arquivo `seeds.rb`:** A única forma de gerar usuários administradores no sistema é através do script de inicialização (`rails db:seed`). 
* **Fonte de Dados (`db/dados_iniciais.json`):** Este arquivo é lido pelo seed e povoa o banco de dados com:
  * Usuários administradores iniciais (que podem ser docentes ou discentes).
  * Configurações de departamentos, matrículas e turmas.
* **Imutabilidade de Departamentos:** Por regra de design, os departamentos inseridos via seed são considerados **imutáveis**. Uma vez adicionados, eles não podem ser editados ou removidos diretamente pela interface do sistema.

---

## 🔐 2. Autenticação e Interface do Usuário

### Fluxo de Login
* O login exige que o usuário insira sua **matrícula ou e-mail** junto com a **senha**.
* Uma vez autenticado, o sistema adapta a interface dinamicamente com base no nível de permissão do usuário.

### Níveis de Acesso e Interface
* **Visão Administrativa:** Se o usuário logado for um administrador, a barra lateral de navegação exibirá a aba exclusiva de **Gerenciamento**. Se não for admin, essa aba fica completamente oculta.
* **Menu de Perfil Comum:** Independentemente do nível de acesso, todos os usuários visualizam um **botão roxo circular** no canto superior direito da tela, contendo a inicial do seu nome. Ao clicar nele, um menu suspenso exibe:
  * Matrícula do usuário.
  * E-mail cadastrado.
  * Opção de **Sair do sistema (Log out)**.

---

## 🔄 3. Sincronização e Importação de Dados do SIGAA

Dentro da aba de Gerenciamento, o administrador tem controle sobre a atualização da base de dados geral da aplicação.

### Como Funciona a Importação
Ao clicar em **"Importar Dados do Sigaa"**, o sistema invoca a função `importar_dados` na controladora, realizando uma operação completa de sincronização baseada no arquivo `db/usuarios_sigaa.json`:

1. **Atualização:** Atualiza registros antigos caso algum de seus atributos tenha mudado.
2. **Criação:** Insere novos registros que não existiam na importação anterior.
3. **Remoção:** Deleta do sistema os registros que foram removidos do arquivo JSON.

> 💡 **Observação:** Como a função sempre lê o mesmo arquivo local (`db/usuarios_sigaa.json`), simulam-se alterações, edições ou exclusões do SIGAA simplesmente editando este arquivo JSON e clicando novamente no botão de importação.

### Tolerância a Falhas e Resiliência
A função de importação foi desenhada para ser altamente flexível e tolerante a falhas parciais:
* **Atualização Máxima:** Se o arquivo JSON contiver erros pontuais (ex: um docente associado a um departamento inexistente), o sistema **não abortará** a operação. Ele salvará e atualizará todos os dados válidos que conseguir.
* **Feedback Visual:** Caso ocorram erros, o sistema exibirá um alerta detalhado na tela indicando exatamente onde e qual foi o problema (ex: *"Aluno matriculado em turma inexistente"*). Se tudo correr bem, uma mensagem de sucesso será exibida.

---

## 📧 4. Fluxo de Cadastro de Alunos, Convites e Redefinição

No início, o sistema possui apenas os administradores do seed. Para trazer os alunos do SIGAA para o ecossistema ativo, o seguinte fluxo é executado:

### Convites por E-mail (Ação do Admin)
1. O administrador acessa a aba de gerenciamento e clica em **"Enviar Solicitação de Cadastro"**.
2. O sistema dispara e-mails automáticos contendo links com tokens de segurança.
3. **Regra de Negócio (Escopo):** Um administrador só administra turmas vinculadas ao seu próprio departamento. Portanto, o sistema dispara e-mails **apenas** para os alunos das turmas pertencentes ao departamento daquele administrador.
4. O corpo do e-mail é personalizado: *"O administrador [Nome do Admin] está te convidando para realizar cadastro"*.

### Ciclo de Vida do Token de Cadastro
* **Validade:** Cada token gerado expira estritamente após **10 minutos**.
* **Expiração:** Se o usuário clicar em um link expirado, ele é redirecionado para a tela de login. No entanto, ele não fica travado: ele pode clicar no campo de cadastro da própria tela inicial para prosseguir de forma manual.
* **Sucesso:** Se o token foi válido, o link leva o usuário diretamente para a tela de definição de senha. Após digitar e confirmar a senha com sucesso, seu status muda de **Pendente** para **Ativo**.
* **Segurança:** Assim que o cadastro é concluído, o token utilizado é **imediatamente invalidado**, impedindo reutilizações maliciosas.

### Cadastro Manual e Redefinição de Senha
* **Cadastro Manual via Login:** Na tela de login, o usuário pode tentar se cadastrar informando Matrícula e E-mail. Se os dados coincidirem exatamente com o registro importado do SIGAA, o sistema envia um e-mail com um token de validação para permitir o acesso.
* **Redefinição de Senha:** Caso o usuário esqueça a senha, a opção "Redefinição de senha" solicita o e-mail do usuário e envia um link tokenizado. Assim que a senha é alterada, o token expira automaticamente.

---

## 📨 5. Integração de E-mails com Brevo e Testes (Aviso aos Corretores)

O sistema possui disparos de e-mail reais integrados à API da **Brevo**. 

* **Para Testar o Envio Real:** É fortemente recomendado que os avaliadores alterem alguns registros no arquivo `db/usuarios_sigaa.json`, inserindo **e-mails reais** de sua propriedade para verificar o recebimento dos convites e dos tokens de redefinição.
* **Ambiente de Testes Automatizados:** Nos testes executados via **RSpec**, a rotina de envio de e-mails foi completamente **mockada**. Isso garante que a suíte de testes seja executada rapidamente e sem consumir a franquia de disparos da API real.

---

## 🔐 6. Guia de Configuração para os Avaliadores: Rails Credentials com Editor NANO

Para que o sistema consiga disparar e-mails utilizando a API do Brevo durante a sua avaliação, é necessário configurar as credenciais criptografadas do Rails.

Se ao tentar editar as credenciais aparecer o seguinte erro:
```text
Editing config/credentials.yml.enc...
Couldn't decrypt config/credentials.yml.enc. Perhaps you passed the wrong key?
```
Significa que os arquivos `config/credentials.yml.enc` e `config/master.key` perderam a sincronia. Corrija isso apagando-os antes de começar o passo a passo abaixo:
```bash
rm config/master.key config/credentials.yml.enc
```

### 🧭 Sobrevivência no Editor NANO (Comandos Básicos)
Como ambientes WSL ou terminais remotos podem ter problemas com editores gráficos, utilizaremos o `nano` diretamente no terminal:
* **Setas do teclado:** Movem o cursor.
* **Ctrl + O + Enter:** Salva as alterações feitas no arquivo.
* **Ctrl + X:** Sai do editor (se houver alterações não salvas, aperte `Y` para sim ou `N` para não, seguido de `Enter`).

### 🛠️ Passo a Passo: Gerenciando as Credenciais

#### 1. Abrindo o arquivo para edição
Force o Rails a abrir o cofre usando o editor Nano com o comando:
```bash
EDITOR="nano" rails credentials:edit
```

#### 2. Estrutura interna do arquivo (Formato YAML)
O arquivo utiliza a sintaxe YAML (sensível a espaços). **Não usem a tecla Tab**, usem sempre **2 espaços** para definir a hierarquia. Apaguem os exemplos padrões e insiram a sua chave gerada na Brevo seguindo a estrutura abaixo:

```yaml
brevo:
  api_key: "INSIRA_AQUI_SEU_TOKEN_DA_BREVO"
```
*Para salvar e sair:* Pressionem `Ctrl + O`, depois `Enter`, e finalizem com `Ctrl + X`. O Rails criptografará o arquivo automaticamente.

### 💻 Como o código consome essa chave
Dentro de Controllers ou Mailers da aplicação, o acesso ao token seguro é feito de forma resiliente pelo método `.dig`:

```ruby
chave_brevo = Rails.application.credentials.dig(:brevo, :api_key)
```
> 💡 *Nota:* O método `.dig` é seguro. Caso a chave não exista ou esteja digitada incorretamente, ele retornará `nil` em vez de quebrar a aplicação com uma exceção.

### 🚨 Checklist de Segurança Crucial (Evite Vazamentos)
Antes de realizar qualquer commit ou envio, certifiquem-se de manter a chave mestra em segurança:
1. Verifique se o seu arquivo `.gitignore` contém a linha:
   ```text
   /config/master.key
   ```
2. Executem `git status` no seu terminal. O arquivo `config/credentials.yml.enc` **deve** aparecer pronto para ser commitado, mas o `config/master.key` **nunca** deve ser listado.

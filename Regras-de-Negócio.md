# Regras de Negócio

## 1. Objetivo

Esta página documenta as principais regras de negócio identificadas a partir das histórias de usuário do sistema CAMAAR.

As regras de negócio definem restrições, condições e comportamentos obrigatórios do sistema, independentemente da implementação técnica adotada.

---

## 2. Regras gerais de usuários e autenticação

| Código | Regra de negócio | Histórias relacionadas |
|---|---|---|
| RN01 | Usuários importados do SIGAA devem ser criados inicialmente sem senha definida. | HU03, HU05 |
| RN02 | O cadastro do usuário só é efetivado após a definição de senha. | HU03, HU05 |
| RN03 | Usuários ativos devem possuir senha cadastrada. | HU04, HU05 |
| RN04 | O usuário pode acessar o sistema usando e-mail ou matrícula. | HU04 |
| RN05 | Usuários pendentes não devem acessar o sistema antes da definição de senha. | HU04, HU05 |
| RN06 | Usuários administradores devem visualizar opções de gerenciamento no menu lateral. | HU04 |
| RN07 | O usuário deve conseguir redefinir a senha por meio de solicitação de recuperação. | HU06 |

---

## 3. Regras de importação e atualização do SIGAA

| Código | Regra de negócio | Histórias relacionadas |
|---|---|---|
| RN08 | Dados de turmas, matérias e participantes devem ser importados a partir dos arquivos JSON presentes no repositório. | HU01 |
| RN09 | A importação não deve duplicar dados que já existam na base. | HU01 |
| RN10 | Dados inexistentes devem ser criados durante a importação. | HU01 |
| RN11 | Dados existentes devem ser atualizados quando houver informações atuais do SIGAA. | HU02 |
| RN12 | Participantes importados devem ser associados às respectivas turmas. | HU01, HU03 |
| RN13 | Usuários novos importados devem receber solicitação para definição de senha. | HU03 |

---

## 4. Regras de perfis e permissões

| Código | Regra de negócio | Histórias relacionadas |
|---|---|---|
| RN14 | Administrador deve ser representado como perfil ou permissão de um usuário, não como entidade independente duplicando dados de login. | HU04, HU07, HU10, HU15, HU16 |
| RN15 | Apenas administradores podem criar templates de formulários. | HU07 |
| RN16 | Apenas administradores podem criar formulários a partir de templates. | HU10 |
| RN17 | Apenas administradores podem visualizar formulários criados para fins de relatório. | HU12, HU15 |
| RN18 | Administradores só podem gerenciar turmas pertencentes ao próprio departamento. | HU16 |

---

## 5. Regras de templates

| Código | Regra de negócio | Histórias relacionadas |
|---|---|---|
| RN19 | Um template deve conter questões que servirão de base para formulários de avaliação. | HU07 |
| RN20 | Um administrador deve poder visualizar os templates criados. | HU08 |
| RN21 | Um administrador deve poder editar ou deletar templates criados por ele. | HU08, HU09 |
| RN22 | Editar ou deletar um template não deve afetar formulários já criados a partir dele. | HU09 |
| RN23 | Questões de template devem possuir enunciado e tipo. | HU07 |
| RN24 | Questões de opção devem possuir alternativas cadastradas. | HU07 |

---

## 6. Regras de formulários

| Código | Regra de negócio | Histórias relacionadas |
|---|---|---|
| RN25 | Um formulário deve ser criado a partir de um template. | HU10 |
| RN26 | Um formulário deve estar associado a uma turma ou conjunto de turmas escolhido pelo administrador. | HU10 |
| RN27 | Um formulário deve possuir público-alvo: docentes ou discentes. | HU11 |
| RN28 | Ao criar um formulário a partir de um template, as questões do template devem ser copiadas para o formulário. | HU09, HU10 |
| RN29 | Alterações posteriores no template não devem alterar as questões dos formulários já criados. | HU09, HU10 |
| RN30 | Administradores devem poder visualizar os formulários criados. | HU12 |

---

## 7. Regras de participação em turma

| Código | Regra de negócio | Histórias relacionadas |
|---|---|---|
| RN31 | Um participante deve estar associado a uma turma por meio de uma participação. | HU01, HU13, HU14 |
| RN32 | A participação em turma deve indicar se o participante é docente ou discente. | HU11, HU13, HU14 |
| RN33 | Participantes só devem visualizar formulários vinculados às turmas em que participam. | HU13 |
| RN34 | Participantes só devem visualizar formulários compatíveis com o seu tipo de participação na turma. | HU11, HU13 |

---

## 8. Regras de avaliações e respostas

| Código | Regra de negócio | Histórias relacionadas |
|---|---|---|
| RN35 | Um participante deve poder responder um formulário disponível para sua turma. | HU14 |
| RN36 | Cada participante deve responder um formulário apenas uma vez por turma. | HU13, HU14 |
| RN37 | Formulários já respondidos não devem aparecer como pendentes para o participante. | HU13, HU14 |
| RN38 | Uma avaliação deve estar associada ao formulário respondido e à participação do usuário na turma. | HU14 |
| RN39 | Uma avaliação deve possuir respostas para as questões do formulário. | HU14 |
| RN40 | Questões textuais devem armazenar resposta textual. | HU14 |
| RN41 | Questões de opção devem armazenar as opções escolhidas. | HU14 |
| RN42 | Respostas obrigatórias não devem ser omitidas. | HU14 |

---

## 9. Regras de relatórios e CSV

| Código | Regra de negócio | Histórias relacionadas |
|---|---|---|
| RN43 | Administradores devem poder exportar resultados de formulário em formato CSV. | HU15 |
| RN44 | O CSV deve conter as respostas registradas para o formulário selecionado. | HU15 |
| RN45 | Administradores não devem exportar resultados de formulários de turmas fora do seu departamento. | HU15, HU16 |
| RN46 | Usuários não administradores não devem baixar relatórios CSV. | HU15 |

---

## 10. Observações

As regras de negócio desta página orientam a escrita dos cenários BDD e a implementação das funcionalidades. Sempre que uma regra for alterada, os cenários de aceitação relacionados devem ser revisados.


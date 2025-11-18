# Wiki Sprint 1 - CAMAAR

## Integrantes

- Lucas Rocha dos Santos - 211055325
- Gabriela de Oliveira Henriques - 211055254
- Marcos Alexandre da Silva Neres - 211055334
- Vanterson Venancio Rodrigues - 170051579

## Nome do Projeto

**CAMAAR** - Sistema para Avaliação de Atividades Acadêmicas Remotas do CIC

## Escopo do Projeto

O sistema tem como objetivo melhorar a experiência de responder formulários a respeito do semestre, sendo possível avaliar as turmas. Os formulários são criados por um usuário admin (geralmente o coordenador do curso) e podem ser respondidos por Alunos e Professores. O sistema garante anonimização das respostas e possui integração com os sistemas do SIGAA.

---

## Papéis do Scrum

**Scrum Master:** Lucas Rocha dos Santos
**Product Owner:** Gabriela de Oliveira Henriques

---

## Funcionalidades e Regras de Negócio

As funcionalidades do sistema estão em grande parte definidas no [repositorio original](https://github.com/EngSwCIC/CAMAAR/issues) na aba de issues.

### Divisão de Responsabilidades

O grupo dividiu as 16 Issues para os 4 integrantes igualmente, com cada membro responsável por **escrever os BDDs** de 4 funcionalidades.

| Membro | Issues |
|--------|--------|
| **Marcos Alexandre** | 98-101 |
| **Lucas Rocha** | 102-105 |
| **Vanterson Venancio** | 106-109 |
| **Gabriela Henriques** | 110-113 |

**Objetivo da Sprint 1:** Criar os BDDs especificando os cenários positivos (Happy Paths) e cenários negativos (Sad Paths) de uso do sistema.

### Resumo das Funcionalidades

Foram desenvolvidos **16 arquivos BDD** na pasta `features/` cobrindo as seguintes áreas:

| Categoria | Funcionalidades | Arquivos BDD |
|-----------|-----------------|--------------|
| **Autenticação e Usuários** | Login, Registro, Config. Senha, Reset Senha | 4 features |
| **Templates (Admin)** | Criar, Visualizar, Editar/Deletar Templates | 3 features |
| **Formulários (Admin)** | Criar, Visualizar, Forms Específicos | 3 features |
| **Resposta de Forms (Usuários)** | Submeter Form, Ver Forms Pendentes | 2 features |
| **Integração SIGAA** | Importar Dados, Atualizar BD | 2 features |
| **Relatórios e Turmas** | Gerar Relatórios CSV, Gerenciar Turmas | 2 features |

**Total:** 16 funcionalidades implementadas em BDD com cenários happy path e sad path.

---

### Detalhamento das Funcionalidades Implementadas em BDD

#### 1. Autenticação e Gerenciamento de Usuários

##### 1.1 Login de Usuário (`user_login.feature`)

**Descrição:** Sistema de autenticação para acesso ao sistema.

**Regras de Negócio:**

- Usuário deve fornecer email e senha válidos
- Sistema valida se o email existe no banco de dados
- Sistema valida se a senha está correta
- Usuários admin visualizam aba "gerenciamento" após login bem-sucedido
- Mensagens de erro específicas para email inexistente ou senha incorreta

**Cenários Cobertos:** Login bem-sucedido, email inexistente, senha incorreta, admin com acesso especial

---

##### 1.2 Registro de Usuário (`register_user.feature`)

**Regras de Negócio:**

- Apenas admin pode importar dados de novos usuários
- Email de registro é enviado automaticamente após importação bem-sucedida
- Sistema valida se o email do usuário é válido
- Em caso de falha na importação, nenhum email é enviado
- Usuário com email inválido não recebe email de registro

**Cenários Cobertos:** Envio de email após importação, falha na importação, email inválido

---

##### 1.3 Configuração de Senha (`user_password_setup.feature`)

**Descrição:** Usuário define senha no primeiro acesso através de link recebido por email.

**Regras de Negócio:**

- Usuário acessa link recebido no email de registro
- Senha e confirmação devem ser idênticas
- Sistema valida se senhas coincidem
- Usuário que já possui senha não pode redefinir através do link de registro
- Após configuração bem-sucedida, usuário pode fazer login

**Cenários Cobertos:** Configuração bem-sucedida, senhas não coincidem, senha já cadastrada

---

##### 1.4 Reset de Senha via Email (`reset_password_via_email.feature`)

**Descrição:** Usuário pode redefinir senha através de link enviado por email.

**Regras de Negócio:**

- Usuário solicita reset de senha
- Link de reset é enviado para email cadastrado
- Link possui validade/expiração
- Usuário deve preencher nova senha e confirmação
- Sistema valida se nova senha e confirmação coincidem
- Link expirado ou inválido exibe mensagem de erro
- Opção de solicitar novo link caso o anterior expire

**Cenários Cobertos:** Reset bem-sucedido, link expirado/inválido

---

#### 2. Gerenciamento de Templates (Admin)

##### 2.1 Criação de Template (`create_template.feature`)

**Descrição:** Admin cria templates de formulários com perguntas customizáveis.

**Regras de Negócio:**

- Apenas admin pode criar templates
- Template deve ter um nome válido
- Template deve conter pelo menos uma pergunta
- Sistema valida presença de nome e perguntas
- Template criado aparece na lista de templates

**Cenários Cobertos:** Criação bem-sucedida, template sem perguntas, template sem nome

---

##### 2.2 Visualização de Templates (`visualize_templates.feature`)

**Descrição:** Admin visualiza lista de templates criados.

**Regras de Negócio:**

- Admin acessa página "gerenciamento/templates"
- Sistema exibe lista de todos os templates criados
- Botão "Editar templates" fica desabilitado quando não há templates
- Templates são listados de forma organizada

**Cenários Cobertos:** Visualização com templates existentes, sem templates disponíveis

---

##### 2.3 Edição e Exclusão de Templates (`edit_delete_templates.feature`)

**Descrição:** Admin pode editar ou deletar templates existentes.

**Regras de Negócio:**

- Admin pode editar templates através de modal
- Admin pode deletar templates
- Botão de edição/exclusão desabilitado quando não há templates
- Após deleção, lista de templates é atualizada
- Sistema exibe modal de edição para templates existentes

**Cenários Cobertos:** Edição bem-sucedida, edição sem templates, deleção bem-sucedida, deleção sem templates

---

#### 3. Gerenciamento de Formulários (Admin)

##### 3.1 Criação de Formulário (`create_form.feature`)

**Descrição:** Admin cria formulários a partir de templates e atribui a turmas.

**Regras de Negócio:**

- Admin deve selecionar um template existente
- Admin deve selecionar pelo menos uma turma
- Sistema valida seleção de template e turma
- Formulário criado aparece na página "gerenciamento/resultados"
- Formulário é atribuído às turmas selecionadas

**Cenários Cobertos:** Criação bem-sucedida, sem selecionar template, sem selecionar turma

---

##### 3.2 Formulários Específicos para Docentes/Discentes (`students_teachers_forms.feature`)

**Descrição:** Admin cria formulários direcionados especificamente para professores ou alunos.

**Regras de Negócio:**

- Admin deve selecionar público-alvo: "docentes" ou "dicentes"
- Admin deve selecionar template e turmas
- Formulário é disponibilizado apenas para o público-alvo correto
- Sistema valida se turma possui membros do público-alvo selecionado
- Não permite criar formulário para turma sem professores (se público = docentes)
- Não permite criar formulário para turma sem alunos (se público = dicentes)
- Sistema exibe mensagem de erro se público-alvo não for selecionado

**Cenários Cobertos:** Criação para professores, criação para alunos, sem público-alvo, sem template, sem turmas, turma sem professores, turma sem alunos

---

##### 3.3 Visualização de Formulários (`visualize_forms.feature`)

**Descrição:** Admin visualiza lista de formulários criados.

**Regras de Negócio:**

- Admin acessa página "gerenciamento/resultados"
- Sistema exibe todos os formulários criados
- Botão "Resultados" desabilitado quando não há formulários
- Admin pode ver status dos formulários

**Cenários Cobertos:** Visualização com formulários, sem formulários disponíveis

---

#### 4. Resposta de Formulários (Usuários)

##### 4.1 Submissão de Formulário (`submit_form.feature`)

**Descrição:** Usuários (alunos/professores) respondem formulários disponíveis.

**Regras de Negócio:**

- Usuário visualiza formulários disponíveis na página "Avaliações"
- Usuário deve responder todas as perguntas obrigatórias
- Sistema valida completude das respostas antes de submeter
- Formulário submetido não aparece mais como disponível
- Sistema garante anonimato das respostas
- Sistema valida se formulário ainda está disponível antes de submeter
- Mensagem específica se não há formulários disponíveis
- Validação de erro se tentar submeter sem responder todas as perguntas

**Cenários Cobertos:** Submissão bem-sucedida, sem formulários disponíveis, formulário incompleto, formulário indisponível

---

##### 4.2 Visualização de Formulários Não Respondidos (`view_unanswered_forms_teacher.feature`)

**Descrição:** Professor visualiza formulários pendentes de suas turmas.

**Regras de Negócio:**

- Professor vê apenas formulários das turmas em que está matriculado
- Sistema exibe apenas formulários ainda não respondidos
- Professor tem link para responder cada formulário
- Controle de acesso: professor não pode acessar formulários de turmas que não participa
- Mensagem de acesso negado se tentar URL direto de formulário não autorizado

**Cenários Cobertos:** Visualização de formulários não respondidos, tentativa de acesso não autorizado

---

#### 5. Integração com SIGAA

##### 5.1 Importação de Dados (`import_data.feature`)

**Descrição:** Admin importa dados de usuários e turmas do SIGAA.

**Regras de Negócio:**

- Apenas admin pode importar dados
- Sistema valida disponibilidade de dados para importação
- Sistema valida formato dos dados
- Mensagem específica se não há dados disponíveis
- Em caso de formato inválido, importação é abortada
- Sistema permite importação parcial (importa dados válidos e alerta sobre inválidos)
- Mensagem de warning para importação parcial

**Cenários Cobertos:** Importação bem-sucedida, sem dados disponíveis, formato inválido, importação parcial

---

##### 5.2 Atualização de Banco de Dados (`update_database_from_sigaa.feature`)

**Descrição:** Admin sincroniza banco de dados local com dados atualizados do SIGAA.

**Regras de Negócio:**

- Requer credenciais válidas do SIGAA
- Sistema valida disponibilidade do SIGAA
- Atualização reflete dados mais recentes de departamentos, turmas e usuários
- Não aplica mudanças se SIGAA estiver indisponível
- Não aplica mudanças se credenciais forem inválidas
- Mensagem de confirmação em caso de sucesso
- Mensagem de erro em caso de falha

**Cenários Cobertos:** Atualização bem-sucedida, SIGAA indisponível ou credenciais inválidas

---

#### 6. Relatórios e Gerenciamento de Turmas

##### 6.1 Geração de Relatórios (`generate_report.feature`)

**Descrição:** Admin gera relatórios de respostas em formato CSV.

**Regras de Negócio:**

- Admin acessa página "gerenciamento/resultados"
- Admin seleciona formulário para gerar relatório
- Sistema gera arquivo CSV com respostas consolidadas
- Relatórios mantêm anonimato dos respondentes
- Sistema valida existência de formulários
- Mensagem específica se não há formulários
- Tratamento de erro interno durante geração
- Validação se formulário ainda está disponível

**Cenários Cobertos:** Download bem-sucedido, sem formulários, erro interno, formulário indisponível

---

##### 6.2 Gerenciamento de Turmas por Departamento (`manage_classes_for_admin_departament.feature`)

**Descrição:** Admin visualiza e gerencia turmas do seu departamento.

**Regras de Negócio:**

- Admin vê apenas turmas do próprio departamento
- Sistema exibe lista de turmas com código e nome
- Admin pode abrir detalhes de cada turma
- Sistema exibe resumo de performance da turma no semestre atual
- Admin pode exportar CSV com dados de performance
- Controle de acesso: admin não pode acessar turmas de outros departamentos
- Mensagem de acesso negado para tentativas de URL direto não autorizado

**Cenários Cobertos:** Visualização e inspeção de turmas do departamento, tentativa de acesso a turma de outro departamento

---

## Política de Branching

O grupo utiliza a seguinte política de branches:

- **Branch Principal:** `main` - branch de produção com código estável
- **Branches de Sprint:** `sprint-N` (ex: `sprint-1`) - branch de desenvolvimento para cada sprint
- **Feature Branches:** branches individuais para cada funcionalidade, criadas a partir da branch de sprint

**Fluxo de Trabalho:**

1. Criar feature branch a partir da branch de sprint
2. Desenvolver funcionalidade na feature branch
3. Realizar merge da feature branch na branch de sprint após revisão
4. Ao final da sprint, realizar merge da branch de sprint na `main`

---

## Histórias de Usuário e Story Points

As estimativas seguem a **escala Fibonacci** (1, 2, 3, 5, 8, 13), que é logarítmica e adequada para planejamento ágil.
A tabela também diz quem esteve responsável por cada feature até o momento podendo ser alterado em sprints futuras.

| Issue | História de Usuário | Arquivo BDD | Story Points  | Responsável (Sugerido) |
|----|---------------------|-------------|--------------|------------------------|
| 104 | Login de Usuário | `user_login.feature` | 3 | Lucas |
| 100 | Registro de Usuário | `register_user.feature` | 5 | Marcos |
| 105 | Configuração de Senha | `user_password_setup.feature` | 3 | Lucas |
| 107 | Reset de Senha via Email | `reset_password_via_email.feature` | 5 | Vanterson |
| 102 | Criação de Template | `create_template.feature` | 5 | Lucas |
| 111 | Visualização de Templates | `visualize_templates.feature` | 2 | Gabriela |
| 112 | Edição/Exclusão de Templates | `edit_delete_templates.feature` | 8 | Gabriela |
| 103 | Criação de Formulário | `create_form.feature` | 5 | Lucas |
| 110 | Visualização de Formulários Criados | `visualize_forms.feature` | 2 | Gabriela |
| 113 | Formulários Específicos | `students_teachers_forms.feature` | 8 | Gabriela |
| 99 | Submissão de Formulário | `submit_form.feature` | 5 | Marcos |
| 109 | Forms Não Respondidos | `view_unanswered_forms_teacher.feature` | 2 | Vanterson |
| 98 | Importação de Dados SIGAA | `import_data.feature` | 8 | Marcos |
| 108 | Atualização BD SIGAA | `update_database_from_sigaa.feature` | 13 | Vanterson |
| 106 | Gerenciamento de Turmas | `manage_classes_for_admin_departament.feature` | 8 | Vanterson |
| 101 | Geração de Relatórios | `generate_report.feature` | 8 | Marcos |

**1-2 pontos (Baixa):** Features de visualização simples, sem lógica complexa

- Exemplo: Listar templates, listar formulários

**3 pontos (Média-Baixa):** Features com formulários e validações básicas

- Exemplo: Login, criação de template

**5 pontos (Média):** Features com lógica de negócio, validações complexas e/ou envio de emails

- Exemplo: Registro, reset senha, submissão de formulário

**8 pontos (Alta):** Features com integrações externas, agregação de dados ou controle de acesso complexo

- Exemplo: Importação SIGAA, relatórios, gerenciamento de turmas

**13 pontos (Muito Alta):** Features com sincronização completa, múltiplas validações e alto risco

- Exemplo: Atualização completa do BD via SIGAA

---

## Observações

- Todos os cenários BDD estão documentados na pasta `features/` do projeto
- A primeira entrega foca na criação e especificação de requisitos
- Modelo entidade-relacionamento foi criado para representar as entidades do sistema

A sprint 2 teve como foco a implementação base do sistema a ser melhorado na sprint final.
Dessa forma foi criado um quadro Kanban do projeto e feita as issues para guiar a implementação.

### Papeis no SCRUM

**Scrum Master**: Gabriela de Oliveira Heriques ; **Product Owner**: Lucas Rocha dos Santos
--- 

O progresso das tarefas pode ser visto em maior detalhes no [quadro kanban da equipe](https://github.com/users/Kitsai/projects/7/views/1): 



## Funcionalidades Implementadas

### 1. Autenticação e Controle de Acesso

**Login de Usuários** (`user_login.feature`)
- Login com validação de email e senha
- Mensagens de erro específicas para usuário não encontrado e senha incorreta
- Diferenciação de interface por perfil (admin visualiza aba "Gerenciamento")
- Redirecionamento automático baseado no tipo de usuário

### 2. Gerenciamento de Templates (Admin)

**Criação de Templates** (`create_template.feature`)
- Criação de templates com nome e conjunto de questões personalizadas
- Validação de campos obrigatórios (nome e pelo menos uma questão)
- Interface interativa com JavaScript para adicionar questões

**Visualização de Templates** (`visualize_templates.feature`)
- Listagem de templates criados pelo admin
- Navegação para página dedicada de gerenciamento de templates
- Desabilitação de botões quando não há templates disponíveis

**Edição e Exclusão de Templates** (`edit_delete_templates.feature`)
- Edição de templates existentes através de modal
- Exclusão de templates com atualização automática da lista
- Validação de disponibilidade de templates antes de permitir edição/exclusão

### 3. Distribuição de Formulários (Admin)

**Criação de Formulários** (`create_form.feature`)
- Envio de formulários baseados em templates para turmas específicas
- Seleção de template existente e turmas destinatárias
- Validações:
  - Template obrigatório
  - Pelo menos uma turma deve ser selecionada
- Disponibilização automática na página de resultados após criação

**Visualização de Formulários Criados** (`visualize_forms_admin.feature`)
- Página dedicada para visualizar formulários distribuídos (`gerenciamento/resultados`)
- Mensagem informativa quando não há formulários criados
- Acesso através do botão "Resultados" na área de gerenciamento

### 4. Respostas de Formulários (Alunos e Professores)

**Submissão de Formulários** (`submit_form.feature`)
- Página "Avaliações" listando formulários disponíveis
- Preenchimento e envio de formulários
- Validações:
  - Todas as questões obrigatórias devem ser respondidas
  - Verificação de disponibilidade do formulário antes do envio
- Remoção automática do formulário da lista após submissão
- Mensagem quando não há formulários disponíveis

**Visualização de Formulários (Professores)** (`view_unanswered_forms_teacher.feature`)
- Professores visualizam formulários não respondidos de suas turmas
- Listagem organizada por turma em `/meus-formularios`
- Controle de acesso: professores só visualizam formulários das turmas em que lecionam
- Link direto para responder formulários

### 5. Análise e Exportação de Dados (Admin)

**Exportação de Performance de Turmas** (`export_class_performance.feature`)
- Exportação de dados de performance em formato CSV
- Visualização de turmas com formulários respondidos na página de resultados
- Controle de acesso: admin só exporta dados de turmas que gerencia
- Mensagem de negação de acesso para tentativas não autorizadas

## Funcionalidades Prontas mas que precisam de aprovação

### 1. Atualizar base de dados com dados do SIGAA

Funcionalidade implementada mas não está de acordo com o requisito original.

## Funcionalidades Em Progresso

Estas funcionalidades estao sendo desenvolvidas com o objetivo de serem entregues na próxima sprint.
- Importar dados do sigaa. (Testes unitarios e steps bdd já presentes nessa sprint)
- Criar forumulário de avaliação (Testes Implementados.)
- Sistema de gerenciamento por departamento
- Criação de formulário para docentes ou discentes


## Arquitetura Técnica Implementada

### Padrão Copy-on-Write
- Implementado para QuestionSets garantindo que formulários já distribuídos mantenham suas questões originais mesmo após edição do template

### Controles de Acesso
- Validação de permissões por perfil (Admin, Professor, Aluno)
- Redirecionamento baseado em papel do usuário
- Proteção de rotas com verificação de autorização

### Modelo de Dados
- Hierarquia User → Admin/Professor/Aluno
- Templates reutilizáveis através de QuestionSets
- Distribuição de formulários via Forms e FormRequests
- Armazenamento de respostas em formato JSON

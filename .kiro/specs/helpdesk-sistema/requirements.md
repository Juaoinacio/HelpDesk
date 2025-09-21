# Documento de Requisitos - Sistema de Helpdesk

## Introdução

O sistema de helpdesk é uma plataforma para gerenciar chamados de suporte técnico de uma empresa, permitindo que funcionários abram tickets, acompanhem o status e recebam suporte da equipe de TI. O sistema deve facilitar a comunicação entre solicitantes e técnicos, garantindo rastreabilidade e eficiência na resolução de problemas.

## Requisitos

### Requisito 1 - Abertura de Chamados

**História do Usuário:** Como funcionário da empresa, eu quero abrir chamados de suporte, para que eu possa solicitar ajuda técnica quando necessário.

#### Critérios de Aceitação

1. QUANDO um funcionário acessa o sistema ENTÃO o sistema DEVE permitir a criação de um novo chamado
2. QUANDO um funcionário cria um chamado ENTÃO o sistema DEVE solicitar título, descrição, categoria e prioridade
3. QUANDO um chamado é criado ENTÃO o sistema DEVE gerar automaticamente um número único de identificação
4. QUANDO um chamado é criado ENTÃO o sistema DEVE registrar data/hora de abertura e usuário solicitante
5. QUANDO um chamado é criado ENTÃO o sistema DEVE definir status inicial como "Aberto"

### Requisito 2 - Categorização e Priorização

**História do Usuário:** Como funcionário, eu quero categorizar e definir a prioridade do meu chamado, para que ele seja direcionado corretamente e tratado com a urgência adequada.

#### Critérios de Aceitação

1. QUANDO um funcionário cria um chamado ENTÃO o sistema DEVE oferecer categorias predefinidas (Hardware, Software, Rede, Acesso, Outros)
2. QUANDO um funcionário cria um chamado ENTÃO o sistema DEVE oferecer níveis de prioridade (Baixa, Média, Alta, Crítica)
3. SE a prioridade for "Crítica" ENTÃO o sistema DEVE enviar notificação imediata para a equipe de suporte
4. QUANDO uma categoria é selecionada ENTÃO o sistema DEVE sugerir subcategorias relacionadas
5. QUANDO um chamado é criado ENTÃO o sistema DEVE definir automaticamente o SLA baseado na prioridade
6. QUANDO um chamado é criado ENTÃO o sistema DEVE calcular prazo para primeira resposta baseado na prioridade
7. QUANDO um chamado é criado ENTÃO o sistema DEVE calcular prazo para resolução baseado na prioridade

### Requisito 3 - Atribuição de Chamados

**História do Usuário:** Como técnico de suporte, eu quero que chamados sejam atribuídos a mim, para que eu possa gerenciar minha carga de trabalho e resolver problemas.

#### Critérios de Aceitação

1. QUANDO um chamado é criado ENTÃO o sistema DEVE permitir atribuição manual por um supervisor
2. QUANDO um chamado não é atribuído manualmente ENTÃO o sistema DEVE distribuir automaticamente baseado na carga de trabalho
3. QUANDO um chamado é atribuído ENTÃO o sistema DEVE notificar o técnico responsável
4. QUANDO um técnico aceita um chamado ENTÃO o sistema DEVE alterar o status para "Em Andamento"

### Requisito 4 - Acompanhamento de Status

**História do Usuário:** Como solicitante, eu quero acompanhar o status do meu chamado, para que eu saiba o progresso da resolução.

#### Critérios de Aceitação

1. QUANDO um solicitante acessa seus chamados ENTÃO o sistema DEVE exibir o status atual de cada um
2. QUANDO o status de um chamado muda ENTÃO o sistema DEVE notificar o solicitante por email
3. QUANDO um chamado está "Em Andamento" ENTÃO o sistema DEVE permitir visualizar comentários do técnico
4. QUANDO um chamado é resolvido ENTÃO o sistema DEVE solicitar confirmação do solicitante
5. QUANDO um solicitante visualiza um chamado ENTÃO o sistema DEVE exibir tempo restante para primeira resposta
6. QUANDO um solicitante visualiza um chamado ENTÃO o sistema DEVE exibir tempo restante para resolução
7. QUANDO prazos de SLA são ultrapassados ENTÃO o sistema DEVE alertar gestores automaticamente

### Requisito 5 - Comunicação e Comentários

**História do Usuário:** Como usuário do sistema, eu quero trocar mensagens sobre o chamado, para que haja comunicação clara entre solicitante e técnico.

#### Critérios de Aceitação

1. QUANDO um usuário acessa um chamado ENTÃO o sistema DEVE permitir adicionar comentários
2. QUANDO um comentário é adicionado ENTÃO o sistema DEVE notificar as partes interessadas
3. QUANDO um técnico adiciona um comentário ENTÃO o sistema DEVE registrar timestamp e autor
4. QUANDO há anexos necessários ENTÃO o sistema DEVE permitir upload de arquivos nos comentários
5. QUANDO um usuário escreve um comentário ENTÃO o sistema DEVE permitir incluir imagens diretamente
6. QUANDO imagens são incluídas ENTÃO o sistema DEVE exibir preview das imagens no comentário
7. QUANDO imagens são anexadas ENTÃO o sistema DEVE validar formato e tamanho das imagens
8. QUANDO um usuário visualiza um comentário com imagens ENTÃO o sistema DEVE permitir visualizar a imagem em tamanho completo
9. QUANDO um usuário acessa uma imagem ENTÃO o sistema DEVE permitir fazer download da imagem original

### Requisito 6 - Resolução e Fechamento

**História do Usuário:** Como técnico, eu quero marcar chamados como resolvidos, para que o processo seja finalizado adequadamente.

#### Critérios de Aceitação

1. QUANDO um técnico resolve um problema ENTÃO o sistema DEVE permitir marcar o chamado como "Resolvido"
2. QUANDO um chamado é marcado como "Resolvido" ENTÃO o sistema DEVE solicitar descrição da solução
3. QUANDO um chamado é resolvido ENTÃO o sistema DEVE aguardar confirmação do solicitante por 48 horas
4. SE o solicitante não responder em 48 horas ENTÃO o sistema DEVE fechar automaticamente o chamado
5. QUANDO um solicitante confirma a resolução ENTÃO o sistema DEVE alterar status para "Fechado"

### Requisito 7 - Relatórios e Métricas

**História do Usuário:** Como gestor, eu quero visualizar relatórios de desempenho, para que eu possa monitorar a eficiência da equipe de suporte.

#### Critérios de Aceitação

1. QUANDO um gestor acessa relatórios ENTÃO o sistema DEVE exibir métricas de chamados por período
2. QUANDO relatórios são gerados ENTÃO o sistema DEVE mostrar tempo médio de resolução por categoria
3. QUANDO relatórios são solicitados ENTÃO o sistema DEVE permitir filtros por técnico, categoria e período
4. QUANDO métricas são calculadas ENTÃO o sistema DEVE considerar apenas chamados fechados

### Requisito 8 - Controle de Acesso

**História do Usuário:** Como administrador, eu quero controlar o acesso ao sistema, para que apenas usuários autorizados possam utilizá-lo.

#### Critérios de Aceitação

1. QUANDO um usuário acessa o sistema ENTÃO o sistema DEVE solicitar autenticação
2. QUANDO um usuário se autentica ENTÃO o sistema DEVE verificar suas permissões de acesso
3. SE um usuário é funcionário ENTÃO o sistema DEVE permitir apenas criar e acompanhar seus próprios chamados
4. SE um usuário é técnico ENTÃO o sistema DEVE permitir visualizar e gerenciar chamados atribuídos
5. SE um usuário é gestor ENTÃO o sistema DEVE permitir acesso a todos os chamados e relatórios

### Requisito 9 - Gerenciamento de Grupos

**História do Usuário:** Como administrador, eu quero criar e gerenciar grupos de usuários, para que eu possa organizar funcionários por departamento ou função e facilitar a atribuição de chamados.

#### Critérios de Aceitação

1. QUANDO um administrador acessa o gerenciamento ENTÃO o sistema DEVE permitir criar novos grupos
2. QUANDO um grupo é criado ENTÃO o sistema DEVE solicitar nome, descrição e permissões do grupo
3. QUANDO um administrador gerencia usuários ENTÃO o sistema DEVE permitir atribuir usuários a grupos
4. QUANDO um chamado é criado por membro de um grupo ENTÃO o sistema DEVE considerar o grupo na atribuição automática
5. QUANDO relatórios são gerados ENTÃO o sistema DEVE permitir filtrar por grupos de usuários
6. QUANDO um técnico pertence a um grupo especializado ENTÃO o sistema DEVE priorizar chamados da categoria correspondente
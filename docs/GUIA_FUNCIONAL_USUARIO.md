# Guia Funcional do Sistema de Gestão de Compliance

## Visão Geral

Este guia explica como usar o Sistema de Gestão de Compliance no dia a dia. O sistema ajuda o STJ a gerenciar obrigações legais e regulatórias, garantindo conformidade com leis, resoluções e normas internas.

---

## 📚 Índice

1. [Para a Equipe de Compliance](#1-para-a-equipe-de-compliance)
2. [Para Responsáveis por Obrigações](#2-para-responsáveis-por-obrigações)
3. [Para Administradores](#3-para-administradores)
4. [Perguntas Frequentes](#4-perguntas-frequentes)

---

## 1. Para a Equipe de Compliance

**Seu papel**: Você gerencia as normas e obrigações da instituição, atribui responsáveis e valida os status de compliance submetidos.

### 1.1. Como Acessar o Sistema

1. Abra o navegador e acesse: `https://compliance.stj.jus.br`
2. Digite seu **email institucional** e **senha**
3. Clique em **"Entrar"**

> 💡 **Dica**: Se esquecer sua senha, clique em "Esqueci minha senha" na tela de login.

### 1.2. Registrar uma Nova Norma

**Quando fazer**: Sempre que uma nova lei, resolução CNJ, decreto ou norma interna for publicada.

**Passo a passo:**

1. No menu lateral, clique em **"Normas"** → **"Nova Norma"**

2. **Preencha as informações básicas:**
   - **Tipo de Norma**: Selecione (Lei, Resolução CNJ, Decreto, etc.)
   - **Número**: Ex: "13.709" para LGPD
   - **Ano**: Ex: "2018"
   - **Órgão Emissor**: Ex: "Congresso Nacional"
   - **Data de Publicação**: Quando foi publicada
   - **Data de Vigência**: Quando entrou em vigor
   - **Resumo**: Breve descrição (ex: "Lei Geral de Proteção de Dados")
   - **Link para Texto Completo**: URL do texto oficial (opcional)

3. Clique em **"Salvar"**

4. **Adicionar a Estrutura da Norma:**

   Após salvar, você será levado para a página de detalhes da norma. Agora, estruture os artigos:

   - Clique em **"Adicionar Artigo"**
   - Digite o número do artigo (ex: "Art. 10")
   - Cole ou digite o texto do artigo
   - Clique em **"Salvar Artigo"**

5. **Adicionar Parágrafos, Incisos e Alíneas:**

   Dentro de cada artigo, você pode adicionar:
   - **Parágrafos**: Ex: "§1º", "§2º"
   - **Incisos**: Ex: "I", "II", "III"
   - **Alíneas**: Ex: "a)", "b)", "c)"

   > 📌 **Por que estruturar?** Você vai vincular obrigações a partes específicas da norma (ex: "Art. 10, §2º, inciso III").

6. **Registrar Relações entre Normas:**

   Se a norma altera, revoga ou complementa outra norma:
   - Vá em **"Relações"**
   - Clique em **"Adicionar Relação"**
   - Escolha a norma relacionada
   - Selecione o tipo: **Revoga**, **Altera**, **Complementa**, etc.
   - Adicione uma descrição (ex: "Revoga artigos 5 a 10")
   - Salve

### 1.3. Criar uma Obrigação de Compliance

**Quando fazer**: Quando identificar que uma norma cria uma obrigação que a instituição precisa cumprir.

**Passo a passo:**

1. Navegue até a norma desejada: **"Normas"** → Clique na norma

2. Dentro da estrutura da norma, encontre o dispositivo que cria a obrigação (artigo, parágrafo, inciso ou alínea)

3. Clique em **"Criar Obrigação"** ao lado do dispositivo

4. **Preencha os dados da obrigação:**
   - **Descrição**: O que precisa ser feito? (ex: "Designar encarregado de dados pessoais")
   - **Categoria**: Proteção de Dados, Segurança, Governança, etc.
   - **Prioridade**: Alta, Média, Baixa
   - **Periodicidade**:
     - **Única**: Fazer uma vez
     - **Anual**: Todo ano
     - **Trimestral**: A cada 3 meses
     - **Mensal**: Todo mês
     - **Contínua**: Sempre em vigor
   - **Prazo**: Data limite (se aplicável)

5. Clique em **"Salvar Obrigação"**

### 1.4. Atribuir Responsável a uma Obrigação

**Passo a passo:**

1. Vá em **"Obrigações"** → Clique na obrigação desejada

2. Na página de detalhes, clique em **"Atribuir Responsável"**

3. Selecione:
   - **Unidade Organizacional**: Ex: "Tecnologia da Informação"
   - **Pessoa Responsável**: Escolha da lista de pessoas daquela unidade
   - **Data de Início**: Quando a responsabilidade começa

4. Clique em **"Salvar Atribuição"**

5. O responsável receberá um **email de notificação** informando sobre a nova atribuição

> 💡 **Dica**: Você pode atribuir mais de um responsável para a mesma obrigação (responsabilidade compartilhada).

### 1.5. Revisar e Aprovar Status Submetidos

**Quando fazer**: Responsáveis submetem atualizações de status que precisam ser validadas por você.

**Passo a passo:**

1. No menu, clique em **"Workflow"** → **"Aprovações Pendentes"**

2. Você verá uma lista de atualizações aguardando aprovação, mostrando:
   - Obrigação
   - Responsável que submeteu
   - Status proposto (Compliant, Em Progresso, Não Compliant)
   - Data de submissão

3. Clique em uma atualização para revisar

4. **Na tela de revisão, você verá:**
   - Detalhes da obrigação
   - Status proposto
   - Notas do responsável
   - Arquivos de evidência (clique para baixar e revisar)
   - Histórico de status anteriores

5. **Revise as evidências:**
   - Baixe e analise os documentos anexados
   - Verifique se comprovam o status alegado

6. **Tome uma decisão:**

   **Opção A - Aprovar:**
   - Clique em **"Aprovar"**
   - Adicione comentários explicando por que aprovou
   - Clique em **"Confirmar Aprovação"**
   - ✅ O status se torna oficial e o responsável é notificado

   **Opção B - Rejeitar:**
   - Clique em **"Rejeitar"**
   - **OBRIGATÓRIO**: Escreva o motivo da rejeição (ex: "Falta evidência do 2º trimestre")
   - Adicione comentários adicionais (opcional)
   - Clique em **"Confirmar Rejeição"**
   - ❌ O status é rejeitado, responsável é notificado e precisa reenviar

   **Opção C - Solicitar Esclarecimento:**
   - Clique em **"Solicitar Esclarecimento"**
   - Escreva sua dúvida/solicitação
   - O responsável receberá a mensagem e poderá responder

### 1.6. Consultar Histórico de Status

**Para ver toda a evolução de uma obrigação:**

1. Vá em **"Obrigações"** → Clique na obrigação

2. Na aba **"Histórico de Status"**, você verá uma linha do tempo mostrando:
   - Todas as mudanças de status
   - Quem submeteu
   - Quem aprovou/rejeitou
   - Data e hora
   - Evidências anexadas em cada momento

3. Clique em qualquer registro do histórico para ver detalhes completos

### 1.7. Gerar Relatórios

**Dashboard de Compliance:**

1. Menu **"Dashboard"** → **"Compliance"**

2. Visualize:
   - Taxa de conformidade geral (%)
   - Obrigações por status (gráfico)
   - Obrigações vencidas
   - Prazos próximos (30 dias)
   - Obrigações por unidade
   - Obrigações por prioridade

3. **Exportar relatório:**
   - Clique em **"Exportar"**
   - Escolha formato: Excel ou PDF
   - O arquivo será baixado com todos os dados filtrados

**Relatório de Auditoria:**

1. Menu **"Auditoria"**

2. Defina filtros:
   - Data inicial e final
   - Tipo de entidade (Norma, Obrigação, Status)
   - Usuário
   - Ação (Criação, Alteração, Exclusão, Aprovação)

3. Clique em **"Buscar"**

4. Você verá todos os registros de auditoria mostrando "quem fez o quê e quando"

5. Exporte para Excel se necessário

---

## 2. Para Responsáveis por Obrigações

**Seu papel**: Você é responsável por garantir que certas obrigações sejam cumpridas, fornecendo evidências e atualizando o status.

### 2.1. Acessar Suas Obrigações

1. Faça login no sistema

2. Clique em **"Minhas Obrigações"** no menu

3. Você verá uma lista de todas as obrigações atribuídas a você, mostrando:
   - Descrição da obrigação
   - Norma de origem
   - Prazo
   - Status atual
   - Prioridade

4. **Filtros úteis:**
   - **Vencidas**: Obrigações com prazo ultrapassado
   - **Próximos 30 dias**: Prazos chegando
   - **Por Status**: Compliant, Em Progresso, etc.
   - **Por Prioridade**: Alta, Média, Baixa

### 2.2. Atualizar Status de uma Obrigação

**Quando fazer**: Periodicamente (conforme a periodicidade da obrigação) ou quando houver mudanças.

**Passo a passo:**

1. Em **"Minhas Obrigações"**, clique na obrigação que deseja atualizar

2. Clique no botão **"Atualizar Status"**

3. **Preencha o formulário:**

   **Status:**
   - **Compliant (Conforme)**: Obrigação está sendo cumprida ✅
   - **Em Progresso**: Trabalho em andamento ⏳
   - **Não Conforme**: Não estamos cumprindo ❌
   - **Não Aplicável**: Não se aplica à nossa situação
   - **Não Iniciado**: Ainda não começamos

   **Notas:**
   - Explique a situação atual
   - Se "Em Progresso", diga o que falta fazer
   - Se "Não Conforme", explique o motivo

   **Evidências:**
   - Clique em **"Adicionar Arquivo"**
   - Selecione documentos que comprovem o status:
     - Relatórios
     - Atas de reunião
     - Prints de tela
     - Documentos oficiais
     - Fotos, planilhas, etc.
   - Você pode adicionar quantos arquivos precisar (máximo 50MB por arquivo)
   - Para cada arquivo, adicione uma descrição (ex: "Relatório trimestral Q3/2024")

4. **Importante**: Se o status for **"Compliant"**, pelo menos **1 evidência é obrigatória**.

5. Clique em **"Enviar para Aprovação"**

6. ✅ Sua atualização foi enviada! Agora aguarda revisão da equipe de Compliance.

7. Você receberá um email quando for aprovado ou rejeitado.

### 2.3. Reenviar Status Rejeitado

**Quando fazer**: Se a equipe de Compliance rejeitar sua atualização.

**Passo a passo:**

1. Você receberá um email informando sobre a rejeição com o motivo

2. Vá em **"Minhas Obrigações"** → Clique na obrigação

3. Na aba **"Histórico"**, você verá o registro da rejeição com:
   - Motivo da rejeição
   - Comentários da equipe de Compliance
   - O que precisa ser corrigido

4. Clique em **"Reenviar Status"**

5. **Corrija os problemas apontados:**
   - Adicione evidências faltantes
   - Corrija informações
   - Atualize notas

6. Clique em **"Enviar para Aprovação"** novamente

7. O sistema criará um novo processo de aprovação

### 2.4. Visualizar Histórico de Suas Submissões

**Para acompanhar suas atualizações:**

1. Vá em **"Workflow"** → **"Minhas Submissões"**

2. Você verá todas as atualizações que enviou, com status:
   - 🟡 **Pendente**: Aguardando aprovação
   - ✅ **Aprovado**: Aceito pela Compliance
   - ❌ **Rejeitado**: Precisa reenviar
   - 💬 **Esclarecimento Solicitado**: Compliance fez uma pergunta

3. Clique em qualquer submissão para ver detalhes e comentários

### 2.5. Responder a Solicitações de Esclarecimento

1. Se a Compliance solicitar esclarecimento, você receberá um email

2. Vá em **"Minhas Submissões"** e clique na submissão

3. Você verá a pergunta/solicitação da Compliance

4. Clique em **"Adicionar Comentário"**

5. Digite sua resposta explicando ou fornecendo informações adicionais

6. Se necessário, anexe documentos complementares

7. Clique em **"Enviar Resposta"**

8. A Compliance será notificada e poderá então aprovar ou fazer mais perguntas

---

## 3. Para Administradores

**Seu papel**: Você gerencia usuários, permissões e configurações do sistema.

### 3.1. Gerenciar Usuários

#### 3.1.1. Criar Novo Usuário

1. Menu **"Administração"** → **"Usuários"**

2. Clique em **"Novo Usuário"**

3. Preencha:
   - **Nome Completo**
   - **Email** (será o login)
   - **Unidade Organizacional**: A lotação do usuário
   - **Roles** (permissões):
     - ☑️ **ADMIN**: Acesso total
     - ☑️ **COMPLIANCE**: Gerenciar normas e aprovar status
     - ☑️ **RESPONSIBLE**: Submeter status de obrigações
     - ☑️ **VIEWER**: Apenas visualizar (leitura)

4. Clique em **"Criar Usuário"**

5. Uma **senha temporária** será gerada e enviada por email para o usuário

6. O usuário deverá alterar a senha no primeiro login

#### 3.1.2. Editar Usuário

1. Na lista de usuários, clique em **"Editar"** ao lado do usuário

2. Você pode alterar:
   - Nome
   - Unidade organizacional
   - Roles (adicionar ou remover permissões)
   - Status (Ativo/Inativo)

3. Clique em **"Salvar Alterações"**

#### 3.1.3. Desativar Usuário

**Quando fazer**: Quando um funcionário sair da instituição ou mudar de função.

1. Clique em **"Editar"** no usuário

2. Altere **"Status"** para **"Inativo"**

3. Salve

> ⚠️ **Importante**: Nunca exclua usuários! A desativação preserva o histórico e auditoria. O usuário inativo não consegue mais fazer login.

### 3.2. Gerenciar Unidades Organizacionais

**Para criar a estrutura de departamentos/divisões:**

1. Menu **"Administração"** → **"Unidades Organizacionais"**

2. Clique em **"Nova Unidade"**

3. Preencha:
   - **Código**: Ex: "TI-001"
   - **Nome**: Ex: "Tecnologia da Informação"
   - **Unidade Pai** (opcional): Se esta unidade é subordinada a outra
   - **Descrição**: Opcional

4. Salve

**Hierarquia de Unidades:**

Você pode criar uma estrutura hierárquica:
```
Presidência
├── Secretaria Geral
│   ├── Tecnologia da Informação
│   └── Recursos Humanos
└── Secretaria Judiciária
    ├── Coordenadoria de Processos
    └── Núcleo de Jurisprudência
```

### 3.3. Configurar Parâmetros do Sistema

1. Menu **"Administração"** → **"Configurações"**

2. Ajuste parâmetros conforme necessário:

   **Segurança:**
   - Tempo de expiração da sessão (minutos)
   - Número máximo de tentativas de login
   - Tempo de bloqueio de conta (minutos)

   **Arquivos:**
   - Tamanho máximo de upload (MB)
   - Tipos de arquivo permitidos

   **Workflow:**
   - SLA para aprovação de status (horas)
   - Habilitar notificações automáticas

   **Notificações:**
   - Lembrete de prazo - Primeira notificação (dias antes)
   - Lembrete de prazo - Segunda notificação (dias antes)
   - Email remetente

3. Clique em **"Salvar Configurações"**

### 3.4. Gerenciar Categorias e Tipos

**Categorias de Obrigações:**

Você pode criar categorias personalizadas para organizar obrigações:

1. Menu **"Administração"** → **"Tabelas de Referência"** → **"Categorias de Obrigações"**

2. Clique em **"Adicionar Categoria"**

3. Preencha:
   - **Código**: Ex: "SEGURANCA_INFO"
   - **Nome**: Ex: "Segurança da Informação"
   - **Descrição**: Opcional

4. Salve

**Tipos de Normas:**

Já vêm pré-cadastrados (Lei, Decreto, Resolução CNJ, etc.), mas você pode adicionar novos:

1. Menu **"Administração"** → **"Tabelas de Referência"** → **"Tipos de Normas"**

2. Adicione conforme necessário

### 3.5. Consultar Logs de Auditoria

**Para investigações ou auditorias:**

1. Menu **"Auditoria"**

2. Defina filtros:
   - **Período**: Data inicial e final
   - **Usuário**: Quem fez a ação
   - **Tipo de Entidade**: Norma, Obrigação, Usuário, etc.
   - **Ação**: Criação, Alteração, Exclusão, Login, Aprovação

3. Clique em **"Buscar"**

4. Você verá registros mostrando:
   - Data e hora exata
   - Usuário
   - Ação realizada
   - Entidade afetada
   - Valores antes e depois (para alterações)
   - Endereço IP

5. Exporte para Excel se precisar de relatório formal

### 3.6. Monitoramento do Sistema

**Verificar saúde do sistema:**

1. Menu **"Administração"** → **"Status do Sistema"**

2. Visualize:
   - Status dos serviços (banco de dados, email, storage)
   - Uso de armazenamento
   - Número de usuários ativos
   - Número de sessões ativas
   - Erros recentes

3. Se algo estiver vermelho (com problema), contate o suporte técnico: `suporte-ti@stj.jus.br`

---

## 4. Perguntas Frequentes

### 4.1. Gerais

**P: Esqueci minha senha, como recupero?**

R: Na tela de login, clique em "Esqueci minha senha". Digite seu email e você receberá instruções para criar uma nova senha.

**P: Posso acessar o sistema pelo celular/tablet?**

R: Sim! O sistema é responsivo e funciona em qualquer dispositivo com navegador web moderno.

**P: Quanto tempo meu login fica ativo?**

R: Por padrão, 30 minutos de inatividade. Após isso, você precisará fazer login novamente.

### 4.2. Para Responsáveis

**P: Sou responsável por muitas obrigações. Como priorizar?**

R: Use os filtros:
- Primeiro, veja as **Vencidas** (prioridade máxima)
- Depois, as com prazo nos **Próximos 30 dias**
- Depois, as de **Prioridade Alta**

**P: Que tipo de arquivo posso enviar como evidência?**

R: PDF, Word (DOCX), Excel (XLSX), imagens (JPG, PNG), e arquivos ZIP. Máximo 50MB por arquivo.

**P: Posso salvar um rascunho e enviar depois?**

R: Sim! No formulário de atualização de status, clique em "Salvar Rascunho" em vez de "Enviar para Aprovação". Você pode voltar e completar depois em "Minhas Submissões" → aba "Rascunhos".

**P: Quanto tempo demora para a Compliance aprovar?**

R: O SLA padrão é de 48 horas úteis, mas pode variar. Você receberá email assim que for aprovado ou rejeitado.

**P: Posso ver evidências que enviei anteriormente?**

R: Sim! Na página da obrigação, vá na aba "Histórico de Status". Clique em qualquer registro passado e você poderá baixar as evidências daquela época.

### 4.3. Para Compliance

**P: Como sei quais obrigações ainda não têm responsável atribuído?**

R: Em "Obrigações", use o filtro "Sem Responsável". Todas as obrigações sem atribuição aparecerão.

**P: Posso delegar a aprovação de um status para outro analista?**

R: Atualmente não. Mas você pode adicionar comentários e o outro analista pode visualizar e aprovar também (se tiver a role COMPLIANCE).

**P: E se eu aprovar por engano?**

R: Não é possível reverter uma aprovação diretamente. Entre em contato com o Administrador, que pode ajustar no banco de dados se absolutamente necessário. **Revise com cuidado antes de aprovar!**

**P: Como acompanho o progresso geral de compliance?**

R: Use o Dashboard de Compliance. Ele mostra:
- Taxa de conformidade (% de obrigações Compliant)
- Número de obrigações vencidas
- Tendências ao longo do tempo
- Unidades com mais obrigações não conformes

### 4.4. Para Administradores

**P: Como faço backup do sistema?**

R: O backup do banco de dados é automático (diário). Para acionar manualmente, contate a equipe de TI (`suporte-ti@stj.jus.br`).

**P: Posso exportar todos os dados do sistema?**

R: Sim. Em cada módulo há opção de exportar para Excel. Para exportação completa do banco de dados, solicite à equipe de TI.

**P: Como adiciono um novo tipo de norma que não está na lista?**

R: Vá em "Administração" → "Tabelas de Referência" → "Tipos de Normas" → "Adicionar Tipo". Preencha código e nome, e salve.

**P: O que fazer se um usuário esquecer a senha e o email não chega?**

R: Como Admin, você pode resetar a senha manualmente:
1. Vá em "Usuários"
2. Clique em "Editar" no usuário
3. Clique em "Resetar Senha"
4. Uma nova senha temporária será gerada
5. Informe ao usuário verbalmente ou por outro canal

---

## 📞 Suporte e Ajuda

**Problemas técnicos ou dúvidas?**

- **Email de Suporte**: `suporte-compliance@stj.jus.br`
- **Telefone**: (61) 3319-XXXX (horário comercial)
- **Documentação Online**: https://docs.compliance.stj.jus.br

**Horário de Atendimento:**
- Segunda a sexta-feira
- 8h às 18h (horário de Brasília)
- Excepto feriados

**Tempo de Resposta:**
- Problemas críticos: 4 horas
- Dúvidas gerais: 1 dia útil

---

## 📋 Glossário

- **Norma**: Lei, decreto, resolução ou regulamento que cria obrigações
- **Obrigação**: Requisito de compliance que a instituição deve cumprir
- **Responsável**: Pessoa designada para garantir cumprimento de uma obrigação
- **Evidência**: Documento ou arquivo que comprova cumprimento
- **Status**: Estado atual de uma obrigação (Compliant, Em Progresso, etc.)
- **Workflow**: Fluxo de submissão → revisão → aprovação
- **SLA**: Prazo para resposta/aprovação (Service Level Agreement)
- **Compliance**: Conformidade com leis e regulamentos
- **Auditoria**: Registro histórico de todas as ações no sistema

---

**Última atualização**: Janeiro 2024
**Versão do Sistema**: 1.0.0

Em caso de dúvidas não esclarecidas neste guia, entre em contato com a equipe de Compliance.

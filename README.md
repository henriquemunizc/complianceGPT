# Sistema de Gestão de Compliance - STJ

Sistema de gestão de obrigações de compliance derivadas de normas, leis e regulamentos internos para o Superior Tribunal de Justiça.

## 📋 Visão Geral

O Sistema de Gestão de Compliance é uma aplicação web corporativa projetada para gerenciar obrigações de compliance em conformidade com normas legais e regulatórias brasileiras. O sistema permite o registro de normas, criação de obrigações vinculadas a dispositivos normativos, atribuição de responsáveis, coleta de evidências e aprovação de status através de um workflow estruturado.

### Principais Funcionalidades

- 📚 **Gestão de Normas**: Registro e estruturação hierárquica de normas (Artigo → Parágrafo → Inciso → Alínea)
- ✅ **Gestão de Obrigações**: Criação, atribuição e acompanhamento de obrigações de compliance
- 👥 **Controle de Responsabilidades**: Atribuição de obrigações a pessoas e unidades organizacionais
- 📎 **Gestão de Evidências**: Upload e armazenamento de documentos comprobatórios
- 🔄 **Workflow de Aprovação**: Fluxo estruturado de submissão → revisão → aprovação/rejeição
- 📊 **Dashboards e Relatórios**: Visualização de métricas e indicadores de compliance
- 🔍 **Auditoria Completa**: Registro detalhado de todas as alterações no sistema
- 🔐 **Controle de Acesso**: Sistema de permissões baseado em roles (ADMIN, COMPLIANCE, RESPONSIBLE, VIEWER)

## 🏗️ Arquitetura

### Visão Geral da Arquitetura

```
┌─────────────────────────────────────────────────────────────┐
│                      FRONTEND                                │
│              Angular 17 + PrimeNG                            │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐   │
│  │  Norms   │  │Obligations│  │ Workflow │  │  Admin   │   │
│  │  Module  │  │  Module   │  │  Module  │  │  Module  │   │
│  └──────────┘  └──────────┘  └──────────┘  └──────────┘   │
└─────────────────────────────────────────────────────────────┘
                        │ REST API (HTTPS)
                        ▼
┌─────────────────────────────────────────────────────────────┐
│                      BACKEND                                 │
│           Spring Boot 3.2 + Java 17                         │
│  ┌────────────────────────────────────────────────────┐    │
│  │  Controllers → Services → Repositories             │    │
│  │  Security (JWT) + Validation + Audit               │    │
│  └────────────────────────────────────────────────────┘    │
└─────────────────────────────────────────────────────────────┘
                        │ JDBC
                        ▼
┌─────────────────────────────────────────────────────────────┐
│                    PERSISTENCE                               │
│                  SQL Server 2019+                           │
│        Norms, Obligations, Users, Workflow, Audit           │
└─────────────────────────────────────────────────────────────┘
```

### Stack Tecnológico

#### Backend
- **Framework**: Spring Boot 3.2.0
- **Linguagem**: Java 17
- **Segurança**: Spring Security + JWT (JSON Web Tokens)
- **Persistência**: Spring Data JPA + Hibernate
- **Banco de Dados**: SQL Server 2019+
- **Migrations**: Flyway
- **Mapeamento**: MapStruct
- **Validação**: Bean Validation (Hibernate Validator)
- **Documentação API**: SpringDoc OpenAPI 3 (Swagger)
- **Build**: Maven 3.8+

#### Frontend
- **Framework**: Angular 17
- **UI Components**: PrimeNG 17
- **Styling**: PrimeFlex 3 + SCSS
- **State Management**: RxJS + Services
- **HTTP Client**: Angular HttpClient
- **Autenticação**: JWT com interceptors
- **Formulários**: Reactive Forms
- **Roteamento**: Angular Router (lazy loading)

#### Database
- **RDBMS**: Microsoft SQL Server 2019+
- **Schema Management**: Flyway migrations
- **Connection Pool**: HikariCP

## 🚀 Início Rápido

### Pré-requisitos

- **Java Development Kit (JDK)**: 17 ou superior
- **Node.js**: 18.x ou superior
- **npm**: 9.x ou superior
- **SQL Server**: 2019 ou superior
- **Maven**: 3.8 ou superior
- **Git**: 2.x ou superior

### Configuração do Banco de Dados

1. **Criar banco de dados no SQL Server:**

```sql
CREATE DATABASE compliance_db;
GO

CREATE LOGIN compliance_user WITH PASSWORD = 'ComplexP@ssw0rd123';
GO

USE compliance_db;
GO

CREATE USER compliance_user FOR LOGIN compliance_user;
GO

ALTER ROLE db_owner ADD MEMBER compliance_user;
GO
```

2. **Configurar connection string:**

O banco será inicializado automaticamente via Flyway na primeira execução.

### Configuração do Backend

1. **Clone o repositório:**

```bash
git clone https://github.com/stj/compliance-management.git
cd compliance-management
```

2. **Configure as variáveis de ambiente:**

Crie um arquivo `.env` na raiz do projeto backend ou configure as seguintes variáveis:

```bash
# Database
DB_HOST=localhost
DB_PORT=1433
DB_NAME=compliance_db
DB_USERNAME=compliance_user
DB_PASSWORD=ComplexP@ssw0rd123

# JWT
JWT_SECRET=5Xd8kP2mN9qR7tY4vB6wC1aF3gH8jK0lZnM4xV7cQ9pL2eR5uT8yI1oA6sD3fG
JWT_EXPIRATION_MS=86400000

# Email (opcional para desenvolvimento)
MAIL_HOST=smtp.stj.jus.br
MAIL_PORT=587
MAIL_USERNAME=compliance@stj.jus.br
MAIL_PASSWORD=mailpassword

# File Storage
FILE_UPLOAD_DIR=./uploads
```

3. **Build e execute o backend:**

```bash
cd backend
mvn clean install
mvn spring-boot:run
```

Ou usando o profile de desenvolvimento:

```bash
mvn spring-boot:run -Dspring-boot.run.profiles=dev
```

O backend estará disponível em: `http://localhost:8080`

4. **Verificar saúde da aplicação:**

```bash
curl http://localhost:8080/actuator/health
```

### Configuração do Frontend

1. **Navegue para o diretório frontend:**

```bash
cd frontend
```

2. **Instale as dependências:**

```bash
npm install
```

3. **Configure o ambiente:**

Edite `src/environments/environment.ts`:

```typescript
export const environment = {
  production: false,
  apiUrl: 'http://localhost:8080/api/v1'
};
```

4. **Execute o servidor de desenvolvimento:**

```bash
npm start
```

Ou:

```bash
ng serve
```

A aplicação estará disponível em: `http://localhost:4200`

5. **Build para produção:**

```bash
npm run build:prod
```

Os arquivos compilados estarão em `dist/compliance-management/`.

## 👤 Usuário Padrão

Após a inicialização do sistema, um usuário administrador padrão é criado:

- **Email**: `admin@stj.jus.br`
- **Senha**: `Admin@123` (alterar na primeira execução)
- **Role**: ADMIN

## 📡 API Documentation

A documentação interativa da API está disponível via Swagger UI:

**URL**: `http://localhost:8080/swagger-ui.html`

Principais endpoints:

- `POST /api/v1/auth/login` - Autenticação
- `GET /api/v1/norms` - Listar normas
- `POST /api/v1/norms` - Criar norma
- `GET /api/v1/obligations` - Listar obrigações
- `POST /api/v1/obligations` - Criar obrigação
- `POST /api/v1/obligations/{id}/statuses` - Submeter status
- `POST /api/v1/workflow/approve/{id}` - Aprovar status
- `GET /api/v1/audit` - Consultar auditoria

## 🔐 Segurança e Roles

### Modelo de Permissões

O sistema utiliza controle de acesso baseado em roles (RBAC):

| Role | Descrição | Permissões Principais |
|------|-----------|----------------------|
| **ADMIN** | Administrador do sistema | Acesso total, gestão de usuários, configurações |
| **COMPLIANCE** | Equipe de compliance | Gerenciar normas e obrigações, aprovar status |
| **RESPONSIBLE** | Responsável por obrigações | Submeter status e evidências para suas obrigações |
| **VIEWER** | Visualizador | Acesso somente leitura a dashboards e relatórios |

### Autenticação

- **Método**: JWT (JSON Web Tokens)
- **Expiração**: 24 horas (configurável)
- **Refresh Token**: 7 dias (configurável)
- **Armazenamento**: SessionStorage (frontend)

### Fluxo de Autenticação

```
1. Usuário envia credenciais → POST /api/v1/auth/login
2. Backend valida credenciais
3. Backend gera JWT com roles e informações do usuário
4. Frontend armazena token em sessionStorage
5. Todas as requisições subsequentes incluem: Authorization: Bearer <token>
6. Backend valida token em cada requisição
7. Se token expirado → Frontend tenta refresh → Se falhar → Redireciona para login
```

### Regras de Negócio de Segurança

- **Responsável** pode submeter status apenas para obrigações atribuídas a ele
- **Compliance** pode aprovar/rejeitar qualquer status (exceto os próprios)
- **Admin** tem acesso total, incluindo gestão de usuários e configurações
- **Viewer** não pode modificar dados, apenas visualizar

## 📂 Estrutura do Projeto

### Backend

```
backend/
├── src/
│   ├── main/
│   │   ├── java/br/jus/stj/compliance/
│   │   │   ├── config/              # Configurações Spring
│   │   │   ├── controller/          # REST Controllers
│   │   │   ├── domain/              # Entidades JPA
│   │   │   ├── dto/                 # DTOs e Mappers
│   │   │   ├── exception/           # Exceções customizadas
│   │   │   ├── repository/          # Repositories
│   │   │   ├── security/            # Segurança e JWT
│   │   │   ├── service/             # Lógica de negócio
│   │   │   └── validation/          # Validadores
│   │   └── resources/
│   │       ├── application.yml      # Configuração principal
│   │       ├── application-dev.yml  # Config desenvolvimento
│   │       ├── application-prod.yml # Config produção
│   │       └── db/migration/        # Scripts Flyway
│   └── test/                        # Testes unitários e integração
├── pom.xml
└── README.md
```

### Frontend

```
frontend/
├── src/
│   ├── app/
│   │   ├── core/                    # Serviços singleton, guards
│   │   ├── features/                # Módulos de funcionalidade
│   │   │   ├── auth/
│   │   │   ├── norms/
│   │   │   ├── obligations/
│   │   │   ├── workflow/
│   │   │   └── admin/
│   │   ├── layout/                  # Componentes de layout
│   │   ├── shared/                  # Componentes reutilizáveis
│   │   └── app-routing.module.ts
│   ├── assets/                      # Recursos estáticos
│   ├── environments/                # Configurações de ambiente
│   └── styles.scss                  # Estilos globais
├── angular.json
├── package.json
└── README.md
```

## 🧪 Testes

### Backend

**Executar todos os testes:**

```bash
mvn test
```

**Executar apenas testes unitários:**

```bash
mvn test -Dtest=*Test
```

**Executar apenas testes de integração:**

```bash
mvn test -Dtest=*IntegrationTest
```

**Relatório de cobertura (JaCoCo):**

```bash
mvn clean test jacoco:report
```

Relatório gerado em: `target/site/jacoco/index.html`

**Metas de Cobertura:**
- Cobertura geral: >70%
- Camada de serviço: >80%
- Camada de domínio: >60%

### Frontend

**Executar testes unitários:**

```bash
npm test
```

**Executar testes com cobertura:**

```bash
npm run test:coverage
```

**Executar testes E2E (Cypress):**

```bash
npm run e2e
```

## 📊 Monitoramento

### Actuator Endpoints

O Spring Boot Actuator expõe endpoints de monitoramento (apenas para ADMIN):

- `/actuator/health` - Status de saúde
- `/actuator/info` - Informações da aplicação
- `/actuator/metrics` - Métricas da aplicação

### Logs

**Localização dos logs:**
- Desenvolvimento: Console + `logs/compliance-app.log`
- Produção: `/var/log/compliance/application.log`

**Níveis de log:**
- `ERROR`: Erros críticos
- `WARN`: Avisos importantes
- `INFO`: Informações gerais
- `DEBUG`: Detalhes de debugging (apenas dev)

## 🔄 Workflow de Desenvolvimento

### Git Flow

```bash
# Feature branch
git checkout -b feature/nova-funcionalidade
git commit -m "feat: adiciona nova funcionalidade"
git push origin feature/nova-funcionalidade

# Bugfix branch
git checkout -b bugfix/corrige-erro
git commit -m "fix: corrige erro na validação"
git push origin bugfix/corrige-erro
```

### Convenção de Commits

Seguimos o padrão [Conventional Commits](https://www.conventionalcommits.org/):

- `feat:` Nova funcionalidade
- `fix:` Correção de bug
- `docs:` Documentação
- `style:` Formatação
- `refactor:` Refatoração
- `test:` Testes
- `chore:` Tarefas de build/config

### Code Review

Pull requests devem:
- [ ] Passar em todos os testes
- [ ] Manter cobertura de testes >70%
- [ ] Seguir padrões de código (Checkstyle/ESLint)
- [ ] Incluir documentação adequada
- [ ] Ser revisado por pelo menos 1 desenvolvedor

## 🚢 Deploy

### Build para Produção

**Backend:**

```bash
mvn clean package -Pprod
```

JAR gerado em: `target/compliance-management-1.0.0.jar`

**Frontend:**

```bash
npm run build:prod
```

Arquivos em: `dist/compliance-management/`

### Variáveis de Ambiente - Produção

```bash
SPRING_PROFILES_ACTIVE=prod
DB_HOST=prod-db-server.stj.jus.br
DB_NAME=compliance_prod
DB_USERNAME=compliance_user
DB_PASSWORD=<senha-segura>
JWT_SECRET=<chave-secreta-256-bits>
FILE_UPLOAD_DIR=/var/compliance/uploads
```

### Executar em Produção

```bash
java -jar -Dspring.profiles.active=prod compliance-management-1.0.0.jar
```

Ou com variáveis de ambiente externas:

```bash
java -jar compliance-management-1.0.0.jar \
  --spring.profiles.active=prod \
  --spring.datasource.url=jdbc:sqlserver://prod-server:1433;databaseName=compliance_prod
```

## 📞 Suporte

### Contatos

- **Equipe de Desenvolvimento**: dev-compliance@stj.jus.br
- **Suporte Técnico**: suporte-ti@stj.jus.br
- **Documentação**: https://docs.compliance.stj.jus.br

### Reportar Problemas

Para reportar bugs ou solicitar funcionalidades, abra uma issue no repositório:
https://github.com/stj/compliance-management/issues

## 📚 Documentação Adicional

- [Guia Funcional para Usuários](docs/GUIA_FUNCIONAL_USUARIO.md)
- [Especificações da API](http://localhost:8080/swagger-ui.html)
- [Modelo de Dados](docs/DATABASE_SCHEMA.md)

## 📝 Licença

Copyright © 2024 Superior Tribunal de Justiça - Todos os direitos reservados.

Este software é de uso interno do STJ e não pode ser distribuído ou modificado sem autorização.

## 🙏 Contribuidores

- Equipe de Desenvolvimento STJ
- Equipe de Compliance STJ
- Consultores externos

---

**Última atualização**: Janeiro 2024
**Versão**: 1.0.0

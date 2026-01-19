# Azure Architecture Diagram

## Overview
This document provides a comprehensive Azure architecture diagram for the Agentic Applications for Unified Data Foundation solution.

## Architecture Diagram

```mermaid
graph TB
    %% External Services
    User[👤 End User]
    Fabric[(Microsoft Fabric<br/>SQL Database)]

    %% Frontend Layer
    subgraph AppServices["Azure App Services"]
        Frontend["Frontend Web App<br/>(React)<br/>Docker Container"]
        Backend["Backend API<br/>(Python/C#)<br/>Docker Container"]
    end

    %% Compute Layer
    subgraph Compute["Compute & Hosting"]
        ASP["App Service Plan"]
    end

    %% Container Registry
    ACR["Azure Container Registry<br/>(ACR)<br/>Docker Images"]

    %% AI & ML Layer
    subgraph AIFoundry["Azure AI Foundry"]
        AIServices["AI Services<br/>(Cognitive Services)<br/>S0 SKU"]
        OpenAI["Azure OpenAI<br/>gpt-4o-mini<br/>Deployment"]
        AIProject["AI Foundry Project"]
    end

    %% Identity & Security
    subgraph Identity["Identity & Access"]
        MI1["Managed Identity<br/>(Main)<br/>Owner Role"]
        MI2["Managed Identity<br/>(Backend App)"]
    end

    %% Monitoring & Logging
    subgraph Monitoring["Monitoring & Observability"]
        AppInsights["Application Insights"]
        LogAnalytics["Log Analytics<br/>Workspace"]
    end

    %% User Interaction Flow
    User -->|HTTPS| Frontend
    Frontend -->|REST API| Backend

    %% Backend Dependencies
    Backend -->|Authenticate| MI2
    Backend -->|Query Data| Fabric
    Backend -->|AI Agent API| AIProject
    Backend -->|Send Telemetry| AppInsights

    %% App Service Dependencies
    Frontend -.->|Hosted on| ASP
    Backend -.->|Hosted on| ASP
    Frontend -->|Pull Image| ACR
    Backend -->|Pull Image| ACR

    %% AI Foundry Structure
    AIServices -->|Contains| AIProject
    AIServices -->|Hosts| OpenAI

    %% Identity Access
    MI1 -->|Owner Access| AIServices
    MI2 -->|AI User Role| AIServices
    MI2 -->|AI User Role| AIProject

    %% Monitoring Flow
    Frontend -->|Logs & Metrics| AppInsights
    Backend -->|Logs & Metrics| AppInsights
    AppInsights -->|Store Logs| LogAnalytics
    AIServices -->|Telemetry| AppInsights

    %% Styling
    classDef userClass fill:#4CAF50,stroke:#2E7D32,stroke-width:2px,color:#fff
    classDef appClass fill:#2196F3,stroke:#1565C0,stroke-width:2px,color:#fff
    classDef aiClass fill:#9C27B0,stroke:#6A1B9A,stroke-width:2px,color:#fff
    classDef dataClass fill:#FF9800,stroke:#E65100,stroke-width:2px,color:#fff
    classDef identityClass fill:#F44336,stroke:#C62828,stroke-width:2px,color:#fff
    classDef monitorClass fill:#00BCD4,stroke:#00838F,stroke-width:2px,color:#fff
    classDef infraClass fill:#607D8B,stroke:#37474F,stroke-width:2px,color:#fff

    class User userClass
    class Frontend,Backend appClass
    class AIServices,OpenAI,AIProject aiClass
    class Fabric dataClass
    class MI1,MI2 identityClass
    class AppInsights,LogAnalytics monitorClass
    class ASP,ACR infraClass
```

## Detailed Architecture (Alternative View)

```mermaid
graph LR
    %% Layer 1: User & External Data
    subgraph External["External Layer"]
        User[👤 User]
        Fabric[(Microsoft Fabric<br/>SQL Database)]
    end

    %% Layer 2: Frontend
    subgraph PresentationLayer["Presentation Layer"]
        WebApp["Frontend Web App<br/>React Application<br/>Docker: da-app:tag"]
    end

    %% Layer 3: Application Layer
    subgraph ApplicationLayer["Application Layer"]
        API["Backend API<br/>Python/C# Service<br/>Docker: da-api:tag"]
    end

    %% Layer 4: AI Platform
    subgraph AIPlatform["AI Platform Layer"]
        direction TB
        AIHub["AI Foundry"]
        AOAI["Azure OpenAI<br/>Model: gpt-4o-mini<br/>Capacity: 150"]
        AgentFW["Agent Framework<br/>Orchestration"]
    end

    %% Layer 5: Infrastructure
    subgraph Infrastructure["Infrastructure Layer"]
        direction TB
        ACR["Container Registry<br/>Image Storage"]
        AppPlan["App Service Plan<br/>Hosting"]
    end

    %% Layer 6: Cross-Cutting Concerns
    subgraph CrossCutting["Cross-Cutting Concerns"]
        direction TB
        Auth["Managed Identities<br/>2x User Assigned"]
        Monitor["Application Insights<br/>+ Log Analytics"]
    end

    %% Connections
    User -->|1. Access UI| WebApp
    WebApp -->|2. API Calls| API
    API -->|3. Query Data| Fabric
    API -->|4. AI Processing| AIHub
    AIHub --> AOAI
    AIHub --> AgentFW

    WebApp -.->|Hosted| AppPlan
    API -.->|Hosted| AppPlan
    WebApp -.->|Image| ACR
    API -.->|Image| ACR

    API -.->|Identity| Auth
    API -.->|Telemetry| Monitor
    WebApp -.->|Telemetry| Monitor
    AIHub -.->|Identity| Auth
```

## Component Details

### 1. **User-Facing Components**

#### Frontend Web App
- **Type**: Azure App Service (Linux)
- **Container**: `dataagentscontainerreg.azurecr.io/da-app:latest_v2`
- **Technology**: React Application
- **Configuration**:
  - `APP_API_BASE_URL`: Backend API endpoint
  - `CHAT_LANDING_TEXT`: Industry-specific landing text
  - Application Insights integration

#### Backend API
- **Type**: Azure App Service (Linux)
- **Container Options**:
  - Python: `dataagentscontainerreg.azurecr.io/da-api:latest_v2`
  - C#: `dataagentscontainerreg.azurecr.io/da-csapi:latest_v2`
- **Authentication**: User Assigned Managed Identity
- **Key Integrations**:
  - Azure OpenAI via AI Foundry
  - Fabric SQL Database
  - Application Insights

### 2. **AI Platform Components**

#### Azure AI Foundry
- **Components**:
  - AI Services Account (S0 SKU)
  - AI Foundry Project
  - OpenAI Deployments
- **Location**: Configurable (aiDeploymentsLocation parameter)
- **Features**:
  - Agent Framework orchestration
  - Multi-step reasoning
  - Tool/function calling

#### Azure OpenAI Service
- **Model**: gpt-4o-mini
- **Version**: 2024-07-18
- **Deployment Type**: GlobalStandard
- **Capacity**: 150 tokens/minute (configurable)
- **API Version**: 2025-01-01-preview

### 3. **Data Layer**

#### Microsoft Fabric SQL Database
- **Purpose**:
  - Store customer, product, and transaction data
  - Persist chat history and session context
  - Source for natural language queries
- **Connection**: Managed via connection string
- **Access**: Via Backend API using Managed Identity

### 4. **Infrastructure Components**

#### Azure Container Registry (ACR)
- **Name**: `dataagentscontainerreg`
- **Purpose**: Store Docker images for frontend and backend
- **Images**:
  - `da-app`: Frontend React application
  - `da-api`: Backend Python API
  - `da-csapi`: Backend C# API

#### App Service Plan
- **Type**: Linux-based
- **SKU**: Configurable (default: varies by workload)
- **Hosts**: Both frontend and backend App Services

### 5. **Security & Identity**

#### Managed Identities
1. **Main Managed Identity**
   - Role: Owner at Resource Group scope
   - Purpose: Administrative operations

2. **Backend App Managed Identity**
   - Roles:
     - Azure AI User (on AI Services)
     - Azure AI User (on AI Project)
   - Purpose: Service-to-service authentication

#### Role Assignments
- Backend → AI Services: Azure AI User
- Backend → AI Project: Azure AI User
- Deployer → AI Services: Azure AI User

### 6. **Monitoring & Observability**

#### Application Insights
- **Purpose**: Application performance monitoring
- **Monitors**:
  - Frontend requests and page views
  - Backend API performance
  - AI service calls
  - Custom telemetry

#### Log Analytics Workspace
- **Retention**: 30 days
- **SKU**: PerGB2018
- **Integration**: Feeds Application Insights
- **Option**: Can use existing workspace

## Data Flow

### 1. User Query Flow
```
User → Frontend → Backend API → AI Foundry → Azure OpenAI
                           ↓
                    Fabric SQL Database
                           ↓
                    ← Results & Insights ←
```

### 2. Authentication Flow
```
Backend API → Managed Identity → Azure AI Services
                              → AI Foundry Project
                              → Fabric SQL Database
```

### 3. Monitoring Flow
```
All Components → Application Insights → Log Analytics Workspace
```

## Network Architecture

### Public Endpoints
- Frontend Web App: Public HTTPS endpoint
- Backend API: Public HTTPS endpoint (called by frontend)
- AI Services: Public endpoint (accessed via Managed Identity)

### Internal Communication
- Backend ↔ AI Services: Managed Identity authentication
- Backend ↔ Fabric SQL: Connection string with Managed Identity
- Apps ↔ Container Registry: Pull images during deployment

## Configuration Parameters

### Required Parameters
- `environmentName`: Unique prefix (3-20 characters)
- `backendRuntimeStack`: python | dotnet
- `usecase`: Retail-sales-analysis | Insurance-improve-customer-meetings
- `aiDeploymentsLocation`: Azure region for AI resources
- `secondaryLocation`: Secondary region for databases

### Optional Parameters
- `existingLogAnalyticsWorkspaceId`: Reuse existing workspace
- `azureExistingAIProjectResourceId`: Use existing AI project
- `gptModelName`: Default gpt-4o-mini
- `gptDeploymentCapacity`: Default 150
- `deploymentType`: Standard | GlobalStandard

## Resource Naming Convention

All resources use abbreviated names from `abbreviations.json`:
- AI Services: `ais-{solutionPrefix}`
- AI Project: `aiproj-{solutionPrefix}`
- App Service Plan: `asp-{solutionPrefix}`
- Backend API: `api-{solutionPrefix}`
- Frontend: `app-{solutionPrefix}`
- Managed Identity: `mi-{solutionPrefix}`
- Log Analytics: `law-{solutionPrefix}`
- Application Insights: `appi-{solutionPrefix}`

Where `solutionPrefix = da{12-digit-unique-id}`

## Deployment Regions

### Recommended Regions
All services must be available in the selected region:
- East US
- East US 2
- Australia East
- UK South
- France Central

### Multi-Region Setup
- **Primary Region**: All compute and AI resources
- **Secondary Region** (optional): Databases and redundancy

## Security Considerations

### Authentication
- No local auth enabled on AI Services (Managed Identity only)
- Managed Identity for all service-to-service communication
- No hardcoded credentials

### Network Security
- Public network access enabled (can be restricted)
- Network ACLs configurable
- HTTPS enforced for all endpoints

### Data Protection
- Application Insights: Public ingestion, private query
- Log Analytics: Configurable retention (default 30 days)
- Fabric SQL: Connection via secure connection string

## Cost Optimization

### Free Tier Resources
- Microsoft Foundry: Free tier available

### Pay-per-Use Resources
- Azure OpenAI: Token-based pricing
- Application Insights: Data ingestion volume
- Log Analytics: Data volume (30-day retention)

### Fixed-Cost Resources
- Azure Container Registry: Per registry per day (Basic tier)
- App Service Plan: Monthly fixed cost
- Fabric SQL: F2 capacity minimum

## Commented/Optional Components

The following components are defined in Bicep but currently commented out:

### Azure Key Vault
- Purpose: Store secrets and connection strings
- Integration: Would store OpenAI keys, SQL connection strings
- Status: Managed Identity preferred over Key Vault

### Azure Cosmos DB
- Purpose: Chat history and conversation storage
- Container: conversations
- Database: db_conversation_history
- Status: Can be enabled for chat history persistence

### Azure SQL Database
- Purpose: Alternative to Fabric SQL
- Features: Full T-SQL support
- Status: Fabric SQL preferred

### Azure AI Search
- Purpose: Vector search and RAG capabilities
- SKU: Basic tier
- Status: Not required for current implementation

## Integration Points

### Microsoft Fabric Integration
- **Connection**: Via connection string
- **Authentication**: Managed Identity
- **Purpose**:
  - Data source for AI queries
  - Chat history storage
  - Session context persistence

### Agent Framework Integration
- **Orchestration**: Multi-step reasoning
- **Tool Calling**: Dynamic function execution
- **Context Management**: Session and conversation tracking

### Application Insights Integration
- **Frontend**: Page views, user interactions
- **Backend**: API performance, dependencies
- **AI Services**: Model calls, token usage

## Scalability Considerations

### Horizontal Scaling
- App Service Plan: Scale out web apps
- Azure OpenAI: Increase deployment capacity
- Fabric SQL: F-series capacity scaling

### Vertical Scaling
- App Service Plan: Upgrade SKU
- Azure OpenAI: Increase token quota
- Fabric SQL: Higher capacity tier

## Disaster Recovery

### Backup Strategy
- Fabric SQL: Built-in Fabric redundancy
- Container Images: ACR geo-replication (optional)
- Configuration: Infrastructure as Code (Bicep)

### High Availability
- App Services: Multi-instance deployment
- Azure OpenAI: GlobalStandard deployment type
- AI Foundry: Built-in Azure SLA

## Environment Variables

### Backend Configuration
```
AZURE_OPENAI_DEPLOYMENT_MODEL: gpt-4o-mini
AZURE_OPENAI_ENDPOINT: https://{aiservices}.openai.azure.com/
AZURE_OPENAI_API_VERSION: 2025-01-01-preview
AZURE_AI_AGENT_ENDPOINT: https://{aiservices}.services.ai.azure.com/api/projects/{project}
AZURE_AI_AGENT_API_VERSION: 2025-05-01
AZURE_AI_AGENT_MODEL_DEPLOYMENT_NAME: gpt-4o-mini
API_UID: {backend-managed-identity-client-id}
USE_AI_PROJECT_CLIENT: True
USE_CHAT_HISTORY_ENABLED: True
FABRIC_SQL_DATABASE: {database-name}
FABRIC_SQL_SERVER: {server-name}
FABRIC_SQL_CONNECTION_STRING: {connection-string}
APPLICATIONINSIGHTS_CONNECTION_STRING: {app-insights-connection}
```

### Frontend Configuration
```
APP_API_BASE_URL: https://{backend-app}.azurewebsites.net
CHAT_LANDING_TEXT: {industry-specific-text}
APPINSIGHTS_INSTRUMENTATIONKEY: {instrumentation-key}
```

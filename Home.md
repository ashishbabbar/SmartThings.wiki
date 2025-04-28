graph TD
    subgraph User Interfaces & Tools
        ACP[Azure Copilot Interface]
        VSC[VS Code Extension (+ GitHub Copilot)]
    end

    subgraph AI-Powered Azure Migrate Backend
        CL[Copilot Layer/Adapter]
        AIO[AI Orchestration Engine (LLM-based)]
        AF[Agent Framework & Registry]
        KBS[Knowledge Base & State Mgmt (Graph DB, Cosmos DB, AI Search, Data Lake)]
        EC[Execution Connectors/Adapters]
    end

    subgraph Specialized Agents (Pluggable Microservices/Functions)
        DA[Discovery Agents (VMware, Hyper-V, Physical, Cloud Inventory)]
        AA[Assessment Agents (Cost, Readiness, Dependency, Security Baseline)]
        PA[Planning Agents (Strategy Recommendation, Target Architecture)]
        MA[Migration Agents (Server Mig, DB Mig, VDI Mig, App Service Mig)]
        ModA[Modernization Agents (AKS, App Service, Functions, Data AI/ML)]
        OptA[Optimization Agents (Cost, Performance, FinOps)]
        SecA[Security Agents (Defender Integration, NSG/Firewall Rules, IAM)]
        ResA[Resiliency Agents (ASR Config, Backup Policy, Well-Architected Review)]
        WLA[Workload-Specific Agents (SAP, SQL Server, Oracle, Mainframe)]
    end

    subgraph Azure Platform & External Services
        AzMig[Azure Migrate Core APIs]
        ARM[Azure Resource Manager]
        AzAdv[Azure Advisor]
        AzCost[Azure Cost Management]
        AzSec[Microsoft Defender for Cloud]
        AzData[Azure Data Services (SQL, Cosmos, etc.)]
        AzPaaS[Azure PaaS (App Service, AKS, Functions)]
        AzOpenAI[Azure OpenAI Service]
        AzAISearch[Azure AI Search]
        AzMonitor[Azure Monitor (Logs, Metrics)]
        GitHub[GitHub APIs]
        Others[Third-Party Tools/APIs]
    end

    %% Connections
    ACP --> CL
    VSC --> CL
    CL <--> AIO

    AIO <--> KBS
    AIO <--> AF

    AF -->|Invoke| DA & AA & PA & MA & ModA & OptA & SecA & ResA & WLA
    DA & AA & PA & MA & ModA & OptA & SecA & ResA & WLA -->|Register/Results| AF

    AIO -->|Execute Task| EC
    EC -->|Call API| AzMig & ARM & AzAdv & AzCost & AzSec & AzData & AzPaaS & AzMonitor & GitHub & Others
    EC -->|Update State| KBS
    KBS -->|Provide Context| AIO & AF

    AIO -->|Leverage LLM| AzOpenAI
    AIO -->|Retrieve Info (RAG)| AzAISearch
    KBS -->|Store/Index Data| AzAISearch & Cosmos DB & Data Lake
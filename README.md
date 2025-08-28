```mermaid
graph TD
    subgraph "G. Human Interfaces & Personas"
        direction LR
        subgraph "External Personas"
            RC("Retail Customer"); BC("Business Client (CFO, Treasurer)"); HNWI("High Net Worth Client"); INV("Investor"); REG("Regulator / Auditor");
        end
        subgraph "Internal Personas"
            FO("Front Office<br/>(Relationship Manager, Advisor, Teller, Sales, Service Agent)"); 
            MO("Middle Office<br/>(Risk, Compliance, Credit Analyst, Underwriter)"); 
            Corp_Func("Corporate Functions<br/>(Finance, HR, Marketing, Legal, Vendor Mgmt)"); 
            Exec("Executive Management"); 
            DevOps("DevSecOps / SRE Team");
        end
        subgraph "Access Channels / Human Interfaces"
            HI_App("Digital Banking<br/>(Mobile App & Website)"); 
            HI_Portal("Secure Web Portals<br/>(Treasury, Wealth, Lending)"); 
            HI_Workstation("Internal Workstation<br/>(CRM, GUI, Browser)"); 
            HI_Dash("Dashboards and Reporting<br/>(PowerBI)");
        end
    end

    subgraph "F. External Ecosystem (Third-Party APIs & Data Feeds)"
        Payments["Payment Networks<br/>(ACH, SWIFT, Visa)"]; 
        MarketData["Market Data Feeds<br/>(Bloomberg, Moodys)"]; 
        CreditRisk["Credit & Risk Data<br/>(FICO, D&B, OFAC Lists)"];
        Fintech["Fintech & Open Banking<br/>(Plaid, Aggregators)"];
        CoreProcessor["Core Processor Partners<br/>(FIS, Jack Henry)"];
    end

    subgraph "D. Business Capabilities & Application Layer"
        AGW["API Gateway & Integration Layer<br/>(MuleSoft)"]
        FTGW["Managed File Transfer Gateway<br/>(Control-M)"]
        SM("Service Mesh<br/>")
        
        subgraph "Domain-Aligned Platforms (Systems of Engagement & Record)"
            P_Onboard["Customer Onboarding & Servicing"]
            P_Lend["Lending Origination & Underwriting"]
            P_Pay["Payments & Treasury Platform"]
            P_Wealth["Wealth & Asset Management Platform"]
            P_Analytics["Data Analytics & Risk Modeling"]
            P_Core["Banking Core<br/>(FIS: System of Record for Deposits/Loans)"]
        end
    end
subgraph "Infrastructure"
    subgraph "C. Central Control & Management Plane"
        Pipeline["DevSecOps Pipeline<br/>(CI/CD: GitHub, ADO)"];
        IaC_Mgmt["IaC & Config Mgmt<br/>(Terraform)"];
        Unified_Obs["Unified Observability & Cost Mgmt<br/>(Dynatrace, Splunk, Apptio?)"];
    end

    subgraph "E. Hybrid Infrastructure Layer"
        direction LR
        subgraph "Public Cloud Tenants"
            CloudA["Cloud Tenant A (Prod)<br/>(VPC, Subnets, IAM)"]
            CloudB["Cloud Tenant B (DR/Multi-Region)<br/>(VNet, Subnets, IAM)"]
        end
        subgraph "On-Premise"
            OnPrem_DC["On-Premise Data Center<br/>(Mainframe/Midrange, VMware, SAN/NAS)"]
        end
        SecureFabric["Secure Network Fabric<br/>(SD-WAN, Direct Connect, ExpressRoute)"];
    end
end
    subgraph "H. Corporate Enterprise Systems SaaS"
        CRM_Suite["CRM Suite<br/>Salesforce Marketing / Sales / Service Cloud"];
        ERP_Finance["ERP and Finance<br/>Oracle: GL, AP, AR"]; 
        HRIS["HRIS<br/>ADP HR, Payroll, Recruiting"];
        LMS["Learning Management (LMS)"]; 
        GRC_Platform["GRC Platform<br/>(Archer)"];
        ITSM["ITSM<br/>ServiceNow"];
    end

    
    %% --- Top-Level Interactions & Flows ---
    RC --> HI_App; BC & HNWI --> HI_Portal; HI_App & HI_Portal --> AGW;
    FO & MO & Corp_Func --> HI_Workstation;
    HI_Workstation -- "Accesses Custom Apps via" --> AGW;
    HI_Workstation -- "Accesses SaaS Apps Directly (SSO)" --> H_CorpSys;
    Exec --> HI_Dash -- "is powered by" --> P_Analytics;
    DevOps --> Pipeline & IaC_Mgmt & Unified_Obs;

    %% --- Integration Patterns ---
    H_CorpSys <--> |API-led Connectivity| AGW;
    Fintech & CreditRisk & MarketData -.-> AGW;
    Payments & CoreProcessor -.-> FTGW;

    %% --- Internal Architecture Flow ---
    AGW --> SM;
    SM --> P_Onboard & P_Lend & P_Pay & P_Wealth;
    P_Pay -.-> |Governed Outbound API Calls| AGW;

    P_Onboard & P_Lend & P_Pay -- "Create/Update Records in" --> P_Core;
    P_Analytics & P_Wealth -- "Read/Replicate Data from" --> P_Core;
    
    %% --- Control Plane to Infrastructure Flow ---
    Pipeline --> IaC_Mgmt;
    IaC_Mgmt -- "Provisions & Configures" --> CloudA & CloudB & OnPrem_DC;
    P_Onboard & P_Lend & P_Pay & P_Wealth & P_Analytics -- "runs on" --> CloudA & CloudB;
    P_Core & FTGW -- "runs on" --> OnPrem_DC;
    SecureFabric -- "connects" --> CloudA & CloudB & OnPrem_DC;

    classDef corporate fill:#d9ead3,stroke:#333,stroke-width:2px;
    classDef infra fill:#f8cecc,stroke:#333,stroke-width:2px;
    classDef control fill:#dae8fc,stroke:#333,stroke-width:2px;
    class H_CorpSys,GRC_Platform,ITSM corporate;
    class E_HybridInfrastructure,SecureFabric infra;
    class C_ControlPlane,Pipeline,IaC_Mgmt,Unified_Obs control;

# orders-ecosystem
Projects about ecosystem orders

# Folders 

orders-ecosystem/
├── README.md
├── docs/adr/                 # arch decisions
├── src/
│   ├── Orders.Api/           # ASP.NET Core (controllers)
│   ├── Orders.Application/
│   ├── Orders.Domain/
│   ├── Orders.Infrastructure/   # EF Core, Service Bus, Outbox
│   └── Orders.Worker/        # consumers
├── tests/
│   ├── Orders.UnitTests/
│   └── Orders.IntegrationTests/
├── database/                 # scripts and seed (migrations lives with EF)
├── infra/bicep/              # main.bicep, modules, parameters by env
├── pipelines/                # YAML e reusable templates 
├── apps/                     # front-ends 
│   ├── web-react/
│   └── mobile-flutter/
├── docker-compose.yml        # SQL Server, Azurite, etc. running locally
├── .gitignore
└── Orders.sln
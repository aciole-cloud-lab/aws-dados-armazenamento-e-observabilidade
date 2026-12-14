# aws-dados-armazenamento-e-observabilidade
# AWS — Dados, Armazenamento e Observabilidade

Repositório de laboratórios práticos da formação **AWS re/Start** voltado a resiliência, bancos de dados gerenciados, monitoramento de infraestrutura e rotinas de armazenamento/backup.

## 🎯 Objetivos e Competências Demonstradas

* **Alta Disponibilidade e DNS:** Configuração de políticas de roteamento e *failover* com **Amazon Route 53**.
* **Banco de Dados Relacional:** Provisionamento e acesso a banco de dados gerenciado com **Amazon RDS**.
* **Observabilidade e Monitoramento:** Coleta de métricas e logs do sistema operacional com **Amazon CloudWatch Agent**, **AWS Systems Manager (Run Command / Parameter Store)**, filtros de métricas, alarmes e conformidade com **AWS Config**.
* **Armazenamento e Backup (Complementares):** Operações de *snapshots* de volumes EBS, retenção/automação e governança/sincronização com **Amazon S3** e alertas via **Amazon SNS**.

## 📁 Estrutura do Repositório

```text
aws-dados-armazenamento-e-observabilidade/
├── README.md
├── 01-route53-dns-failover-e-resiliencia/
│   └── README.md
├── 02-rds-banco-relacional-gerenciado/
│   └── README.md
├── 03-observabilidade-cloudwatch-agent-ssm/
│   └── README.md
└── complementares/
    ├── backup-snapshots-ebs-e-s3/
    │   └── README.md
    └── alertas-cloudwatch-e-sns/
        └── README.md

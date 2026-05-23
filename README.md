# Otimização de Infraestrutura e Custos na AWS - Abstergo Industries

## Descrição do Projeto
Este repositório contém a documentação, relatórios de implementação e propostas de arquitetura para a modernização e otimização da infraestrutura em nuvem da **Abstergo Industries**. O objetivo principal é elencar e aplicar serviços da AWS que garantam a redução imediata de custos operacionais, mantendo a alta disponibilidade, segurança e performance dos sistemas.

## Tecnologias e Serviços AWS Abordados
A infraestrutura proposta baseia-se nos seguintes pilares e serviços gerenciados:

* **Networking e Segurança:**
  * **Amazon VPC:** Isolamento de recursos com sub-redes públicas e privadas, utilizando *Internet Gateways* e *Virtual Private Gateways* para tráfego seguro.
  * **Security Groups & Network ACLs:** Controle de tráfego granular em nível de instância (EC2) e em nível de sub-rede, respectivamente.
  * **AWS Direct Connect:** Conexão dedicada de fibra óptica do datacenter corporativo direto para a nuvem.
* **Armazenamento Otimizado:**
  * **Amazon S3:** Gestão de objetos focada em custo-benefício (ex: uso do *S3 Intelligent-Tiering* para padrões de acesso desconhecidos).
  * **Amazon EBS:** Volumes otimizados para o cenário correto (ex: HDD otimizado para throughput em data warehouses).
  * **Amazon EFS:** Compartilhamento de sistema de arquivos elástico e escalável.
* **Bancos de Dados de Alta Performance:**
  * **Amazon Aurora:** Solução relacional com patches automatizados, redundância e failover.
  * **Amazon DynamoDB:** Estrutura NoSQL ágil (tabelas, itens e atributos) turbinada com *DAX (DynamoDB Accelerator)* para cache de consultas.

## Estrutura do Repositório
```text
├── docs/
│   └── relatorio_implementacao_aws.md   # Relatório oficial detalhando a implementação
├── diagramas/                           # Arquivos de topologia de rede e arquitetura
├── anexos/                              # Planilhas de custos e manuais complementares
└── README.md

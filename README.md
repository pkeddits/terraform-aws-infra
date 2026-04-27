# ⚙️ Terraform AWS Infra

> Infraestrutura completa na AWS provisionada como código — reproduzível, versionada e destruível com um comando.

## 📌 Objetivo

Recriar toda a infraestrutura do projeto [aws-cloud-deploy](https://github.com/pkeddits/aws-cloud-deploy) usando Terraform (IaC), eliminando configuração manual e garantindo que o ambiente possa ser recriado de forma idêntica em qualquer conta AWS.

## 🛠️ Stack

- Terraform (HashiCorp)
- Amazon Web Services (AWS)
  - EC2
  - S3
  - VPC
  - IAM
  - Security Groups

## 📁 Estrutura do Projeto

```
terraform-aws-infra/
├── main.tf           # Recursos principais
├── variables.tf      # Variáveis configuráveis
├── outputs.tf        # IPs e URLs gerados
├── providers.tf      # Configuração do provider AWS
└── README.md
```

## 🚀 Como usar

```bash
# Configure suas credenciais AWS
aws configure

# Inicializa o Terraform
terraform init

# Visualiza o que será criado
terraform plan

# Aplica a infraestrutura
terraform apply

# Destrói tudo (evita custos)
terraform destroy
```

## 🏗️ O que é provisionado

- [ ] VPC com subnets pública e privada
- [ ] Internet Gateway e Route Tables
- [ ] EC2 com user-data instalando Nginx automaticamente
- [ ] S3 bucket para assets
- [ ] IAM role com policy de least privilege
- [ ] Security Groups restritivos

## 📤 Outputs

Após o `terraform apply`, os seguintes valores são exibidos automaticamente:

- IP público da instância EC2
- URL da aplicação
- Nome do bucket S3

## 📸 Screenshots

> _Em breve_

## 📚 Aprendizados

> _Em breve_

## 🔗 Relacionado

- [aws-cloud-deploy](https://github.com/pkeddits/aws-cloud-deploy)
- [linux-server-lab](https://github.com/pkeddits/linux-server-lab)

---

> 📍 Parte do roadmap de estudos em Cloud · Cybersecurity · Infraestrutura — 2026

# ☁️ AWS CloudFormation — Primeira Stack

> Documentação da primeira implementação prática com AWS CloudFormation.  
> Anotações, insights e aprendizados adquiridos durante o processo.

---

## 📋 Índice

- [O que é CloudFormation?](#o-que-é-cloudformation)
- [Conceitos Fundamentais](#conceitos-fundamentais)
- [Pré-requisitos](#pré-requisitos)
- [Estrutura do Projeto](#estrutura-do-projeto)
- [O Template](#o-template)
- [Deploy da Stack](#deploy-da-stack)
- [Verificando os Recursos](#verificando-os-recursos)
- [Limpeza (Cleanup)](#limpeza-cleanup)
- [Insights e Aprendizados](#insights-e-aprendizados)
- [Erros Comuns e Como Resolver](#erros-comuns-e-como-resolver)
- [Referências](#referências)

---

## O que é CloudFormation?

AWS CloudFormation é o serviço de **Infraestrutura como Código (IaC)** da AWS.  
Em vez de criar recursos manualmente pelo Console, você descreve o que quer em um arquivo (template) e a AWS provisiona tudo automaticamente.

**Por que usar?**
- ✅ Infraestrutura **reproduzível** e **versionável** (via Git)
- ✅ Evita erros de configuração manual
- ✅ Facilita criação de ambientes idênticos (dev, staging, prod)
- ✅ **Rollback automático** em caso de falha

---

## Conceitos Fundamentais

| Conceito | Descrição |
|---|---|
| **Template** | Arquivo YAML ou JSON que descreve os recursos a serem criados |
| **Stack** | Conjunto de recursos AWS criados a partir de um template |
| **Resource** | Cada serviço AWS declarado no template (EC2, S3, VPC...) |
| **Parameter** | Variável de entrada para tornar o template reutilizável |
| **Output** | Valor exportado pela stack (ex: ARN, URL, ID de recurso) |
| **Drift** | Diferença entre o estado real do recurso e o que está no template |

> 💡 **Insight:** Pense no template como uma "receita" e na stack como o "prato pronto". A mesma receita pode gerar pratos idênticos quantas vezes quiser.

---

## Pré-requisitos

- Conta AWS ativa
- [AWS CLI](https://docs.aws.amazon.com/cli/latest/userguide/install-cliv2.html) instalado e configurado
- Permissões IAM suficientes para criar os recursos do template

### Configurando o AWS CLI

```bash
aws configure
```

Serão solicitados:
- `AWS Access Key ID`
- `AWS Secret Access Key`
- `Default region name` (ex: `us-east-1`)
- `Default output format` (ex: `json`)

Verifique se está funcionando:

```bash
aws sts get-caller-identity
```

---

## Estrutura do Projeto

```
cloudformation-primeiro-projeto/
├── template.yaml       # Template principal da stack
└── README.md           # Esta documentação
```

---

## O Template

Este template cria um **bucket S3** simples — recurso ideal para o primeiro contato por ser direto e sem dependências complexas.

**`template.yaml`**

```yaml
AWSTemplateFormatVersion: "2010-09-09"

Description: >
  Minha primeira Stack com AWS CloudFormation.
  Cria um bucket S3 com configurações básicas de segurança.

# -----------------------------------------------------------
# PARAMETERS — variáveis de entrada para reutilizar o template
# -----------------------------------------------------------
Parameters:
  NomeDoBucket:
    Type: String
    Description: Nome único global para o bucket S3
    MinLength: 3
    MaxLength: 63

  Ambiente:
    Type: String
    Description: Ambiente de deploy
    Default: dev
    AllowedValues:
      - dev
      - staging
      - prod

# -----------------------------------------------------------
# RESOURCES — recursos que serão criados na AWS
# -----------------------------------------------------------
Resources:
  MeuPrimeiroBucket:
    Type: AWS::S3::Bucket
    Properties:
      BucketName: !Sub "${NomeDoBucket}-${Ambiente}"
      # Bloqueia todo acesso público ao bucket
      PublicAccessBlockConfiguration:
        BlockPublicAcls: true
        BlockPublicPolicy: true
        IgnorePublicAcls: true
        RestrictPublicBuckets: true
      # Habilita versionamento dos objetos
      VersioningConfiguration:
        Status: Enabled
      Tags:
        - Key: Projeto
          Value: primeiro-cloudformation
        - Key: Ambiente
          Value: !Ref Ambiente

# -----------------------------------------------------------
# OUTPUTS — valores exportados após criação da stack
# -----------------------------------------------------------
Outputs:
  NomeDoBucketCriado:
    Description: Nome do bucket S3 criado
    Value: !Ref MeuPrimeiroBucket

  ArndoBucket:
    Description: ARN do bucket S3 criado
    Value: !GetAtt MeuPrimeiroBucket.Arn
```

### Funções intrínsecas usadas

| Função | O que faz |
|---|---|
| `!Sub` | Substitui variáveis em uma string (`${Variavel}`) |
| `!Ref` | Referencia o valor de um parâmetro ou recurso |
| `!GetAtt` | Obtém um atributo específico de um recurso (ex: ARN) |

---

## Deploy da Stack

### Via AWS CLI

```bash
aws cloudformation create-stack \
  --stack-name minha-primeira-stack \
  --template-body file://template.yaml \
  --parameters \
      ParameterKey=NomeDoBucket,ParameterValue=meu-bucket-unico-123 \
      ParameterKey=Ambiente,ParameterValue=dev
```

### Acompanhando o status

```bash
aws cloudformation describe-stacks \
  --stack-name minha-primeira-stack \
  --query "Stacks[0].StackStatus"
```

Os status possíveis durante a criação:

```
CREATE_IN_PROGRESS  →  CREATE_COMPLETE
                    ↘  ROLLBACK_IN_PROGRESS  →  ROLLBACK_COMPLETE
```

### Atualizando a Stack

Após alterar o template, use `update-stack` em vez de recriar:

```bash
aws cloudformation update-stack \
  --stack-name minha-primeira-stack \
  --template-body file://template.yaml \
  --parameters \
      ParameterKey=NomeDoBucket,ParameterValue=meu-bucket-unico-123 \
      ParameterKey=Ambiente,ParameterValue=dev
```

> 💡 **Insight:** O CloudFormation calcula o **diff** entre o template atual e o novo, alterando apenas o que mudou — sem recriar recursos desnecessariamente.

---

## Verificando os Recursos

### Listar outputs da stack

```bash
aws cloudformation describe-stacks \
  --stack-name minha-primeira-stack \
  --query "Stacks[0].Outputs"
```

### Confirmar que o bucket foi criado

```bash
aws s3 ls | grep meu-bucket
```

---

## Limpeza (Cleanup)

> ⚠️ Ao deletar a stack, **todos os recursos criados por ela são removidos** automaticamente.

```bash
aws cloudformation delete-stack \
  --stack-name minha-primeira-stack
```

> 💡 **Atenção:** Buckets S3 com objetos dentro **não podem ser deletados** pela stack. Esvazie o bucket antes, ou adicione a propriedade `DeletionPolicy: Retain` no recurso para preservá-lo.

---

## Insights e Aprendizados

### 1. YAML é sensível à indentação
Erros de espaçamento causam falhas silenciosas ou mensagens confusas. Use um linter de YAML antes do deploy.

### 2. Nomes de bucket S3 são globais
O nome precisa ser único em toda a AWS, não só na sua conta. Usar sufixos como `-dev`, `-123` ou o ID da conta ajuda a evitar conflitos.

### 3. O Console é seu aliado durante o aprendizado
Mesmo usando CLI, acompanhe os eventos no Console em:  
**CloudFormation → Stacks → [sua stack] → Aba "Events"**  
Os erros aparecem com mensagens mais descritivas do que no terminal.

### 4. Sempre use Parameters em vez de valores fixos
Hardcodar nomes e IDs no template quebra a reusabilidade. Parameters tornam o mesmo template utilizável em qualquer conta ou ambiente.

### 5. Outputs são a "interface" da sua stack
Outros sistemas, stacks ou scripts devem consumir recursos via Outputs — nunca hardcodando o ARN ou nome diretamente.

### 6. DeletionPolicy merece atenção desde o início
Por padrão, ao deletar a stack, os recursos são deletados. Para dados importantes (S3, RDS), adicione:
```yaml
DeletionPolicy: Retain  # mantém o recurso mesmo após deletar a stack
```

---

## Erros Comuns e Como Resolver

| Erro | Causa Provável | Solução |
|---|---|---|
| `ROLLBACK_COMPLETE` | Falha durante criação | Ver aba "Events" no Console para o erro real |
| `AlreadyExistsException` | Recurso com mesmo nome já existe | Trocar o nome no parâmetro ou deletar o recurso existente |
| `ValidationError` | Template com sintaxe inválida | Validar com `aws cloudformation validate-template` |
| Bucket não deleta com a stack | Bucket contém objetos | Esvaziar o bucket antes de deletar a stack |

### Validando o template antes do deploy

```bash
aws cloudformation validate-template \
  --template-body file://template.yaml
```

---

## Referências

- [Documentação oficial — AWS CloudFormation](https://docs.aws.amazon.com/cloudformation/)
- [Referência de tipos de recursos](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-template-resource-type-ref.html)
- [Funções intrínsecas](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/intrinsic-function-reference.html)
- [AWS CloudFormation Best Practices](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/best-practices.html)

---

<p align="center">
  Feito durante o aprendizado prático de AWS CloudFormation 🚀
</p>

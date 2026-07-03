# Executando Tarefas Automatizadas com Lambda Function e S3

## Descrição

Este repositório foi desenvolvido como parte do desafio da DIO com o objetivo de praticar a criação de tarefas automatizadas utilizando serviços da AWS.

Durante o laboratório foi utilizado o **LocalStack** para simular um ambiente AWS localmente, permitindo criar e testar serviços como **Amazon S3**, **AWS Lambda** e **Amazon DynamoDB** sem a necessidade de utilizar recursos reais na nuvem.

---

# Objetivos do Desafio

- Conhecer o funcionamento do AWS Lambda.
- Criar um bucket no Amazon S3.
- Automatizar tarefas através de eventos.
- Armazenar informações utilizando o Amazon DynamoDB.
- Utilizar o LocalStack para desenvolvimento local.
- Documentar a experiência utilizando GitHub.

---

# Tecnologias Utilizadas

- Docker
- LocalStack
- AWS CLI
- Amazon S3
- AWS Lambda
- Amazon DynamoDB
- Python
- Git
- GitHub

---

# Arquitetura

```
                Upload de Arquivo
                       │
                       ▼
                Amazon S3 Bucket
                       │
            Evento ObjectCreated
                       │
                       ▼
               AWS Lambda Function
                       │
             Processamento do Arquivo
                       │
                       ▼
              Amazon DynamoDB
```

---

# LocalStack

O LocalStack permite executar vários serviços da AWS localmente.

Durante o laboratório ele foi utilizado para criar um ambiente de testes sem utilizar uma conta AWS, facilitando o desenvolvimento e reduzindo custos.

---

# Amazon S3

O Amazon S3 foi utilizado para armazenar os arquivos enviados durante os testes.

Sempre que um novo arquivo era enviado ao bucket, um evento era disparado automaticamente para executar a função Lambda.

---

# AWS Lambda

O AWS Lambda é um serviço serverless que executa código sob demanda.

Neste desafio, a função Lambda foi responsável por processar os eventos gerados pelo bucket S3.

---

# Amazon DynamoDB

O DynamoDB é um banco de dados NoSQL totalmente gerenciado pela AWS.

Após o processamento realizado pela função Lambda, as informações eram gravadas em uma tabela DynamoDB.

---

# Fluxo da Aplicação

1. Criar o ambiente utilizando o LocalStack.
2. Criar o bucket no Amazon S3.
3. Criar a tabela no DynamoDB.
4. Criar a função Lambda.
5. Configurar o gatilho do S3.
6. Fazer o upload de um arquivo.
7. A Lambda é executada automaticamente.
8. Os dados são armazenados no DynamoDB.

---

# Aprendizados

Durante este laboratório pude entender melhor como funciona uma arquitetura serverless utilizando os principais serviços da AWS.

Também aprendi a utilizar o LocalStack para criar um ambiente local de desenvolvimento, facilitando os testes sem consumir recursos da nuvem.

Além disso, foi possível compreender como os serviços S3, Lambda e DynamoDB podem trabalhar em conjunto para automatizar tarefas.

---

# Conclusão

Este desafio foi importante para reforçar conceitos de computação serverless e integração entre serviços da AWS.

Com ele foi possível entender como eventos do Amazon S3 podem acionar funções Lambda automaticamente e como armazenar os resultados utilizando o Amazon DynamoDB, tudo isso utilizando o LocalStack para desenvolvimento local.

---

# Referências

- https://docs.aws.amazon.com/pt_br/lambda/
- https://docs.aws.amazon.com/pt_br/s3/
- https://docs.aws.amazon.com/pt_br/dynamodb/
- https://docs.localstack.cloud/

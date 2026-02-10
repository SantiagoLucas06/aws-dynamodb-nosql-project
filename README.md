# aws-dynamodb-nosql-project
Usando banco de dados NoSQL DynamoDB

- Projeto AWS DynamoDB – Primeiro Banco de Dados NoSQL
- Visão Geral

Este projeto demonstra a criação e manipulação de um banco de dados NoSQL utilizando Amazon DynamoDB, com foco em boas práticas de modelagem, uso correto de chaves primárias e validação de atributos. O laboratório faz parte do aprendizado prático em Cloud Computing e AWS.

O objetivo principal foi criar um item em uma tabela DynamoDB contendo um UserID exclusivo e um atributo numérico chamado rating, garantindo compatibilidade total com os critérios de validação do serviço.

- Tecnologias Utilizadas

AWS DynamoDB (NoSQL)

AWS Management Console

Conceitos de Cloud Computing

Modelagem de dados NoSQL

- Objetivos do Projeto

Criar uma tabela DynamoDB chamada UserVideoHistory

Inserir um item com:

userid (String – chave de partição)

rating (Number)

Validar o item utilizando o mecanismo automático do laboratório

Compreender o funcionamento de buscas por chave primária no DynamoDB

- Estrutura da Tabela
Atributo	Tipo	Descrição
userid	String	Identificador único do usuário (Partition Key)
rating	Number	Classificação numérica associada ao usuário

Outros atributos podem existir, mas não são obrigatórios para a validação do projeto.

- Principais Aprendizados

O DynamoDB é case-sensitive para nomes de tabelas e atributos

O validador não cria dados — ele apenas consulta itens existentes

A importância de alinhar exatamente os valores da Partition Key entre o item criado e o processo de validação

Diferença prática entre atributos e valores dentro de um item NoSQL

- Resultado Final

✔ Item criado com sucesso na tabela UserVideoHistory
✔ Atributo rating reconhecido como Number
✔ Validação concluída com êxito no laboratório
✔ Conhecimento aplicável a cenários reais de aplicações escaláveis

- Possíveis Evoluções

Adicionar Sort Key para histórico de vídeos

Implementar índices secundários (GSI)

Integração com AWS Lambda

Consumo via API Gateway

- Autor
Lucas Santiago da Silva

- Projeto desenvolvido para fins educacionais e de portfólio profissional em Cloud Computing (AWS).

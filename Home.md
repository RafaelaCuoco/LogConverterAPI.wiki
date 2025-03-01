
**LogConverterAPI Wiki**
========================

Bem-vindo à Wiki oficial do **LogConverterAPI** ! Aqui você encontrará toda a documentação necessária para configurar, usar e contribuir com o projeto.

* * *

**Índice**
----------

1.  [Visão Geral](#visão-geral)
2.  [Requisitos](#requisitos)
3.  [Instalação](#instalação)
4.  [Configuração](#configuração)
5.  [Uso da API](#uso-da-api)
6.  [Exemplos](#exemplos)
7.  [Testes](#testes)
8.  [Contribuição](#contribuição)
9.  [Licença](#licença)

* * *

**Visão Geral**
---------------

O **LogConverterAPI** é uma aplicação desenvolvida em .NET Core 2.1 que transforma logs no formato **"MINHA CDN"** para o formato **"Agora"** . A API também salva os logs transformados em arquivos organizados por ano e mês e pode armazená-los em um banco de dados.

Principais funcionalidades:

*   Transformação de logs no formato "MINHA CDN" para "Agora".
*   Armazenamento dos logs transformados em arquivos organizados por data.
*   Integração com banco de dados para persistência de logs originais e transformados.

* * *

**Requisitos**
--------------

Para executar o **LogConverterAPI** , você precisará dos seguintes requisitos:

### **Software**

*   [.NET Core SDK 2.1](https://dotnet.microsoft.com/download/dotnet/2.1)
*   Um servidor SQL Server.

### **Ferramentas Recomendadas**

*   Visual Studio 2019 ou superior (ou Visual Studio Code).
*   SQL Server Management Studio (SSMS) para gerenciar o banco de dados.

* * *

**Instalação**
--------------

Siga as etapas abaixo para configurar o projeto localmente:

1.  **Clone o repositório:**

**bash**

   ```bash
   git clone https://github.com/seu-usuario/LogConverterAPI.git  
   ```
2.  **Navegue até a pasta do projeto:**
  
**bash**
  
   ```bash
   cd LogConverterAPI
   ```
3.  **Restaure as dependências:**

**bash**

   ```bash
   dotnet restore
   ```
4.  **Compile o projeto:**

**bash**

   ```bash
   dotnet build
   ``` 
5.  **Execute a aplicação:**
 
**bash**

   ```bash
    dotnet run \--project LogConverterAPI.csproj
   ``` 
* * *

**Configuração**
----------------

Antes de usar a API, configure as seguintes opções:

### **String de Conexão**

Abra o arquivo `appsettings.json` e configure a string de conexão para o banco de dados:

**json**

   ```json
   {
     "ConnectionStrings": {
       "DefaultConnectin": "Server=SEU_SERVIDOR;Database=LogConverterDb;User Id=SEU_USUARIO;Password=SUA_SENHA;TrustServerCertificate=True;"
     },
     "Logging": {
       "LogLevel": {
         "Default": "Information",
         "Microsoft": "Warning",
         "Microsoft.Hosting.Lifetime": "Information"
       }
     },
     "AllowedHosts": "*"
   }
   ```

> **Nota** : Substitua `SEU_SERVIDOR`, `SEU_USUARIO` e `SUA_SENHA` pelas suas credenciais do SQL Server.

### **Criar o Banco de Dados**

Crie o banco de dados vazio usando o seguinte comando SQL:

**SQL**

   ```sql
   CREATE DATABASE LogConverterDb;
   ```

### **Aplicar Migrações**

Execute as migrações do Entity Framework Core para criar as tabelas:

**bash**

   ```bash
dotnet ef migrations add InitialCreate
dotnet ef database update
   ```
* * *

**Uso da API**
--------------

A API expõe endpoints para transformar e salvar logs. Abaixo estão os principais endpoints:

### **Transformar Logs**

Envie uma requisição POST para o endpoint `/api/logs/transformar` com o seguinte corpo JSON:

**json**

   ```json
   {
     "conteudo": "312|200|HIT|\"GET /robots.txt HTTP/1.1\"|100.2",
     "salvarNoServidor": true
   }
   ```
*   **`conteudo`** : O log no formato "MINHA CDN".
*   **`salvarNoServidor`** : Indica se os logs transformados devem ser salvos em arquivos no servidor.

**Resposta:**

**json**

   ```json
   {
     "TransformedContent": "#Version: 1.0\n#Date: 2023-10-05 14:30:00\n#Fields: provider http-method status-code uri-path time-taken response-size cache-status\n\"MINHA CDN\" GET 200 /robots.txt 100 312 HIT"
   }
   ```
* * *

**Exemplos**
------------

### **Exemplo de Requisição**

**bash**

   ```bash
   curl -X POST https://localhost:5001/api/logs/transformar \
        -H "Content-Type: application/json" \
        -d '{
              "conteudo": "312|200|HIT|\"GET /robots.txt HTTP/1.1\"|100.2",
              "salvarNoServidor": true
            }'
   ```
### **Exemplo de Resposta**

**bash**

   ```bash
   {
     "TransformedContent": "#Version: 1.0\n#Date: 2023-10-05 14:30:00\n#Fields: provider http-method status-code uri-path time-taken response-size cache-status\n\"MINHA CDN\" GET 200 /robots.txt 100 312 HIT"
   }
   ```
* * *

**Testes**
----------

Para executar os testes unitários:

1.  Navegue até a pasta do projeto de testes:

**bash**

   ```bash    
   cd LogConverterAPI.Tests
   ```  
2.  Execute os testes:

**bash**

   ```bash  
   dotnet test
   ``` 

Os testes cobrem os principais cenários, como validação de entradas, transformação de logs e comportamento do controlador.

* * *

**Contribuição**
----------------

Contribuições são bem-vindas! Para contribuir com o projeto:

1.  Faça um fork do repositório.
2.  Crie uma branch para sua feature ou correção:

**bash**

   ```bash  
    git checkout \-b feature/nome-da-feature
   ```
3.  Envie um pull request com suas alterações.

Certifique-se de seguir as diretrizes de código e adicionar testes para novas funcionalidades.

* * *

**Licença**
-----------

Este projeto está licenciado sob a **MIT License** . Veja o arquivo [LICENSE](LICENSE) para mais detalhes.

* * *

**Contato**
-----------

Se tiver dúvidas ou sugestões, entre em contato:

*   **Email** : [rafaela.cuoco@gmail.com](mailto:rafaela.cuoco@gmail.com)
*   **GitHub** : [@RafaelaCuoco](https://github.com/RafaelaCuoco)

* * *

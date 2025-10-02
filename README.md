# DotNetOllamaIntegration

Este projeto demonstra a integração do .NET com o Ollama, utilizando a biblioteca OllamaSharp.

## Descrição

DotNetOllamaIntegration é um exemplo de como conectar aplicações .NET ao Ollama para interagir com modelos de linguagem. O projeto utiliza o OllamaSharp para facilitar a comunicação com o servidor Ollama.

## Estrutura do Projeto
- `Program.cs`: Ponto de entrada da aplicação.
- `DotNetOllamaIntegration.csproj`: Arquivo de configuração do projeto .NET.
- `bin/` e `obj/`: Pastas geradas automaticamente pelo build do .NET.

## Requisitos
- .NET 10.0 ou superior
- Servidor Ollama em execução
- Biblioteca OllamaSharp

## Instalação
1. Clone este repositório:
   ```sh
   git clone <url-do-repositorio>
   ```
2. Instale as dependências via NuGet:
   ```sh
   dotnet restore
   ```
3. Certifique-se de que o servidor Ollama está rodando.

## Execução
Execute o projeto com o comando:
```sh
dotnet run
```

## Uso
Edite o arquivo `Program.cs` para customizar as interações com o Ollama conforme sua necessidade.

## Licença
Este projeto está sob a licença MIT.

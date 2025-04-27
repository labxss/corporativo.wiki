# Estrutura de Pastas

Este documento define a organização das pastas para os projetos, garantindo uma estrutura padronizada e de fácil navegação.

## Estrutura de Diretórios

A pasta deve estar com o mesmo nome do Projeto da [asana](https://app.asana.com/). 

No segundo nivel deve haver três pastas conforme o setor responsável: [adminitrativo], [financeiro] e [produto], em minúsculas.

No terceiro nivel na pasta "produto" devem ser nomeado conforme a seção da asana.

### 1. Pastas **vigentes** na raiz do drive.
Para projetos em andamento.
```
📂 Projeto conforme comenclatura asana
└── 📂 [Cliente Projeto]
    ├── 📂 administrativo
    ├── 📂 financeiro
    └── 📂 produto
        ├── 📂 Seção 1
        ├── 📂 Seção 2
        ├── 📂 Seção (...)
        └── 📂 Seção n
```
- **[Cliente Projeto]**: Nome do cliente e do projeto.
- **Administrativo**: Documentação administrativa do projeto.
- **Financeiro**: Informações financeiras e orçamentárias.
- **Produto**: Entregáveis e materiais do projeto.

### 2. Pasta **Finalizado** (arquivo morto)
Para projetos concluídos, organizados por ano.
```
📂 Finalizado
 ├── 📂 [ANO Cliente Projeto]
 │   ├── 📂 administrativo
 │   ├── 📂 financeiro
 │   ├── 📂 produto
```
- **[ANO Cliente Projeto]**: Ano de finalização seguido pelo nome do cliente e do projeto.
- **Administrativo**: Documentação administrativa arquivada.
- **Financeiro**: Informações financeiras e orçamentárias arquivadas.
- **Produto**: Arquivo dos entregáveis finais.

## Regras de Organização
1. Projetos em andamento devem ser armazenados em **Vigente**.
2. Ao concluir um projeto, movê-lo para **Finalizado**, precedendo o nome da pasta com o ano de finalização.
3. Manter a estrutura interna de subpastas padronizada para facilitar a busca de documentos.

Essa organização garante um fluxo eficiente e facilita a recuperação de informações. Para dúvidas, entre em contato com a equipe responsável pela gestão de documentos.

## Estrutura de Pastas de código-fonte

Este repositório segue a seguinte organização de pastas para manter o projeto claro e organizado:

├── doc/

├── src/

├── config/

└── data/


* **`doc/`**: Contém a documentação do projeto. Isso pode incluir manuais de usuário, documentação técnica, diagramas, especificações e qualquer outra informação relevante para entender e utilizar o projeto.

* **`src/`**: Armazena o código-fonte principal do projeto. Aqui você encontrará os arquivos de código que compõem a lógica e a funcionalidade da aplicação ou biblioteca.

* **`config/`**: Guarda os arquivos de configuração do projeto. Isso pode incluir arquivos de configuração de banco de dados, configurações de ambiente, arquivos de inicialização e outros parâmetros que podem ser ajustados.

* **`data/`**: Contém os dados utilizados pelo projeto. Isso pode incluir arquivos de dados brutos, arquivos de saída processados, bancos de dados locais (para desenvolvimento ou testes)

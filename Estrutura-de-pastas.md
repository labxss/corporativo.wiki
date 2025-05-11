# 📂 Estrutura de Organização de Pastas

Este documento define a organização das pastas para os projetos do drive, garantindo uma estrutura padronizada, clara e de fácil navegação. Inclui também a estrutura para código-fonte e diretrizes para renomeação e arquivamento.

---

## 📁 1. Pastas de Projetos Vigentes  
**Caminho:** `Meu Drive > Projetos vigentes > NomeDoProjeto`

### 📦 Estrutura
```
📁 Meu Drive
└── 📁 Projetos vigentes
    └── 📁 NomeDoProjeto (conforme o Asana)
        ├── 📁 administrativo
        ├── 📁 financeiro
        └── 📁 produto
            ├── 📁 Seção 1
            ├── 📁 Seção 2
            └── 📁 ...
```

### 📝 Nomenclatura
- O nome da pasta principal deve seguir **exatamente o nome do projeto no Asana**.
- As subpastas devem estar em **minúsculas**: `administrativo`, `financeiro`, `produto`.
- A subpasta `produto` deve conter outras pastas nomeadas conforme as **seções do projeto no Asana**.

---

## 📁 2. Pastas de Projetos Finalizados  
**Caminho:** `Meu Drive > Projetos finalizados > Período > NomeDoProjeto_Ano`

### 📦 Estrutura
```
📁 Meu Drive
└── 📁 Projetos finalizados
    ├── 📁 2017-2024
    │   └── 📁 NomeDoProjeto_2021
    │       ├── 📁 administrativo
    │       ├── 📁 financeiro
    │       └── 📁 produto
    └── 📁 2025+
        └── 📁 NomeDoProjeto_2025
            ├── 📁 administrativo
            ├── 📁 financeiro
            └── 📁 produto
```

### 📝 Nomenclatura
- O nome da pasta deve seguir o padrão: `NomeDoProjeto_Ano` ou `cliente_Ano`, com **underscore** separando nome e ano.
- Os projetos devem ser classificados em dois períodos:
  - `2017-2024`: Projetos finalizados até 2024.
  - `2025+`: Projetos finalizados a partir de 2025.

---

## 📁 3. Conteúdo por Setor

### 🔹 Administrativo
Documentação administrativa do projeto.

**Exemplos:**
- 🤝 Termos de parceria  
- 📅 Planejamentos  
- 📝 Reuniões e atas  

### 🔹 Financeiro
Informações financeiras e orçamentárias.

**Exemplos:**
- 💸 Orçamentos  
- 🧾 Notas fiscais  
- 📌 Comprovantes de pagamento  

### 🔹 Produto
Entregáveis e materiais do projeto.

**Exemplos:**
- ✍️ Manuscritos  
- 🎨 Capas e ilustrações  
- 📑 PDFs finais  
- 🎥 Roteiros e vídeos  
- 📊 Dados e relatórios  

---

## 📁 4. Estrutura de Código-Fonte

Organização recomendada para repositórios de código-fonte:

```
📁 NomeDoProjeto
├── 📁 doc
├── 📁 fonte
├── 📁 configuração
└── 📁 dados
```

**Descrições:**
- `doc/`: Contém a documentação do projeto. Isso pode incluir manuais do usuário, documentação técnica, diagramas, especificações e qualquer outra informação relevante para entender e utilizar o projeto.

- `src/`: Armazena o código-fonte principal do projeto. Aqui você encontra os arquivos de código que compõem a lógica e a funcionalidade da aplicação ou biblioteca.

- `config/`: Guarda os arquivos de configuração do projeto. Isso pode incluir arquivos de configuração de banco de dados, configurações de ambiente, arquivos de inicialização e outras configurações que podem ser configuradas.

- `data/`: Contém os dados utilizados pelo projeto. Isso pode incluir arquivos de dados brutos, arquivos de saída processada, bancos de dados locais (para desenvolvimento ou testes).

---

## 📁 5. Exemplo com Projeto REBRATS (Aplicado)

### 📦 Produto

**Curso - REBRATS - Livro**
- ✍️ Manuscritos  
- 🎨 Capas e ilustrações  
- 📑 PDFs finais  

**Curso - REBRATS - Vídeo**
- 📝 Roteiros  
- 🎬 Gravações brutas  
- 🧪 Edição final  

**Artigo - Produto X - Relatório**
- 📊 Dados brutos  
- 📈 Gráficos  
- 📃 Documento final  

---

## 📌 Regras de Organização

- Projetos vigentes devem estar na pasta `Projetos vigentes`.
- Ao concluir um projeto, mova-o para `Projetos finalizados`, nomeando como `NomeDoProjeto_Ano`.
- Classifique os projetos finalizados em dois períodos:
  - `2017-2024`
  - `2025+`
- Mantenha a estrutura interna padronizada com as subpastas: `administrativo`, `financeiro`, `produto`.
- A estrutura de código-fonte deve seguir os diretórios: `doc`, `fonte`, `configuração`, `dados`.
- Utilize nomes **claros, consistentes e sem abreviações excessivas**.
- Em caso de dúvidas, entre em contato com a equipe responsável pela **gestão de documentos**.

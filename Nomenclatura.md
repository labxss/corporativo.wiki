# Nomenclatura de Arquivos

Para garantir organização e facilitar a busca por documentos, utilize o seguinte formato padronizado para nomeação de arquivos:

✅ **Formato recomendado:**
```
[Categoria]__[Descrição]_[Data]_[Versão]
```

## Exemplos:
- `Relatorio__DesempenhoFinanceiro_20240315_v1.pdf`
- `Contrato__ClienteXYZ_20240201_v2.docx`
- `Produto__DesignMockup_20240110_v3.png`

## Boas Práticas:
1. **Categoria**: Indique o tipo do documento (Relatório, Contrato, Produto, etc.).
2. **Descrição**: Resuma o conteúdo do arquivo de forma clara e objetiva.
3. **Data**: Utilize o formato `AAAAMMDD` para manter a ordem cronológica.
4. **Versão**: Adicione `v1`, `v2`, `v3`, etc., para diferenciar revisões.
5. **Evite caracteres especiais**: Não utilize espaços, acentos ou caracteres especiais no nome dos arquivos.
6. **Use duplo sublinhado (`__`) entre a categoria e a descrição** para melhorar a legibilidade.
7. **Padronize os nomes dentro de cada projeto** para manter a consistência.

Seguir essas diretrizes ajuda a manter os arquivos organizados e de fácil acesso. Para dúvidas, consulte a equipe responsável pela gestão de documentos.

# Nomenclatura de banco de dados

> Sugere-se adotar a Norma de padronização de nomenclatura (MAD) do DATASUS, Ministério da Saúde.

## Recomendações Gerais

- Atenção ao nomear atributos e tabelas para evitar problemas ao referenciá-las.
- Recomenda-se padronizar os **atributos** usando:
  - Apenas **letras minúsculas**
  - Sem espaços
  - Separação por underline `_`

### Caracteres

- **Proibidos:** `@`, `#`, `~`, `^`, `<`, `>`, `=`, `!`, `espaço`
- **Recomendados:** `a` a `z`, `0` a `9` e `_`
- **Não recomendados:** `ç`, `á`, `é`, `ã`, `â`, `espaço`, etc.

> Caso queira utilizar caracteres especiais ou espaço, é necessário conhecer como o SGBD identifica a referência:
> - **PostgreSQL:** aspas duplas `"nome"`
> - **MySQL:** crase `` `nome` ``

---

## Prefixos Recomendados

### Para Bancos e Tabelas

| Prefixo | Significado | Exemplo |
|---------|-------------|---------|
| `bd_` | Banco de dados | `bd_medicamento`, `bd_obito`, `bd_covid19` |
| `td_` | Tabela de dimensão ou domínio | `td_cid10`, `td_municipio`, `td_estabelecimento` |
| `tf_` | Tabela de fatos (transações) | `tf_dispensacao`, `tf_notificacao_dengue` |
| `tm_` | Tabelas provisórias | `tm_sia_am`, `tm_sia_aq` |
| `vw_` | Visões (views) de dados | `vw_dispensacao_homens`, `vw_notificacao_dengue_amazonas` |

### Para Atributos

| Prefixo | Significado | Exemplo |
|---------|-------------|---------|
| `co_` | Código | `co_cid10`, `co_procedimento_sigtap` |
| `co_seq_` | Código sequencial | `co_seq_usuario`, `co_seq_estabelecimento` |
| `dt_` | Data | `dt_nascimento`, `dt_dispensacao` |
| `no_` | Nome | `no_usuario_sus`, `no_trabalhador`, `no_equipamento` |
| `ds_` | Descrição | `ds_posologia`, `ds_relato_clinico` |
| `qt_` | Quantidade (discreta) | `qt_comprimido`, `qt_area`, `qt_populacao` |
| `vl_` | Valor (decimal) | `vl_gasto`, `vl_densidade_demografica` |
| `nu_` | Número (contado ou calculado) | `nu_idade` |
| `tx_` | Taxa ou fração | `tx_letalidade`, `tx_mortalidade` |
| `st_` | Situação ou status | `st_ativo`, `st_gravida` |
| `sg_` | Sigla | `sg_faixa_etaria`, `sg_sexo` |

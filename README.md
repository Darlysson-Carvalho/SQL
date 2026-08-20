# 🗄️ SQL

Repositório de estudos e prática em **T-SQL** (SQL Server), desenvolvido durante o curso **Administrando Banco de Dados**, da Fundação Bradesco — Escola Virtual. Contém scripts de criação, manutenção e consulta de bancos de dados relacionais.

> 🚧 Repositório em construção — novos scripts serão adicionados conforme o avanço no curso.

## 📁 Estrutura

Os scripts abrangem dois bancos de dados diferentes:

### `RH_TRANSACT` — Banco de RH
| Script | Descrição |
|---|---|
| `CREATE_RH_TRANSACT.sql` | Cria o banco `RH_TRANSACT`, definindo arquivo de dados (`.mdf`) e log (`.ldf`) com tamanho inicial, crescimento automático e limite máximo |
| `PTO_VERF_DBRH.sql` | Executa um `CHECKPOINT`, forçando a gravação das páginas modificadas em memória para o disco |
| `DBCCSHRINK_FILE_DBRH.sql` | Reduz (`shrink`) o tamanho de um arquivo do banco com `DBCC SHRINKFILE` e lista os arquivos de dados via `sys.database_files` |

### `Locadora1` — Banco de locadora
| Script | Descrição |
|---|---|
| `CREATE_TABLE_FUNCIONARIOS_Locadora1.sql` | Cria a tabela `Tbl_Funcionarios` (código, nome, sexo) e insere 8 registros de exemplo |
| `SELECT_ALLTABLES.sql` | Consulta todos os registros da tabela `Tbl_Pedidos` |
| `COMMAND_DELETE.sql` | Exercício de teste do comando `DELETE FROM`, executado antes de um processo de backup da tabela `Tbl_Filmes` |

## 🎯 Objetivo

Repositório de prática com T-SQL cobrindo desde a criação de bancos e tabelas até comandos de manutenção (checkpoint, shrink de arquivos) e manipulação de dados (insert, select, delete), como parte do curso Administrando Banco de Dados da Fundação Bradesco — Escola Virtual.

## ▶️ Como executar

Os scripts foram escritos para o **Microsoft SQL Server** (SSMS ou Azure Data Studio). Execute na seguinte ordem, de acordo com o banco:

**RH_TRANSACT:**
```sql
1. CREATE_RH_TRANSACT.sql
2. PTO_VERF_DBRH.sql
3. DBCCSHRINK_FILE_DBRH.sql
```

**Locadora1** *(pressupõe que o banco `Locadora1` e as tabelas `Tbl_Pedidos`/`Tbl_Filmes` já existam)*:
```sql
1. CREATE_TABLE_FUNCIONARIOS_Locadora1.sql
2. SELECT_ALLTABLES.sql
3. COMMAND_DELETE.sql
```

## 🛠️ Tecnologias

![T-SQL](https://img.shields.io/badge/T--SQL-CC2927?style=for-the-badge&logo=microsoftsqlserver&logoColor=white)
![SQL Server](https://img.shields.io/badge/SQL_Server-CC2927?style=for-the-badge&logo=microsoftsqlserver&logoColor=white)

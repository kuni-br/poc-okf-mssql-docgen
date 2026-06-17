# PoC — Documentação Automatizada de Banco de Dados com OKF (Open Knowledge Format)

> Status: 🚧 Proof of Concept em desenvolvimento

## Visão geral

Esta PoC tem como objetivo automatizar a documentação técnica de um banco de
dados MS SQL Server on-premises de pequeno porte, gerando um *knowledge
bundle* no formato **OKF (Open Knowledge Format) v0.1**, publicado pelo
Google Cloud. O resultado é um conjunto de arquivos Markdown com frontmatter
YAML — um por tabela, view e stored procedure — legível por humanos,
versionável em git e consumível por ferramentas de IA.

**Banco alvo (instância de teste, fora de produção):**
- ~30 MB de dados
- 64 tabelas de usuário
- 12 views de usuário
- 7 stored procedures

## Arquitetura

1. **Extração de metadados** — conexão ao SQL Server (usuário com
   `db_datareader` + `VIEW DEFINITION`), consultando `sys.tables`,
   `sys.columns`, `sys.foreign_keys`, `sys.views`, `sys.sql_modules` e
   `sys.parameters`.
2. **Data profiling** — consultas `SELECT` por coluna: valores distintos,
   `MIN`/`MAX`/`AVG`, contagem de nulos, amostragem de padrões (`LIKE`).
3. **Enriquecimento com IA (DeepSeek API)** — geração de descrições de
   colunas/tabelas/views/procedures, identificação de relacionamentos,
   contexto de negócio e dependências externas.
4. **Geração do bundle OKF** — um `.md` por concept, com frontmatter
   (`type`, `title`, `description`, `tags`, etc.) e corpo descrevendo
   colunas, tipos, chaves e estatísticas.
5. **Validação de conformidade** — checagem das regras do OKF v0.1
   (frontmatter parseável, campo `type` obrigatório, nomes reservados
   `index.md`/`log.md`).
6. **Visualização** — preview nativo do Markdown no VS Code, ou o
   visualizador HTML (`viz.html`) do repositório de referência.

## Pré-requisitos

- Python 3.11+
- Driver ODBC for SQL Server (ODBC Driver 17/18) instalado na estação
- Acesso de rede à instância de teste do SQL Server
- Usuário de banco com permissões `db_datareader` + `VIEW DEFINITION`
- Chave de API do DeepSeek

## Estrutura do projeto

```
pc-okf-mssql-docgen/
├── cache/                  # respostas da IA em cache (json)
├── okf_bundle/             # saída gerada (não versionar dados sensíveis)
├── src/
│   ├── extractor.py        # conexão + consultas de metadados (sys.*)
│   ├── profiler.py         # consultas de data profiling
│   ├── enrichment.py       # cliente da API DeepSeek + montagem de prompts
│   ├── bundle_generator.py # templates Jinja2 -> arquivos .md OKF
│   ├── validator.py        # checagem de conformidade OKF v0.1
│   └── main.py             # orquestração do pipeline (CLI)
├── templates/
│   ├── table.md.j2
│   ├── view.md.j2
│   └── procedure.md.j2
├── .env.example
├── requirements.txt
└── README.md
```

## Configuração

Criar um arquivo `.env` (não versionado) a partir de `.env.example`:

```
# Conexão com MS SQL Server
DB_HOST=localhost
DB_PORT=1433
DB_NAME=seu_banco
DB_USER=usuario_reader
DB_PASSWORD=sua_senha

# DeepSeek API
DEEPSEEK_API_KEY=sua_chave_api
DEEPSEEK_API_URL=https://api.deepseek.com
DEEPSEEK_MODEL=deepseek-chat

# Diretório de saída do OKF 
OKF_OUTPUT_DIR=./okf_bundle
```

## Instalação

```bash
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
```

Sugestão inicial de `requirements.txt`: `pyodbc`, `python-dotenv`,
`PyYAML`, `Jinja2`, `requests`, `tqdm`.

## Uso

```bash
# Pipeline completo (extração -> profiling -> IA -> bundle -> validação)
python src/main.py --all

# Etapas isoladas, para depuração
python src/main.py --extract
python src/main.py --profile
python src/main.py --enrich
python src/main.py --generate
python src/main.py --validate
```

## Saída esperada

```
okf_bundle/
├── index.md
├── log.md
├── tables/      (64 arquivos .md)
├── views/       (12 arquivos .md)
└── procedures/  (7 arquivos .md)
```

## Limitações desta PoC

- Executa apenas em uma instância de teste isolada — não foi pensada para
  rodar contra produção.
- O enriquecimento via IA depende de uma API externa (DeepSeek); custo e
  limites de taxa devem ser considerados antes de escalar.
- O validador de conformidade implementado aqui é uma checagem leve baseada
  nas regras documentadas no SPEC.md do OKF; não é (ainda) o validador
  oficial do repositório, cuja existência precisa ser confirmada.
- Sem suporte a atualização incremental: cada execução regenera o bundle
  inteiro.

## Próximos passos

- [ ] Confirmar/usar um validador oficial de conformidade OKF, se existir
      no repositório `knowledge-catalog`.
- [ ] Adicionar cache de respostas da IA para reduzir custo em reexecuções.
- [ ] Avaliar geração incremental (apenas objetos alterados desde a última
      execução).
- [ ] Testar o visualizador `viz.html` do repositório com o bundle gerado.

## Referências

- Especificação OKF v0.1 e ferramentas de referência:
  https://github.com/GoogleCloudPlatform/knowledge-catalog/tree/main/okf
- Anúncio oficial do OKF (Google Cloud Blog):
  https://cloud.google.com/blog/products/data-analytics/how-the-open-knowledge-format-can-improve-data-sharing/

## Licença

Este projeto está licenciado sob a licença MIT — veja o arquivo
[LICENSE](./LICENSE) para o texto completo.
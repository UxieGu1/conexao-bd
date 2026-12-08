# CRUD com Python, PostgreSQL e Panel

Este repositório contém exemplos de interfaces CRUD para os projetos da disciplina de Fundamentos de Bancos de Dados. Os notebooks e os arquivos de configuração do PostgreSQL ficam na pasta `python/`.

## Pré-requisitos

- Python 3 e `pip`
- Um serviço PostgreSQL: instalado localmente, acessível pela rede ou iniciado com Docker Compose
- Docker e Docker Compose **somente se for usar a opção de banco em contêiner**

## Preparar o ambiente Python

No terminal, entre na pasta `python`:

```bash
cd python
```

Crie e ative um ambiente virtual:

```bash
# Linux, macOS ou WSL
python3 -m venv .venv
source .venv/bin/activate
```

No Windows (PowerShell):

```powershell
py -m venv .venv
.\.venv\Scripts\Activate.ps1
```

Instale as dependências listadas no arquivo `requirements.txt`:

```bash
python -m pip install -r requirements.txt
```

Crie `python/.env` com os dados do banco que os notebooks devem acessar:

```dotenv
DB_HOST=localhost
DB_PORT=5432
DB_NAME=fbd-conexao
DB_USER=postgres
DB_PASS=troque-por-uma-senha
```

`DB_PORT` pode ser omitido para a conexão padrão do PostgreSQL (5432). O `.gitignore` de `python/` já ignora `.env`; não publique suas credenciais.

## Configurar e iniciar o PostgreSQL

Os notebooks precisam de um banco PostgreSQL disponível, mas não exigem que ele seja executado no Docker. Escolha uma das opções abaixo.

### Opção A: usar PostgreSQL instalado ou já disponível

Crie um banco de dados e aplique o esquema e os dados de exemplo:

```bash
psql -U postgres -d fbd-conexao -f init.sql
```

O banco `fbd-conexao` precisa existir antes de executar o comando. Se preferir aplicar os scripts separados, use `sql/01_create_estruturas.sql` e depois `sql/02_seed_povoamento.sql`.

### Opção B: iniciar o PostgreSQL com Docker Compose

Com Docker e o plugin Docker Compose instalados, inicie o banco usando o `.env` criado acima. Execute o comando dentro da pasta `python`:

```bash
docker compose up -d
```

O Compose inicia **apenas o PostgreSQL**; o Python/Panel continua sendo executado na sua máquina. Na primeira inicialização do volume, `init.sql` cria e popula as tabelas automaticamente. Para parar o contêiner sem apagar os dados, execute `docker compose down`.

## Executar uma interface CRUD

Com o PostgreSQL em execução, ainda na pasta `python` e com o ambiente virtual ativado, inicie o notebook desejado. Por exemplo:

```bash
panel serve CRUD-guilherme_obras.ipynb --autoreload --show
```

Outros notebooks disponíveis incluem `CRUD-victor_secretarias.ipynb` e `CRUD-yuri_licitacoes.ipynb`. Use `Ctrl+C` no terminal para encerrar o servidor Panel. Para abrir e executar notebooks interativamente, use Jupyter Notebook/JupyterLab ou o suporte a notebooks do VS Code.

## Tutorial em vídeo

[Assista ao tutorial](https://youtu.be/uGx9DCFFHu0).

Os exemplos de SQL e banco são didáticos. Adapte os notebooks e o esquema às tabelas do seu próprio banco de dados.

## Como o notebook se conecta ao banco

![estabelencendo conexão com psycopg2](assets/con.png)

Estabelecendo a conexão com psycopg2.

![criando uma engine com sqlalchemy](assets/cnx.png)

Criando uma engine com SQLAlchemy.

# Personalizando o seu código

Note que, no arquivo **CRUD-panel.ipynb**, existem formas de se manipular os dados do BD que foi usado como exemplo, que possui atributos como **Nome**, **CPF**, **Data de nascimento**…

O seu objetivo aqui é realizar as alterações necessárias para que fique com a cara do seu próprio Banco de Dados.

# Crie um arquivo CRUD-(nome).ipynb para cada tabela do seu BD

## Atributos

No trecho abaixo, ficarão os campos dos atributos da tabela

![Atributos da tabela Pessoa ](assets/code.png)

Atributos da tabela Pessoa 

## Botões

O trecho a seguir você não precisará alterar, pois ele serve para mostrar botões na interface que realizarão cada uma das tarefas Consultar, Inserir, Excluir e Atualizar.

![bttns.png](assets/bttns.png)

<aside>
🔎

### Como o código assimila as funções ao seu botão específico?

Indicando que a ordem dos botões será Consultar, Inserir, Atualizar e Excluir e chamando a função table_creator para que ela chame a função correta.

![Usando ***bind*** para vincular aos botões](assets/bind.png)

Usando ***bind*** para vincular aos botões

Na função table_creator, a ordem estabelecida acima é obedecida e então a função correta para realizar a tarefa é chamada

![descobrindo qual botão foi apertado de acordo com o que foi anexado no ***bind*** e chamando a função correta](assets/table_creator.png)

descobrindo qual botão foi apertado de acordo com o que foi anexado no ***bind*** e chamando a função correta

Por fim, é necessário montar o layout da interface para que apareça corretamente na hora da execução

![montando *layout*](assets/montando_interface.png)

montando *layout*

</aside>

# Resumo

Para cada tabela, um arquivo .ipynb que deve conter as informações:

| O que mudar | Onde |
| --- | --- |
| Nome do arquivo | `CRUD-suatabela.ipynb` |
| Widgets de entrada | Trocar `nome`, `cpf`, `datanasc`, `sexo`, `salario` pelos atributos reais da sua tabela |
| Queries SQL | `select * from pessoa`, `insert into pessoa(...)`, etc.  alterar com os nomes da sua tabela e colunas |
| Botões | **Não precisa mudar** |
| `table_creator` / `pn.bind` | **Não precisa mudar** |

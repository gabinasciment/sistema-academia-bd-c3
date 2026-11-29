# Sistema de Academia (MongoDB)

Sistema de gerenciamento de academia desenvolvido em Python com o banco de dados não relacional **MongoDB**. O projeto permite inserir, consultar, atualizar e remover alunos, instrutores, treinos e frequências, além de gerar relatórios sobre os treinos.

Este projeto é a continuação do trabalho da C2 ([sistema-academia-bd](https://github.com/gabinasciment/sistema-academia-bd)), que usava o Oracle. Os dados das tabelas do Oracle foram levados para coleções do MongoDB, e os comandos SQL do programa foram trocados por comandos nativos do MongoDB (biblioteca `pymongo`).

## Objetivo do projeto

Desenvolver uma aplicação em Python integrada a um banco de dados não relacional (MongoDB) para gerenciar as principais informações de uma academia, reaproveitando o sistema e os dados da C2.

## Tecnologias utilizadas

- **Python 3.10**
- **MongoDB** e **pymongo 4.2.0** (sistema)
- **Oracle Database**, **cx_Oracle 8.3.0** e **Pandas** (somente para a migração dos dados da C2)
- **Git e GitHub**

## Funcionalidades

### 1. Tela inicial (*Splash Screen*)

Ao iniciar, o sistema exibe o nome da aplicação, a disciplina, o professor, o semestre, os integrantes do grupo e a quantidade de documentos de cada coleção, obtida com `count_documents({})`.

### 2. Menu principal

```text
1 - Relatórios
2 - Inserir documentos
3 - Remover documentos
4 - Atualizar documentos
5 - Sair
```

Nas opções 2, 3 e 4 o sistema exibe o menu de entidades (**Alunos, Instrutores, Treinos e Frequências**). O menu principal volta a ser exibido ao final de cada operação.

### 3. Inserir documentos

1. Escolha a entidade.
2. Informe cada atributo solicitado. Antes de gravar, o sistema verifica se o documento já existe (e-mail repetido de aluno ou instrutor) e se o aluno e o instrutor informados existem (treino e frequência).
3. O documento é inserido e exibido na tela.
4. O sistema pergunta se deseja inserir outro documento: **Sim** continua na mesma entidade; **Não** volta ao menu principal.

### 4. Remover documentos

1. Escolha a entidade.
2. O sistema lista os documentos (ID e campos descritivos).
3. Informe o ID e confirme a exclusão. Se responder **Não**, volta ao menu principal.
4. Como o MongoDB não tem chave estrangeira, o próprio programa verifica se o documento é referenciado em outra coleção (aluno com treinos ou frequências, instrutor com treinos). Nesse caso, informa quantos documentos relacionados existem e não permite a exclusão.
5. O sistema pergunta se deseja remover outro documento.

### 5. Atualizar documentos

1. Escolha a entidade.
2. O sistema lista os documentos (ID e campos descritivos).
3. Informe o ID. O sistema mostra os dados atuais e pede todos os atributos, exceto o ID (ENTER mantém o valor atual).
4. O documento é atualizado e exibido com os novos dados.
5. O sistema pergunta se deseja atualizar outro documento.

### 6. Relatórios

```text
1 - Quantidade de treinos por aluno (agrupamento)
2 - Treinos com alunos e instrutores (junção)
3 - Treinos de um aluno
4 - Frequências de um aluno
0 - Voltar ao menu principal
```

- **Quantidade de treinos por aluno:** consulta de sumarização com o `aggregate` do MongoDB, que conta os treinos de cada aluno.
- **Treinos com alunos e instrutores:** junção das coleções `treino`, `aluno` e `instrutor` com `$lookup`.

As consultas dos relatórios ficam em `src/sql/*.json`.

## Banco de dados

O banco `labdatabase` do MongoDB tem quatro coleções, com os mesmos nomes das tabelas da C2. Cada linha das tabelas virou um documento, e os campos têm os mesmos nomes das colunas:

| Coleção | Campos |
|---|---|
| `aluno` | `id_aluno`, `nome_aluno`, `email_aluno`, `telefone_aluno`, `data_nascimento`, `genero` |
| `instrutor` | `id_instrutor`, `nome_instrutor`, `email_instrutor`, `telefone_instrutor` |
| `treino` | `id_treino`, `id_aluno`, `id_instrutor`, `nome_treino`, `objetivo`, `data_criacao` |
| `frequencia` | `id_frequencia`, `id_aluno`, `data_hora_entrada` |

Relacionamentos (iguais aos da C2):

- um **aluno** possui vários **treinos** e várias **frequências** (`id_aluno`);
- um **instrutor** orienta vários **treinos** (`id_instrutor`).

O diagrama relacional está em [`diagramas/diagramarelacional.png`](diagramas/diagramarelacional.png).

Diferenças em relação ao Oracle:

- **Sem sequences:** o novo ID é o maior ID da coleção + 1.
- **Sem chave estrangeira:** o programa confere os documentos relacionados antes de remover.
- **E-mails únicos:** `email_aluno` e `email_instrutor` têm índice único (`unique`), como o UNIQUE das tabelas da C2.

## Estrutura do projeto

```text
sistema-academia-bd-c3/
├── diagramas/
│   ├── diagramarelacional.mmd
│   └── diagramarelacional.png
├── sql/
│   ├── create_tables_academia.sql      (tabelas da C2, no Oracle)
│   └── inserting_samples_records.sql   (registros da C2, no Oracle)
├── src/
│   ├── conexion/
│   │   ├── passphrase/
│   │   │   ├── authentication.mongo
│   │   │   └── authentication.oracle
│   │   ├── mongo_queries.py
│   │   └── oracle_queries.py
│   ├── controller/
│   │   ├── controller_aluno.py
│   │   ├── controller_instrutor.py
│   │   ├── controller_treino.py
│   │   └── controller_frequencia.py
│   ├── model/
│   │   ├── aluno.py
│   │   ├── instrutor.py
│   │   ├── treino.py
│   │   └── frequencia.py
│   ├── reports/
│   │   └── relatorios.py
│   ├── sql/
│   │   ├── relatorio_treinos_por_aluno.json
│   │   └── relatorio_treinos_com_instrutores.json
│   ├── utils/
│   │   ├── config.py
│   │   ├── menu_alunos.py
│   │   ├── menu_instrutores.py
│   │   ├── menu_treinos.py
│   │   ├── menu_frequencias.py
│   │   └── splash_screen.py
│   ├── create_tables_and_records.py    (cria as tabelas da C2 no Oracle)
│   ├── createCollectionsAndData.py     (cria as coleções no MongoDB)
│   ├── principal.py
│   └── requirements.txt
├── PROMPTS.md
└── README.md
```

## Requisitos

Para executar na máquina virtual Linux da disciplina:

- Python 3.10 e o `pip`.
- MongoDB em execução, com o usuário `labdatabase` (o mesmo do projeto de exemplo do professor).
- Oracle com as tabelas da C2, somente para a migração dos dados (passo 4 abaixo).
- Dependências Python listadas em `src/requirements.txt`.

## Instalação e execução (Linux)

### 1. Clonar o repositório

```bash
git clone https://github.com/gabinasciment/sistema-academia-bd-c3.git
cd sistema-academia-bd-c3
```

### 2. Instalar as dependências

```bash
python3 -m pip install -r src/requirements.txt
```

### 3. Conferir a conexão com os bancos

Por padrão, o sistema se conecta ao MongoDB em `localhost`, porta `27017`, banco `labdatabase`. O usuário e a senha ficam em `src/conexion/passphrase/authentication.mongo`, no formato `usuario,senha`:

```text
labdatabase,labDatabase2022
```

O Oracle usa o arquivo `src/conexion/passphrase/authentication.oracle` e se conecta em `localhost`, porta `1521` (SID `XE` ou serviço `XEPDB1`), como na C2.

Antes de continuar, confirme que o MongoDB está ligado:

```bash
sudo systemctl start mongod
systemctl status mongod
```

Se o banco estiver em outra máquina, informe o endereço por variável de ambiente, sem alterar o código:

```bash
export MONGO_HOST=192.168.0.10    # IP da maquina onde o MongoDB esta
export ORACLE_HOST=192.168.0.10   # IP da maquina onde o Oracle esta
```

### 4. Criar as coleções a partir das tabelas da C2

Entre na pasta `src`:

```bash
cd src
```

Se as tabelas da C2 ainda não existirem no Oracle, crie-as primeiro:

```bash
python3 create_tables_and_records.py
```

Depois, crie as coleções no MongoDB:

```bash
python3 createCollectionsAndData.py
```

Esse script conecta ao Oracle, consulta cada tabela da C2, conecta ao MongoDB, cria uma coleção com o mesmo nome de cada tabela e insere os registros como documentos. No final, ele mostra:

```text
TOTAL DE DOCUMENTOS POR COLECAO
  ALUNO        10
  INSTRUTOR    4
  TREINO       20
  FREQUENCIA   30
```

**Atenção:** o script apaga e cria as coleções de novo. Os documentos inseridos pelo sistema depois da migração serão perdidos se ele for executado outra vez.

### 5. Executar o sistema

Ainda na pasta `src`:

```bash
python3 principal.py
```

O sistema exibe a tela inicial e, em seguida, o menu principal. Use os números apresentados para navegar.

**No Windows**, os comandos são os mesmos, trocando `python3` por `py -3.10`.

## Problemas comuns

| Erro | O que fazer |
|---|---|
| `ServerSelectionTimeoutError` ou "Não foi possível conectar ao MongoDB" | O MongoDB está desligado ou o endereço está errado. Ligue com `sudo systemctl start mongod` e confira o `MONGO_HOST`. |
| `Authentication failed` | Usuário ou senha incorretos em `authentication.mongo`. O usuário `labdatabase` deve existir no MongoDB. |
| `ModuleNotFoundError: No module named 'pymongo'` | Instale as dependências (passo 2). |
| `ORA-12541: TNS:no listener` ao rodar `createCollectionsAndData.py` | O Oracle está desligado ou o `ORACLE_HOST` está errado. |
| `DPI-1047` ao rodar `createCollectionsAndData.py` | O Oracle Instant Client não foi encontrado. Configure o `LD_LIBRARY_PATH` com a pasta do Instant Client. |
| A tela inicial mostra 0 documentos | As coleções ainda não foram criadas. Execute o passo 4. |

## Uso de inteligência artificial

As ferramentas de inteligência artificial usadas como apoio no desenvolvimento estão registradas no arquivo [`PROMPTS.md`](PROMPTS.md), com os prompts utilizados, a fonte e o que o grupo fez com as respostas.

## Demonstração do sistema

Vídeo de apresentação e demonstração das funcionalidades: *(link do YouTube será adicionado aqui)*

## Autores

Projeto desenvolvido em grupo como atividade acadêmica da disciplina de Banco de Dados (Prof. Howard Roatti, 2026/2).

Integrantes:
- Caio Vitor Ferrari
- Érika Pimenta
- Esther Bagatelli
- Gabriela de Oliveira Nascimento
- Lara Marchesi Goltara
- Laysa da Costa Colli

## Repositório

GitHub: https://github.com/gabinasciment/sistema-academia-bd-c3

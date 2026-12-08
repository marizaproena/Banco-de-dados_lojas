# Banco-de-dados_lojas

# 🛒 SQL – Missões de Banco de Dados | Loja

## 📌 Sobre o projeto

Projeto acadêmico desenvolvido na disciplina de Banco de Dados II, com o objetivo de praticar consultas e funções SQL por meio de um banco de dados que simula o controle de produtos e estoque de uma loja.

A atividade trabalha funções matemáticas, agrupamento de dados, filtros e classificações, permitindo gerar relatórios para auxiliar na análise e tomada de decisões.

## 🛠️ Tecnologias utilizadas

- SQL
- MySQL 8.0+
- MySQL Workbench

## 🗄️ Banco de dados

**Nome:** `bd_missoes_loja`

**Tabela:** `produtos`

A tabela possui os seguintes campos:

| Campo | Tipo | Descrição |
|---|---|---|
| id_produto | INT | Identificador único do produto |
| nome | VARCHAR(100) | Nome do produto |
| categoria | VARCHAR(50) | Categoria do produto |
| preco | DECIMAL(10,2) | Preço do produto |
| estoque | INT | Quantidade disponível em estoque |

## 💻 Conteúdos e funções SQL praticadas

### 1. Missão – Arredondamentos com FLOOR
- FLOOR()
- Cálculos de caixas e kits completos
- Média de preços por categoria

### 2. Missão – Arredondamentos com CEILING
- CEILING()
- Cálculo de caixas necessárias
- Planejamento de compras e reposição
- Diferença entre valores arredondados

### 3. Missão – Filtros de grupos com HAVING
- GROUP BY
- HAVING
- SUM()
- AVG()
- COUNT()
- WHERE
- ORDER BY

### 4. Missão – Classificações com CASE
- CASE WHEN
- BETWEEN
- Classificação de estoque
- Classificação de preços
- Cálculo de quantidade para reposição

### 5. Desafio final – Relatório de reposição

Desenvolvimento de um relatório por categoria, utilizando:
- Quantidade de produtos cadastrados.
- Total de unidades em estoque.
- Preço médio.
- Preço médio arredondado.
- Valor total do estoque.
- Classificação da situação do estoque.

## 🎯 Objetivos de aprendizagem

- Compreender e aplicar funções matemáticas no SQL.
- Realizar cálculos de estoque e planejamento de compras.
- Agrupar informações por categorias.
- Utilizar filtros em consultas agrupadas.
- Desenvolver classificações utilizando CASE.
- Criar relatórios para análise de dados.
- Aplicar SQL em situações práticas de gestão comercial.

## 📊 Análise dos resultados

No desafio final, a análise identificou as categorias Papelaria e Móveis como prioritárias para reposição, devido às menores quantidades de unidades disponíveis em estoque.

A categoria Papelaria apresentou 12 unidades e Móveis 18 unidades, ambas classificadas como reposição urgente.

## 📂 Arquivo do projeto

`Aula_20_10(1).sql`

O arquivo contém a criação do banco de dados, estruturação da tabela, inserção de 30 produtos, consultas SQL, resolução das missões e relatório final.

## 🚀 Como executar

1. Baixe ou clone o repositório.
2. Abra o MySQL Workbench.
3. Conecte-se ao servidor MySQL 8.0 ou superior.
4. Abra o arquivo `.sql`.
5. Execute o script para criar o banco, inserir os produtos e realizar as consultas.

**Observação:** o script utiliza `DROP TABLE IF EXISTS`, portanto, ao executá-lo novamente, a tabela existente será excluída e recriada.

---

📚 Projeto desenvolvido para fins acadêmicos – Banco de Dados II.

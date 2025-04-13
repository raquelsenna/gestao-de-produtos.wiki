# Descrição Geral do Banco de Dados

O banco de dados armazena todas as informações necessárias para o funcionamento do Sistema de Gestão de Produtos, incluindo produtos, categorias, fornecedores e vendas.

### Modelo Entidade-Relacionamento (MER)

O sistema foi modelado a partir de quatro entidades principais: **Produto**, **Categoria**, **Fornecedor** e **Venda**, com seus respectivos atributos e relacionamentos.

#### 🔸 Entidades e Atributos

- **Produto**
  - id_produto (PK)
  - nome
  - valor
  - quantidade
  - id_categoria (FK)
  - id_fornecedor (FK)

- **Categoria**
  - id_categoria (PK)
  - nome_categoria

- **Fornecedor**
  - id_fornecedor (PK)
  - nome
  - email
  - telefone

- **Venda**
  - id_venda (PK)
  - id_produto (FK)
  - quantidade
  - 

#### 🔗 Relacionamentos e Cardinalidades

- **Categoria 1:N Produto**  
  Uma categoria pode conter vários produtos, mas cada produto pertence a uma única categoria.

- **Fornecedor 1:N Produto**  
  Um fornecedor pode fornecer vários produtos, mas cada produto tem apenas um fornecedor.

- **Produto 1:N Venda**  
  Um produto pode estar presente em várias vendas, mas cada venda se refere a um único produto.

---

### 📊 Diagrama Entidade-Relacionamento (DER)

Abaixo está o DER com as relações entre as tabelas, suas chaves primárias (PK), estrangeiras (FK) e cardinalidades:

![Diagrama Entidade Relacionamento]
("C:\Users\raque\OneDrive\Documentos\projetos-python\cadastro-produtos\docs\diagrama-entidade-relacionamento.svg")

---

# Estrutura das Tabelas
### Tabela: `produtos`
```
CREATE TABLE produtos (
    id_produto INT AUTO_INCREMENT PRIMARY KEY,
    nome VARCHAR(100) NOT NULL,
    valor DECIMAL(10, 2) NOT NULL,
    quantidade INT NOT NULL, 
    id_categoria INT, 
    id_fornecedor INT,
    CONSTRAINT fk_categoria FOREIGN KEY (id_categoria) REFERENCES gestao_produtos.categorias(id_categoria) ON DELETE SET NULL,
    CONSTRAINT fk_fornecedor FOREIGN KEY (id_fornecedor) REFERENCES gestao_produtos.fornecedores(id_fornecedor) ON DELETE SET NULL
);
```

### Tabela: `vendas`
```
CREATE TABLE vendas (
    id_venda INT AUTO_INCREMENT PRIMARY KEY,
    data_venda DATE NOT NULL,
    id_produto INT NOT NULL,
    quantidade INT NOT NULL,
    valor_total DECIMAL(10, 2) NOT NULL,
    CONSTRAINT fk_produto FOREIGN KEY (id_produto) REFERENCES gestao_produtos.produtos(id_produto) ON DELETE SET NULL
);
```

### Tabela: `categorias`
```
CREATE TABLE gestao_produtos.categorias (
    id_categoria INT AUTO_INCREMENT PRIMARY KEY,
    nome VARCHAR(100) NOT NULL
);
```

### Tabela: `fornecedores`
```
CREATE TABLE gestao_produtos.fornecedores (
    id_fornecedor INT AUTO_INCREMENT PRIMARY KEY,
    nome VARCHAR(100) NOT NULL,
    email VARCHAR(100) NOT NULL,
    telefone VARCHAR(20) NOT NULL
);
```

# Conexao com o Banco de Dados

## Conexao com MySQL usando Python
Para conectar o sistema ao banco de dados, foi utilizada a biblioteca `mysql-connector-python`:

```python
import mysql.connector

conexao = mysql.connector.connect(
    host="localhost",
    user="seu_usuario",
    password="sua_senha",
    database="seu_banco"
)

cursor = conexao.cursor()
```

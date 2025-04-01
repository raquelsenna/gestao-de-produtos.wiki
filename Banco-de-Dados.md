# Descrição Geral do Banco de Dados

O banco de dados armazena todas as informações necessárias para o funcionamento do Sistema de Gestão de Produtos, incluindo produtos, categorias, fornecedores e vendas.

# Modelo de Dados (DER - Diagrama Entidade Relacionamento)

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

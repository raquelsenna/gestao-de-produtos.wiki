1. Requisitos Funcionais (RF)
- **RF01** - O administrador deve acessar o sistema com email e senha.
- **RF02** - O sistema deve permitir cadastro de produtos com nome, valor, quantidade, identificação da categoria e identificação do fornecedor.
- **RF03** - O sistema deve permitir cadastro de categorias com nome.
- **RF04** - O sistema deve permitir cadastro de fornecedores com nome, email e telefone.
- **RF05** - O sistema deve permitir cadastro de vendas com data, identificação do produto e quantidade.
- **RF06** - O usuário deve poder visualizar a lista de produtos, categorias, fornecedores e vendas cadastrados.
- **RF07** - O sistema deve permitir atualização e exclusão de produtos, categorias, fornecedores e vendas cadastrados.
- **RF08** - O sistema deve permitir edição e exclusão de produtos, categorias, fornecedores e vendas cadastrados (respeitando regras de integridade).

2. Requisitos Não Funcionais (RNF)
- **RNF01 - Banco de Dados:** O sistema deve armazenar os dados em um banco de dados MySQL.
- **RNF02 - Tempo de Resposta:** O tempo de resposta para listar os produtos deve ser inferior a 2 segundos.  
- **RNF03 - Segurança:** O sistema deve garantir que apenas usuários autenticados possam cadastrar, editar ou excluir produtos, categorias, fornecedores e vendas.  
- **RNF04 - Backup:** O sistema deve realizar backups automáticos do banco de dados diariamente.  
- **RNF05 - Escalabilidade:** O sistema deve ser capaz de suportar até 1.000 produtos cadastrados sem degradação de desempenho.  
- **RNF06 - Responsividade:** A interface deve ser acessível em diferentes dispositivos (desktop, tablet e celular).  
- **RNF07 - Logs e Auditoria:** O sistema deve manter um log de todas as ações de cadastro, edição e exclusão para fins de auditoria.  
- **RNF08 - Interface Intuitiva:** O sistema deve possuir uma interface amigável e de fácil uso, seguindo boas práticas de UI/UX.  
- **RNF09 - Padrão de Codificação:** O código deve seguir as boas práticas de desenvolvimento, como PEP8 para Python.  
- **RNF10 - Compatibilidade:** O sistema deve ser compatível com os navegadores mais utilizados (Chrome, Firefox, Edge). 
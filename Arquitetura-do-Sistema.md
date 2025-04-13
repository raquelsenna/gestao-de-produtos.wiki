# Visão Geral

O sistema é estruturado em **camadas separadas por responsabilidades**, seguindo o padrão de arquitetura em camadas, e está evoluindo de uma aplicação local para uma aplicação **web com API REST**. Essa arquitetura facilita manutenção, testes, reuso de código e escalabilidade.

# Camadas da Arquitetura

```
Sistema de Gestão de Produtos (API REST)
│
├── 1️⃣ Apresentação (Front-End) 
│   └── (futuro) Aplicação web que consome a API via requisições HTTP
│
├── 2️⃣ Aplicação / API (Controller)
│   └── Rotas que recebem requisições, validam dados e chamam os serviços
│
├── 3️⃣ Regras de Negócio (Service Layer)
│   └── Lógica do sistema: cadastro, atualização, cálculos, validações
│
├── 4️⃣ Persistência (Repository)
│   └── Interações com o banco de dados via SQL/MySQL Connector
│
├── ⚙️ Configuração
│   └── Conexão com banco, variáveis de ambiente, etc.
```

# Fluxo das Requisições
1. O usuário acessa a interface web.
2. A interface envia uma requisição (ex: POST /produtos).
3. O controller da API recebe, valida e chama o service.
4. O service aplica regras de negócio e interage com o repositório.
5. O repositório faz consultas no banco e retorna o resultado.

# Tecnologias Envolvidas
| Camada         | Tecnologia |
| -------------  | ---------- |
| Frond-end      | HTML, CSS, JavaScript ou React (futuro) |
| API            | Flask ou FastAPI (futuro) |
| Banco de Dados | MySQL |
| Comunicação    | JSON via HTTP (REST) |
| Organização    | Padrão MVC desacoplado (Controller, Service, Repository) |


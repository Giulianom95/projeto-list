# �� Projeto Lista de Tarefas

Um sistema de gerenciamento de tarefas desenvolvido com **Spring Boot** e **PostgreSQL**, implementando operações CRUD completas através de uma API REST.

## 🚀 Tecnologias Utilizadas

- **Java 17**
- **Spring Boot 3.5.5**
- **Spring Data JPA**
- **PostgreSQL**
- **Lombok**
- **Maven**

## �� Funcionalidades

- ✅ **Criar** nova tarefa
- 📖 **Listar** todas as tarefas
- 🔍 **Buscar** tarefa por ID
- ✏️ **Atualizar** tarefa existente
- 🗑️ **Deletar** tarefa

## 🏗️ Arquitetura do Projeto

src/main/java/dev/juju/projeto_lista/
├── controller/
│ └── TarefaController.java # Endpoints REST
├── model/
│ └── Tarefa.java # Entidade JPA
├── repository/
│ └── TarefaRepository.java # Interface JPA Repository
├── service/
│ └── TarefaService.java # Lógica de negócio
└── ProjetoListaApplication.java # Classe principal

## ��️ Modelo de Dados

### Entidade Tarefa
```java
@Entity
@Table(name = "tb_tarefas")
public class Tarefa {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    private String descricao;
    private boolean concluida;
}
```

## �� Configuração

### 1. Banco de Dados
Configure o PostgreSQL no arquivo `application.properties`:

```properties
spring.datasource.url=jdbc:postgresql://localhost:5432/todolist
spring.datasource.username=postgres
spring.datasource.password=sua_senha
spring.jpa.hibernate.ddl-auto=update
```

### 2. Executar o Projeto
```bash
# Clonar o repositório
git clone https://github.com/seu-usuario/projeto-lista.git

# Entrar no diretório
cd projeto-lista

# Executar com Maven
./mvnw spring-boot:run

# Ou executar o JAR
java -jar target/projeto-lista-0.0.1-SNAPSHOT.jar
```

## 📡 API Endpoints

A aplicação roda na porta **8082** por padrão.

### Base URL

http://localhost:8082/tarefa


### Endpoints Disponíveis

| Método | Endpoint | Descrição | Body |
|--------|----------|-----------|------|
| `POST` | `/tarefa` | Criar nova tarefa | JSON |
| `GET` | `/tarefa` | Listar todas as tarefas | - |
| `GET` | `/tarefa/{id}` | Buscar tarefa por ID | - |
| `PUT` | `/tarefa/tarefas/{id}` | Atualizar tarefa | JSON |
| `DELETE` | `/tarefa/{id}` | Deletar tarefa | - |

## 📝 Exemplos de Uso

### 1. Criar Nova Tarefa
```http
POST http://localhost:8082/tarefa
Content-Type: application/json

{
  "descricao": "Estudar Spring Boot",
  "concluida": false
}
```

### 2. Listar Todas as Tarefas
```http
GET http://localhost:8082/tarefa
```

### 3. Buscar Tarefa por ID
```http
GET http://localhost:8082/tarefa/1
```

### 4. Atualizar Tarefa
```http
PUT http://localhost:8082/tarefa/tarefas/1
Content-Type: application/json

{
  "descricao": "Estudar Spring Boot e JPA",
  "concluida": true
}
```

### 5. Deletar Tarefa
```http
DELETE http://localhost:8082/tarefa/1
```

## �� Respostas da API

### Sucesso
- **200 OK**: Operação realizada com sucesso
- **204 No Content**: Deletar tarefa (sem conteúdo)

### Erro
- **404 Not Found**: Tarefa não encontrada
- **400 Bad Request**: Dados inválidos

## 🧪 Testando com Postman

1. Importe a coleção do Postman (se disponível)
2. Configure a variável `baseUrl` como `http://localhost:8082`
3. Execute os endpoints na ordem desejada

## 📦 Dependências Principais

```xml
<dependencies>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-data-jpa</artifactId>
    </dependency>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-web</artifactId>
    </dependency>
    <dependency>
        <groupId>org.postgresql</groupId>
        <artifactId>postgresql</artifactId>
        <scope>runtime</scope>
    </dependency>
    <dependency>
        <groupId>org.projectlombok</groupId>
        <artifactId>lombok</artifactId>
        <optional>true</optional>
    </dependency>
</dependencies>
```

## �� Próximos Passos

- [ ] Implementar validações de entrada
- [ ] Adicionar autenticação e autorização
- [ ] Implementar paginação na listagem
- [ ] Adicionar filtros por status
- [ ] Criar testes unitários
- [ ] Implementar documentação com Swagger

## ��‍💻 Desenvolvedor

**Giuliano mario** - Desenvolvedor Java

## 📄 Licença

Este projeto está sob a licença MIT. Veja o arquivo [LICENSE](LICENSE) para mais detalhes.

---

⭐ **Se este projeto te ajudou, deixe uma estrela!**

# Work Order Service - NoSQL (MongoDB)

Microserviço responsável pelo gerenciamento de ordens de serviço da oficina usando **MongoDB** como banco de dados NoSQL.

> **Fase 4 - Tech Challenge FIAP**  
> Implementação alternativa do Work Order Service usando MongoDB em vez de PostgreSQL, demonstrando a capacidade de trabalhar com bancos de dados relacionais (SQL) e não-relacionais (NoSQL).

## 📋 Características

- **Port**: 8087 (diferente do V1 PostgreSQL que usa 8086)
- **Database**: MongoDB Atlas (Cloud)
- **ID Type**: String (ObjectId do MongoDB)
- **Security**: Spring Security com JWT
- **API Documentation**: Swagger UI disponível em `/swagger-ui.html`

## 🎯 Diferenças em relação ao V1 (PostgreSQL)

| Aspecto | V1 (PostgreSQL) | V2 (MongoDB) |
|---------|-----------------|--------------|
| **Porta** | 8086 | 8087 |
| **Banco** | PostgreSQL | MongoDB Atlas |
| **ID** | `Long` (auto-increment) | `String` (ObjectId) |
| **Persistência** | JPA/Hibernate | Spring Data MongoDB |
| **Anotações** | `@Entity`, `@Table` | `@Document` |
| **Relacionamentos** | `@ManyToOne`, `@OneToMany` | Documentos embarcados |
| **Repository** | `JpaRepository` | `MongoRepository` |
| **Transações** | `@Transactional` | Não usa (MongoDB ACID) |

## 🚀 Funcionalidades

### Gerenciamento de Ordens de Serviço

- Criar, listar, atualizar e deletar ordens de serviço
- Atribuir mecânico a uma OS
- Diagnosticar, executar, finalizar e entregar veículo
- Adicionar/remover serviços e produtos

### Endpoints Principais

> **Nota:** Todos os endpoints usam `String` para IDs (ObjectId do MongoDB)

- `POST /api/ordens-servico` - Criar OS
- `GET /api/ordens-servico` - Listar todas (com filtro por status)
- `GET /api/ordens-servico/{id}` - Buscar por ID (String)
- `PUT /api/ordens-servico/{id}` - Atualizar OS
- `DELETE /api/ordens-servico/{id}` - Deletar OS
- `GET /api/ordens-servico/por-cliente/{clienteId}` - Buscar por cliente (Long)
- `GET /api/ordens-servico/por-veiculo/{veiculoId}` - Buscar por veículo (Long)
- `GET /api/ordens-servico/por-mecanico/{mecanicoId}` - Buscar por mecânico (Long)
- `PUT /api/ordens-servico/{id}/atribuir-mecanico` - Atribuir mecânico
- `PUT /api/ordens-servico/{id}/diagnosticar` - Diagnosticar OS
- `PUT /api/ordens-servico/{id}/executar` - Iniciar execução
- `PUT /api/ordens-servico/{id}/finalizar` - Finalizar OS
- `PUT /api/ordens-servico/{id}/entregar` - Entregar veículo
- `POST /api/ordens-servico/{id}/servicos` - Adicionar serviços
- `DELETE /api/ordens-servico/{id}/servicos` - Remover serviços
- `POST /api/ordens-servico/{id}/produtos` - Adicionar produtos
- `DELETE /api/ordens-servico/{id}/produtos` - Remover produtos

## 📊 Fluxo de Status

```
RECEBIDA → EM_DIAGNOSTICO → AGUARDANDO_APROVACAO → 
EM_EXECUCAO → FINALIZADA → ENTREGUE
```

## 🔔 Eventos

- **CalcularOrcamentoEvent**: Publicado após criar/diagnosticar OS
- **VeiculoDisponivelEvent**: Publicado após finalizar OS

## 🔗 Integração com Outros Serviços

- **Customer Service (8081)**: Valida clientes e veículos via Feign Client
- **Catalog Service (8083)**: Valida serviços e produtos via Feign Client
- **Auth Service**: Valida usuários e roles via JWT

> **Nota:** Os Feign Clients estão temporariamente comentados para permitir testes isolados. Descomentar quando integrar com o ambiente completo.

## 🗄️ Estrutura do Documento MongoDB

```json
{
  "_id": "6994e22cbf3e25fb9590f736",
  "status": "RECEBIDA",
  "data_criacao": "2026-02-17T18:48:28.09",
  "data_inicio_execucao": null,
  "data_termino_execucao": null,
  "data_entrega": null,
  "observacoes": "Teste",
  "veiculo_id": 1,
  "cliente_id": 1,
  "mecanico_id": null,
  "orcamento_id": null,
  "servicos_ids": [1, 2],
  "itens": [
    {
      "produto_catalogo_id": 1,
      "quantidade": 2,
      "preco_unitario": 45.90
    }
  ]
}
```

## 💻 Como Executar

### Pré-requisitos

- Java 21
- Maven 3.9+
- MongoDB Atlas (ou MongoDB local)

### Configuração

1. Configure a URI do MongoDB no `application-local.yml`:

```yaml
spring:
  data:
    mongodb:
      uri: mongodb+srv://usuario:senha@cluster.mongodb.net/workorder_db
```

2. Execute o serviço:

```bash
# Definir profile local
$env:SPRING_PROFILES_ACTIVE="local"  # Windows PowerShell
# export SPRING_PROFILES_ACTIVE=local  # Linux/Mac

# Executar
mvn spring-boot:run
```

3. Acesse:
   - API: `http://localhost:8087`
   - Swagger: `http://localhost:8087/swagger-ui.html`
   - Health: `http://localhost:8087/actuator/health`

## 🔧 Configurações de Ambiente

### Profiles Disponíveis

- **local**: Desenvolvimento local (MongoDB Atlas, Eureka desabilitado)
- **docker**: Docker Compose (MongoDB local)
- **k8s**: Kubernetes (MongoDB Atlas via Secret)

### Variáveis de Ambiente

| Variável | Descrição | Padrão |
|----------|-----------|--------|
| `SERVER_PORT` | Porta do servidor | 8087 |
| `MONGODB_URI` | URI de conexão MongoDB | mongodb://localhost:27017/workorder_db |
| `JWT_SECRET` | Chave secreta JWT | (definido no yml) |
| `EUREKA_URL` | URL do Eureka Server | http://localhost:8761/eureka/ |

## 🐳 Docker

```bash
# Build
docker build -t work-order-service-nosql:latest .

# Run
docker run -p 8087:8087 \
  -e MONGODB_URI=mongodb+srv://... \
  -e JWT_SECRET=... \
  work-order-service-nosql:latest
```

## ☸️ Kubernetes

```bash
# Aplicar manifests
kubectl apply -f k8s/

# Verificar status
kubectl get pods -l app=work-order-service-nosql
kubectl logs -f deployment/work-order-service-nosql
```

## 📝 Notas de Desenvolvimento

### Estado Atual (Temporário)

Para facilitar testes isolados, as seguintes modificações temporárias foram feitas:

1. **Feign Clients comentados** no `OrdemServicoServiceImpl.java`
   - Descomentar quando integrar com customer-service e catalog-service

2. **Security desabilitado** no `SecurityConfig.java`
   - `.anyRequest().permitAll()` para testes sem token
   - Restaurar regras de roles quando integrar com auth-service

3. **@EnableMethodSecurity comentado**
   - Descomentar quando restaurar Security completo

### Próximos Passos

- [ ] Descomentar Feign Clients
- [ ] Restaurar Security JWT completo
- [ ] Testar integração com outros serviços
- [ ] Configurar CI/CD workflows
- [ ] Criar Kubernetes manifests
- [ ] Documentar comparação de performance SQL vs NoSQL

## 🤝 Contribuindo

1. Clone o repositório
2. Crie uma branch: `git checkout -b feature/nova-funcionalidade`
3. Commit suas mudanças: `git commit -m 'feat: adiciona nova funcionalidade'`
4. Push para a branch: `git push origin feature/nova-funcionalidade`
5. Abra um Pull Request

## 📄 Licença

Este projeto faz parte do Tech Challenge - Fase 4 da FIAP.

## 👥 Time

**Grupo 36 - FIAP SOAT**

---

**Tech Challenge - Fase 4**  
Demonstração de arquitetura híbrida SQL + NoSQL para gerenciamento de ordens de serviço.

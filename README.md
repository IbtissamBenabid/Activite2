# Microservice Banque (Activite2)

Ce projet implémente un micro-service simple de gestion de comptes bancaires.

Points fournis:
- Spring Boot (Web, Data JPA, H2, Lombok)
- Entité JPA `Compte`
- `CompteRepository` (Spring Data JPA + Spring Data REST exposition)
- Tests pour la couche DAO (exemples)
- Web service REST CRUD
- OpenAPI/Swagger UI
- GraphQL endpoint

How to run locally (requires JDK 17 and Maven):

```powershell
cd c:\Users\hp\Desktop\microservices\Activite2
mvn spring-boot:run
```

H2 Console: http://localhost:8080/h2-console
Swagger UI: http://localhost:8080/swagger-ui/index.html
Spring Data REST contas: http://localhost:8080/comptes
GraphQL: http://localhost:8080/graphiql (if graphiql enabled by Spring Boot starter)

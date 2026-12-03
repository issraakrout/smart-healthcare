# Smart Healthcare : Hôpital connecté & suivi à domicile

Projet SOC : 4 services (SOAP, REST, GraphQL, gRPC) + orchestrateur + API Gateway + client web, tout en Node.js.

## Architecture
Client Web (3000) -> API Gateway (8080) -> SOAP 4001 | REST 4002 | GraphQL 4003 | Orchestrateur 4004
Orchestrateur -> gRPC 50051 (abonnement aux alertes), SOAP, REST, GraphQL.   Capteur virtuel -> gRPC.

## Option A : Docker (recommandé)
    docker compose up --build
Client : http://localhost:3000   Gateway : http://localhost:8080/api/health

## Option B : sans Docker
    npm run install:all
    npm install            # installe concurrently
    npm run dev            # lance les 6 backends
    npm run sensor         # (autre terminal) capteur IoT virtuel
    npm run client         # (autre terminal) client sur http://localhost:3000

## Documentation technique
- SOAP    : soap-service/service.wsdl         (http://localhost:4001/soap?wsdl)
- REST    : rest-service/openapi.yaml         (Swagger UI : http://localhost:4002/docs)
- GraphQL : graphql-service/schema.graphql    (GraphiQL : http://localhost:4003/graphql)
- gRPC    : grpc-service/telemetry.proto

## Démo du workflow
Onglet "Alertes & Workflow" -> "Envoyer valeur critique" :
1. gRPC : alerte détectée  2. SOAP : droits CNAM + feuille de soins
3. REST : RDV d'urgence + ambulance  4. GraphQL : fiche d'intervention consolidée.
Tests rapides : fichier tests.http (extension REST Client).
Patient P003 a des droits CNAM expirés : bon cas pour montrer le cas d'erreur/WARN.

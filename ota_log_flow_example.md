# OTA Architecture Log Flow Example

This file demonstrates a **sample log flow** in an Online Travel Agency
(OTA) platform, from **Frontend → API Gateway → Microservices → Supplier
Integrations → Response**.

## 1. Frontend Log (Web / Mobile)

``` log
2026-03-12T10:15:23.101Z INFO  [frontend]
UserID=87452 SessionID=ABX9921
Action=FlightSearch
Route=MLE-KUL
Date=2026-04-05
Device=Mobile
```

## 2. API Gateway / GraphQL Log

``` log
2026-03-12T10:15:23.205Z INFO  [api-gateway]
RequestID=REQ-448721
Endpoint=/graphql
Operation=searchFlights
UserID=87452
Status=ForwardedToSearchService
Latency=12ms
```

## 3. Search Microservice Log

``` log
2026-03-12T10:15:23.315Z INFO  [search-service]
RequestID=REQ-448721
Action=FlightAvailabilitySearch
Origin=MLE
Destination=KUL
Passengers=2
SupplierCalls=3
```

## 4. Supplier Integration Logs

### Amadeus (SOAP)

``` log
2026-03-12T10:15:23.522Z INFO  [supplier-adapter]
RequestID=REQ-448721
Supplier=Amadeus
Protocol=SOAP
Action=AirShoppingRQ
Status=RequestSent
```

### Sabre (REST)

``` log
2026-03-12T10:15:23.781Z INFO  [supplier-adapter]
RequestID=REQ-448721
Supplier=Sabre
Protocol=REST
Endpoint=/v2/flights/search
Status=RequestSent
```

## 5. Supplier Response Log

``` log
2026-03-12T10:15:24.202Z INFO  [supplier-adapter]
RequestID=REQ-448721
Supplier=Amadeus
FlightsReturned=42
ResponseTime=680ms
Status=Success
```

## 6. Aggregation Service Log

``` log
2026-03-12T10:15:24.301Z INFO  [search-service]
RequestID=REQ-448721
ResultsAggregated=68
BestPrice=USD 345
Currency=USD
Status=ReadyForFrontend
```

## 7. Frontend Response Log

``` log
2026-03-12T10:15:24.412Z INFO  [frontend]
RequestID=REQ-448721
ResultsDisplayed=68
LoadTime=1.3s
UserID=87452
```

------------------------------------------------------------------------

## Simplified Flow

Frontend → API Gateway → Search Service → Supplier Integrations →
Aggregation → Frontend

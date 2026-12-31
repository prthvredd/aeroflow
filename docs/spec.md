\# AeroFlow spec



A flight operations platform: users search flights and reserve seats, aircraft positions stream in live, and an AI assistant answers questions about flights and reservations. All data is public or synthetic.



\## Services



| Service | Port | Purpose | Storage |

|---|---|---|---|

| api-gateway | 8080 | Single entry point, routing, JWT check, rate limit | none |

| discovery-server | 8761 | Eureka service registry | none |

| auth-service | 8081 | Users, login, JWT access and refresh tokens | PostgreSQL |

| flight-service | 8082 | Airports, flights, seats, search | PostgreSQL, Redis cache |

| reservation-service | 8083 | Reserve and cancel seats | PostgreSQL |

| tracking-service | 8084 | Consumes aircraft positions, latest position per aircraft | Redis, PostgreSQL |

| notification-service | 8085 | Reservation confirmed, flight delayed | none |

| ai-assistant-service | 8086 | LLM with tools that call the other services | none |

| position-simulator | 8087 | Emits synthetic aircraft positions | none |



Each service owns its own database. No shared tables.



\## Flow



```

Client -> api-gateway -> auth / flight / reservation / tracking / ai-assistant

reservation-service -> flight-service (Feign, circuit breaker)

reservation-service -> event: ReservationConfirmed -> notification-service

position-simulator -> Kafka topic: aircraft.positions -> tracking-service

flight-service / tracking-service -> event: FlightDelayed -> notification-service

ai-assistant-service -> tools -> flight / reservation / tracking (as the logged-in user)

```



\## Entities



\- \*\*User\*\* (auth): id, email, password\_hash, role, created\_at

\- \*\*Airport\*\* (flight): code (IATA), name, city, latitude, longitude

\- \*\*Flight\*\* (flight): id, number, origin, destination, departure, arrival, status, aircraft\_type

\- \*\*Seat\*\* (flight): id, flight\_id, seat\_number, class, status

\- \*\*Reservation\*\* (reservation): id, user\_id, flight\_id, seat\_id, status, created\_at

\- \*\*AircraftPosition\*\* (tracking): aircraft\_id, flight\_id, latitude, longitude, altitude, speed, timestamp



\## Endpoints (v1)



\- auth: POST /api/auth/register, POST /api/auth/login, POST /api/auth/refresh

\- flight: GET /api/flights?from=\&to=\&date=, GET /api/flights/{id}, GET /api/airports

\- reservation: POST /api/reservations, GET /api/reservations/me, DELETE /api/reservations/{id}

\- tracking: GET /api/tracking/{flightId}/position, GET /api/tracking/{flightId}/history

\- ai-assistant: POST /api/assistant/ask



\## Rules



\- JWT checked at the gateway. Services trust the gateway but also validate the token.

\- All consumers are idempotent. Failed messages go to a dead-letter topic.

\- Every service has tests and a /actuator/health endpoint.

\- No HAL data, designs, or internal terms. Public airports and generic aircraft types only.



\## Build order



1\. auth-service

2\. discovery-server and api-gateway

3\. flight-service

4\. reservation-service

5\. messaging and notification-service

6\. position-simulator and tracking-service

7\. ai-assistant-service

8\. Docker Compose, CI, README, demo video


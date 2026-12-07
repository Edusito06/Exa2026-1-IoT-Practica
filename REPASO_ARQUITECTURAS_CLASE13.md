# Repaso: monolito, SOA, microservicios y Clase 13

1. [Comparación rápida](#1-comparación-rápida)
2. [Monolito](#2-monolito)
3. [SOA](#3-soa)
4. [Microservicios](#4-microservicios)
5. [Clase 13: gateway, resiliencia y Swagger](#5-clase-13-gateway-resiliencia-y-swagger)
6. [Cómo dibujarlo en el examen](#6-cómo-dibujarlo-en-el-examen)

Los tres diagramas resuelven **el mismo proyecto**, para ver qué cambia de una arquitectura a otra.

> **Proyecto de ejemplo: ParkIoT (estacionamiento inteligente).** Los conductores ven espacios libres,
> reservan y pagan desde una app. Los sensores avisan si un espacio está ocupado. El administrador usa un portal web.

## 1. Comparación rápida

| | Monolito | SOA | Microservicios |
|---|---|---|---|
| **Qué es** | Una sola aplicación con todo | Servicios grandes y reutilizables, normalmente unidos por un bus (ESB) | Servicios pequeños, uno por función de negocio |
| **¿Distribuida?** | No | Sí | Sí |
| **Comunicación** | Llamadas a métodos | ESB, a menudo SOAP/XML | REST/JSON o eventos |
| **Base de datos** | Una | Suele ser compartida | Una por servicio |
| **Despliegue** | Todo junto | Por servicio, pero coordinado con el ESB | Cada servicio por separado |
| **Escalado** | Se replica la aplicación completa | Por servicio grande | Solo el servicio que lo necesita |
| **Si algo falla** | Puede caer todo | Si cae el ESB, se corta la comunicación | Se aísla, si hay circuit breaker |
| **Consistencia** | Fuerte (ACID) | Fuerte si comparten BD | Eventual entre servicios |
| **Complejidad operativa** | Baja | Alta | Alta |
| **Cuándo usarla** | Equipo o proyecto pequeño | Integrar sistemas existentes de una empresa | Sistema grande, varios equipos, carga desigual |

**Para recordar:** monolito = todo junto. SOA = **integrar y reutilizar**. Microservicios = **independencia**.

## 2. Monolito

Toda la lógica está en un solo programa y se despliega como una unidad.

```mermaid
flowchart TB
    APP["App Android<br/>(conductor)"]
    WEB["Portal web<br/>(administrador)"]
    SEN["Sensores IoT"]

    subgraph MONO["ParkIoT: una sola aplicación Spring Boot :8080"]
        API["Controladores REST"]
        USU["Módulo Usuarios"]
        RES["Módulo Reservas"]
        PAG["Módulo Pagos"]
        ESP["Módulo Espacios"]
        API --> USU
        API --> RES
        API --> PAG
        API --> ESP
    end

    DB[("MySQL única")]

    APP -->|HTTPS| API
    WEB -->|HTTPS| API
    SEN -->|HTTP| API
    USU --> DB
    RES --> DB
    PAG --> DB
    ESP --> DB
```

| Ventajas | Desventajas |
|---|---|
| Simple de desarrollar, probar y desplegar | Un cambio pequeño obliga a desplegar todo |
| Rápido: los módulos se llaman en memoria, sin red | Se escala completo aunque solo un módulo tenga carga |
| Transacciones ACID sencillas (una sola BD) | Un error grave (por ejemplo, falta de memoria) tumba todo |
| Barato de operar | Al crecer, el código se acopla; una sola tecnología |

**En ParkIoT:** si los sensores saturan el módulo Espacios, también se vuelven lentos los pagos.

## 3. SOA

*Service-Oriented Architecture*. Servicios grandes que se comunican mediante un **ESB** (*Enterprise Service Bus*),
que enruta y traduce mensajes. Es útil para conectar sistemas que la empresa ya tiene.

```mermaid
flowchart TB
    APP["App Android"]
    WEB["Portal web"]
    SEN["Sensores IoT"]

    ESB{{"ESB: bus de servicios<br/>enruta, transforma y orquesta"}}

    subgraph SERV["Servicios empresariales"]
        CLI["Servicio Clientes<br/>(usuarios y vehículos)"]
        OPE["Servicio Operaciones<br/>(espacios y reservas)"]
        FIN["Servicio Finanzas<br/>(pagos y facturas)"]
    end

    ERP["ERP antiguo<br/>de la empresa"]
    DB[("BD compartida")]

    APP -->|REST| ESB
    WEB -->|REST| ESB
    SEN -->|MQTT| ESB
    ESB <-->|SOAP| CLI
    ESB <-->|SOAP| OPE
    ESB <-->|SOAP| FIN
    ESB <-->|Adaptador| ERP
    CLI --> DB
    OPE --> DB
    FIN --> DB
```

| Ventajas | Desventajas |
|---|---|
| Reutiliza servicios en toda la empresa | El ESB es cuello de botella y punto único de falla si no se replica |
| Integra sistemas antiguos y protocolos distintos | El ESB acumula lógica y se vuelve difícil de mantener |
| Contratos formales (WSDL) y gobierno central | SOAP/XML es más pesado que REST/JSON |
| Más modular que un monolito | La BD compartida acopla los servicios |

**En ParkIoT:** conviene si la empresa ya tiene un ERP y otros sistemas que deben usar los mismos servicios.

## 4. Microservicios

Cada servicio cubre una función, tiene su propia BD y se despliega y escala por separado.

```mermaid
flowchart TB
    APP["App Android"]
    WEB["Portal web"]
    SEN["Sensores IoT"]

    subgraph RED["Red interna"]
        GW["API Gateway :8090<br/>autentica, enruta y balancea"]
        EUR["Eureka Server :8761"]
        MQ[["Broker MQTT"]]

        USU["service-usuarios :8010"]
        RES["service-reservas :8020<br/>Feign + circuit breaker"]
        PAG["service-pagos :8030"]
        ESP["service-espacios<br/>2 instancias :8040 y :8041"]

        DBU[("BD usuarios<br/>MySQL")]
        DBR[("BD reservas<br/>MySQL")]
        DBP[("BD pagos<br/>MySQL")]
        DBE[("BD espacios<br/>MongoDB")]
    end

    APP -->|HTTPS| GW
    WEB -->|HTTPS| GW
    SEN -->|MQTT| MQ
    MQ -->|eventos| ESP

    GW -->|REST| USU
    GW -->|REST| RES
    GW -->|REST| PAG
    GW -->|REST| ESP
    RES -->|Feign + CB| ESP
    RES -->|Feign + CB| PAG

    USU --> DBU
    RES --> DBR
    PAG --> DBP
    ESP --> DBE

    GW -.->|consulta| EUR
    USU -.->|registro| EUR
    RES -.->|registro| EUR
    PAG -.->|registro| EUR
    ESP -.->|registro| EUR
```

Flecha continua: datos o peticiones. Flecha punteada: registro y consulta en Eureka. CB: circuit breaker.

| Ventajas | Desventajas |
|---|---|
| Se escala solo el servicio con carga | La red agrega latencia y puede fallar |
| Despliegue independiente por equipo | Consistencia eventual; transacciones difíciles (patrón saga) |
| Aísla fallos con circuit breaker | Depurar y monitorear es más complejo |
| Cada servicio puede usar otra tecnología o BD | Más infraestructura: gateway, registro, contenedores |

**En ParkIoT:** si los sensores generan mucha carga, se levanta otra instancia de `service-espacios` sin tocar pagos.

### Qué pasa al reservar un espacio

```mermaid
sequenceDiagram
    actor C as Conductor
    participant G as API Gateway
    participant R as service-reservas
    participant E as service-espacios
    participant P as service-pagos

    Note over G,P: Las direcciones se obtienen de Eureka
    C->>G: POST /api/reservas
    G->>R: POST /reservas
    R->>E: ¿Espacio libre? (Feign)
    E-->>R: Sí
    R->>P: Cobrar (Feign)
    alt Pagos responde
        P-->>R: Pago aprobado
        R-->>C: 201 Reserva confirmada
    else Pagos no responde o circuito abierto
        R-->>C: 202 Reserva pendiente de pago (fallback)
    end
```

La respuesta también regresa por el gateway; se omite para simplificar.

### Arquitectura del examen 2026-1 (la de este repo)

```mermaid
flowchart TB
    C["Cliente: navegador o Postman"]
    subgraph RED["Red interna"]
        G["API Gateway :8080"]
        D["Discovery (Eureka) :8761"]
        B["service-buscar-hr :8044"]
        L["service-employee-hr :8074"]
        M[("MySQL hr :3306")]
    end
    C -->|REST| G
    G -->|"lb://"| B
    G -->|"lb://"| L
    B -->|Feign| L
    L -->|JPA| M
    G -.-> D
    B -.-> D
    L -.-> D
```

## 5. Clase 13: gateway, resiliencia y Swagger

### Balanceador y gateway

- **Balanceador de carga:** reparte el trabajo entre varios servidores. Funciones: distribución del tráfico,
  alta disponibilidad, escalabilidad y manejo de sesiones.
- **Gateway:** punto de entrada a la red interna. Funciones: autenticación y autorización, enrutamiento,
  transformación de protocolo (HTTP a gRPC), monitoreo y logging, balanceo de carga.
- **Diferencia:** el gateway decide **a qué servicio** va la petición; el balanceador, **a qué instancia**.
- Zuul y Hystrix (Netflix) son para Spring Boot < 2.4. Desde 2.4 se usan **Spring Cloud Gateway** y **Resilience4j**.

### Crear el gateway

Dependencias: Gateway + Eureka Discovery Client.

```xml
<dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-starter-gateway-server-webmvc</artifactId>
</dependency>
<dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-starter-netflix-eureka-client</artifactId>
</dependency>
```

```yaml
server:
  port: 8090
spring:
  application:
    name: api-gateway
  cloud:
    gateway:
      server:
        webmvc:
          routes:
            # /api/addition/2/20 -> /addition/2/20
            - id: service-addition
              uri: lb://service-addition
              predicates:
                - Path=/api/addition/**
              filters:
                - StripPrefix=1

            # /api/calculator/2/20 -> /addcalculator/2/20
            - id: service-calculator-get
              uri: lb://service-calculator
              predicates:
                - Path=/api/calculator/**
                - Method=GET
              filters:
                - StripPrefix=2
                - PrefixPath=/addcalculator
```

- `id`: único. `uri: lb://nombre`: busca el servicio en Eureka y balancea.
- `predicates`: **cuándo** aplica la ruta. `filters`: **qué se modifica**.
- `StripPrefix=N` quita los primeros N segmentos; `PrefixPath` agrega uno al inicio.

> ⚠️ **La dependencia y el prefijo del YAML deben coincidir.** Si no, el gateway arranca pero responde 404.
>
> | | Dependencia termina en | Prefijo |
> |---|---|---|
> | Clase 13 | `gateway-server-webmvc` | `spring.cloud.gateway.server.webmvc.routes` |
> | Proyecto de este repo | `gateway-server-webflux` | `spring.cloud.gateway.server.webflux.routes` |
>
> El texto rojo de la lámina 11 dice `gateway: mvc: routes`, pero el código usa `server: webmvc: routes`. Seguir el código.

### Circuit breaker (Resilience4j)

Evita la **falla en cascada**: si un servicio tarda, lanza una excepción o no está disponible, se deja de llamarlo
y se devuelve una respuesta alternativa (*fallback*).

```mermaid
stateDiagram-v2
    direction LR
    state "Cerrado (normal)" as Cerrado
    state "Semiabierto (prueba)" as Semi
    state "Abierto (no llama)" as Abierto
    [*] --> Cerrado
    Cerrado --> Abierto: fallas llegan al umbral
    Abierto --> Semi: pasa el tiempo de espera
    Semi --> Cerrado: pruebas bien
    Semi --> Abierto: pruebas mal
```

| Parámetro | Por defecto | En la clase | Significado |
|---|---|---|---|
| `sliding-window-size` | 100 | 10 | Últimas llamadas que se evalúan |
| `minimum-number-of-calls` | 100 | 5 | Mínimo de llamadas antes de calcular la tasa |
| `failure-rate-threshold` | 50 % | 50 | Porcentaje de fallas que abre el circuito |
| `wait-duration-in-open-state` | 60 s | 10 s | Tiempo que permanece abierto |
| `permitted-number-of-calls-in-half-open-state` | 10 | 3 | Llamadas de prueba en semiabierto |
| `slow-call-rate-threshold` | 100 % | – | Porcentaje de llamadas lentas que abre el circuito |
| `slow-call-duration-threshold` | 60 s | – | Desde cuándo una llamada es lenta |
| `timeout-duration` (timelimiter) | – | 5 s | Tiempo máximo de espera |

Se agrega en el servicio que **llama** a otro:

```xml
<dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-starter-circuitbreaker-resilience4j</artifactId>
</dependency>
```

```java
@RestController
public class CalculatorController {

    @Autowired
    private ServiceAdditionClient serviceAdditionClient;

    final CircuitBreakerFactory circuitBreakerFactory;

    public CalculatorController(CircuitBreakerFactory circuitBreakerFactory) {
        this.circuitBreakerFactory = circuitBreakerFactory;
    }

    @GetMapping("/addcalculator/{item_a}/{item_b}")
    public String addCalculator(@PathVariable("item_a") int item_a,
                                @PathVariable("item_b") int item_b) {
        // Mismo nombre que en resilience4j.circuitbreaker.instances
        CircuitBreaker breaker = circuitBreakerFactory.create("addcalculator");

        return breaker.run(() -> {
            return "Calculator : " + serviceAdditionClient.addition(item_a, item_b);
        }, throwable -> {
            return "Calculator : Wait";   // fallback
        });
    }
}
```

Los imports de `CircuitBreaker` y `CircuitBreakerFactory` son de `org.springframework.cloud.client.circuitbreaker`.

```yaml
management:
  endpoints:
    web:
      exposure:
        include: health,beans,loggers,info
  health:
    circuitbreakers:
      enabled: true
  endpoint:
    health:
      show-details: always

resilience4j:
  circuitbreaker:
    metrics:
      enabled: true
    instances:
      addcalculator:
        sliding-window-type: COUNT_BASED
        sliding-window-size: 10
        minimum-number-of-calls: 5
        failure-rate-threshold: 50
        wait-duration-in-open-state: 10s
        permitted-number-of-calls-in-half-open-state: 3
        automatic-transition-from-open-to-half-open-enabled: true
        register-health-indicator: true
  timelimiter:
    configs:
      defaults:
        timeout-duration: 5s
```

**Prueba:** apagar `service-addition` y abrir `http://localhost:8090/api/calculator/1/4`: responde `Calculator : Wait`.
El estado (`CLOSED`, `OPEN`, `HALF_OPEN`) se ve en `http://localhost:8020/actuator/health` (requiere Actuator).

### Documentación con Swagger / OpenAPI

Describe endpoints, parámetros y respuestas a partir del código. **Swagger UI** permite probarlos desde el navegador
("Try it out"), sin Postman. Otras opciones: Redoc y GraphiQL.

Dependencia, en el **gateway y en los servicios**:

```xml
<dependency>
    <groupId>org.springdoc</groupId>
    <artifactId>springdoc-openapi-starter-webmvc-ui</artifactId>
    <version>3.0.3</version>
</dependency>
```

En cada servicio:

```java
@Configuration
public class OpenApiConfig {
    @Bean
    public OpenAPI customOpenAPI() {
        return new OpenAPI()
                .info(new Info().title("Addition Service API").version("1.0.0"))
                .servers(List.of(new Server().url("/api")));
    }
}
```

En el gateway, una ruta por servicio (junto a las demás `routes`):

```yaml
            - id: addition-docs
              uri: lb://service-addition
              predicates:
                - Path=/addition-docs/v3/api-docs
              filters:
                - RewritePath=/addition-docs/v3/api-docs, /v3/api-docs
```

Y la lista que muestra Swagger UI. Esta parte no se ve en las láminas; es la configuración estándar de springdoc:

```yaml
springdoc:
  swagger-ui:
    urls:
      - name: addition-service
        url: /addition-docs/v3/api-docs
```

Se abre en `http://localhost:8090/swagger-ui/index.html`.

### YAML

- Espacios, **nunca tabs**; 2 por nivel. Formato `clave: valor`, con espacio después de los dos puntos.
- Listas con `-`, o en línea: `[1, 2, 3]`.
- Variable de entorno con valor por defecto: `${PUERTO:8080}`.
- `|` respeta los saltos de línea; `>` los junta en una sola.

## 6. Cómo dibujarlo en el examen

1. **Clientes** arriba, fuera de la red interna.
2. Rectángulo punteado "Red interna" con el **gateway** en el borde superior.
3. **Servicios** en fila, con nombre y puerto. Varias instancias: cajas apiladas.
4. **BD** como cilindro debajo de su servicio.
5. **Eureka** a un costado, con flechas punteadas.
6. Flechas continuas con etiqueta: REST, Feign, JPA, MQTT.
7. "CB" donde un servicio llama a otro, y una **leyenda**.

**Justificación modelo:**

> Elegí microservicios porque cada servicio escala y se despliega por separado. El gateway da una entrada única,
> Eureka evita direcciones fijas y el circuit breaker impide fallas en cascada. A cambio, hay más latencia,
> consistencia eventual y mayor complejidad operativa. Para un proyecto pequeño convendría un monolito, y SOA
> si el objetivo fuera integrar sistemas que la empresa ya tiene.

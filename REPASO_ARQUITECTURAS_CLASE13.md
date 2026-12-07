# Repaso: monolito, SOA, microservicios, Clase 13 y machine learning

1. [Comparación rápida](#1-comparación-rápida)
2. [Monolito](#2-monolito)
3. [SOA](#3-soa)
4. [Microservicios](#4-microservicios)
5. [Clase 13: gateway, resiliencia y Swagger](#5-clase-13-gateway-resiliencia-y-swagger)
6. [Cómo dibujarlo en el examen](#6-cómo-dibujarlo-en-el-examen)
7. [Machine learning: conceptos](#7-machine-learning-conceptos)

Los diagramas de las tres arquitecturas resuelven **el mismo proyecto**, para ver qué cambia de una arquitectura a otra.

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

![ParkIoT: monolito](diagramas/monolito.svg)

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

![ParkIoT: soa](diagramas/soa.svg)

| Ventajas | Desventajas |
|---|---|
| Reutiliza servicios en toda la empresa | El ESB es cuello de botella y punto único de falla si no se replica |
| Integra sistemas antiguos y protocolos distintos | El ESB acumula lógica y se vuelve difícil de mantener |
| Contratos formales (WSDL) y gobierno central | SOAP/XML es más pesado que REST/JSON |
| Más modular que un monolito | La BD compartida acopla los servicios |

**En ParkIoT:** conviene si la empresa ya tiene un ERP y otros sistemas que deben usar los mismos servicios.

## 4. Microservicios

Cada servicio cubre una función, tiene su propia BD y se despliega y escala por separado.

![ParkIoT: microservicios](diagramas/microservicios.svg)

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

## 7. Machine learning: conceptos

> Repaso general: no está basado en una lámina del curso. Si el profesor dio una definición propia, usar la suya.

### Qué es

**Machine learning (ML)** es la rama de la inteligencia artificial en la que un programa **aprende patrones a partir
de datos**, sin que se escriban todas las reglas a mano.

- Programación tradicional: datos + **reglas** → respuestas.
- Machine learning: datos + **respuestas** → reglas (el **modelo**).

**IA ⊃ machine learning ⊃ deep learning.** El *deep learning* usa redes neuronales de muchas capas; la *IA generativa*
crea contenido nuevo (texto, imágenes) y hoy se apoya en deep learning.

### Tipos de aprendizaje

| Tipo | Datos | Objetivo | Algoritmos | Ejemplo en ParkIoT |
|---|---|---|---|---|
| **Supervisado** | Con etiqueta (respuesta conocida) | Predecir | Regresión, árboles, KNN, SVM, redes neuronales | Predecir si habrá espacio a las 6 p. m. |
| **No supervisado** | Sin etiqueta | Encontrar grupos o patrones | K-means, PCA | Agrupar conductores por hábitos |
| **Por refuerzo** | Premios y castigos | Aprender qué acción conviene | Q-learning | Ajustar tarifas según la demanda |

**Dentro del supervisado:**
- **Clasificación:** predice una **categoría** (ocupado / libre, spam / no spam).
- **Regresión:** predice un **número** (temperatura, precio, minutos de espera).

⚠️ La **regresión logística** se usa para **clasificar**, pese a su nombre.

### Algoritmos en una línea

| Algoritmo | Idea |
|---|---|
| Regresión lineal | Ajusta una recta: `y = w·x + b` |
| Regresión logística | Da una probabilidad entre 0 y 1 para clasificar |
| Árbol de decisión | Preguntas sí/no encadenadas; fácil de explicar |
| Random forest | Muchos árboles que votan; reduce el sobreajuste |
| KNN | Clasifica según los K vecinos más cercanos |
| SVM | Busca la frontera con mayor margen entre clases |
| K-means | Forma K grupos alrededor de centroides (**no supervisado**) |
| Red neuronal | Capas de neuronas con pesos que se ajustan al entrenar |

**No confundir:** KNN es supervisado (K = vecinos); K-means es no supervisado (K = grupos).

### Flujo de un proyecto

```mermaid
flowchart TB
    A["1. Recolectar datos"] --> B["2. Limpiar y preparar"]
    B --> C["3. Dividir: entrenamiento, validación y prueba"]
    C --> D["4. Entrenar el modelo"]
    D --> E["5. Evaluar con datos nuevos"]
    E -->|Mal resultado| B
    E -->|Buen resultado| F["6. Desplegar (API o dispositivo)"]
    F --> G["7. Monitorear y reentrenar"]
    G --> A
```

- **Entrenamiento** (~70 %): el modelo aprende. **Validación** (~15 %): se ajustan hiperparámetros.
  **Prueba** (~15 %): evaluación final con datos nunca vistos. Los porcentajes son orientativos.

### Vocabulario

| Término | Significado |
|---|---|
| **Feature** (característica) | Variable de entrada: hora, día, temperatura |
| **Label** (etiqueta) | Respuesta que se quiere predecir |
| **Modelo** | Lo aprendido: función que convierte entradas en predicción |
| **Entrenamiento / inferencia** | Aprender de los datos / usar el modelo ya entrenado |
| **Parámetro** | Lo aprende el modelo (pesos) |
| **Hiperparámetro** | Lo elige la persona (K, tasa de aprendizaje, épocas) |
| **Época** | Una pasada completa por los datos de entrenamiento |
| **Función de pérdida** | Mide el error; entrenar es minimizarla |
| **Descenso de gradiente** | Método que ajusta los pesos poco a poco para reducir la pérdida |

### Overfitting y underfitting

| | Entrenamiento | Prueba | Causa | Solución |
|---|---|---|---|---|
| **Overfitting** (sobreajuste) | Muy bien | Mal | Memorizó, no generaliza (alta varianza) | Más datos, modelo más simple, regularización, *dropout* |
| **Underfitting** (subajuste) | Mal | Mal | Modelo demasiado simple (alto sesgo) | Modelo más complejo, mejores features, entrenar más |

### Métricas

| Matriz de confusión | Predijo positivo | Predijo negativo |
|---|---|---|
| **Era positivo** | VP (verdadero positivo) | FN (falso negativo) |
| **Era negativo** | FP (falso positivo) | VN (verdadero negativo) |

| Métrica | Fórmula | Pregunta que responde |
|---|---|---|
| **Accuracy** (exactitud) | (VP + VN) / total | ¿Cuánto acertó en general? |
| **Precision** | VP / (VP + FP) | De lo que marcó positivo, ¿cuánto lo era? |
| **Recall** (sensibilidad) | VP / (VP + FN) | De los positivos reales, ¿cuántos encontró? |
| **F1** | 2·P·R / (P + R) | Equilibrio entre precision y recall |

**Ejemplo:** VP = 40, FP = 10, FN = 20, VN = 30 (total 100).
Accuracy = 70/100 = **0,70**; precision = 40/50 = **0,80**; recall = 40/60 ≈ **0,67**; F1 ≈ **0,73**.

- Con clases desbalanceadas el accuracy engaña: si 99 % de los equipos está sano, decir siempre "sano" acierta el 99 %.
- Importa el **recall** si es grave no detectar (incendio, enfermedad); la **precision** si es grave una falsa alarma
  (enviar a spam un correo importante).
- En **regresión** se usan MAE, MSE, RMSE y R².

### ML en IoT: ¿nube o edge?

| | Nube | Edge / TinyML (en el dispositivo) |
|---|---|---|
| **Ventajas** | Mucha capacidad; fácil de actualizar; sirve para entrenar | Baja latencia, funciona sin internet, más privacidad, menos tráfico |
| **Desventajas** | Depende de la red; latencia; costo de enviar datos | Poca memoria y batería; modelos pequeños; actualizar muchos equipos |
| **Ejemplo** | Predecir la demanda semanal | Cámara que detecta un auto en el momento |

Lo habitual es **entrenar en la nube y hacer inferencia en el edge** (por ejemplo, con TensorFlow Lite, hoy LiteRT).

**Usos en IoT:** mantenimiento predictivo, detección de anomalías, visión por computadora, predicción de consumo, reconocimiento de voz.

### Cómo entra en la arquitectura de microservicios

El modelo se publica como un servicio más, por ejemplo `service-prediccion`:

```mermaid
flowchart TB
    APP["App Android"] -->|REST| GW["API Gateway"]
    SEN["Sensores IoT"] -->|MQTT| ESP["service-espacios"]
    GW -->|REST| ESP
    ESP -->|"Feign + circuit breaker"| ML["service-prediccion<br/>(inferencia)"]
    ESP --> DB[("Historial de ocupación")]
    DB --> TR["Entrenamiento periódico"]
    TR -->|modelo nuevo| ML
```

**Ventaja:** escala y se actualiza sin tocar lo demás. Si falla, el circuit breaker devuelve un fallback
(por ejemplo, el promedio histórico).

### Preguntas típicas

1. **¿Supervisado o no supervisado?** Si los datos tienen la respuesta, supervisado.
2. **¿Clasificación o regresión?** Categoría: clasificación. Número: regresión.
3. **99 % en entrenamiento y 60 % en prueba, ¿qué pasa?** Overfitting.
4. **¿Por qué separar datos de prueba?** Para medir si generaliza y no solo memorizó.
5. **¿Cuándo no usar ML?** Si bastan reglas simples, hay pocos datos o se necesita una respuesta exacta y explicable.

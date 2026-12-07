# Examen Final 1TEL05 2026-1: solución paso a paso en Windows

```
Cliente ──► Gateway :8080 ──┬─► service-buscar-hr :8044 ──(Feign)──┐
                            └─► service-employee-hr :8074 ◄────────┘──► MySQL "hr" :3306
            Todos se registran en ──► Discovery (Eureka) :8761
```

| Proyecto | Puerto | Nombre en Eureka | Qué hay que hacer |
|---|---|---|---|
| `EF_2026_1_Discovery` | 8761 | (no se registra) | **Crearlo desde cero**, no viene en el zip |
| `EF_2026_1_Service_Listar` | 8074 | `service-employee-hr` | Completar los `xxxx` |
| `EF_2026_1_Service_Buscar` | 8044 | `service-buscar-hr` | Completar Feign y corregir el filtro |
| `EF_2026_1_APIGateway` | 8080 | `api-gateway` | Agregar dependencias y rutas |

## Las 7 trampas (repasar esto primero)

1. **Discovery no viene en el zip.** Se crea con `@EnableEurekaServer`.
2. **Dependencia del Gateway.** Con Spring Cloud 2025.1 es `spring-cloud-starter-gateway-server-webflux`. La antigua, `spring-cloud-starter-gateway`, ya no existe y Maven da error.
3. **Prefijo de las rutas.** Es `spring.cloud.gateway.server.webflux.routes`. Con el antiguo, `spring.cloud.gateway.routes`, el gateway arranca sin errores pero responde **404 a todo**.
4. **Mayúscula o minúscula.** El código base usa `indexOf(item_a)`, que distingue mayúsculas. Hay que comparar en minúsculas.
5. **Orden descendente.** Listar devuelve ascendente y Buscar debe devolver descendente: falta invertir la lista.
6. **El POST debe responder 200.** El base devuelve `HttpStatus.CREATED` (201).
7. **Lombok con JDK 23 o superior.** Si sale `cannot find symbol getId()`, agrega `<maven.compiler.proc>full</maven.compiler.proc>` en el `pom.xml` de Listar.

> **Contradicción del enunciado:** el texto de la parte B dice *descendente*, pero su ejemplo muestra Britney y después Bruce, que es *ascendente*.
> Esta solución sigue el texto. Si pasa algo así en el examen, pregúntale al profesor. Para cambiarlo basta con borrar la línea `Collections.reverse(...)`.

---

## Paso 0. Preparar la PC

1. Descomprime el zip en una ruta corta, por ejemplo `C:\ef`.
2. En PowerShell, comprueba Java (17 o superior):
   ```powershell
   java -version
   ```
   Si no lo encuentra, indica dónde está el JDK (ajusta la ruta a la de tu PC):
   ```powershell
   $env:JAVA_HOME="C:\Program Files\Java\jdk-17"
   ```
3. En IntelliJ: **File → Open** y elige la carpeta que contiene los proyectos. Luego, en cada `pom.xml`: clic derecho → **Add as Maven Project**.
4. Empieza a descargar las dependencias cuanto antes, porque la primera vez demora.

## Paso 1. Base de datos

En **MySQL Workbench**: abre tu conexión local → **File → Open SQL Script** → `Base_de_datos_HR_2026_1.sql` → botón del rayo ⚡. El script ya crea la base `hr`.

Comprueba (debe dar **107**):
```sql
SELECT COUNT(*) FROM hr.employees;
```

## Paso 2. Discovery (proyecto nuevo)

En IntelliJ: **New Project → Spring Boot** (o https://start.spring.io). Maven, Java 17, dependencia **Eureka Server**. Usa las mismas versiones que los proyectos base: Spring Boot `4.1.0` y Spring Cloud `2025.1.2`.

`pom.xml`, dentro de `<dependencies>`:
```xml
<dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-starter-netflix-eureka-server</artifactId>
</dependency>
```

Clase principal:
```java
@SpringBootApplication
@EnableEurekaServer
public class EfDiscoveryApplication {
    public static void main(String[] args) {
        SpringApplication.run(EfDiscoveryApplication.class, args);
    }
}
```

`application.yml` (si se generó un `application.properties`, bórralo):
```yaml
spring:
  application:
    name: discovery

server:
  port: 8761

eureka:
  client:
    register-with-eureka: false
    fetch-registry: false
```

✅ Ejecútalo y abre http://localhost:8761.

## Paso 3. Service_Listar (`service-employee-hr`, 8074)

**`application.yml`**: pon el usuario y la contraseña de MySQL **de esa PC**.
```yaml
spring:
  application:
    name: service-employee-hr
  datasource:
    url:
      jdbc:mysql://localhost:3306/hr
    username:
      root
    password:
      root
# ... el bloque jpa queda igual ...
server:
  port: 8074
```

**`EmployeeController.java`**:
```java
@RestController                       // devuelve JSON, no vistas
@RequestMapping("/rh/empleado")       // prefijo comun de las rutas
public class EmployeeController {

    final EmployeeRepository employeeRepository;

    public EmployeeController(EmployeeRepository employeeRepository) {
        this.employeeRepository = employeeRepository;
    }

    @GetMapping(value="/ordenarpor/{ordercolum}", produces="application/json")
    public List<Employee> listaEmpleados(@PathVariable("ordercolum") String ordercolum)
    {
        if (ordercolum.toLowerCase().equals("firstname")) {
            ordercolum = "firstName";
        } else if (ordercolum.toLowerCase().equals("lastname")) {
            ordercolum = "lastName";
        } else if (ordercolum.toLowerCase().equals("jobtitle")) {
            ordercolum = "jobID.jobTitle";
        }
        return employeeRepository.findAll(Sort.by(Sort.Direction.ASC, ordercolum));
    }

    @GetMapping(value = {"", "/"}, produces="application/json")
    public List<Employee> listEmpleados()
    { return employeeRepository.findAll();}

    @GetMapping(value="/{id}", produces="application/json")
    public Employee infoEmpleados(@PathVariable("id") Integer id)
    {
        return employeeRepository.findById(id).get();
    }

    @PostMapping(value = {"", "/"}, consumes = "application/json", produces = "application/json")
    public ResponseEntity<HashMap<String, Object>> agregarEmpleado(
            @RequestBody Employee newEmployee) {
        employeeRepository.save(newEmployee);
        HashMap<String, Object> responseJson = new HashMap<>();
        responseJson.put("id", newEmployee.getId());
        return ResponseEntity.status(HttpStatus.OK).body(responseJson);   // antes CREATED (201)
    }
}
```

**`pom.xml`**, dentro de `<properties>` (solo hace falta con JDK 23 o superior; con 17 no molesta):
```xml
<maven.compiler.proc>full</maven.compiler.proc>
```

**Por qué `jobID.jobTitle`:** `Sort` usa los nombres de los atributos Java, no los de las columnas. `jobTitle` está en la entidad `Job`, a la que se llega por el atributo `jobID` de `Employee`.

✅ Prueba http://localhost:8074/rh/empleado/201 → Michael Hartstein.

## Paso 4. Service_Buscar (`service-buscar-hr`, 8044)

**`application.yml`**: `port: 8044`.

**`ServiceBuscarClient.java`**:
```java
@FeignClient(name = "service-employee-hr")      // nombre en Eureka, sin IP ni puerto
public interface ServiceBuscarClient {          // faltaba la palabra "interface"

    @GetMapping("/rh/empleado/ordenarpor/{ordercolum}")
    String listarOrdenado(@PathVariable("ordercolum") String ordercolum);
}
```

**`BuscarController.java`**: agrega `import java.util.Collections;` y deja el método así:
```java
@GetMapping(value="/rh/filtrarempleado/{word}/{order}",  produces="application/json")
public String listarBuscar(@PathVariable("word") String item_a,
                           @PathVariable("order") String item_b)
{
    String listar = serviceBuscarClient.listarOrdenado(item_b);

    String letra = item_a.toLowerCase();

    Gson gson = new Gson();
    Type listType = new TypeToken<List<Employee>>() {}.getType();
    ArrayList<Employee> gsonList = gson.fromJson(listar, listType);
    ArrayList<Employee> buscarempleado = new ArrayList<>();

    for (Employee employee : gsonList) {
        if (item_b.toLowerCase().equals("firstname")) {
            if (employee.getFirstName().toLowerCase().indexOf(letra) == 0) {
                buscarempleado.add(employee);
            }
        } else if (item_b.toLowerCase().equals("lastname")) {
            if (employee.getLastName().toLowerCase().indexOf(letra) == 0) {
                buscarempleado.add(employee);
            }
        } else if (item_b.toLowerCase().equals("jobtitle")) {
            if (employee.getJob().getJobTitle().toLowerCase().indexOf(letra) == 0) {
                buscarempleado.add(employee);
            }
        }
    }

    Collections.reverse(buscarempleado);   // llega ascendente, se pide descendente
    return gson.toJson(buscarempleado);
}
```

**Por qué funciona:** Feign trae el JSON como texto, Gson lo convierte en lista, se filtra en Java (`indexOf == 0` significa "empieza con"), se invierte y se vuelve a convertir en JSON.

✅ Prueba http://localhost:8044/rh/filtrarempleado/b/firstname → Bruce y Britney.

## Paso 5. API Gateway (8080)

**`pom.xml`**, en el espacio vacío de `<dependencies>`:
```xml
<dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-starter-gateway-server-webflux</artifactId>
</dependency>
<dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-starter-netflix-eureka-client</artifactId>
</dependency>
```
No agregues `spring-boot-starter-web` aquí: este gateway es reactivo (WebFlux).

**`application.yml`**: completa el bloque `spring` y deja el resto igual. Respeta los espacios y no uses tabuladores.
```yaml
spring:
  application:
    name: api-gateway
  cloud:
    gateway:
      server:
        webflux:
          routes:
            - id: listar-empleados
              uri: lb://service-employee-hr
              predicates:
                - Path=/api/employee,/api/employee/
                - Method=GET
              filters:
                - SetPath=/rh/empleado/

            - id: registrar-empleado
              uri: lb://service-employee-hr
              predicates:
                - Path=/api/employee,/api/employee/
                - Method=POST
              filters:
                - SetPath=/rh/empleado

            - id: info-empleado
              uri: lb://service-employee-hr
              predicates:
                - Path=/api/employee/{id}
                - Method=GET
              filters:
                - SetPath=/rh/empleado/{id}

            - id: ordenar-empleados
              uri: lb://service-employee-hr
              predicates:
                - Path=/api/employee_plus/list_orderby/{column}
                - Method=GET
              filters:
                - SetPath=/rh/empleado/ordenarpor/{column}

            - id: filtrar-empleados
              uri: lb://service-buscar-hr
              predicates:
                - Path=/api/employee_plus/filter_word_and_orderby/{letra}/{orderby}
                - Method=GET
              filters:
                - SetPath=/rh/filtrarempleado/{letra}/{orderby}
```

**Cómo leer una ruta:**
- `uri: lb://nombre`: a qué servicio va. `lb` = load balancer; busca el nombre en Eureka.
- `predicates`: cuándo se aplica (ruta y método HTTP).
- `filters` → `SetPath`: cómo se reescribe la ruta. Las `{variables}` del `Path` se reutilizan aquí.

## Paso 6. Arrancar

Orden: **MySQL → Discovery → Listar → Buscar → Gateway**. En IntelliJ, ejecuta cada clase principal con ▶.

Desde PowerShell, una ventana por proyecto, dentro de su carpeta:
```powershell
.\mvnw.cmd spring-boot:run
```
Si el proyecto Discovery no tiene `mvnw.cmd`, ejecútalo desde IntelliJ.

Espera unos 30 segundos. En http://localhost:8761 deben aparecer `SERVICE-EMPLOYEE-HR`, `SERVICE-BUSCAR-HR` y `API-GATEWAY`.

## Paso 7. Pruebas por el Gateway

| URL (GET, en el navegador) | Resultado esperado |
|---|---|
| http://localhost:8080/api/employee/ | 107 empleados |
| http://localhost:8080/api/employee/201 | Michael Hartstein |
| http://localhost:8080/api/employee_plus/list_orderby/firstname | Empieza con Adam, Alana, Alberto |
| http://localhost:8080/api/employee_plus/list_orderby/lastname | Empieza con Abel, Ande, Atkinson |
| http://localhost:8080/api/employee_plus/list_orderby/jobtitle | Empieza con Accountant |
| http://localhost:8080/api/employee_plus/filter_word_and_orderby/B/firstname | Bruce, Britney |
| http://localhost:8080/api/employee_plus/filter_word_and_orderby/b/firstname | Lo mismo, con minúscula |
| http://localhost:8080/api/employee_plus/filter_word_and_orderby/p/lastname | Popp, Philtanker, Perkins, Patel, Pataballa, Partners |

**POST** con Postman (Body → raw → JSON) a `http://localhost:8080/api/employee`:
```json
{
  "id": 210,
  "firstName": "Jean",
  "lastName": "Picard",
  "jobID": { "id": "FI_ACCOUNT" },
  "email": "JPICARD",
  "phoneNumber": "515.124.4567"
}
```
O con PowerShell, en una sola línea:
```powershell
Invoke-RestMethod -Method Post -Uri http://localhost:8080/api/employee -ContentType "application/json" -Body '{"id":210,"firstName":"Jean","lastName":"Picard","jobID":{"id":"FI_ACCOUNT"},"email":"JPICARD","phoneNumber":"515.124.4567"}'
```
✅ Responde `{"id": 210}` con estado 200, y http://localhost:8080/api/employee/210 muestra a Jean Picard.

Para repetir la prueba desde cero: `DELETE FROM hr.employees WHERE employee_id = 210;`

## Errores frecuentes

| Error | Solución |
|---|---|
| `Access denied for user 'root'` | Usuario o contraseña de MySQL incorrectos en el `application.yml` de Listar |
| `Public Key Retrieval is not allowed` | URL: `jdbc:mysql://localhost:3306/hr?allowPublicKeyRetrieval=true&useSSL=false` |
| `Unknown database 'hr'` | Falta importar el `.sql` |
| `Communications link failure` | MySQL está apagado: Servicios de Windows → MySQL80 → Iniciar |
| `cannot find symbol getId()` | Lombok: ver la trampa 7. En IntelliJ, activar también *Annotation Processors* |
| Gateway: **404** en todo | Prefijo antiguo (trampa 3) o mala indentación del YAML |
| Gateway: **503** | El servicio aún no aparece en Eureka (espera unos 30 s) o el nombre en `lb://` está mal |
| `dependencies.dependency.version ... is missing` | Dependencia antigua del Gateway (trampa 2) |
| Error 500 con un id que no existe | Normal con `findById(id).get()`; el enunciado no pide manejarlo |
| `Port 8080 was already in use` | `netstat -ano \| findstr :8080` y luego `taskkill /PID <número> /F` |
| Falla `mvnw package` en los tests | Necesitan MySQL encendido; usa `.\mvnw.cmd -DskipTests package` |

## Si el examen de hoy cambia

- **Otra tabla (departamentos, trabajos, países):** copia el patrón `Entity` + `Repository` + `Controller` de Listar. `JobController` ya es un ejemplo de listado ordenado.
- **Otro filtro en Buscar:** agrega un método a la interfaz Feign y otro `@GetMapping` en el controller.
- **Tolerancia a fallos:** `BuscarController` ya recibe `circuitBreakerFactory`, aunque no lo usa. Si lo piden, reemplaza la llamada a Feign por:
  ```java
  String listar = circuitBreakerFactory.create("employee")
          .run(() -> serviceBuscarClient.listarOrdenado(item_b), error -> "[]");
  ```
  Si Listar está caído, devuelve una lista vacía en vez de un error 500.
- **Orden recomendado:** base de datos → Discovery → Listar → Buscar → Gateway, probando cada uno antes de pasar al siguiente.

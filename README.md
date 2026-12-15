# Hello Server — Práctica TDD

Esta práctica consiste en crear un servidor web muy sencillo con Spring Boot y añadirle un nuevo endpoint paso a paso, siguiendo el método TDD: primero escribes una prueba que falla, y luego programas para que esa prueba pase.

## Versiones usadas

- Java 25
- Maven Wrapper (`./mvnw`)
- Spring Boot

## Cómo comprobar que todo funciona

```bash
./mvnw --version
./mvnw test
```

Deberías ver Java 25, Maven 3.9.11 y **cuatro pruebas verdes**.

## Incremento 0 — Línea base (servidor ya existente)

Al principio ya había un servidor con tres direcciones (endpoints):

- `/` — devuelve una página de HTML con "Hola desde el servidor".
- `/api/hello` — devuelve un JSON con un mensaje.
- `/health` — devuelve un JSON diciendo que el servidor está bien (`UP`).

Estas tres pruebas ya venían hechas y pasan.

## Incremento 1 — Prueba roja (fallo a propósito)

Añadí una nueva prueba para una dirección nueva: `GET /api/info`.

Esta prueba pide:
- que la respuesta sea 200 (todo bien);
- que devuelva JSON;
- que diga `application: hello-server`;
- que diga `purpose: observe-server-execution`.

Al ejecutar solo esta prueba, fallaba con un **404** porque la dirección `/api/info` aún no existía. Ese fallo es esperado y correcto: es la "prueba roja".

## Incremento 2 — Implementación verde (hacer que la prueba pase)

Añadí el endpoint `GET /api/info` al controlador `HelloController`, devolviendo exactamente lo que la prueba pide:

```java
Map.of("application", "hello-server", "purpose", "observe-server-execution")
```

Después de esto, las cuatro pruebas pasan (verdes).

## Incremento 3 — Evidencia HTTP

Arranqué el servidor con:

```bash
./mvnw spring-boot:run
```

Y consulté la dirección con:

```bash
curl --include http://localhost:8080/api/info
```

La respuesta fue algo como:

```http
HTTP/1.1 200
Content-Type: application/json
Content-Length: 67
Date: ...

{"application":"hello-server","purpose":"observe-server-execution"}
```

### ¿Qué pasó aquí? (explicación sencilla)

Cuando escribimos la dirección en el navegador o con `curl`, pasa esto:

1. El navegador (o `curl`) envía una petición por internet al servidor.
2. El servidor recibe esa petición y busca qué programa debe responder a `/api/info`.
3. El programa (`HelloController`) prepara una respuesta con dos datos: el nombre de la aplicación y para qué sirve.
4. Como el servidor habla web, no puede mandar un "objeto de Java" directamente por la red. Lo que manda es texto en formato JSON, que es como una lista de etiquetas y valores que cualquier programa puede entender.
5. El navegador o `curl` recibe ese texto y lo muestra.

Así, el servidor y el cliente se entienden aunque estén escritos en lenguajes diferentes.

---

**No se entregan:** carpeta `target/`, archivos de IntelliJ (`.idea/`), capturas de pantalla completas ni el repositorio compartido original.

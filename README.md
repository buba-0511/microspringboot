# Taller: Servidor Web con Framework IoC en Java

Servidor HTTP construido en Java capaz de entregar páginas HTML e imágenes PNG. Incluye un framework IoC que permite construir aplicaciones web a partir de POJOs usando reflexión. El servidor atiende múltiples solicitudes de forma no concurrente.

## Prerrequisitos

- Java 17+
- Maven 3.6+

## Primeros pasos

Clona el repositorio:

```bash
git clone https://github.com/buba-0511/microspringboot.git
```

## Instalación y ejecución

Compila el proyecto:

```bash
mvn clean install
```

Inicia el servidor:

```bash
mvn exec:java
```
También puedes ejecutarlo directamente con:

```bash
java -cp target/classes com.mycompany.httpserver.MicroSpringBoot.MicroSpringBoot
```

## Desarrollo

### Anotaciones

Se implementaron las anotaciones `@RestController` y `@GetMapping`:

```java
@Retention(RetentionPolicy.RUNTIME)
@Target(ElementType.METHOD)
public @interface GetMapping {
    public String value();
}
```

```java
@Retention(RetentionPolicy.RUNTIME)
@Target(ElementType.TYPE)
public @interface RestController {}
```

`@RestController` marca una clase como controlador a ser detectado por el framework. `@GetMapping` indica el path HTTP al que responde un método.

### Versión 1 — carga desde línea de comandos

En la primera versión el POJO se cargaba pasándolo como argumento al invocar el framework:

```bash
java -cp target/classes com.mycompany.httpserver.MicroSpringBoot.MicroSpringBoot com.mycompany.httpserver.examples.HelloController
```
![alt text](<Screenshot 2026-03-09 at 9.21.44 PM.png>)

El controlador `HelloController` responde en `http://localhost:35000/app/hello`:

```java
@RestController
public class HelloController {

    @GetMapping("/hello")
    public static String index() {
        return "Greetings from Spring Boot!";
    }
}
```
![alt text](<Screenshot 2026-03-09 at 9.22.10 PM.png>)

### Versión final — escaneo automático del classpath

El framework escanea automáticamente el paquete raíz buscando clases anotadas con `@RestController` y registra sus métodos con `@GetMapping` sin necesidad de especificarlos en la línea de comandos:

```java
private static void loadControllers(String paquete) throws Exception {
    String rutaPaquete = paquete.replace(".", "/");
    ClassLoader cargador = Thread.currentThread().getContextClassLoader();
    java.net.URL url = cargador.getResource(rutaPaquete);
    java.io.File directorio = new java.io.File(url.toURI());
    for (java.io.File archivoClase : java.util.Objects.requireNonNull(directorio.listFiles())) {
        if (archivoClase.getName().endsWith(".class")) {
            String nombreCompletoClase = paquete + "." + archivoClase.getName().replace(".class", "");
            Class<?> clase = Class.forName(nombreCompletoClase);
            if (clase.isAnnotationPresent(com.mycompany.httpserver.RestController.class)) {
                java.lang.reflect.Method[] metodos = clase.getDeclaredMethods();
                for (java.lang.reflect.Method metodo : metodos) {
                    if (metodo.isAnnotationPresent(com.mycompany.httpserver.GetMapping.class)) {
                        String ruta = metodo.getAnnotation(com.mycompany.httpserver.GetMapping.class).value();
                        com.mycompany.httpserver.HttpServer.services.put(ruta, metodo);
                    }
                }
            }
        }
    }
}
```

### Soporte de @RequestParam

Se implementó la anotación `@RequestParam` para inyectar parámetros de query string:

```java
@Retention(RetentionPolicy.RUNTIME)
@Target(ElementType.PARAMETER)
public @interface RequestParam {
    String value();
    String defaultValue() default "";
}
```

Ejemplo de uso en `GreetingController`:

```java
@RestController
public class GreetingController {

    @GetMapping("/greeting")
    public static String greeting(@RequestParam(value = "name", defaultValue = "mundo") String name) {
        return "Hola " + name;
    }
}
```

Prueba en el browser: `http://localhost:35000/app/greeting?name=Santiago`

![alt text](<Screenshot 2026-03-09 at 9.23.05 PM.png>)

## Pruebas

```bash
mvn test
```
![alt text](<Screenshot 2026-03-09 at 9.23.50 PM.png>)

Se implementaron 4 tests que verifican el comportamiento de los controladores:

```java
@Test
public void shouldReturnIndex() {
    String result = com.mycompany.httpserver.examples.HelloController.index();
    assertEquals("Greetings from Spring Boot!", result);
}

@Test
public void shouldReturnGreetingWhitDefaultValue() {
    String result = com.mycompany.httpserver.examples.GreetingController.greeting("mundo");
    assertEquals("Hola mundo", result);
}

@Test
public void shouldReturnGreetingWhitValue() {
    String result = com.mycompany.httpserver.examples.GreetingController.greeting("Milo");
    assertEquals("Hola Milo", result);
}

@Test
public void shouldReturnGreetingEmpty() {
    String result = com.mycompany.httpserver.examples.GreetingController.greeting("");
    assertEquals("Hola ", result);
}
```

## Despliegue en AWS EC2

### 1. Compilar el proyecto

```bash
mvn clean install
```

### 2. Empacar y subir archivos a la instancia

```bash
zip -r app.zip target/classes www

scp -i tu-key.pem app.zip ec2-user@<IP-EC2>:~/
```

### 3. Instalar Java en EC2

```bash
ssh -i tu-key.pem ec2-user@<IP-EC2>
sudo yum install java-17-amazon-corretto -y
```

### 4. Descomprimir e iniciar el servidor

```bash
unzip -o app.zip
java -cp target/classes com.mycompany.httpserver.MicroSpringBoot.MicroSpringBoot
```

Asegúrate de tener el puerto **35000** abierto en el Security Group de la instancia.

## Arquitectura

La arquitectura se basa en tres componentes principales:

- **`HttpServer`** — escucha en el puerto 35000. Sirve archivos estáticos desde `www/webroot/` y despacha las rutas `/app/*` a los controladores registrados.
![alt text](<Screenshot 2026-03-09 at 9.28.56 PM.png>)
- **`MicroSpringBoot`** — punto de entrada del framework. Carga automáticamente todos los controladores del paquete `examples` y arranca el servidor.
![alt text](<Screenshot 2026-03-09 at 9.33.19 PM.png>)
- **Controladores** (`HelloController`, `GreetingController`) — POJOs anotados que exponen métodos como endpoints HTTP. Se registran en un mapa de servicios en tiempo de ejecución mediante reflexión.
![alt text](<Screenshot 2026-03-09 at 9.29.43 PM.png>)
![alt text](<Screenshot 2026-03-09 at 9.30.11 PM.png>)
![alt text](<Screenshot 2026-03-09 at 9.33.48 PM.png>)
## Tecnologías

- Java 17
- Maven
- JUnit 5

### Autor: Santiago Diaz Rojas
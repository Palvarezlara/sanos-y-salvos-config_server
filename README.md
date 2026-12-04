# config-server

Configuración centralizada de **Sanos y Salvos** (Spring Cloud Config, Spring Boot 4, Java 17). Cada microservicio trae en su repo solo su nombre y la dirección de este servidor; el resto de su configuración vive aquí.

## Qué sirve

| Archivo (`src/main/resources/config/`) | Servicio |
|---|---|
| `bff.yml` | BFF |
| `ms-mascotas.yml` | Reportes de mascotas |
| `ms-alertas.yml` | Alertas y correos |
| `ms-chat.yml` | Chat |
| `discovery-server.yml` | Eureka |

Usa el perfil `native`: los archivos van dentro del JAR. **Cambiar la configuración exige reconstruir la imagen** y reiniciar el servicio afectado.

Los archivos no contienen secretos: usan marcadores `${VARIABLE}` que cada servicio resuelve con el entorno de su propio contenedor. Este servidor no necesita conocer esos valores.

## Seguridad

- **Autenticación básica opcional:** con `CONFIG_SERVER_AUTH_PASSWORD` definida, todo exige credenciales salvo `/actuator/health`. Sin ella queda abierto y lo avisa en el log. **Hoy no está activada** en Docker ni en Terraform; los clientes necesitarían `SPRING_CLOUD_CONFIG_USERNAME` y `SPRING_CLOUD_CONFIG_PASSWORD`.
- El puerto 8888 se publica solo en `127.0.0.1`.
- Actuator expone únicamente `health` e `info`; el detalle requiere autenticación.

## Ejecutar

```bash
docker compose up -d --build     # http://localhost:8888/actuator/health
```

Debe levantarse **primero**: su `docker-compose.yml` crea la red `sanos-y-salvos-network` que usan los demás. Para ver lo que recibe un servicio: `curl http://localhost:8888/bff/default`.

## Variables

| Variable | Obligatoria | Descripción |
|---|---|---|
| `CONFIG_SERVER_AUTH_USER` | No (`config`) | Usuario de la autenticación básica |
| `CONFIG_SERVER_AUTH_PASSWORD` | No | Si está vacía, no se exige autenticación |

## Pruebas

```bash
./mvnw test
```

12 pruebas con un servidor real (3 de diciembre de 2026, 0 fallos): sirve la configuración de cada servicio, sin valores por defecto peligrosos ni secretos, y con y sin autenticación.

## Imágenes

Subir a la rama `release-v3` publica en Docker Hub `config-server:v3`.

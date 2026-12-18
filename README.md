# Aplicación web con MySQL primario y secundario

Proyecto de registro de currículums implementado con dos aplicaciones web Flask, dos servidores MySQL y phpMyAdmin, orquestados con Docker Compose.

## Componentes

| Servicio | Contenedor | Función | Acceso desde el equipo |
|---|---|---|---|
| `mysql_prueba_primario` | `prueba-primario` | Base de datos primaria y origen de replicación | `localhost:3306` |
| `mysql_prueba_secundaria` | `prueba-secundaria` | Base de datos secundaria | `localhost:3307` |
| `python` | `servidor_web1` | Primera aplicación Flask | <http://localhost:8081> |
| `python2` | `servidor_web_replica` | Segunda aplicación Flask | <http://localhost:8082> |
| `phpmyadmin` | `gestorBD_prueba2` | Administración de las bases de datos | <http://localhost:8080> |

Aunque la actividad menciona cuatro contenedores, el archivo `docker-compose.yml` define cinco servicios: los dos MySQL, las dos aplicaciones web y phpMyAdmin.

Ambas aplicaciones reciben currículums con los campos nombre, correo, formación académica y experiencia laboral. En la configuración actual, las dos se conectan al servidor `mysql_prueba_primario`.

## Requisitos

- Docker Desktop con Docker Compose.
- Puertos `3306`, `3307`, `8080`, `8081` y `8082` disponibles.

## Inicio

Desde esta carpeta, construir las imágenes e iniciar los servicios:

```sh
docker compose up -d --build
```

Consultar el estado:

```sh
docker compose ps -a
```

Si un contenedor no está activo, revisar sus registros:

```sh
docker compose logs --tail=100
```

Para detener los servicios sin eliminar los volúmenes de datos:

```sh
docker compose down
```

## Base de datos

Compose crea la base de datos `informacion` en los dos servidores MySQL. El archivo [`informacion.sql`](informacion.sql) contiene el esquema de la tabla `informacion`, con las columnas `nombre`, `correo`, `formacion` y `experiencia`.

Si la tabla todavía no existe, importarla desde phpMyAdmin:

1. Abrir <http://localhost:8080>.
2. Iniciar sesión con el usuario `root` y la contraseña `root` (credenciales locales de prueba).
3. Seleccionar la base de datos `informacion` del servidor primario.
4. Abrir **Importar**, seleccionar `informacion.sql` y ejecutar la importación.

Los volúmenes `primario_data` y `secundario_data` conservan los datos de MySQL cuando los contenedores se detienen.

## Registro de información

1. Abrir la primera aplicación en <http://localhost:8081> o la segunda en <http://localhost:8082>.
2. Completar los campos obligatorios y pulsar **Enviar**.
3. Consultar la tabla `informacion` en phpMyAdmin para confirmar el registro.

## Replicación y disponibilidad

El servicio primario se inicia con identificador de servidor y registro binario. La réplica debe tener configurada la conexión al primario para recibir y aplicar los cambios. La configuración de inicialización visible en este repositorio no automatiza por sí sola todos los pasos para crear esa relación; en un entorno nuevo hay que comprobar y configurar la replicación antes de darla por lista.

La aplicación no implementa conmutación automática: ambas instancias web tienen `mysql_prueba_primario` definido como host de base de datos. Por ello, que el servidor secundario siga activo ante la caída del primario no implica que las aplicaciones puedan registrar información usando automáticamente el secundario. La conmutación y el retorno al primario deben probarse y configurarse explícitamente antes de considerarlos tolerancia a fallos.

## Verificación realizada

Se revisó el estado de los contenedores, las respuestas HTTP y el estado de replicación en el entorno disponible. Al momento de esa revisión:

- Los dos servidores MySQL y phpMyAdmin estaban activos.
- La segunda aplicación respondía con HTTP 200 en `localhost:8082`; la primera estaba detenida y `localhost:8081` no respondía.
- El registro de ejecución de la primera aplicación contiene un envío anterior con respuesta HTTP 302.
- MySQL reportaba los hilos de E/S y SQL de la réplica activos, sin retraso, y la tabla `informacion` tenía cuatro filas en cada servidor.
- No se ejecutó una simulación de caída del primario ni se verificó la replicación de registros escritos después de esa caída.

Por lo tanto, se comprobó parcialmente el funcionamiento, pero **no se puede afirmar que todos los escenarios solicitados hayan sido verificados** en esta revisión. Completar las pruebas pendientes y añadir sus capturas en la sección siguiente antes de entregar el proyecto.

## Evidencias

Guarda las capturas en una carpeta `evidencias/` junto a este README y reemplaza cada marcador por la ruta de la imagen correspondiente.

### 1. Funcionamiento simultáneo de los contenedores

Captura de `docker compose ps` con los cuatro contenedores principales en ejecución. Este Compose define además phpMyAdmin, por lo que, si se incluye en la captura, aparecerán cinco.

<!-- Agregar evidencia: evidencias/01-contenedores.png -->

### 2. Registro desde ambas aplicaciones web

Capturas de los formularios y de los registros enviados desde cada aplicación.

<!-- Agregar evidencia: evidencias/02-registro-aplicacion-1.png -->

<!-- Agregar evidencia: evidencias/03-registro-aplicacion-2.png -->

### 3. Replicación entre los nodos primario y secundario

Captura que muestre el mismo registro en el nodo primario y en el secundario, o el estado de replicación junto con los datos correspondientes.

<!-- Agregar evidencia: evidencias/04-replicacion-primario-secundario.png -->

### 4. Simulación del fallo y funcionamiento de la instancia restante

Captura de la simulación del fallo y de la instancia que permanece disponible. No presentar esta prueba como aprobada hasta comprobar el comportamiento de la aplicación y la base de datos durante la caída.

<!-- Agregar evidencia: evidencias/05-fallo-instancia-restante.png -->

### 5. Replicación de registros posteriores al fallo

Captura del registro creado después de la simulación y de su presencia en el nodo que corresponda tras recuperar o reconfigurar la replicación.

<!-- Agregar evidencia: evidencias/06-registros-posteriores-al-fallo.png -->

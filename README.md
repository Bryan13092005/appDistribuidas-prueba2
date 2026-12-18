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

### 1. Funcionamiento simultáneo de los contenedores

<img width="1018" height="165" alt="image" src="https://github.com/user-attachments/assets/6716f505-4ac6-4d84-9db0-89dc1e8f989e" />


<img width="1025" height="126" alt="image" src="https://github.com/user-attachments/assets/6a1c4f6b-7dd8-4fbc-be65-a0b49f587ad2" />

### 2. Registro desde ambas aplicaciones web

Capturas de los formularios y de los registros enviados desde cada aplicación.

<img width="953" height="309" alt="image" src="https://github.com/user-attachments/assets/5003b90f-78a3-483f-a75e-a635d9537638" />


<img width="723" height="534" alt="image" src="https://github.com/user-attachments/assets/bea18cf8-23e7-4870-a4a6-50f98e902ad1" />



### 3. Replicación entre los nodos primario y secundario

<img width="893" height="400" alt="image" src="https://github.com/user-attachments/assets/61bd5992-83b7-4ae9-aebf-def190171e9d" />

<img width="821" height="597" alt="image" src="https://github.com/user-attachments/assets/4ee6dcb8-cbf6-466e-ba1c-b0915b25d592" />

<img width="892" height="475" alt="image" src="https://github.com/user-attachments/assets/2d5c2109-ac14-4058-b33a-d13059a26ad6" />

<img width="1009" height="204" alt="image" src="https://github.com/user-attachments/assets/018f2192-03f7-4e71-96f1-16f8c22787a3" />


### 4. Simulación del fallo y funcionamiento de la instancia restante

<img width="994" height="168" alt="image" src="https://github.com/user-attachments/assets/f9e61074-84a9-4e85-9d10-12fa70a08452" />

<img width="961" height="399" alt="image" src="https://github.com/user-attachments/assets/f5b95855-6b3c-455c-a52b-8d426ed4eb52" />

### 5. Replicación de registros posteriores al fallo

<img width="980" height="371" alt="image" src="https://github.com/user-attachments/assets/5e46aa5e-5735-4ad3-a3e9-0d1f99899f30" />

<img width="1095" height="96" alt="image" src="https://github.com/user-attachments/assets/015a912f-885a-4680-918a-50a374bf3eb6" />


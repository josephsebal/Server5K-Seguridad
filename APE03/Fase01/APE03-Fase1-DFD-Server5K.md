# APE 03 · Fase 1 · DFD de Server5K

**Integrantes:** Darwin Enrique Granda Orosco, Darwin Andrés Sarango Soto y Joseph Sebastian Balcazar Loaiza

## Diagrama de flujo de datos

El DFD muestra cómo el público, los jueces y los administradores intercambian datos con Server5K en el entorno Docker Compose.

### Figura 1. DFD de contexto

![Figura 1. DFD de contexto](diagramas/dfd-contexto.png)

Azul para usuarios externos, verde para procesos y amarillo para almacenes. Las flechas indican qué datos viajan y las líneas punteadas marcan los límites de confianza.

### Figura 2. DFD de nivel 0 — Interacciones principales

![Figura 2. DFD de nivel 0 — Interacciones principales](diagramas/dfd-nivel-0.png)

Cuando un código se repite, representa el mismo elemento. P3 verifica quién envía los tiempos y a qué equipo está asignado.

### Figura 3. DFD de nivel 0 — Eventos y registro

![Figura 3. DFD de nivel 0 — Eventos y registro](diagramas/dfd-nivel-0-eventos.png)

PostgreSQL guarda cuentas, competencias, equipos y tiempos. Redis distribuye avisos en vivo. Django registra eventos y errores en django.log.

LC1 marca la entrada de los clientes al servidor web. LC2 separa el servidor web de PostgreSQL y Redis. Docker Compose publica puertos para los dos servicios de datos.

Base técnica: revisión 0aa56ed. Archivos: Server5K/docker-compose.yml, server/settings.py, server/urls.py, app/config/urls.py, app/websocket/consumers.py, app/views/registro_views.py y app/signals.py.

## Preguntas de control

### 1. ¿Por qué el modelado de amenazas debe realizarse sobre un diagrama de flujo de datos (DFD) y no directamente sobre el código fuente? ¿Qué papel cumplen los límites de confianza frente a amenazas de suplantación y repudio?

El DFD muestra dónde circulan los datos y qué partes del código conviene revisar. Por ejemplo, el juez envía un tiempo al servidor y el servidor lo guarda en PostgreSQL. Al cruzar LC1, Server5K valida el JWT y comprueba que corresponda al juez para evitar suplantaciones. Para reducir el repudio, conviene dejar constancia de qué juez registró el tiempo, para qué equipo y cuándo lo envió.

### 2. STRIDE clasifica las amenazas y DREAD las prioriza. ¿Qué aporta cada metodología por separado y por qué es necesaria la priorización cuando los recursos son limitados?

STRIDE identifica el tipo de amenaza. Por ejemplo, hacerse pasar por un juez es suplantación. DREAD ayuda a decidir qué atender primero según el daño, la facilidad de repetir y aprovechar la amenaza, los usuarios afectados y la facilidad de descubrirla. Con tiempo limitado, se atiende primero el riesgo con mayor puntuación. Por ejemplo, si falsificar tiempos puede alterar toda la clasificación, ese riesgo puede tener prioridad sobre un retraso breve al mostrar los resultados.

[Versión PDF](APE03-Fase1-DFD-Server5K.pdf) · [Ver en Google Docs](https://docs.google.com/document/d/1rRg2gjV5LqV1qpUDMpugMEpZ7E3iYenx/edit) · [Descargar Word](APE03-Fase1-DFD-Server5K.docx) · [Abrir DFD editable](Server5K-DFD.drawio)

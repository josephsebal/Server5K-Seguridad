# APE 03 · Fase 1 · DFD de Server5K

Entrega de la actividad 2 de la sesión 1, del 3 de diciembre de 2026.

- [Informe Markdown](APE03-Fase1-DFD-Server5K.md) para leer en GitHub.
- [Versión PDF](APE03-Fase1-DFD-Server5K.pdf) para visualizar o descargar.
- [Ver en Google Docs](https://docs.google.com/document/d/1rRg2gjV5LqV1qpUDMpugMEpZ7E3iYenx/edit) para consultar el documento del equipo.
- [Documento Word](APE03-Fase1-DFD-Server5K.docx) con los diagramas insertados en la plantilla de la universidad.
- [Diagramas editables](Server5K-DFD.drawio) para abrir en diagrams.net mediante **Archivo → Abrir desde → Dispositivo**. El archivo contiene el contexto y el nivel 0. El nivel 0 se presenta en dos vistas para facilitar la lectura.

El alcance es la configuración de [Docker Compose](../../Server5K/docker-compose.yml). La [configuración de Django](../../Server5K/server/settings.py) define PostgreSQL, Redis y los registros de aplicación. Las [rutas HTTP](../../Server5K/server/urls.py) y los [consumidores WebSocket](../../Server5K/app/websocket/consumers.py) sustentan los flujos.

La revisión entre parejas se realiza en aula y queda pendiente.

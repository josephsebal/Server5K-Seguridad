# APE 02 · Fase 2 · Notas de publicación

[Reporte de control de acceso: sesiones 1 y 2](APE-02-fase-02-control-acceso.pdf), publicado el **18/11/2026**. Es la entrega actual de la fase 2 y sustituye al PDF anterior que solo incluía el análisis de tokens.

Fuente: `APE_02_ Fase 02_ Control de acceso y autenticación_Seccion2.docx.pdf`, aportado por el usuario. La copia mantiene las 18 páginas originales y añade una página de notas de publicación. Se eliminaron las cabeceras con tokens de las capturas de Swagger de las páginas físicas 12–14.

La captura del POST en la página 14 devuelve **400 por falta de registros**, no demuestra el rechazo IDOR 403. La evidencia local independiente y las pruebas automatizadas sí obtienen 403 con 15 registros y confirman que no se guardaron datos. La nota final también precisa el alcance de las siete pruebas, la diferencia de iteraciones de hashing y el estado provisional de la fase 3.

[Informe, imágenes, resultados y reproducción de la sesión 2](sesion-02-idor/README.md).

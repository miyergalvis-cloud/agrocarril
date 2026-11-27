# AgroCarril · Asistente del proyecto

Página web del proyecto AgroCarril (corredor logístico-ferroviario Montaña A – Montaña B, Popayán). Cada vez que se abre, lee en vivo de Google Sheets:

- **EDT agrocarril**: hojas Cronograma, Presupuesto e Hitos → línea base, curva S, actividades de la semana, entregables e hitos.
- **Boletines AgroCarril**: hoja Boletines → último boletín de riesgos externos e historial. Las tareas programadas de Claude agregan una fila cada mañana.

Todo está en un solo archivo, `index.html`, sin compilación. Usa d3 desde jsDelivr.

## Requisito: compartir las hojas

La página lee las hojas por su enlace público, así que las dos tienen que estar compartidas como **«Cualquier persona con el enlace puede ver»**:

1. Abre la hoja en Google Sheets → **Compartir**.
2. En «Acceso general», elige **Cualquier persona con el enlace** → **Lector**.

Si la cuenta institucional solo permite compartir dentro de la universidad, la página solo funcionará para quienes hayan iniciado sesión con una cuenta de ese dominio, o no funcionará. En ese caso usa una copia de las hojas en una cuenta personal.

> Ojo: con el enlace público, cualquiera que tenga la URL de la página puede ver los datos del proyecto (presupuesto, cronograma y boletines).

## Publicar en GitHub Pages

1. Crea un repositorio y sube `index.html` (y este README).
2. En el repositorio: **Settings → Pages → Build and deployment → Deploy from a branch**, rama `main`, carpeta `/ (root)`.
3. La página queda en `https://<tu-usuario>.github.io/<repositorio>/`.

## Configuración

Al inicio del `<script>`, en `CONFIG`, están los IDs de las hojas, el enlace de la carpeta de Drive, la fecha de inicio (semana 1 = 28 sep 2026) y la semana asumida para el impuesto del Otrosí 1. La tabla del contrato y los otrosíes (`CONTRATO`) tiene los valores copiados de los documentos; actualízala cuando haya un otrosí nuevo.

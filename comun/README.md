# Kobalt · Realización de trayectorias 1.0 · 14 de diciembre de 2026

## Qué se instala

Una sola vez en GoDaddy/cPanel (sin .htaccess ni Service Worker):

- `servidor/comun/realizar.js` → `public_html/comun/realizar.js`
- `servidor/cooperation/index.html` → `public_html/cooperation/index.html`

Enlace inicial (sin reglas de reescritura):
`https://kobaltsoftware.co/cooperation/?org=learning-equality`

El motor usa los siete módulos reales de Síntesis 1.0.0 (incluidos en realizar.js)
para restaurar, consultar y recorrer las trayectorias K5B. No genera el histórico
ni sustituye sus APIs. El módulo común se puede utilizar desde otras páginas.

## Fuente de lectura (hay que publicarla antes de usar el enlace)

Subir al repositorio PÚBLICO `jricardoduran/kobalt-research`, rama `main`,
respetando los mismos paths que en la carpeta `publicar/`:

- `cooperation/organizaciones.k5b`
- `cooperation/learning-equality/topologia.k5b`
- `cooperation/learning-equality/materiales/<SHA-256>`

No se necesitan archivos `.corte.json` ni índices de versiones adicionales.
Solo publicar extensiones K5B por restauración y append de API real, comprobando
prefijo y contrato; el ejemplo se ha construido con los binarios preexistentes
v6 sin regenerarlos.

## Qué hace realmente

1. Abre el estado reconocido desde IndexedDB y lo muestra sin esperar a GitHub.
2. Observa sha/size del blob mediante la API pública de GitHub.
3. Si cambia, intenta solicitar exclusivamente `bytes=N-`; acepta 206 y 200
   pero reconstruye y verifica OID Git, prefijo completo y corte K5B.
4. Persiste el material exacto y relee antes de actualizar la realización.
5. Recorre `Organizaciones` → raíz K5B → referencia SHA-256 del HTML.
6. Si el HTML es el mismo, no toca el iframe; tampoco recarga el documento padre.

## Límites declarados

- GitHub sin credenciales tiene límite de solicitudes; intervalo base 10 minutos
  durante pestaña visible. La API podría devolver 200 completo al pedir Range.
- Sin service worker no se garantiza una *apertura fría* sin conexión; con la página
  ya abierta, la localidad y su contenido siguen funcionando.
- Un SHA prueba integridad; no identifica una autoridad legítima. Se fija
  origen y ruta del repositorio en el iniciador. El HTML se aísla en iframe sandbox.
- El contrato K5B de tablas/dimensiones de esta realización se basa en los
  archivos de Cooperation. Se necesita otro adaptador declarativo para un
  catálogo diferente; el núcleo de adquisición/recorrido es reutilizable.
- Los blobs Git observados mediante GitHub son datos públicos.
- No incluye escritura ni autoridad y no modifica otras aplicaciones.

## Pruebas

`tests/` incluye servidor GitHub simulado y comprobaciones de navegador.
La evidencia de prueba se adjunta por separado después de ejecutarlas.

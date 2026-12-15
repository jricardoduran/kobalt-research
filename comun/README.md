# Kobalt · Realización de trayectorias 1.0

14 de diciembre de 2026 · Entrega compatible con Síntesis 1.0.0.

## Estado de publicación

Publicado en https://github.com/jricardoduran/kobalt-research :
- `comun/realizar.js`: núcleo sin modificar más adaptador de adquisición/recorrido/realización.
- `cooperation/index.html`: iniciador de 1 KB.
- `cooperation/organizaciones.k5b`: trayectoria de identidades.
- `cooperation/learning-equality/topologia.k5b`: trayectoria de referencias.
- `cooperation/learning-equality/materiales/5af6...`: presentación por SHA-256.

## Instalación en GoDaddy/cPanel

Subir únicamente estos **dos archivos** del ZIP a los destinos exactos:

`servidor/comun/realizar.js` → `public_html/comun/realizar.js`
`servidor/cooperation/index.html` → `public_html/cooperation/index.html`

URL: https://kobaltsoftware.co/cooperation/?org=learning-equality

No se necesita `.htaccess`, PHP, `sw.js`, `corte.json` ni tocar
el servidor para actualizar las trayectorias. La publicación de datos
ya está hecha en el repositorio público; la instalación de GoDaddy,
no está efectuada desde este entorno.

## Funcionamiento

1. Abrir IndexedDB y realizar primero la última trayectoria válida conocida.
2. Consultar sha/size del blob vigente mediante GitHub Contents API.
3. Si OID coincide, no descargar el archivo. Si creció, solicitar
   `Range: bytes=N-(M-1)` sobre el blob inmutable Git. Aceptar 206
   o 200, y verificar OID Git, longitud, prefijo y corte K5B.
4. Persistir bytes reconocidos, releer y recorrer referencias topológicas.
5. Adquirir el HTML exacto por SHA-256, persistirlo y realizarlo
   dentro de un iframe sandbox. Solo sustituir ese iframe si cambia
   su material, sin recargar el documento padre.
6. Reconsultar al recuperar conexión o visibilidad; mientras la pestaña
   esté visible, comprobación cada diez minutos.

Las trayectorias no necesitan archivos auxiliares de versionado.
El núcleo conservado aporta reconocimiento y consultas; el adaptador
concreto aporta transporte, persistencia y realización HTML.

## Pruebas reproducibles

Con Node 22, desde la raíz extraída del ZIP:

`node pruebas/test_motor.cjs`

Se comprueban en una simulación controlada: primera adquisición K5B,
OID sin cambios, extensión K5B válida de 173 B por HTTP 206,
continuidad tras un fallo de red, rechazo de retroceso,
y recepción HTTP 200 completo ante una solicitud parcial.
Los archivos de prueba están en `pruebas/fixtures/` y nunca se publican
como contenido vigente de Cooperation.

**Límites:** no se ha superado una prueba integral en Chromium en este
entorno (navegación bloqueada por la infraestructura). Tampoco se ha
comprobado todavía la respuesta CORS/rangos del GitHub real en el navegador.
Una respuesta HTTP 200 completa sigue siendo válida y verificada.
Sin Service Worker no se promete apertura fría sin conexión, aunque
la sesión abierta puede reutilizar la localidad. Las comprobaciones
periódicas deben respetar los límites públicos de API de GitHub.

**Extensibilidad:** el motor de adquisición es común; este iniciador
concreto espera el perfil `Organizaciones` → `Presentacion` y un material
HTML por SHA-256. Para otro contrato de tablas hay que definir su
recorrido, no reescribir la sincronización.

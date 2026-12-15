# Cooperation — preguntas permanentes y publicaciones evolutivas · 1.1.0
15 de diciembre de 2026 · Kobalt Software

## Ley arquitectónica
Una URL lógica identifica una pregunta estable, no un archivo HTML ni una versión. El registro K5B constituye identidades y referencias; cada trayectoria conserva su continuidad. El recorrido posicional resuelve el material pertinente al corte reconocido. El index.html físico es el iniciador, no la publicación constitutiva. GitHub conserva y transporta; la localidad adquiere, persiste, reconoce y utiliza. El realizador interpreta la pregunta y manifiesta el material local. La red amplía el conocimiento disponible, no ejecuta la aplicación.

- /cooperation/ e /cooperation/index.html preguntan por inicio.
- /cooperation/learning-equality/ y /cooperation/?org=learning-equality preguntan por learning-equality. Rechazar alias ambiguos e inválidos.
- Nuevas organizaciones: anexar una entidad a Organizaciones, constituir su trayectoria propia y sus materiales. No crear otro HTML físico en el servidor.
- Cambios editoriales: anexar una asignación a Realizacion/<alias>/r de la historia existente; conservar génesis, posiciones, prefijo y materiales anteriores por SHA-256.
- OID y longitud nativos Git orientan la adquisición. Si no cambian no se adquiere el binario. Si el remoto extiende el prefijo, pedir sufijo por Range cuando el transporte lo permita; si HTTP 200, comprobar el cuerpo completo. Reconocer K5B y derivar cortes y posiciones localmente; no mantener sidecars ni registros JSON paralelos.
- La sincronización no es recarga de página. Mostrar la última realización local, observar cambios, adquirir y reconocer; remontar iframe únicamente si cambia la huella del material activo. SW de alcance /cooperation/ para la carcasa física es opcional y no constituye trayectorias.
- Una URL mutable no sustituye el corte exacto al documentar o aprobar una propuesta determinada. Conservar distinción entre integridad, procedencia y autorización.

## Estado y evidencia
Registro público kobalt-research/cooperation/organizaciones.k5b: 272 → 491 bytes, prefijo intacto; learning-equality permanece en posición 0, inicio en posición 1. La nueva topología de inicio tiene 231 bytes, el material 2399 bytes. Pregunta {q:[[],0,0,0]} emite SHA-256 04c42454f612236f7119786df39891ddf323cfd9bed9a918984d17680fdf7a6a. Commit 6cd46bb07e769810a8269151652ae004a77084dc. Se utilizó la API real Nucleo/Recursivo, restauración, asignación, exportación, reconocimiento y recorrido; se verificó el árbol Git posterior. Learning Equality conserva su topología previa, blob 465cd586664ce7e18352a4d7e2447aae12913fd4; contenido editorial anterior en español.

Motor común: comun/realizar.js, commit 6959f99b8466df8cd22b7d913c5e2af570bd4232, 100633 bytes, SHA-256 4780ca6c18bb63eeebca59567ba7915c3b6cdeffef4c45942e07c1eb4d9ea0a0. El ZIP 1.1.0 contiene iniciador con motor fijado y cacheado por hash, .htaccess y SW limitado a Cooperation. Instalar una sola vez. El motor vigente revisa cada diez minutos por defecto (mínimo cinco), no al ritmo de una recarga continua. Cambiar el motor fijado requiere una revisión explícita del iniciador; cambiar el contenido editorial no.

## Contrato de publicación
Restaurar topologia.k5b vigente mediante Nucleo.restaurar(store,bytes,Ambiente.usar(Nucleo)); conectar Recursivo.conectar(Nucleo,Ambiente,store). Calcular SHA-256 del nuevo HTML. Usar api.asignar([{tabla:'Realizacion',entidad:alias,dimension:'r',valor:JSON.stringify({emit:hash})}],origen) y exportar(). Comprobar prefijo, posición, corte anterior y resolución TopologiaPosicional.abrir(root).resolver({q:[[],0,0,0]}). Publicar nuevo material y anexo juntos, con cabeza Git esperada y sin force. No eliminar anteriores. Para una organización nueva, constituir Raiz/entrada/r={q:[[],1,0,0]} y Realizacion/<alias>/r={emit:hash} en ese orden y anexar Organizaciones/<alias>/raiz al registro en el mismo commit.

## Límites
18 aserciones de iniciador Node VM con DOM, HTTP e IndexedDB simulados y motor fixture (WebCrypto nativo); no equivalen a navegador real. Chromium bloqueó navegación local ERR_BLOCKED_BY_ADMINISTRATOR. GoDaddy, CORS, Range, disponibilidad offline integral y concurrencia no verificados en este despliegue. Offline requiere adquisición previa de carcasa, motor, registro, trayectoria y material, y almacenamiento no eliminado. Hash verifica identidad, no confianza; los materiales con scripts necesitan revisión de publicación. No publicar datos privados ni credenciales. No se ha enviado correo.

## Referencias
- https://github.com/jricardoduran/kobalt-research/tree/main/cooperation
- https://github.com/jricardoduran/kobalt-research/tree/main/comun
- https://github.com/jricardoduran/kipu-lab/tree/main/cooperation
- https://github.com/jricardoduran/kobalt-research/blob/main/mecanismos/kipu/2026-11-29_Kipu_Sincronizacion_GitHub_1.0.md

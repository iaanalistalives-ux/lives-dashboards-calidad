# CLAUDE.md — Dashboards de Calidad Manufactura (lives-dashboards-calidad)

Las reglas generales de trabajo están en el repo privado `lives-instrucciones` (CLAUDE.md). Este archivo solo describe esta herramienta.

## Qué hace
Cinco dashboards de solo lectura de las auditorías de calidad, con el mismo motor (Chart.js): KPIs de % de rechazo y % de aprobación, vista Semana/Mes/Año, tendencia, defectos principales y desempeño. Ninguno registra nada.
- `lineas/dashboard-lineas.html` — Auditoría en Líneas de Costura (tipo LINEAS): por línea, inspector y cliente; líneas "fusionadas" o "reales".
- `empaque/dashboard-empaque.html` — Auditoría en Empaque (tipo EMPAQUE): por auditora, cliente y taller; incluye cajas y % de defecto (prendas defectuosas ÷ revisadas).
- `inspeccion/dashboard-inspeccion.html` — Auditoría de Servicio de Inspección (tipo SERVINSP): por inspector y cliente.
- `cliente/dashboard-cliente.html` — Auditoría de Cliente (tipo CLIENTE): por cliente, ranking del año. Versión algo anterior del motor.
- `final/dashboard-final.html` — Auditoría Final Interna y Talleres: KPIs LIVES y TALLERES, mejor y peor taller, defectos (sobre muestra AQL) y derivados (sobre lote completo) por separado, reprocesos y licencias. Es el más grande.
- `proceso/dashboard-proceso.html` — Auditoría en Proceso de Costura (FO-263; 28/10/2026): dashboard de solo lectura de `fproc_api` (acción `datos`, `detalle:true`; ver `lives-auditoria-final`). KPIs: % de paquetes rechazados en la 1ra auditoría (protagonista), % que siguen rechazados tras la 2da, paquetes auditados y defectos por cada 100 prendas inspeccionadas; rechazo por mes (líneas por año), operaciones con más defectos, defectos más frecuentes y rechazo por servicio/línea, grupo y cliente (mínimo 8 paquetes, referencia = promedio ponderado ± una desviación). Se abre desde el botón Dashboard del buscador de Auditoría Final cuando el filtro Proceso es "En proceso (costura)". Basado en el dashboard de Artes (mismos bloques comunes).
- Lineas, empaque e inspección son casi copias: solo cambian la configuración (`CFG`), el tipo y algunas columnas.
- Todos traen incrustado el histórico 2025 y conservan funciones heredadas: carga manual de Excel, "Exportar para enviar" (HTML descargable) e "Imprimir A4". Excel: el del bloque LIVES.
- Ya retiradas: Segundas Interno y Control de datos (este último pasó a tarea programada).

## Base de datos (Supabase lives-datos)
- Lineas, empaque, inspección y cliente leen la vista `publico_auditorias` filtrada por `tipo_auditoria` (sale de las tablas `auditorias` y `ops`).
- Final lee `publico_final` (de `auditorias` y `ops`) y `publico_final_detalle` (detalle de defectos y derivados, solo capturas EN VIVO).
- Todos leen `publico_estado_copia` (de `sync_estado`).
- Las auditorías se registran en `lives-registro-auditorias` y `lives-auditoria-final`.
- No usa funciones propias ni Storage.

## Quién la usa
Según las entradas por el portal de los últimos 30 días al 21/10/2026: 8 personas, sobre todo gerencias (General, Producción, Planeamiento), supervisor de planta, supervisora de Top Sample y digitadoras de Calidad.

## Quién puede ver
Solo lectura; no tiene permisos propios.

## Pendientes vistos al escribir esto (21/10/2026)
- Quedan comentarios que mencionan Apps Script y una constante de hoja de Google sin uso en `final`.
- Errata en empaque: "Auditoraes que más lo detectan".

## Botones por persona (desde el 02/12/2026)
Bloque `lives-botones` (id `lsBotJs`) en `cliente/dashboard-cliente.html`, `final/dashboard-final.html`, `inspeccion/dashboard-inspeccion.html`, `lineas/dashboard-lineas.html`, `empaque/dashboard-empaque.html`; cada pantalla declara sus botones en `window.LS_BOT`. Códigos `ACL-`, `AEM-`, `AFI-`, `AIN-`, `ALI-` en `registra_herramientas` (modo `boton`); quién los tiene, en `bot_permisos`; puerta `bot_api`. Se manejan en el Administrador de usuarios. Mientras `libre_hoy` sea verdadero solo anotan el uso, no bloquean. Es candado de pantalla: lo que guarda conserva además su permiso. Si se cambia el texto, id u `onclick` de un botón, revisar su selector.

## Una sola entrada con pestañas (03/12/2026)
`index.html` reúne Líneas, Empaque, Servicio de Inspección y Cliente: cada pestaña abre su dashboard sin cambios (marco propio, se conserva con sus filtros al cambiar). Las pestañas se prenden por persona con `ALI-VER`, `AEM-VER`, `AIN-VER` y `ACL-VER`. Botón «+ Registrar»: abre `lives-registro-auditorias/registro.html` en una ventana (ahí se elige el tipo); sale solo con `registro_puede()`; al cerrar, si se guardó algo, se vuelven a leer. La barra lleva la clase `ventana` para que lives-franja no la mueva. Los links directos de cada dashboard siguen.

## Lectura de 3 en 3 (03/12/2026)
`sbLeerTodo` de Líneas, Empaque, Inspección y Cliente pide las partes de `publico_auditorias` por tramos de ID, hasta 3 a la vez (`SB_A_LA_VEZ`), en vez de una tras otra. `SB_CORTES` solo reparte el trabajo: los tramos no se pisan ni dejan huecos, y si uno pasa de mil filas se sigue leyendo; no hay que mantener la lista. `final` sigue como antes.

## Entrada con tabla de auditorías (10/12/2026, rama `entrada-tabla-celular`)
`index.html` abre ahora en una tabla de auditorías, como la pantalla «Ingreso de Auditorias Acabados/Costura» de Sistemas: «Buscar por» (Fecha, Tipo, Cliente, Auditora, Resultado, OP, Estilo, Grupo, Color), «Filtro aplicado» con ✕, tabla y barra de abajo con Ver PDF, + Registrar, Modificar, Anular, Descargar Excel y Dashboard. En celular (700 px o menos) cada auditoría es una tarjeta que se abre al tocarla con sus botones, los filtros se pliegan en «Filtros ▾» y «+ Registrar» flota abajo.
- Lee `publico_auditorias` (tipos LINEAS, SERVINSP, EMPAQUE, CLIENTE). Regla 500: sin filtro, las 500 más recientes con el total; con filtro, todas. El Excel LIVES (bloque 08 v1.11, `LS_XLS`) lee todo lo filtrado antes de armar el archivo.
- Ver PDF: hoja con logo; las auditorías de la app (id `A…`) traen el detalle de defectos con `registro_leer`, las del histórico (`H…`) usan el texto de la fila. «Compartir PDF» (html2canvas + jsPDF desde cdnjs) e «Imprimir».
  - PDF como los formatos en papel (11/12/2026, pedido de Christian; rama `pdf-formatos-papel` hasta su «sube»): Líneas y Serv. Inspección salen como el FO 291 / AC-007-25, una hoja horizontal por bloque de inspectora (`registro_reprocesar_directo` accion `ver`), con las 12 columnas de defectos del papel fijas y una columna más por cada otro defecto del bloque (si no hay, OTROS vacía), total y A/R por fila (A, R, R/A). Empaque sale como el FO-234: cabecera (con «Usuario» = línea de producto), aprobado/rechazado, check list de 16 ítems en el orden del papel, detalle por caja (Rx05, `registro_leer` → `checklist`, `cajasDetalle`, `lineaProducto`), defectos y comentario. Sin firmas (decisión de Christian). Cliente sigue con la hoja general.
- + Registrar: en PC abre `registro.html` (Athina, sin cambios); en celular abre `registro-movil.html`. Modificar abre la misma página con `?editar=id`. Anular llama `registro_anular_directo` con los motivos de `registro.html`. Modificar y Anular solo para auditorías de la app (`A…`) y con `registro_puede()`.
- Dashboard: las 4 pestañas de siempre, con «← Auditorías» para volver; el link con `#lineas`, `#empaque`, `#inspeccion` o `#cliente` abre directo el dashboard. El botón Dashboard se oculta si la persona no tiene ninguna de las 4 pestañas.
- «▶ Instrucciones» (10/12/2026, `RAU-INS`, clase `rbInsBtn`): pregunta el tipo y abre el video del almacén privado `instrucciones-videos` (`planta/registro_lineas_servicio.mp4` y `planta/registro_empaque.mp4`; Cliente no lleva video: lo digita Athina en PC) con el bloque lives-video-instrucciones (link que vence en 10 minutos).
- Botones nuevos: `RAU-PDF` (Ver PDF) y `RAU-XLS` (Excel). Registrar, Modificar y Anular no tienen código: los controla `registro_puede()`.
- Botones por persona (BT18, 10/12/2026): + Registrar (RAU-REG), Modificar (RAU-MOD) y Anular (RAU-ANU) bloquean y se prenden por persona en el Administrador de usuarios; Dashboard (RAU-DSH), Ver PDF, Excel e Instrucciones libres. Guardar, modificar y anular en la base siguen con el permiso `regaud` (registro_puede), que desde el 10/12/2026 tienen los 32 auditores de Calidad Manufactura y Athina.
- «Reprocesar» (Rx01, 10/12/2026; interruptor RAU-REP): marca rechazos como reprocesados y aprobados SIN cambiar el resultado original (columnas `auditorias.reprocesada_en` y `reprocesada_por`, función `registro_reprocesar_directo(p_id, p_accion ver|marcar|quitar, p_usuario)`, exige `registro_puede`). Líneas y Servicio de Inspección marcan el BLOQUE que se guardó junto (misma marca de guardado `token` hasta el primer guion; en lo histórico sin marca: misma fecha, OP, grupo, estilo, línea, inspectora y auditora). Empaque y Cliente marcan solo esa auditoría (Cliente con todos sus colores). Desde el 11/12/2026 se ve «Aprobado reprocesado» en tabla, tarjetas y PDF (ver Rx03), y la columna «Reprocesado» en el Excel. Los indicadores siguen contando el rechazo a la primera.
- Permisos de botones (10/12/2026, pedido de Christian): auditoras = Registrar, Modificar, Anular, Reprocesar, Ver PDF e Instrucciones; Dashboard (RAU-DSH) y Descargar Excel (RAU-XLS) bloquean y los tienen Christian, Rodrigo, Athina y quienes ya veían los dashboards de planta.
- Bandeja «Por reprocesar» (Rx02, 10/12/2026; interruptor RAU-BAN: Christian, Rodrigo y Athina): rechazos sin marcar agrupados por bloque, con filtros (tipo, fechas, OP, auditora); vienen marcados los que tienen DESPUÉS una aprobada del mismo tipo, OP (o grupo/estilo), color y línea (Líneas/Insp.) o PO (Empaque/Cliente). Lee `registro_por_reprocesar(p)` (máx. 400 bloques) y marca con `registro_reprocesar_varios(p_ids, p_usuario)` (exige `registro_puede`, máx. 3000). Puesta al día del 10/12/2026: 4 274 rechazos marcados a nombre de AVARGAS con `reprocesada_en` = 2026-12-10 23:59:59-05 (ver Rx01).

## «Aprobado reprocesado» y Dashboard sin Registrar (11/12/2026, pedido de Christian; registro Rx03)
- La vista `publico_auditorias` entrega `resultado = 'APROBADO REPROCESADO'` cuando la auditoría es RECHAZADO y tiene `reprocesada_en`. La tabla `auditorias` NO cambia (sigue RECHAZADO con la marca), así Desempeño de Personal, Estatus del Cliente y Avances de Packing quedan igual (decisión de Christian: solo en Auditorías de Planta).
- Tabla de entrada, tarjetas, PDF, filtro «Resultado» y Excel muestran «Aprobado reprocesado» (ámbar). El Excel trae en el resumen Aprobadas, Aprobadas reprocesadas, Rechazadas y % de rechazo a la primera.
- Dashboards (Líneas, Empaque, Inspección, Cliente): el aprobado NO se junta con el aprobado reprocesado. Tarjetas: % de rechazo a la primera (rechazado + aprobado reprocesado, igual que antes), % aprobado, % aprobado reprocesado, % rechazado (sin reprocesar) y auditorías; la dona va en tres partes. Los demás gráficos siguen con el rechazo a la primera (`esRechP`), y los defectos de un aprobado reprocesado siguen contando.
- La barra del Dashboard ya no tiene «+ Registrar»: se registra solo desde la tabla de auditorías.

## R/R/A, reproceso por OP, Detalle y PDF (Rx07, 11/12/2026, pedido de Christian; rama `planta-rechazos` hasta su «sube»)
- `publico_auditorias` trae `n_rechazos` (veces rechazado). Tabla, tarjetas y PDF FO 291 muestran la cadena (R/R/A, «Aprobado reprocesado · R/R/A», «Rechazado · R/R»).
- «Reprocesar» de Líneas y Serv. Inspección ya no marca el bloque entero: en cada lote rechazado se elige «Aprobado reprocesado» o «Rechazado otra vez» y «Guardar» (`registro_reprocesar_directo` con `p_ids`; `rechazar` suma uno a `n_rechazos`). «Quitar la marca» sigue para todo el bloque.
- PDF FO 291: solo salen las columnas de los defectos marcados en el bloque (orden del papel, los demás después).
- PDF vertical y defecto exacto (15/12/2026, pedido de Christian; rama `pdf-vertical-empaque` hasta su «sube»): el FO 291 se imprime y comparte en A4 VERTICAL (ya no horizontal) y cada columna es el defecto exacto (categoría + subtipo: MANCHAS ACEITE, MANCHAS SUCIEDAD… van aparte; antes todas las manchas se juntaban en «MANCHAS»), ordenadas por la columna del papel y luego las demás. El FO-234 (Empaque) se rehízo parecido al papel: cabecera en tres columnas con líneas (Cliente, Grupo, Estilo LIVES, P.O. / Estilo cliente, Cantidad cajas, Destino, Color / Usuario, Auditor, Fecha, Cajas revisadas), OP arriba a la derecha, muestra y total de defectos con las casillas Aprobado/Rechazado, «Check list» 4 x 4 con casillas, cuadrícula N° caja / Color / Talla / Cantidad / A/R / Comentario con filas en blanco hasta 8 (si se digitó sin detalle por caja, lo dice en la primera fila), defectos con su tipo exacto, comentario y FO-234 abajo a la derecha. Sin firmas.
- «Detalle» y el PDF ya no esconden la sección DERIVADOS (Contaminado, Manchas otras…): en planta es un defecto normal. Solo se excluye la nota DERIVADO.

## Tabla de entrada por bloque (15/12/2026, pedido de Christian; rama `tabla-por-bloque` hasta su «sube»)
- Líneas y Serv. Inspección se ven en la tabla y en las tarjetas del celular como UN BLOQUE por inspectora, día, tipo y línea (`claveB`; no usa la marca de guardado `token`, así también agrupa lo histórico). Empaque y Cliente siguen una fila por auditoría.
- Fila del bloque: OP, clientes, grupos y estilos (o «N OP»…), «N OP-color», lote, muestra y defectos sumados, auditora(s), línea · inspectora y resultado del bloque (`pillB`): sin rechazos «Aprobado»; con rechazos sin reprocesar «Rechazado · % (k de n)» (k = OP-color rechazadas que faltan reprocesar, n = OP-color del bloque); con todos reprocesados «100% reprocesado» (decisión de Christian).
- Clic en el bloque lo abre (▸/▾) y muestra sus OP-color con su resultado y «Detalle». Con el bloque elegido: Ver PDF y Reprocesar (usan la hoja guardada de su primera OP-color); Modificar y Anular piden elegir una OP-color. Si la inspectora guardó dos hojas el mismo día, el bloque las junta, pero el PDF y Reprocesar abren la hoja de la OP-color elegida.
- Los filtros siguen buscando por OP-color: el bloque muestra solo las que pasan el filtro. Excel y Dashboard no cambian (una fila por OP-color).

## «Detalle» de Empaque por caja, color y talla (18/12/2026, pedido de Christian; rama `empaque-detalle-cajas` hasta su «sube»)
- Como en Empaque ya no hay un color general (cada caja lleva el suyo), la ventana «Detalle» de una auditoría de Empaque abre con «Detalle por caja»: un recuadro por caja y color (caja, color, Ac/Re, prendas, defectos y A o R del recuadro; borde rojo si alguna talla salió R) con una tabla Talla / Cant. / A/R / Defectos (y el comentario antiguo de la fila, si lo hay). Arriba, una línea con cajas, prendas y tallas en R.
- Debajo siguen «Defectos · suma de las cajas» y «Comentarios». Las filas se juntan igual que en el formulario (caja + color + Ac/Re seguidos). Sin detalle por caja lo dice. Los demás tipos no cambian. Lee `registro_leer` (`cajasDetalle`), sin cambios en la base.
- Sin comentario por fila de caja (18/12/2026, pedido de Christian): el PDF FO-234 ya no tiene la columna «Comentario» en la tabla de cajas (termina en Defectos) y el «Detalle» tampoco muestra comentarios por fila. El comentario de la auditoría va solo en la casilla «Comentario» al final del PDF (sale aunque esté vacía). Los formularios de la PC y del celular tampoco tienen comentario por fila desde el 16/12/2026.

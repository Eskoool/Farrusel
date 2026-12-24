# Encargo para Lovable · Mapa del armario ilustrado (v2) y «Mi ATHOS en 3D»

OK de Yared el 2026-12-24: «envíalo y con la posibilidad que puedan ver su athos en 3d y
en cada sección qué medicamento hay». Se envía en dos mensajes, uno detrás de otro,
comprobando el primero antes de mandar el segundo.

Motivo: la v1 (commit `4c632c3`) salió como franjas y cajas grises; Yared: «no tiene nada
que ver con el modelo 3D y el mapa así es difícil de ver». Además la v1 no leía todas las
secciones (ver el fichero `2026-12-24_PENDIENTE_minimapa-armario.md`).

## Resultado (2026-12-24)

| Parte | Commit | Créditos | Estado |
|---|---|---|---|
| v1 (franjas, descartada) | `4c632c3` | 4 | sustituida |
| 1 · Mapa ilustrado | `9217873` | 5,3 | construida, 15 pruebas; sin ver con datos reales |
| 2 · ATHOS en 3D | `e0bf5c9` | 18,3 | construida; sin ver con datos reales ni medir fluidez |

Total del día: 27,6 créditos. **Sin publicar.** Lovable lo probó todo con armarios
simulados: falta abrirlo con sesión del piloto. Decisiones que tomó Lovable por su cuenta
en la parte 2: color amarillo para lo que encuentra el buscador; un cajón con alguna baja
se marca en el frente; al abrir un cajón se cierran los demás de esa base; fila nueva en
«Mis ATHOS» con los armarios de la unidad para alojar los botones. Tocó también
`AGENTS.md`, `package.json`, `bun.lock` y `roadmap.md`. Comprobado por código: `three`
solo se importa en `escena3d.ts`, que se carga con import dinámico; ninguna escritura
nueva en base de datos.

## Parte 1 · Mapa ilustrado (mensaje 1)

Rehaz el dibujo de `src/components/athos/MapaArmario.tsx`. Hoy son franjas y cajas grises
y no se parece al armario. Tiene que verse como el armario real, de frente, y encender el
hueco propuesto. Sigue siendo solo informativo: no cambia cálculos, guardado ni botones.

### Datos: leer la tabla completa de secciones
La v1 usa `v_ubicacion_vigente` + `v_vacia_vigente` y faltan secciones (en 354 filas
faltan columnas y 75 rejillas salen pequeñas). Cámbialo: lee `athos.seccion`
(`armario, modulo, tipo_modulo, fila, columna, seccion, celdas, forma`) de los armarios de
la unidad, con el helper `todo` (paginado) y una sola vez por unidad (guárdalo en memoria).
La app ya tiene permiso de lectura. No crees tablas, vistas, políticas ni migraciones.
La geometría sale de esa tabla; `v_ubicacion_vigente` solo dice qué hay dentro.

### Qué se ve al desplegar «Ver en el armario»
1. **El armario entero, de frente**, en un solo SVG: todos los módulos del armario uno al
   lado del otro, a escala entre sí y apoyados en el mismo suelo, con el nombre de cada
   módulo debajo. Orden: primer auxiliar (alfabético), bases, neveras, resto de auxiliares.
2. Cada módulo se dibuja según su clase (`tipo_modulo`: `BASE` = base, `NEVERA` = nevera,
   cualquier otro = auxiliar), con filas y columnas sacadas de los datos:
   - **Auxiliar**: torre alta (80 × 195 cm), zócalo y banda superior oscuros. Las filas se
     agrupan de dos en dos en puertas con tirador; cada fila es una ventana de cristal
     claro y dentro una cubeta azul claro por cada `columna` distinta de esa fila. Letra
     de la fila a la izquierda de la ventana.
   - **Base**: mueble bajo (62 × 113 cm) con consola inclinada, teclado y monitor encima.
     Una fila con varias columnas se dibuja como cajetines estrechos (uno por columna);
     una fila con una sola columna, como un cajón ancho con tirador. Letra a la izquierda.
   - **Nevera**: frigorífico bajo (60 × 84 cm) debajo de una mesa (100 × 93 cm), puerta de
     cristal con tirador, y dentro una cubeta azul vivo por fila y columna.
3. **El hueco propuesto encendido** en `primary` con borde más grueso: la cubeta, el
   cajetín o el cajón entero. Es lo único en ese color.
4. Debajo, **«De cerca»**, un segundo SVG:
   - Fila de cubetas o cajetines: bandejas en ligera perspectiva (trapecio), una por
     columna, cada una con su etiqueta `fila+columna` (C1, C2…) y la palabra «aquí» bajo
     la propuesta.
   - Cajón de base (una sola columna): el cajón abierto visto desde arriba, con cada
     sección como un rectángulo según su código `x1 y1 x2 y2` (usa `leerSeccion`), la
     propuesta en `primary`. Ejes numerados, sin rotular «frente» ni «fondo».
5. Colores fijos y realistas para el mueble (grises para carcasa, azul claro para cubetas
   de auxiliar, azul vivo para las de nevera, cristal casi blanco); solo el hueco usa
   `primary`. Debe leerse bien en tema claro y oscuro.
6. Se mantiene todo lo demás de la v1: plegado de inicio, preferencia en
   `localStorage` (`athos.mapa.abierto`), `aria-expanded`, se actualiza al cambiar de
   opción, no aparece con «No crear en este armario».

### Límites
- No toques `propuesta.ts` ni `guardarPropuesta`. Sin dependencias nuevas en esta parte.
- Separa el modelo (función pura: secciones → módulos, filas, columnas, rejillas) del
  dibujo, y amplía las pruebas de `mapa.test.ts`.
- No cambies otras pantallas.

### Cómo se comprueba
| Caso | Resultado esperado |
|---|---|
| EN02_1 | Cuatro módulos: AUXILIAR E2, BASE 1406, NEV. EN02_1, AUXILIAR E4, en ese orden |
| BASE 1406 de EN02_1 | 14 filas; A y B con 6 cajetines; C a N un cajón por fila |
| Propuesta en un auxiliar | Se enciende una cubeta, y «De cerca» muestra las bandejas con «aquí» |
| Propuesta en fila D de una base | Se enciende el cajón D; «De cerca» muestra rejilla 8 × 5 |
| Fila M de BASE 1406 de EN02_1 | Rejilla 8 × 8 con secciones de 1, 2 y 4 celdas |
| Tema oscuro | Se distinguen mueble, cubetas y hueco |

## Parte 2 · «Mi ATHOS en 3D» (mensaje 2)

Añade una vista 3D del armario, de solo lectura, donde el farmacéutico vea su ATHOS y
qué medicamento hay en cada sección.

### Dónde se abre
- En la pestaña «Mis ATHOS», un botón **«Ver en 3D»** por armario.
- En `MapaArmario`, un botón **«Ver en 3D»** que abre la misma vista con la sección
  propuesta ya encendida.
Se abre en un diálogo grande. Título: «{armario} en 3D».

### Qué se ve
1. El armario en 3D generado **desde los datos** (el mismo modelo de módulos, filas,
   columnas y rejillas de la parte 1), no desde un fichero. Medidas aproximadas en cm:
   auxiliar 80 × 195 × 55; base 62 × 113 × 68 con monitor encima; nevera 60 × 84 × 60 bajo
   una mesa de 100 × 93 × 70. Se gira arrastrando y se acerca con la rueda.
2. **Cada hueco es pulsable**: cubeta, cajetín o cajón. Al pulsar un cajón de base se
   desliza hacia fuera y enseña su rejilla de secciones, cada una pulsable. Al pulsar una
   puerta de auxiliar o de nevera, se abre.
3. **Panel lateral «Qué hay aquí»** con la sección elegida: ubicación en texto
   (`textoUbicacion`), y por cada medicamento de `v_ubicacion_vigente` en esa sección:
   código, denominación, mín y máx. Si no hay nada: «Vacía». Si la denominación empieza
   por BAJA, etiqueta «Baja».
4. **Color por estado** con leyenda: ocupada, vacía, baja, y la propuesta en `primary`.
5. **Buscador «Buscar medicamento»**: escribe código o nombre y se encienden todas las
   secciones donde está en ese armario; lista de resultados pulsable que lleva la cámara.
6. Botones «Vista general» y uno por módulo para saltar.
7. Aviso pequeño y fijo: «Forma y medidas aproximadas. La ubicación sale de los datos.»

### Técnica
- Se permite añadir `three` (y, si lo prefieres, `@react-three/fiber` y `drei`). Cárgalo
  **solo al abrir el diálogo** (import dinámico) y solo en el cliente: la app usa SSR.
- Si el navegador no tiene WebGL, muestra el mapa plano de la parte 1 en su lugar.
- Sin consultas nuevas más allá de `athos.seccion` y `v_ubicacion_vigente` del armario.
- Solo lectura: nada se guarda. Sin datos de pacientes.
- No toques `propuesta.ts`, `guardarPropuesta` ni otras pantallas.

### Cómo se comprueba
| Caso | Resultado esperado |
|---|---|
| «Mis ATHOS» → «Ver en 3D» en EN02_1 | Cuatro módulos en 3D; se puede girar y acercar |
| Pulsar una cubeta ocupada | El panel muestra código, denominación, mín y máx |
| Pulsar un cajón de base | Sale el cajón y se ven sus secciones; cada una dice qué tiene |
| Buscar un medicamento que está en dos secciones | Se encienden las dos |
| Abrir desde una propuesta | La sección propuesta sale encendida en `primary` |
| Cargar `/athos` sin abrir el 3D | No se descarga `three` |

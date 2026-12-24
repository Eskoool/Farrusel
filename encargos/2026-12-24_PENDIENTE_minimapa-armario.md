# Encargo para Lovable · Mini-mapa del armario en «Dónde ponerlo» (Athos DosyS)

Estado: **ENVIADO a Lovable el 2026-12-24** (OK de Yared: «envíalo»). Construido por Lovable: commit `4c632c3`, 4 créditos, 9 pruebas de geometría en verde
(probado con datos de prueba, no con sesión real del piloto).

**DEFECTO encontrado al comprobar con datos reales (24/12/2026), culpa del encargo:**
pedí usar solo `v_ubicacion_vigente` + `v_vacia_vigente`, y esas vistas no traen todas
las secciones de `athos.seccion`. De 1.884 filas de la tabla: 210 no salen en las vistas,
354 filas «por columnas» pierden alguna columna, 75 rejillas salen más pequeñas de lo
real, 387 salen bien de tamaño pero con huecos en blanco y 41 caerían en el caso
equivocado. Arreglo propuesto (sin enviar): leer `athos.seccion` de los armarios de la
unidad; la app ya tiene permiso de lectura (política `lectura` para `authenticated`).
Sin confirmar: que `athos.seccion` no arrastre secciones antiguas ya desmontadas.
Preparado el 2026-12-24. Proyecto Lovable `59f5ea8d-fb5a-4844-844a-46ea2b1dd3e9`.

## Texto del encargo (lo que se pega en Lovable)

En la página `/athos`, dentro del componente `DondePonerlo` de
`src/components/athos/Ficha.tsx`, añade un mini-mapa informativo que enseñe en qué
hueco del armario cae la sección propuesta. Es solo de lectura: no cambia ningún
cálculo ni ningún botón.

### Qué se ve

1. En cada tarjeta de armario, debajo de la nota de la opción (`o.nota`), un botón de
   texto **«Ver en el armario»** con un chevrón. El mapa sale **plegado de inicio**.
   Al pulsar se despliega y el texto pasa a «Ocultar el armario». Usa `aria-expanded`.
2. Recuerda la preferencia en `localStorage` (clave `athos.mapa.abierto`): si el
   usuario lo dejó abierto, la próxima vez sale abierto.
3. Desplegado, dos dibujos SVG lado a lado (uno debajo del otro en pantallas estrechas):
   - **«El módulo, de frente»**: una pila de franjas, una por `fila` del módulo de la
     opción elegida (A arriba), con la fila propuesta rellena en `primary` y su letra
     al lado. Encima, el nombre del módulo (`o.modulo`).
   - **«Fila X, por dentro»**: el interior de esa fila, con la sección propuesta
     rellena en `primary` y el resto de secciones en gris con borde fino.
4. Debajo, una leyenda de una línea: «N divisiones · forma» (por ejemplo
   «2 divisiones · 2 × 1»).
5. Si el usuario cambia de opción en el desplegable, el mapa se actualiza.
6. Si la opción es «No crear en este armario» o no hay opción, no se muestra el botón.

### De dónde salen los datos (sin tocar la base de datos)

No crees tablas, vistas, políticas ni migraciones. Usa lo que `proponerLista`
(`src/lib/athos/lote.ts`) ya descarga para la unidad: `enUnidad`
(`v_ubicacion_vigente`) y `vacias` (`v_vacia_vigente`). Devuélvelas también desde
`proponerLista` y pásalas a `DondePonerlo` como una lista única de secciones
`{armario, modulo, fila, columna, seccion, celdas}`. No añadas consultas nuevas.

### Cómo se dibuja el interior de una fila

Agrupa las secciones por `armario + modulo + fila`. Hay dos casos, y se distinguen
por los datos, no por el nombre del módulo:

- **Caso A · varias columnas** (más de un valor distinto de `columna` en esa fila;
  pasa en las filas A y B de la base, en los auxiliares y en la nevera): dibuja una
  caja por `columna`, en orden numérico, y rellena la de la opción.
- **Caso B · una sola columna con muchas secciones** (filas C a N de la base): el
  código `seccion` tiene 4 dígitos `x1 y1 x2 y2` y marca el rectángulo de celdas que
  ocupa, de la celda (x1, y1) a la (x2, y2). Ejemplos reales de EN02_1, BASE 1406:
  - fila D, `2323` → una celda, columna 2, posición 3, en una rejilla de 8 × 5.
  - fila J, `3141` → dos celdas, columnas 3 y 4, posición 1 (forma 2 × 1).
  - fila M, `5566` → cuatro celdas, columnas 5-6, posiciones 5-6 (forma 2 × 2), en
    una rejilla de 8 × 8.
  El tamaño de la rejilla es el máximo `x2` por el máximo `y2` de las secciones de
  esa fila. Dibuja cada sección como un rectángulo que abarca sus celdas.
- **Si `seccion` no tiene 4 dígitos o no se puede leer**: no inventes. Rellena la
  fila entera y muestra solo el texto de ubicación.

Numera los dos ejes (1…n) y **no rotules «frente» ni «fondo»**: todavía no está
confirmado hacia qué lado crece cada eje.

### Límites

- No toques `src/lib/athos/propuesta.ts` ni la lógica de `guardarPropuesta`.
- Sin dependencias nuevas: SVG a mano, con los colores del tema (`primary`, `muted`,
  `border`). Nada de three.js ni de 3D en este encargo.
- Extrae el dibujo a un componente nuevo `src/components/athos/MapaArmario.tsx`
  y la lectura del código de sección a una función pura con sus casos de prueba.
- No cambies ninguna otra pantalla.

### Cómo se comprueba

| Caso | Resultado esperado |
|---|---|
| Abrir «Nuevo medicamento» y calcular | La tarjeta se ve igual que antes, más la línea «Ver en el armario» |
| Desplegar | Se ven los dos dibujos, con la fila y la sección propuestas en `primary` |
| Recargar tras dejarlo abierto | Sale abierto |
| Opción en fila D de una base | Rejilla 8 × 5 con una celda rellena |
| Opción en fila J de una base | Rejilla de 8 × 5 con secciones de dos celdas |
| Opción en un auxiliar o nevera | Una caja por columna, la propuesta rellena |
| Elegir «No crear en este armario» | No hay botón ni mapa |

## Notas para Yared (no van en el encargo)

- **Comprobado en la base de datos de Farrusel el 24/12/2026** (solo lectura):
  `athos.seccion` tiene `fila`, `columna`, `seccion`, `celdas` y `forma`. En las
  filas C a N de la base `columna` vale siempre 1 y la posición real va dentro del
  código `seccion`. En A y B, auxiliares y nevera hay una sección por columna.
- **Sin confirmar:** hacia qué lado crece cada eje del cajón (si la posición 1 es la
  del frente o la del fondo, y si la columna 1 es la izquierda). Por eso el encargo
  pide numerar y no rotular.
- **Sin dato:** `athos.armario_modulo.posicion` está vacío en EN02_1, así que la app
  no sabe el orden físico de los módulos. Por eso el encargo dibuja solo el módulo
  propuesto, no el armario entero como en la maqueta del chat.
- **Fuera de este encargo:** el botón «Ver en 3D». Pide cargar el modelo y solo
  existe EN02_1; va en un encargo aparte si el mini-mapa convence.
- **Trampa conocida:** el agente de Lovable construye aunque se le pida esperar, y
  consume créditos. Enviar solo cuando el texto esté revisado.
- `DondePonerlo` se usa también en la ficha de «Mis ATHOS», así que el mapa
  aparecerá ahí sin trabajo extra.

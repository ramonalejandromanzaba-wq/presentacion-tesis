# Prompt para Claude Code · Animar gráficas y datos de la presentación de sustentación

## Contexto

Trabajas sobre la presentación HTML de sustentación de la tesis ITI-TFG-B26-0021 (Universidad Tecnológica Indoamérica). Es un solo archivo HTML autocontenido. Las fuentes y la librería D3 v7 van embebidas, así que funciona sin internet.

- Tiene 19 láminas: `<header>` y `<section>` dentro de `#raiz`.
- Un motor propio la convierte en diapositivas. Los pasos por clic se marcan con `data-paso`.
- Los gráficos son funciones D3 registradas en el objeto `DIB` (`g-cobertura`, `g-univ`, `g-denuncias`, `g-antig`, `g-linea`, `g-crono`, `g-plazos`, `g-cadena`, `g-edades`, `g-antec`, `g-brecha`, `g-madurez`).
- Los diagramas son SVG escritos a mano: portada, árbol de problemas, ciclo de vida del estudiante y línea de tiempo del alcance.
- Usa los colores de la UTI: fondo blanco, morado `#2D1A4E` y `#4A2D7A`, naranja `#E87722`, naranja claro `#F5A623`.

**Objetivo:** que las gráficas, los diagramas y las cifras sean más dinámicos, con animaciones de entrada y movimiento continuo suave, sin cambiar nada del contenido.

---

## REGLA PRINCIPAL: NO TOCAR EL TEXTO

Esto no se negocia:

1. **No modifiques ningún texto visible.** Esto incluye títulos, subtítulos, párrafos, notas, etiquetas de tarjetas, rótulos de gráficos, leyendas, tablas y el texto del objeto `DATOS`.
2. **El título de la tesis no se modifica** bajo ninguna circunstancia.
3. **No cambies ninguna cifra, fecha ni fuente.** Cada valor del objeto `DATOS` y de los atributos `data-contador` se queda exactamente igual. Las animaciones de conteo deben terminar mostrando el valor original, con el mismo formato: espacio como separador de miles y coma decimal, por ejemplo `841 404` o `7,0 %`.
4. **No agregues ni quites láminas, tarjetas, pasos (`data-paso`) ni elementos de contenido.** Tampoco cambies el orden.
5. **No cambies colores, tipografías, tamaños ni la maquetación.** Solo agregas animación.
6. **Ningún nombre de universidad.** Si algún efecto necesita texto nuevo, como un tooltip, no puede nombrar ninguna institución. Lo preferible es no agregar texto en absoluto.

Si una animación exige tocar texto, no la hagas y anótalo en el informe final.

---

## Restricciones técnicas

- **Sin dependencias nuevas ni CDN.** Usa solo CSS, Web Animations API (`element.animate`), transiciones de D3 ya incluidas o SMIL (`<animate>`, `<animateTransform>`). El archivo debe seguir funcionando sin conexión.
- **Mantén el archivo único.** No lo separes en varios archivos.
- **Respeta `prefers-reduced-motion: reduce`.** Con esa preferencia no corre ninguna animación continua ni de entrada, y todo se muestra en su estado final. Ya existe la constante `RM` en el JS y un bloque `@media (prefers-reduced-motion:reduce)` en el CSS: amplíalos.
- **Rendimiento:**
  - Anima solo `transform`, `opacity`, `stroke-dashoffset` y `fill`/`stroke`.
  - Los bucles infinitos deben ser suaves, con ciclos de 1,6 s a 6 s y sin parpadeos bruscos.
  - Nada debe mover la maquetación ni provocar saltos de contenido.
- **Redibujado:** los gráficos se redibujan al cambiar el tamaño de la ventana y al entrar a cada lámina. Asegúrate de que los efectos continuos no se acumulen ni dupliquen en cada redibujado. Se limpian porque `lienzo()` vacía el contenedor, y eso tiene que seguir siendo así.
- **Variable `A`:** dentro de las funciones de gráfico, `A` indica si se anima. Con `A = false`, todo debe quedar en su estado final al instante. Usa el helper `tr(sel, dur, retraso)` que ya existe.

---

## Qué animar

### A. Ayudantes genéricos (agrégalos al JS, antes de los contadores)

1. **`cuentaT(sel, valor, formato, dur, retraso)`:** anima el texto de un `<text>` de D3 desde 0 hasta `valor` con `tween`. Con `A = false` escribe directamente el valor final. El formato por defecto es `n1(n, 0)`.
2. **`brilloBarra(padre, x, y, w, h, rx, retraso)`:** superpone sobre una barra un rectángulo con degradado lineal blanco (opacidad 0 → 0,5 → 0) que la recorre de izquierda a derecha en bucle de unos 3 s. Usa `animateTransform` sobre `gradientTransform`. Debe llevar `pointer-events: none` y aparecer después de que la barra termina de crecer. Cada degradado necesita un `id` único.
3. **`pulso(padre, cx, cy, r, color, retraso)`:** agrega un anillo (círculo sin relleno) que se expande de escala 1 a unos 3 mientras se desvanece, en bucle de unos 2,4 s. En CSS usa `transform-box: fill-box; transform-origin: center`.

### B. Por gráfico

| Gráfico | Animación de entrada | Movimiento continuo |
|---|---|---|
| `g-cobertura` (cuadrícula del 7 %) | Ya se llenan uno a uno: mantener | Los cuadros naranjas ondulan en opacidad (1 → 0,55 → 1) con retraso escalonado por índice |
| `g-univ` (36/20/8) | Los números de cada segmento cuentan con `cuentaT` | Brillo sobre el segmento de públicas |
| `g-denuncias` (85 → 191) | Valores y "×2,2" cuentan; el ×2,2 conserva un decimal | Brillo sobre la barra de sep 2025 |
| `g-antig` (años de cada ley) | Rótulos "N años" cuentan | Brillo sobre la barra de la LOPDP |
| `g-linea` (evolución histórica) | Mantener el barrido actual | Pulso en el punto de Ecuador y en el de Chile vigente |
| `g-crono` (cronología ecuatoriana) | Mantener la línea de progreso | Un punto naranja con borde blanco viaja por la línea hasta la fecha de corte, en bucle de 5 s, después de la entrada; pulso en los hitos marcados `fuerte` |
| `g-plazos` | Mantener | Brillo sobre la barra de Ecuador |
| `g-cadena` (2/3/5 días) | Rótulos "N días" cuentan | Brillo escalonado sobre las tres barras |
| `g-edades` | Mantener | Pulso en el punto de Ecuador |
| `g-antec` (38 trabajos) | Valores por eje y "38 trabajos" cuentan | Brillo sobre las barras naranjas (ejes 5 y 6) |
| `g-brecha` (Tabla 13) | Al revelar el paso 1, las 6 celdas de "Metodología propuesta" aparecen una por una (unos 140 ms entre celdas) | Brillo sobre toda la fila propia; el "6/6" late (escala 1 → 1,18 → 1, unos 1,6 s) |
| `g-madurez` | Mantener | Los niveles 1, 2 y 3 se resaltan por turnos (opacidad 1 ↔ 0,5, ciclo de 4,8 s, desfasados 1,2 s) |

**Foco al pasar el mouse:** a las barras de `g-univ`, `g-denuncias`, `g-antig`, `g-plazos` y `g-antec` dales la clase `barra`. Con CSS, al pasar el mouse sobre una, las demás del mismo SVG bajan a opacidad 0,4: `svg:has(.barra:hover) .barra:not(:hover)`. Los tooltips siguen igual. Si agregas un tooltip nuevo, solo puede repetir textos y cifras que ya existen.

### C. Diagramas SVG escritos a mano

1. **Árbol de problemas** (clase `arbol` en el `<svg>`):
   - Pon `pathLength="1"` en todas sus `<line>` y haz que se dibujen (`stroke-dashoffset` de 1 a 0, unos 0,7 s) cuando su grupo `data-paso` recibe la clase `visto`.
   - Agrega partículas: círculos de radio 3,5 que suben en bucle por cada conector vertical. Las de las causas al problema van en naranja y suben unos 48 px. Las del problema a los efectos van en morado y suben unos 54 px. Ciclo de 1,8 s y retraso escalonado de 0,35 s.
   - Las partículas van dentro del grupo `data-paso` correspondiente, para que solo aparezcan con ese paso.
2. **Ciclo de vida del estudiante:**
   - Las 6 cápsulas de etapa se iluminan por turnos (relleno `#FDF0E6` y borde naranja), ciclo de 6 s y 1 s de desfase entre etapas.
   - Las flechas entre etapas y las flechas punteadas hacia terceros tienen trazo discontinuo en movimiento (`stroke-dashoffset` animado).
3. **Línea de tiempo del alcance:** un círculo blanco con borde naranja recorre la barra de ejecución en bucle de 4,5 s.
4. **Portada:** ya tiene un bucle de 7 s. No lo cambies.

### D. Entradas y pasos

1. **Animar al entrar en cualquier dirección.** En `ir()`, cambia `animar = adelante && !RM` por `animar = !RM`, para que los gráficos se animen también al retroceder.
2. **Hijos de un paso escalonados.** Cuando un `[data-paso]` que es rejilla (`.g2`–`.g6` o `style` con `grid`) recibe `visto`, sus hijos entran escalonados: subir 16 px, escala de 0,97 a 1 y opacidad de 0 a 1, con unos 90 ms entre hijos.
3. **Filas de tabla.** En las tablas `.tabla`, las filas del `tbody` entran deslizándose al activar la lámina, escalonadas unos 80 ms.
4. **Contadores HTML (`data-contador`).** Al terminar de contar, la cifra da un pequeño salto (escala 1 → 1,08 → 1, unos 0,45 s) con una clase `salta`.

---

## Verificación obligatoria antes de terminar

1. **Sintaxis:** comprueba que cada `<script>` parsea, por ejemplo con `node -e` y `new Function(...)`.
2. **Navegador sin interfaz** (Playwright o Puppeteer con Chrome) a 1600×900:
   - Recorre toda la presentación con `ArrowRight` hasta el final y vuelve con `ArrowLeft`. No debe haber errores en consola ni `pageerror`.
   - Toma una captura de cada lámina con todos los pasos visibles, después de unos 4 s, y revísalas: nada encimado, nada recortado y ningún texto distinto.
   - Toma una captura a mitad de animación (unos 500 ms) de una lámina con barras, para confirmar que los números están contando.
3. **Texto intacto.** Extrae el texto visible antes y después de tus cambios y compáralo. Por ejemplo: `document.body.innerText` de cada lámina con todos los pasos visibles y los contadores en su valor final, o el texto del HTML sin etiquetas. **La diferencia debe ser cero.** Si hay diferencias, revierte.
4. **Movimiento reducido.** Emula `prefers-reduced-motion: reduce` (`page.emulateMedia({ reducedMotion: 'reduce' })`) y confirma que todo se muestra estático y completo.
5. **Sin conexión.** El archivo no debe hacer ninguna petición de red.

## Entregable

- Guarda el archivo modificado con el mismo nombre y deja una copia de respaldo del original con el sufijo `_antes_animacion.html`.
- Informe breve: qué animaciones agregaste, en qué láminas, resultado de cada verificación (especialmente la comparación de texto) y cualquier animación que no hiciste por la regla de no tocar el texto.

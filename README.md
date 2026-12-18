# Taller React: rendimiento

## Autor y repositorio

- Nombre: Juan Manuel Barbosa Camacho
- Grupo: 2.º DAW
- Repositorio: https://github.com/westones/taller-react

Sigo la versión 4 de la guía (subida el 14/12). En ella el buscador queda fuera del taller, así que no lo he tocado, y se conserva la numeración original de las cuestiones: Q12–Q15 y Q18 no se responden. Como ya había empezado, mantengo mis mediciones y las evidencias del diagnóstico inicial sin cambios, como indica la guía.

## Entorno e instalacion

Node v26.14.0, npm 11.21.3 y Chromium 159.

```bash
npm install
npm run dev
npm run build
```

Subí la carga artificial de 3.500.000 a 15.000.000 iteraciones antes de medir, porque con el valor original el cálculo tardaba solo unos 5 ms. La dejé igual durante todo el taller. La guía v4 propone una carga de 2 a 3 segundos, pero cuando se publicó ya tenía las mediciones hechas con este límite (unos 19 ms por cálculo), así que lo mantengo para no repetir el diagnóstico inicial.

Para que los 5 clics fueran iguales en todas las fases, los repetí con un pequeño script. Recargué la página antes de cada medición.

**Q0.** Al pulsar **Cambiar padre +1** cambia el estado `seconds` de App. La categoría y la cesta no cambian.

## Fase 1: diagnostico inicial

Con 5 clics se ejecuta todo 5 veces: App, calculate, Summary y ProductList. Cada cálculo tarda unos 19 ms. Con Audio salen 400 productos.

![Consola inicial](evidencias/inicial-consola.png)

**Q1.** Porque `calculate` está dentro de App. Cada vez que cambia el estado de App, la función se vuelve a ejecutar entera, y `calculate` con ella.

**Q2.** No. El cálculo es ejecutar el código, el render es cuando React ejecuta el componente para obtener el JSX y el commit es cuando cambia el DOM. Summary se renderiza, pero como su JSX es igual, su DOM no cambia.

**Q3.** a) Si no se ejecuta no hay nada que medir, así que no se puede decir que tarde 0 ms. b) Dos mediciones salen distintas porque el ordenador no siempre está igual de ocupado.

## Fase 2: memo

Envolví `Summary` y `ProductList` con `memo`. Summary ya no se ejecuta con el reloj, pero ProductList sí, como había previsto.

![Consola memo](evidencias/fase2-memo-consola.png)

**Q4.**
- `Object.is("Audio", "Audio")` da `true`: las cadenas se comparan por valor.
- `Object.is([1, 2], [1, 2])` da `false`: son dos arrays distintos.
- `Object.is(() => {}, () => {})` da `false`: son dos funciones distintas.
- `Object.is(a, a)` da `true`: es el mismo array.

**Q5.** Summary recibe una cadena que no cambia. ProductList recibe un array nuevo (`filter`) y una función nueva (`add`) en cada render, así que para `memo` sus props siempre son distintas.

## Fase 3: useMemo

```tsx
const result = useMemo(() => calculate(PRODUCTS, category), [category]);
```

Ahora el cálculo solo se repite al cambiar de categoría. Probé las cuatro y los datos son correctos.

![Consola useMemo](evidencias/fase3-useMemo-consola.png)

### Experimentos con las dependencias y la tarjeta

Cambié las dependencias de forma temporal y luego las dejé como estaban:

- Con `[]`: al pasar por Audio, Hogar y Audio la página seguía mostrando 1200 productos y no salía ningún `Cálculo de catálogo` nuevo.
- Con `[category, seconds]`: cada uno de los 5 clics de «Cambiar padre +1» volvió a calcular (el contador llegó a 6).
- Tarjeta «Último cálculo»: tras 3 clics de reloj seguía en 19,70 ms y no apareció una línea `Catálogo` nueva. Al elegir Audio cambió a 19,10 ms.
- Todos → Audio → Hogar → Audio: al volver a Audio se calculó otra vez (`Cálculo de catálogo: 4`).

![Experimentos useMemo](evidencias/fase3-experimentos-consola.png)

**Q6.** `memo` evita ejecutar un componente si sus props no cambian; `useMemo` guarda el resultado de un cálculo dentro de un componente que sí se ejecuta. La tarjeta muestra `result.ms`, que es parte del objeto guardado: con el reloj React devuelve el mismo objeto, así que el tiempo no cambia (es el del último cálculo real, no una medición nueva). Al cambiar la categoría la dependencia cambia, se calcula de nuevo y llega un `ms` nuevo.

**Q7.** Con `[]` los datos se quedaron obsoletos: siempre 1200 productos aunque cambiase la categoría. Con `seconds` volvió a calcular en cada clic, como al principio. Al volver a Audio también recalculó, porque `useMemo` solo guarda el último resultado, no uno por categoría. Las dependencias correctas son `[category]`: es el único valor reactivo que usa el cálculo. `PRODUCTS` es una constante de fuera del componente.

**Q8.** Porque `memo` compara todas las props. `items` ya es el mismo array, pero `onAdd` recibe `add`, que es una función nueva en cada render de App.

## Resultados: tablas A y B

Entrega parcial: tablas con las fases hechas hasta ahora. Falta la fila de useCallback.

**Tabla A.** Ejecuciones adicionales tras 5 clics

| Fase | App | calculate | Summary | ProductList |
|---|---:|---:|---:|---:|
| Inicial | 5 | 5 | 5 | 5 |
| memo | 5 | 5 | 0 | 5 |
| + useMemo | 5 | 0 | 0 | 5 |

**Tabla B.** Duración del cálculo (ms)

| Fase | Carga inicial (ms) | Tiempos tras clics 1–5 (ms) | Media de los cálculos de los clics (ms) |
|---|---:|---|---:|
| Inicial | 19,53 | 19,31 · 18,60 · 19,47 · 18,78 · 18,51 | 18,94 |
| memo | 20,18 | 18,82 · 19,06 · 19,35 · 19,03 · 19,05 | 19,06 |
| + useMemo | 19,63 | No ejecutado | No procede |

## Pendiente

Fase 4 (useCallback), validación final y respuestas Q9–Q11 y Q16–Q17.

## Fuentes consultadas

- Documentación de React: memo, useMemo y useCallback (es.react.dev).
- Me apoyé en una IA (Claude) como ayuda durante el taller, sobre todo para aplicar los cambios de cada fase y automatizar los clics de las mediciones. Los datos son de mi equipo y están en `evidencias/`.

# Taller React: rendimiento y referencias

## Autor y repositorio

- Nombre: Juan Manuel Barbosa Camacho
- Grupo: 2.º DAW
- Repositorio: _[URL del repositorio]_

## Entorno e instalacion

Node v26.14.0, npm 11.21.3 y Chromium 159.

```bash
npm install
npm run dev
npm run build
```

Subí la carga artificial de 3.500.000 a 15.000.000 iteraciones antes de medir, porque con el valor original el cálculo tardaba solo unos 5 ms. La dejé igual durante todo el taller.

Para que los 5 clics fueran iguales en todas las fases, los repetí con un pequeño script. Recargué la página antes de cada medición.

**Q0.** Al pulsar **Cambiar padre +1** cambia el estado `seconds` de App. La categoría y la cesta no cambian.

## Fase 1: diagnostico inicial

Con 5 clics se ejecuta todo 5 veces: App, calculate, Summary y ProductList. Cada cálculo tarda unos 19 ms. Con Audio salen 400 productos.

![Consola inicial](evidencias/inicial-consola.png)

**Q1.** Porque `calculate` está dentro de App. Cada vez que cambia el estado de App, la función se vuelve a ejecutar entera, y `calculate` con ella.

**Q2.** No. El cálculo es ejecutar el código, el render es cuando React ejecuta el componente para obtener el JSX y el commit es cuando cambia el DOM. Summary se renderiza, pero como su JSX es igual, su DOM no cambia.

**Q3.** Si no se ejecuta no hay nada que medir, así que no se puede decir que tarde 0 ms. Dos mediciones salen distintas porque el ordenador no siempre está igual de ocupado.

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

**Q6.** `memo` evita ejecutar un componente; `useMemo` guarda un valor calculado.

**Q7.** Con `[]`, al elegir Audio seguían saliendo los 1200 productos, porque el cálculo no se repetía. Poner `seconds` haría que se calculase en cada segundo, que es justo lo que queremos evitar.

**Q8.** Porque `add` sigue siendo una función nueva en cada render.

## Resultados: tablas A, B y C

Entrega parcial: tablas con las fases hechas hasta ahora. Faltan useCallback y la tabla C.

**Tabla A.** Ejecuciones adicionales tras 5 clics

| Fase | App | calculate | Summary | ProductList |
|---|---:|---:|---:|---:|
| Inicial | 5 | 5 | 5 | 5 |
| memo | 5 | 5 | 0 | 5 |
| + useMemo | 5 | 0 | 0 | 5 |

**Tabla B.** Tiempos de cálculo (ms)

| Fase | Primer cálculo | 5 clics | Media |
|---|---:|---|---:|
| Inicial | 19,53 | 19,31 · 18,60 · 19,47 · 18,78 · 18,51 | 18,94 |
| memo | 20,18 | 18,82 · 19,06 · 19,35 · 19,03 · 19,05 | 19,06 |
| + useMemo | 19,63 | No ejecutado | No ejecutado |

## Pendiente

Fase 4 (useCallback), fase 5 (useRef), pruebas finales y respuestas Q9–Q18.

## Fuentes consultadas

- Documentación de React: memo, useMemo, useCallback, useRef y Profiler (es.react.dev).
- Me apoyé en una IA (Claude) como ayuda durante el taller, sobre todo para aplicar los cambios de cada fase y automatizar los clics de las mediciones. Los datos son de mi equipo y están en `evidencias/`.

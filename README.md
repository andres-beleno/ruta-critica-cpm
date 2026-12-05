# Ruta crítica (CPM) · Calculadora y diagrama de red

**[▶ Abrir la app](https://andres-beleno.github.io/ruta-critica-cpm/)** · [Guía de uso](https://andres-beleno.github.io/ruta-critica-cpm/guia.html)

Herramienta web para programar proyectos con el **método de la ruta crítica (CPM)**. Escribes las actividades, sus predecesores y su duración, y la app calcula los tiempos, la holgura y dibuja el diagrama de red con la ruta crítica marcada.

## Qué hace

- Calcula **IP, TP, IL, TL y la holgura** de cada actividad (pasada hacia adelante y hacia atrás).
- Dibuja el **diagrama de red** y resalta en rojo la ruta crítica. Se descarga en PNG 4K o se copia como imagen.
- Carga actividades desde **Excel (.xlsx) o CSV**, con o sin encabezado.
- Trae dos ejercicios de ejemplo y guarda el trabajo en el navegador.
- Explica paso a paso cómo se calcula cada valor.

## Cómo se calcula

- **Hacia adelante:** IP = mayor TP de los predecesores (0 si no tiene); TP = IP + t.
- **Hacia atrás:** TL = menor IL de los sucesores (la duración total si no tiene); IL = TL − t.
- **Holgura:** H = TL − TP. Las actividades con H = 0 forman la ruta crítica.

## Tecnología

HTML + JavaScript en un solo archivo, sin servidor. Lectura de Excel con [SheetJS](https://sheetjs.com/).

---
Andrés Beleño · Ingeniería Industrial · Universidad del Magdalena

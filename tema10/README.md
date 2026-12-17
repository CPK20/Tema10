# Tarea 10 · Cafetería con patrones

**Autor:** Carlos Posadas Kalman · Desarrollo Web en Entorno Cliente (DWEC) · 2.º DAW · Curso 2026-27

> **Plantilla de la tarea 10.** Cómo usarla:
>
> 1. Copia esta carpeta en tu repositorio de DWEC y cámbiale el nombre a `tema10`.
> 2. Casi todo viene hecho. Tu trabajo está donde pone `TODO`: en `index.html` y en los cuatro archivos de `js/`.
> 3. Ábrela siempre con Live Server: con doble clic (`file://`) el navegador no carga los módulos.
> 4. Sustituye las imágenes de `capturas/` por las tuyas, **con el mismo nombre**.
> 5. Todo lo que va entre [corchetes] es un hueco: cámbialo por lo tuyo. Al terminar, borra este aviso.


## Capturas

### a) Ejercicio 1: los módulos

<img src="capturas/a-modulos.png" alt="La cafetería con mi nombre y la consola con el error de crearBebida" width="600">

El error es ReferenceError: crearBebida is not defined.  Esto ocurre porque la funcion existe en bebidas.js y se importa a app.js.  Al trabajar con modulos, la funcion no pertenece al ámbito global y por eso no nos deja ejecutarla desde la consola.

### b) Ejercicio 2: mi bebida y mi extra

<img src="capturas/b-especial.png" alt="La carta con mi bebida especial y mi extra, y un pedido con ellas" width="600">

En esta captura se ve mi bebida "Especial Carlos", que cuesta 1,60 € porque mi nombre tiene seis letras. Mediante el patrón Decorador añado extra de caramelo por 0,30 €, obteniendo un precio final de 1,90 €.

### c) Ejercicio 3: el pedido avisa

<img src="capturas/c-firma.png" alt="El pedido después de quitar una bebida, con mi firma y el registro" width="600">

En esta captura se muestra cómo, al eliminar una bebida del pedido, se actualizan automáticamente la lista, el precio total, el contador, el registro de avisos y mi firma gracias al patrón Observador.

## Uso de IA

[Si has usado IA: qué herramienta, para qué y qué hiciste después con su respuesta. Si no la has usado, borra este apartado.]

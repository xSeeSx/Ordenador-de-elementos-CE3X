# <img src="assets/icono.svg" width="48" height="48" alt=""> Ordenador de elementos CE3X

**Programa gratuito para ordenar elementos en CE3X 2.3 y 3.2**, sin tener que volver a introducir los datos del certificado energético. Permite cambiar el orden de cerramientos, fachadas, cubiertas, ventanas, huecos y puentes térmicos de la envolvente térmica de un archivo `.cex`.

[**Descargar gratis el Ordenador de elementos CE3X para Windows**](https://github.com/xSeeSx/Ordenador-de-elementos-CE3X/releases/latest) · [Historial de versiones](https://github.com/xSeeSx/Ordenador-de-elementos-CE3X/releases)

## Cómo ordenar elementos en CE3X

Si has introducido los cerramientos de un edificio en un orden incorrecto o quieres reorganizar la lista de elementos de la envolvente de un certificado de eficiencia energética, puedes utilizar esta herramienta externa para moverlos sin borrarlos ni crearlos de nuevo.

1. Descarga el ZIP de Windows desde el enlace anterior y extrae todo su contenido.
2. Abre `Ordenador_CE3X.exe` y selecciona o arrastra tu certificado residencial `.cex` de CE3X 2.3 o 3.2.
3. Arrastra los elementos a su nueva posición o utiliza **Subir**, **Bajar**, **Al inicio** y **Al final**.
4. Pulsa **Guardar copia**. Se propone el nombre `nombre_ORDENADO.cex` en la carpeta del archivo original.
5. Abre la copia en la misma versión de CE3X y comprueba el resultado.

Compatible con Windows 10 y 11 de 64 bits. Es portátil e incluye Python: no necesitas instalarlo ni instalar complementos de CE3X.

![Interfaz del ordenador de elementos CE3X para mover cerramientos, huecos y puentes térmicos mediante arrastre](https://github.com/xSeeSx/Ordenador-de-elementos-CE3X/releases/download/v0.3.1/vista_previa.png)

## Qué elementos de CE3X se pueden reordenar

| Elementos de la envolvente térmica | Funcionamiento |
| --- | --- |
| Cerramientos, fachadas, cubiertas, suelos y particiones | Cambia el orden de los cerramientos junto con sus elementos asociados. |
| Ventanas y huecos | Reordena los huecos dentro de su propio cerramiento. |
| Puentes térmicos | Cambia el orden de los puentes térmicos dentro de su cerramiento. |

Al mover una fachada, sus huecos y puentes térmicos la acompañan. No se permite cambiar un hueco o puente térmico de cerramiento asociado.

La interfaz muestra filas compactas, grupos plegables y animación de deslizamiento con un indicador de inserción. Puedes soltar antes o después de otro elemento compatible, desplazarte automáticamente cerca de los bordes y cancelar con Esc. La animación de 167 ms respeta la configuración de Windows.

**Atajos:** deshacer `Ctrl+Z`, rehacer `Ctrl+Y`, abrir `Ctrl+O`, guardar copia `Ctrl+S`, mover `Ctrl+↑` / `Ctrl+↓`. Las flechas izquierda y derecha permiten plegar y desplegar grupos.

## Preguntas frecuentes sobre ordenar elementos en CE3X

### ¿Cómo cambiar el orden de las fachadas en CE3X?

Abre el archivo CEX en el ordenador de elementos, selecciona la fachada y arrástrala hasta la posición deseada. El programa mantiene sus ventanas, huecos y puentes térmicos asociados.

### ¿Se pueden subir y bajar ventanas o puentes térmicos?

Sí, puedes moverlos con los botones o mediante arrastre, siempre dentro del cerramiento al que pertenecen. No hace falta volver a introducir sus propiedades.

### ¿Funciona con CE3X 2.3 y CE3X 3.2?

Sí, con archivos residenciales compatibles de ambas versiones. No convierte entre versiones ni admite por ahora certificados de pequeño o gran terciario.

### ¿Cambiar el orden modifica los datos del certificado energético?

La herramienta está diseñada para modificar únicamente el orden de las tres listas de la envolvente, conservando las propiedades, los tipos de datos, las asociaciones y la versión del archivo. Los otros 14 bloques del CEX se conservan byte a byte, incluidas instalaciones, medidas de mejora, sombras e informes. No recalcula el certificado ni modifica el original.

La validación estructural está automatizada, pero sigue pendiente comprobar visualmente los resultados dentro de CE3X y sus informes. Comprueba siempre la copia antes de utilizarla.

### ¿Es un complemento oficial de CE3X?

No. Es un programa independiente y gratuito, pensado para facilitar el trabajo con certificados de eficiencia energética. Incluye la avanzada tecnología de "subir y bajar elementos", a la espera de que Efinovatic la descubra y la Junta la homologue.

### ¿Se puede ordenar un archivo CEX sin conexión a Internet?

Sí. Los certificados se procesan localmente. Solo la comprobación de actualizaciones consulta GitHub, sin enviar certificados, rutas ni datos de los proyectos.

## Actualizaciones y compatibilidad

Al abrirse, el programa busca nuevas versiones sin bloquear la ordenación. También puedes pulsar **Buscar actualizaciones**. Si hay una versión posterior con paquete de Windows publicado, aparece un botón de descarga. Extrae el ZIP nuevo en otra carpeta.

**Herramienta experimental.** Se han ensayado la lectura, reordenación y conservación estructural con muestras sintéticas y ejemplos oficiales residenciales de CE3X 2.3 y 3.2. El programa rechaza estructuras desconocidas y nombres de cerramientos duplicados, porque harían ambiguas las asociaciones. Si no se supera la comprobación de seguridad, no se guarda la copia.

Si encuentras un fallo, [abre una incidencia](https://github.com/xSeeSx/Ordenador-de-elementos-CE3X/issues) indicando la versión de CE3X, el movimiento realizado y el resultado. Revisa los archivos antes de compartirlos si contienen datos personales.

## Más programas que te pueden interesar

**[Conversor CE3X 3.2 a CE3X 2.3](https://github.com/xSeeSx/Conversor-CE3X-3.2-a-CE3X-2.3)** - Convierte certificados residenciales 3.2 para abrirlos en CE3X 2.3, conservando los datos compatibles y avisando de las adaptaciones necesarias.

[Descargar conversor CE3X](https://github.com/xSeeSx/Conversor-CE3X-3.2-a-CE3X-2.3/releases/latest)

## Desarrollo

Motor en Python estándar e interfaz nativa de Windows en C, sin dependencia del repositorio del conversor. Lector de pickle inerte: no importa módulos de CE3X ni ejecuta funciones serializadas.

Pruebas: `python -B -m unittest discover -s fuentes -v`.

Para compilar en Windows: Python 3.11 y Zig 0.13.0 en el PATH y `./fuentes/compilar_windows.ps1`. Coloca Python 3.11.9 embebido de 64 bits en `runtime/`. El flujo de GitHub Actions compila, prueba el motor con ambos Python, comprueba la comunicación con el EXE, captura la ventana y genera el ZIP mediante `python -B scripts/empaquetar.py`.

Licencia del runtime de Python incluida en `runtime/LICENSE.txt` del ZIP.

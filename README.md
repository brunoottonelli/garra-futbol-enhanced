# ⚽ Garra Fútbol Enhanced Edition

Versión no oficial para Windows con pantalla panorámica **16:9 y 16:10**, tanteador ajustado y controles configurables para **dos mandos de Xbox**. El juego guarda las partidas y las preferencias en su propia carpeta.

## Empezar a jugar

1. Descargá el [ZIP de la última versión](https://github.com/brunoottonelli/garra-futbol-enhanced/releases/latest) y extraelo completo en una carpeta donde puedas guardar archivos.
2. Abrí **`Garra adaptable/Jugar.exe`**.
3. Dejá **Automático** y **Pantalla completa**, o elegí un tamaño de ventana. Pulsá **Jugar**.

Los dos ejecutables que llevan el formato de pantalla en el nombre comparten los recursos y las partidas. Dejá ambos junto a `Jugar.exe`, las bibliotecas DLL y la carpeta `assets`.

## Jugar de a dos

Conectá los mandos por USB o Bluetooth y abrí **Mandos Xbox** en el selector.

1. Elegí **Asignar jugador 1**, pulsá **A** en el primer mando y soltalo.
2. Elegí **Asignar jugador 2** y repetí el paso con el otro mando.
3. Mové cada stick por separado y comprobá que responda solo su columna. Pulsá **Guardar**.
4. Entrá en **Jugar → Amistoso → Dos jugadores**.

| Control inicial | En el partido | En el menú |
| --- | --- | --- |
| Stick izquierdo o cruceta | Mover al jugador | Navegar |
| A | Pasar o cambiar de jugador | Aceptar |
| B | Tirar o barrerse | Volver |
| Menú / Start | Pausar o reanudar | — |

El jugador 1 maneja los menús cuando está conectado. Ambos pueden pausar el partido. Para cambiar un botón, abrí la lista de la acción y pulsá el botón deseado en ese mando.

- **Teclado y mando.** Elegí **Desactivado** en la columna de quien use el teclado. Con dos mandos activos, el juego ignora las teclas de movimiento, tiro y pase durante el partido de dos jugadores para evitar entradas duplicadas.
- **Mandos invertidos.** Windows puede cambiar los números al reconectar los mandos. Cerrá el juego y volvé a asignarlos desde el selector.
- **Movimiento involuntario.** Aumentá la zona muerta del stick en la columna correspondiente.

## Pantalla y TV

El modo automático toma la resolución de la pantalla principal de Windows. Si usás un televisor, elegilo como pantalla principal o seleccioná **Solo segunda pantalla** antes de abrir el selector.

| Pantalla de ejemplo | Formato | Resolución interna |
| --- | --- | --- |
| 1920 × 1080 o 3840 × 2160 | 16:9 | 544 × 306 |
| 1920 × 1200 | 16:10 | 480 × 300 |

La imagen se escala a la resolución de salida. Si elegís otro formato a mano, pueden aparecer franjas negras para mantener las proporciones.

## Partidas y portabilidad

Para llevarte el juego con tu progreso, cerralo y copiá **toda la carpeta `Garra adaptable`**. Los archivos personales se generan al jugar o guardar preferencias y se excluyen de Git.

| Archivo dentro de `Garra adaptable` | Contenido |
| --- | --- |
| `Datos/Partidas/garrafutbol.dat` | Progreso y opciones del juego |
| `Datos/mandos.ini` | Asignaciones y botones |
| `Datos/pantalla.txt` | Formato y tamaño de ventana |

## Requisitos y créditos

Windows con soporte para aplicaciones de 32 bits, DirectX 9 y .NET Framework 4.x. Los mandos son opcionales y deben ser compatibles con XInput.

Juego original de **Batovi Games Studio**. Esta adaptación es independiente. Los derechos del juego, sus gráficos, su música y las bibliotecas de terceros pertenecen a sus respectivos titulares.

# Bitácora de errores y ajustes

| Nº | Archivo               | Error encontrado                            | Mensaje o pista del error                                  | Causa identificada                                        | Ajuste aplicado                        | Resultado                                                 |
| -: | --------------------- | ------------------------------------------- | ---------------------------------------------------------- | --------------------------------------------------------- | -------------------------------------- | --------------------------------------------------------- |
|  1 | src/main.py           | Variable incorrecta para cargar el CSV      | NameError: name 'DATAFILE' is not defined                  | Se utilizó una variable que no existía                    | Se reemplazó DATAFILE por DATA_FILE    | El archivo CSV se cargó correctamente                     |
|  2 | src/main.py           | Columnas inexistentes en el DataFrame       | KeyError al intentar acceder a 'cantidad_total' y 'fincas' | Los nombres no coincidían con las columnas reales del CSV | Se cambiaron por 'cantidad' y 'finca'  | Se generaron correctamente los resúmenes de producción    |
|  3 | src/generar_visual.py | Columna inexistente para generar el gráfico | KeyError relacionado con 'cantidades'                      | El nombre de la columna no existía en el CSV              | Se reemplazó por la columna 'cantidad' | El gráfico pudo generarse correctamente                   |
|  4 | src/generar_visual.py | Variable incorrecta para guardar el gráfico | NameError: name 'GRAPH_PATH' is not defined                | Se utilizó una variable no definida                       | Se reemplazó GRAPH_PATH por GRAPH_FILE | El archivo grafico_resultados.png se generó correctamente |

## Reflexión técnica

### ¿Qué aprendiste al corregir los errores?

Aprendí a interpretar mensajes de error en Python, revisar nombres de variables y columnas, validar rutas de archivos y utilizar la exploración de datos para identificar inconsistencias entre el código y la estructura real de los datos. También comprendí la importancia de realizar pruebas graduales durante el desarrollo.

### ¿Qué comando te ayudó más a validar el proyecto?

El comando que más ayudó fue:

python src/validar_artefacto.py

porque permitió verificar automáticamente la ejecución de los programas y la existencia de los archivos requeridos para la entrega.

### ¿Qué mejorarías si tuvieras más tiempo?

Implementaría validaciones adicionales para detectar errores antes de la ejecución, mejoraría el diseño visual del gráfico generado y agregaría más indicadores estadísticos al reporte para facilitar el análisis de la información.

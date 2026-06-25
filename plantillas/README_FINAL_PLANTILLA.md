# Artefacto Semana 15 - README final

## Nombre del proyecto

Sistema de análisis y visualización de producción agrícola para fincas rurales.

## Problema contextual

Una comunidad rural necesita comprender los resultados de producción registrados en diferentes fincas para identificar tendencias, comparar rendimientos y facilitar la toma de decisiones basada en datos.

## Solución propuesta

Se desarrolló una solución en Python capaz de:

* Leer información desde un archivo CSV.
* Analizar los datos de producción agrícola.
* Calcular indicadores relevantes por producto, finca y zona.
* Generar automáticamente un reporte técnico.
* Crear un gráfico de barras para comunicar visualmente los resultados.
* Validar la correcta ejecución de los componentes del proyecto.

## Integrantes y roles

**Integrante:** Salomé Bedoya

**Rol desempeñado:**

* Corrección de errores del código fuente.
* Ejecución de pruebas.
* Generación de reportes.
* Elaboración de documentación técnica.
* Validación final del artefacto.

## Entorno utilizado

* Sistema operativo: Windows
* Editor de código: Visual Studio Code
* Lenguaje de programación: Python 3
* Librerías utilizadas:

  * pandas
  * matplotlib

## Requisitos

* Python 3.10 o superior
* Dependencias especificadas en requirements.txt

## Instalación

```bash
pip install -r requirements.txt
```

## Ejecución

```bash
python src/00_verificar_entorno.py
python src/01_explorar_datos.py
python src/main.py
python src/generar_visual.py
python src/validar_artefacto.py
```

## Resultados generados

* `resultados/reporte_resultados.txt`
* `resultados/grafico_resultados.png`

## Evidencias

Las pruebas realizadas y los ajustes aplicados se encuentran documentados en:

* `evidencias/bitacora.md`
* `evidencias/pruebas.md`
* `evidencias/roles_equipo.md`

Además, el resumen visual se encuentra en:

* `presentacion/resumen_visual.md`

## Conclusión

El proyecto permitió transformar datos almacenados en un archivo CSV en información útil para el análisis de la producción agrícola. Mediante el uso de Python, pandas y matplotlib se automatizó el procesamiento de datos, la generación de reportes y la creación de recursos visuales. La corrección de errores intencionales fortaleció las habilidades de depuración, validación y documentación técnica, logrando un artefacto funcional y listo para su entrega.

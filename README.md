# Bajo peso al nacer en Guatemala

**Autor:** Luis Villaseñor\
**Período de estudio:** 2009–2024\
**Lenguaje:** R\
**Estado:** en desarrollo

> **Importante:** los registros individuales contenidos en este repositorio son datos generados artificialmente con fines docentes y de reproducibilidad. Ninguna fila corresponde a una persona real. La simulación reproduce de manera aproximada patrones demográficos, temporales y epidemiológicos plausibles de los nacimientos en Guatemala, pero no debe utilizarse para producir estimaciones oficiales.

## Índice {#índice}

1.  [Resumen del proyecto](#resumen-del-proyecto)
2.  [Preguntas exploratorias](#preguntas-exploratorias)
3.  [Resultados](#resultados)
4.  [Datos](#datos)
    - [Base simulada](#base-simulada)
    - [Información territorial](#información-territorial)
5.  [Definición de bajo peso al nacer](#definición-de-bajo-peso-al-nacer)
6.  [Problemas de calidad y datos ausentes](#problemas-de-calidad-y-datos-ausentes)
7.  [Preparación de la muestra analítica](#preparación-de-la-muestra-analítica)
8.  [Análisis exploratorio](#análisis-exploratorio)
9.  [Diccionario de variables](#diccionario-de-variables)
10. [Patrones incorporados en la simulación](#patrones-incorporados-en-la-simulación)
11. [Organización del proyecto](#organización-del-proyecto)
12. [Validaciones automáticas](#validaciones-automáticas)
13. [Reproducción del análisis](#reproducción-del-análisis)
14. [Estado actual](#estado-actual)
15. [Uso de inteligencia artificial](#uso-de-inteligencia-artificial)

## Resumen del proyecto {#resumen-del-proyecto}

Este proyecto se desarrolla en el marco del curso de Visualización y Análisis de Datos Medioambientales de la Pontificia Universidad Católica de Chile, bajo la orientación de la profesora [Sara Acevedo](https://github.com/Saryace).

El bajo peso al nacer es un importante indicador de salud maternoinfantil y se asocia con mayor riesgo de morbimortalidad neonatal, alteraciones del crecimiento y consecuencias posteriores para la salud.

Este proyecto desarrolla un flujo reproducible en R para explorar la evolución del peso al nacer y del bajo peso al nacer en Guatemala entre 2009 y 2024. Para permitir que todo el análisis pueda publicarse y ejecutarse sin utilizar información individual confidencial, se generó una base de **100.000 nacimientos ficticios** mediante simulación reproducible.

La base incluye información sobre fecha y peso al nacer, sexo, edad y características maternas, lugar y atención del parto, vía del parto y departamento y municipio de residencia materna.

La simulación incorpora de forma deliberada patrones temporales y territoriales plausibles, entre ellos disminución del número de nacimientos, aumento progresivo del bajo peso al nacer, estacionalidad, cambios en la distribución de la edad materna, diferencias territoriales, cambios en la atención y lugar del parto y una pequeña proporción de registros con problemas de calidad o datos ausentes.

El objetivo es disponer de una base suficientemente realista para desarrollar un flujo completo y reproducible de **generación, validación, limpieza, análisis exploratorio y visualización de datos**.

[Volver al índice](#índice)

## Preguntas exploratorias {#preguntas-exploratorias}

1.  ¿Cómo se distribuye el peso al nacer en la población simulada?
2.  ¿Cómo ha evolucionado la prevalencia de bajo peso al nacer entre 2009 y 2024?
3.  ¿Existe un patrón estacional del bajo peso al nacer según el mes de nacimiento?
4.  ¿Cómo varía la prevalencia de bajo peso al nacer entre departamentos y municipios de residencia materna?
5.  ¿Cómo varía la prevalencia de bajo peso al nacer según la edad materna?

[Volver al índice](#índice)

## Resultados {#resultados}

Los resultados del análisis exploratorio, junto con sus visualizaciones, código e interpretación, se encuentran disponibles en el [informe reproducible elaborado en Quarto](https://lvillaluis28.github.io/bajo-peso-nacer-guatemala/exploracion_quarto.html).

[Volver al índice](#índice)

## Datos {#datos}

### Base simulada {#base-simulada}

La base inicial contiene **100 000 registros generados artificialmente** correspondientes al período 2009–2024.

Se crea mediante:

```         
02_scripts/01_generar_base_sintetica.R
```

y se guarda como:

```         
01_datos/nacimientos_guatemala.rds
```

La generación utiliza una semilla fija:

```         
set.seed(20261116)
```

Por lo tanto, ejecutar nuevamente el script con las mismas dependencias y archivos de referencia produce la misma base.

La simulación no selecciona, modifica ni anonimiza registros individuales de una base real. Cada observación se genera mediante distribuciones probabilísticas definidas explícitamente en el código.

### Información territorial {#información-territorial}

Los nombres y códigos municipales provienen de un archivo público de la **Secretaría de Planificación y Programación de la Presidencia de Guatemala (SEGEPLAN)**:

```         
01_datos/datos_referencia/catalogo_municipios_segeplan_2026.xlsx
```

El catálogo contiene los **340 municipios de Guatemala** y se utiliza para asignar nombres y códigos territoriales y para aproximar el peso relativo de los municipios mediante información poblacional.

Los siete municipios incorporados después de 2009 solo pueden recibir registros a partir del año correspondiente definido en el script.

Para la visualización geoespacial se utilizan los límites de los 340 municipios de Guatemala, obtenidos del [servicio de información geográfica de CONRED](https://sig.conred.gob.gt/server/rest/services/Hosted/Limites_municipales_340/FeatureServer/0).

El archivo cartográfico se encuentra disponible en:

`01_datos/datos_referencia/limites_municipales_guatemala.geojson`

Los códigos municipales fueron armonizados con el catálogo de SEGEPLAN. Durante este proceso se identificó y corrigió una inconsistencia en los códigos correspondientes a Sansare y Sanarate, conservando intacto el archivo cartográfico original.

[Volver al índice](#índice)

## Definición de bajo peso al nacer {#definición-de-bajo-peso-al-nacer}

Se define bajo peso al nacer como:

**peso al nacer \<2500 gramos**

La variable `low_birth_weight` toma los valores:

- `1`: peso \<2500 g;

- `0`: peso ≥2500 g;

- `NA`: peso desconocido.

Para el análisis se consideran plausibles los pesos comprendidos entre **500 y 5000 g**.

Los valores inferiores a 500 g o superiores a 5000 g se introducen deliberadamente en una pequeña proporción de registros para permitir ejercicios de validación y limpieza, pero no se consideran elegibles para la muestra analítica.

[Volver al índice](#índice)

## Problemas de calidad y datos ausentes {#problemas-de-calidad-y-datos-ausentes}

La base inicial contiene problemas de calidad introducidos deliberadamente para reproducir situaciones frecuentes en bases administrativas.

| **Problema**                    | **Proporción** |
|---------------------------------|----------------|
| Peso al nacer desconocido       | 0,6 %          |
| Peso extremo (\<500 o \>5000 g) | 0,4 %          |
| Fecha de nacimiento faltante    | 0,4 %          |
| Residencia materna faltante     | 0,9 %          |
| **Algún problema crítico**      | **2,3 %**      |

También se permiten valores ausentes en variables maternas como edad, educación, pertenencia indígena y estado marital. Estos registros no se eliminan automáticamente, ya que la presencia de `NA` en estas variables no impide necesariamente los análisis principales.

[Volver al índice](#índice)

## Preparación de la muestra analítica {#preparación-de-la-muestra-analítica}

El script:

```         
02_scripts/02_preparar_base_analitica.R
```

aplica los criterios de exclusión de forma secuencial y registra una única causa principal para cada registro excluido.

La muestra resultante se guarda como:

```         
01_datos/nacimientos_analisis.rds
```

El flujo de exclusiones también se representa gráficamente en:

```         
03_resultados/01_grafico-exclusiones.png
```

Para este proyecto exploratorio se utiliza una **muestra analítica única**, que exige peso plausible, fecha de nacimiento conocida y municipio de residencia materna identificado.

Las variables `eligible_national_lbw` y `eligible_spatial_lbw` permanecen en la base original para mostrar que los criterios de elegibilidad pueden variar según la pregunta de investigación. Por ejemplo, un análisis exclusivamente nacional puede utilizar registros con peso válido aunque el municipio sea desconocido.

[Volver al índice](#índice)

## Análisis exploratorio {#análisis-exploratorio}

El análisis exploratorio se realiza mediante:

```         
02_scripts/03_analisis_exploratorio.R
```

El script describe la muestra analítica y genera visualizaciones reproducibles para examinar seis aspectos principales:

1.  distribución del peso al nacer;

2.  tendencia anual de la prevalencia de bajo peso al nacer;

3.  patrón estacional según mes de nacimiento;

4.  diferencias de prevalencia entre departamentos y municipios;

5.  prevalencia según grupo de edad materna;

6.  porcentaje de datos ausentes en variables maternas.

Las prevalencias por año, mes, departamento y grupo de edad se acompañan de **intervalos de confianza del 95 %**. Para las proporciones se utilizan intervalos de Wilson.

Las visualizaciones utilizan líneas cuando el eje representa una secuencia temporal y gráficos basados en posición para comparar categorías, evitando representaciones innecesariamente complejas o potencialmente engañosas.

[Volver al índice](#índice)

## Diccionario de variables {#diccionario-de-variables}

| Variable | Descripción | Tipo de variable | Unidad de medida | Valores esperados | Permite NA |
|----|----|----|----|----|----|
| `record_id` | Identificador único | Identificador | No aplica | GTBPN000001–GTBPN100000; único por registro | No |
| `birth_date` | Fecha de nacimiento | Fecha | AAAA-MM-DD | 2009-01-01 a 2024-12-31 | No |
| `sex` | Sexo registrado del recién nacido | Categórica nominal binaria | No aplica | Male; Female | No |
| `birth_weight_g` | Peso al nacer | Cuantitativa continua | g | 500–5000 | No |
| `low_birth_weight` | Indicador de bajo peso al nacer | Categórica nominal binaria | No aplica | 0 = ≥2500 g; 1 = \<2500 g | No |
| `maternal_age` | Edad materna al momento del nacimiento | Cuantitativa discreta | Años | 12–49 | Sí |
| `maternal_age_group` | Grupo de edad materna | Categórica ordinal | No aplica | \<15; 15–19; 20–24; 25–29; 30–34; 35–39; ≥40 | Sí |
| `maternal_education` | Nivel educacional materno agrupado | Categórica ordinal | No aplica | None; Primary; Secondary; Higher education | Sí |
| `maternal_indigenous_status` | Pertenencia indígena materna | Categórica nominal binaria | No aplica | Indigenous; Non-Indigenous | Sí |
| `maternal_marital_status` | Estado marital materno | Categórica nominal | No aplica | Single; Married; Consensual union | Sí |
| `birth_attendance` | Categoría de la persona que atendió el parto | Categórica nominal | No aplica | Medical; Paramedical; Comadrona; Empirical; None | No |
| `birth_place_group` | Lugar del parto agrupado | Categórica nominal | No aplica | Health facility; Home; Other | No |
| `delivery_mode` | Vía del parto | Categórica nominal binaria | No aplica | Vaginal; Cesarean | No |
| `maternal_department_code` | Código del departamento de residencia materna | Categórica nominal | No aplica | 01–22 | No |
| `maternal_department_name` | Nombre del departamento de residencia materna | Categórica nominal | No aplica | 22 departamentos de Guatemala | No |
| `maternal_municipality_code` | Código del municipio de residencia materna | Categórica nominal | No aplica | Código de cuatro dígitos; 340 municipios | No |
| `maternal_municipality_name` | Nombre del municipio de residencia materna | Categórica nominal | No aplica | 340 municipios de Guatemala | No |
| `eligible_national_lbw` | Elegibilidad para análisis nacional de bajo peso al nacer | Categórica nominal binaria | No aplica | TRUE; FALSE | No |
| `eligible_spatial_lbw` | Elegibilidad para análisis territorial de bajo peso al nacer | Categórica nominal binaria | No aplica | TRUE; FALSE | No |

El diccionario completo se genera mediante el script [`04_generar_diccionario.R`](02_scripts/04_generar_diccionario.R) y está disponible en formato Excel en [`04_documentacion/diccionario_variables.xlsx`](04_documentacion/diccionario_variables.xlsx).

[Volver al índice](#índice)

## Patrones incorporados en la simulación {#patrones-incorporados-en-la-simulación}

La generación de los datos no supone independencia absoluta entre las variables.

El riesgo de bajo peso al nacer depende probabilísticamente de distintas características para permitir que el análisis exploratorio identifique patrones epidemiológicos plausibles, entre ellos:

- mayor frecuencia en edades maternas extremas;

- diferencias territoriales;

- diferencias según sexo;

- variación según educación materna;

- aumento de la frecuencia de bajo peso al nacer entre 2009 y 2024;

- mayor frecuencia aproximadamente entre mayo y agosto.

Estas relaciones son **parámetros de simulación** y no deben interpretarse como estimaciones causales ni como resultados epidemiológicos obtenidos de la población guatemalteca.

[Volver al índice](#índice)

## Organización del proyecto {#organización-del-proyecto}

``` text
bajo-peso-nacer-guatemala/
├── 01_datos/
│   ├── nacimientos_guatemala.rds                    # Base de datos simulada original
│   ├── nacimientos_analisis.rds                     # Base analítica posterior a las exclusiones
│   └── datos_referencia/                            # Fuentes públicas de información territorial
│       ├── catalogo_municipios_segeplan_2026.xlsx    # Catálogo y población municipal de SEGEPLAN
│       └── limites_municipales_guatemala.geojson    # Límites municipales obtenidos de CONRED
│
├── 02_scripts/
│   ├── 01_generar_base_sintetica.R                   # Generación y validación de datos simulados
│   ├── 02_preparar_base_analitica.R                  # Aplicación de criterios de exclusión
│   ├── 03_analisis_exploratorio.R                    # Análisis descriptivo y visualizaciones
│   └── 04_generar_diccionario.R                      # Generación del diccionario de variables
│
├── 03_resultados/
│   ├── 01_grafico-exclusiones.png                   # Flujo de selección de la muestra analítica
│   ├── 02_grafico-distribucion-peso.png              # Distribución del peso al nacer
│   ├── 03_grafico-tendencia-lbw.png                  # Prevalencia anual de BPN
│   ├── 04_grafico-estacionalidad-lbw.png             # Prevalencia mensual de BPN
│   ├── 05_grafico-lbw-departamento.png               # Prevalencia de BPN por departamento
│   ├── 06_grafico-lbw-edad-materna.png               # Prevalencia de BPN según edad materna
│   └── 07_grafico-datos-ausentes.png                 # Completitud de las variables maternas
│
├── 04_documentacion/
│   └── diccionario_variables.xlsx                   # Diccionario de variables de la base analítica
│
├── docs/                                            # Sitio web generado mediante Quarto
│   ├── 03_resultados/                               # Recursos gráficos del informe
│   ├── site_libs/                                   # Recursos necesarios para la visualización web
│   ├── exploracion_quarto.html                      # Informe reproducible publicado
│   ├── index.html                                   # Página de entrada del sitio web
│   └── search.json                                  # Índice de búsqueda del sitio web
│
├── renv/                                            # Configuración del entorno computacional
│   ├── activate.R                                   # Activación del entorno de R
│   ├── settings.json                                # Configuración de renv
│   └── .gitignore                                   # Exclusiones del entorno local
│
├── .Rprofile                                        # Activación automática de renv
├── .gitignore                                       # Archivos excluidos del control de versiones
├── _quarto.yml                                      # Configuración del sitio web de Quarto
├── exploracion_quarto.qmd                           # Informe reproducible y análisis geoespacial
├── index.qmd                                        # Documento fuente de la página de entrada
├── bajo-peso-nacer-guatemala.Rproj                    # Archivo de proyecto de RStudio
├── renv.lock                                        # Registro de dependencias y sus versiones
├── LICENSE                                          # Licencia MIT
└── README.md                                        # Documentación general del proyecto
```

[Volver al índice](#índice)

## Validaciones automáticas {#validaciones-automáticas}

La generación de la base simulada y la preparación de la muestra analítica incluyen controles automáticos de integridad, consistencia y calidad de los datos.

| Etapa | Validación | Criterio de aceptación |
|----|----|----|
| Catálogo territorial | Cobertura territorial | 340 municipios únicos y 22 departamentos. |
| Catálogo territorial | Códigos departamentales | Todos los códigos pertenecen al catálogo de departamentos. |
| Catálogo territorial | Población municipal | Todos los valores poblacionales son mayores que cero. |
| Cartografía municipal | Cobertura territorial | Exactamente 340 registros municipales. |
| Cartografía municipal | Integridad de códigos | Códigos municipales únicos y sin valores ausentes. |
| Cartografía municipal | Correspondencia territorial | Coincidencia de todos los códigos municipales con el catálogo de SEGEPLAN. |
| Cartografía municipal | Armonización de códigos | Correspondencia correcta de los códigos de Sansare (0206) y Sanarate (0207). |
| Cartografía municipal | Integridad geométrica | Geometrías válidas y no vacías. |
| Análisis geoespacial | Correspondencia con la base analítica | Todos los códigos municipales de la base analítica deben estar presentes en la cartografía y no contener valores ausentes. |
| Análisis geoespacial | Validez del desenlace | El indicador de bajo peso al nacer únicamente puede tomar los valores 0 y 1. |
| Análisis geoespacial | Integridad de la unión de datos | Se conserva el número de registros cartográficos y los totales de nacimientos y casos de bajo peso al nacer de la base analítica. |
| Base simulada | Número de registros | Exactamente 100 000 registros. |
| Base simulada | Período de estudio | 16 años distintos, comprendidos entre 2009 y 2024. |
| Base simulada | Cobertura departamental | 22 departamentos distintos, sin contar valores ausentes. |
| Base simulada | Cobertura municipal | 340 municipios distintos, sin contar valores ausentes. |
| Base simulada | Formato de códigos municipales | Exactamente cuatro dígitos en los códigos no ausentes. |
| Base simulada | Coherencia territorial | Los primeros dos dígitos del código municipal coinciden con el código departamental. |
| Base simulada | Problemas críticos de calidad | Máximo 3 % de los registros. |
| Base simulada | Datos ausentes en variables maternas | Máximo 5 % por variable: edad, grupo de edad, educación, pertenencia indígena y estado marital. |
| Base simulada | Peso al nacer desconocido | Exactamente 600 registros (0,6 %). |
| Base simulada | Pesos extremos inferiores | Exactamente 200 registros con peso inferior a 500 g. |
| Base simulada | Pesos extremos superiores | Exactamente 200 registros con peso superior a 5000 g. |
| Base simulada | Elegibilidad nacional | Máximo 3 % de registros no elegibles. |
| Base simulada | Elegibilidad territorial | Máximo 3 % de registros no elegibles. |
| Base analítica | Número de registros | Coincide con el número de registros incluidos tras aplicar los criterios de exclusión. |
| Base analítica | Completitud del peso al nacer | Sin valores ausentes. |
| Base analítica | Rango del peso al nacer | Entre 500 y 5000 g, inclusive. |
| Base analítica | Completitud de la fecha de nacimiento | Sin valores ausentes. |
| Base analítica | Completitud de la residencia materna | Sin valores ausentes en el código municipal. |

Los controles se implementan mediante `stopifnot()` en los scripts de generación y preparación de datos y en el análisis geoespacial desarrollado en Quarto. El incumplimiento de cualquiera de los criterios detiene la ejecución correspondiente.

[Volver al índice](#índice)

## Reproducción del análisis {#reproducción-del-análisis}

Las dependencias y sus versiones se gestionan mediante `renv` y se encuentran registradas en el archivo `renv.lock`.

Para restaurar el entorno computacional, abrir el proyecto en RStudio y ejecutar:

``` r
renv::restore()
```

Los scripts de la carpeta `02_scripts/` deben ejecutarse en orden numérico, desde la raíz del proyecto.

El informe reproducible se genera mediante Quarto a partir del archivo `exploracion_quarto.qmd`.

Los datos simulados, la muestra analítica, las visualizaciones y el diccionario de variables pueden regenerarse mediante la ejecución de los scripts correspondientes.

[Volver al índice](#índice)

## Estado actual {#estado-actual}

Actualmente se encuentran implementados:

- generación reproducible de 100 000 registros ficticios;

- validación automática de la base generada;

- preparación de una muestra analítica de 97 700 registros;

- documentación gráfica del flujo de exclusiones;

- análisis exploratorio de peso al nacer y bajo peso al nacer;

- análisis temporal, estacional, territorial y por edad materna;

- evaluación gráfica de datos ausentes;

- generación reproducible del diccionario de variables.

- integración y validación de información cartográfica municipal;

- visualización geoespacial interactiva de la prevalencia de bajo peso al nacer;

- elaboración y publicación del informe reproducible mediante Quarto y GitHub Pages;

- gestión del entorno computacional mediante `renv`.

[Volver al índice](#índice)

## Uso de inteligencia artificial {#uso-de-inteligencia-artificial}

Se utilizó **ChatGPT (OpenAI)** como herramienta de apoyo para revisar la estructura del proyecto, apoyar la redacción de documentación y desarrollar y depurar código en R

La definición de las preguntas de investigación, las decisiones metodológicas, la revisión del código y la interpretación de los resultados permanecen bajo responsabilidad del autor.

[Volver al índice](#índice)

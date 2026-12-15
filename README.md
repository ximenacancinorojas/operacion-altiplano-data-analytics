# Operación Altiplano

**Auditoría de calidad de datos e inteligencia de inventario y compras**  
Prueba técnica · Analista de Datos  
**Autora:** Ximena Cancino Rojas  
**Fecha de corte analítico:** 11 de diciembre de 2026

Carpeta principal: [Operacion\_Altiplano](https://drive.google.com/drive/folders/1PA4X7gj1zvDxcW_nDNYOidPXK9jvEGqr?usp=drive_link)

## 1\. Descripción del proyecto

Operación Altiplano es una auditoría integral de una exportación de 2,675 SKU del Portal de Proveedores de Distribuidora Ferretera del Altiplano. Su propósito es transformar el catálogo original en información trazable y útil para la Dirección de Compras, identificando riesgos de calidad, exposición económica, concentración de proveedores, agotamientos y alternativas de suministro.

El proyecto integra un proceso reproducible en Python, un catálogo limpio con conservación de los datos originales, evidencia de las reglas de transformación, un tablero interactivo de seis páginas y documentos de comunicación ejecutiva y técnica.

## 2\. Acceso a los entregables

| Entregable | Acceso | Propósito |
| :---- | :---- | :---- |
| **Dashboard interactivo** | [Abrir en Looker Studio](https://datastudio.google.com/reporting/f8f17af7-2cb3-4edb-ad72-cc749efad61a/page/2aQFG?hl=en) | Explorar los indicadores y consultar productos individuales. |
| **Resumen ejecutivo** | [PDF](https://drive.google.com/open?id=1kShTJeob9lXv-0ydH2doH3JJUO_7qNzb) | Respuestas a las preguntas de Compras, hallazgos e iniciativas prioritarias. |
| **Diagnóstico narrativo** | [PDF](https://drive.google.com/open?id=1YE5wkeez0e6KJWoyke1BGIjlWRHSdlWS) | Metodología, incidencias, criterios de limpieza y cobertura. |
| **Diagnóstico técnico** | [Excel](https://docs.google.com/spreadsheets/u/0/d/11AkKKVpp2dDyjd_mtEbR_VV_6zeo6mbn/edit) | Evidencia cuantitativa de calidad de datos. |
| **Catálogo limpio oficial** | [Excel](https://docs.google.com/spreadsheets/u/0/d/1BtOR28rPfkdgFEx4RfsFFwA3DY3CU--c/edit) · [CSV](https://docs.google.com/spreadsheets/u/0/d/1BtOR28rPfkdgFEx4RfsFFwA3DY3CU--c/edit) | Base auditada con trazabilidad de los datos originales y corregidos. |
| **Bitácora de limpieza** | [Excel](https://docs.google.com/spreadsheets/u/0/d/1Hw143RwazbUqqhkT6HD_ni1vEhIvbCp6/edit) | Reglas, acciones, justificaciones y transformaciones. |
| **Notebook de análisis** | [Jupyter / Colab](https://drive.google.com/open?id=1KUaIprrgu8m0hoAQP7H9aJSe9d-TJ9jY) | Código, resultados y metodología reproducible. |
| **Respaldo estático del tablero** | [PDF](https://drive.google.com/open?id=1OiVDq3biIyoIGZf0_euhuJhzaDUI9ME6) | Consulta de las visualizaciones sin interactividad. |

El informe interactivo se consulta en Looker Studio. Su enlace también se conserva en [Enlace\_Dashboard.md](https://docs.google.com/document/u/0/d/1ejEJDoeuDexcSlDO83Exe_Ka-C6-JhF7/edit). Los enlaces relativos de esta tabla están diseñados para funcionar en GitHub o en la estructura local descomprimida.

<!-- Agregar aquí el enlace de lectura a la carpeta de Google Drive cuando esté disponible. -->

&nbsp;

## 3\. Principales resultados

| Indicador | Resultado |
| :---- | ----: |
| SKU auditados | 2,675 |
| Existencias registradas | 1,429,603 unidades |
| Valor calculable del inventario | \$1,614,113,846.33 MXN |
| Cobertura de valoración | 99.63% |
| Confiabilidad original → final | 87.78% → 97.46% |
| SKU agotados | 160 (5.98%) |
| Concentración de los tres principales proveedores (CR3) | 42.35% |
| SKU con precio atípico | 85 |
| Valor asociado a SKU señalados | \$762,360,182.75 MXN (47.23%) |
| SKU que concentran aproximadamente el 80% del valor | 287 |
| SKU con fecha de alta válida | 2,617 |

**Implicaciones para el negocio.** La valoración del inventario es sensible a un grupo reducido de precios señalados. La revisión económica debe focalizarse sin perder de vista la disponibilidad de productos esenciales y complementarios: un artículo agotado puede tener valor de inventario nulo y, al mismo tiempo, ser relevante para completar una compra. La auditoría permite identificar candidatos a revisión y alternativas de suministro, sujetas a validación comercial.

Los indicadores de referencia, sus denominadores y limitaciones se documentan en [Resumen\_KPI\_Validado.csv](https://drive.google.com/open?id=1ldeJyJhIMAO0EgYNtqAJujOf3mxQzXTA). El [resumen ejecutivo](https://drive.google.com/open?id=1kShTJeob9lXv-0ydH2doH3JJUO_7qNzb) desarrolla las implicaciones y recomendaciones.

## 4\. Metodología

El [notebook](https://drive.google.com/open?id=1KUaIprrgu8m0hoAQP7H9aJSe9d-TJ9jY) se organiza en dos partes:

| Etapa | Alcance |
| :---- | :---- |
| **I. Diagnóstico y limpieza (capítulos 01–10)** | Perfilado de la fuente, reglas de calidad, índice de confiabilidad, semáforo de incidencias, normalización, trazabilidad, cobertura y bitácora. |
| **II. Analítica de negocio (capítulos 11–24)** | Valoración, ABC y Pareto, antigüedad de registro, concentración CR3/HHI, comparabilidad textual, brechas de precio, surtido, agotamientos, anomalías, sensibilidad monetaria, altas temporales, segmentación y prioridades. |

Se conservan los SKU y los valores originales para auditoría. Los valores que no pueden recuperarse con certeza se marcan según las reglas documentadas, sin imputarlos arbitrariamente. Las métricas emplean denominadores acordes con su cobertura. La comparabilidad de artículos se basa en coincidencias textuales aceptadas y no equivale a una certificación técnica de sustitución.

## 5\. Tablero de Business Intelligence

[**Consultar tablero interactivo de Operación Altiplano**](https://datastudio.google.com/reporting/f8f17af7-2cb3-4edb-ad72-cc749efad61a/page/2aQFG?hl=en)

| Página | Contenido |
| :---- | :---- |
| 01 · Resumen ejecutivo | Indicadores globales, exposición económica y alertas. |
| 02 · Inteligencia de inventario | ABC, Pareto y antigüedad de registro frente al valor. |
| 03 · Proveedores y cobertura | Concentración económica, distribución por proveedor y ciudad, y amplitud de surtido. |
| 04 · Disponibilidad y precios | Agotamientos, estadísticas de precios, anomalías y sensibilidad monetaria. |
| 05 · Calidad y evolución | Confiabilidad original y final, cobertura, incidencias y altas temporales. |
| 06 · Explorador de productos | Consulta por SKU, comparación de ofertas y prioridades de revisión. |

La fuente principal es [Catalogo\_Analitico\_LOOKER.csv](http://04_Looker/Catalogo_Analitico_LOOKER.csv), a nivel SKU. Las [tablas auxiliares](http://04_Looker/Tablas_Auxiliares/) contienen métricas preagregadas y se complementan con los anexos. El [diccionario de campos](http://04_Looker/Diccionario_Campos_Looker.csv) documenta unidades, agregaciones, denominadores y restricciones de interpretación.

Al importar los datos, conservar `SKU` como texto, los campos monetarios y cantidades como números y las fechas como fechas. No sumar atributos repetidos de grupos ni combinar tablas con distinta granularidad sin controlar la cardinalidad. La participación económica por SKU usa como denominador el total fijo del corte.

## 6\. Estructura de carpetas

La siguiente estructura corresponde a los archivos de entrega. Se muestran todos los directorios y los archivos principales; los CSV auxiliares y las figuras se conservan íntegramente en sus carpetas.

```
.
├── README.md
├── 01_Fuente/
│   ├── Archivo_original.xlsx
│   └── Prueba técnica Data Analyst.xlsx
├── 02_Notebook/
│   └── Operacion_Altiplano.ipynb
├── 03_Entregables_Oficiales/
│   ├── Resumen_ejecutivo.pdf
│   ├── Diagnostico_Narrativo_Operacion_Altiplano.pdf
│   ├── Diagnostico_Calidad_Datos.xlsx
│   ├── Bitacora_Reglas_Limpieza.xlsx
│   ├── Catalogo_Limpio_OFICIAL.xlsx
│   └── Catalogo_Limpio_OFICIAL.csv
├── 04_Looker/
│   ├── Enlace_Dashboard.md
│   ├── Operación-Altiplano.pdf
│   ├── Catalogo_Analitico_LOOKER.csv
│   ├── Diccionario_Campos_Looker.csv
│   ├── Resumen_KPI_Validado.csv
│   └── Tablas_Auxiliares/
├── 05_Anexos/
│   ├── Agotamiento/
│   ├── Altas_Temporales/
│   ├── Anomalias/
│   ├── Antiguedad/
│   ├── Articulos_Comparables/
│   ├── Calidad/
│   ├── Cobertura_Surtido/
│   ├── Comparacion_Precios/
│   ├── Inventario_ABC/
│   ├── Prioridades/
│   ├── Proveedores/
│   └── Segmentacion/
└── 06_Figuras/
```

### Guía de consulta de los anexos

| Directorio | Evidencia principal |
| :---- | :---- |
| [Agotamiento](https://drive.google.com/open?id=1LODGH_Ol8um3_3gP9FhdAlvxGkC6Wyoq) | SKU agotados, asociaciones y comparaciones robustas. |
| [Altas\_Temporales](https://drive.google.com/open?id=1PQewSHBFrT_fYX-CIrHgbMtPVk-cN1tu) | Composición anual de las altas. |
| [Anomalias](https://drive.google.com/open?id=1GmQ7SIfYqV84IGmBgHLeUEfMNOoGDRtn) | Detección, impacto por SKU y escenarios de valoración. |
| [Antiguedad](https://drive.google.com/open?id=1AC7sXd7H0GEilWtU9JU5LtcYuCMAOyir) | Correlaciones, cuadrantes y candidatos de revisión. |
| [Articulos\_Comparables](https://drive.google.com/open?id=1nXvFCq_7S05dWb8Va5RpBSXHeqxecte2) | Equivalencias y candidatos no fusionados. |
| [Calidad](https://drive.google.com/open?id=15ASAzve_8vo98lcUtoMefVi6OUQqtsPj) | Perfil original, reglas, incidencias, transformaciones, cobertura y bitácora metodológica. |
| [Cobertura\_Surtido](http://Cobertura_Surtido/) | Disponibilidad por proveedor y ciudad, cestas ilustrativas y similitud de surtido. |
| [Comparacion\_Precios](http://Comparacion_Precios/) | Desviaciones por SKU y alternativas disponibles de menor precio registrado. |
| [Inventario\_ABC](https://drive.google.com/open?id=1liMuszFcGFfERRSboUbd1CAMHkjMbRak) | Pareto detallado, clase A y sus alertas de precio. |
| [Prioridades](https://drive.google.com/open?id=1rnwsDVxY6FMU7D2pjLIFtNbtsD5OzKfr) | Matriz de actuaciones, evidencia y respuestas a Compras. |
| [Proveedores](https://drive.google.com/open?id=1ndLcdp_rGY_d_IrpVC3NtmVpOR8fUCRf) | Relación proveedor-ciudad y participación por categoría. |
| [Segmentacion](https://drive.google.com/open?id=1Wht4ChzZlcdQAqplt9CLrHHFLbTD7vYF) | Evaluación exploratoria de K-means. |
| [06\_Figuras](https://drive.google.com/open?id=1qn1T1TZpnyDoj6AWlAeNvI0geszHqr6T) | Gráficas generadas mediante Python. |

Las dos copias de Excel en 01\_Fuente/ tienen el mismo hash SHA-256 en esta entrega; no constituyen dos fuentes diferentes.

## 7\. Reproducción del análisis

### Entorno recomendado

Python 3 en Google Colab. Las bibliotecas externas utilizadas por el notebook son `numpy`, `pandas`, `matplotlib`, `seaborn`, `scipy`, `openpyxl`, `scikit-learn`, `threadpoolctl` e `ipython`.

Si alguna dependencia no está disponible en el entorno, instalarla antes de ejecutar:

```sh
pip install numpy pandas matplotlib seaborn scipy openpyxl scikit-learn threadpoolctl ipython
```

### Ejecución en Google Colab

1. Descargar o copiar la estructura de carpetas conservando sus nombres.

2. Abrir `02_Notebook/Operacion_Altiplano.ipynb` en Google Colab y autorizar el montaje de Google Drive.

3. En la primera celda de configuración, ajustar `PROYECTO` a la ubicación real de la carpeta de trabajo y seleccionar la copia original. Para evitar problemas de acentos en nombres de archivo, puede utilizarse:

```py
FUENTE = PROYECTO / '01_Fuente' / 'Archivo_original.xlsx'
```

4. Mantener `CORTE = pd.Timestamp('2026-12-11')` y `SEED = 42` para reproducir el corte de esta entrega.

5. Ejecutar todas las celdas en orden y comprobar las validaciones de exportación. Guardar manualmente el notebook con sus resultados en `02_Notebook/`.

6. Contrastar los resultados con `04_Looker/Resumen_KPI_Validado.csv` antes de actualizar las fuentes del tablero.

**Precaución:** ejecutar sobre una copia de trabajo. La celda final del notebook vuelve a generar `README.md` y puede sobrescribir esta versión de presentación, además de regenerar los archivos de salida. Conservar una copia del README y de los documentos finales. Para ejecución fuera de Colab, deben adaptarse las rutas de configuración y omitirse las celdas de montaje de Drive.

La fecha de corte corresponde a la fecha de análisis; no se conoce la fecha exacta de extracción del Portal. El notebook incluye comprobaciones de integridad de la fuente mediante SHA-256, unicidad de SKU, reconciliación de totales y consistencia entre las exportaciones oficiales XLSX y CSV.

## 8\. Supuestos y límites de interpretación

- El valor del inventario se calcula como precio unitario registrado × existencias válidas. No representa necesariamente costo de adquisición, inversión contable ni valor realizable.  
- La ciudad corresponde al proveedor, no a una tienda, sucursal ni almacén.  
- La fecha de alta corresponde al registro del producto; no permite inferir antigüedad física del stock, duración del agotamiento o crecimiento neto del catálogo.  
- Un precio estadísticamente atípico es una señal de revisión, no un error confirmado. Los escenarios que excluyen SKU señalados son ejercicios de sensibilidad, no correcciones ni estimaciones de ahorro.  
- Las coincidencias textuales y las cestas ilustrativas permiten explorar alternativas, pero requieren validación de especificaciones, unidades de venta, compatibilidad, logística y condiciones comerciales.  
- No se dispone de ventas, demanda, márgenes, movimientos históricos ni existencias por sucursal. No se cuantifican ventas perdidas, rotación, rentabilidad ni criticidad comercial observada.  
- El índice de confiabilidad mide el cumplimiento de las reglas definidas; no certifica la exactitud comercial de todos los datos.

## 9\. Acceso y manejo de información

Proyecto preparado para evaluación técnica. Los archivos contienen información comercial y datos de contacto de proveedores; deben compartirse con los evaluadores mediante permisos de lectura y no publicarse sin autorización. El PDF del dashboard es un respaldo estático; la consulta interactiva requiere acceso al informe de Looker Studio.

---

**Ximena Cancino Rojas** · Prueba técnica de Analista de Datos · Operación Altiplano
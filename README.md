# Puente de Hilo · Simulador y Análisis de Ensayos

Aplicación web interactiva de archivo único diseñada para el **Laboratorio de Física II**. Combina un **banco digital interactivo de puente de hilo** (100 cm / 1000 mm) con herramientas completas para cargar mediciones experimentales, contrastarlas con el equilibrio teórico, propagar incertidumbres y exportar los resultados del ensayo.

> [!NOTE]
> **Sin instalación ni dependencias externas:** funciona 100 % de forma local en cualquier navegador moderno (incluso sin conexión a Internet) y guarda automáticamente los ensayos en el almacenamiento local del navegador (`localStorage`).

---

## Tabla de contenidos

- [Descripción general](#descripción-general)
- [Características principales](#características-principales)
- [Requisitos y puesta en marcha](#requisitos-y-puesta-en-marcha)
- [Modo de uso](#modo-de-uso)
  - [1. Configuración de unidades y ensayo físico](#1-configuración-de-unidades-y-ensayo-físico)
  - [2. Carga o importación de mediciones](#2-carga-o-importación-de-mediciones)
  - [3. Operación del banco de ensayo digital](#3-operación-del-banco-de-ensayo-digital)
  - [4. Análisis de resultados e incertidumbres](#4-análisis-de-resultados-e-incertidumbres)
  - [5. Registro digital y exportación a CSV](#5-registro-digital-y-exportación-a-csv)
- [Modelo físico y cálculo de incertidumbres](#modelo-físico-y-cálculo-de-incertidumbres)
- [Instrumental de referencia](#instrumental-de-referencia)
- [Formatos de importación y exportación](#formatos-de-importación-y-exportación)

---

## Descripción general

En el ensayo de **puente de hilo**, una resistencia incógnita $R_x$ se determina comparándola con una resistencia patrón $R_p$ mediante un hilo conductor uniforme de longitud fija $L = 100\text{ cm}$ ($1000\text{ mm}$) y un galvanómetro de cero central.

Esta aplicación permite a estudiantes y docentes:

1. **Simular el circuito en tiempo real**, observando el desplazamiento del cursor, la deflexión de la aguja del galvanómetro y los límites eléctricos de seguridad del instrumental.
2. **Gestionar múltiples ensayos físicos**, calculando automáticamente $L_2$ y $R_x$ para cada lectura experimental.
3. **Evaluar la calidad experimental** mediante gráficos de distribución, errores absoluto y relativo, y propagación completa de incertidumbres (Tipo A y Tipo B con factor de cobertura $k = 2$).

---

## Características principales

| Módulo | Capacidades |
| :--- | :--- |
| **Unidades dinámicas** | Conversión instantánea entre `cm`/`mm`, `Ω`/`mΩ`, `A`/`mA` y `V`/`mV` en toda la interfaz, gráficos y exportaciones. |
| **Tema claro / oscuro** | Botón en el encabezado para alternar entre modo claro y oscuro, con detección inicial de preferencia del sistema y guardado automático en el navegador. |
| **Filtro de luz azul** | Modo lectura cálido independiente (combinable con tema claro u oscuro) con tres niveles de intensidad (`Suave`, `Medio`, `Intenso`) mediante atenuación multiplicativa del canal azul y guardado automático. |
| **Ensayos múltiples** | Creación, renombrado y conmutación entre ensayos independientes con guardado automático en el navegador. |
| **Importador nativo** | Carga directa de mediciones desde **TXT**, **CSV**, **TSV** y libros de **Excel (`.xlsx`)** sin librerías externas, con vista previa y validación automática. |
| **Banco SVG interactivo** | Esquema vectorial en vivo con hilo graduado, cursor deslizable, galvanómetro amplificado de cero central y métricas instantáneas ($L_1$, $R_x$ en equilibrio, $\Delta V/V$). |
| **Fuente de CC y alertas** | Cálculo automático ($V_s = R_p \cdot I_{\text{máx}}$) o ajuste manual de tensión, corriente de rama y avisos cuando se superan los límites de la guía ($3\text{ V}$ en el hilo, $30\text{ V}$ en la fuente o $I_{\text{máx}}$). |
| **Estadística e incertidumbre** | Gráfico de puntos apilados frente al equilibrio teórico, cálculo de errores absoluto/relativo y presupuesto de incertidumbre combinada ($u_A$, $u_{\text{regla}}$, $u_{\text{patrón}}$) con resultado final redondeado a $k = 2$. |
| **Registro y exportación CSV** | Historial de lecturas digitales por método (`Manual`, `Automático`, `Dato físico`, `Media física`) y descarga en CSV con formato compatible con Excel en español (BOM UTF-8, separador `;` y coma decimal). |

---

## Requisitos y puesta en marcha

- **Navegador compatible:** Google Chrome, Microsoft Edge, Firefox o Safari actualizado (requiere soporte de `DecompressionStream` para importar archivos `.xlsx`).
- **Ejecución:**
  1. Descargá o guardá `index.html` en tu equipo.
  2. Hacé doble clic sobre el archivo para abrirlo directamente en tu navegador.
  3. No requiere instalación, compilación ni servidor web.

---

## Modo de uso

### 1. Configuración de unidades y ensayo físico

1. Si lo deseás, configurá la comodidad visual desde el encabezado: alterná entre **Modo claro** / **Modo oscuro** y activá **Filtro luz azul** (con intensidad `Suave`, `Medio` o `Intenso`) de forma independiente. Ambas preferencias se guardan automáticamente.
2. En el panel **Unidades del ensayo**, elegí las unidades de trabajo para longitud (`cm` o `mm`), resistencia (`Ω` o `mΩ`), corriente (`A` o `mA`) y tensión (`V` o `mV`).
3. En **Ensayo físico**, utilizá el ensayo inicial o presioná **Nuevo ensayo** para crear una serie independiente y asignale un nombre descriptivo.
4. Ingresá el valor de la resistencia patrón utilizada (**$R_p$ física**) y la **$R_x$ de referencia** (si disponés de un valor nominal o medido por otro método).
   - Al actualizar estos valores, el banco digital adopta automáticamente las mismas resistencias.

### 2. Carga o importación de mediciones

Podés incorporar las posiciones de equilibrio $L_1$ (medidas desde el extremo de $R_x$) de dos maneras:

- **Carga manual:**
  - Escribí el valor de $L_1$ en el campo **L₁ medida** (admite coma o punto decimal) y presioná **Agregar medición**.
  - Cada fila de la tabla muestra automáticamente $L_2$ y $R_x$ calculada, e incluye botones para:
    - **Probar:** posiciona el cursor del banco digital en esa lectura.
    - **Editar:** modifica el valor registrado.
    - **Quitar:** elimina la lectura de la serie.

- **Importación desde archivo (TXT, CSV, TSV o `.xlsx`):**
  1. Desplegá la sección **Importar mediciones · TXT, CSV o Excel**.
  2. Seleccioná tu archivo (hasta 16 MB y 20 000 filas).
  3. Si es un archivo `.xlsx`, elegí la **Hoja de Excel**; si es texto plano, verificá el **Separador** (o dejalo en *Automático*).
  4. Confirmá la **Unidad de $L_1$ en el archivo** (`cm` o `mm`), si la primera fila contiene encabezados y qué columna corresponde a $L_1$.
  5. Verificá la vista previa y presioná **Agregar al ensayo**.

> [!TIP]
> También podés reimportar un archivo **CSV exportado previamente** por la propia aplicación: el importador detecta automáticamente la columna `Serie` y omite las filas digitales para cargar únicamente las lecturas físicas.

### 3. Operación del banco de ensayo digital

En el panel **Ajustes manuales** junto al **Banco de ensayo**:

1. **Fuente de CC ideal:** elegí la corriente máxima $I_{\text{máx}}$ correspondiente al resistor de la caja patrón (`1,5 A`, `0,5 A`, `0,15 A` o `0,05 A`) y seleccioná si querés calcular $V_s = R_p \times I_{\text{máx}}$ o ingresar una tensión manual. Controlá las alertas si se superan los límites seguros del hilo o de la fuente.
2. **Paso del cursor:** elegí entre `0,1 cm` (`1 mm`, apreciación de la regla de la guía) o `0,01 cm` (`0,1 mm`, ajuste digital fino).
3. **Búsqueda del equilibrio:** desplazá el cursor usando el deslizador, el campo numérico o los botones `− 0,1 cm` / `+ 0,1 cm` hasta centrar la aguja del galvanómetro en `0`.
   - Presioná **Equilibrar automáticamente** para llevar el cursor a la posición teórica más cercana dentro de la resolución seleccionada.
   - Presioná **Restablecer ajustes** para restaurar las resistencias del ensayo físico y centrar el cursor en la mitad del hilo.

### 4. Análisis de resultados e incertidumbres

En la tarjeta **Resultados del ensayo**:

- Observá las tarjetas de **Media física de $L_1$**, **Equilibrio teórico** y la brecha **Teoría − media física**.
- Analizá el **gráfico de distribución**: los puntos azules muestran cada medición física (apilando valores repetidos) y la línea vertical naranja indica el equilibrio teórico del modelo.
- Consultá el **Error absoluto y relativo** respecto de la resistencia de referencia.
- En **Propagación de incertidumbres**, verificá o ajustá:
  - **División de regla** (por defecto `1 mm`).
  - **Límite del patrón** (por defecto `±0,2 %` de $R_p$).
- Con al menos **dos mediciones físicas**, la aplicación desglosa cada componente de incertidumbre y presenta el **Resultado final** formateado con dos cifras significativas en la incertidumbre expandida ($k = 2$).

### 5. Registro digital y exportación a CSV

- En **Registro digital**, presioná **Registrar lectura** para guardar una instantánea del estado actual del banco (método empleado, $R_x$, $R_p$, paso, $L_1$, $L_2$, $R_x$ por razón, $\Delta V/V$, $V_s$ e $I_{\text{máx}}$). Usá **Quitar última** si necesitás deshacer un registro.
- Presioná **Descargar CSV** para obtener el archivo `TP4_<Nombre_del_ensayo>.csv`, que reúne tanto la serie física como la serie digital en las unidades activas.
- En **Comparación con el laboratorio**, podés usar **Situar cursor cerca de la media** para llevar el banco digital al promedio de tus mediciones experimentales.

---

## Modelo físico y cálculo de incertidumbres

### Ecuaciones del puente

Para un hilo uniforme de longitud fija $L = 100\text{ cm}$, con $x = L_1$ medido desde el extremo de $R_x$ y $L_2 = L - x$:

- **Condición de equilibrio:**

  $$
  R_x = R_p \cdot \frac{L_1}{L_2} = R_p \cdot \frac{x}{L - x}
  $$

- **Posición teórica de equilibrio:**

  $$
  L_{1,\text{ideal}} = L \cdot \frac{R_x}{R_x + R_p}
  $$

- **Desbalance relativo normalizado (detector ideal de alta impedancia):**

  $$
  \frac{\Delta V}{V} = \frac{L_1}{L} - \frac{R_x}{R_x + R_p}
  $$

### Propagación de incertidumbres ($k = 2$)

Al existir una restricción geométrica fija ($L_2 = L - L_1$), la propagación se realiza sobre una única variable espacial $x = L_1$ con coeficientes de sensibilidad promediados sobre la serie:

$$
\frac{\partial R_x}{\partial x} = \frac{R_p \, L}{(L - x)^2}, \qquad \frac{\partial R_x}{\partial R_p} = \frac{x}{L - x}
$$

Los tres aportes estándar se combinan en cuadratura:

1. **Repetibilidad (Tipo A):**

   $$
   u_A = \frac{s(R_x)}{\sqrt{n}}
   $$

2. **Resolución de la regla (Tipo B, distribución rectangular, media división):**

   $$
   u_{\text{regla}} = \overline{\left(\frac{\partial R_x}{\partial x}\right)} \cdot \frac{\Delta_{\text{regla}} / 2}{\sqrt{3}}
   $$

3. **Tolerancia de la caja patrón (Tipo B, distribución rectangular, con $\text{tol}$ en %):**

   $$
   u_{\text{patrón}} = \overline{\left(\frac{\partial R_x}{\partial R_p}\right)} \cdot \frac{\text{tol} \cdot R_p}{100\,\sqrt{3}}
   $$

Finalmente:

$$
u_c = \sqrt{u_A^2 + u_{\text{regla}}^2 + u_{\text{patrón}}^2}, \qquad U = 2\,u_c
$$

---

## Instrumental de referencia

La aplicación incluye en pantalla la documentación resumida del instrumental especificado en la guía del TP 4:

- **Resistencia incógnita ($R_x$):** nominal $5\text{ }\Omega$, potencia máxima $2\text{ W}$.
- **Caja de resistencias patrón ($R_p$):** de clavijas, clase $0{,}2$, con corrientes máximas admisibles por década:
  - `0,1 · 0,2 · 0,3 · 0,4 Ω` → `1,5 A`
  - `1 · 2 · 3 · 4 Ω` → `0,5 A`
  - `10 · 20 · 30 · 40 Ω` → `0,15 A`
  - `100 · 200 · 300 · 400 Ω` → `0,05 A`
- **Galvanómetro ($G$):** *The Welch Scientific Company*, cat. **2732A**, cero central (`L`: $\pm 500\text{ }\mu\text{A}$; sin pulsar: $\pm 5\text{ V}$; `R`: $\pm 100\text{ mV}$).
- **Potenciómetro de hilo:** longitud $1000\text{ mm}$, apreciación $1\text{ mm}$, tensión máxima $3\text{ V}$.
- **Fuente de CC:** hasta $30\text{ V}$ y $3\text{ A}$.

---

## Formatos de importación y exportación

- **Importación admitida:** `.txt`, `.csv`, `.tsv` (UTF-8, UTF-16 LE/BE o Windows-1252) y `.xlsx` (Excel moderno). Acepta desde listas simples de un número por línea hasta tablas multi-columna con encabezados.
- **Exportación CSV:** codificación UTF-8 con BOM (`\uFEFF`), columnas separadas por `;` y decimales con coma `,`, incluyendo las columnas `Serie`, `N`, `Método`, `Rx ref`, `Rp`, `Paso cursor`, `L1`, `L2`, `Rx por razón`, `Desbalance (%)`, `Vs` e `Imax`.
- **Respaldo:** dado que el guardado automático reside en el navegador local, se recomienda descargar el archivo CSV al finalizar cada práctica de laboratorio.

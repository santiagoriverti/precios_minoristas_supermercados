# precios_minoristas_supermercados

GitHub: santiagoriverti/precios_minoristas_supermercados
Local: C:\Users\sriverti\Desktop\INECO\Repositorios\precios_minoristas_supermercados
Autor: Santiago Riverti — investigador independiente

---

## 🟢 ESTADO ACTUAL / HANDOFF [2026-11-17] — leer esto primero

- **2026-12-16 (brecha celíaca = EL trabajo, para *Económica*)**: los investigadores pidieron los puntos 1-3 (ya estaban en la CELDA 13) y una tabla por categoría y por cadena. Decisión del usuario: todo insumo del artículo sale de correr los notebooks. Hecho en `gen_nb06.py`: `MES_FIN_PARES = 'completo'` (la CELDA 13 sin el mes a medias) y las `Tabla_*` (categoría, tipo, cadena, cadena × subtipo, región; IC por sucursal, ajustada M6) en el Excel de pares y en `*_tablas_articulo_*.xlsx` (BRECHA_CELIACA §18.11). Simulación con el caché de la corrida de Colab del 16/12 (zips de relleno, `scratchpad`; el caché vino en `Downloads/output_brecha*-20261216*.zip`); esperados `simulacion_2026-12-16/pares/` y `simulacion_06b_2026-12-16/pares/`. Corrida de Colab del 16/12 tarde = simulación (s16 OK). Después: `MES_FIN = 'completo'` en la CELDA 5 corta el mes a medias de TODO el notebook (Excel principal y gráficos incluidos) y el caché guarda todo mes completo. **Próximo**: volver a correr nb06 y nb06b en Colab (con el caché, minutos) para que el Excel principal y los PNG salgan de 2026-11, y mandar `*_tablas_articulo_2026-11.xlsx` a los investigadores (las tablas no cambian). Pendientes del mail: la sección 3 (dinámica por rubro 2022-2026, descriptiva) y decidir la canasta principal (fija o amplia). Lo que no cierra del resumen que hicieron los investigadores con IA: el rango +92/+129% entre sucursales (es +88/+106%), NOA y Cuyo +115/120% contra Patagonia +101% (en los pares el orden se invierte y, ajustado, ±3 pp) y el 9% del gasto (es 5,2% fija / 11,0% amplia del gasto en alimentos).

- **Repo**: `main` = `origin/main` al cierre (ver `git log`). Commits del 2026-10-23: `678e9b9` (nb06: canasta fija
  2022-2026 + estimador por subtipo + BUG-46), `b02871c` (documentación para retomar) y el de la tarde (revisión de la
  primera corrida de Colab del nb06 + BUG-47) y el de la noche (`46e426b`, serie TPD del nb06); el 2026-10-26, la
  revisión de la segunda corrida de Colab; el 2026-10-27, el panel de expertos del nb06, el nb06b, la corrida de Colab
  verificada y, a la noche, la segunda revisión de expertos; el 2026-10-29, `35c247a` (nb08 v3: nivel general vs
  provincias y vs grandes rubros) y el de la documentación de ese día; el 2026-10-30, el **nb10** (canasta reponderada
  contra el IPC + predicción del IPC del mes, commit `042b34e`; bloque "nb10" de abajo) y el de la documentación para
  retomar. **16 tests en OK** (el del nb06 tiene 54 controles desde
  el 2026-10-27, noche; la suite se corre con `docs/auditoria/scripts_nb06_2026-10/s19_suite_tests.py`). En una PC nueva:
  `git clone`, `pip install -r requirements.txt` y los tests de `CLAUDE.md`.
- **Datos en la PC del INECO** (el usuario bajó el 23/10 todo el Drive; **desde la tarde del 23/10 están en
  `C:\Users\sriverti\Downloads\carga\`**): `2022A.zip` … `2026B.zip` (idénticos a `MyDrive/carga/`; el `2026B` trae
  jul-2026 y ago-oct 2026 del SEPA diario al 22/10) y `carga-20261023T013908Z-1-001..010.zip` (la carpeta `carga` entera:
  los mismos zips, `ar.json`, `IPC.xlsx`, `output_canasta*`, `output_trazabilidad/` con sus cachés —la de Georef está en
  el `-009`—, `maestro_sepa_completo.csv.gz`; no hay `output_brecha`). Trabajo intermedio del nb06 (~320 MB):
  `C:\Users\sriverti\proyectos\nb06_brecha_celiaca_20261023\` (README adentro; `simulacion/sim_v2/` = el notebook
  vigente con el caché, `georef_sucursales.parquet` = la caché de Georef del nb09; en otra PC se rehace con s7-s15).
  Desde el 2026-10-26 (BUG-49): `canasta_v9/` (canasta corregida), `seleccion/seleccion_v9*`, `simulacion/sim_super_v9/`
  (lectura de los 116 candidatos, caché `brecha_v3_80a827f5`) y `simulacion/sim_v5/`. Desde el 2026-10-27:
  `canasta_v12/` (= la canasta vigente; `canasta_v13/` es la misma con la regla de misma marca con tope),
  `simulacion/sim_v9/` (= los esperados vigentes, caché `brecha_v3_5fc88a8c` con los 25 ADICIONALES; `datos/` con los
  paneles), `simulacion/sim_super_amplia/` (lectura amplia de 1.781 candidatos, ago-2025 → oct-2026, caché
  `brecha_v3_6659af73`) y `canasta_amplia_v1/` (primera canasta amplia, s18). El `IPC.xlsx` del Drive, extraído, en
  `C:\Users\sriverti\proyectos\carga_extraido_20261026\` (s11 `--ipc`). Desde el 2026-10-30 (nb10): el Excel del nb08 que pasó el usuario en
  `C:\Users\sriverti\Downloads\canasta_diaria_20220101_20261029.xlsx` (26 MB, 14 hojas, 01/01/2022 → 29/10/2026) y
  `C:\Users\sriverti\proyectos\nb10_reponderacion_ipc_20261030\` (README adentro: salida del nb10 de muestra, la prueba con el IPC hasta ago-2026, copia del IPC y
  los scripts de la exploración). Desde la noche del 2026-10-27 (segunda
  revisión): `simulacion/sim_v11/` (nb06) y `simulacion/sim_06b_v3/` (nb06b) = los esperados VIGENTES
  (`simulacion_2026-10-27b/`, `simulacion_06b_2026-10-27b/`); `canasta_v14/` y `canasta_amplia_v4/` = los CSV con
  `marca`; `colab_20261027/` y `colab_20261027b/` = las dos corridas de Colab del 27 (iguales a la simulación).

**Líneas de trabajo, en orden de prioridad:**

0. **Brecha celíaca — lo último, 2026-11-17: CELDA 13, pares y regresión descriptiva** (BRECHA_CELIACA §18, GUIA §0).
   El usuario pidió terminar los nb06/06b con un producto para estudiar con otros investigadores: **¿cuánto más paga un
   celíaco por el mismo producto en la misma sucursal, y de qué depende?** Decidido con el usuario: cadena = **bandera**;
   geografía en tres niveles (región, provincia, departamento); exportar en Excel y parquet; el resto "a mi criterio"
   con la mayor cobertura temporal posible.
   - **Aplicado**: CELDA 13 nueva al final de los dos notebooks (`_CELDA_13` en `gen_nb06.py`): pares sin TACC × con
     TACC del mismo subtipo, sucursal y mes en $/kg desde `MES_INICIO_PARES` = 2024-01; el 06b lee además ene-2024 →
     jul-2025 (CELDA 5 `_MES_LECTURA`; CELDA 7 separa `datos_lectura` y `datos_propias`; `_depurar_pares` replica los
     filtros de la CELDA 7): la brecha principal no cambia. Celda = promedio de los pares (`log_brecha`); regresión
     M1-M11 con efectos fijos ralos (LSMR), CR1 por bandera y empresa, WCR exacto (Webb); Shapley entre celdas y entre
     sucursales; traducción al gasto (22,7% alimentos en el gasto, ENGHo). **Marcas propias** sin TACC (`s21`,
     `docs/brecha_celiaca/marcas_propias_sin_tacc.csv`, `MARCAS_PROPIAS` en la CELDA 1: Carrefour 23, Libertad/Taeq 12,
     La Anónima 2; **DIA ninguna**) → nueva clave del caché: la primera corrida de Colab relee el SEPA (nb06 58 meses,
     06b 34). Salida `OUTPUT_DIR/pares/`; el Excel de detalle (un par por fila) apagado en el 06b (~3,5 M de pares, 450 MB).
     `s15` (clave con las marcas propias), `s16` (claves de las hojas de pares), `s17` (sin `Celdas` ni `Diccionario`).
   - **Validación**: test 64 controles (10 nuevos: pares por fuerza bruta, LSMR vs denso, WCR vs reestimar todo, Shapley
     a mano, ventana del 06b); suite 16/16; simulación con los zips del 17/11 (`C:\Users\sriverti\Downloads\brecha_celiaca\`:
     los 10 zips + las salidas de Colab del 17/11; trabajo en `C:\Users\sriverti\proyectos\nb06_brecha_celiaca_20261023\`
     `simulacion/sim_v12` (nb06), `sim_06b_v4` (06b) y `colab_20261117/`); Excel principal = Colab del 17/11 salvo el IPC
     (51/54 hojas). CELDA 13: 7 min (06) y ~10-21 min (06b); RAM 6,0 / 7,5 GB.
   - **Resultados**: fija +102% (mediana de celdas y de sucursales; p10-p90 de sucursales +88% a +106%), bandera 66% de la
     variación entre sucursales, categoría 76% entre celdas, regiones ±2% con la misma bandera (La Anónima −10%); amplia
     +105% / +116%, 72%, 82%; marca propia −8% / −3% (p WCR 0,05-0,35); densidad y HHI < 0,1%; gasto +5,2% / +11,0% de
     alimentos. Los números que citaba el usuario (+92 a +129%, NOA/Cuyo +115/120 vs Patagonia +101) no coinciden con
     las hojas: usar los de §18.8.
   - **2026-11-18, BUG-52**: la primera corrida de Colab del 06b llegó al final de la CELDA 13 y se quedó sin RAM al
     exportar `pares/` (el Excel principal, `datos/` y la regresión impresa estaban bien = simulación). Arreglo sin
     cambiar resultados: `datos_lectura` compacta (CELDA 7), la CELDA 13 libera las tablas intermedias de las celdas
     anteriores y `datos_lectura` (`_LECTURA_PARES_LIBERADA`), pares categóricos, M11 con sus columnas, `_ls` en una
     copia; pico 9,4 → 6,9 GB (PC). Banco por secciones: `proyectos\nb06_brecha_celiaca_20261023\ram\banco13.py`.
   - **2026-11-18, corrida de Colab del nb06** (relee 58 meses, ~48 min + CELDA 13 10 min): Excel principal = esperados
     (54/54) y el de pares 16/17: la hoja `Modelos` mostró que M9 (efecto fijo de departamento) tenía el HHI del
     departamento, absorbido (p-valor de ruido). Corregido: M9 sin el HHI y `_modelo` saca toda variable absorbida
     (`variables_absorbidas` en `Ajuste_modelos`); test 65; esperados `pares/` regenerados.
   - **2026-11-18, VALIDADO EN COLAB** (notebook `7bbd389`): nb06 y nb06b iguales a los esperados (principal 54/54,
     pares 17/17), sin falta de RAM; paneles parquet completos (06: 840.887 pares; 06b: 3.543.921). Salidas en
     `proyectos\nb06_brecha_celiaca_20261023\colab_20261118b\` y los zips en Downloads. La CELDA 13 está terminada.
   - **2026-11-20**: el usuario corrió los dos con precios actualizados (`2026B` con noviembre hasta el día 19). Solo
     cambió noviembre (meses anteriores idénticos; TPD ±0,3 pp). Esperados vigentes `simulacion_2026-11-20/` y
     `simulacion_06b_2026-11-20/` (de las corridas de Colab, en `colab_20261120/`). Doc para investigadores (Claude Docs,
     https://claude.ai/artifact/ByV1DoPuS8ZJsa8aCjAB9p) actualizado a esta corrida.
   - **Siguiente (si se retoma)**: análisis con los investigadores sobre `pares/`; para otra corrida, comparar con
     `s16` contra `docs/brecha_celiaca/simulacion_2026-11-17` (y `/pares`) y `simulacion_06b_2026-11-17`.

1. **Brecha celíaca (nb06 y nb06b) — lo último, 2026-10-27 noche: segunda revisión de expertos** (EVALUACION_EXPERTOS
   §14, BRECHA_CELIACA §17, guía `docs/brecha_celiaca/GUIA_INVESTIGADORES.md`). El usuario pidió revisar, como el mejor
   equipo de estadística y economía, si canastas y productos sirven para estimar la brecha y su distribución (tiempo,
   territorio, concentración, cadenas; cada cadena vende productos distintos y cambian), corregir lo necesario para
   que el Excel y `datos/` sirvan a investigadores, actualizar toda la documentación, commitear y pushear. Decidido con
   el usuario: estimador por subtipo + pares de la misma marca como robustez; dos notebooks (06 evolución, 06b nivel).
   - **Veredicto**: las canastas quedan. Faltaba inferencia por cadena (la empresa fija el precio de todas sus
     sucursales: R² de la empresa > 0,5 en 8 de 12 subtipos), control de composición (DIA 41% → 5% de las celdas),
     surtido y marca, y un error de datos (BUG-51).
   - **Aplicado**: bootstrap por empresa (`IC_grupos` `*_empresa`; fija +103,1%, IC por empresa +93,7% a +106,3%; con
     él ninguna región difiere del país); errores por empresa en TPD, hedónica y concentración (TPD del panel: IC de
     1,6 pp por sucursal, 15,8 pp por empresa); BUG-51 precios congelados (CELDA 7; Deheza Crisppino $290 abr-2023 →
     jul-2024; 3 rachas, 871 obs; 06b ninguna); hojas `Composicion_empresas`, `Varianza_empresa`, `Surtido_empresa`,
     `Prima_misma_marca` (spaghetti, penne y almohaditas ya son una sola marca; tirabuzón +134% contra +179%; 06b, 12
     pares), `Hedonica_grupos_anual`, `Precios_congelados`; hedónica con el surtido (prima base por subtipo;
     ChangoMas +0,6% con los mismos productos, +13% con su surtido); escenario por población (+104,4%; 06b +144,8%);
     bootstrap rápido verificado contra el directo; `datos/` con `productos.csv`, `diccionario_datos.csv`,
     `LEEME.md` y el panel de ADICIONALES; columna `marca` en los CSV (s10, s18). 57 hojas.
   - **Validación**: test 54 controles, suite 15/15; `sim_v11` y `sim_06b_v3`; s12 igual (también los congelados).
   - **Siguiente**: correr los dos notebooks en Colab (no relee el SEPA; con el caché ~15 min el 06 y ~20 el 06b) y
     comparar con `s16` contra `simulacion_2026-10-27b` y `simulacion_06b_2026-10-27b`; después, el subtipo vainillas.
   - **Reglas nuevas**: reportar los dos IC (por sucursal y por empresa); si se cambia `_canasta`/`_agg_tipo`,
     cambiar también el bootstrap rápido (la celda lo verifica contra el directo y se detiene si difieren); rutas
     absolutas a s11/s20; para iterar la 8c, `s20_banco_celdas.py`.

   Antes, **2026-10-27: panel de expertos** (`docs/EVALUACION_EXPERTOS_2026-10-27_nb06.md`;
   BRECHA_CELIACA §14.17 y §15). El usuario pidió evaluar, como un equipo de expertos en estadística y economía, si
   los productos y canastas sirven para la brecha y su distribución (tiempo, geografía, cadena, concentración) y
   dejar el notebook listo para correr desde GitHub con el Excel y los datos para el análisis propio.
   - **Veredicto**: mide bien la prima de precio (+103,1% en los últimos 12 meses, IC 95% +102,6% a +103,5%; siete de
     ocho escenarios de sensibilidad entre +100% y +109%; "solo equivalentes" +134%, por las galletas de arroz de
     saborizadas), el tiempo y las regiones (Patagonia +89%, casi dos tercios por surtido). No mide el costo de la
     dieta (41% del gasto en artículos con gluten de la ENGHo; falta el pan). Cadenas: con la canasta propia solo
     Carrefour y Cencosud son confiables; con los mismos productos (hedónica) las grandes difieren de −3,6% a +0,7%
     (DIA, poco dato: 3 subtipos en 3 meses). Concentración: sin efecto con empresa y región (p = 0,26 a 0,81).
     Disponibilidad del sin TACC: 68% de las sucursal-meses (DIA 42%). CBA: +$18.815 por adulto equivalente por mes.
   - **Aplicado**: equivalentes primero en s10 (las galletas de arroz salen de crackers; 62 productos en 43 líneas,
     75 códigos); misma marca con tope (no cambia la canasta fija); precios de una empresa fuera de escala (CELDA 7,
     `FACTOR_EMPRESA = 2.5`; 37 casos, DIA sep-2026); CELDA 8c (sensibilidad, índices de cada lado por efectos fijos
     contra el IPC, disponibilidad, IC por bootstrap, competencia local, concentración, hedónica de región y empresa
     con `confiable`, costo con la CBA, paneles en `datos/`); hoja `Resumen`; `IPC_XLSX`; test de 42 controles.
   - **Validación**: `sim_v9` = `s12` en los 3.244.531 precios y todas las brechas; esperados VIGENTES
     `docs/brecha_celiaca/simulacion_2026-10-27/`. **Colab (2026-10-27, tarde): igual a la simulación** (s16 48 de 48,
     r13 51 de 51, r14 caché, r15 mapa, `datos/`; EVALUACION §13; salida en `colab_20261027/`). Después, cinco
     detalles de los gráficos corregidos (CELDA 9; el Excel no cambia).
   - **Canasta amplia (nb06b, más tarde; BRECHA_CELIACA §16)**: `notebooks/06b_brecha_celiaca_canasta_amplia.ipynb`,
     generado por `gen_nb06.py` con las mismas celdas 2-13 que el 06. 10 tipos (los 5 + pan envasado, harinas,
     premezclas, alfajores, tapas), ago-2025 → oct-2026, 142 códigos en 109 líneas (`s18_canasta_amplia.py`; gramos
     con el consenso de las cadenas del 22/10; alfajores sueltos y en caja; harinas y premezclas separadas porque la
     harina caía en la plausibilidad del tipo). Brecha +143% (fija +103%); CBA +$156.474 por adulto equivalente por
     mes (el pan, 83%); harinas +383%, pan +199%, alfajores +15%; disponibilidad 74% (harinas 25%). Simulación
     `simulacion/sim_06b_v1/` (caché `brecha_v3_9f78d0f7`) = s12 `--cache`; esperados
     `docs/brecha_celiaca/simulacion_06b_2026-10-27/`.
   - **Siguiente**: (a) corrida de Colab del 06b → `s16` contra `simulacion_06b_2026-10-27` (y del 06 si se quieren
     los gráficos corregidos); (b) el subtipo vainillas.
   - **Reglas nuevas**: un análisis nuevo del nb06 va en la CELDA 8c de `gen_nb06.py` y tiene su fuerza bruta en
     `test_brecha_celiaca.py`; la simulación necesita `--ipc` para que `Indices_lados` coincida con Colab; el
     hedónico de un grupo con pocas celdas no se interpreta (columna `confiable`).

   Antes, 2026-10-26 (auditoría de la selección, BUG-49). El usuario pidió revisar la
   selección de productos con la carpeta `carga` (`docs/AUDITORIA_SELECCION_2026-10-26_nb06.md`, scripts `r20`-`r28`).
   - **Etiqueta**: contrastada con el listado ALG de ANMAT (`listadoalg.anmat.gob.ar`, buscador por marca en el
     navegador). Ningún con TACC está etiquetado sin TACC; Lasfor no tiene ALG y Snuks es su línea sin TACC.
   - **Cuatro errores de s9 corregidos** (pedido del usuario): `\btita\b`; Blue Patna es pasta AL HUEVO (ANMAT), fuera;
     oct-nov 2023 tolerados en los empalmes (entra el tirabuzón sin TACC Matarazzo); sabores de una línea que pasa
     (Lasfor, 7 de 8 comercios).
   - **Canasta**: 66 productos (77 códigos). La regla espejada saca además el Spaghetti Lucchetti y el Penne Matarazzo;
     la variante con las dos marcas (`sim_v5b`) da igual a < 1 pp.
   - **Simulación** con los 58 meses releídos (`sim_v5`, `s12` igual); esperados VIGENTES en
     `docs/brecha_celiaca/simulacion_2026-10-26b/`. Fideos +172,3% → +160,6%; canasta de los últimos 12 meses +122,7% →
     +118,0%; ChangoMas deja de ser confiable (su +140% era Blue Patna); 2.324 sucursales; penne imputado 16 meses en
     todas las sucursales (BRECHA_CELIACA §14.13).
   - **Colab (noche)**: la corrida con la canasta corregida dio IGUAL a la simulación (Excel 35/35 y 38/38, mapa,
     caché, salida; AUDITORIA_2026-10-26 §8; copia en `colab_20261026d/`).
   - **Revisión de los resultados** (AUDITORIA_SELECCION §7, `r29`-`r31`):
     - TPD del panel en oct-2023: artefacto (spaghetti sin pares, movido con los demás subtipos: −38%). La
       propuesta es moverlo con el mismo subtipo en todas las sucursales.
     - Con chips frágil (Pepitos sí está donde están las chips Smams).
     - Saladas: TPD 4 a 24 pp debajo de la descriptiva (galletas de arroz mezcladas con crackers).
     - Solo dos empresas confiables: hace falta la hedónica por cadena y HHI.
   - **Cierre de la noche** (BRECHA_CELIACA §14.15):
     - TPD del panel: el subtipo sin pares se mueve con el mismo subtipo en todas las sucursales (`movido_con`;
       test con 31 controles).
     - Pepitos 119 g (empalme de 3 códigos, vigencias ≤2023-01, ≤2023-02, ≥2023-02; precios de los viejos desde el
       caché con `r32`) en con chips.
     - Obleas: Opera 92 g JUNTO a la de 220 g (`COMPARADOR_FIJO` en s10); la de 92 g sola dejaba 2023 sin pares.
     - Canasta de 67 productos (80 códigos), esperados VIGENTES `simulacion_2026-10-26c/` (sim_v7 = Excel;
       caché `brecha_v3_840d22c6`).
     - Resultados: con chips +29% (antes +111% contra Par Nor); canasta de los últimos 12 meses +111%.
   - **Más tarde** (revisión de productos y canastas, AUDITORIA_SELECCION §9; BRECHA_CELIACA §14.16):
     - **Líneas** (s10, columna `linea` del CSV; `gen_nb06.py` junta sus códigos en `PRODUCTO`): misma marca y
       presentación en el subtipo y lado, al mismo precio (±10% de la mediana de la línea), entran una vez. Son 10
       líneas con 32 de 67 productos; Terrabusi Anillos y Boca de Dama difieren 36% y siguen separados.
     - **Penne contra la misma marca**: en la composición espejada va primero el con TACC de la marca de un sin TACC
       (Matarazzo común en lugar de los Mostacholes Lucchetti). `MARCA_FIJA` corrige tres marcas Lucchetti del Maestro.
     - Canasta de 67 productos en 45 líneas (80 códigos). Esperados VIGENTES `simulacion_2026-10-26d/` (sim_v8, caché
       del superconjunto filtrado; `s12` igual; caché `brecha_v3_d5183015`).
     - Resultados: fideos +161% → +132% (penne +111%, tirabuzón +197%); saborizadas +19%; canasta de los últimos 12
       meses +100% (antes +111%); Carrefour y Cencosud a 0,5 pp.
     - Pendientes que se vieron (§9): galletas de arroz (en saborizadas son todo el lado sin TACC), pesos de los
       subtipos como sensibilidad, canasta de oferta actual con pan, premezclas y alfajores.
   - **Siguiente** (de entonces; reemplazado por el panel de expertos del 2026-10-27, arriba):
     - (a) Corrida de Colab (relee los 58 meses) → `s16` contra `simulacion_2026-10-26d`.
     - (b) El usuario decide las galletas de arroz y las vainillas. Toddy y las vainillas ya están leídos en
       `sim_super_v10`.
     - (c) La hedónica por cadena y HHI (hecha el 2026-10-27).

   Antes (2026-10-26): la **segunda corrida de Colab** (notebook `46e426b`: canasta
   fija, BUG-47 y serie TPD) es **idéntica a la simulación** en todo: 35 hojas contra los esperados (`s16`), las 38 hojas
   celda por celda (`r13`), el mapa salvo los ids de Folium (`r15`), las 169 líneas de la salida impresa y el caché del
   Drive (57 meses, mismos datos; `r14`) → BUG-47 y la TPD verificados en Colab (`docs/AUDITORIA_2026-10-26_nb06.md`).
   La TPD (CELDA 8b, BRECHA_CELIACA §14.12): por subtipo, `ln p = α(celda sucursal-mes) + γ(producto) + β(mes)·sinTACC`,
   CR1 por sucursal, dos universos, subtipo-mes con < 10 sucursales con pares se mueve con los demás de su tipo.
   Ese día, **BUG-48** aplicado: tiendas online afuera por el nombre (`SUCURSALES_NO_FISICAS`; DIA "eCommerce" y la
   "Dark Store Mendoza" de Libertad, las únicas con datos) y formato `+0.0 pp` en `dif_tpd_menos_descriptiva_*_pp`;
   simulación `sim_v3` (el panel no cambia; todas, como mucho 0,30 pp en un mes); esperados
   `docs/brecha_celiaca/simulacion_2026-10-26/`. **La corrida de Colab con BUG-48 (tarde) dio igual a la simulación**
   (35 hojas contra los esperados, 38 contra `sim_v3`, mapa, 170 líneas de salida, caché; AUDITORIA_2026-10-26 §6).
   Esa noche se corrigieron los tres detalles de presentación de los gráficos (CELDA 9: `_pct`,
   `_barras_horizontales`, `twinx` debajo; `sim_v4`: el Excel no cambia), verificados en la cuarta corrida de Colab.
   **Revisión de datos y método frente al objetivo**: `docs/REVISION_METODOLOGICA_2026-10-26_nb06.md` (scripts `r16`-`r19`).
   **Siguiente**: (a) el usuario elige qué recomendaciones de la revisión implementar (las de prioridad 1 no releen:
   costo en pesos con la CBA, índices de cada lado, pesos de subtipos, cadenas por tipo, concentración por lado,
   disponibilidad, IC, TPD de todas para la evolución); (b) la regla de imputación de la descriptiva sigue como está (decisión del
   usuario; la TPD muestra que pesa en 2023); (c) agenda del paper: determinantes de la prima (interacciones de la
   hedónica con HHI, región, cadena), prima neta de envase, robustez desde 2024. Detalle: bloques "nb06 — segunda
   corrida", "nb06 — serie TPD", "nb06 — corrida de Colab" y "nb06 — canasta fija" de abajo.
2. **Pass-through del tipo de cambio (nb08 v2 + canasta de 775 productos) y nb10.** El usuario **ya corrió el nb08**
   (pasó `canasta_diaria_20220101_20261029.xlsx`, 14 hojas, 1.761 días, 775 productos; el nb10 lo reproduce exacto;
   la revisión formal de `docs/PASS_THROUGH.md` §2 no se hizo). **nb10 (2026-10-30)**: canasta reponderada contra el
   IPC + predicción del IPC del mes (bloque "nb10" de abajo); oct-2026 central 2,05%. Lo de abajo es de antes:
   el usuario ya subió `MyDrive/carga/output_canasta/canasta_pass_through_2026-10.xlsx`. Desde el 2026-10-29 el nb08
   desagrega **nivel general vs provincias y vs grandes rubros** (bloque "nb08 v3" de abajo). **Falta que corra el nb08 en
   Colab** (badge, Ejecutar todo, sin tocar la CELDA 1; ~2-3 h la primera vez, 58 meses). Cuando pase la salida
   impresa, `canasta_diaria_pass_through_20220101_20261020.xlsx` y `panel_diario_pass_through_<...>.parquet`: revisar con
   la lista de `docs/PASS_THROUGH.md` §2 (775 productos, AVISO de ago-2024 parte 1, `productos_con_dato` = 775,
   `cobertura_incompleta` en 16-28/07/2023, medianas vs apareado, eslabones > ±15%). Después: tipo de cambio diario
   (A3500, MEP/CCL) y regresiones (`docs/PASS_THROUGH.md` §6). Detalle: bloques "nb08 v3", "nb08 v2" y "Canasta para el
   pass-through" de abajo.
3. **nb09**: corrida v2 revisada (AUDITORIA_2026-10-22_nb09). `mes_baja_comercios` y el precio simbólico relativo
   (`a3acfce`) no se corrieron en Colab todavía: la próxima corrida tarda ~10 min si `output_trazabilidad/_cache_nb09/`
   está en el Drive (preguntar al usuario: la del 22/10 no lo encontró y releyó todo, 102 min). Revisar
   `mes_baja_comercios` (2026-07 ~8.836, 2026-09 ~6.890) y el umbral (~$100, ~417 productos). Decisiones abiertas del
   usuario: componente comercial del puntaje (relee ~65 min) y regional (no relee), AUDITORIA §4.1-4.2.
4. **nb02**: falta re-correr en Colab con BUG-43/BUG-44 (relee 12 meses en la 19c, ~35 min, y los 33 de la econometría,
   una vez); el nb02 todavía suma los dos archivos del 1-5/08/2024 (el nb08 y el nb09 ya no); portar la provincia por
   polígonos y el AMBA al nb05; "Cadena 24" del maestro. Bloque "ESTADO ACTUAL nb02" de abajo.
5. **nb07**: la v5.15 está lista desde el 2026-10-02 y **sin correr** (relee el SEPA, ~2h10m en el Colab gratuito);
   después auditar y documentar; planilla del INDEC de sep-26. Bloque "ESTADO ACTUAL nb07" de abajo.
6. **A futuro**: cuando salga el semestral oficial 2026B, reemplazar el zip y borrar de los cachés ago-oct 2026 (ningún
   caché mira si cambió el zip; SEPA_TECNICO, "Defectos y cambios de la fuente"); la regla de centavos vence hacia
   2029; rotar el PAT de GitHub (tarea del usuario).

**Dónde están los datos** (no en el repo): Drive `MyDrive/carga/` (zips 2022A → 2026B, `IPC.xlsx`, `ar.json`,
`output_canasta/` con `canasta_representativa_2026-10.xlsx`, `canasta_pass_through_2026-10.xlsx` y `_cache/`,
`output_canasta_alternativa/`, `output_trazabilidad/`; el nb06 escribe en `output_brecha/`). PC del INECO: desde el
23/10, los zips del Drive 2022A → 2026B en `C:\Users\sriverti\Downloads\` (ver arriba); además, zips 2024A → 2026B en
`C:\Users\sriverti\Desktop\INECO\SEPA\SEPA_Bases_Originales\carga\` (sin 2022-2023; ese `2026B.zip` trae solo julio),
`ar.json` en `...\INECO\Otros\`; **el `2026B.zip` de `...\INECO\SEPA\salida_consolidada\` (script 03, 22/10) trae solo
julio y octubre de 2026: no subirlo al Drive tal cual** (el completo es el del Drive); el Excel completo de la selección de
pass-through en `C:\Users\sriverti\proyectos\canasta_pass_through_20220101_20261020.xlsx` (se rehace con
`canasta_pass_through.py`). Lo que pase el usuario: carpeta propia y `python -I -X utf8`.

**Reglas**: las de `CLAUDE.md` ("Reglas que muerden"): los `.ipynb` se regeneran con `gen_nbXX.py` (commit de los dos);
scripts de edición escritos con Write (la shell se come las barras); commits solo con Santiago Riverti, sin atribución a
Claude.

## 🟢 nb10: canasta reponderada contra el IPC + predicción del IPC del mes [2026-10-30]

- Pedido: el usuario tiene el Excel del nb08 el día que cierra el mes y el IPC sale ~15 días después. Quiere un
  notebook de Colab (con badge en el README) que pida subir el Excel del nb08, tome el IPC de `MyDrive/carga/IPC.xlsx`,
  repondere la canasta para que sea la que mejor ajusta al IPC y devuelva el mismo Excel con la nueva ponderación; que
  el mes que viene se pueda correr sin tocar nada.
- Decisiones del usuario (preguntadas antes de escribir): ajustar a la **variación mensual** del IPC Nivel general
  (no al nivel acumulado), pesos elegidos **fuera de muestra**; reponderar los **16 grupos del IPC**; `Provincias_*`
  quedan **como vienen + aviso en Notas** (el Excel no trae precios por provincia); **agregar la hoja de predicción**.
- Hecho: `notebooks/gen_nb10.py` → `10_canasta_reponderada_ipc.ipynb` (10 celdas). CELDA 4 recalcula el Excel con las
  cantidades originales (Serie_diaria, Resumen_mensual, Rubros_*, Indices_por_grupo) y frena si no da igual (con el
  real: 2e-13). CELDA 5: participaciones por grupo (≥ 0, suman 1, valor del día ancla igual) que minimizan el ECM de la
  variación mensual contra el IPC + λ Σ (s - s0)²; grilla VENTANAS × LAMBDAS (None = no reponderar), elegida por MAE de
  los últimos 12 meses del backtest desde jul-2024. CELDA 7: predicción del mes siguiente al último IPC (RW, canasta,
  RW + b × aceleración, MCO canasta + rezago desde abr-2024, puente por divisiones con ponderaciones nacionales del INDEC
  —26,9 / 3,5 / 9,9 / 9,4 / 6,4 / 8,0 / 11,0 / 2,8 / 7,3 / 2,3 / 9,0 / 3,5; reproducen el NG con 0,017 pp— y
  `SUPUESTOS`); central = promedio de aceleración, MCO y puente; intervalo 80% de sus errores fuera de muestra. Hojas
  nuevas: Prediccion_IPC, Reponderacion (primeras), Reponderacion_seleccion, Backtest_IPC, Comparacion_IPC,
  Prediccion_divisiones; Composicion con cantidad_original y factor_reponderacion; columnas de promedios vacías.
- Resultado real (Excel `canasta_diaria_20220101_20261029.xlsx`, IPC hasta sep-2026; corrido en la PC con
  `docs/auditoria/scripts_nb10_2026-10/correr_real.py`, ~2 min): λ = 30 desde abr-2024 (MAE 12m 0,431 vs 0,440 sin
  reponderar; λ = 0: 0,585); oct-2026 central **2,05%** (1,37-2,49), nivel 12.770,58. Backtest MAE: RW 0,420, canasta
  0,557, aceleración 0,412, MCO 0,458, puente 0,416, central 0,391. Desde 2024 la canasta va ~1 mes atrás del IPC
  (corr 0,64 con t+1 vs 0,40 con t) y acierta la dirección 50%: **nada le gana con claridad al RW; decirlo siempre**.
- Test `notebooks/test_canasta_reponderada.py` (Excel sintético; recupera participaciones verdaderas; fuerza bruta de
  todas las hojas recalculadas; backtest sin mirar el futuro; mes sin predicción; Excel tocado frena; IPC con 'sept-2024'
  y comas). Suite 16/16. El `nowcast_ipc.py` + `data/ipc_indec_divisiones.csv` del turno anterior se borraron sin
  commitear (los reemplaza el nb10 y el CSV a mano quedaba viejo).
- Commit `042b34e` (notebook, generador, test, `correr_real.py`, suite a 16, README, CLAUDE.md, CONTEXTO, METODOLOGIA
  §15, PASS_THROUGH §7, memoria) y el de la documentación para retomar (BUGS_Y_MEJORAS, cabeceras, memoria global).
  Salidas de muestra y exploración: `C:\Users\sriverti\proyectos\nb10_reponderacion_ipc_20261030\` (README adentro). Prueba "el mes siguiente" (IPC cortado en
  ago-2026): predijo sep-2026 1,71% (80%: 1,03-2,15); el INDEC dio 1,93%.
- **Reglas**: el control de la CELDA 4 replica las fórmulas de la CELDA 5 del nb08 (eslabones, día ancla, Resumen,
  Rubros, Indices_por_grupo): **si se cambia cómo calcula el nb08, cambiar igual `gen_nb10.py`** o el nb10 frena con
  los Excel nuevos. Las ponderaciones del INDEC (`DIVISIONES`, CELDA 3) son las nacionales base dic-2016: si el INDEC
  cambia la base, actualizarlas. La predicción es del mes siguiente al último del `IPC.xlsx`.
- **Siguiente**: el usuario corre el nb10 en Colab (sube el Excel del nb08). Cada mes: nb08 hasta el último día, fila
  nueva en `IPC.xlsx`, nb10. Cuando salga el IPC de oct-2026 (~mediados de nov), comparar con 2,05%. Mejoras posibles:
  `SUPUESTOS` de regulados cargados por el usuario; IPC CABA (sale antes) como predictor.

## 🟢 nb08 v3: nivel general vs provincias y vs grandes rubros [2026-10-29]

- Pedido: que el Excel del nb08 venga desagregado por nivel general vs provincias y nivel general vs grandes rubros.
- Hecho (`gen_nb08.py`, caché `diaria_v3_*`): el lector guarda la provincia ISO de cada sucursal y lleva un índice
  apareado por producto x provincia (imputación con el índice de la provincia; sin pares en la provincia, eslabón
  nacional = `peso_imputado_%`); nivel en pesos con la mediana provincial del último día. Rubros = `tipo` (6), con peso
  e incidencias. Hojas nuevas: Provincias_resumen/_mensual/_diario, Rubros_resumen/_mensual/_incidencia/_diario;
  `series_desagregadas_*.parquet`; segundo gráfico en la CELDA 6. Producto x provincia x día se acumula en matrices
  (SLR_P, NPAR_P; ~400 MB con 58 meses), no en un DataFrame largo.
- Test ampliado (3 provincias, una escrita con el nombre, sucursal sin provincia, producto que una provincia no tiene):
  todo igual a la fuerza bruta. Real jul-sep 2024 (775 productos, zips de SEPA_Bases_Originales): nivel general igual a
  la validación anterior (+8,97%), ~70 s y 0,4 GB por mes, 24 provincias, 0 observaciones sin provincia; imputación
  alta en provincias chicas (Formosa 25%, La Rioja 15%, Misiones 11%). Rubros suman el nivel general (dif. 0,000%).
- Commit `35c247a` (código, test y docs) y el de la documentación para retomar (CONTEXTO, CLAUDE.md, BUGS,
  SEPA_TECNICO, PASS_THROUGH, canastas_alternativas/README). Prueba real repetible en otra PC con
  `docs/auditoria/scripts_nb08_2026-10/correr_real_desagregado.py` (zips 2024A → 2026B de
  `C:\Users\sriverti\Desktop\INECO\SEPA\SEPA_Bases_Originales\carga\` y el Excel de la selección
  `C:\Users\sriverti\proyectos\canasta_pass_through_20220101_20261020.xlsx`, columna `cantidad_08`). Excel de muestra
  (fuera del repo): `C:\Users\sriverti\proyectos\MUESTRA_canasta_diaria_pass_through_20240701_20240930.xlsx`.
- Decisiones: grandes rubros = `tipo` de la canasta (si el usuario prefiere los rubros del SEPA —Almacén, Bebidas,
  Frescos...— es cambiar `DIM_RUBRO` en la CELDA 5 y que la CELDA 3 traiga la columna `rubro`); provincias por el
  código ISO del archivo (no por polígonos, como el nb02/nb06): Buenos Aires = provincia entera, sin separar el AMBA.
- **Siguiente**: el usuario corre el nb08 en Colab; revisar con `docs/PASS_THROUGH.md` §2 (también provincias y
  rubros). Si sirve: regiones (sumar relativos de las provincias) o AMBA por coordenadas.

## 🟢 nb06 — revisión de datos y método frente al objetivo [2026-10-26 cierre]

- Pedido: "Revisá los datos y la metodología en vistas al objetivo del notebook" (cuánto más paga un celíaco,
  evolución, geografía, concentración, cadenas). Documento: `docs/REVISION_METODOLOGICA_2026-10-26_nb06.md`.
- Hallazgos (sobre `sim_v4` = Colab): la prima mide envasados de primera marca en súper (+120% a +125%; +154% con cantidades de la CBA, +$19.000 por adulto equivalente por mes sin pan ni harina); el panel no tiene a DIA; los pesos de los subtipos mueven la evolución (2024: −10 pp); la brecha se amplió 7% relativo 2022-2026 (sin TACC ×14,7 contra ×13,7); Patagonia tiene la menor disponibilidad; la concentración no muestra efecto ni dentro de cada empresa, pero sí mueve uno u otro lado del cociente; las diferencias entre cadenas se amplían por tipo. En DIA (catálogo del 22/10) los fideos con TACC baratos
  (Cuque $159/100 g, Res $210, Favorita $240) contra Lucchetti $370 y Matarazzo sin TACC $827: prima +124% contra
  primera marca y +420% contra Cuque. Canasta núcleo (fideos + dulces): Carrefour +142%, Cencosud +156%, ChangoMas
  +176%, DIA 74% imputado. Disponibilidad ponderada: Patagonia 78%, Pampeana 82%, AMBA 94%, NOA 98%.
- Scripts: `r16_nivel_tiempo_cba.py`, `r17_concentracion_cadenas_disponibilidad.py`, `r18_catalogo_comparador.py`
  (catálogo `seleccion/cat_20261022.parquet` de la carpeta de trabajo), `r19_niveles_por_lado_concentracion.py`.

## 🟢 nb06 — segunda corrida de Colab revisada [2026-10-26]

- Insumos del usuario (en `C:\Users\sriverti\Downloads\`, copiados a
  `C:\Users\sriverti\proyectos\nb06_brecha_celiaca_20261023\colab_20261026\` y revisados con `python -I`): salida
  impresa, `brecha_celiaca_2026-10.xlsx`, `mapa_sucursales_brecha_102026.html` y `_cache-20261026T124728Z-1-001.zip`
  (la carpeta `output_brecha/_cache/` del Drive: 57 parquet de `brecha_v3_38349f0a`, escritos el 23/10).
- Todo igual a la simulación local `sim_v2`: s16 35/35 (1,4e-13); r13 38/38 (Brecha_sucursal: mismas filas, otro orden
  en casi empates); r15 mapa igual sin los ids de Folium, JSON de 2.344 sucursales, JS OK con `node --check` (el bloque
  `_pd_json` es JSON, no JS); salida impresa 169 líneas iguales a `s11_sim_tpd4`; r14 caché con los mismos datos (bytes
  distintos). Gráficos no adjuntos: mismos datos que los locales.
- Hallazgos: (1) dos tiendas online en el universo (arriba); (2) reclasificaciones de provincia = BUG-44 (las 7 con
  datos bien; "Gualeguaychu" de la cadena 2002 con coordenadas de Río Cuarto, sin precios de la canasta); (3) 112
  sucursales de la Cooperativa Obrera en el mapa con may-2026 (sus sin TACC salen del SEPA: dulces/saladas/rebozador
  abr-2025, almohaditas ago-2025, fideos jun-2026) y 13 de Hipermercado Libertad (deja de publicar en jun-2026); (4)
  `dif_tpd_menos_descriptiva_*_pp` sin formato numérico en `Serie_TPD`.
- BUG-48, el mismo día a pedido del usuario: `SUCURSALES_NO_FISICAS` (CELDA 1) y filtro por nombre en la CELDA 7 (6
  sucursales del maestro; no toca ningún local), formato `_pp` (CELDA 11), sucursal sintética "eCommerce" en el test;
  `sim_v3` (caché copiado de `sim_v2`, que queda como la referencia de la corrida de Colab validada) y esperados
  `simulacion_2026-10-26/`; `simulacion_2026-10-23b/` queda como histórico.
- Tercera corrida de Colab (tarde, `09b2028`, zip de `output_brecha/` completo en `colab_20261026b/`): igual a
  `sim_v3` en todo (s16 35/35, r13 38/38, r15, r14, salida 170/170). Los 11 PNG se revisaron a ojo (los tamaños
  difieren unos píxeles por las fuentes de Colab: comparar PNG por píxel no sirve).
- Gráficos (noche, a pedido del usuario): CELDA 9 con `_pct` (un decimal si el tick no es entero),
  `_barras_horizontales` (sin grilla y, etiquetas con fondo blanco, sin bordes de arriba y de la derecha) y en
  `brecha_mensual` el eje de la brecha encima del de las sucursales (`set_zorder` + `patch` invisible) y sin grilla
  en el derecho. Ojo: `sns.set_theme(style="whitegrid")` prende la grilla en todos los ejes, también en el `twinx`.
  Simulación `sim_v4` (Excel = esperados) y PNG revisados a ojo.
- Trampas de esta revisión: la shell se come las barras invertidas de los heredocs (escribir los scripts con Write);
  comparar Excel con `header=None` compara los números como texto (usar `r13`).

## 🟢 nb06 — serie TPD (hedónica) de la brecha [2026-10-23 noche]

- Pedido: "Implementá en el nb06 la serie TPD/hedónica de la brecha (BRECHA_CELIACA §3.9) como serie de robustez frente
  a la imputación de subtipos, con simulación y test." Hecho en `gen_nb06.py` **CELDA 8b** (`_tpd_ajuste`, `_tpd_serie`
  con `_min_suc` = `MIN_SUC_SUBTIPO`): una regresión por subtipo con efecto de celda (sucursal × mes del subtipo),
  efecto de producto y prima sin TACC × mes; WLS 1/(productos del lado en la celda); ecuaciones normales exactas con la
  celda descontada (dispersas); nivel = γ sin − γ con pesados por observaciones de todo el período; tipo geométrico,
  canasta ENGHo; CR1 por sucursal y delta con puntajes apilados (covarianza entre subtipos y tipos); control de
  estimabilidad (`proy` = B·pinv(B)); subtipo-mes con < 10 sucursales con pares → se mueve con el promedio de los demás
  subtipos del tipo (adelante y atrás; rebozador, único de su tipo, plano); `peso_movido_pct` en la canasta.
- Hojas `Serie_TPD`, `Brecha_tipo_TPD`, `TPD_subtipos`, `TPD_anual`, `TPD_productos` (Excel de 38 hojas); gráficos
  `brecha_tpd` y `brecha_tpd_tipos` con los meses movidos en círculo vacío.
- Descartados con datos reales: α de sucursal-mes del TIPO entero (con chips al revés, canasta 2022 +17 pp), prima por
  sucursal (cambia poco), sin mínimo de sucursales (30 subtipo-mes de 1-9 sucursales con IC ~0: con 1 sola, β absorbe la
  celda). Trampa del test: dos códigos de un producto que nunca conviven en una celda dejan el nivel sin identificar
  (por eso `PRODUCTO` y el control `rango_completo`).
- Verificado: test 30 controles (exacto sin ruido, también con mínimo de sucursales; = denso con indicadoras y CR1 a
  mano; no inventa niveles); s11 con el caché (`sim_v2`, 4,1 min; CELDA 8b 17 s, 2,9 GB); r10 LSQR = TPD en 1.297
  subtipo-mes (1,3e-7 pp); s16: las 30 hojas descriptivas iguales; esperados regenerados con s17 (35 hojas).
  Scripts nuevos: r10, r11 (saladas: composición y mediana vs geométrico), r12 (TPD vs descriptiva por subtipo-mes).
- Resultados (canasta por año, panel TPD / descriptiva): 2022 111,8/110,3 · 2023 122,7/112,2 · 2024 105,4/110,0 ·
  2025 98,8/101,5 · 2026 117,6/122,6; oct-2026 TPD +119,0% (IC 118,2-119,8) vs +123,6%. Fuera de jun-2023 → feb-2024
  coinciden (|dif.| mediana 4,1 pp panel, 2,9 todas). Saladas 8-18 pp debajo (Smams 46% → 66% del lado sin en 2024;
  Crisppino Minis 33% → 58%; en 2026 crackers bimodal: mediana 165 vs geométrico 148). En todas las sucursales el pico
  de oct-dic 2023 es menor (137-148 vs 161-170: la descriptiva arrastra tirabuzón +396% y mostachol +152%). En el panel,
  sep-2023 spaghetti con pares en 108 de 782 (TPD +254% vs +107% en las 1.271 de todas) y oct-2023 en 1: el +174% de
  la TPD del panel en oct-2023 es imputación, no medición.

## 🟢 nb06 — primera corrida de Colab revisada + BUG-47 [2026-10-23 tarde]

- Insumos del usuario: salida impresa, `brecha_celiaca_2026-10.xlsx` y `mapa_sucursales_brecha_102026.html` (en
  `C:\Users\sriverti\Downloads\`; revisados en una carpeta del scratchpad con `python -I`). `s16` contra
  `simulacion_2026-10-23/`: **29 hojas iguales**. §14.9 todo como lo esperado (57.419 obs fuera de vigencia, 16 en
  `Control_EAN`, 12 reclasificadas, panel 4.975 sucursal × subtipo).
- Hallazgos (scripts r1-r9 en `docs/auditoria/scripts_nb06_2026-10/`): (1) grupos con distinta composición de subtipos
  (Coto +141,7%, La Anónima +131,8%, Carrefour Express +140,2% por no tener snacks/obleas/pepas; "confiable" exigía los 5
  tipos: 4 provincias, 2 empresas); (2) mapa por sucursal coloreado por cuántos tipos tiene (DIA, con 2: +77%); (3)
  concentración por `sucursales_localidad`, que DIA carga con el nombre de la provincia ("CAPITAL FEDERAL" 430, "BUENOS
  AIRES" 428): la correlación −0,26 era DIA; (4) imputación sin límite de la serie mensual (abierto); (5) la serie de
  todas las sucursales se mueve con DIA, que entra y sale de los lados sin TACC (fideos 2026-08: −16 pp); la
  Cooperativa Obrera pierde los sin TACC desde abr-2025 y Libertad deja de publicar en jun-2026.
- **BUG-47 aplicado** (`gen_nb06.py`): `_agg_tipo(df, keys, ref_keys, detalle)` con canasta fija de subtipos en grupos
  (nacional del período en los subtipos con < `MIN_SUC_SUBTIPO`; se sacan los grupos y tipos sin nada propio);
  `_canasta` con `peso_imputado_pct`, `n_sucursales`, `subtipos_con_brecha_nacional`, confiable = <= `MAX_PESO_IMPUTADO`
  (25) y >= `MIN_SUC_AGG`; canasta comparable por sucursal (`brecha_comparable`, `peso_propio_pct` en `brecha_suc_mes`;
  `Brecha_sucursal.brecha_canasta`, la vieja = `brecha_tipos_presentes`); Georef en la CELDA 7 (`GEOREF_PATH` = caché
  del nb09; `USAR_GEOREF` consulta la API para las que falten); concentración por departamento (HHI por sucursales,
  `MIN_SUC_DEPTO` = 5, Spearman por sucursal `CONC_RHO`); hoja `Imputaciones` (`_rachas`) y aviso de rachas > 3 meses;
  gráficos con meses imputados vacíos, gráfico por cadena, coroplético solo confiables; ponderaciones impresas con 4
  cifras. Trampa encontrada: un `ax.plot` de marcadores sin `color=` consume un color del ciclo (AMBA y Patagonia
  salían del mismo color).
- Verificado: test 26 controles (canasta comparable por sucursal, grupos con subtipos faltantes, rachas y HHI contra
  fuerza bruta; el test ya NO consulta Georef: caché sintética + `USAR_GEOREF=False`); simulación `sim_v2` con el caché
  (5 min, 2,4 GB): 14 hojas iguales a antes, series iguales (+ `peso_imputado_pct`), grupos = cálculo independiente
  (r8, 1e-13), canasta comparable por sucursal = independiente en 123.906 sucursal-mes (r9), s12 sin cambios, JS del
  popup probado con node. Esperados nuevos: `docs/brecha_celiaca/simulacion_2026-10-23b/` (s17, 30 hojas).
- Resultados (últimos 12 meses, nacional +122,7%): 6 regiones (Patagonia +107% … Noroeste +127%), 8 provincias (Chubut
  +111% … Córdoba +127%), 3 empresas (Carrefour +124%, Cencosud +125%, ChangoMas +140%), 7 cadenas (Carrefour Market
  +120% … HiperChangomas +142%): la cadena pesa más que la región.

## 🟢 nb06 — canasta fija 2022-2026 de la brecha celíaca [2026-10-23]

- Pedido: elegir productos con TACC y sin TACC con continuidad 2022-2026 (temporal, geográfica y por cadenas) con las
  salidas del nb09 al 22/10, armar las dos canastas, medir la brecha en el tiempo, la geografía y las cadenas, y dejar
  el nb06 corriendo en Colab sin que colapse la RAM. "Lo importante es que los productos se seleccionen de manera
  robusta y consistente. No cometas errores."
- Hecho: `docs/brecha_celiaca/canasta_fija_2022_2026.csv` (68 productos, 80 códigos; README con las columnas) →
  `gen_nb06.py` arma `TIPOS`, `GRAMOS`, `VIGENCIA`, `PRODUCTO` y `SUBTIPO` de la CELDA 1. Reglas, fuentes, empalmes,
  la canasta, el estimador, advertencias, qué revisar y la simulación: `docs/BRECHA_CELIACA.md` §14. Scripts
  `docs/auditoria/scripts_nb06_2026-10/` s1-s15 (README con el orden de una corrida). BUG-46 (8 defectos del nb06).
- Errores de la primera selección (con precios 2024-2026) que corrigieron los precios de 2022-2023: los sin TACC viejos
  de Matarazzo (`…321800`, `…321855`, `…321794`) son genuinos (2-3 veces el común en las mismas sucursales), no "mal
  etiquetados"; la caja Wakas es de 300 g (el Maestro dice 250); Porteñitas 130 → 139 g sin fecha (afuera); Grandiet
  `…100663` es dulce; el control de estabilidad no puede encadenar medianas de variaciones (deriva con precios
  escalonados); los saltos se miden como cambios de nivel persistentes contra su mismo lado y fuera de oct-2023 →
  mar-2024.
- Hallazgo: en 2023 las marcas masivas con TACC tenían precios controlados; Molinos salió en oct-2023 con códigos nuevos
  (2,5-3,4 veces el precio viejo en las mismas sucursales) y el resto en ene-2024 (+87-118%): la brecha de 2023 está
  inflada por eso (§14.8). Mismo corte para todos los de Molinos (viejo ≤ 2023-09, nuevo ≥ 2023-10).
- Estimador (cambiado al simular): brecha por sucursal × mes × subtipo → mediana del subtipo entre sucursales → tipo =
  promedio geométrico de sus subtipos (>= 10 sucursales; subtipo-mes con < 50% de sus sucursales habituales imputado
  con el mes anterior) → canasta ENGHo. La mediana del tipo entero mezclaba snacks y crackers (saladas +26,5% contra
  +84% con el nuevo) y tenía 2-3 veces más ruido mensual. "Más barato" vectorizado (CELDA 7: 11 min → 23 s).
- Simulación (s11 + s12, celdas reales con los 58 meses del Drive): coincidencia exacta con un cálculo independiente;
  lectura 37 min en la PC (38 s/mes), pico de RAM 2,5 GB; el caché de la canasta final se armó filtrando el de un
  superconjunto (s14, s15). Resultados en §14.10.
- Resultados esperados (un CSV por hoja del Excel de la simulación): `docs/brecha_celiaca/simulacion_2026-10-23/`;
  comparación automática: `s16_comparar_colab.py`. Trabajo intermedio (no en el repo):
  `C:\Users\sriverti\proyectos\nb06_brecha_celiaca_20261023\` (README adentro).
- **Siguiente** (cumplido el 2026-10-23 tarde: la corrida de Colab dio igual; ver el bloque de arriba). Abiertos:
  precios controlados de 2023 (leer aparte o serie desde 2024 como robustez), pocas sucursales con rebozador (601) y
  obleas fuera del panel balanceado; la hedónica de §3.9 y deflactar niveles siguen pendientes de la agenda (§13).
- Trampas de la sesión: `rm` de una ruta absoluta en la raíz de Git Bash lo frena el control de seguridad (escribir
  temporales en el scratchpad); comillas invertidas dentro de `python -c "..."` en bash ejecutan comandos (usar Write
  o comillas simples); `groupby(...).apply` ya no pasa `.name` al grupo en pandas 2.3 (iterar los grupos).

## 🟢 nb08 v2: pass-through por defecto y sucursales apareadas [2026-10-22 noche]

- Pedido: que el nb08 corra por defecto la canasta de pass-through (`CANASTA_COL = 'cantidad_01'`, `CANASTA_EXCEL =
  .../output_canasta/canasta_pass_through_2026-10.xlsx`, ya subido al Drive por el usuario) con las correcciones
  sugeridas, y commitear/pushear. Hecho en `gen_nb08.py`: nombre automático "Pass-through", `FECHA_FIN = '2026-10-20'`,
  un archivo por quincena (fin del doble conteo del 1-5/08/2024 en el nb08), lector por archivo, **índice con
  sucursales apareadas** (relativo = precio / precio anterior de la misma sucursal movido con el índice del producto si
  faltó ≤ 31 días; relativos fuera de [1/4, 4] afuera), `valor_canasta_apareado`, `cobertura_incompleta` (< 75% de las
  observaciones de la mediana del mes), `Indices_por_grupo`, `Precios_apareados`, panel producto × día (parquet +
  csv.gz), Excel con xlsxwriter. Caché nueva `diaria_v2_<clave>` con `estado_AAAA-MM.parquet` (si falta el estado del
  mes anterior, se relee ese mes).
- Test nuevo `notebooks/test_canasta_diaria.py` (SEPA sintético: medianas, n_obs, promedios y relativos contra fuerza
  bruta; índice apareado = tendencia verdadera aunque la mediana salte en un hueco; caché con mes y estado borrados).
  Mi primer diseño (relativo contra el último precio sin imputar) contaba dos veces la variación de los días que la
  sucursal faltó: la imputación lo corrige.
- Real (jul-sep 2024, 775 productos, `docs/auditoria/scripts_nb08_2026-10/validar_real.py`): medianas y promedios
  idénticos al lector viejo en 71.300 producto-días; n_obs distintos solo 1-5/08/2024 (doble conteo corregido); ~1 min
  y 0,5 GB por mes en la PC (viejo ~5 GB); estado 3,2-3,6 MB/mes (se guardan todos, ~200 MB los 58 meses); apareado
  +8,97% vs medianas +9,07%, desvío diario 0,09 vs 0,25 pp; cobertura incompleta 18-19/07 y 03/09/2024.
- **Siguiente**: el usuario corre el nb08 en Colab (primera vez lee 58 meses). Revisar la salida: AVISO de ago-2024
  parte 1, días con cobertura incompleta (16-28/07/2023 entre ellos), diferencia medianas vs apareado, y el panel.

## 🟢 Canasta para el pass-through diario [2026-10-22 noche]

- Pedido: estudiar el pass-through del tipo de cambio con frecuencia DIARIA del 01/01/2022 al 20/10/2026, canasta
  fija, consistente, desagregable por tipo de producto. Hecho con las salidas del nb09 al 22/10/2026:
  `docs/canastas_alternativas/canasta_pass_through.py` (reglas fijas) → **775 productos**
  (`canasta_pass_through_20220101_20261020.csv` en el repo; Excel con 8 hojas en
  `C:\Users\sriverti\proyectos\canasta_pass_through_20220101_20261020.xlsx`). Embudo y razones: README de
  `docs/canastas_alternativas/`, sección "Canasta fija para el pass-through diario".
- Claves: cobertura por PROMEDIO MENSUAL (≥ 150 suc/día cada mes), no por el peor día (el SEPA tiene 16-28/07/2023
  con la mitad de los comercios); estabilidad (ningún mes < 35% del mediano) saca a Molinos (fideos/arroz), Ledesma,
  Morixe, que colapsan dic-23/abr-24; pesos IPC por grupo (Carnes 28% con envasados: advertido) o iguales por grupo.
- **Script de Colab** (pedido del usuario): `docs/canastas_alternativas/marcar_canasta_pass_through_colab.py` pone la
  canasta en `cantidad_01` de la Selección de `canasta_representativa_AAAA-MM.xlsx` → `canasta_pass_through_AAAA-MM.xlsx`
  (el nb08 v2 la usa por defecto, con `CANASTA_EXCEL` a ese archivo y `CANASTA_COL = 'cantidad_01'`, y la llama
  "Pass-through").
  Probado con el Excel real de oct-26 simulando google.colab (casos: completo, _con_canastas, TIPOS, 'uno'/'igual',
  canasta_analisis sin Selección, cantidad_01 previa, segunda corrida, sin GitHub). Trampa: en openpyxl
  `ws.cell(..., value=None)` NO borra; usar `.value = None`. Baja la canasta del CSV en GitHub (main) o del Excel de
  la selección subido junto. Con el lector viejo del nb08, 775 productos tardaban 51 s y 2,4 GB por medio mes en la PC;
  el nb08 v2 lee ~1 min y 0,5 GB por mes.
- **Siguiente**: la variable de precio con sucursales apareadas quedó en el nb08 v2 (bloque de arriba, en vez de un
  lector aparte); falta correrlo en Colab y después el tipo de cambio diario (A3500 y MEP/CCL) y las regresiones
  (`docs/PASS_THROUGH.md` §6).

## 🟢 nb09 — corrida v2 en Colab revisada [2026-10-22]

- El usuario corrió la v2 completa (115 archivos, 114 releídos por la versión vieja, lectura 63 min, RAM ≤ 1,3 GB en el
  notebook). Revisión: `docs/AUDITORIA_2026-10-22_nb09.md` + scripts en `docs/auditoria/scripts_nb09_2026-10/`
  (r1-r6, `python -I -X utf8`, rutas como argumentos). Insumos en Descargas del usuario (no en el repo).
- **BUG-45 verificado**: 24 provincias, HHI en [1/comercios, 1], 0 con `suc_diarias_prom > sucursales_distintas`,
  COMPLETOb para ago-24 p1, `es_ean` sin DV inválido ni balanza, puntaje recalculable (dif. máx. 0,0059). Panel = SEPA
  crudo EXACTO en ene-24, ago-24, ago-25 y jul-26 (días y sucursales/día de cada producto, y lo que imprime la CELDA 4);
  mínimo diario de sucursales = nb08 en los 28 de la Continua 2022; may-jul 2026 = muestra local de la v1.
- Hallazgos abiertos (decisiones del usuario, ver AUDITORIA §4): (1) el componente comercial (`pct_com_diaria_prom`)
  limita 2.129 de los 2.496 con puntaje ≥ 50 y premia comercios chicos, estaciones de servicio, Mercado Libre (2013) y
  los repetidos 44/45/46-49/50 → top 100 = 56% bebidas; cambiarlo a "comercios con ≥ N sucursales" relee (~65 min);
  (2) `pct_provincias` satura (mediana 100): la cuota diaria no relee; (3) desde 01/08/2026 la fuente es el SEPA diario
  (nb03) sin los comercios 19, 1000, 2000, 2002, 2005, 2007, 2013, 3001: 12.990 productos con último día en jul-26
  (3.254 solo en esos); (4) precios simbólicos ($5 panadería DIA, $4-10 ChangoMas); (5) 12 códigos con basura de
  codificación (tablets Samsung, Cadena 2003, 2022; 2 no entran en una celda de Excel); (6) la regla "mediana >
  $10.000 = centavos" (nb09, nb02 CELDA 9, nb08) está en $4.529 / $3.420 en jul-26: vence hacia 2029.
- Filas repetidas: 2024-01_p2 = Cadena 2011 (891, mismos días y precios) + comercio 35; 2025-08_p1 = UNA sucursal de
  ChangoMas con cada producto dos veces y días distintos (24.890); 2022-05_p2 (111.651) sin mirar (no hay zip 2022 local).
- **Aplicado el mismo día (pedido del usuario, NO relee el SEPA)**: hoja `Dias` (denominadores diarios + archivo) y
  fecha del mínimo/máximo de sucursales en el Resumen; comercios sin precios en el último mes en el Resumen y en
  `Cadenas.publica_en_el_ultimo_mes`; columna `solo_en_comercios_que_dejaron_de_publicar`; códigos con basura unidos a
  su EAN (`limpiar_codigo`, CELDA 5; si el mismo día hay las dos formas, el de más sucursales; los archivos con basura,
  `TAGS_BASURA`, se leen enteros en la fase 2b porque esas filas están en el row group del código original); columna
  `precio_simbolico` (≤ `PRECIO_SIMBOLICO_MAX` = $10); `primer_mes`/`ultimo_mes` solo con meses con precios. Test
  sintético ampliado (código con basura, comercio que deja de publicar, precio simbólico, hoja Dias) y corrida real
  local jul-ago 2025 (`scripts_nb09_2026-10/r7_correr_real.py`): panel = Colab exacto.
- **Corrida con los arreglos (datos al 22/10/2026) revisada el mismo día** (AUDITORIA §6, `r8_comparar_corridas.py`):
  todo OK. Panel de meses cerrados = corrida del 15/10 en 4.761.834 filas (solo cambian las tablets unidas); 14 códigos
  unidos; Excel = parquet. **Releyó todo (102 min) porque `_cache_nb09/` no estaba en el Drive** (Georef también se
  consultó de cero); el commit no toca el caché. Hoja Dias: 870 sucursales el 20/07/2023 (16-28/07/2023 el SEPA trae la
  mitad de los comercios). 33 comercios sin precios en oct-26 (desde 2022; Libertad hasta el 02/09/2026) → la marca vale
  en **65.123 productos** (la estimación de ~3.250 contaba solo el corte de ago-26; 2026-07: 8.836). Precio simbólico
  ≤ $10: 50; entre $10 y $100 hay ~25 de relleno más (panadería de DIA).
- **Aplicado después (pedido del usuario, no relee)**: columna `mes_baja_comercios` ('AAAA-MM' de la última de sus
  cadenas en dejar de publicar, solo en los marcados; '2026-07' = corte de la fuente) y precio simbólico relativo
  (`PRECIO_SIMBOLICO_PCT = 1.25` % de la mediana del último mes; reemplaza a `PRECIO_SIMBOLICO_MAX` fijo, que ahora se
  calcula). Test sintético OK; real jun-sep 2024: panel = Colab, marca y mes = recálculo desde `Cadenas`. Ojo: un hueco
  temporal en el último mes también cuenta como baja (ChangoMas, 2002 y Mariano Max sin precios en sep-2024).
- **Siguiente**: la próxima corrida en Colab (~10 min si el caché está; preguntar al usuario si borró `_cache_nb09`):
  revisar `mes_baja_comercios` (2026-07 ~8.836, 2026-09 ~6.890) y el umbral (~$100, ~417 productos). Quedan para
  decidir: componente comercial (relee) y regional (no relee) del puntaje, AUDITORIA §4.1-4.2.

## 🟢 nb09 — versión 2: errores de la primera corrida corregidos [2026-10-21 tarde]

- La corrida completa del usuario en Colab funcionó (115 archivos, RAM estable). Revisión: lo temporal y de sucursales
  validado contra el nb08 (exacto en 97 productos); 6 errores (BUG-45 en BUGS_Y_MEJORAS): HHI int32 desbordado, 27
  "provincias", sucursal × producto repetidos (Cadena 2011 ene-feb 2024), parte de mes repetida (ago-2024), `es_ean`
  (guiones y balanza), nombres/formato. Corregidos + puntaje con `pct_com_diaria_prom` (pedido del usuario).
- Versión 2 del lector (`LECTOR_VERSION = 2`): la CELDA 4 revisa el caché viejo (`_motivo_releer`) y relee lo que
  hace falta; en el SEPA real es casi todo (sucursal de DIA con 'Buenos Aires' en todos los archivos 2024-2026):
  ~1,5-2 h una vez. `RELEER_CACHE_VIEJO = False` = ~10 min (queda mal solo `pct_prov_diaria_prom` y las repetidas).
- Probado: test sintético con todos esos defectos contra fuerza bruta (OK); real local ene-feb 2024 (repetidas
  1/892/874/1 = escaneo), ago-2024 (elige COMPLETOb; con el nb08 descontando su doble conteo, igual), actualización del
  caché v1 de may-jul 2026. Puntaje reproducible a ±0,006 desde las columnas.
- **Siguiente**: el usuario corre la versión 2 en Colab. Revisar: la lista de "se releen" de la CELDA 4, que
  `provincias_total` sea 24, `hhi_cadenas` en [1/comercios, 1], 0 productos con `suc_diarias_prom > sucursales_distintas`,
  y el ranking nuevo (scripts de la revisión: scratchpad de la sesión, `rev09/r2_consistencia.py`, `r13_valida_v2.py`).
  Pendiente aparte (tarjeta): el nb02 y el nb08 suman los dos archivos de la primera quincena de ago-2024.

## 🟢 nb09 — versión robusta para el Colab gratuito [2026-10-21]

- La primera corrida en Colab se cayó por RAM. Reescrito sin cambiar números: lector = script aparte
  (`nb09_lector.py`, `subprocess` por archivo, NO fork), lectura por bloques (`BLOQUE_MB` 32), fase 2b por grupos de
  productos (`N_GRUPOS` 16, row groups de `ean_suc`), Excel con `constant_memory`. Medido: lector 1,7 GB, notebook
  < 1 GB con archivos de 16 M filas; resúmenes y ranking idénticos a la versión anterior (comparados).
- Si vuelve a faltar RAM en la lectura: bajar `BLOQUE_MB` (16, 8) y reejecutar desde la CELDA 1; el caché se conserva.
  Si falta en la fase 2b: subir `N_GRUPOS` (no relee el SEPA). Un caché `v1` viejo (antes de los grupos) se
  reorganiza solo en la primera pasada de la fase 2b.
- **Siguiente**: el usuario lo vuelve a correr en Colab. Revisar en la salida: la RAM libre que imprime cada archivo
  (no debería bajar con los meses), el factor de precio de 2022-2023, y luego el Excel.

## 🟢 nb09 — trazabilidad de todos los productos [2026-10-20 noche]

- Pedido: ranking de representatividad (temporal, sucursal, comercial, regional y otros) de TODOS los productos del
  SEPA desde 2022, en Excel. El usuario aceptó todas las recomendaciones: cuota diaria de sucursales (y total
  histórico), comercio y bandera, departamentos por Georef, regiones INDEC + AMBA por coordenadas, todos los comercios
  (columna `en_universo_nb02`), códigos internos marcados (`es_ean`), Colab, día útil ≥ 100 suc y ≥ 5%, puntaje =
  media geométrica de pct_dias, pct_suc_diaria_prom, pct_comercios, pct_provincias; solo zips semestrales.
- Hecho: `notebooks/gen_nb09.py` → `09_trazabilidad_productos.ipynb` (8 celdas) + `test_trazabilidad_productos.py`
  (SEPA sintético, todas las métricas contra fuerza bruta, segunda corrida desde caché igual: OK).
  Fase 1 (CELDA 4) resume cada archivo en `output_trazabilidad/_cache_nb09/v1/<AAAA-MM>_p<N>__{ean_dia,ean_suc,suc,dia}.parquet`
  ('dia' se escribe último = completo; el último mes se relee siempre). Fase 2 (CELDA 5) agrega en orden de fechas
  (acumuladores por producto + `S` dispersa producto × sucursal); CELDA 6 métricas; CELDA 7 Excel (xlsxwriter) +
  parquet + csv.gz + panel mensual. Maestros: `maestro_sucursales_completo.xlsx` (coords, localidad), Georef (caché
  `_cache_nb09/georef_sucursales.parquet`), `Maestro de Productos Interno.xlsx` (176 mil: descripción, marca, rubro,
  categoría, proveedor, blacklist, `producto_ean`).
- RAM: primera versión 9,7 GB de pico en la lectura (archivos de 2026 de ~16 M filas) → IDs como diccionario + precios
  float32 + soltar columnas + promedio en el lugar = 4,1 GB (5,2 GB al ordenar producto × sucursal), resúmenes idénticos (comparados). Celdas 5-6 ~4,5-5,9 GB
  RSS con 3 meses (S de 18 M pares); con 58 meses se estima S de ~30-40 M pares.
- Prueba real local may-jul 2026 (zips del INECO): 104.201 productos, 28.559 con precio todos los días, 7.556 con
  todos los días útiles, puntaje mediano 13,5; tiempo ~40 s/archivo fase 1, ~15 s/archivo fase 2, Excel ~2 min.
- **Siguiente**: el usuario lo corre en Colab (2022-01 → hoy, ~2-3 h la primera vez, ~3 GB de caché). Revisar:
  meses sin faltantes, factor de precio por archivo (`dia.factor_precio`: la regla mediana > 10.000 = centavos se
  aplica a TODOS los productos del archivo; verificar que 2022-2023 den el factor correcto), RAM de las celdas 5-6
  con todo el período, y la hoja `Continuos_periodo` para la canasta de pass-through (reemplaza la búsqueda de
  reemplazos pendiente del nb08).

## 🟢 nb08 — valor diario de una canasta [2026-10-20]

- Pedido: canasta `cantidad_01` (Vulnerable) del `canasta_representativa_*.xlsx`, valor **diario** desde 2022 en un
  Excel. El usuario subió `2022A.zip`, `2022B.zip`, `2023A.zip`, `2023B.zip` a `MyDrive/carga/`.
- Hecho: `notebooks/gen_nb08.py` → `08_canasta_diaria.ipynb` (8 celdas). Mediana nacional por producto y día (sin
  filtro de sucursales, como la CELDA 9 del nb02); `valor_directo` y `valor_canasta` = encadenado día a día con
  productos apareados, anclado en pesos en el último día con todos los productos; corrección de unidades por mes
  (eslabón > 30 o < 1/30); caché `output_canasta/_cache/diaria_<md5 EANs>/AAAA-MM.parquet`; lector con prefiltro de
  líneas por EAN (~45 s/mes en PC, 5x el lector del nb02). Excel `canasta_diaria_<short>_<desde>_<hasta>.xlsx`:
  Serie_diaria, Resumen_mensual, Composicion, Precios_diarios, Notas (encabezados verde 375623).
- Validado local (zips nov-25 → jul-26, Media en cantidad_01 como prueba): mensual vs nb02 −0,42%/+0,11%; huecos del
  producto más pesado → encadenado ≤ 0,23% (directo −4,7%); mes en centavos detectado y corregido.
- **2026-10-20: corrida en Colab con la Media (`CANASTA_COL = 'cantidad_03'`) revisada** (Excel
  `canasta_diaria_media_20220101_20261015.xlsx` + caché `diaria_45cf0e5b/`): 58 meses (2022-01 → 2026-10 al 15/10),
  lectura 2.467 s (~42 s/mes), sin avisos de unidades ni saltos > ±15%; 2 días sin dato (31/10/2023, 10/05/2026).
  Ancla 15/10/2026 = $689.886; 01/01/2022 = $38.748 (valor de los 69 productos; los que faltan, por el encadenado).
  - Cobertura: ene-22 37/69 productos (54-61% del valor), 2023 ~74%, 69/69 desde el 27/03/2024. Los 32 que entran
    tarde son sobre todo perfumería, limpieza, congelados y sin TACC: en 2022-23 la serie es almacén/bebidas/lácteos.
  - Encadenado diario vs encadenado MENSUAL con productos apareados (desde el caché): ≤ +0,88% en todo el período
    (casi todo en ene-abr 2024, cuando entran los últimos productos).
  - vs nb02 (Serie_precios, Media): desde abr-24 entre −0,4% y +0,4% (feb-25 −1,55%, sep-25 −0,91%: promedio de
    medianas diarias vs mediana del mes); ene-mar 2024 +2 a +6% (el nb02 suma solo los 66 con dato).
  - vs IPC nacional (datos.gob.ar `148.3_INIVELNAL_DICI_M_26`, bienes `147.3_IBIENESNAL_DICI_T_19`, alimentos
    `146.3_IALIMENNAL_DICI_M_45`; promedios mensuales): 2022 +78,8% (IPC +87,5, alimentos +85,8); 2023 +166,5%
    (+211,4 / +251,3); 2024 +140,8% (+117,8 / +94,7); 2025 +26,5% (+31,5 / +32,2); ene-22 → ago-26 +1.597% (+1.929 /
    +1.952); abr-24 → ago-26 +80% (bienes +86, alimentos +99). Atraso en 2023 y salto en dic-23/ene-24 (+33,9% y
    +41,4% mensual vs IPC +25,5 y +20,6): lectura no verificada = precios acordados (Precios Justos) en productos de
    marca de supermercado liberados con la devaluación; además la canasta no tiene frescos.
  - Scripts de la revisión: `revisar.py` (desvío, volatilidad, cobertura) y `comparar.py` (IPC, nb02, encadenado
    mensual) en el scratchpad de la sesión (no en el repo). No hizo falta tocar el notebook.
- **2026-10-20: canasta fija para pass-through (`cantidad_07`, "Continua 2022")**. Objetivo del usuario: estimar el
  pass-through del dólar con datos diarios, con la MISMA canasta del 01/01/2022 al último día. La Media no sirve (32
  productos entran entre mar-22 y mar-24, y 8 de los 37 iniciales tienen 1-30 sucursales/día en 2022). Criterio:
  dato todos los días del caché (1.732 días, 2022-01 → 2026-09) y ≥ 100 sucursales todos los días de 2022 → **28
  productos** (no 29: se dijo mal una vez), cantidades de la Media, 73 unidades; $14.611 (01/01/2022) → $288.888
  (30/09/2026). Archivo entregado: `C:\Users\sriverti\proyectos\canasta_continua_cantidad_07.xlsx` (hoja `Selección`
  con `cantidad_07` + sucursales mín./mediana, días con < 100 sucursales, peso). Se usa pegando la columna en la
  `Selección` del `canasta_representativa_*.xlsx` o con `CANASTA_EXCEL` apuntando a ese archivo; `CANASTA_COL =
  'cantidad_07'`. El nb08 la nombra "Continua 2022" (`canasta_diaria_continua_2022_...xlsx`). nb02/nb07 leen solo
  01..06: no les afecta. Seis productos con caídas de sucursales en 2023-24 (propias del producto, no del SEPA):
  Lucchetti (43 días < 100, mín. 16), Rollo Elegante (39), Heineken (29), Shampoo Capilatis (28), Los Haroldos (16),
  Bolsas Asurín (13); versión estricta = esos en 0 (22 productos). La canasta pierde lácteos, aceites, congelados y
  frescos. Pendientes propuestos: (a) búsqueda de reemplazos con cobertura continua desde 2022 (barrer los EANs de
  `Selección` en los 58 meses, ~40-50 min en Colab) manteniendo el peso por categoría; (b) serie con panel fijo de
  sucursales (las obs. diarias pasan de ~31 mil en 2022 a ~88 mil en 2026: la mediana puede moverse por entrada de
  cadenas), requiere guardar precio por sucursal.
- **Siguiente**: corrido y revisado con la Media (arriba). Falta la Vulnerable (`cantidad_01`, el default) si el
  usuario la pide: misma revisión (meses desde 2022-01, productos tardíos, avisos de saltos > ±15%). No hay
  zips 2022/2023 en la PC del INECO (solo 2024A → 2026B en `SEPA_Bases_Originales\carga`).

## 🟢 ESTADO ACTUAL nb02 / HANDOFF [2026-10-16 · cierre] — BUG-42 verificado; BUG-43, BUG-44 y Excel verde listos (falta Colab)

### Novedad 2026-10-16 (tarde) — lo último

- **BUG-43 resuelto (NO corrido en Colab)**: la región de la 19b/19c = AMBA por la columna `amba` de la CELDA 7 y el
  resto por la provincia del archivo de precios (antes la `REGION` del maestro, con ~100 DIA del interior en AMBA). La
  19b ahora necesita la CELDA 7 (`suc_geo_clean`). Cambia la clave del caché de la 19c → **la próxima corrida en Colab
  relee 12 meses una vez (~35 min)**. Simulado con datos reales (ene-jul 2026, zips locales; no hay ago/sep locales):
  cambian 96 de 3.106 sucursales (91 DIA AMBA → Pampeana); lo que no es región, idéntico al caché de Colab; AMBA a
  jul-26 114,45 → 114,59 (ene = 100). AUDITORIA_2026-10-16_nb02 §8.
- **Excel en verde (pedido del usuario)**: `VERDE_OSCURO = '375623'` (encabezados de todas las hojas y secciones de
  `analisis_detallado`) y `VERDE_CLARO = '92D050'` (fila de encabezado de `analisis_detallado`), CELDA 19. El Excel de
  oct-26 se recoloreó aparte y se le pasó al usuario (`C:\Users\sriverti\proyectos\canasta_analisis_2026-10.xlsx`).
  Quedan en verde oscuro los encabezados de 37 de las 39 hojas (CELDA 19 y 19b, vía `fmt_ws`); `analisis_detallado`
  tiene su formato propio y `Valores_Documento` encabezado en negrita sin relleno (nunca fue azul; si el usuario lo
  quiere parejo, es un cambio chico en la CELDA 20).
- **BUG-44 resuelto (NO corrido en Colab)**, con el OK del usuario: la provincia de la CELDA 7 sale de los polígonos
  de `ar.json` (`GEOJSON_PATH`, el GeoJSON del mapa, en el Drive) con tolerancia `RECLASIF_TOL_KM = 100`: solo se
  reclasifica lo que cae a más de 100 km de la provincia declarada. Antes, rectángulos: 121 reclasificadas, la mayoría
  mal (Neuquén capital → La Pampa 47, Paraná → Santa Fe 40, San Nicolás → Entre Ríos 10). Ahora 12, todas errores
  groseros (6 DIA de Jujuy declarados San Juan, 2 de Posadas declaradas Mendoza...). AMBA igual (1.974). Cuadro 1 de
  oct-26 (CELDA 8 real con las sucursales de la corrida): país de la Media +0,01%; Neuquén 24 → 58 sucursales (−0,83%),
  La Pampa 55 → 19 (−0,46%), Santa Fe 65 → 37 (+0,45%); en la Vegana la más cara pasa de Neuquén a Chubut. La clave del
  caché de la econometría incluye ahora la provincia y la cadena de cada sucursal. AUDITORIA §9 y §11.
- **Siguiente**: (1) el usuario re-corre el nb02 en Colab. **Relee 12 meses en la 19c (~35 min) y los 33 de la
  econometría, una vez** (las claves cambiaron). Revisar: la CELDA 7 imprime "Reclasificadas 12 sucursales por
  coordenadas (a más de 100 km...)" y el AMBA 1.974; el Cuadro 1 como en AUDITORIA §11 (Neuquén ~58 sucursales); la
  región de `Regiones`/`analisis_detallado` (AMBA ~1.800 sucursales, Pampeana más grande, §8); colores verdes y nada
  azul; `comparar_corridas.py` contra el Excel anterior (cambian Prov_*, Sucs_*, rankings, mapas, regiones y colores; la
  serie y la 19b por producto no). (2) Portar al nb05 la provincia por polígonos y el AMBA. (3) El resto de los abiertos.

(Al 2026-10-16.) Hay dos líneas de trabajo vivas: **nb02** (este bloque) y **nb07** (bloque siguiente, sin cambios desde
el 2026-10-02); desde el 2026-10-20 se sumaron el nb08, el nb09 y el pass-through (estado general: bloque del
2026-10-22 al principio de este archivo). Guía práctica del nb02: **`docs/NB02_ANALISIS_VARIACION.md`**; método: `docs/METODOLOGIA.md` §4; última
revisión de una corrida: **`docs/AUDITORIA_2026-10-16_nb02.md`**. Repo al día en `main` (sin cambios sin commitear).

### En qué estamos

- Pedidos del 2026-10-15: explicar la variación mensual de la Media (+1,75% en oct-26 al 15/10) por producto,
  geografía y cadena → **CELDA 19b**; y una pestaña "tipo informe" al principio del Excel → **CELDA 19c**
  (`analisis_detallado`). Las dos están descritas abajo.
- **2026-10-16: el usuario corrió el nb02 en Colab (oct-26 al 15/10) y la 19b y la 19c dieron lo validado**: oficial
  +1,748%, medianas 69/69, arrastre +1,479 pp, panel +1,971%; `analisis_detallado` primera de 39 hojas, sin AVISO; la
  19c tardó 2.069 s la primera vez y dejó `_cache/detalle_ea281ee7_v1.parquet` con 13 meses (2025-09 → 2026-09).
- La revisión encontró defectos PREVIOS en los números del documento técnico (CELDAS 16, 18, 20) → **BUG-42, resuelto
  el 2026-10-16 (commit d6e1f52) y VERIFICADO en Colab el mismo día** (segunda corrida: `Valores_Documento` idéntica a
  la simulación, solo cambiaron `Ranking_*` y `Sucs_*`; AUDITORIA_2026-10-16_nb02 §7): AMBA = columna `amba` de la CELDA 7 (CABA + Buenos
  Aires a ≤ 90 km del Obelisco; antes CABA + toda la provincia, con Toledo y la Cooperativa Obrera adentro); un solo
  "país" = Cuadro 1 en las CELDAS 16, 18, 19 (`Ranking_*`) y 20; cadenas y barrios por mediana en la CELDA 20;
  acumulados de canastas e IPC en el mismo período (el mes sin IPC, aparte); 3 caras / 3 baratas; dispersión P5-P95;
  coma decimal y signo. Test `notebooks/test_valores_documento.py`.
- Simulado con los datos reales de oct-26 (`docs/auditoria/scripts_nb02_2026-10/simular_valores_documento.py`): AMBA de
  la Media 1.405 sucursales (antes 1.655); acumulados ene-24 → sep-26 Media **+162,77%** vs IPC Alimentos **+166,35%**
  (la corrida decía +167,36% a oct contra el IPC a sep: parecía arriba); P5-P95 6,5% (el mín-máx daba 38,8%).
- Lectura de los datos: **Vea bajó precios en jul-26** (19 de 67 productos −10 a −28%, sostenido en agosto): explica la
  caída de Cuyo/NOA en jul-26 en `analisis_detallado` y el rebote de oct (Vea +4,05%, el mayor aporte por cadena).
- Abiertos nuevos (BUGS_Y_MEJORAS, "nb02 — abiertos"; AUDITORIA_2026-10-16_nb02 §5): ~540 sucursales fuera del
  maestro ("Cadena 24": 332), cadenas con 2-9 productos en la 19c, barrios por rectángulos superpuestos, el mismo AMBA
  mal definido en el nb05 (tarjeta de sesión propuesta). Resueltos el mismo día: región del maestro en la 19b/19c
  (BUG-43) y provincia por rectángulos de la CELDA 7 (BUG-44).
- 2026-10-16: se commiteó el cambio del USUARIO en `notebooks/03_consolidacion_ultimo_mes.py` (pidió "commitear todo"):
  `ZIP_DIARIO` acepta el zip o la carpeta de días; `CARGA_DIR` elige solo el `YYYYA/B.zip` del semestre.

### CELDA 19b — desagregación del último mes (13 hojas al final del Excel)

- Config CELDA 1: `DESAGREGAR_CANASTAS = ['cantidad_03']`. Hojas: `Resumen_variacion`, `Productos`, `Grupos`,
  `Rubros`, `Cadenas`, `Provincias`, `Regiones`, `Tipo_sucursal`, `Aporte_prod_x_cadena`, `Var_prod_x_cadena`,
  `Subas_y_bajas`, `Mes_parcial`, `Serie_diaria` (Media sin sufijo; otra canasta con `_<short>`).
- Producto: `aporte = qty × Δmediana / canasta_ant` (suma EXACTA a la oficial de la CELDA 9). Arrastre: mediana de la
  última semana del mes anterior; `arrastre_pp + nuevo_pp = aporte`. Cadena/provincia/región/tipo: panel apareado
  sucursal × producto con pesos oficiales (aditivo) + columna reescalada a la oficial + control `var_mediana_grupo_%`.
- Validada contra el prototipo con oct-26: oficial 1,748; panel 1,971; arrastre 1,479 (nuevo 0,269); medianas 69/69;
  2.927 sucursales; 91.650 pares; todas las hojas iguales (dif. rel. < 1e-15). RAM: pico **+357 MB**, ~3-4 min en PC.
- `Grupos` = los 4 grandes grupos del prototipo (no son los rubros SEPA; los rubros SEPA están en la 19c).

### CELDA 19c — hoja `analisis_detallado` (PRIMERA hoja del Excel)

- Config CELDA 1: `DETALLE_CANASTA = 'cantidad_03'`, `DETALLE_MESES = 12`, `DETALLE_MIN_SUCURSALES = 10`.
- Filas: Total (serie oficial), **rubros SEPA** (columna `rubro` de la hoja Selección → `RUBRO_EAN` en la CELDA 3:
  Perfumería 21,8%, Frescos 20,0, Almacén 18,4, Bebidas 16,4, Limpieza 15,0, Congelados 8,4 en la Media) con sus
  categorías, regiones, provincias, cadenas, tipos (grupos con ≥10 sucursales; el resto en las notas).
- Columnas: 12 meses completos (base = mes anterior al primero = 100 → la última columna − 100 = interanual), el mes
  en curso si es parcial, y semanas del mes anterior y del mes en curso (1S = 1-7, 2S = 8-14, 3S = 15-21, 4S = 22-fin;
  del mes en curso solo las completas). Dos bloques: índice y variación % (mes/mes; semana/semana).
- Método: el de la CELDA 9 en cada fila (mediana de las observaciones del país o del grupo, eslabón con productos
  apareados). Total = Σ Pond × rubros. La variación del último mes de cada grupo = `var_mediana_grupo_%` de la 19b.
- Usa las observaciones de la 19b (mes anterior + en curso; la 19b ahora lee también la canasta de la 19c y deja
  `_OBS` vivo; la 19c lo libera). Meses viejos: los lee del SEPA (mismo lector) y los guarda agregados en
  `_cache/detalle_<clave>_v1.parquet` (solo meses cerrados). **Primera corrida en Colab (medida el 2026-10-16): 12
  meses leídos en 2.069 s (~35 min, 158-182 s por mes), una sola vez.** Después, nada o el mes que se cerró.
  La clave cambia con los EANs de la canasta, la provincia/AMBA de la CELDA 7 y el tipo del maestro, los nombres de
  cadena (relee todo). Desde BUG-43 (2026-10-16) la región es el AMBA por coordenadas de la CELDA 7, no la `REGION`
  del maestro: esa versión relee los 12 meses una vez.
- Validada con oct-26 (solo estaba el 2026B.zip localmente → ventana de 2 meses): Total = serie oficial; 6 rubros =
  Serie_precios; 51 grupos: variación oct = control de la 19b; semanas de Total y AMBA = observaciones del prototipo.
  RAM pico **+307 MB**. Números (oct-26 al 15/10 vs sep): Total +1,75; Perfumería +2,69, Congelados +2,63, Limpieza
  +2,53, Frescos +1,39, Almacén +1,24, Bebidas +0,33; Cuyo +2,98, Noroeste +2,52, AMBA +1,64, Pampeana +1,25.

### LO PRÓXIMO (nb02)

1. ✅ (2026-10-16) Re-corrida con BUG-42 verificada: igual a la simulación. Para las corridas siguientes (mes nuevo o
   cierre de octubre), los mismos controles de `docs/AUDITORIA_2026-10-16_nb02.md` §7: AMBA sin Toledo/Cooperativa
   Obrera/La Anónima, Item 6 hasta el último mes con IPC y el mes sin IPC aparte, 3 caras y 3 baratas, P5-P95,
   porcentajes con coma. La CELDA 7 imprime el AMBA del maestro entero (1.974); el de cada canasta (~1.405) está en
   la columna `amba` de `Sucs_*`. Cuando se cierre octubre la 19c lee solo ese mes y la econometría lo agrega.
   **La próxima corrida es la primera con BUG-43 y BUG-44**: la 19c relee 12 meses (~35 min) y la econometría sus 33
   meses (claves nuevas); revisar provincia, región y colores (ver "Novedad 2026-10-16 (tarde)" arriba).
2. Para comparar dos corridas hoja por hoja: `docs/auditoria/scripts_nb02_2026-10/comparar_corridas.py <nuevo> <anterior>`;
   `simular_valores_documento.py` rehace la CELDA 20 desde el Excel (sirve de "anterior" si se cambia la celda);
   `simular_region_19b_19c.py` + `comparar_region_19b_19c.py` corren la 19b/19c reales sobre zips locales (viejo vs nuevo).
3. Elegir con el usuario el siguiente abierto: (a) ✅ región por coordenadas en la 19b/19c (BUG-43, hecho); (b) ✅ BUG-44,
   provincia por polígonos en la CELDA 7 (hecho; el nb05 sigue con rectángulos); (c) identificar "Cadena 24" y actualizar el
   maestro de sucursales (~540 fuera); (d) mínimo de productos para las cadenas de la 19c; (e) barrios con polígonos
   oficiales; (f) nb05 (mismo AMBA que tenía el nb02).
4. Si el tiempo de la 19c molesta: prefiltrar las líneas del CSV por EAN antes de `pd.read_csv` (~5x más rápido);
   validarlo contra el lector actual con los scripts de `docs/auditoria/scripts_nb02_2026-10/`.

### Reglas que muerden (nb02)

- Leer el SEPA con `.apply(normalizar_ean)` sobre el chunk, como las CELDAS 6/9: `.str.strip().str.lstrip('0')`
  sobre un chunk de 300k filas llevó el pico de +0,2 a **+2,1 GB** (medido). Nada de textos por observación
  (millones de strings): claves enteras (la 19c arma las semanas como AAAAMM*10+semana).
- `datos` (CELDA 6) no sirve para la 19b/19c: filtra a sucursales con coordenadas y descarta el día.
- Editar el generador con scripts en archivo o con la herramienta Edit: la shell se come las barras invertidas de los
  heredocs (pasó el 2026-10-15 y otra vez el 2026-10-16 con un script de reemplazo: escribirlo con Write).
- **Una sola referencia del país (BUG-42)**: todo "vs país" contra `prom_nac_dict`/`prom_nac_prom_dict` (Cuadro 1);
  CABA = su fila del Cuadro 1; cadenas y barrios por mediana en el análisis [mediana]; AMBA = columna `amba` de la
  CELDA 7, nunca `PROVINCIA_NORM in (CABA, Buenos Aires)` ni la `REGION` del maestro; acumulados contra el IPC en el
  mismo período. El nivel de la canasta es el del Cuadro 1 ($682.699 en oct-26) y la variación la de la serie de la
  CELDA 9 ($673.534 → $685.307): son estadísticos distintos, no mezclarlos en una misma cuenta.
- La provincia de la 19b/19c es el código ISO del archivo de precios (CABA 1.131 sucursales en oct-26); la del Cuadro 1,
  el maestro con reclasificación (CABA 834). No comparar cantidades de sucursales entre esas hojas.
- Tests: `test_desagregacion_variacion.py` (19b, incluye la región por coordenadas), `test_analisis_detallado.py` (19c,
  incluye clave del caché por región y colores verdes), `test_valores_documento.py` (CELDAS 7 AMBA, 16, 18, 20). Antes
  de dar por buena una regla nueva, correrla sobre datos reales con los scripts de `docs/auditoria/scripts_nb02_2026-10/`
  (simular_valores_documento.py rehace la CELDA 20 desde el Excel de una corrida; simular_region_19b_19c.py corre la
  19b/19c reales sobre zips locales). La simulación de la región encontró el BUG-44 que el test sintético no veía.
- **Región de la 19b/19c (BUG-43)**: AMBA = `amba` de la CELDA 7; el resto por la provincia ISO del archivo (la de la
  dimensión provincia de esas hojas). NO usar la `REGION` del maestro.
- **Provincia de la CELDA 7 (BUG-44)**: polígonos de `ar.json` + `RECLASIF_TOL_KM = 100`; nunca rectángulos. Probar
  cualquier cambio con `reclasificacion_celda7.py` (maestro) y `cuadro1_reclasificacion.py` (Cuadro 1 de una corrida).
  Cambiar provincia o cadena de alguna sucursal cambia las claves de los cachés de la 19c y de la econometría.
- **Colores del Excel**: verde (`VERDE_OSCURO` 375623, `VERDE_CLARO` 92D050, CELDA 19). Pedido del usuario: no volver a azul.

## 🟢 ESTADO ACTUAL nb07 / HANDOFF [2026-10-02 · cierre] — v5.15 LISTA PARA CORRER (RELEE el SEPA)

### En que estamos

- El usuario **ya no tiene Colab Pro**. Desde la **v5.14** el nb07 corre en el Colab **gratuito** (pico de RAM ÷3,
  mismo resultado; BUGS_Y_MEJORAS 2026-10). La lectura completa del SEPA tarda **~2h10m** en Colab gratis (en Pro ~1h10m).
- **Corrida v5.14 al 2026-10-01: hecha, auditada y publicable** (`docs/AUDITORIA_2026-10-02_v514.md`). Cache
  `22211cb0`, 267 EANs, universo 10.674, auditor 18 OK / 2 conocidos. Es la ultima corrida con resultados vigentes:

  | Canasta | ago-26 (ene-24=100) | sep-26 | var sep | costo sep-26 |
  |---|---:|---:|---:|---:|
  | Popular | 243 | 250 | +2,9% | $892.498 |
  | Media | 248 | 253 | +2,4% | $1.434.724 |
  | Ejecutiva | 244 | 250 | +2,5% | $2.323.289 |
  | Representativa | 239 | 245 | +2,4% | $1.299.067 |
  | Femenina | 259 | 265 | +2,5% | $143.010 |
  | Tecnologica (jun-25=100) | 110 | 110 | +0,0% | $6.129.206 |

  IPC ago-26 (ene-24=100): alimentos 261, general 288. Publicar: Popular/Media/Ejecutiva/Representativa semanal y
  mensual; **Femenina mensual** (14 items de perfumeria, una promo la mueve 1-2 pts); **Tecnologica como NIVEL en $**.
- **v5.15 (commit dcbe3c3) lista, NO corrida todavia.** Cambios: (1) Comp_rubro/Detalle valuan el item sin precio en
  el mes a su ultimo aporte movido con el nivel de la canasta (columna `imputado`); (2) Lavarropas Samsung
  8806094365573 -> **BGH 7796885340661** (frontal, 229 suc) en `cargar_canastas_v5.py` (sigue en 267 EANs); (3) **57 EANs
  nuevos en `EANS_CANDIDATOS`** (Tecnologica: el actual + 3 elegibles por necesidad) -> cambia la clave del cache y
  **relee el SEPA**. El Electrolux Fuzzy Fit (mas sucursales) quedo como candidato: su descripcion no dice si es frontal.

### LO PROXIMO: correr la v5.15

El usuario tiene que:
1. Reemplazar en `MyDrive/carga/output_canasta/` el Excel por el que se le dejo en
   `C:\Users\sriverti\Downloads\canasta_representativa_2026-10_v515.xlsx` (ya pasado por el cargador nuevo: 267/267,
   BGH=1, Samsung=0), renombrado `canasta_representativa_2026-10.xlsx`, **uno solo** en la carpeta. Si esta en otra PC
   y no tiene ese archivo: pegar `docs/canastas_alternativas/cargar_canastas_v5.py` en Colab sobre el
   `canasta_representativa_2026-10.xlsx` actual del Drive y subir el `_con_canastas` renombrado.
2. Abrir el nb07 desde GitHub (badge del README) y "Ejecutar todo" (~2h10m; si se corta, retoma por mes).

REPORTE esperado: `nb07 v5.15`; `EANs empaquetados (union): 267`; universo ~10.731 (267 + ~171 candidatos fuera de
canasta + ~10.293 frescos); `Cache por mes (sem_<clave nueva>_v5/): 0 meses guardados, 33 por leer` (34 si ya hay
datos de noviembre); la Tecnologica sin salto en la semana del cambio; la composicion de la Tecnologica ~= su costo
(con la linea `sin precio en ..., valuado a su ultimo aporte` solo si falta algo). Las otras canastas tienen que dar
como en la tabla de arriba (+-1 punto: la semana nueva y nada mas).

Despues: pedir Excel + REPORTE + zips `sem_<clave>_v5` y `ean_<clave>_v5` y auditar:
`python notebooks/auditar_salida_nb07.py <Excel> --cache <carpeta> --indec data/sh_ipc_precios_promedio_2026-08.xls`.
Mirar la hoja `Candidatos_trazabilidad` filtrando canasta Tecnologica: elegir ahi reemplazos con historia para la
Notebook HP (22,6% del costo, 27 meses flacos) y los demas durables flacos; aplicarlos A MANO en
`cargar_canastas_v5.py` (`aplicar_reemplazos.py` no cubre la Tecnologica) -> ya NO relee.

### Pendientes (en orden)

1. Correr y auditar la v5.15 (arriba). Documentar en una `docs/AUDITORIA_<fecha>_v515.md`.
2. Tecnologica: reemplazos con historia desde `Candidatos_trazabilidad` (sin releer). Publicarla como nivel.
3. Cuando el INDEC publique sep-26 (mediados de octubre): bajar
   https://www.indec.gob.ar/ftp/cuadros/economia/sh_ipc_precios_promedio.xls a `data/sh_ipc_precios_promedio_2026-09.xls`
   y usarla en `--indec`; el nb07 lee el IPC solo (CELDA 10).
4. Frescos que siguen lejos del INDEC en evolucion (2024-01 -> 2026-08, pub/INDEC): Banana 0,67, Zapallo 0,65, Tomate
   0,71, Papa y Cebolla 0,83 (abajo); Pollo 1,29, Lechuga 1,44 (arriba). Explican la brecha Popular 243 vs IPC alim 261.
   Mirar por EAN en `Frescos_metodos` antes de tocar parametros.
5. No publicar a nivel item: Durazno, Acelga, Osobuco, Palta, Chaucha, Espinaca, Pepino (huecos o <300 sucursales).
6. Otros notebooks: nb06 fallback de mosaicos; nb05/nb02 confirmar en Colab; mapas a GitHub Pages; LaTeX.
7. Seguridad (del usuario): rotar el PAT de GitHub; Git Credential Manager.

### Reglas que muerden (nuevas en esta sesion)

- **Verificar el Excel de canasta contra `cargar_canastas_v5.py` antes de una corrida**: el usuario subio primero uno
  con la composicion VIEJA (270 EANs, sin la ronda 2) hecho con un cargador viejo. Chequeo rapido: 267 EANs con
  cantidad, 58/74/74/14/74/14 por canasta, sin diferencias de cantidad (ver el script de la sesion en el historial
  de CONTEXTO). El nb07 toma el `canasta_representativa_*.xlsx` de nombre mas alto: uno solo en la carpeta.
- **RAM (v5.14)**: panel compacto (sucursal entera `suc`, `semana`/`item`/`provincia` categoricos). Todo groupby sobre
  el panel con `observed=True`; resultados chicos a texto con `_sin_cat`; nada de `.copy()` del panel. Medir con
  `docs/auditoria/scripts_v514/bench_ram.py` (codigo real, vieja vs nueva) antes de tocar las CELDAS 7-8.
- **Cobertura minima != producto desaparecido**: un item puede seguir en el SEPA y salir del indice porque perdio la
  mitad de sus sucursales (Lavarropas: 460 -> 135). Mirar el cache por semana antes de concluir.
- **Agregar un EAN (candidato o canasta) relee todo el SEPA** (~2h10m en Colab gratis); cambiar cantidades no.

## 🟡 HANDOFF [2026-10-02] — v5.14 = v5.13 que entra en el Colab GRATUITO

**Corrida v5.14 al 2026-10-01 HECHA Y AUDITADA** (`docs/AUDITORIA_2026-10-02_v514.md`): corrio en Colab gratuito, 267 EANs,
cache `22211cb0`, universo 10.674 (frescos 10.293: cambio el maestro SEPA del Drive), auditor 18 OK / 2 conocidos.
Ago-26 (ene-24=100): Popular 243 | Media 248 | Ejecutiva 244 | Representativa 239 | Femenina 259 | Tecnologica 110
(jun-25=100) — igual a lo simulado. Sep-26: 250/253/250/245/265. IPC alim 261, gral 288. Publicable; Femenina mensual,
Tecnologica como nivel. Pendientes nuevos: reemplazar Lavarropas (sin dato desde 08-13) y Comp_rubro que omite items
sin precio en el mes (BUGS_Y_MEJORAS). OJO: el usuario cargo primero un Excel con la composicion VIEJA (270, sin ronda 2):
verificar siempre el Excel de canasta contra `cargar_canastas_v5.py` (267) antes de una corrida.

El usuario perdio Colab Pro: el nb07 solo corria con "RAM amplia". **v5.14**: mismo calculo y mismas salidas que la
v5.13, pico de RAM ÷3 (medido 9,3 -> 3,4 GB sobre 31 M de filas; ~25 -> ~8-9 GB extrapolado a las 85 M reales).
No cambia el cache ni su clave. Detalle en BUGS_Y_MEJORAS (2026-10) y en CLAUDE.md (regla de categoricos).
Todo lo de abajo (v5.13: correr, auditar, pendientes) sigue vigente; donde dice v5.13 en el REPORTE ahora dice v5.14.
Si igual se queda sin RAM en Colab gratis: pedir en que CELDA murio y el `Observaciones (sucursal x item x semana)`;
medir con `docs/auditoria/scripts_v514/bench_ram.py` (etapas A-D) antes de tocar codigo.

## 🟡 HANDOFF ANTERIOR [2026-09-24 · cierre] — v5.13 LISTA PARA CORRER (RELEE el SEPA)

### En que estamos

El usuario aprobo las 5 decisiones de la revision v5.12 (auditoria §7: "1 si, 2 si, 3 lo mas recomendable, 4 todos
los cambios y hago una nueva lectura, 5 si") y pidio "todo lo recomendado para que la metodologia y las canastas
queden del mejor nivel". Todo implementado, testeado y pusheado:

1. **Ronda 2 aplicada**: los 15 de `docs/canastas_alternativas/ronda2_propuesta_2026-09-24.csv` ->
   `cargar_canastas_v5.py` **267 EANs** (58/74/74/14/74/14), `EAN_FORZADO` 42 pares (el constructor los respeta 42/42).
   El universo leido no cambia. Quedan sin reemplazo (a proposito): arvejas Popular (Inalpa), Nesquik Repr, agua Levite
   Ejec, vino Luigi Bosca Ejec.
2. **Nivel de frescos fijo**: mediana estimador/indice en los **3 ultimos meses con cobertura normal** hasta el mes
   de referencia (`FRESCO_NIVEL_MES = None` -> 2026-08; `FRESCO_NIVEL_MESES = 3`; un mes con menos del 50% de la
   cobertura tipica no cuenta, `FRESCO_NIVEL_COB_MIN`). Una semana nueva ya no reescala la historia (antes Mortadela
   x1,49). Hallazgo al simular con el estimador replicado: **Durazno** tenia nivel de agosto, fuera de temporada
   (16.000 $/kg, 4x la mediana de sus EANs, 4 veces su peso) -> ahora feb-abr (~4.600 en ago-26); **Roast beef**
   pierde media muestra en ago-26 (1.480 -> 727 sucursales, estimador +35%) -> may-jul. Matambre x0,62 y Frutilla
   x0,69 bajan porque la v5.12 tomaba el nivel de la ultima semana de septiembre.
3. **Cobertura minima de empaquetados** (elegida sobre "rebasar a ene-25": conserva 2024 y saca solo lo flaco):
   item-semana con menos de min(`MIN_SUC_ITEM_SEMANA`=300, `FRAC_SUC_ITEM_TIPICA`=50% de su cobertura tipica de las
   ultimas 26 semanas) sucursales = faltante, y **fuera de la muestra apareada (no se arrastra)**. Ojo: con arrastre
   el eslabon de esas semanas daba 1,0 y la Tecnologica perdia 30 puntos de 2024 en la simulacion -> corregido antes
   de publicar (mismo tratamiento que `_ratio_bad`). ~5% de las celdas de empaquetados.
4. **RATIO_FRESCO estacional** por recall/contaminacion contra el precio INDEC mes a mes: Naranja 0,85, Tomate 1,45,
   Limon 1,01 (v5.12 los habia calibrado con UN mes y cortaba la temporada). **Esto es lo que obliga a releer.**
5. **Frescos por TPD** (`FRESCO_METODO = 'tpd'`): log p = semana + EAN, sin ponderar, ventana movil de 52 semanas,
   empalme de movimiento (sin revisiones). Contra el INDEC 0,99 (encadenado 0,94). Hoja nueva `Frescos_metodos` con
   los dos metodos tipo por tipo (`FRESCO_EXPORTAR_METODOS`).

nb07 **v5.13**; tests: 8 OK (nuevo `notebooks/test_frescos_v513.py`, 6 bloques; `test_encadenado_frescos.py` corre
con `encadenado` y con `tpd`). Simulacion reproducible de la v5.13 sobre el cache v5.12:
`docs/auditoria/scripts_v513/simular_v513.py`.

### Efecto estimado de la v5.13 (panel v5.12, SIN la relectura; ene-24 -> ago-26)

| Canasta | v5.12 | v5.13 estimado | i.a. ago-26 v5.12 -> v5.13 |
|---|---:|---:|---:|
| Popular | 230,4 | **242,8** | +29,5 -> +33,8% |
| Media | 241,7 | **247,6** | +27,3 -> +29,4% |
| Ejecutiva | 243,8 | **243,3** | +27,1 -> +28,2% |
| Representativa | 235,9 | **239,2** | +27,7 -> +30,0% |
| Femenina | 260,0 | **258,7** | +28,6 -> +28,6% |
| Tecnologica (base jun-25) | 111,0 | **111,9** | +11,4 -> +10,6% |

Simulacion fiel: bloque 2b REAL de gen_nb07 con el estimador de frescos replicado desde el cache `sem_f32678cd_v5`
(mediana provincial >=3 suc, winsor 2,5, ponderado por poblacion), anclas INDEC al nivel publicado, empaquetados con
la cobertura minima y la ronda 2. La Popular sube por los frescos (TPD); IPC alimentos 261,1 (+34,9% i.a.). La
relectura (ratios nuevos) y la semana nueva mueven +-1-2 puntos mas. Los costos en $ bajan donde pesan Durazno,
Matambre, Roast beef y Frutilla. La tabla sale de `docs/auditoria/scripts_v513/simular_v513.py` (AUD_EXCEL +
AUD_CACHE de la v5.12; ~4 min). Otra diferencia con el prototipo TPD de la revision: el TPD pide 2 EANs por semana
(el prototipo aceptaba 1, y el Durazno fuera de temporada saltaba x3 con un solo EAN).

### CUANDO EL USUARIO PASE LOS RESULTADOS DE LA v5.13

El usuario tiene que: (a) pegar el `cargar_canastas_v5.py` NUEVO en Colab, subir `canasta_representativa_2026-09.xlsx`
y reemplazar el del Drive (`MyDrive/carga/output_canasta/`, uno solo) por el `_con_canastas.xlsx` renombrado; el
cargador tiene que decir `EANs de la canasta: 267 | encontrados en la hoja: 267`; (b) correr el nb07 v5.13 (~1h20m).

1. REPORTE: `nb07 v5.13`; `EANs empaquetados (union): 267`; universo **10.792** (igual que v5.12); cache NUEVO
   `0 meses guardados, 32 por leer` (33 si los datos nuevos ya entran en octubre); lineas nuevas `Cobertura minima de empaquetados: N celdas ... (~5%)` y
   `Frescos: indice por EAN, metodo tpd (TPD sin ponderar, ventana 52 semanas) | nivel: 3 meses con cobertura normal
   hasta 2026-08 | ...` y abajo `nivel de otros meses (...): Durazno -> 2026-02..2026-04, Roast beef -> 2026-05..2026-07`
   (con la relectura pueden cambiar; si aparece un tipo raro, mirar su cobertura mensual).
   Si la Popular queda ~230, el TPD no esta activo (mirar `FRESCO_METODO`).
2. Pedir Excel + REPORTE + zips `sem_<clave>_v5` y `ean_<clave>_v5`. Auditar:
   `python notebooks/auditar_salida_nb07.py <Excel> --cache <carpeta> --indec data/sh_ipc_precios_promedio_2026-08.xls`.
   Mirar: hoja `Frescos_metodos` (tpd vs encadenado vs INDEC, tipo por tipo); Naranja/Tomate/Limon por cadena y por
   mes (la temporada tiene que estar: recall); bloque 7b (tiene que bajar); comparacion contra la tabla de arriba.
3. Documentar (auditoria nueva de la corrida v5.13, BUGS_Y_MEJORAS, CONTEXTO, esta memoria) y commitear.

### Pendientes despues de la v5.13

1. Revisar la corrida v5.13 (arriba). Si algun fresco del TPD queda lejos del INDEC, mirarlo por EAN (hoja
   `Frescos_metodos`) antes de tocar parametros.
2. Tecnologica: publicar como NIVEL (no como indice). Durazno, Espinaca, Acelga, Palta: no publicar a nivel de item.
3. El costo en $ de cada canasta (`costo_mediana`) se ancla en la ultima semana con cobertura >=95%: cada corrida
   re-expresa la historia en pesos (el indice y las variaciones no cambian). Decision de diseño, documentada.
4. nb06 fallback de mosaicos; nb05/nb02 confirmar en Colab; mapas a GitHub Pages; LaTeX (`Valores_Documento`).
5. Seguridad (del usuario): rotar el PAT de GitHub; Git Credential Manager.

### Reglas que muerden (nuevas)

- **Una celda que se saca por calidad NO se arrastra**: si el arrastre la rellena con el precio anterior, el eslabon
  da 1,0 en plena inflacion y el item publica todo junto al volver. Vale para la banda de plausibilidad y la cobertura.
- **El constructor depende del mes del Excel**: con el de 2026-09 elige 278 EANs y 132 distintos de la composicion
  vigente. La composicion es `cargar_canastas_v5.py`; los cambios van por `aplicar_reemplazos.py`.
- **Ratios de frescos**: nunca calibrar con UN mes (corta la estacionalidad); elegir por recall/contaminacion en
  todos los meses contra el precio INDEC.
- **El nivel de un fresco nunca de un solo mes ni de un mes flaco**: fuera de temporada (Durazno en agosto) o con
  media muestra perdida (Roast beef ago-26) el estimador sale de las sucursales caras. 3 meses con cobertura normal.
- **Simular antes de dar por buena una regla nueva**: la cobertura minima con arrastre y el nivel de agosto del
  Durazno solo aparecieron al correr el codigo REAL sobre el panel v5.12 (`exec` del bloque de gen_nb07).

## 🟡 HANDOFF ANTERIOR [2026-09-24 · noche, tarde] — v5.12 CORRIDA Y REVISADA; decisiones pendientes (ya tomadas: ver arriba)

### En que estamos

- Corrida **v5.12** (relectura completa, cache `f32678cd`, semana al 24-sep) revisada a fondo:
  `docs/AUDITORIA_2026-09-24_v512.md` (+ PDF, `docs/auditoria/scripts_v512/revision_v512.py`). Auditor 17 OK / 3 conocidos.
- Hallazgos: (1) **la brecha con el IPC de alimentos sale de los frescos** (empaquetados SEPA = INDEC, mediana 1,03; con
  la evolucion INDEC en 23 frescos, alimentos 256-264 vs IPC 261 desde ene-24); (2) incertidumbre del acumulado ±8-9,5
  puntos (jackknife) y 3-6 puntos por datos flacos de 2024; el interanual es robusto; (3) defecto: filtro de regimen de
  Naranja/Tomate (v5.12) y Limon (v5.11) calibrado con UN mes -> corta la estacionalidad en las APERTURAS (no en la serie
  nacional); (4) defecto: el nivel de los frescos no anclados se fija con la ULTIMA semana -> cada semana se revisa la
  historia (Mortadela x1,49; indice ago-26 +-0,2).
- Ronda 2: `proponer_reemplazos.py` propone 19; recomendados 15 (`docs/canastas_alternativas/ronda2_propuesta_2026-09-24.csv`, auditoria §5; el Skip -> Woolite
  Detergente 900 ml 7791130003643); dejar 4 (arvejas Popular, Nesquik Repr, agua Levite Ejec, vino Luigi Bosca).

### DECISIONES PENDIENTES DEL USUARIO (auditoria §7)

1. Ronda 2: aplicar los 15 (no relee): `docs/canastas_alternativas/ronda2_propuesta_2026-09-24.csv` ->
   `aplicar_reemplazos.py --excel <canasta 270> --reemplazos <ese csv>` (simular; despues --escribir).
2. Nivel de frescos fijo en el mes de referencia (no relee; cambia el indice unas decimas).
3. Regla de cobertura minima para empaquetados (no relee; mueve el acumulado 3-6 puntos en Ejec/Repr) o rebasar a ene-25.
4. Filtro estacional Naranja 0,73 / Tomate 1,26 / Limon 1,01 (RELEE: juntar con la proxima relectura).
5. Frescos por metodo multilateral (la mejora que mas cambia la comparacion con el IPC).

### Numeros vigentes (corrida v5.12, ene-24 -> ago-26)

Popular 230,4 · Media 241,7 · Ejecutiva 243,8 · Representativa 235,9 · Femenina 260,0 | i.a. ago-26: +29,5 / +27,3 /
+27,1 / +27,7 / +28,6% | IPC alimentos 261,1 (+34,9% i.a.), general 288,1. Sep-26 (3 semanas): +2,0 a +2,6% m/m.

## 🟡 HANDOFF ANTERIOR [2026-09-24 · noche] — v5.12 preparada

### En que estamos

- v5.11.1 con los 24 reemplazos: VERIFICADA (auditoria §11.1). Numeros vigentes (ene-24 -> ago-26): Popular 230,2 ·
  Media 241,5 · Ejecutiva 243,6 · Representativa 235,7 · Femenina 260,0.
- **v5.12 preparada y pusheada** (ronda 2, RELEE el SEPA ~1h20m): `EANS_CANDIDATOS` 90 -> 155 (candidatos para los
  18 items con historia flaca + los 3 Woolite para el Skip + los items actuales); `RATIO_FRESCO` Naranja 1,33 -> 0,37
  y Tomate 2,44 -> 0,95 (= INDEC / ancla; el filtro descartaba la naranja real y dejaba pasar productos de
  $6.900-9.500 de Carrefour). Herramienta nueva `docs/canastas_alternativas/proponer_reemplazos.py`.
- El usuario va a sumar en esta corrida una semana mas de datos (ya en el Drive): va en el mes en curso.

### CUANDO EL USUARIO PASE LOS RESULTADOS DE LA v5.12

El Excel de canasta NO cambia (270 EANs, el del Drive). El usuario solo corre el nb07.
1. REPORTE: `nb07 v5.12`; `EANs empaquetados (union): 270`; universo **10.792** (270 + 111 candidatos fuera de canasta
   + 10.411 frescos); cache NUEVO: `0 meses guardados, 32 por leer` (relee). Ultima semana: 2026-09-24 si entro la
   semana nueva.
2. Pedir el Excel + REPORTE + zips `sem_<clave nueva>_v5` y `ean_<clave nueva>_v5`. Auditar con `--cache --indec`.
   Mirar: Naranja y Tomate por cadena (Carrefour ya no a $9.500), chequeo 6c (Naranja/Tomate anclados igual),
   indice contra el de la v5.11.1 (cambia poco: solo Naranja y Tomate).
3. `python docs/canastas_alternativas/proponer_reemplazos.py --nb07 <Excel> --excel <canasta_representativa_2026-09.xlsx
   (270)> --cache <carpeta> --salida ronda2.csv`. REVISAR la propuesta (producto razonable; con lo leido antes de la
   v5.12 proponia un vino dulce para la Ejecutiva), mostrarsela al usuario, y aplicar con `aplicar_reemplazos.py`
   (simular, despues `--escribir`). El Skip: decidir con la historia de Woolite (decision del usuario: medirlo).
4. Commit + push; el usuario corre el cargador nuevo y el nb07 (NO relee). Auditar y documentar (§12).

## 🟡 HANDOFF ANTERIOR [2026-09-24 · tarde] — reemplazos aplicados y verificados

Proyecto EN PRODUCCION, 7 herramientas (nb01..nb07). Todo viaja en el repo menos los datos SEPA, el
cache y los Excel de salida (Drive del usuario, `MyDrive/carga/`). Entrada rapida: `CLAUDE.md`.

### En que estamos

- **Corrida v5.11 verificada** (`docs/AUDITORIA_2026-09-22_v59.md` §11): la relectura se hizo el 23-sep
  (cache `e9dffc0d`, 32 meses); la corrida del 24-sep lo reuso. Auditor 16 OK / 3 revisar (conocidos).
- **24 reemplazos de trazabilidad aplicados en el repo** (`docs/canastas_alternativas/reemplazos_2026-09-24.csv`;
  tabla y desvios en `docs/canastas_alternativas/README.md`): `cargar_canastas_v5.py` pasa a **270 EANs**
  (58/74/74/14/74/14 por canasta), 27 pares en `EAN_FORZADO` (el constructor los respeta). El universo
  leido NO cambia -> el nb07 no relee. Decisiones del usuario: desvios de jabon (Media Dove Exfoliante,
  Representativa Dove Antibacterial) y perro (Representativa Dogui adultos 3 kg); azucar e insecticida
  resueltos para toda la necesidad (Ledesma y Fuyi, la Media incluida); **Skip de la Ejecutiva se queda
  hasta medir Woolite** en la proxima relectura.
- nb07 **v5.11.1** (BUG-38), `aplicar_reemplazos.py` sin falsas alarmas (BUG-39), auditor con bloque
  **7b** (cobertura historica). 6 tests OK.

### ✅ Corrida con los reemplazos: VERIFICADA (2026-09-24 tarde, auditoria §11.1)

Mismo cache `e9dffc0d` (no releyo), 270 EANs, auditor 17 OK / 3 revisar (Tecnologica, frescos finos, 7b
Ejecutiva 11,3%). Indice ene-24 -> ago-26 identico al estimado: Popular 230,2 · Media 241,5 · Ejecutiva 243,6 ·
Representativa 235,7 · Femenina 260,0. La Popular cotiza en 1.746 sucursales (antes 1.239). Estos son los
NUMEROS VIGENTES (reemplazan la tabla de la v5.11 de abajo). El usuario avisa que la PROXIMA corrida suma una
semana mas de datos (ya en el Drive): va en el mes en curso, que el nb07 lee siempre del SEPA (no cambia el cache).

### (historico) CUANDO EL USUARIO PASE LOS RESULTADOS DE LA CORRIDA CON LOS REEMPLAZOS

El usuario tiene que: pegar el `cargar_canastas_v5.py` NUEVO en Colab, subir `canasta_representativa_2026-09.xlsx`,
reemplazar el del Drive por el `_con_canastas.xlsx` renombrado (uno solo en `output_canasta/`) y correr el nb07.

1. REPORTE: `nb07 v5.11.1`; `EANs empaquetados (union): 270`; cache `32 meses guardados, 0 por leer` (si dice
   `0 guardados, 32 por leer`, el universo cambio: parar y revisar); universo 10.743 (270 + 62 candidatos + frescos).
   El cargador tiene que decir `EANs de la canasta: 270 | encontrados en la hoja: 270`.
2. Auditar: `python notebooks/auditar_salida_nb07.py <Excel> --cache <carpeta con sem_e9dffc0d_v5 y ean_e9dffc0d_v5>
   --indec data/sh_ipc_precios_promedio_2026-08.xls`. El cache es el mismo de la v5.11 (si no esta en la PC, pedir
   los zips de nuevo). Esperado: replica OK; bloque 4 (trazabilidad) OK salvo la Ejecutiva (Skip 2,7%, <5%);
   7b Ejecutiva ~11% (lo que queda para la v5.12).
3. Comparar con el estimado (panel v5.11, ene-24 -> ago-26): Popular 230,2 · Media 241,5 · Ejecutiva 243,6 ·
   Representativa 235,7 · Femenina 260,0; costos +-0,4% salvo Femenina +2,6%.
4. Documentar (AUDITORIA §12 o doc nuevo, BUGS_Y_MEJORAS, CONTEXTO, esta memoria) y commitear.

### Siguiente: relectura v5.12 (ronda 2)

- Candidatos con historia (>=300 sucursales en 28 de 32 meses) para lo que queda flaco: Ejecutiva 11,3% del costo
  (Skip 2,7%, vino Luigi Bosca 2,3%, fideos sin TACC Matarazzo 1,5%, agua Villa del Sur 1,4%, aceite La Tosca 1,3%,
  Oreo Milka 1,3%), Media 1,8% (desodorante aerosol, 27 meses flacos), Representativa 1,9%, Popular 0,6%.
- Woolite (450 y 900 ml) y otros liquidos caros para el Skip. Duda: el Skip Activo cuesta 2,8x por litro que el Skip
  Bio Enzimas; si es concentrado, 4 L/mes sobreestiman (ver etiqueta).
- Naranja: `7791720050170` (Carrefour, $9.500/kg) y `727373047691` ($34.000) a `EXCLUIR_EAN_FRESCO`.
- Sucursales por mes en `Presencia_items` del nb07. Todo junto: una sola relectura (~1h20m).
- Herramienta para proponer reemplazos con la logica del constructor + historia: ver `docs/canastas_alternativas/`
  (si no existe `proponer_reemplazos.py`, rehacerla: constructor `elegir()` restringido a EANs leidos con
  trazabilidad >=85% y >=300 sucursales en 28/32 meses, contados desde `sem_<clave>_v5`).

### Numeros vigentes (corrida v5.11, ago-26 = ultimo mes con IPC)

| Canasta | Indice ene-24=100 (v5.10 -> v5.11) | i.a. | Solo alimentos | Costo sep-26 (parcial) |
|---|---:|---:|---:|---:|
| Popular | 231,1 -> **231,6** | +29,1% | 233,8 | $911.850 |
| Media | 239,4 -> **241,0** | +27,1% | 239,2 | $1.477.588 |
| Ejecutiva | 235,4 -> **242,8** | +27,0% | 242,9 | $2.434.654 |
| Representativa | 229,5 -> **234,9** | +27,7% | 237,5 | $1.335.205 |
| Femenina | 258,5 -> 258,5 | +28,5% | — | $138.634 |
| IPC alimentos / general | 261,1 / 288,1 | | | |

Descomposicion del cambio v5.10 -> v5.11: panales +1,6 (M) / +7,7 (E) / +5,4 (R); anclas Tomate y Naranja
+0,3 a +0,7; resto de frescos (Atm, ratios) -0,3 a -0,5.

### PENDIENTES, en orden

1. Corrida con los reemplazos + auditoria (arriba).
2. Relectura v5.12 (arriba).
3. Frescos por metodo multilateral (TPD/GEKS); hasta entonces, banda de sensibilidad.
4. Tecnologica: publicar como NIVEL. Durazno, Espinaca, Acelga, Palta: no publicar a nivel de item. No comparar
   cadenas en Suprema/Pechuga ni Carne picada.
5. nb06: fallback de mosaicos. 6. nb05/nb02: confirmar en Colab lo del 09-sep. 7. Mapas a GitHub Pages.
8. LaTeX (`Valores_Documento`). 9. Seguridad: rotar el PAT de GitHub; Git Credential Manager.

### Reglas que muerden (nuevas; las anteriores siguen abajo)

- **"Meses con dato" no ve la cobertura flaca**: contar sucursales por mes (auditor 7b) antes de elegir reemplazos.
- **Trazabilidad baja no es siempre un hueco**: la mayoria son entradas tardias (sin salto en el encadenado).
- Un cambio de composicion que saca items con poca inflacion (panales) SUBE el indice: explicar por pesos.

## 🟡 HANDOFF ANTERIOR [2026-09-23 · noche] — nb07 v5.11 corriendo en Colab (reemplazado por el de arriba)

Proyecto EN PRODUCCION, 7 herramientas (nb01..nb07). Todo lo necesario para retomar viaja en el
repo; lo unico que NO esta son los datos SEPA, el cache y los Excel de salida, que viven en el Drive
del usuario (`MyDrive/carga/`). Entrada rapida para Claude: `CLAUDE.md` en la raiz del repo.

### En que estamos

El 2026-09-23 el usuario lanzo en Colab la **corrida v5.11 = paquete de relectura** (relee todo el
SEPA: la clave del cache cambia, deja de ser `8822990e`). Antes corrio `cargar_canastas_v5.py` para
sacar pañales y toallitas del Excel de canasta del Drive. Contenido de la v5.11 (detalle en
BUGS_Y_MEJORAS, entrada v5.11, y METODOLOGIA §10.16):
  (a) pañales y toallitas fuera de Media/Ejecutiva/Representativa (282 EANs; 74 items c/u);
  (b) `EXCLUIR_EAN_FRESCO`: bandejas Atm de DIA fuera de Pollo (2406851000004 "Pata de Pollo Atm")
      y Suprema/Pechuga (2406848000000 "Suprema Pollo Atm"); Pollo sin chorizos; Limon sin jugos (cc/ml);
  (c) `RATIO_FRESCO` recalibrado (el filtro de regimen descartaba el producto correcto): Pollo 3,89->1,50,
      Carne picada 5,63->3,35, Limon 2,15->0,45, Suprema 9,53->3,50;
  (d) anclas INDEC nuevas: Tomate $3.011,77 y Naranja $1.171,57 (ago-26). Anclados en total: Pan, Pollo,
      Carne picada, Merluza, Limon, Tomate, Naranja;
  (e) `EANS_CANDIDATOS` (CELDA 1): 90 EANs que se leen sin entrar a ninguna canasta -> hoja
      `Candidatos_trazabilidad`. Son los 23 items con huecos (trazabilidad <85%, o la rasuradora de la
      Femenina bajo el piso de 700 sucursales) y hasta 4 candidatos por necesidad.

**CUANDO EL USUARIO PASE LOS RESULTADOS** (Excel + bloque REPORTE + zips `sem_<clave>_v5` y `ean_<clave>_v5`):

1. Reporte: debe decir `nb07 v5.11`, `EANs empaquetados (union): 282` (si dice 288, NO se aplico el
   cargador: pedir que lo corra y vuelva a correr el nb07), `Frescos excluidos a mano: 2406851000004 ...
   2406848000000 ...`, `candidatos a reemplazo fuera de canasta` ~50, y en el cache
   `0 meses guardados, 32 por leer` (primera vez con la clave nueva).
2. Auditar: `python notebooks/auditar_salida_nb07.py <Excel> --cache <carpeta con los dos zips
   descomprimidos> --indec data/sh_ipc_precios_promedio_2026-08.xls`. Esperado: replica del indice OK,
   6b (aperturas) OK, 6c sin tipos fuera de rango (Tomate y Naranja ahora anclados).
3. Revisar frescos: Suprema/Pechuga deberia quedar ~2x el pollo entero (~$9-11 mil/kg; antes $20.131);
   precio por sucursal de Pollo, Carne picada y Limon coherente con el nacional (aperturas sin cadenas raras).
4. Comparar con la v5.10 (tabla de abajo). El indice VA A CAMBIAR por pesos: salen pañales (Media 5,1%,
   Ejecutiva 7,0%, Representativa 6,2% del costo), baja el nivel de Suprema, Tomate y Naranja, y cambia la
   evolucion de Pollo y Suprema (sin Atm). Explicarle al usuario cuanto aporta cada cosa.
5. **Elegir los reemplazos** con la hoja `Candidatos_trazabilidad`: por cada (canasta, necesidad) con rol
   ACTUAL, el candidato con trazabilidad >=85%, cobertura actual >= piso de su canasta (Popular/Media/
   Ejecutiva/Representativa: 4 cadenas, 15 provincias, 800 sucursales; Femenina 700) y, en Popular/Media/
   Ejecutiva, precio unitario monotono (Popular <= Media <= Ejecutiva) y distinto del de otro estrato si
   se puede. Si ningun candidato sirve, dejar el actual y anotarlo. Mostrarle la propuesta al usuario.
6. Escribir `reemplazos.csv` (`canasta,necesidad,ean_nuevo`, opcional `ean_actual`) y correr
   `python docs/canastas_alternativas/aplicar_reemplazos.py --excel <canasta_representativa_2026-09.xlsx> --reemplazos reemplazos.csv`
   (simula y avisa cobertura/monotonicidad/producto compartido) y despues con `--escribir`. El Excel de
   canasta lo pasa el usuario (esta en su Drive, `output_canasta/`). Actualiza `cargar_canastas_v5.py` y
   `EAN_FORZADO` del constructor. NO hace falta tocar `gen_nb07.py`: los candidatos ya estan leidos.
7. Commit + push; el usuario corre el cargador en Colab, reemplaza el Excel del Drive y corre el nb07:
   esta vez **NO relee** (`32 meses guardados, 0 por leer`) porque el universo de EANs no cambia.
8. Auditar esa corrida final y documentar (BUGS_Y_MEJORAS, CONTEXTO, esta memoria). Con la clave nueva
   verificada, el usuario puede borrar del Drive las carpetas viejas `sem_8822990e_v5` y `ean_8822990e_v5`.

### Numeros vigentes (corrida v5.10 del 2026-09-23, a ago-26 = ultimo mes con IPC)

| Canasta | Indice ene-24=100 (v5.9 -> v5.10) | i.a. | Solo alimentos | Costo sep-26 (parcial) |
|---|---:|---:|---:|---:|
| Popular | 234,1 -> **231,1** | +28,8% | 233,2 | $924.193 |
| Media | 240,8 -> **239,4** | +26,3% | 239,2 | $1.579.851 |
| Ejecutiva | 236,0 -> **235,4** | +25,8% | 243,2 | $2.648.261 |
| Representativa | 231,2 -> **229,5** | +26,7% | 237,4 | $1.443.087 |
| Femenina | 258,5 | +28,5% | — | $138.634 |
| IPC alimentos / general | 261,1 / 288,1 | +34,9% / +33,5% | | |

Tecnologica: $6.227.462 (publicar como NIVEL: 90 de sus 98 sucursales son ChangoMas). La comparacion
de igual a igual contra el IPC de alimentos es "solo alimentos" (las canastas llevan limpieza,
perfumeria, mascotas y alcohol). Banda por metodo de frescos (auditoria v5.9 §5, sobre la v5.9): el
publicado queda en el extremo bajo (Popular +2,5% a +6% con TPD/INDEC).

### Que se hizo en las sesiones del 2026-09-22 y 2026-09-23

1. **Auditoria de la corrida v5.9** (Excel + cache de 85 M de filas + precios promedio del INDEC):
   `docs/AUDITORIA_2026-09-22_v59.md` + PDF + scripts reproducibles en `docs/auditoria/scripts_v59/`.
   Indice y precio nacional replicados exacto; empaquetados consistentes; problemas en aperturas y frescos.
2. **v5.10**: BUG-37 (el costo por sucursal omitia rubros enteros -> aperturas por cadena/region falsas),
   nivel de 5 frescos anclado al INDEC, `Resumen` con mes parcial, provincias deterministicas, auditor
   con chequeos 6b (aperturas) y 6c (`--indec`). Corrida del 23-sep verificada (auditoria §10).
   Correccion: se habia dicho que anclar el nivel no movia el indice; SI lo mueve (pesos).
3. Decision del usuario: **pañales y toallitas fuera** (hogar tipo 2 = hijos de 6 y 8 años).
4. **v5.11** (paquete de relectura, arriba) + test `test_candidatos_reemplazo.py`.
5. Herramienta nueva `docs/canastas_alternativas/aplicar_reemplazos.py` (probada: simulacion, errores,
   escritura y reversion). `CLAUDE.md` en la raiz, `requirements.txt`, y la planilla del INDEC en
   `data/sh_ipc_precios_promedio_2026-08.xls`.

### Como retomar en otra PC

```
git clone https://github.com/santiagoriverti/precios_minoristas_supermercados
cd precios_minoristas_supermercados
pip install -r requirements.txt
python notebooks/test_celdas_graficos_y_mapa.py   # graficos + mapa (nb05 y nb02)
python notebooks/test_encadenado_frescos.py       # encadenado de frescos (nb07)
python notebooks/test_quiebre_serie.py            # quiebre de serie del indice (BUG-36)
python notebooks/test_cache_por_mes.py            # cache por mes + compila todas las celdas
python notebooks/test_costo_sucursal.py           # costo por sucursal (BUG-37) + anclaje de nivel
python notebooks/test_candidatos_reemplazo.py     # hoja Candidatos_trazabilidad (v5.11)
```

- **Los `.ipynb` NO se editan a mano**: `python notebooks/gen_nb07.py` reescribe el nb07. Commitear
  generador + `.ipynb` juntos.
- Colab necesita en `MyDrive/carga/`: los ZIPs SEPA semestrales (`2024A` ... `2026B`), `IPC.xlsx`,
  `ar.json`, `maestro_sepa_completo.csv.gz`, los maestros de `data/` (solo si el repo está privado: GitHub raw da
  404; el 2026-10-16 es público) y `output_canasta/canasta_representativa_YYYY-MM.xlsx` (nb01 + `cargar_canastas_v5.py`; un solo
  archivo con ese patron en la carpeta: el nb07 toma el de nombre mas alto).
- Cache del nb07: `MyDrive/carga/output_canasta_alternativa/_cache_nb07/sem_<clave>_v5/<mes>.parquet` y
  `ean_<clave>_v5/<mes>.parquet`. Para auditar localmente, el usuario baja esas dos carpetas en zip.
- Planilla del INDEC para el auditor: `data/sh_ipc_precios_promedio_2026-08.xls` (hasta ago-26). La de
  sep-26 sale a mediados de octubre.

### Estado por herramienta

| # | Notebook | Estado | Nota |
|---|---|---|---|
| 01 | `01_exploracion_productos` | ✅ estable | ~65 productos; 6 columnas `cantidad_01..06` |
| 02 | `02_evolucion_canasta_representativa` | ⚠️ sin corrida real | Mapa y graficos corregidos el 09-sep (BUG-29..32) |
| 03 | `03_consolidacion_ultimo_mes` | ✅ estable | SEPA diario -> semestral |
| 04 | `04_precios_seleccion` | ✅ estable | Precios por radio geografico |
| 05 | `05_evolucion_productos_representativos` | ✅ corrido ago-2026 | Mapa publicado en GitHub Pages |
| 06 | `06_evolucion_brecha_celiaca` | ✅ medicion cerrada | ⚠️ mapa con `cartodbpositron` |
| 07 | `07_evolucion_canastas_alternativas` | 🔄 v5.11 corriendo (relectura) | Despues: auditar y aplicar reemplazos (pasos 1-8 de arriba) |

### PENDIENTES, en orden

1. **nb07 v5.11**: auditar la relectura y aplicar los reemplazos de trazabilidad (pasos 1-8 de arriba).
2. **Frescos por metodo multilateral** (TPD/GEKS con ventana movil) en vez del encadenado semanal; hasta
   entonces, publicar el indice con la banda de sensibilidad.
3. **Tecnologica**: publicar como NIVEL (lista de precios de ChangoMas).
4. **Durazno** (y Espinaca, Acelga, Palta): no publicar a nivel de item.
5. nb06: portar el fallback de mosaicos de nb05/nb02 (`docs/BUGS_Y_MEJORAS.md`).
6. nb05 y nb02: confirmar en Colab las correcciones del 09-sep.
7. Mapas a GitHub Pages (`mapa_precios` al dia; `mapa_precios_minoristas` desactualizado).
8. LaTeX en Overleaf: hoja `Valores_Documento`.
9. **Seguridad**: rotar el PAT de GitHub (expuesto 24-jun y 07-jul) y usar Git Credential Manager.
10. Mejora: sacar los EANs empaquetados de la clave del cache (hoy `EANS_CANDIDATOS` es el parche:
    todo EAN que vaya a entrar a una canasta conviene agregarlo ahi ANTES de la relectura).

### Reglas que muerden (vigentes)

- **Clave del cache del nb07** = md5 del universo de EANs leido (`EANS_EMP` + `EANS_CANDIDATOS` +
  `EANS_FRESCOS`, que depende de `TIPOS_FRESCOS` inc/exc/gmin, las categorias del maestro,
  `EXCLUIR_EAN_FRESCO` y el propio maestro de productos) + `DIA_CIERRE_SEMANA`, `FRESCO_OUTLIER_K`,
  `FRESCO_REGIMEN_K`, `FRESCO_PISO_ANCLA`, `FRESCO_TECHO_ANCLA`, los `rk` y `RATIO_FRESCO`. Si cambia,
  **relee todo el SEPA** (~1h20m; retoma si Colab se corta). Post-cache (sin relectura): cantidades,
  `NIVEL_REFERENCIA_FRESCO`, `QUIEBRE_ITEM_K`, todo lo de la CELDA 8 en adelante.
- **Anclar el nivel de un fresco cambia el indice**, no solo el costo: cada item pesa cantidad x precio.
- **Si se ancla un tipo al INDEC, revisar que su `RATIO_FRESCO` apunte al mismo producto**, o el precio
  por sucursal (aperturas) queda en otra escala (METODOLOGIA §10.16).
- **El costo por sucursal imputa a precio nacional lo que la sucursal no publica** (`pct_imputado`): una
  cadena con mucho imputado se parece al nacional por construccion.
- **~50% del precio nacional es el precio de DIA** (mediana entre sucursales dentro de cada provincia).
  No sesga la evolucion; si el nivel, y un producto de DIA puede definir un tipo fresco entero (Atm).
- **Un Jevons con MEDIANA de log-ratios no sirve de control** (con precios pegajosos da 0), ni un indice
  apareado SEMANAL por sucursal (pierde el eslabon cuando el item falta y vuelve repreciado). Para
  controlar: comparacion directa de largo plazo con la mediana entre sucursales.
- **El IPC sale a mediados del mes siguiente**: comparar siempre en el ultimo mes en comun, y contra el
  IPC de alimentos solo la parte de alimentos de la canasta.
- **Nada de barras invertidas en celdas `cell_code` no raw**; y al editar el generador desde la shell,
  hacerlo con un script en archivo (la shell se come las barras de los heredocs).
- **La red de INECO bloquea `tile.openstreetmap.org`**: los mapas eligen proveedor solos.

---

## 🟡 HANDOFF ANTERIOR [2026-09-23 · tarde] — v5.10 verificada, v5.11 preparada

(Reemplazado por el bloque de arriba. Lo esencial quedo integrado ahi: numeros de la v5.10, correccion
sobre el anclaje y el indice, contenido del paquete de relectura.)

## 🟡 HANDOFF ANTERIOR [2026-09-22 · mañana y tarde] — v5.8 y v5.9

Proyecto EN PRODUCCION, 7 herramientas (nb01..nb07). Todo lo necesario para retomar viaja en el
repo: notebooks, generadores, maestros (`data/`), documentacion (`docs/`) y tests. Lo unico que NO
esta en el repo son los datos SEPA y los auxiliares, que viven en el Drive del usuario.

**Ultima corrida real: nb07 el 2026-09-17** (142 semanas, 85,2 M de filas, 288 EANs, canasta
`canasta_representativa_2026-09.xlsx`). Auditada a fondo el 2026-09-22: la maquinaria hace lo que
documenta. Informe completo en `docs/AUDITORIA_2026-09-22.md` (+ PDF en `docs/auditoria/`).
**Esa corrida es PREVIA a la v5.9**, asi que sus numeros publicados todavia tienen el BUG-36.

### En que estamos ahora

El usuario esta volviendo a correr el nb07 en Colab con la v5.9 y va a pasar el Excel resultante.
Al recibirlo:

```
python notebooks/auditar_salida_nb07.py <el Excel>                 # chequeos de la auditoria
python notebooks/auditar_salida_nb07.py <el Excel> --cache <_cache_nb07 del Drive>   # + controles crudos
```

Y revisar, en este orden: (a) que la hoja **`Alertas_quiebre`** liste las transiciones del arroz
Molinos Ala, el Rexona, la lavandina Ayudin y el aceite La Toscana; (b) que el acumulado a ago-26
baje a ~234 en Popular y ~236 en Ejecutiva (ver tabla mas abajo); (c) que `Panel_nacional` no tenga
series constantes; (d) que la corrida NO haya releido el SEPA (el cache por mes ya esta en el Drive).

### Como retomar en otra PC

```
git clone https://github.com/santiagoriverti/precios_minoristas_supermercados
cd precios_minoristas_supermercados
python notebooks/test_celdas_graficos_y_mapa.py   # graficos + mapa (nb05 y nb02)
python notebooks/test_encadenado_frescos.py       # encadenado de frescos (nb07)
python notebooks/test_quiebre_serie.py            # quiebre de serie del indice (BUG-36)
python notebooks/test_cache_por_mes.py            # cache por mes + compila todas las celdas
```

- **Los `.ipynb` NO se editan a mano.** La fuente de verdad son los `gen_nbXX.py`:
  `python notebooks/gen_nb07.py` reescribe `07_evolucion_canastas_alternativas.ipynb`.
  Regenerar SIEMPRE despues de tocar un generador, y commitear los dos archivos juntos.
- Los notebooks corren en **Colab** (badges en el README). Necesitan en `MyDrive/carga/`:
  `2024A.zip 2024B.zip 2025A.zip 2025B.zip 2026A.zip 2026B.zip` (SEPA semestral), `IPC.xlsx`,
  `ar.json` y `output_canasta/canasta_representativa_YYYY-MM.xlsx` (salida del nb01 + el script
  `docs/canastas_alternativas/cargar_canastas_v5.py` corrido encima).
- Los maestros se buscan **primero en el Drive y despues en GitHub** (commit `502581a`). El 2026-10-16 el repo es
  PÚBLICO (raw responde y el nb02 bajó el maestro de GitHub); si se pone privado, raw da 404: copiar `data/` al Drive.
- El cache del nb07 vive en `MyDrive/carga/output_canasta_alternativa/_cache_nb07/` como
  `sem_<key>_v5/<mes>.parquet` y `ean_<key>_v5/<mes>.parquet`. Los archivos sueltos
  `sem_<key>_v5.parquet` del formato viejo ya no se leen: se pueden borrar.

### Estado por herramienta

| # | Notebook | Estado | Nota |
|---|---|---|---|
| 01 | `01_exploracion_productos` | ✅ estable | Selecciona ~65 productos; 6 columnas `cantidad_01..06` |
| 02 | `02_evolucion_canasta_representativa` | ⚠️ sin corrida real | Mapa y graficos corregidos el 09-sep (BUG-29..32) |
| 03 | `03_consolidacion_ultimo_mes` (.py y .ipynb) | ✅ estable | SEPA diario -> semestral |
| 04 | `04_precios_seleccion` | ✅ estable | Precios por radio geografico |
| 05 | `05_evolucion_productos_representativos` | ✅ corrido ago-2026 | 19 cervezas; mapa publicado en GitHub Pages |
| 06 | `06_evolucion_brecha_celiaca` | ✅ medicion cerrada | ⚠️ su mapa sigue con `cartodbpositron` (pendiente 6) |
| 07 | `07_evolucion_canastas_alternativas` | ✅ v5.9, corrida 09-17 auditada | Motor del informe semanal; re-correr con v5.9 |

### La sesion del 2026-09-22, en tres actos

**1. La canasta estaba mal en el repo.** El reemplazo de Femenina del 08-sep (salen Nivea Body 400,
Simply Venus y Dove Original) vivia solo en un Excel editado a mano; `cargar_canastas_v5.py` seguia
cargando los items viejos. Se corrigio el script (288 EANs) y ademas se saco la Nivea Body 400 de
**Representativa** (x0,5 -> Villenueve 250 x0,8, mismos 200 Ml/mes). EANs: Villenueve
`7793008018759` (en el SEPA figura "Villenueve", mal escrito; OJO con `7793008018797`, que es otro
producto con 482 sucursales), Prestobarba3 Femenina `7702018874781`, Dove Antibacterial
`7891150075382`. `construir_canastas_v5.py` los fija con `EAN_FORZADO[(canasta, necesidad)]`, que
busca sin `inc`/`exc` porque el `exc` de la rasuradora ('barba') descartaba a Presto**barba**3.

**2. La corrida murio por RAM (BUG-34) -> cache por mes (v5.8).** Leer los 32 meses tardo 1h21m y
Colab corto al final, sin guardar nada. **Cambiar los EANs de una canasta cambia la clave del cache
y obliga a releer todo el SEPA** (cambiar solo cantidades, no). Ahora cada mes cerrado se escribe
apenas se lee, el bucle ocupa la RAM de un mes y una corrida cortada retoma. De paso se corrigio un
`SyntaxError` en la CELDA 13 que habria cortado la corrida despues de la lectura larga (BUG-35).

**3. La auditoria (v5.9).** Se replico el indice desde el panel (dif. max 0,001) y el precio
nacional desde las 85,2 M de filas con el maestro (98,8% dentro del 1%). Resultados y numeros
buenos en `docs/AUDITORIA_2026-09-22.md`. Dos defectos corregidos:
- **BUG-36**: 24 transiciones imposibles (x3 a x42) en 11 items, porque el mismo EAN convive con un
  precio viejo que la cadena nunca actualizo. `QUIEBRE_ITEM_K = 3.0` saca ese item del eslabon de
  esa semana + hoja `Alertas_quiebre`.
- La comparacion vs IPC mezclaba meses (canasta a sep, IPC a ago). Ahora usa el ultimo mes en comun
  y la serie mensual lleva `mes_parcial` (sep-2026 son 2 semanas de 4: es una quincena).

### Numeros de referencia (corrida 09-17, a ago-2026, mismo mes que el IPC)

| Canasta | acum. ene24→ago26 | i.a. | con BUG-36 corregido |
|---|---:|---:|---:|
| Popular | +139,1% (239,1) | +28,3% | 234,1 |
| Media | +143,2% (243,2) | +26,8% | 240,8 |
| Ejecutiva | +140,8% (240,8) | +25,9% | 236,0 |
| Representativa | +132,2% (232,2) | +26,5% | 231,2 |
| Femenina | +158,5% (258,5) | +28,5% | 258,5 |
| IPC alimentos | +161,1% | +34,9% | — |
| IPC general | +188,1% | +33,5% | — |

Femenina NO es una anomalia: es perfumeria, y ese rubro subio MAS en las otras canastas (+271% a
+420%). Tecnologica: solo 3 de sus 14 items existen antes de 2025 -> publicar como NIVEL, no como
indice. Costo sep-26: Popular $1.007.217 | Media $1.654.483 | Ejecutiva $2.712.070 |
Representativa $1.522.238 | Femenina $138.634 | Tecnologica $6.227.462.

### PENDIENTES, en orden

1. **nb07 — re-correr con la v5.9 y auditar la salida** (en curso; el usuario lo esta corriendo).
   No deberia releer el SEPA: los EANs no cambiaron. Usar `auditar_salida_nb07.py`.
2. **Trazabilidad**: reemplazar en el constructor los items con <85% de Media (10,6% del costo) y
   Ejecutiva (8,0%), y el Jabon Dove Original de Representativa (81,8%). Femenina ya quedo en 0.
3. **Durazno**: sacarlo de las tablas por item (serie rota: $16.607/kg contra $5.122 crudo, 274
   sucursales, cadena partida). Misma familia: Espinaca, Acelga, Palta.
4. **Pan frances**: validar el nivel de ene-2024 ($2.608/kg implicito) contra una referencia de
   mercado. Pesa 11,1% de la Popular y su encadenado acumula +138% contra +487% del ponderado.
5. **Tecnologica**: decidir si se publica como nivel en vez de indice.
6. **nb06 — mapa con mosaicos viejos.** `gen_nb06.py` (CELDA 12) usa `tiles='cartodbpositron'` y
   CARTO estampa "API key required" (BUG-30). Portar el bloque con fallback de nb05/nb02: copiar
   `_TILES_OPC` + `_ORDEN_DEF` + la funcion `base(i)` del JS. Receta en `docs/BUGS_Y_MEJORAS.md`.
7. **nb05 y nb02 — confirmar en Colab** las correcciones del 09-sep (grafico de variaciones y mapa).
8. **Mapa a GitHub Pages**. Hay DOS repos: `mapa_precios` (productos del nb05, al dia) y
   `mapa_precios_minoristas` (canastas del nb02, desactualizado). Bajar el HTML de `output_*`,
   renombrarlo a `index.html` y reemplazarlo.
9. **Documento LaTeX (Overleaf)**: copiar la hoja `Valores_Documento` del `canasta_analisis`;
   Belgrano y Costa Atlantica salen a mano de la hoja `Sucs_Media`.
10. **Seguridad**: rotar el PAT de GitHub (quedo expuesto el 24-jun y el 07-jul) y configurar Git
    Credential Manager.
11. Abierto de antes: no publicar la apertura regional/provincial de Popular, Media ni Tecnologica
    (con la corrida 09-17: Popular y Ejecutiva quedan con 3 provincias confiables, Representativa 10).
12. Mejora posible: sacar los EANs empaquetados de la clave del cache (leer solo los EANs nuevos)
    para que cambiar una canasta no cueste una relectura completa de 1h20m.

### Reglas que muerden (leer antes de tocar un generador)

- **Cambiar los EANs de una canasta invalida el cache del nb07** y obliga a releer el SEPA (~1h20m).
  Cambiar solo las CANTIDADES no. El mes en curso nunca se cachea: se lee siempre.
- **Un Jevons con MEDIANA de log-ratios no sirve de control en este panel**: con precios pegajosos
  la mediana semanal da 0 y el indice no acumula (es el mecanismo del BUG-28). Usar media, recortada
  si se quiere robustez.
- **El precio nacional puede cambiar de estimador entre semanas**: si ninguna provincia llega a 3
  sucursales, cae a mediana simple (168 celdas de 46.324 en la corrida 09-17). Es poco, pero explica
  saltos raros en items de baja cobertura.
- **El IPC del INDEC sale a mediados del mes siguiente**: la canasta casi siempre tiene un mes mas.
  Comparar siempre en el ultimo mes en comun.

- **Nada de barras invertidas en el codigo de celda.** Dentro de `cell_code(triple comillas)` Python
  consume los escapes: un `'\n'.join(...)` llega al notebook como un salto de linea REAL y rompe la
  celda con SyntaxError. Usar `splitlines()` + `chr(10).join(...)`. Tampoco `\'` en CSS ni
  `triple comillas` adentro (BUG-17, BUG-20, y volvio a pasar el 2026-09-09).
- **La red de INECO bloquea `tile.openstreetmap.org`** (timeout). Responden Esri
  (`server.arcgisonline.com`, 0,3 s), OpenTopoMap (1,2 s) y CartoDB (0,2 s, pero con marca de agua).
  Por eso los mapas llevan varios proveedores y eligen solos (BUG-32).
- **Los indices base 100 de productos que arrancan en meses distintos NO son comparables.** La
  leyenda de nb05 lo aclara con `(base MM-AA)`; para comparar de verdad hay que rebasear todos a un
  mes con dato en todos.
- El **cache** se invalida por los EANs, no por las cantidades: cambiar `cantidad_XX` no obliga a
  releer el SEPA.

### Lo que se hizo el 2026-09-09 (detalle)

**BUG-29** — corrida real de nb05 con 19 cervezas (agosto 2026, EANs de Imperial/Schneider/
Heineken/Corona/Quilmes/etc.): la CELDA 12 corta con
`ValueError: shape mismatch ... (32,) vs (18,)`. El grafico 2 (barras) dibujaba TODAS las series
contra `_dg0['fecha']` = eje del PRIMER producto de la lista; Golden Porron 330 arranca en 2025-03
(18 meses) contra 32 del resto. Fix en gen_nb05.py Y gen_nb02.py (mismo codigo, misma exposicion):
cada serie con su propio eje, el de referencia pasa a ser el que arranca ANTES (a igual arranque el
mas largo) y la leyenda del grafico 1 marca `(base 03-25)` en los productos que arrancan despues
—su indice 100 NO es el mismo mes que el de los demas, antes se leia como comparable—. Ademas la
anotacion del ultimo punto saltea NaN finales.

**BUG-30** — el mapa Folium sale con "API key required" repetido sobre todo el mapa. CARTO empezo a
estampar los tiles servidos sin cuenta: verificado bajando `light_all/5/11/19.png` (oceano abierto,
deberia ser color plano) y trae 20 colores, ~4.400 px casi blancos y 468 px de gris oscuro en 3,9 KB.
Fix: **`TILES_MAPA`** en la CELDA 1 de nb05 y nb02 — `'osm'` (default), `'topo'`, `'carto'` — con URL
y atribucion explicitas (no los alias de folium), valor invalido avisa y cae a osm, `control=False`
para no ensuciar el selector de capas.

**BUG-31** — el `mapa_interactivo_082026.html` de nb05 con 19 productos pesaba **48,6 MB**. La CELDA
17 escribia los datos DOS veces: el JSON de los popups y, ademas, un objeto Leaflet por cada par
producto x sucursal (medido con folium real: ~1,6 KB entre marcador, popup, placeholder y tooltip).
35.000 marcadores para mostrar 2.000. Fix: al JSON se le agregan `la`/`lo` y los circulos los dibuja
Leaflet en el navegador al elegir producto. El color se interpola en JS (misma rampa de 7 colores,
mismos percentiles 5-95, ahora en `_cfg_json`), la leyenda se dibuja en un `div#lgd` por producto,
los filtros de cadena/provincia recortan la lista ANTES de dibujar (y el promedio del panel refleja
lo filtrado), el popup usa `bindPopup(function(){...})` -lazy de verdad- y el arranque pasa de
`setTimeout(1200)` (BUG-22) a polling cada 100 ms. Medido: **0,62 MB** con 19 productos x 2.000
sucursales; nb02, **0,76 MB** con 6 canastas x 2.300. Validado EN NAVEGADOR con el HTML generado:
marcadores dibujados, selector (800 -> 2.000 segun producto), filtros combinados (2.000 -> 400 con
Coto -> 100 con Coto+CABA), popup y tooltip correctos, boton Restablecer, y en nb02 la linea
`50/74 productos propios (68%)` intacta.

**BUG-32** — el mapa ya liviano (720 KB) NO terminaba de cargar y salia sin lineas limitrofes.
`tile.openstreetmap.org` **no responde desde la red de INECO** (medido: timeout; Esri 0,3 s,
OpenTopoMap 1,2 s, CartoDB 0,2 s responden). Sin mosaicos no hay fondo, y los pedidos colgados dejan
la pestaña en loading para siempre. Fix: `TILES_MAPA = 'auto'` y la CELDA 17 embarca una LISTA de
proveedores; el JS agrega el primero y si en 9 s no entro ni un mosaico (o fallan 4 seguidos) lo saca
y prueba el siguiente. Orden **esri -> osm -> topo -> carto**: Esri World Light Gray Base + su capa
de nombres/limites (gris, parecido al viejo Positron, sin API key) y CARTO ultimo A PROPOSITO -su
marca de agua viaja en un HTTP 200, el fallback no la detectaria-. Acepta 'auto', un nombre o una
lista. Si no responde ninguno, aviso en el mapa aclarando que los datos estan bien y falta el fondo.
De paso se sacan del HTML los 6 CDN que folium engancha y este mapa no usa (jQuery, Bootstrap JS/CSS,
Font Awesome, awesome-markers, glyphicons de netdna.bootstrapcdn.com).
Validado EN NAVEGADOR sobre la red que falla: por defecto carga con Esri (48 mosaicos, limites y
nombres); forzando 'osm' se ve la caida sola (3 s pidiendo OSM con 0 mosaicos -> 12 s dibujando desde
server.arcgisonline.com, sin perder marcadores).

**⚠️ Regla del generador (BUG-17/20) que volvio a morder**: dentro de `cell_code(triple comillas)`
Python consume los escapes. Un `'\n'.join(...)` llegaba al notebook como un salto de linea REAL y
rompia la celda con SyntaxError. En codigo de celda: nada de barras invertidas — se uso
`splitlines()` + `chr(10).join(...)`.

**Test de regresion nuevo**: `notebooks/test_celdas_graficos_y_mapa.py`. Corre la CELDA 12, el
bloque de tiles y la CELDA 17 REALES del `.ipynb` generado (nb05 y el mapa de nb02). Verificado que el `.ipynb` de HEAD 094de64 reproduce el
ValueError con esos datos y el corregido pasa. Los dos generadores pasan `ast.parse` y las 20/23
celdas compilan; los `.ipynb` se regeneraron con los scripts (fuente de verdad).

**BUG-33** — al publicar el mapa en GitHub Pages quedaron a la vista tres cosas que en Colab no
molestan: la pestaña mostraba la URL cruda (folium no escribe `<title>` ni favicon) y el link no
previsualizaba al compartirlo; en un telefono de 375 px los paneles se salian de la pantalla (el de
arriba arranca en x=50 y mide 374 px) y la leyenda tapaba la provincia y el boton Restablecer; y los
primeros segundos la pantalla queda vacia mientras se dibujan ~2.000 circulos. Fix: `<title>` + meta
description + Open Graph + favicon SVG embebido; media query a <=700 px (paneles de lado a lado, la
leyenda se mueve DENTRO del panel de filtros y ese panel arranca plegado, se abre tocando la barra);
y un cartel "Cargando el mapa" que se va con el primer marcador. Va en un bloque `_JS_UI`
INDEPENDIENTE del JS del mapa, a proposito: asi se pudo aplicar tambien al `index.html` que ya
estaba publicado, sin volver a correr Colab. En escritorio no cambia nada.

**Ojo para la proxima corrida de nb05**: los indices base 100 de productos que arrancan despues NO
son comparables con los que arrancan en 2024-01 (la leyenda ya lo dice). Si se quiere comparar de
verdad, rebasear todos a un mes comun con dato en todos (para esta lista, 2025-03).

## 🟡 HANDOFF ANTERIOR [2026-09-08 · tarde] — v5.7.1, BUG-28 corregido

### ✅ v5.7.1 VALIDADA contra el panel real por EAN (sin releer el SEPA)
Se corrio el bloque de encadenado de gen_nb07.py FUERA del notebook, sobre `ean_1ad1b4b5_v5.parquet`
(385.991 filas, 4.229 EANs, 136 semanas). Primer uso del cache por EAN para lo que fue disenado.

| Ventana | Frescos (mediana) | IPC alim | IPC gral |
|---|---:|---:|---:|
| ene-24 → ago-26 (31 m) | **+174,3%** | +156,9% | +183,4% |
| ago-24 → ago-26 (24 m, misma estacion) | **+59,5%** | +69,6% | +75,4% |

Celdas con variacion 0,000%: 87,8% → **10,3%** (empaquetados 13,0%). **Sin chain drift
sistematico**: drift mediano 0 pp contra un indice directo de base fija. La dispersion por tipo no
tiene direccion sistematica → es diferencia de MUESTRA (el directo usa solo EANs supervivientes).
Encadenar en mensual baja el |drift| mediano de 44 a 32 pp: NO justifica perder el indice semanal.

⚠️ **El acumulado por tipo NO se lee como inflacion**: lo domina la estacionalidad de los extremos.
Naranja +1% (ene→ago) contra +12% (ago→ago); Palta +2% contra +56%.

Cadena partida en mas de un tramo: Acelga (2), Espinaca (2), Durazno (3, dato en 83 de 136 semanas).

### Agregado en esta sesion
- Hojas mensuales `Mes_rubro` / `Mes_region` / `Mes_provincia` / `Mes_cadena` (formato largo, todas
  las canastas) + `Panel_nacional_mes` — commit `e771f06`.
- Screen de trazabilidad sobre TODAS las canastas + hoja `Alertas_trazabilidad` — commit `602a870`.

### 🔴 Femenina: es COMPOSICION, no metodologia
`Crema Corporal Nivea Body 400` pesa 8,5% de la canasta y tiene dato en 73 de 139 semanas. Estaba a
$1.680 en 2024-01, desaparecio 16 meses, reaparecio a **$1.083** -por debajo de su precio de 2024
tras 180% de inflacion, un precio viejo que la cadena siguio publicando- y salto a $9.969 (+820%).
Ese salto ES el +9,3% del indice en 2025-10-16. Desvio propio 97,4% contra 7,7% del segundo peor.
Tambien Gillette Simply Venus (9 meses sin dato) y Jabon Dove 90 Gr (6 meses).
**Hay que reemplazar los tres en el constructor.** El constructor SI filtra por trazabilidad lo que
elige (Representativa: 99,7% de media, minimo 84,4%); Femenina y Tecnologica se cargan a mano.

### ✅ Femenina reemplazada y pan frances anclado (commit df92222)
- **Femenina**: salen Nivea Body 400 (traz. 50%), Simply Venus (78%) y Jabon Dove Original (84%);
  entran Villeneuve Piel Extra Seca 250 Ml **qty 1,6** (mantiene 400 Ml/mes), Prestobarba3 Femenina
  qty 1,0 y Jabon Dove Antibacterial 90 Gr qty 4,0. Los 14 items al 100% de trazabilidad y el costo
  pasa de $137.597 a $137.622 (+0,02%): la sustitucion NO mueve el nivel.
  **Se aplica en `cantidad_06` del Excel de canasta** (se le entrego el archivo editado al usuario
  para que reemplace el de MyDrive/carga/output_canasta).
- **Pan frances**: publicaba $7.732/kg contra ~$6.200 de mercado (referencia del usuario). 18 kg/mes
  y 13,7% de Popular -> 2,7% de sobreestimacion. NO se corrige con parametros: dos regimenes de alta
  cobertura (un EAN de balanza a $10.000 EXACTOS en 981 sucursales y un par a $4.300 en 339) con la
  referencia en el medio; barriendo RATIO x K el estimador salta entre $3.190/$4.300/$6.760/$10.000.
  Media geometrica ponderada: $1.938, peor. Solucion: `NIVEL_REFERENCIA_FRESCO` fija el nivel de la
  ultima semana con un precio verificado; NO altera la inflacion DEL TIPO (si su peso en la canasta: ver v5.10).

### PENDIENTE
1. **Re-correr nb07** con el Excel de canasta nuevo (minutos: reusa `sem_1ad1b4b5` y `ean_1ad1b4b5`,
   la clave del cache no cambio) y auditar el Excel resultante.
2. Verificar que `Alertas_trazabilidad` salga vacia y que pan frances quede en $6.200/kg.
3. Si consiguen referencias de mercado de otros frescos, cargarlas en `NIVEL_REFERENCIA_FRESCO`.
4. Sigue abierto: cadena partida en Acelga (2 tramos), Espinaca (2) y Durazno (3, dato en 83 de 136
   semanas). Y no publicar la apertura regional/provincial de Popular, Media ni Tecnologica.

**⚠️ La corrida de v5.7 salió MAL y NO es publicable. El fix ya está aplicado. La nueva corrida
cuesta MINUTOS, no 1h45m: la clave del caché NO cambia (el encadenado es post-caché).**

### Qué pasó
El encadenado por EAN de v5.7 dejó la inflación acumulada en **+54,2% Popular / +71,5%
Representativa** contra IPC 283. Control que lo aisló: los **empaquetados no se encadenan** y
dieron **+161%** (IPC alimentos +157%); los frescos encadenados, **+58%**.

**BUG-28**: el eslabón usaba la **mediana** de los log-ratios. Con precios pegajosos —solo una
minoría de EANs repricea cada semana— la mediana da **exactamente 1,0** y la cadena no acumula.
Evidencia: 93-100% de semanas con variación cero en 14 tipos y **Pan francés con UN valor distinto
en 139 semanas**.

**Fix**: media geométrica (Jevons) con **clip absoluto** a `FRESCO_ESLABON_K = 2.5`, no recorte de
cuantiles (la distribución tiene masa en cero más cola; el recorte borra la señal). Test de
regresión nuevo en `test_encadenado_frescos.py` con precios pegajosos: 0,00% de error.

### Lo que SÍ funcionó en esa corrida y se conserva
La **referencia estable del filtro de régimen** (`ancla × RATIO_FRESCO`): saltos de ítem >35% de
221 a **106 en la serie y 0 en el último trimestre** (venían 27); **Matambre $6.490 → $16.737**
(estaba congelado, +12% acumulado en 32 meses); Roast beef $8.953 → $15.073. El caché por EAN se
escribió bien: `ean_1ad1b4b5_v5.parquet`, 5.588 EANs × 140 semanas.

### PRÓXIMO PASO
Correr nb07 de nuevo. **Reusa `sem_1ad1b4b5_v5.parquet` y `ean_1ad1b4b5_v5.parquet`** — son
minutos. Verificar, en este orden:
1. **Acumulado de las canastas**: tiene que volver al orden de 250-290 contra IPC 283. Si no,
   parar de nuevo.
2. Que `Panel_nacional` no tenga series constantes (Pan francés tenía 1 valor distinto en 139).
3. Recién ahí: el salto de **2026-05-07**, Carré/Lomo, y si Fiambres se acomodó sin `rk`.

### Leccion metodologica
Los empaquetados son un **grupo de control gratis** para cualquier cambio que toque solo frescos:
si su acumulado se mueve, el cambio se filtró donde no debía; si no se mueve y el de frescos sí,
el sesgo está en el tratamiento de frescos. Usarlo siempre.

## 🟡 HANDOFF ANTERIOR [2026-09-08 · mañana] — nb07 v5.7, encadenado de frescos por EAN

**Implementado y testeado, PENDIENTE LA CORRIDA DE VERIFICACIÓN (~1h45m, relee el SEPA).**

### Qué dijo la corrida de v5.6 + constructor v5.3 (auditada sobre el Excel real)

**Funcionó:** cobertura resuelta — Media pasó de ~264 sucursales a **1.615**, Popular a 1.352,
Representativa 2.212; desaparecieron los meses degenerados de Popular (tenía 4 sucursales en
2026-03). Provincias confiables 10 y 9. Desvío semanal de Representativa 1,28% → **1,15%**,
ninguna semana >8% (antes 3), máximo 12,1% → 4,9%. El regex de Carré limpió los chorizos. Pan
francés estable en $3.457/kg. Se sostiene el ordenamiento de Engel: Popular 288 > Media 270 >
Representativa 260 > Ejecutiva 254 contra IPC 283.

**No funcionó:** el salto de **2026-05-07** bajó de +5,4% a **+4,07%** y sigue siendo el 5º más
grande de la serie, único fuera de ene-abr 2024. Aportes: Carne +14,3% (2,04 pp), Cerdo +52,5%,
Pollo +15,0%.

### BUG-27 — diagnóstico (ver docs/BUGS_Y_MEJORAS.md y METODOLOGIA §10.11)

El precio nacional de un fresco era la **mediana sobre los EANs que casualmente cotizaban ese
mes**. Cambia la mezcla → salta el tipo, y la muestra apareada no lo ve porque el ítem se llama
igual. **`Presencia_items` da 100% para los nueve tipos que saltan, en todos los meses.**

**El `rk=2.0` de v5.6 empeoró la cola**: los tres tipos más volátiles de 2026 fueron los tres con
`rk=2.0` (desvío medio 10,3% vs 8,5% sin `rk`). Carré quedó clavado en **$40.000 redondos, planos
4 semanas**. Estrechar la ventana alrededor de una referencia contaminada compromete MÁS con el
régimen equivocado. Y ninguna banda sirve: los regímenes distan ~2,5× (Lomo $13.211 vs $36.378) y
la ventana tiene que ser ≥2×.

⚠️ **Error mío que conviene no repetir**: primero recomendé "elegir por cobertura en vez de por
mediana". Es incorrecto — la mediana se calcula sobre filas sucursal-EAN, así que **ya está
ponderada por cobertura**. No habría cambiado nada.

### Fix v5.7 (implementado)

1. **Índice encadenado de muestra apareada POR EAN** para el nacional de cada fresco. Cada EAN se
   compara consigo mismo → la mezcla no puede mover el índice. Nivel conservado del estimador
   anterior en la última semana válida; **anclaje por tramo** cuando el hueco supera 8 semanas.
2. **Referencia del filtro de régimen** = `ancla del mes × RATIO_FRESCO[tipo]` (estable) en vez de
   la mediana del mes.
3. **Segundo caché por EAN** `ean_<key>_v5.parquet`. Desde ahora **la metodología de frescos se
   itera post-caché: minutos, no 1h45m**. Ésta es la última relectura obligatoria.
4. **Clave del caché arreglada**: no cubría los `rk` ni `RATIO_FRESCO`, ambos filtros de lectura.
   Un ajuste de esos valores reusaba el caché viejo en silencio.

**Test**: `notebooks/test_encadenado_frescos.py` (ejecuta el código REAL extraído de gen_nb07.py).
Saltos sintéticos +170%/+149%/+235% → desaparecen; recupera 1,00%/semana con 0,0% de error. El
caso escaso (Palta, 2 EANs) destapó dos bugs propios ya corregidos: tramo de una sola semana
anclado al valor contaminado, y reseteo de nivel que rebaseaba el tramo anterior.

### ⚠️ QUÉ VERIFICAR EN LA PRÓXIMA CORRIDA
1. **Que el salto de 2026-05-07 desaparezca** (venía +4,07%). Mirar `Sem_Representativa`.
2. Líneas nuevas por pantalla: `Frescos encadenados por EAN: N de 59 tipos`, `mayor revisión de la
   serie`, `eslabones incompletos`, y `Cache por EAN actualizado`.
3. **Carré de cerdo y Lomo en `Panel_nacional`**: no puede volver a aparecer $40.000 plano.
4. **Ajo y Matambre**: Ajo venía con **82 semanas consecutivas con el mismo valor**; Matambre
   **+12% acumulado en 32 meses contra IPC +183%**. Con el encadenado deberían moverse. Si siguen
   congelados, el problema es de cobertura del tipo, no de régimen.
5. Los tipos que queden en la lista `sin encadenar` conservan el estimador viejo — revisar si
   alguno de ésos es de los que saltan.

### Pendientes que NO se tocaron
- **Fiambres y Quesos** (Mortadela ratio 1,94, Salame 1,98, Jamón 1,77) tenían la misma firma
  bimodal. **No** se les puso `rk` a propósito: el encadenado debería resolverlos solo. Verificar.
- Cosmético vivo: el rubro `'Limpieza '` con espacio final sigue en `cargar_canastas_v5.py`
  (aparece como rubro aparte en el print del loader de Popular/Media/Ejecutiva, no en las tablas).
- No publicar la apertura regional/provincial de Popular, Media ni Tecnológica.
- Espinaca (273 sucursales) y Palta (191) siguen por debajo de cualquier umbral razonable.

### Dato para no confundir
`Cobertura_frescos.precio_norm_med` es la mediana **entre variantes**, no el precio nacional del
tipo. No son comparables con `Panel_nacional`.

## 🟡 HANDOFF ANTERIOR [2026-09-07 · tarde] — nb07 v5.3 + canastas v5.2

**El usuario corrió v5.2 y trajo el Excel. El fix de frescos funcionó pero destapó dos
problemas nuevos, ya corregidos. FALTA LA CORRIDA DE VERIFICACIÓN DE v5.3.**

### Lo que confirmó la corrida de v5.2 (2026-08-27, 62,7 M de observaciones)
El filtro de régimen hizo lo suyo: **Papa $15.015 → $3.338/kg**, Ananá 11.213 → 3.805, Pepino
18.590 → 3.265, Durazno 10.905 → 4.055, Ajo 10.119 → 3.146, Mortadela 17.195 → 9.025.

### BUG-25 — el filtro de régimen elige la moda MAYORITARIA, y a veces la mayoría es basura
**Pan francés se fue a $550/kg** (venía de $4.981). Causa: una cadena de ~980 sucursales publica
`Pan Casero Blanco 1 Kg = $5,00`, `Pan Mignon 1 Kg = $40,00`, `Pan Francés Tira 1 Kg = $70,00`,
`Mignones 300 Gr = $150,83`. Son ~4.000 registros sucursal-EAN inválidos contra unos cientos de
precio real → la mediana nacional del tipo (la referencia del filtro) aterriza en el régimen
equivocado.

**Fix — banda de plausibilidad ANCLADA**, antes que todo lo demás:
`ANCLA_FRESCOS` = [Papa, Cebolla, Zapallo, Zanahoria, Tomate, Banana, Manzana, Naranja];
ancla = mediana de su $/kg en el mes; se descarta fuera de `[ancla*0.2, ancla*20]`.
Calibrado sobre 2026-08: ancla $3.165 → piso $633, techo $63.309. **Verificado en los datos**:
ninguna mediana de tipo legítimo cae fuera (más barata Mandarina $1.327, más cara Queso rallar
$39.735) y los 10 únicos EANs del universo por debajo de $600/kg quedan descartados (todos
erróneos: $5, $40, $70, $95, $129, $148 el kilo). El ancla se recalcula cada mes → sin umbrales
absolutos que envejezcan.
**Test end-to-end sintético con los dos casos reales: los 10 tipos recuperan su precio con <2%
de error**, incluido pan francés ($4.983 vs $5.000) pese a que la basura era mayoría.

También: se **revirtió `gmin=1000` en Espinaca y Acelga** (había dejado 13 y 10 EANs usables,
172 y 1.086 sucursales, y las volvió las series más ruidosas: Espinaca +146%, −62%, +75%
seguidas); se excluye la hoja lavada en bolsa por nombre. Pan francés excluye el sin-TACC
premium. Carne picada excluye tartare (daba $20.514/kg, más cara que el asado).

### El umbral relajado de Popular DESTRUYÓ el índice — corregido
Bajar Popular a ≥2 cadenas/≥600 suc para incluir marca propia **falló**: el percentil 10
aterriza siempre en la marca propia y la marca propia vive en UNA cadena. 11 de 60 productos de
Popular quedaron con ~550 sucursales, todos Carrefour. Con `FRAC_PRODUCTOS_MIN=0.8`:

| Canasta | Ítems <800 suc | Sucursales que cotizan |
|---|---:|---:|
| Popular | 18 de 60 | **85** (contra 1.969 en v4) |
| Media | 8 de 78 | 234 |
| Ejecutiva | 23 de 78 | 163 |
| Representativa | 2 de 78 | 2.209 |

**Fix**: todas las canastas de consumo a ≥4 cadenas/≥15 prov/≥800 suc, con piso absoluto
≥3/≥12/≥700 por debajo del cual la necesidad **se descarta**. Popular sale ahora de la marca más
barata con presencia nacional (Cañuelas, Casanto, Marolio, Dogui, Brahma, Tregar, Sedal).
**Costo casi nulo**: escalonamiento 2,27× → **2,21×**; cobertura mínima de un ítem 546 → **802
sucursales**; `confiable=False` 0 de 314.

### Dos bugs de unidades en el constructor
- `Algodón Estrella Clásico 75 Gr` × **80** = $111.470, el 43% de Femenina. La cantidad estaba
  en discos pero el producto se mide en gramos y no declara unidades → el motor tomó 80
  **paquetes**. Se agregó `u='pack'` (cantidad en paquetes, se ignora el conteo) y `u='un'`
  ahora **exige** que el envase declare unidades. Femenina volvió de $260.865 a **$139.737**.
- `Hamburguesas 4 Un 83 Gr` × 10 = $104.124 en Ejecutiva: gramaje leído como 83 g cuando son
  4×83 = 332. "N Un M Gr" es ambiguo → el candidato se descarta (criterio de nb06).

### v5.4 [2026-09-07 · noche] — OOM en Colab, corregido
El usuario corrió v5.3: el caché **se escribió bien** (`sem_80a9534a_v5.parquet`, 2h03m) y la
sesión murió por RAM **justo después**. La instancia era peor que las anteriores (292 s/it
contra 136 s/it, 2,15× más lenta).

Pico real, en el bloque posterior a la escritura del caché: se sostenían a la vez el panel
completo (~60 M filas, todas las columnas en dtype object), el mes en curso crudo, **una copia
innecesaria de ese mes** (`datos_ult_raw.copy()` — `_leer_mes` ya devuelve un frame nuevo) y
**una segunda copia entera del panel** dentro de `pd.concat([_cache] + [_actual])`.

Fixes (v5.4, todos **result-identical**, el caché sigue valiendo):
- `_colapsar`: se pasó de 5 copias encadenadas del panel de frescos a las imprescindibles; se
  descartan `ean_norm`/`precio` apenas se derivan `item`/`price`; la banda de plausibilidad se
  acumula sobre la MISMA máscara que el notna; `map` sobre las 59 medianas por tipo en vez de
  `transform`; `del` de temporales + `gc.collect()`. Pico medido −20%.
- Se eliminó el `.copy()` de `datos_ult_raw`.
- Se sueltan `_cache` y `_actual` ANTES del `concat`.

**Verificado con un test de identidad** (`test_identidad.py`): viejo y nuevo devuelven el mismo
DataFrame fila por fila sobre un panel sintético de 83k filas. Por eso el caché de 2 horas del
usuario sigue siendo válido y **no hay que rehacer la lectura**.

### v5.5 [2026-09-07 · noche] — auditoría de la corrida buena
La corrida de v5.4 salió completa (caché reusado, sin OOM). Chequeos pedidos: **pan francés
$3.457/kg** (era $550), banda global descartó **44.737 obs** con ancla $2.990, Popular pasó de
85 a **1.035 sucursales**. Pero el usuario reportó saltos y la auditoría encontró tres cosas.

**1. Las semanas que el usuario marca NO son las de los saltos.** Marcó 2026-04-30, 2025-04-10
y 2024-08-22; ahí las variaciones son +0,8%, −0,1% y +0,3%. Los saltos están en las semanas
SIGUIENTES (lee las etiquetas del eje x, que están espaciadas): 2026-05-07, 2025-05-08,
2024-09-12, 2026-06-04.

**2. Pan francés explicaba el 43% de toda la volatilidad del índice** (contrib_vol 5,05 de
11,66; desvío semanal propio 69,7%; 12 saltos >35%). Pesa 17,7 kg — la cantidad más grande de
la canasta, anclada a los 6.750 g/AE de la CBA. Su serie es **bimodal**: un cluster plano de
~55 de 139 semanas entre $500 y $650 que NUNCA inflaciona, y una serie legítima que sí (×2,66
entre 2024-01 y 2026-08, contra ×2,86 del ancla). La banda global no lo agarraba porque la
basura está a ratio 0,20-0,59 y el piso global quedaba en 0,38 — **sobrevivía por un 4%**, y el
tipo cambiaba de régimen EN EL CAMBIO DE MES (ratio clavado en 0,21 y de golpe 2,07).

**Fix v5.5 — banda de plausibilidad POR TIPO**, aplicada sobre el precio nacional **después del
caché** (a propósito: cambiar estos números NO obliga a releer el histórico). Cada tipo declara
su ratio esperado contra el ancla (`RATIO_FRESCO`, calibrado en el **q75** del ratio y no en la
mediana, porque en un tipo contaminado la mediana cae ENTRE los dos regímenes). Banda
asimétrica `[ratio/4, ratio*5]` — estricta abajo (relleno) y laxa arriba (estacionalidad
genuina de durazno/ciruela/uva). Más `PISO_RATIO_OVERRIDE = {'Pan francés': 0.65}`, que cae en
el hueco entre los dos modos. Descarta **88 de 8.201 semanas-tipo (1,1%)**: pan 63, espinaca 12,
limón 12, osobuco 1. Sin colateral.

Además: **el arrastre no puentea una celda rechazada**. Si lo hiciera, al reaparecer un precio
válido el índice compararía contra uno viejo arrastrado y publicaría de golpe toda la inflación
del hueco.

**Efecto medido sobre el panel real**: desvío de la variación semanal **3,17% → 2,17%**;
semanas con |var|>4% de 13 a 7; >8% de 7 a 3; máximo 16,9% → 12,1%.
2025-05-08 pasó de **−16,9% a +0,4%**; 2026-06-04 de **+12,5% a −0,9%**.

**3. Cobertura de sucursales por canasta (por mes)**: Popular tuvo **4 sucursales en 2026-03**
y 19 en 2026-04, saltando a ~1.000 en mayo. Media está clavada en **~270**. Ejecutiva ~1.210,
Representativa ~2.255. El índice NACIONAL no está contaminado (`sval` es el panel completo y el
precio nacional de cada ítem usa todas las sucursales que lo tienen), pero **las aperturas por
provincia/cadena/región de Popular y Media descansan en muy pocas sucursales** — el bloque de
fiabilidad regional ya lo delata (n_suc mediano 12 en Centro/Pampeana). Causa: con 58-76 EANs
específicos y `FRAC_PRODUCTOS_MIN=0.8`, pocas cadenas tienen el surtido completo. Es el costo
estructural del escalonamiento por marca.

**Falsa alarma aclarada**: el mensaje "(índice desde 2025-06-12)" pertenecía a **Tecnológica**,
no a Ejecutiva — se imprimía antes de la línea de su propia canasta. Corregido para que lleve
el nombre y vaya después.

**Cosmético corregido**: el rubro `'Limpieza '` con espacio al final aparecía como rubro aparte
en todas las tablas de composición.

### v5.6 [2026-09-07 · noche] — auditoría de la corrida de v5.5
v5.5 funcionó: 88 semanas-tipo descartadas, saltos de ítem 256→243, **desvío semanal del índice
1,28%** (Representativa) y los saltos que quedan son casi todos de principios de 2024, que son
inflación genuina (20% mensual en ene-abr 2024, o sea ~4,6% semanal). Aparece además el
ordenamiento de Engel esperado: **Popular 290 > Media 276 > Representativa 264 > Ejecutiva 250**
contra IPC 283.

Quedaba UN salto anómalo: **2026-05-07 (+5,4%)**. Diagnóstico:

**Es el rubro Carne, y es un cambio de régimen que dura 6 semanas y vuelve.** Seis cortes a la
vez: Bife de chorizo +153,9%, Carré de cerdo +118,1%, Nalga/Cuadril +68,5%, Vacío +51,8%,
Asado +50,3%, Suprema +39,8%. Se quedan en el nivel alto hasta el 2026-06-18 y bajan. El ancla
de verduras estaba plana. Carré oscila entre $15.951 y $30.848 en semanas consecutivas: **factor
1,93**, la firma clásica de dos regímenes. Y **110 de los 243 saltos >35% tienen factor entre
1,5× y 2,5×** — el `FRESCO_REGIMEN_K = 3.0` abre una ventana de 9× y no los separa.

**Causa material**: cada tipo de carne tiene un EAN barato de una cadena grande conviviendo con
un grupo caro de baja cobertura. Ejemplo Vacío: `Vacio 1 Kg` a **$8.490 en 983 sucursales**
contra `Vacío Novillito` $18.999, `Great Value` $26.565 y `Vacio Abc` $30.000, todos con ~91
sucursales. La mediana nacional salta según cuál domine.

**BUG de regex encontrado**: en Carré de cerdo el patrón era `cerdo.*carr[eé]`, que matchea
"Chorizo Puro Cerdo Bombón **CARRE**four" — el fragmento de Carrefour no tenía límite de
palabra. Entraban 4 productos con 418 sucursales-EAN, **incluido un snack para perros de orejas
de cerdo**. Como Carré tiene solo 4 candidatos legítimos, esos chorizos lo dominaban.

**Fixes v5.6**: (a) regex de Carré corregido con `\bcarr[eé]\b` en las tres alternativas + exc
`chorizo|carrefour|snack|perro|mascota`; (b) **`rk` por tipo** (campo nuevo en TIPOS_FRESCOS):
K=2,0 en los 17 cortes de Carne/Cerdo/Pollo, porque dentro de UN MES el mismo corte no varía 2×.
**⚠️ Estos dos SÍ invalidan el caché** (tocan el universo de EANs y el filtro de lectura).

**Descartado tras medirlo**: probé una banda de plausibilidad para EMPAQUETADOS (mediana móvil
centrada ±8 semanas). Hay contaminación real —Desodorante Rexona va de $450 a $4.948 (11×) con
9 saltos, Arroz Doble Carolina 7×, Raid 10,7×; **102 de las 243 alertas son empaquetados en 64
EANs**— pero el filtro corta solo **17 celdas de 37.017 (0,05%)** y **no mueve el índice**
(desvío 2,32% → 2,32%): los bloques contaminados son largos y la mediana móvil los sigue.
Se deja documentado y visible en `Alertas_precio_item`, sin filtro que no cambia nada.

### Constructor v5.3 [2026-09-07 · noche] — cobertura dentro del tier
Implementado el punto 2 de los pendientes. `elegir()` ahora trata el tier como una **ventana de
percentil** (`TIER_VENTANA = 0.12`) y dentro de ella elige el producto de **mayor cobertura**,
en vez del más cercano al percentil. Motivo: nb07 solo cotiza una sucursal que tenga ≥80% de los
ítems, así que un pick de baja cobertura arrastra a toda la canasta.

Medido contra la selección anterior (mismo universo 2026-08):

| Canasta | Sucursales (mediana) | Ítems con <1.200 suc |
|---|---:|---:|
| Popular | 1.676 → **2.265** | 10 → 4 |
| Media | 1.835 → **2.320** | 17 → 6 |
| Ejecutiva | 1.884 → **2.054** | 13 → 8 |

Cobertura total 593.642 → **644.627** sucursales-ítem (+8,6%). **Escalonamiento 2,21× → 2,18×**
(costo casi nulo), 0 violaciones de monotonicidad, 0 picks fuera de cobertura. Cambiaron 107 de
314 ítems, con sustituciones sensatas dentro del mismo tier: Cynar → Fernet Branca, Krachitos →
Lays, Cada Día → Hellmann's, Dada Art → Portillo.

**El loader `cargar_canastas_v5.py` fue regenerado** (siguen siendo 287 EANs, pero 107 cambiaron).

> Nota operativa: el Excel `canasta_representativa_2026-08.xlsx` ya no estaba en Downloads, así
> que se reconstruyó la hoja `Productos unicos` desde el parquet cacheado en el scratchpad. Para
> recalibrar en el futuro hace falta el Excel real de nb01.

### ⚠️ PENDIENTE tras v5.6 + constructor v5.3
1. **Una corrida completa más (~1-2 h de relectura)**: el regex de Carré y los `rk` son
   filtros de lectura. Verificar que el salto de 2026-05-07 desaparece y que los cortes de carne
   dejan de oscilar (mirar Carré de cerdo y Vacío en `Panel_nacional`).
2. **Cobertura de Media (~264 sucursales)** y de Popular en 2026-03/04 (4 y 19). Solución
   propuesta y NO implementada: que `elegir()` en el constructor tome, dentro de una ventana
   alrededor del percentil objetivo, el producto con MAYOR cobertura en vez del más cercano al
   percentil. Sube la cobertura sin mover casi el escalonamiento.
3. No publicar la apertura regional/provincial de Popular, Media ni Tecnológica.

### ⚠️ PENDIENTE ANTERIOR tras v5.5
1. **Correr nb07** (reusa el caché, son minutos). Verificar: desvío semanal del índice, la línea
   nueva "Plausibilidad por tipo: N semanas-tipo descartadas", y `Alertas_precio_item`.
2. **El salto de 2026-05-07 (+12,1%) NO está resuelto**: es el rubro **Carne** entero. Ese día
   Nalga/Cuadril +68,5%, Bife de chorizo +153,9%, Carré de cerdo +118,1%, Vacío +51,8%, Asado
   +50,3%, Suprema +39,8% — seis tipos a la vez, con el ancla de verduras plana (2.444 → 2.425).
   Eso no es repricing: es un evento de composición en Carnicería, y cae en un cambio de mes,
   lo que apunta al filtro de régimen mensual eligiendo otro conjunto de variantes. **Es lo
   próximo a investigar.**
3. **Cobertura de Media (~270 sucursales)**: conviene que el constructor prefiera, dentro de una
   ventana alrededor del percentil objetivo, el producto con MAYOR cobertura, en vez de el más
   cercano al percentil. Sube la cobertura sin mover casi el escalonamiento.
4. Espinaca (273 sucursales) y Palta (191) siguen por debajo de cualquier umbral razonable.

### ⚠️ PENDIENTE ANTERIOR: la corrida de verificación de v5.3/v5.4
1. Regenerar el Excel con `cargar_canastas_v5.py` (287 EANs) y correr nb07.
   **Vuelve a releer el histórico (~58 min)**: la banda de plausibilidad cambia la clave del
   caché. Es inevitable, el filtro corre antes de colapsar los frescos a tipo.
2. **Verificar en el reporte**: (a) `Pan francés` en `Cobertura_frescos` — tiene que dar del
   orden de $4.000-7.000/kg, NO $550 ni $10.000; (b) la línea nueva "Plausibilidad frescos:
   N observaciones fuera de la banda"; (c) `n_suc` de Popular/Media/Ejecutiva — tienen que
   volver al orden de 1.500-2.200, no 85/234/163; (d) `Alertas_precio_item` — venían 27 saltos
   en el último trimestre, deberían bajar bastante.
3. Si Espinaca sigue saltando, el problema es de cobertura (172 sucursales), no de régimen:
   conviene bajarle el peso en `PESOS_FRESCOS` o sacarla.

### 🟡 Defecto abierto: Tecnológica
Las 5 regiones informan el MISMO valor: una sola cadena (ChangoMas/Mi ChangoMas), 97-102
sucursales. **No publicar su apertura regional/provincial.**

---

## 🟡 HANDOFF ANTERIOR [2026-09-07 · mañana] — nb07 v5.2 + canastas v5

> ⚠️ **SUPERADO por el handoff de arriba.** Sigue vigente todo el diagnóstico de BUG-24 y del
> rediseño de canastas; lo que cambió es la banda de plausibilidad y los umbrales de cobertura.

**Lo que se hizo en esta sesión** (a partir de la corrida real 2026-08-27 que trajo el usuario,
más `trazabilidad_candidatos_2026-08.xlsx` y `canasta_representativa_2026-08.xlsx`).

### 1. BUG-24 — los saltos de la serie NO eran inflación
El usuario reportó saltos después del 2026-04-30 y del 2026-07-16. Descomponiendo por rubro:
casi todo era **Verduras**, y dentro de Verduras un solo ítem, **Papa**, oscilando entre dos
regímenes: `2.318 → 14.714 → 2.561 → 14.855` (×6,8). El nivel de agosto lo delataba solo:
Papa $15.015/kg contra Cebolla $2.688/kg. Igual en Espinaca (×7,6), Ananá (×6,4), Pepino (×5,9).

**Causa (tres capas)**: (a) el "tipo" fresco mezcla bienes distintos — espinaca suelta
$2.171/kg contra espinaca lavada en bolsa de 300 gr $21.633/kg, diferencia real pero
promediada; (b) **el filtro intra-sucursal `[med/2,5, med×2,5]` se queda con el régimen CARO**
sobre una distribución bimodal: con `{2.100, 15.000}` la mediana da 8.550, la banda queda
`[3.420, 21.375]` y descarta el correcto — con empate gana siempre el caro, sesgo sistemático
al alza; (c) errores de carga que sobreviven (`Papa Negra Sc 1 Kg` a **$95 en 983 sucursales**)
y los 27.287 EANs del maestro SEPA que entran con `categoria=''` y **saltean el filtro de
categoría por completo**.

**Fix**: `FRESCO_REGIMEN_K = 3.0` — referencia nacional del tipo por MES, aplicada ANTES del
filtro intra-sucursal. Más `gmin=1000` en Papa/Lechuga/Acelga/Espinaca (NO en Frutilla ni
Choclo: se venden en bandeja). Validado con panel sintético de 1.900 sucursales:
**+538,4% sin el fix → −1,5% con el fix**; el +538 sintético reproduce el +535 real.
**⚠️ Cambia la clave del caché → la próxima corrida relee todo el histórico (~57 min).**

### 2. Tripwire `Alertas_precio_item` (hoja nueva)
`ALERTA_SALTO_ITEM = 0.35`: todo salto semanal >35% del precio nacional de un ítem, con precio
antes/después y en qué canastas está. Sale también en el REPORTE PARA CLAUDE. Probado con
panel sintético. **Revisarla antes de publicar el informe.**

### 3. Canastas v5 — eran la misma canasta a distinta escala
El usuario reportó que las canastas se movían casi idénticas. Era literal: medido en **gasto**,
Media compartía el **100,0%** con Representativa (estaba contenida), 82,6% con Ejecutiva, y el
**91%** de los tipos frescos de Popular eran los de Ejecutiva. Las correlaciones de 0,96 no
eran un hallazgo sino una identidad contable.

**Decisiones del usuario** (vía AskUserQuestion): escalonar por **marca + composición**; hogar
de referencia **tipo 2 INDEC** (3,09 adultos equivalentes). Me dejó elegir las otras dos:
umbral de cobertura **por canasta con bandera de fiabilidad** (Popular ≥2 cadenas/≥10 prov/≥600
suc) y pesos por **estructura ENGHo publicada + ancla CBA** para las cantidades físicas.

**Nuevo constructor reproducible**: `docs/canastas_alternativas/construir_canastas_v5.py`.
Se corre LOCAL: `python construir_canastas_v5.py --excel ruta/canasta_representativa_YYYY-MM.xlsx`.
Escribe `cargar_canastas_v5.py` (loader de Colab), `canastas_v5_detalle.csv` (auditoría: por qué
se eligió cada producto) y `frescos_v5_qty.txt` (tuplas para `TIPOS_FRESCOS`).

Tres ideas: (a) **necesidades, no productos** — cada estrato elige su versión, tier por
percentil del precio **por unidad comparable**; (b) **cantidades físicas, no unidades** — v4
contaba igual 900 ml que 1,5 L; (c) **ancla CBA INDEC hogar tipo 2** — reveló que pan estaba en
8 kg/mes contra **20,9** de la CBA y papa en 8 contra **20,1**.

Resultados: solapamiento de EANs entre estratos **≤6,4%** (era 32-100% del gasto);
escalonamiento Ejecutiva/Popular **2,27×** en precio unitario (mediana); **0 violaciones** de
monotonicidad en 78 necesidades; 4 de 322 picks marcados `confiable=False`; 5 necesidades sin
escalón real en el mercado (Agua mineral, Algodón, Salchichas, Tapas de empanada, Té).

**Fuente CBA**: INDEC, *Canasta básica alimentaria y canasta básica total. Preguntas
frecuentes*, Notas al pie N.º 3, junio 2020 — cuadro de composición para el adulto equivalente
(p. 13) y hogar de 4 integrantes = 3,09 AE (p. 9). La tabla está transcripta en `CBA_AE` dentro
del constructor.

### ⚠️ Expectativa que hay que sostener con el usuario
El escalonamiento por marca separa los **niveles**, no las **tasas de inflación**: dentro de
una necesidad las marcas se mueven casi en paralelo (aceite girasol 900 ml ago-2026: Día
$3.645 · Cañuelas $4.115 · Cocinero $4.339 · Natura $4.637). La diferencia de inflación entre
estratos viene de la **composición entre rubros** (Engel), que v5 acentúa. Ya se veía en v4:
Popular +186,5% contra Media +171,8% (2024-01→2026-08), porque pesa más Carne y Verduras.

### 🟡 Defecto abierto: Tecnológica
Las 5 regiones informan el MISMO valor ($5.853.138): 97 sucursales de una sola cadena
(ChangoMas/Mi ChangoMas). **No publicar su apertura regional/provincial.**

### Pendientes inmediatos
1. **El usuario tiene que**: (a) correr `construir_canastas_v5.py` no hace falta — ya está
   generado contra 2026-08; (b) pegar `cargar_canastas_v5.py` en Colab, subir el Excel, bajar
   el `*_con_canastas.xlsx` y dejarlo en Drive `carga/output_canasta/`; (c) correr nb07
   (~57 min de relectura por el cambio de clave de caché).
2. **Al volver**: pedir el REPORTE PARA CLAUDE y la hoja **`Alertas_precio_item`**. Verificar
   que Papa quedó estable (~$2.100-3.000/kg, no $15.000) y que los saltos de mayo y julio
   desaparecieron. Verificar también `Cobertura_emp` y `Cobertura_frescos` (el `gmin=1000` puede
   haber bajado cobertura en Lechuga/Acelga/Espinaca).
3. **Si algún tipo fresco pierde cobertura**, bajarle el `gmin` y afinar el `exc` en vez de
   subir `FRESCO_REGIMEN_K`.
4. **Seguridad**: rotar el PAT de GitHub (expuesto en sesiones jun/jul, nunca hizo falta usarlo).

---

## 🟡 HANDOFF ANTERIOR [2026-09-04] — nb07 v5.1, motor del informe semanal

> ⚠️ **SUPERADO por el handoff [2026-09-07] de arriba.** Sigue vigente todo lo metodológico
> (índice encadenado, nacional ponderado por población, robustez provincial); lo que cambió es
> el filtro de frescos y la composición de las canastas.

**Foco actual del proyecto**: el **notebook 07** es el que alimenta el **informe semanal** que
redacta el equipo de economistas. Todo lo demás (nb01–nb06) está estable y sin cambios.

### Qué es nb07 hoy
Costo de **6 canastas** vs IPC, desagregado por rubro / provincia / región / cadena.
- **Semana que cierra el JUEVES** (ventana viernes→jueves, etiquetada por fecha de cierre:
  `2026-09-03`). Config: `DIA_CIERRE_SEMANA` (3=jueves, 4=viernes). *nb02/nb06 siguen en ISO.*
- **6 canastas** en la hoja `Productos unicos` (**no** confundir con las de la hoja `Selección`,
  que son las de nb02):

| Col | Canasta | Emp. | Frescos | Total |
|---|---|---:|---:|---:|
| `cantidad_01` | Popular | 66 | 34 | 100 |
| `cantidad_02` | Media | 100 | 58 | 158 |
| `cantidad_03` | Ejecutiva | 104 | 56 | 160 |
| `cantidad_04` | Tecnológica | 14 | — | 14 |
| `cantidad_05` | Representativa | 108 | 59 | 167 |
| `cantidad_06` | Femenina | 16 | — | 16 |

**196 EANs empaquetados únicos** + **59 tipos de frescos**.

### Metodología clave (por qué está así)
Diagnóstico previo sobre el Excel de la corrida 2026-W36 (todo verificado en los datos):
- Los saltos de la serie (2026-W07 +24%, W31 −21%) eran **el rubro Carne**: cambio del set de
  variantes, no inflación.
- El "despegue" inicial era **entrada tardía de ítems** (un ítem sin precio aportaba $0 y al
  aparecer generaba un salto de nivel).
- El "nacional" **era el precio de DIA** (42% de las sucursales, precios uniformes).
- El IPC "recto" del gráfico **no es un bug**: son los índices INDEC reales, lineales a esa escala.

Soluciones v5 (detalle en METODOLOGIA §10.7):
1. **Índice encadenado de muestra apareada** (solo ítems presentes en ambas semanas) + **nivel**
   anclado en la semana con cobertura ≥95% y retropolado.
2. **Nacional ponderado por población provincial** (`AGG_NACIONAL='poblacion'`).
3. **Arrastre** del último precio hasta 8 semanas (`MAX_SEMANAS_ARRASTRE`); más allá → alerta.
4. **Filtro de outliers intra-tipo** en frescos: `[med/2.5, med×2.5]` por sucursal-semana
   (`FRESCO_OUTLIER_K`). Defensa contra gramajes mal cargados.
5. **Provincia/región controlando por cadena** (`idx_vs_nacional`, 100 = nacional).
6. `FRAC_PRODUCTOS_MIN = 0.8` (antes 0.5, que sobre-imputaba).

### v5.1 — lo que salió de la primera corrida real (METODOLOGIA §10.8)
La v5 corrió el 2026-09-04 y bajó los saltos de ±24% a ±12%, pero quedaban cuatro. Causa:
**el ruido de las provincias chicas entraba al nacional con todo su peso poblacional**. La
volatilidad escala con 1/√n: **2,3%** en Centro/Pampeana (1.423 suc) contra **12,0%** en
Patagonia (38). En el salto del 2025-06-12, Centro/Pampeana subió 1,6% y Patagonia **113%**,
volviendo la semana siguiente. Es decir: el fix de v5 (dejar de estar dominados por DIA) trajo
este efecto lateral.

| Parámetro nuevo | Valor | Qué hace |
|---|---|---|
| `MIN_SUC_PROV_ITEM` | 3 | Sucursales mínimas para que una provincia entre al nacional de un ítem-semana |
| `PROV_OUTLIER_K` | 2.5 | Winsoriza las medianas provinciales contra la mediana entre provincias |
| `COBERTURA_MIN_INDICE` | 0.80 | El índice arranca cuando la canasta tiene ≥80% de sus ítems |

Además: **descarte de la semana incompleta** (`FECHA_MAX_DATOS`; el SEPA llegaba al 31/08 y la
semana cerraba el 03/09 con 4 de 7 días) y **detección centavos/pesos medida solo sobre
empaquetados** (bug latente: con ~10.500 frescos cotizando por kilo la mediana global quedaba
pegada al umbral de 10.000, y un falso positivo habría dividido un mes entero por 100).

**Frescos depurados**: Bondiola mezclaba la fresca con la **curada** (fiambre, ~2× precio)
144→101 EANs; Espinaca sin ensaladas listas 27→21; Choclo 25→24; Pan francés 170→167.

**Nuevas hojas**: `Panel_nacional` (precio nacional de cada ítem por semana — para ir directo al
ítem que causó un salto) y bloque de fiabilidad regional en el reporte.

**Lo que NO se tocó**: los movimientos de Carne de 2026-03-26 (+11%) y 2026-06-18 (−8%) aparecen
también en Centro/Pampeana con 1.700 sucursales → son repricings reales, no ruido.

**Bugs corregidos**: normalización de provincia insensible a mayúsculas/acentos (`San juan`
caía en región `Otras`); `n_sucursales` ahora cuenta la terna `id_comercio|id_bandera|id_sucursal`.

### Flujo de trabajo semanal
1. Loader `docs/canastas_alternativas/cargar_canastas_v4.py` en Colab → subir el Excel →
   descargar `*_con_canastas.xlsx` → subirlo a Drive `carga/output_canasta/` como
   `canasta_representativa_<periodo>.xlsx`. **Dejar UN SOLO archivo** con ese patrón: nb07 toma
   el de nombre más alto (`sorted(..., reverse=True)[0]`).
2. Correr nb07. Caché `sem_*_v5.parquet` (la clave incluye EANs + día de cierre + `FRESCO_OUTLIER_K`;
   cambiar cualquiera fuerza relectura completa, ~50-60 min).
3. Revisar `Alertas_reemplazo` → si un ítem lleva >8 semanas sin dato, buscar sustituto en
   `Productos unicos` y editar el diccionario `CANTIDADES` del loader.

### ⚠️ Repositorio público vs privado
Los notebooks bajan los maestros de `raw.githubusercontent.com`. **Con el repo privado eso da 404**
y falla la carga en nb02/04/05/06/07 (además de romper los badges de Colab).
`leer_maestro()` ahora busca: `./data` → **Drive (`SEPA_DIR`)** → caché → GitHub. Si se vuelve a
poner privado, copiar `maestro_sucursales_completo.xlsx` y `Maestro de Productos Interno.xlsx`
de `data/` a `carga/` en el Drive, y autorizar Colab (`Abrir notebook → GitHub → incluir repos privados`).
**A 2026-09-04 el repo está público.**

### Pendientes inmediatos
1. **Corrida de nb07 v5.1**. La v5 ya corrió (2026-09-04) y se diagnosticaron sus saltos: el
   ruido de provincias chicas entraba al nacional con todo su peso poblacional. v5.1 lo corrige
   (`MIN_SUC_PROV_ITEM=3`, winsorización provincial, cobertura mínima del índice, descarte de la
   semana incompleta). **Falta validar en datos reales que los saltos de 2025-06-12 (Frutas) y
   2025-12-04 desaparecieron.** Usar la hoja nueva `Panel_nacional` para ir directo al ítem si
   queda alguno.
2. **Cobertura de frescos ya validada** contra datos reales (59/59 tipos con datos, 0 alertas de
   reemplazo, 0 empaquetados sin datos). Se depuró Bondiola (mezclaba curada), Espinaca, Choclo
   y Pan francés.
3. **Seguridad**: rotar el PAT de GitHub (expuesto en sesiones jun/jul; nunca hizo falta usarlo).

### Validación hecha (2026-09-04)
- nb07 corrido **end-to-end contra dataset SEPA sintético**: **16/16 celdas OK**. Verificado
  explícitamente que el filtro de outliers descarta una variante plantada a 15× el precio, y que
  `Presencia_items` detecta un producto que entra recién en el 3er mes.
- Loader v4: **196/196 EANs matchean** contra la hoja real; cargado en el Excel del Drive con
  **0 diferencias** en las 196×6 celdas.

---

## 🔵 EN CURSO [2026-08-27]: MAESTRO COMPLETO desde SEPA crudo (para capturar TODOS los celíacos)

**Problema detectado**: DIA (1038 sucursales, la más grande) daba brecha nula porque sus EANs celíacos (p.ej. "Spaghetti maíz sin TACC Wakas 400g") **no están en el Maestro interno** (176k, curado/incompleto), y nuestras listas sin-TACC son un **subconjunto** (~78 de ~299 GF del Maestro). El `productos.csv` crudo del SEPA SÍ trae `productos_descripcion/marca/presentacion` (verificado en el anexo oficial `anexo_6201340_2.pdf`), pero el consolidado `*_COMPLETO.csv.gz` (que arma el usuario con `03_consolidacion_ultimo_mes.py`, LOCAL en Windows) solo guardaba EAN+precios.

**✅ PASO 1 HECHO [2026-08-27]**: `03_consolidacion_ultimo_mes.py` ahora **también arma `maestro_sepa_completo.csv.gz`** (EAN→descripcion/marca/cantidad/unidad de TODO lo que se vende ese mes; columnas con los mismos nombres que el Maestro interno). Unit-test OK (captura el Wakas 400g). **OJO: el `.ipynb` de nb03 NO está sincronizado** (el usuario corre el `.py`; si usa el `.ipynb`, sincronizar celdas 3-4). El usuario baja el SEPA diario de datos.produccion.gob.ar y consolida el último mes; julio=oficial, agosto=propio.

**✅ PASO 2 HECHO [2026-08-27] (nb06)** — validado contra los maestros reales:
- **CELDA 3**: carga `maestro_sepa_completo.csv.gz` desde `Path(SEPA_DIR)` (Drive carga/) y lo **fusiona** con el interno (solo agrega EANs nuevos) → 176.702 + 27.287 = **203.989 EANs**. **Gramos robustos**: del campo presentación Y, si no da (DIA reporta "1 UNI" con los gramos en el TEXTO "400 GR"), **parseados de la descripción** con `_RE_GR`/`_gramos_desc`.
- **CELDA 1**: nuevo `SIN_TACC_REGLA` = {tipo: (kw_incluir, kw_excluir)} (reglas afinadas contra datos reales: fideos por forma; dulces sabores dulces − salados; saladas cracker/tostada/arroz − quesos/ensaladas; pan rallado/rebozador − coco).
- **CELDA 4**: sin-TACC = lista curada **∪** `_sin_por_regla` (EANs del maestro con "sin tacc/gluten" + kw del tipo). **OJO bug corregido**: `'X' in dir()` NO sirve dentro de una función (scope local) → usar `globals().get(...)`.
- Resultado: sin-TACC 78→~290 (Fideos 69, Dulces 152, Saladas 46, Pan rallado 29); config 108→**319 EANs**; DIA capturado (SPAGHETTI/PENNE/FUSILLI SIN GLUTEN con gramos 400/300). Test sintético OK.
- **✅ CORRIDO [2026-08-27] — éxito + fix de falsos positivos**. 1er run con name-based: cobertura ambos lados saltó (Dulces 1001→2534, Saladas 2319→2516), mapa 1377→2410 sucs / 19 cadenas (DIA capturado). PERO la regla de **dulces metió falsos positivos de ALTA cobertura**: "Mermelada Naranja Arcor" (ns=1181), "Yerba Mate Naranja" (ns=494), "Caramelos Frutilla Día" (ns=967), tabletas/bocaditos de chocolate — porque los sabores sueltos ('naranja','frutilla','chocolate') matcheaban bebidas/dulces no-galletita. El filtro de plausibilidad sacó los extremos (bebidas lácteas, alfajor, pimentón) pero no estos. → **dulces +97% y canasta ~148% del 1er run están CONTAMINADOS, no usar**. **✅ FIX [2026-08-27]**: la regla de dulces ahora **REQUIERE sustantivo de galletita** (galletit|galleta|biscuit|bizcoch|oblea|scon|pepa|magdalena|masita|vainilla|marmolad|…) + exclusiones ampliadas (yerba|mate|mermelada|caramelo|tableta|bocadito|bombon|jugo|bebida|agua|cacao|helado|alfajor|…). Validado: dulces 152→84 candidatos, 0 sospechosos; config 319→**250 EANs limpios**. Fideos/saladas/pan rallado ya estaban limpios (verificado en Detalle real). **✅ RE-CORRIDO Y LIMPIO [2026-08-27] — BASE CERRADA.** Config 250 EANs, cache `brecha_dia_a027dc57_v2`. Dulces 0 falsos positivos (verificado en Detalle). **NÚMEROS DEFINITIVOS (mediana, $/100g)**: dulces **+147,6%** · pan rallado +187,9% · saladas +190,8% · fideos +239,1% (rango coherente). Cobertura ambos lados: Fideos 2460 · **Dulces 2525** · Saladas 2516 · Pan rallado 792. Canasta +176% (ago), serie plana +6,3pp. Mapa: **19 cadenas, DIA 1001 sucursales** (la más grande) + Mariano Max. Filtro sacó solo 4 EANs (2 Matarazzo mal etiquetados + Smams error + 1 Schar). Detalle en `docs/BRECHA_CELIACA.md §12`. **➡️ MEDICIÓN/DATOS CERRADOS A NIVEL PAPER — LISTO PARA LA HEDÓNICA §3.9** (determinantes: tiempo/concentración/HHI/geografía/cadena con EF).

---

## 🟡 HANDOFF ANTERIOR [2026-08-22]

**Ahora hay 6 herramientas (nb01–nb06).** Se agregó **Notebook 06 — Brecha celíaca (TACC vs sin-TACC)**. Método VIGENTE (evolucionó en 4 runs reales, ver sección "Notebook 06"): **brecha INTRA-SUPERMERCADO por (sucursal, MES)** — en cada super, por tipo, mediana $/100g de los candidatos que tuvo ese mes; brecha del tipo dentro del super; se promedia entre supers (por provincia/cadena/zona). Output clave = **brecha POR TIPO** (`Brecha_tipo`), granularidad mensual. Hallazgo (real): la prima celíaca sobre productos TACC-sustituibles es **grande** ($/100g), muy por encima del ~9% de la canasta completa (que "maquilla" con productos naturalmente sin gluten). **✅ EANs TACC CURADOS [2026-08-25]**: se reemplazaron los EANs TACC de nicho por los de **alta cobertura** de `canasta_representativa_2026-07.xlsx` (hoja `Candidatos`, ~1900-2500 sucursales) — Fideos: Lucchetti/Matarazzo/Favorita 500g; Galletitas dulces: 9deOro/Don Satur/Chocolinas/Bagley/Sonrisas/Maná; Galletitas saladas: 9deOro/Don Satur/Traviata/Tosti/Hogareñas; Pan rallado: Preferido/Mamá Cocina/Lucchetti/Pureza/Favorita. Se excluyeron premium/snacks que inflan `tacc_100`. **✅ RUN REAL OK [2026-08-25, julio 2026]** (tras el fix de RAM, sin OOM): 1,426,879 obs suc×EAN×mes, 47/55 EANs con datos, 2,742 sucursales, 31 meses (2024-01→2026-07). **Brecha POR TIPO ($/100g, intra-super)**: Galletitas dulces +138.5% (tacc 923.8→sin 2129.8, n=767) · Fideos secos +269.8% (280→962, n=561) · Galletitas saladas +302.1% (568.8→2200, n=520) · Pan rallado +361.5% (307.9→1387.3, n=119). **Canasta acotada mensual**: +240.6% (jul-2026), subiendo desde +111.2% (ene-2024) → +129 pp. Prov MENOR: Formosa +169% / MAYOR: Misiones +270%. Cadena atípica: **Carrefour Express +21%** (efecto composición: mix de tipos con ambos lados). **Cobertura ambos lados**: Fideos 963 · Dulces 936 · Saladas 621 · Pan rallado **119 (bajo, limitante sin-TACC)**. **Ajuste fino pendiente (opcional, cuesta otro re-read)**: 2 EANs sin presentación en el Maestro entran sin normalizar ($/paquete): `7790040133471` (Sonrisas, TACC dulces) y `7798079230062` (sin-TACC dulces) → distorsionan Galletitas dulces; quitarlos subiría algo esa brecha. El lado sin-TACC sigue siendo el limitante intrínseco de cobertura. **🎓 ESTE PIPELINE ES LA BASE DE UN PAPER ACADÉMICO** sobre la brecha celíaca y sus determinantes (tiempo, concentración de mercado, geografía, cadena). El usuario pidió **dejarlo así por ahora** pero con **rigor científico**; la metodología se revisará más adelante. Agenda metodológica (amenazas a la validez: matching TACC↔sin-TACC, efecto tamaño de envase, sesgo de selección de sucursales, efecto composición entre cadenas, HHI, panel temporal) documentada en `docs/BRECHA_CELIACA.md` §13. **📐 DEFINICIÓN FORMAL DEL ESTIMADOR ACORDADA [2026-08-27]** en `docs/BRECHA_CELIACA.md` §3 (reescrito): brecha del lado = **opción MÁS BARATA disponible (mínimo robusto, banda [med/4, med×4])**, **intra-sucursal**, **por tipo**, en **$/100g**; matching **flexible a nivel de tipo** (cada sucursal usa los candidatos que stockea, NO el mismo EAN), con **efectos fijos de producto/marca** en la etapa econométrica para neutralizar la composición del surtido; **mediana como chequeo de robustez**; canasta ponderada = secundaria (pesos ilustrativos). **✅ ESTIMADOR DEFINIDO [2026-08-27]**: primario = **MEDIANA $/100g de los candidatos presentes**, intra-super por tipo. Se probó el **mínimo ("más barato")** y se DESCARTÓ como primario: sesga la brecha al alza porque el lado TACC tiene muchos más candidatos por sucursal que el sin-TACC (Fideos 7,7 vs 1,2; el mín de más tiros baja más → E[mín] decrece con n). Evidencia: la brecha con mín se dispara donde la asimetría es mayor (Fideos mín +426% vs mediana +270%). El mín queda como columna ilustrativa `brecha_min_ilustr`. También se **excluyen EANs sin gramos** (filtro por `grams`, cache-preserving) → corrigió dulces (mediana 140%→**79%**). Código: `gen_nb06.py` CELDA 7 (`_min_robusto` solo para la col ilustrativa). **Números defendibles (mediana limpia, ago-2026)**: **dulces +79% · fideos +270% · saladas +306% · pan rallado +362%**. **⚠️ Serie temporal RUIDOSA y NO monótona** (panel no balanceado). **🔧 EN CURSO: CURACIÓN DE LISTAS DE EANs** (el usuario quiere elegir bien los productos comparables). Hallazgos de la tabla de cobertura (Detalle_producto ago-2026): (1) **Pan rallado sin-TACC = 0 sucursales** en ago → tipo casi inusable, falta sin-TACC real o se cae; (2) **Galletitas dulces TACC heterogéneo**: Maná vainilla $2607/100g (131g, premium) desentona vs bizcochos ~$700 → sacar; sin-TACC tiene un EAN muerto (ns=4, `7798082000317`); (3) Fideos y saladas son los más limpios/like-for-like; (4) sin-TACC son envases chicos (44-120g) vs TACC 200-540g → **efecto tamaño de envase** (parte de la brecha es envase, no gluten). **✅ CURACIÓN APLICADA [2026-08-27], cache-preserving**: se agregó `EANS_EXCLUIR` en CELDA 1 (filtrado en CELDA 7 → NO cambia el hash) con `7790040137844` (Maná vainilla dulces TACC, envase premium $2607/100g outlier). Criterio: se cura solo el lado **TACC** (cobertura de sobra); el sin-TACC NO se poda (cobertura escasa que varía mes a mes). Fideos/saladas/pan rallado quedan como están. **✅ MAESTRO RECIBIDO Y sin-TACC AMPLIADO [2026-08-27]**: el usuario pasó `data/Maestro de Productos Interno.xlsx` (176.702 EANs). Se buscaron los "sin TACC/gluten" por tipo y se **ampliaron las 4 listas sin-TACC** con marcas mainstream + marca blanca de cadena: **Fideos 8→21** (Matarazzo/Gallo GF, Blue Patna, Grandiet, Yuka), **Dulces →23** (línea completa Santa María 200g, Natuzen, Smams, Arrozen), **Saladas 7→20** (Tía Maruca, Carrefour, Granix, Crisppino, Shiva), **Pan rallado 7→20** (Carrefour marca blanca, Preferido, Santa María, Natuzen — antes nicho ~0 cob.). El Maestro NO trae cobertura → cuáles pegan lo revela la corrida (la mediana usa solo los presentes). **✅ RUN CON LISTAS AMPLIADAS OK [2026-08-27, ago-2026]** (nuevo hash `brecha_dia_1dd7cf6c_v2.parquet`, 1.816.833 obs, 93/108 EANs con datos). **ÉXITO ROTUNDO en cobertura** (ambos lados): Fideos 963→**2.458** · Dulces 936→**1.001** · Saladas 621→**2.319** · **Pan rallado 119→792** (rescatado). Sucursales con ≥1 par: 1.337→**2.532 de 2.742**. **Brecha por tipo (mediana, limpia)**: **dulces +89% · fideos +173% · saladas +188% · pan rallado +194%**. **Las brechas BAJARON** respecto de antes (fideos 270→173, saladas 302→188, pan 362→194) porque al sumar sin-TACC mainstream/marca-blanca (más baratos) el precio sin-TACC representativo cae → la brecha anterior estaba **sesgada al alza por usar solo nicho caro**. min≈mediana ahora (robusto). Canasta ago-26 +178% (desde +102% ene-24). Pegaron: Fideos=Matarazzo GF; Dulces=Santa María 200g; Pan rallado=Preferido+Carrefour marca blanca 350g. **Efecto envase** sigue (saladas sin-TACC 50-130g). Números en `docs/BRECHA_CELIACA.md §12`. **➡️ BASE EMPÍRICA SÓLIDA.** **✅ REVISIÓN EXHAUSTIVA NIVEL-PAPER [2026-08-27]** de cómo se eligen los productos por sucursal: (1) **gramos validados** (multipacks "N Un" → NaN → excluidos, sin cálculo erróneo); (2) **filtro de plausibilidad por REGLA simétrica** en CELDA 7 (banda ×`FACTOR_PLAUS`=4 alrededor de la mediana tipo-lado → quita solo errores de carga como el Smams $184/100g; conserva el caro Carrefour $6300 real → NO cherry-picking); (3) **se revirtió la exclusión a mano de Maná** (`EANS_EXCLUIR` ahora VACÍO): es real y conservador (sube mediana TACC → baja brecha), la mediana robusta absorbe su formato; (4) **efecto envase** tratado en 2 niveles: $/100g = costo real (descriptivo, con salvedad) + `ln(gramos)` como control en la **hedónica §3.9**; (5) **sesgo de selección** documentado (cobertura subió a 2.532/2.742=92%). **Especificación econométrica definida en §3.9**: `ln(precio_100g) = β·SINTACC + θ·ln(gramos) + EF tipo + EF sucursal + EF mes`; β=prima neta de envase; determinantes por interacción SINTACC×(HHI/región/cadena/tiempo); panel = caché parquet + Maestro. Todo cache-preserving (filtro post-lectura) → próxima corrida rápida. **✅ FILTRO CORREGIDO Y VALIDADO [2026-08-27]**: la 1ª versión usaba precios nominales agrupados en todo el panel → la inflación 2024-26 lo confundía (marcaba 4 de más). Corregido a **inflación-robusto**: cada EAN vs sus pares CONTEMPORÁNEOS (mediana de precios-EAN dentro de (tipo,lado,MES), ponderada por producto); descarta si el precio relativo mediano cae fuera de [1/4, 4]. Ahora **imprime la lista**. Run limpio ago-2026: descartó **3 EANs** = Smams $184 (error) + **`7790070321800` y `7790070321855` ("sin TACC Matarazzo") con precio de fideo CONVENCIONAL ~$207/100g** (mal etiquetados en el Maestro; la línea GF real de Matarazzo es `7790070335xxx` ~$970, alta cobertura, sí se usa). Validación de que la regla atrapa errores de etiquetado solo. **NÚMEROS DEFINITIVOS LIMPIOS (ago-2026, mediana)**: **dulces +66% · fideos +173% · saladas +188% · pan rallado +194%** (n=802/1291/1332/727). Canasta +174% (desde +102% ene-24). Dulces bajó a 66% porque Maná volvió (sensible: TACC dulces tiene pocos candidatos); se conserva (conservador) y la hedónica con gramaje decide. **✅ MAPA FOLIUM POR SUCURSAL [2026-08-27]**: nueva **CELDA 12** en gen_nb06 → `mapa_sucursales_brecha_MMAAAA.html`. Un punto por supermercado (verde→rojo por brecha, LinearColormap percentiles 5-95). Popup: (1) valor de cada canasta + % brecha; (2) tabla uno-vs-uno de productos por tipo (convencional vs sin-TACC, con presentación en gramos y $/100g, + mediana por lado); (3) cadena y localidad/provincia; (4) n tipos. Usa brecha_suc_mes + bt_sm + datos_dia (último mes) + suc_geo. **✅ MEJORADO [2026-08-27]**: (1) **tiles OpenStreetMap** (antes cartodbpositron daba "API KEY REQUIRED"); (2) tabla del popup **por EQUIVALENCIA de productos** (subtipo), no por tipo — nuevo `EAN_SUBTIPO` en CELDA 4 (deriva forma/variedad de la descripción: Spaghetti/Tallarín/Mostachol/… para fideos, Vainilla/Chocolate/… dulces, Pan rallado/Rebozador, etc.); filas = subtipo con Con TACC vs Sin TACC + brecha del subtipo, ordenadas ambos-lados primero; (3) **filtro por cadena** (LayerControl con FeatureGroup por cadena) + **Fullscreen** + leyenda + caja info; (4) nueva hoja Excel **`Comparacion_productos`** (sucursal×tipo×subtipo: productos_tacc vs productos_sin con presentación y $/100g, equivalencia, brecha_subtipo_pct). Test sintético extendido (valida HTML OSM + equivalencia + hoja Excel). folium local 0.20.0. **✅ FIX MAPA [2026-08-27]: snapshot = última brecha disponible POR SUCURSAL** (ventana `VENTANA_MAPA_MESES`=6), no solo el último mes — porque **DIA (1038 sucursales, la más grande) no reportó en agosto 2026** y quedaba afuera del mapa (junto con Cadena 23, Hiper/Mini Libertad). Ahora cada sucursal muestra su mes más reciente con dato (el popup dice "dato de YYYY-MM"; el print lista la mezcla de meses). También: cadena **id_comercio '8' renombrada de "Cadena 8 (Cordoba)" a "Mariano Max"** (NOMBRES_SIMPLES, CELDA 3). El "API KEY REQUIRED" que ve el usuario es la red de INECO bloqueando tiles (no molesta para uso interno; los límites del GeoJSON local se ven igual). **✅ REVISIÓN + MEJORAS [2026-08-27]**: (a) revisión exhaustiva del Excel → el **estimador a nivel TIPO está correcto** (Brecha_tipo); la vista por subtipo tenía artefactos (dulces "Vainilla" emparejaba Maná premium vs Santa María → −40% falso; pan rallado sobre-dividido rallado/rebozador; saladas mezclaba tostada de trigo con arroz). (b) **Subtipo corregido (CELDA 4, `_SUBTIPO_FIJO`)**: **fideos por forma** (equivalencia real), **dulces/saladas/pan rallado = grupo único a nivel tipo** (surtidos genuinamente distintos → equivalencia honesta = tipo). Elimina los artefactos. (c) **Mapa liviano LAZY-LOAD**: antes 14,9 MB (1377 popups embebidos) no cargaba; ahora popups se arman al click desde JSON compacto (`_pd_json` + handler `popupopen` → `_bpop`), FeatureGroup/cadena + LayerControl + Fullscreen, tiles OSM. HTML ~1-2 MB. Hoja `Comparacion_productos` se mantiene (con el fix ya no es engañosa: dulces subtipo +65% en vez del falso -40%; pan rallado 152→734 emparejados). **✅ REVISIÓN EXCEL CONFIRMADA [2026-08-27]**: canastas bien conformadas (Brecha_tipo correcto; Brecha_sucursal 1377 filas sin NaN, rango 64-416%; sin precios ≤0). **✅ FIX MAPA (tiles) [2026-08-27]**: OSM no cargaba en la red del usuario (INECO) → volví a `cartodbpositron` (el que funciona en nb02/nb05) Y agregué **límites provinciales dibujados desde el GeoJSON local `ar.json`** (`folium.GeoJson`, control=False, bajo los markers) → los límites se ven SIEMPRE aunque los tiles externos estén bloqueados. El "no carga / API KEY REQUIRED" previo era el peso (14.9MB) + tiles OSM bloqueados; ahora lazy-load 2.3MB JSON + boundaries locales. **✅ MEJORAS DE ROBUSTEZ [2026-08-27]** tras revisión exhaustiva del Excel (estimador OK, pero desagregaciones/temporal con problemas de cobertura): (1) **`MIN_SUC_AGG`=30** (CELDA 1) → columna **`confiable`** en Brecha_provincia/cadena/Concentracion; titulares y gráficos usan solo n≥30 (antes "Misiones +221%" con n=10 salía como titular); (2) **PANEL TEMPORAL BALANCEADO**: `FRAC_MESES_PANEL`=0.7 → nueva `serie_mensual_bal`/hoja `Serie_mensual_balanceada` (solo sucursales presentes en ≥70% de los meses → n estable) + **diagnóstico que avisa meses con cobertura <60% de la mediana** (detectó el hueco 2025-03/04, n~660 vs ~1300). El gráfico mensual ahora muestra serie completa vs balanceada + n en eje 2ndario. **Usar la balanceada para la tendencia temporal.** (3) **Serie_diaria/semanal ya NO se exportan si están vacías** (el método es mensual). Hallazgos de la revisión: fideos/pan rallado estables; saladas con cobertura cayendo (836→596 en 2026) y brecha volátil (262-394%); Carrefour Express mediana +262% vs prom +360% (skew). Test sintético extendido OK. **✅ REVISIÓN [2026-08-27]** tras auditar la conformación: (a) **subtipo redefinido por tipo** — auditando los 108 EANs se vio que la equivalencia fina solo alinea en **fideos (por forma)**; en dulces/saladas/pan los surtidos TACC vs sin-TACC son variedades distintas (bizcocho agridulce vs vainilla; galleta de trigo vs de arroz) → cada uno queda en **UN grupo** (`_SUBTIPO_FIJO`), y solo fideos usa `_SUBTIPO_KW` (con fix de "Spaguetti" mal escrito). Antes forzaba filas espurias/vacías (Tosti-trigo matcheado con tostada-de-arroz, etc.). (b) **MAPA LAZY-LOAD**: el HTML pesaba 15,6 MB y no cargaba; ahora los popups van en un JSON (`_pd_json`) y se inyectan al click vía `popupopen` (patrón de nb05) → DOM liviano. Cap de 4 productos/celda. Las canastas a nivel TIPO (estimador) siempre estuvieron bien; lo que se arregló es la vista/host de equivalencia. **➡️ MEDICIÓN CERRADA A NIVEL PAPER. PRÓXIMO: implementar la HEDÓNICA §3.9** (ln(precio_100g)=β·SINTACC+θ·ln(gramos)+EF tipo/suc/mes; determinantes por interacción). Doc completo: `docs/BRECHA_CELIACA.md` §3.1-§3.9, §12.

**Cambio grande** (misma fecha): nb02 y nb05 ahora generan TODO por duplicado — análisis **MEDIANA** (base, sin sufijo) y análisis **PROMEDIO** (sufijo `_prom`, con outliers fuera). Aplica a: gráficos vs IPC, mapas coropléticos, mapa Folium (**2 HTML**: uno mediana + uno `_prom`), rankings de cadenas, tablas LaTeX (2 `.tex` por canasta/producto), y todas las hojas/columnas del Excel. Detalle completo en la sección **"Feature: análisis MEDIANA + PROMEDIO por duplicado [2026-08-21]"** más abajo.

**Segundo cambio clave**: el precio por sucursal del mes reportado ahora se calcula sobre **TODOS los días del mes** (mediana y promedio), antes era **solo el primer día** (`drop_duplicates keep='first'`). Es lo pedido (más representativo del mes).

**Estado**: commiteado + pusheado a `main`. Ambos generadores regeneran su `.ipynb`; **21/20 celdas compilan** y pasan un **test end-to-end sintético** (celdas 8→20 ejecutadas de verdad con matplotlib/folium/openpyxl: gráficos, 2 mapas Folium, Excel con columnas mediana+prom, hojas geográficas). Validado también el `_calc` de la CELDA 7 (outlier 100x removido del promedio).

**⚠️ Los NIVELES medianos del cuadro cambian respecto de meses previos**: antes el precio por sucursal era el del PRIMER día; ahora es la mediana sobre todos los días. El "nivel" mediano de julio 2026 en adelante NO es comparable 1:1 con informes viejos calculados con el método del primer día.

### Pendientes inmediatos
1. **nb06 — ✅ CORRIDO Y VALIDADO EN COLAB [2026-08-25, julio 2026].** EANs TACC curados (alta cobertura, canasta_representativa) + fix de RAM (colapso a mediana mensual, caché `_v2`). Resultado real: brecha por tipo +138% (dulces) → +362% (pan rallado); canasta acotada +240% (jul-26) desde +111% (ene-24). Números y cobertura en `docs/BRECHA_CELIACA.md` §12. **El usuario decidió DEJARLO ASÍ por ahora** (no re-correr, no tocar EANs/método). **🎓 Ahora el objetivo es un PAPER ACADÉMICO** sobre la brecha y sus determinantes (tiempo, concentración, geografía, cadena). **Próximo trabajo = revisión metodológica con rigor científico**: ver la **agenda en `docs/BRECHA_CELIACA.md` §13** (matching TACC↔sin-TACC, efecto tamaño de envase, sesgo de selección de sucursales, efecto composición entre cadenas, HHI, panel temporal). Ajuste fino menor conocido: 2 EANs sin presentación (`7790040133471`, `7798079230062`) entran sin normalizar en Galletitas dulces (cuesta otro re-read de ~70 min si se corrige).
2. **nb02/nb05 — ✅ ya corridos en Colab (julio 2026)**: media y mediana coherentes en `.tex` y Excel. Bug de LaTeX del encabezado de canasta (`\\` duplicado) **RESUELTO** (f-string). Queda validar meses nuevos.
3. **Caché**: al abrir en Colab se reconstruye solo (nb02/nb05: `hist_union_..._v2m.parquet`; nb06: `brecha_dia_..._v2.parquet`). Los `.parquet` viejos/huérfanos (incl. `brecha_dia_*_v1.parquet` y el hash TACC viejo) se pueden borrar de `output_*/_cache`.
4. **Mapa GitHub Pages**: nb02/nb05 generan 2 HTML (`mapa_interactivo_MMAAAA.html` mediana y `..._prom.html`). Elegir cuál subir a `mapa_precios_minoristas`.
5. **Seguridad**: rotar el PAT de GitHub (expuesto en sesiones jun/jul, nunca hizo falta usarlo — push con credenciales cacheadas).

---

## 🟡 HANDOFF ANTERIOR [2026-07-07]

Proyecto en producción, **5 herramientas** (nb01–nb05). Repo local y `origin/main` **sincronizados**, HEAD = `d8fcfdb`. Sin cambios pendientes de commitear (solo quedan sin trackear, a propósito, `notebooks/out.txt`/`out2.txt` — dumps de debug inofensivos, no son output de ningún notebook real).

### Qué se hizo en esta sesión (2026-07-07), en orden

1. **Repaso inicial** (sin cambios de código): confirmó que el handoff anterior [2026-06-24] seguía vigente. Pendientes heredados de esa fecha: cierre de junio con Script 03 (sin confirmar si el usuario ya lo hizo el día 30), y nb04 corrido en Colab con datos reales (sin confirmar).
2. **Auditoría de código de `gen_nb02.py`/nb02** (a pedido del usuario, **solo diagnóstico, sin fixes**): generador y `.ipynb` commiteado siguen sincronizados (bytes idénticos al regenerar). Encontró y verificó por ejecución real un bug: **CELDA 13 (tabla LaTeX por provincia) tiene el `\\` duplicado en la fila de encabezado** (mezcla de convención de escape) → el header de cada `tabla_canasta_*.tex` sale mal y rompe la compilación en Overleaf si se usa ese archivo directo. Las filas de datos están bien. Hallazgos menores: CELDA 20 asume sin guard que existe la canasta `cantidad_03`/Media (KeyError si no); `CADENAS_FILTRAR` de nb02 no coincide con `EXCLUIR_COMERCIOS` de nb04 sin explicación documentada. **Nada de esto se corrigió en nb02** — queda pendiente si el usuario lo pide (detalle en "Pendientes" abajo).
3. **Notebook 05 nuevo — `05_evolucion_productos_representativos.ipynb`** (← `notebooks/gen_nb05.py`): mismo análisis que nb02 (IPC, provincias, mapas, rankings, Folium) pero por **producto individual (EAN)** en vez de canasta ponderada. Lista de EANs sin límite en la CELDA 1 (`EANS_INPUT`), cruzada contra el Maestro de Productos para la descripción. Validado con dataset SEPA sintético completo, ejecutando las 20 celdas reales en secuencia — encontró y corrigió 2 bugs antes de commitear (dtype `object` con un EAN sin historial; colisión teórica de nombres de hoja Excel). Detalle completo en la sección "Notebook 05" más abajo.
4. **Bug real de nb05, encontrado por el usuario en su primer uso, corregido el mismo día**: con Coca-Cola/Fernet, caídas de precio ~100x en meses puntuales (ago–nov 2024, jun 2026). Causa: la detección del factor centavos/pesos usaba la mediana de solo los 1-2 EANs pedidos (frágil; en nb02 es robusta porque son 40-75 productos), y el resguardo de EANs de referencia copiado de nb02 estaba inerte por un orden de filtrado incorrecto. **Corregido** en CELDA 6 y CELDA 9 de `gen_nb05.py`: ahora se lee siempre la referencia y el factor se ancla a ella. Validado con un caso dirigido (sin fix: valor 100x mayor al correcto; con fix: correcto) + re-corrida completa del smoke test. Detalle completo más abajo.

### Pendientes inmediatos para la próxima sesión

1. **nb05 — confirmar el fix del factor con datos reales**: el usuario tiene que volver a abrir el notebook desde Colab (refrescar si quedó cacheado) y correr con Coca-Cola/Fernet (o los EANs que quiera) para confirmar que ago-nov 2024 y jun 2026 ya no caen ~100x. Todo lo hecho hasta ahora se validó con datos sintéticos, nunca con Drive real.
2. **Bug de LaTeX en nb02 CELDA 13** (ver punto 2 arriba): sin corregir, a la espera de que el usuario lo pida.
3. **Cierre de junio 2026** (heredado del 24-jun, sin confirmar): re-correr Script 03 LOCAL con el mes completo y reemplazar en `2026A.zip`.
4. **Seguridad**: el PAT de GitHub se expuso en el chat **dos veces** (24-jun y 07-jul) y sigue sin rotar. Ninguna vez hizo falta usarlo — el push siempre funcionó con credenciales ya cacheadas. Recomendación fuerte: rotarlo y pasar a Git Credential Manager / `gh auth login`.

Detalle completo de cada punto en las secciones fechadas más abajo.

---

## Notebook 06 — Brecha celíaca (TACC vs sin-TACC) [2026-08-21]

Herramienta nueva (`notebooks/gen_nb06.py` → `06_evolucion_brecha_celiaca.ipynb`, 12 celdas). **Ahora hay 6 herramientas** (nb01–nb06). Pedido: seguir la evolución **diaria/semanal/mensual** de la **brecha** entre una canasta con TACC (base) y su equivalente sin-TACC (celíaca).

**Decisiones metodológicas (del diálogo con Fernando/Andrés + respuestas del usuario):**
- **Solo tipos con dicotomía celíaca** (fideos, galletitas, pan rallado, harina/premezcla, caldo, almidón…). Nada de limpieza/higiene/otros alimentos: la brecha se reporta sobre esa canasta acotada (evita maquillarla).
- **2–3 EANs representativos por lado y por tipo, promediados** ("LOS representativos", no "EL"): precio del tipo en una sucursal/día = promedio de los representativos presentes → robusto a faltantes.
- **Brecha POOLED por grupo** (⚠️ CORREGIDO tras el primer run real): la brecha intra-sucursal-diaria da **0 obs** porque los sin-TACC tienen baja cobertura (con la plantilla real: 23/30 EANs con datos pero 0 pares TACC+sin-TACC en la misma sucursal el mismo día para ≥3 tipos). Se cambió a **pooled por grupo** (nacional/provincia/cadena/localidad): por tipo se toma el precio TACC y el sin-TACC sobre las sucursales del grupo que ofrecen cada lado, y se arma la canasta base/celíaca. Robusto a la baja cobertura; comparable entre grupos. Se agregó una hoja `Cobertura` (diagnóstico: sucursales con TACC / sin-TACC / ambos por tipo) y una brecha **intra-sucursal por mes** best-effort (`Brecha_sucursal`). El usuario también pidió el **detalle intra-sucursal de cada producto** (hoja `Detalle_producto`: precio por sucursal × EAN del último mes).
- **MÉTODO VIGENTE = brecha INTRA-SUCURSAL por tipo, listas amplias, $/100g** (evolucionó en 3 runs reales): 1er run condición estricta (ambos lados misma sucursal mismo día ≥3 tipos) → 0 obs por baja cobertura sin-TACC; 2do intento pooled por grupo → daba +237% por presentaciones distintas y EANs espurios; **versión final** (lo que pidió el usuario): en cada sucursal, por tipo, se usa el precio $/100g de LOS candidatos que la sucursal tenga (mediana), y si tiene ambos lados se calcula la brecha del tipo INTRA-SUCURSAL. **Cambios**: (a) normalización `$/100g` (presentación del maestro → gramos, en CELDA 3; `EAN_GRAMS` CELDA 4; `precio_100` CELDA 7); (b) **listas amplias** de candidatos por tipo/lado en la CELDA 1 (fideos ~10 TACC incl. Matarazzo estándar, etc.; harina/premezcla COMENTADA por ser sustitución); (c) `MIN_TIPOS=1`. CELDA 7 arma `tp`(median $/100g por suc,día,tipo,rol) → `bt_dia` (merge tacc/sin, ambos presentes) → `brecha_suc_dia` (canasta). CELDA 8: **brecha_tipo** (output CLAVE) + `_mes`/`_prov`, series desde brecha_suc_dia. Hojas: Cobertura, Brecha_tipo/_mes/_prov, Serie_*, Brecha_provincia/cadena, Concentracion, Brecha_sucursal, Detalle_producto (con grams+precio_100g). **Hallazgo (NO bug)**: la brecha por producto TACC-sustituible es grande (galletitas ~+140/200%, pan rallado ~+320% en $/100g), muy por encima del 9% de la canasta completa (que "maquilla" con productos naturalmente sin gluten). Vetear por tipo con `Cobertura`/`n_sucursales`. **⚠️ 4º run real → método cambiado a INTRA-SUPER por (sucursal, MES)** (antes por-día daba n=1): `tp`=(suc,mes,tipo,rol) mediana $/100g → `bt_sm` (merge tacc/sin) → `brecha_suc_mes`; series solo MENSUAL (diaria/semanal vacías). **✅ RESUELTO [2026-08-25]**: (a) los EANs **TACC (regular)** nicho se reemplazaron por los de **alta cobertura** de `canasta_representativa_2026-07.xlsx` (hoja `Candidatos`, ~1900-2500 sucs; ver CELDA 1 actual del generador); (b) **fix de RAM**: la CELDA 6 ahora es LECTURA MENSUAL — colapsa los días a la **mediana mensual por (sucursal, EAN)** durante la lectura (incluso por-chunk), porque con EANs de alta cobertura el formato fila-por-día reventaba la RAM de Colab; caché bumpeado a `brecha_dia_*_v2.parquet` (esquema sin columna `fecha`); `datos_dia` ahora es suc×EAN×**mes**. **5º run OK** (julio 2026, sin OOM): resultados en `docs/BRECHA_CELIACA.md` §12. El usuario decidió dejar EANs/método así; el siguiente foco es la **revisión metodológica para el paper** (`docs/BRECHA_CELIACA.md` §13). Cambiar EANs vuelve a invalidar el caché (~70 min de re-read).
- **Diaria en ventana** (`VENTANA_DIARIA_MESES`, default 3) + **semanal/mensual todo el histórico**.
- Agregación **mediana + promedio** (`_pmean`, outliers fuera), como nb02/nb05.

**Config (CELDA 1) — ESTADO ACTUAL [2026-08-25]**: dict `TIPOS = {tipo: {qty, tacc:[EANs], sin_tacc:[EANs]}}`, **4 tipos activos** (Harina/premezcla COMENTADO por ser sustitución, no dicotomía limpia). Lado **TACC curado por cobertura** (canasta_representativa, hoja `Candidatos`, ~1900-2500 sucs, excluyendo premium/snacks): Fideos secos (Lucchetti/Matarazzo/Favorita 500g), Galletitas dulces (9deOro/Don Satur/Chocolinas/Bagley/Sonrisas/Maná), Galletitas saladas (9deOro/Don Satur/Traviata/Tosti/Hogareñas), Pan rallado (Preferido/Mamá Cocina/Lucchetti/Pureza/Favorita). Lado **sin-TACC** sin cambios (listas de nicho de baja cobertura — el limitante intrínseco). `MIN_TIPOS=1`. La fuente de verdad de las listas es siempre `notebooks/gen_nb06.py` CELDA 1.

**Arquitectura**: CELDA 2/3/5 copiadas verbatim de nb05 (setup, maestros, funciones ZIP). CELDA 4 parsea `TIPOS`→sets/roles. **CELDA 6** lee DIARIO (conserva `fecha` de las columnas `precio_YYYYMMDD`; cache `brecha_dia_{hash}_v1.parquet` de meses cerrados + mes en curso fresco; factor por mes anclado a REF_EANS). **CELDA 7** arma `tp` = precio por (suc,día,tipo,rol) [promedio de reps presentes] + geo (provincia por bbox, cadena, localidad) + `cobertura_tipo` (diagnóstico) + `brecha_suc_mes` (intra-sucursal por mes, best-effort). **CELDA 8** helper `_basket(df, keys)` = brecha pooled por grupo (mediana + `_pmean`): pivotea rol→tacc/sin sobre el precio poolado por tipo del grupo, arma canastas y `brecha`. Produce `serie_diaria`(ventana)/`serie_semanal`(ISO `%G-S%V`)/`serie_mensual` (nacional pooled) + `brecha_prov`/`brecha_cadena`/`concentracion` (mediana de las brechas mensuales por grupo). Guardas para vacío. **CELDA 9** 5 gráficos (mensual, diaria, por provincia, por cadena, scatter brecha vs concentración). **CELDA 10** coroplético de la brecha por provincia. **CELDA 11** Excel (`Serie_diaria/semanal/mensual`, `Brecha_provincia/cadena`, `Concentracion`, `Brecha_sucursal`, `Detalle_producto`).

**Validación**: `ast.parse` OK, 11/11 celdas compilan, **test end-to-end sintético** (celdas 7→11 ejecutadas con matplotlib/openpyxl): con 3 tipos y prima inyectada del 9%, brecha mediana global = **+9,07%** (el outlier 100× NO la infla), 8 hojas de Excel + `Detalle_producto` (30 sucs × 10 EANs), 6 PNGs. **Pendiente del usuario**: completar `TIPOS` con los EANs reales TACC/sin-TACC y correr en Colab. Departamento (además de localidad) queda como mejora futura (falta shapefile departamental). **Documento técnico completo: `docs/BRECHA_CELIACA.md`** (metodología, plantilla de tipos/EANs, outputs, limitaciones).

## Feature: análisis MEDIANA + PROMEDIO por duplicado [2026-08-21]

Pedido: que nb02 (canastas) y nb05 (productos) generen TODOS los análisis por duplicado —con **valores medianos** y **valores promedio**— y que el usuario elija cuál usar. Además: el precio por sucursal debe ser sobre el mes completo (no el primer día), y el promedio debe sacar outliers. (Supera la feature `_media`/recorte-1% del 2026-08-20.)

### Convención de nombres
- **MEDIANA = base, SIN sufijo** (columnas/archivos como estaban: `canasta_total`, `precio_producto`, `mapa_canasta_media_2026-07.png`, `Prov_media`, `tabla_canasta_media_2026-07.tex`, `mapa_interactivo_MMAAAA.html`).
- **PROMEDIO = sufijo `_prom`** (`canasta_total_prom`, `precio_producto_prom`, `mapa_canasta_media_2026-07_prom.png`, `..._prom.tex`, `mapa_interactivo_MMAAAA_prom.html`, columnas `_prom` en el Excel).

### Interpretación COHERENTE (clave)
Cada análisis usa su estadístico en TODOS los niveles de agregación:
- **Análisis mediana**: por sucursal = mediana sobre los días → por provincia/cadena/barrio = **mediana** → nacional = mediana provincial ponderada por población.
- **Análisis promedio**: por sucursal = **media con outliers fuera** sobre los días → por provincia/cadena/barrio = **media con outliers fuera** (`_pmean`) → nacional = ponderado por población de esas medias.

### `_pmean` — promedio robusto (banda relativa a la mediana)
Definido en la CELDA 6 de ambos generadores. En cada grupo descarta los valores fuera de **[mediana/4, mediana×4]** y recién después promedia. Saca los errores gruesos del SEPA (100x, centavos sueltos, $569.471) a CUALQUIER tamaño de muestra (a diferencia de un recorte por percentil, que no recorta nada en muestras chicas). Para el groupby GRANDE (sucursal×EAN sobre días) se usa una versión VECTORIZADA equivalente en la CELDA 7 (`transform('median')` + máscara + `mean`), por rendimiento. Descartada una versión previa `_tmean` (recorte 1% por conteo) que no removía outliers en muestras chatas.

### Cambios por celda (idénticos en ambos, salvo canasta↔producto)
- **CELDA 6**: ya NO deduplica (`drop_duplicates keep='first'` eliminado) → conserva todas las obs (sucursal×día) del mes; define `_pmean`. Antes el precio por sucursal era el del PRIMER día.
- **CELDA 7**: `precio_mes` trae `precio_mediana` y `precio_prom` (mediana / media-sin-outliers sobre los días, vectorizado). nb02: `_calc` arma DOS costos de canasta por sucursal (`canasta_total`, `canasta_total_prom`) con doble imputación (ref. nacional mediana vs promedio). nb05: `producto_geo_dict` trae `precio_producto` y `precio_producto_prom`.
- **CELDA 8**: `serie_prov_dict` con ambas columnas; `prom_nac_dict` (mediana) + nuevo `prom_nac_prom_dict` (promedio).
- **CELDA 9**: `_leer_mes_hist` devuelve `precio_mediano` y `precio_medio` (=`_pmean`). Serie nacional con `..._ponderada`/`_ponderado` + gemela `_prom`, y `variacion_mensual_%`/`_prom_%`. **Caché versionado a `hist_union_..._v2m.parquet`** (esquema con la columna nueva; se reconstruye la 1ª corrida).
- **CELDA 11**: agrega `idx_canasta_base_prom` / `idx_producto_base_prom` al df de gráficos.
- **CELDA 12 (gráficos)**: loop `_MEDIDAS_G` → 2 juegos de PNG (índices, variaciones, ranking absoluto).
- **CELDA 13 (LaTeX)**: 2 `.tex` por canasta/producto (`_prom`), con `_TIT` en caption y label único.
- **CELDA 14 (coropléticos)**: 2 PNG por canasta/producto.
- **CELDA 16 (rankings de cadenas)**: 2 PNG + prints; mediana = mediana por cadena, promedio = `_pmean` por cadena. (Antes el ranking era una media simple.)
- **CELDA 17 (Folium)**: **2 HTML** (`mapa_interactivo_MMAAAA.html` y `..._prom.html`). Decisión del usuario: dos archivos separados, no un toggle.
- **CELDA 18 (barrios CABA)**: prints por partida doble (mediana / promedio).
- **CELDA 19 (Excel)**: `Evolucion_IPC` con `_prom`; `Prov_*` con base + `_prom` + `vs_promedio(_prom)_%`; `Ranking_/Rank_*` con `canasta_mediana`+`canasta_prom` (nb05: `precio_mediana`+`precio_prom`) + vs_; `Sucs_*` con la columna `_prom`; `Serie_precios` con `precio_prom` (nb02 además `costo_item_prom`); nb05 hoja `Productos` con `precio_mediana`+`precio_prom`; nb02 hojas geográficas (belgrano/CABA/Pinamar/costa) con `canasta_mediana`+`canasta_prom` y `vs_pais(_prom)_%`.
- **CELDA 20 (Valores_Documento)**: filas gemelas `(prom)` para valores y variaciones. Las stats de dispersión/percentiles (P25/P75, dispersión inter-sucursal) siguen SOLO en versión mediana (no tienen análogo media/mediana simple).

### Cómo se implementó (para reproducir/mantener)
Las celdas grandes de matplotlib/folium se reescribieron envueltas en un loop `for _SFX,_TIT,_VCOL,...:` (o wrap por script) para NO duplicar código y evitar errores de reindentado. Los generadores son la fuente de verdad; `python notebooks/gen_nb02.py` y `python notebooks/gen_nb05.py` regeneran los `.ipynb`. Los scripts de splice/wrap usados quedaron en el scratchpad de la sesión (no versionados).

### Validación
- `ast.parse` de ambos generadores OK; **todas las celdas compilan** (nb02 21/21, nb05 20/20).
- **Test end-to-end sintético**: `_pmean` y `_calc` con outlier 100x (removido del promedio, no de la mediana), + celdas 8→20 ejecutadas de verdad con matplotlib Agg + folium + openpyxl → ambos notebooks generan gráficos, 2 mapas Folium, rankings, LaTeX y el Excel con hojas/columnas mediana+prom, sin errores de runtime.
- **Pendiente**: validar con datos reales en Colab.

### Nota — qué revelan los datos (de la revisión con julio 2026 real, pre-cambio)
- **Canastas** (nb02): media ≈ mediana (canastas grandes, bien comportadas) → la media es chequeo de robustez.
- **Productos** (nb05): la mediana se "cuantiza" a precios redondos (ej. Coca 2300→2500 con muchos 0% de variación); la media captura mejor la trayectoria mensual. Para productos con precio de lista pegajoso, la media es MÁS informativa que la mediana.

## Feature: 4 hojas de detalle geográfico en nb02 [2026-08-03]

Pedido del usuario: agregar al Excel `canasta_analisis_YYYY-MM.xlsx` cuatro pestañas con el detalle geográfico de la **canasta Media** (`cantidad_03`), para armar las tablas del informe de prensa (Belgrano, Pinamar, Costa Atlántica, ranking barrios CABA). Todas geolocalizan las sucursales por **lat/lon** (no por el campo `localidad`, poco fiable — muchas vienen `nan`).

Implementado en `gen_nb02.py` **CELDA 19** (dentro del `with pd.ExcelWriter`, después de `Serie_precios`, antes del bloque de Formato). Reusa `det_barrio`/`BARRIOS_BBOX` de CELDA 18 y `canasta_geo_dict['cantidad_03']` (**misma fuente que la hoja `Sucs_Media`**) + `prom_nac_dict['cantidad_03']` (promedio país ponderado por población = "cuadro"). Guard `if 'cantidad_03' in canasta_geo_dict` (si la Media no está activa, no se generan).

Hojas nuevas:
- **`belgrano`**: filtra CABA → `det_barrio == 'Belgrano'`, agrupa por cadena (n_sucursales, canasta_promedio), ordena ascendente, fila `Promedio Belgrano` al final (media de todas las sucursales del barrio).
- **`CABA`**: agrupa barrios CABA (n≥2), ordena descendente, + filas `Promedio CABA` (media de TODAS las sucursales CABA) y `Promedio pais`.
- **`Pinamar`**: una fila por sucursal (cadena, sucursal, canasta), ordena ascendente, + `Promedio Pinamar`.
- **`costa`**: agrupa las 10 localidades de la Costa (localidad, n_sucursales, canasta_promedio, vs_pais_%), ordena ascendente, + `Promedio Costa Atlantica`.

**`COSTA_BBOX`** (bounding boxes lat/lon, 10 localidades) definido inline en CELDA 19 con `_det_costa()`. Incluye la franja difícil del Partido de la Costa (San Clemente −36.36 / Mar del Tuyú −36.575 / San Bernardo −36.69 / Mar de Ajó −36.72, cajas de latitud angostas y NO solapadas) + Pinamar, Gesell, Madariaga (mediterránea, −57.14), Mar del Plata, Miramar, Necochea. Se aplica solo a sucursales `PROVINCIA_NORM == 'Buenos Aires'`.

**⚠️ Aclaración de valores**: los promedios de estas hojas coinciden con `Sucs_Media` (la canasta media por sucursal, con imputación por promedio nacional para EANs faltantes), **no** con los números del LaTeX viejo que pasó el usuario (ej. Promedio Pinamar LaTeX $677.156 vs el cálculo real ≈ media de 673.493/673.995/708.951 = $685.480). El Excel es la fuente de verdad nueva; el usuario reescribe el LaTeX desde ahí.

**Validación**: `ast.parse` de `gen_nb02.py` OK; las 21 celdas del `.ipynb` compilan; `.ipynb` regenerado byte-idéntico salvo CELDA 19 (id md5 + contenido). Smoke test con dataset sintético (28 sucursales con coords conocidas): 0 mismatches de clasificación (todas las localidades/barrios bien, incluida la franja de la Costa), las 4 hojas se escriben y los promedios/vs_país dan correctos. No se pudo probar con datos reales de Drive (pendiente del usuario correr en Colab).

## Estado handoff anterior [2026-06-24]

Proyecto en producción. **5 herramientas** (nb05 agregado el 07-jul), todas en el repo y linkeadas desde el README (badges Colab). Datos SEPA **minoristas**, precios en **PESOS** (2026). Último ciclo trabajado: **junio 2026** (con días parciales 1–23).

| Herramienta | Qué hace | Dónde corre |
|---|---|---|
| **nb01** `01_exploracion_productos.ipynb` | Arma `canasta_representativa_YYYY-MM.xlsx` (hoja `Selección` con cols `cantidad_01..06` VACÍAS). Autodetecta último mes. | Colab |
| **nb02** `02_evolucion_canasta_representativa.ipynb` (← `gen_nb02.py`) | Evolución de las 6 canastas vs IPC; cuadros, mapas, rankings, Excel `canasta_analisis_YYYY-MM.xlsx`. | Colab |
| **Script 03** `03_consolidacion_ultimo_mes.py` (+ `.ipynb` Colab) | Convierte el SEPA **diario** (`ultimo_mes.zip` ~7 GB) al formato **semestral** del mes en curso. | **LOCAL** (Colab falla por el peso). Genera dos `.csv.gz` + actualiza `2026A.zip`. |
| **nb04** `04_precios_seleccion.ipynb` (← `gen_nb04.py`) | Excel con precios diarios de los supers a ≤ X km de un punto (hoja por sucursal + general). | Colab |
| **nb05** `05_evolucion_productos_representativos.ipynb` (← `gen_nb05.py`, nuevo 07-jul) | Igual que nb02 pero por **producto individual (EAN)** en vez de canasta ponderada; lista de EANs sin límite en la CELDA 1. Excel `productos_analisis_YYYY-MM.xlsx`. | Colab |

**Flujo mensual del usuario:**
1. **Script 03 LOCAL** (`python notebooks/03_consolidacion_ultimo_mes.py`) → genera `2026A.zip` con el mes nuevo (en pesos) → subir a `carga/` en Drive.
2. **nb01** en Colab → `canasta_representativa` con cantidades vacías.
3. **Cargar a mano** las cantidades `cantidad_01..06` (ver sección "Carga MANUAL").
4. **nb02** en Colab → análisis.
5. **nb04** cuando se quiera el detalle geográfico.

**Gotchas críticos (no repetir errores):**
- **Precios 2026 = PESOS** (no centavos). Script 03 NO multiplica ×100 (`PRECIO_EN_CENTAVOS=False`). Históricos pre-2025B sí eran centavos → los notebooks autodetectan factor por mes (mediana>10.000→/100).
- **Cantidades de canasta = CARGA MANUAL**; nb01 las genera vacías; re-correr nb01 las borra. Backup recuperable de la hoja `Serie_precios` del `canasta_analisis`.
- **TODO minorista** (no hay mayoristas en ninguna fuente).
- **nb02 cache** (`hist_union_<hash>.parquet`): solo meses cerrados; el mes en curso se relee fresco (BUG-23). El mes parcial muestra aviso "PRELIMINAR" (su variación mensual está subestimada).
- **Maestro de Productos**: la clave EAN es `producto_sepa_id` (NO `producto_ean`, que es flag).

**Pendiente recomendado (no urgente):** regenerar junio una vez con el Script 03 corregido (pesos) y reemplazarlo en `2026A.zip` para dejar el semestre 100% homogéneo (el junio actual quedó en centavos pero el autodetect lo procesa bien). El usuario lo hará **el día 30** (cierre de mes), corriéndolo él localmente.

**✅ Verificación estructural Script 03 (2026-06-24):** auditados los 5 meses oficiales (ene–may, parte1+parte2) contra el junio generado. La estructura del Script 03 es **idéntica y replicable mes a mes**. Detalle en sección "Verificación estructural" abajo.

**Seguridad:** rotar el PAT de GitHub usado en esta sesión (quedó expuesto en el chat).

Detalle de cada tema en las secciones de abajo (ordenadas por fecha).

---

## Estado actual [2026-06-03] — PRODUCCIÓN ✅

### Notebook 01 — `01_exploracion_productos.ipynb` (commit 566f033)
- Selecciona ~65 productos con mayor score de cobertura nacional
- Output: `canasta_representativa_YYYY-MM.xlsx` con 4 hojas: Canasta, Candidatos, Selección (~25k prods), Productos unicos (~75k)
- Hoja Selección: **6 columnas de cantidad** (`cantidad_01`..`cantidad_06`) para definir hasta 6 canastas
- Todos los bugs resueltos (BUG-1..BUG-14)

### Notebook 02 — `02_evolucion_canasta_representativa.ipynb` (commit 05e48ba)
- **21 celdas de código**. Lee columnas `cantidad_01`..`cantidad_06`, procesa canastas activas simultáneamente
- **Cache único**: `hist_union_{hash}.parquet` para la unión de todos los EANs. Hash solo por EANs (no cantidades). Cambiar qty no invalida cache; agregar/quitar EANs sí.
- Cache actual: `hist_union_feead60a.parquet` (257 EANs, 28 meses 2024-01→2026-04)
- Generado desde `notebooks/gen_nb02.py` (script fuente)

## Las 6 canastas — Resultados reales abril 2026

| # | Nombre | Slot | Productos | Costo nacional | Referencia |
|---|--------|------|-----------|----------------|------------|
| 1 | Vulnerable | cantidad_01 | 44 | **$252.982** | Q1, Engel ~36% |
| 2 | Popular | cantidad_02 | 59 | **$451.672** | Q2, Engel ~28% |
| 3 | Media | cantidad_03 | 72 | **$634.923** | Q3-Q4, Engel ~22% |
| 4 | Media Alta | cantidad_04 | 74 | **$879.459** | Q5, Engel ~15% |
| 5 | Celíaca Media | cantidad_05 | 74 | **$691.836** | +9% vs Media (prima celíaca) |
| 6 | Vegana Básica | cantidad_06 | 51 | **$427.033** | −5.5% vs Popular |

Ordenamiento: Vulnerable $252k → Vegana $427k → Popular $451k → Media $634k → Celíaca $691k → Media Alta $879k

Archivo fuente de canastas: `canastas_argentina_2026_v3.txt` (EAN+cantidad por canasta)

## ⚠️ Carga MANUAL de cantidades — flujo mensual [2026-06-24]

**Las cantidades que definen las 6 canastas se cargan A MANO.** El nb01 genera
`canasta_representativa_YYYY-MM.xlsx` con las columnas `cantidad_01..06` (hoja
`Selección`) **VACÍAS**. nb01 NO las autocompleta ni las hereda de meses previos.

**Flujo mensual del usuario:**
1. Ejecutar **nb01** → Excel con `cantidad_01..06` vacías.
2. **Cargar las cantidades manualmente** en la hoja `Selección` (matchea por `id_producto`/EAN).
3. Ejecutar **nb02** → lee las cantidades y calcula las canastas.

**Implicancia crítica:** re-correr nb01 (o borrar el Excel) **borra las cantidades**.
No re-correr nb01 salvo necesidad; si se hace, hay que recargar las cantidades antes del nb02.

**Backup/recuperación de las definiciones:** la composición (EAN × cantidad por canasta)
es recuperable desde la hoja `Serie_precios` del `canasta_analisis_YYYY-MM.xlsx` (output
del nb02): columnas `canasta_id` (= nombre de columna `cantidad_NN`), `id_producto`, `qty`.
Backup generado de junio 2026: `Downloads/canastas_definicion_2026-06_BACKUP.xlsx`
(261 EANs × `cantidad_01..06`; Vulnerable 45 · Popular 60 · Media 72 · Media Alta 76 ·
Celíaca 74 · Vegana 51).

## Repositorios GitHub

| Repo | Descripción | URL |
|------|-------------|-----|
| `precios_minoristas_supermercados` | Pipeline completo, notebooks, datos | github.com/santiagoriverti/precios_minoristas_supermercados |
| `mapa_precios_minoristas` | Solo index.html del mapa (GitHub Pages) | santiagoriverti.github.io/mapa_precios_minoristas/ |

El repo `mapa_precios_minoristas` tiene README y .gitignore propios. El mapa a subir debe ser el generado por CELDA 17 del nb02 (~3-5 MB).

## Archivos requeridos en Drive (`carga/`)
- ZIPs SEPA: 2024A.zip, 2024B.zip, 2025A.zip, 2025B.zip, 2026A.zip
- `IPC.xlsx` (columna `date` = datetime64, columnas IPC = float64 con punto decimal)
- `ar.json` (GeoJSON 24 provincias)
- `output_canasta/canasta_representativa_YYYY-MM.xlsx` (del nb01, con cantidades completadas).
  Para nb07: la hoja `Productos unicos` con `cantidad_01..06` cargadas por el loader v4.
- `maestro_sepa_completo.csv.gz` (Script 03) — necesario para los frescos de balanza de nb07
- Solo si el repo está PRIVADO: `maestro_sucursales_completo.xlsx` y
  `Maestro de Productos Interno.xlsx` (copiados de `data/`)

## Outputs del nb02

- `canasta_analisis_YYYY-MM.xlsx` — **6 hojas**: Evolucion_IPC, Prov_{short}, Ranking_{short}, Sucs_{short}, Serie_precios, **Valores_Documento** (nueva: todos los valores del LaTeX listos para copiar)
- `mapa_interactivo_{MES}.html` — popup simple (cadena + precio + cobertura), sin tabla de productos. JSON ~300KB. Funciona en GitHub Pages. (~3-5 MB total)
- `indices_canasta_vs_ipc_{MES}.png`, `variaciones_canasta_vs_ipc_{MES}.png`, `ranking_canastas_{MES}.png`
- `mapa_canasta_{short}_{mes}.png`, `ranking_cadenas_{tipo}_{MES}_{short}.png` (por canasta)
- `trazabilidad_candidatos_{YYYY-MM}.xlsx` (CELDA 21, ~20 min, escanea histórico)

## Historial de commits relevantes

| Commit | Descripción |
|--------|-------------|
| `05e48ba` | CELDA 20: exportar valores para documento técnico |
| `b4727ad` | .gitignore agregado al repo |
| `a2cd296` | README actualizado con resultados reales abril 2026 |
| `c4585c5` | Popup simple + filtro cadena — mapa liviano para GitHub Pages |
| `acda017` | Fix SyntaxError lazy popup (BUG-20) |

## Reglas técnicas críticas

**gen_nb02.py — BUG-17**: nunca usar `"""docstrings"""` dentro de `cell_code("""\...""")`. Usar `# comentarios`.

**gen_nb02.py — Escaping CSS en cell_code**: `\'` dentro de `"""\..."""` produce `'` (Python consume el backslash). Para CSS inline en f-strings de CELDA 17: usar **CSS classes + template literals JS** (backtick). NUNCA `style='...'` dentro de Python f-string single-quoted. Ver BUG-20 (SyntaxError lazy popup).

**PROV_NORM**: incluir variantes exactas del maestro. Conocida: `'San juan': 'San Juan'` (j minúscula).

**Reclasificación por coordenadas (CELDA 7)**: `_PROV_BBOX` dict con 24 provincias. Branches con provincia incorrecta → reclasificar por lat/lon, no descartar.

**IPC.xlsx**: columna `date` es `datetime64` (Excel serial). No parsear como texto. Fast path: `pd.api.types.is_datetime64_any_dtype()`.

**Lazy popup Folium**: datos en `<script type="application/json" id="_pd_json">`. JS lee con `JSON.parse(document.getElementById('_pd_json').textContent)`. Evento `popupopen` → `_bPop(key, col_id)` → `e.popup.update()`.

**EANs**: leer como str, `.str.lstrip('0')` para ean_norm, `.str.zfill(13)` para exportar a Excel.

**MIN_PRODUCTOS_PROPIOS**: auto-ajusta a `N_CANASTA // 2` si la canasta tiene pocos productos (evita 0 sucursales válidas).

**Series vacías (PLU codes 27.../28...)**: CELDA 11/12 tienen guards para `serie_nacional_valida` vacía. PLU codes no están en el SEPA histórico.

**Gráfico 2 barras**: ancho = `max(3, int(22/n_series))` días; figura = `max(20, n*2+10)` pulgadas; ticks cada 2 meses si n>5.

**Cache invalida cuando**: cambian los EANs activos (unión de canastas). No invalida cuando cambian solo cantidades.

**Mapa Folium — tamaño**: Popup sin tabla de productos → JSON ~300KB (era 60MB con detalle). Panel de filtros: Canasta + Cadena + Provincia. `apl()` filtra por `className` con AND de provincia y cadena. `setTimeout(1200)` antes de `_initEvt()` evita `mp.on is not a function` en GitHub Pages (race condition con archivo grande).

**Dos valores para canasta Media**: $634.923 (CELDA 8: mediana provincial ponderada por población) vs $639.259 (CELDA 11: mediana nacional por EAN). El documento usa $634.923. La var. mensual +2,84% viene de CELDA 11.

**Patrón geográfico Vulnerable**: para la canasta Vulnerable las más baratas son San Juan y Mendoza (Cuyo), NO Formosa/NEA. Para las otras 5 canastas sí aplica el patrón NEA más barato.

## Canastas especiales — Notas metodológicas

**Celíaca Media** (+9% sobre Media):
- Productos sin TACC disponibles en SEPA con buena cobertura: pasta Blue Patna (score 0.927), galletitas Grandiet/Chalitas, Nesquik sinTACC, Caldo Verdura Knorr, Almidón Maizena
- Sin cerveza de malta (cebada = gluten) → sidra Saenz Briones 1888
- Sin avena (controvertida para celíacos)
- Nesquik sinTACC tiene trazabilidad 82.1% (por debajo del umbral general de 90%)

**Vegana Básica** (−5.5% vs Popular):
- Proteína: porotos × 6 + garbanzos × 4 + Not Chicken × 4
- Bebida vegetal: Ades Soja × 12
- Sin lácteos, carnes, huevos, pescado
- Pasta de trigo incluida (sin huevo = vegana)
- Caldo de Verdura Knorr (no caldo de carne)

## Bugs resueltos (resumen)

BUG-1..14: todos resueltos en nb01 (commit c61416e)
BUG-15: `'San juan'` → `'San Juan'` en PROV_NORM
BUG-16: reclasificación por bbox en lugar de descarte
BUG-17: triple-quote dentro de cell_code
BUG-18: CELDA 11/12 guard para serie histórica vacía
BUG-19: MIN_PRODUCTOS_PROPIOS auto-ajuste
BUG-20: SyntaxError lazy popup — `\'` en `"""\..."""` = `'` (sin escape). Fix: CSS classes + template literals JS. Commit acda017.
BUG-21: JSON popup 60MB → popup simple sin detalle de productos (c4585c5).
BUG-22: `mp.on is not a function` en GitHub Pages → `setTimeout(1200)` antes de `_initEvt()`.
EAN v2→v3: 4 EANs malformados corregidos (78924468→0000078924468, etc.)

## Documento técnico LaTeX — ICR (Overleaf)

Informe de prensa en LaTeX (pdfLaTeX). Nombre del índice: **ICR** (Índice de Consumo Representativo). Estado: en desarrollo activo [2026-06-03].

### Errores pendientes de corregir en Overleaf

**ERROR — Córdoba geográfico** (grave): El texto dice que NEA y NOA, junto con Entre Ríos y **Córdoba** están por debajo del promedio. FALSO: Córdoba = +0,84% sobre el promedio para la canasta Media. Las provincias por debajo del promedio son: NEA (Formosa, Chaco, Misiones, Corrientes), litoral (Entre Ríos, Santa Fe) y AMBA (CABA, Buenos Aires). El NOA está levemente por encima.

**ERROR — Patrón Vulnerable**: el texto dice que el patrón "NEA más barato" se repite en todas las canastas. Para Vulnerable las más baratas son San Juan y Mendoza (Cuyo). Corregir con una oración de excepción.

**Pendiente menor**: `\AutorInforme{Santiago Riverti}` (investigador independiente) no fue definido → portada sin autor.

**Pendiente menor**: `\usepackage{caption}` duplicado en el preámbulo (genera warning en Overleaf).

### Datos verificados (cruzados notebook + .tex exportados)

- $634.923 Media abril 2026 ✅ | $691.836 Celíaca (+9.0%) ✅ | $427.033 Vegana (−5.5%) ✅
- Todas las tablas provinciales (6 canastas × 24 provincias) ✅
- Rankings nacionales por cadena ✅ (Disco $656.205, Hipermercado Libertad $615.172)
- Belgrano case study ✅ | Pinamar ✅ | Costa Atlántica (pendiente verificar en Excel)
- Valores AMBA Disco $660.777, ChangoMas $622.626 (pendiente verificar en Excel)

### Workflow actualización mensual

Con el nb02 ejecutado para el nuevo mes:
1. Ejecutar **CELDA 20** → genera hoja `Valores_Documento` en `canasta_analisis_MMAAAA.xlsx`
2. La hoja tiene columnas: Sección | Variable | Valor_LaTeX | Valor_numero
3. Buscar en `Valor_LaTeX` los nuevos valores y reemplazar en Overleaf
4. Actualizar `\Fecha{...}` y el subtítulo de portada con el nuevo mes
5. Completar manualmente **Belgrano** y **Costa Atlántica** desde hoja `Sucs_Media` (ver abajo)

#### Cobertura detallada de CELDA 20 [2026-06-05]

**CELDA 20 genera automáticamente (print + hoja Valores_Documento):**
- Valores y variaciones mensuales de las 6 canastas
- Provincias: min/max, dispersión interprovincial, rango sucursales (P25, P75)
- Barrios CABA: ranking completo, top/bottom 3, dispersión, promedio CABA
- Cadenas: ranking nacional completo con vs. promedio %; ranking AMBA
- Especiales: prima celíaca %, ahorro vegano %
- Acumulados desde MES_INICIO_GRAFICO (6 canastas + IPC)
- Últimas 3 variaciones mensuales (todas las canastas + IPC general + alimentos)

**NO cubre — requiere lookup manual desde hoja `Sucs_Media`:**
1. **Caso Belgrano**: desglose por cadena dentro del barrio → filtrar `Sucs_Media` por barrio=Belgrano
2. **Tablas Costa Atlántica/Pinamar**: valores por localidad y sucursal → filtrar `Sucs_Media` por localidad
3. **Picos/mínimos históricos**: datos fijos, solo actualizar si el nuevo mes bate récord

## Estado documento técnico LaTeX — abril 2026 [2026-06-05]

**Documento FINALIZADO y publicado.** Errores corregidos en Overleaf:
- ✅ Córdoba clasificada como sobre el promedio (no debajo)
- ✅ NOA clasificado como levemente sobre el promedio (no debajo)
- ✅ ".." doble punto al final del párrafo del mapa corregido
- ✅ "2.368" → "2.373" sucursales uniformizado
- ⚠️ `\usepackage{caption}` duplicado (warning Overleaf, no rompe compilación)
- ⚠️ `\AutorInforme` definido pero sin valor → portada sin autor

## Script 03 — Consolidación diario → semestral [2026-06-23]

`notebooks/03_consolidacion_ultimo_mes.py` (corre LOCAL, no Colab). Convierte el SEPA **diario** (`ultimo_mes.zip`, ~7 GB, carpetas `YYYY-MM-DD/` con un zip por comercio) al formato **semestral wide** que leen los notebooks 01/02. Permite analizar el mes en curso sin esperar la semana que tarda Hacienda en publicar el consolidado.

**Contrato de salida (idéntico al oficial, verificado contra `2026A.zip`):**
- `MMAAAA_pais_parte1COMPLETO.csv.gz` (días 01–15) + `parte2` (16–último)
- Header: `id_comercio,id_bandera,id_sucursal,sucursales_provincia,id_producto,precio_YYYYMMDD,…` (coma)
- Precio: **pesos enteros** (`PRECIO_EN_CENTAVOS=False` desde 2026-06-24 — ver nota CRÍTICA abajo; antes salía en centavos por error). Faltante: `NA`.
- Se empaqueta dentro de `2026A.zip` (nb02 solo lee zips `YYYYA/B` vía `_PAT_SEM`), reemplazando el mes viejo y conservando el resto.

**Trampas resueltas (críticas):**
- `id_sucursal`: el diario rellena con ceros (`004`), el maestro usa `4` → `_norm_suc()` quita los ceros. Sin esto el join geográfico cae a ~70%; con el fix, ~99–100%.
- Unidades: diario y oficial 2026 **ambos en pesos** → salida en pesos sin multiplicar (corregido 2026-06-24).
- **TODO es minorista (no hay mayoristas en ninguna fuente).** El diario no trae unos comercios (ids 2000/3001/etc.) que sí están en los archivos oficiales, pero son comercios minoristas adicionales irrelevantes para la canasta (−0,01%).
- RAM acotada: pivot **por comercio** (pico ~2–3 GB) en vez de pivotear los ~335M registros long del mes de una.

**Esquema diario (pipe `|`):** `productos.csv` = id_comercio|id_bandera|id_sucursal|id_producto|productos_ean|…|productos_precio_lista(idx9)|…  ·  `sucursales.csv` trae `sucursales_provincia` (AR-X, igual que `maestro-provincias.xlsx`).

**Config del script (desde 2026-10, cambio del usuario commiteado el 2026-10-16):** `ZIP_DIARIO` = el zip del mes O la carpeta con las carpetas `YYYY-MM-DD` ya descomprimidas (clase `CarpetaDiaria`); `CARGA_DIR` = carpeta de los semestrales: elige solo `YYYYA.zip` (ene-jun) o `YYYYB.zip` (jul-dic) y si no existe crea uno nuevo con el mes; `OUTPUT_DIR`, `MES_FORZADO`, `LIMITE_COMERCIOS`/`LIMITE_DIAS` (debug). Antes era `SEMESTRE_ZIP_IN` (2026A.zip fijo). Rutas locales: diario en `...\SEPA\sepa_diario_minoristas\`; semestrales en `...\SEPA\SEPA_Bases_Originales\carga\`. Al final imprime los meses que quedaron adentro del zip.

**Dos formas de correrlo:**
- **`03_consolidacion_ultimo_mes.ipynb`** (Colab, el que usa el usuario): sube `ultimo_mes.zip` al entorno `/content/`, ejecuta todo, y `files.download()` devuelve los dos `.csv.gz`. NO monta Drive ni empaqueta el zip — el usuario sube los `.csv.gz` al `2026A.zip` a mano. Generado desde el `.py` extrayendo el bloque de funciones (de `_COLS_PROD` hasta `escribir_parte`).
- **`03_consolidacion_ultimo_mes.py`** (local): mismo motor + empaqueta en `2026A.zip` in-place.

**⚠️ Colab NO sirve para este zip**: la subida de `ultimo_mes.zip` (~7 GB) al panel de Colab falla (la rueda se pone roja; la transferencia navegador→runtime no es resumible y se corta con archivos grandes). **Vía recomendada: el `.py` LOCAL** — no sube nada, procesa el zip del disco. El notebook .ipynb queda igual en el repo por si en el futuro el zip es chico o se sube por Drive (resumible) + mount.

**Cómo corre el usuario el `.py` local** (documentado paso a paso en README, sección "Correrlo localmente"): entorno ya tiene Python 3.14.5 + pandas 2.3.3 + numpy 2.4.6 (no instalar nada). Editar `CONFIGURACIÓN` (ZIP_DIARIO, CARGA_DIR, OUTPUT_DIR) y `python notebooks/03_consolidacion_ultimo_mes.py`. Salida: dos `.csv.gz` + el `YYYYA/B.zip` del semestre actualizado en `OUTPUT_DIR` (oct-26: 2026B.zip con `102026_pais_parte1COMPLETO.csv.gz`).

**Estado [2026-06-23]:** ambos commiteados + linkeados en README. Validados: .py en subconjunto, .ipynb con smoke-test. Join maestro 99–100%.

**✅ CORRIDA REAL DE JUNIO (días 1–23) EXITOSA — `.py` local, 29,7 min:**
- 20 comercios detectados; 19 con datos. **Comercio 36 = "sin datos"** (zip de origen vacío/corrupto en el diario; tampoco aparece en los archivos oficiales del SEPA, no es cadena relevante → ignorar).
- Filas totales: **16.029.900** (producto×sucursal). EANs únicos: **88.444** (la diferencia con catálogos mayores es por cobertura de comercios/meses, NO por mayoristas — todo es minorista).
- Comercios grandes OK: Carrefour(10)=3,79M filas/468s · DIA(15)=4,41M/470s · ChangoMas(11)=2,9M · Cencosud(9)=1,43M. RAM aguantó en 16 GB.
- Salida: `062026_pais_parte1COMPLETO.csv.gz` (140,3 MB, 15 días) + parte2 (124,7 MB, 8 días 16–23). `2026A.zip` actualizado = **1,73 GB** con los 6 meses (ene–jun) intactos.
- Validación del 2026A.zip: header idéntico al oficial, mediana $4.650 (centavos OK), NA día 1 = 9,2% (normal). Tamaño junio ≈ meses oficiales (un poco menos: faltan algunos comercios minoristas ids 2000/3001 + parte2 con 8 días porque junio no cerró).

**Cuando junio cierre (día 30)**, re-correr Script 03 con `ultimo_mes.zip` completo → parte2 tendrá 15 días (16–30).

## ✅ Resultados JUNIO 2026 (nb01 + nb02 end-to-end con datos de Script 03) [2026-06-24]

Pipeline completo validado con el `2026A.zip` que incluye junio (23 días). **Trazabilidad de los EANs de la canasta: 99,7% promedio** (250 únicos, mínima 83,3%) → la calidad del Script 03 es excelente. nb02: factor 100 autodetectado OK, 261/261 EANs con datos, 2.616 sucursales.

Costos nacionales junio 2026 — **NIVEL** (promedio provincial ponderado por población = "cuadro"). El nivel es un snapshot al día 23, válido. **La variación mensual de junio es PRELIMINAR/subestimada por mes parcial (ver análisis abajo).**

| Canasta | Costo jun-2026 (nivel) |
|---|---|
| Vulnerable | $270.580 |
| Vegana Básica | $446.132 |
| Popular | $479.319 |
| Media | $662.441 |
| Celíaca Media | $719.474 |
| Media Alta | $948.549 |

Prima celíaca +8,6% · ahorro vegano −6,92% · dispersión provincial 6,7% (Formosa más barata, Santa Cruz más cara). Patrón NEA-barato/Patagonia-cara confirmado.

**✅ BUG-23 confirmado resuelto en producción** (corrida del 2026-06-24): la serie ahora va `2024-01 → 2026-06` (30 meses, las 6 canastas), Gráficos 1/2/3 incluyen junio, variaciones-3-meses muestran 04/05/06. El caché funcionó como diseñado: reconstruyó 29 meses cerrados + junio fresco; próxima corrida será rápida.

## ⚠️ Análisis: variación de junio salió baja (+0,37% Media) — NO es bug [2026-06-24]

El usuario notó que la serie marcó **Media jun +0,37%** (mayo $659.355 → junio $661.785) mientras el headline/cuadro pasó de mayo $650.925 → junio $662.441 = **+1,77%**. Investigado con datos reales del zip local:

- **Comercios extra DESCARTADO**: recalcular mayo sin los comercios ids 2000/3001 (ausentes en el junio de Script 03) vs con todos da **-0,01%**. (TODO es minorista — no hay mayoristas; esos comercios extra no mueven la canasta.)
- **Causa principal = MES PARCIAL**: la serie compara mayo COMPLETO (31 d) contra junio incompleto (23 d). Probado: mayo recortado a 23 días = $655.529 vs $659.355 completo → **sesgo -0,58%**. Comparando 23d-vs-23d, la variación sube de +0,37% a **+0,95%**.
- **Causa secundaria = dos metodologías**: el "cuadro" (mediana por sucursal ponderada por población, CELDA 8) ≠ la "serie" (mediana nacional por EAN, CELDA 9/11). Por eso cuadro +1,77% vs serie +0,95% (ya corregida por días). Ambas válidas, miden distinto. El cuadro TAMBIÉN sufre el sesgo de mes parcial.

**Conclusión**: el código está bien; la variación mensual de un mes parcial está subestimada y NO debe reportarse hasta cerrar el mes. El NIVEL ($662.441) sí es un snapshot válido.

## Feature: detección de MES PARCIAL en nb02 [2026-06-24]

`gen_nb02.py` CELDA 6: lee los headers del mes actual, cuenta días-columna `precio_YYYYMMDD` y compara con `calendar.monthrange`. Define globals `MES_PARCIAL`, `DIAS_CARGADOS`, `DIAS_MES`, `SUFIJO_PARCIAL`. Si parcial:
- Print de advertencia en CELDA 6 y en el RESUMEN.
- Título rojo en Gráficos 1 y 2 ("Último mes PARCIAL — N/M días · variación preliminar").
- Nota al pie roja en Gráfico 3 + sufijo en Valores_Documento (Mes y Var. mensual media → "⚠️ PRELIMINAR").

Detección validada (jun 23/30=parcial; may 31/31, jun 30/30, feb 28/28 = completos).

## BUG-23 — Serie/gráficos no incluían el mes en curso [2026-06-24]

`gen_nb02.py` CELDA 9. Con junio cargado, los cuadros/rankings mostraban junio pero los **Gráficos 1/2/3 + acumulados/variaciones** terminaban en mayo (serie `2024-01 -> 2026-05`). Causa: el caché `hist_union_<hash>.parquet` se identifica solo por EANs; agregar un mes no cambia el hash → cargaba caché viejo. Agravante: cacheaba el mes en curso, que crece día a día → quedaba congelado.

**Fix (CELDA 9 reescrita):** caché solo de **meses cerrados** (incremental, lee solo los que faltan) + **mes en curso SIEMPRE releído fresco** (nunca cacheado) → usa los días vigentes. El caché viejo se reutiliza para meses cerrados → primera corrida post-fix es rápida (solo relee el mes en curso). Helper `_leer_mes_hist(_lbl)` + `_mapa_mes` (mes→zip/archivos). `_mes_actual = _meses_disp[-1]`.

Todo (gráficos, tablas, acumulados, Excel) deriva de `serie_nac_dict`/`.iloc[-1]` → con la serie corregida, todo incluye el mes en curso. El merge serie×IPC es `how='left'` → el mes en curso se mantiene aunque el IPC de INDEC todavía no exista (la línea de canasta llega al mes, la del IPC corta donde haya dato). Los cuadros/rankings/barrios ya usaban bien los días vigentes (se calculan directo del archivo del mes). Bonus: ids de celda del notebook ahora deterministas (md5) para evitar "drift" espurio al regenerar.

## Notebook 04 — Precios por selección geográfica [2026-06-24]

`notebooks/04_precios_seleccion.ipynb` (Colab) + generador `gen_nb04.py`. Exporta `precios_seleccion_YYYY-MM.xlsx` con los precios diarios del último mes para los supermercados a ≤ X km de un punto (lat/lon).
- Config: `PUNTO_LAT/PUNTO_LON` (default -37.115479, -56.886020 = Pinamar), `DIST_MAX_KM` (20), `INCLUIR_METADATA`, `MAX_SUCURSALES`.
- Hojas: `Sucursales` (índice con distancia) + una por sucursal (EAN+desc+marca+rubro + 1 col por día) + `General` (producto × super, precio promedio del mes, vacío si el super no lo tiene, + `promedio_general`).
- Distancia haversine; lee `carga/` en Drive; maestros desde GitHub.
- **Cruce de metadata: la clave EAN del Maestro de Productos es `producto_sepa_id`** (NO `producto_ean`, que es un flag 0/1). Cruce ~91% de productos.
- **Factor robusto**: mediana GLOBAL del mes (muestra de todas las filas antes de filtrar por sucursal), no del subconjunto (un subconjunto sesgado podía caer del lado equivocado del umbral 10.000). Precios ≤ 0 → NaN.
- parte1/parte2 se combinan por (sucursal, producto) con `groupby().first()` (unión de columnas de día).
- Validado end-to-end local contra mayo (12 sucursales en Pinamar/Madariaga/Villa Gesell, factor ÷1 pesos, 22.684 productos, descripción 91%).

## ⚠️ CRÍTICO: los semestrales oficiales 2026 están en PESOS, no centavos [2026-06-24]

Verificado con datos reales: `precio_20260501` mediana global = **4.400** (p25 2.349, p75 9.709), producto ref 7790132098459 = **1.695**. O sea **los .zip oficiales 2026 (ene–may) están en PESOS** (≈ misma escala que el diario, mediana ~3.990). Mi suposición previa (centavos) era por una muestra sesgada (primeras filas de un comercio caro).

Era un bug en Script 03: multiplicaba el diario ×100 asumiendo oficial=centavos → junio quedó 100× respecto de ene–may. No rompía resultados (nb01/nb02/nb04 autodetectan el factor POR mes), pero era inconsistente.

**✅ RESUELTO [2026-06-24]**: Script 03 (`.py` + `.ipynb`) ahora usa `PRECIO_EN_CENTAVOS=False` → exporta en PESOS, homogéneo con ene–may. Docs (README, docstrings) corregidos. **PENDIENTE del usuario**: el junio que ya subió a Drive sigue en centavos (lo salva el autodetect); cuando regenere junio (cerrado) o suba julio con el Script 03 corregido, saldrá en pesos. Ideal: regenerar junio una vez para dejar 2026A 100% homogéneo. (La doc del factor pre-2025 sí era centavos; 2025B+ es pesos.)

## ✅ Verificación estructural Script 03 vs oficial SEPA [2026-06-24]

**Objetivo del usuario:** correr Script 03 LOCAL el último día de cada mes y obtener
`MMAAAA_pais_parte1COMPLETO.csv.gz` + `parte2` con la **misma estructura** que publica
Hacienda ~10 días después del cierre. Verificado contra datos reales (NO contra la memoria):
se compararon los 5 meses oficiales del `carga/2026A.zip` (ene–may, parte1+parte2) entre sí
y contra el junio generado por Script 03.

**Resultado: estructura idéntica y replicable.** Tabla de auditoría de headers:

| Archivo | Total cols | Base 5 OK | Días | Anomalía |
|---|---|---|---|---|
| Oficial ene/mar/may p1 | 20 (may 21) | ✅ | 01–15 | may: día 10 duplicado |
| Oficial feb/abr p1 | 20 | ✅ | 01–15 | — |
| Oficial p2 (varía) | 18–21 | ✅ | 16–fin | — |
| **Generado jun p1** | **20** | ✅ | 01–15 | — |
| **Generado jun p2** | 13 (parcial, 8 días) | ✅ | 16–23 | mes en curso |

**Confirmaciones (todo verificado con lectura real de los .csv.gz):**
- **Columnas base idénticas siempre**: `id_comercio,id_bandera,id_sucursal,sucursales_provincia,id_producto`, ese orden, en los 12 archivos.
- **parte1 = siempre 5 base + 15 días (01–15) = 20 columnas.** El junio generado da 20, igual que ene/feb/mar/abr.
- **parte2 varía con el largo del mes Y ESO ES CORRECTO** (no es bug): el propio SEPA varía — feb=13 cols (28 d), abr=15 (30 d), ene/mar/may=16 (31 d). Junio cerrado (30 d) tendrá días 16–30 = 15 días → 20 cols, idéntico a abril. El junio actual tiene parte2 de solo 8 días (16–23) porque se corrió el día 23 (mes en curso).
- **Separador coma, faltante `NA`, gzip, provincia `AR-X`**: todo coincide. (Oficial usa `NA` para faltantes, verificado: ~1,8% de celdas; sin vacíos `''`.)
- **Escala = PESOS**: mediana oficial mayo = **$4.450** (p25 $2.400, p75 $9.619). Por comercio: 10→$3.990, 11→$10.229, 2→$4.450 (precios sensatos de góndola en pesos). El código actual de Script 03 (`PRECIO_EN_CENTAVOS=False`) produce esa misma escala.

**Única "diferencia" — la pone el SEPA, no el script:** el mayo oficial trae el día 10 **duplicado** (`precio_20260510.x` y `precio_20260510.y`, sufijos tipo merge de R) → 16 cols de precio en vez de 15. Es un defecto de compilación de Hacienda. Script 03 NUNCA reproduce eso: emite una columna limpia por día. Los notebooks leen ambos sin problema (toman todas las columnas `precio_*`).

**Diferencias menores e inocuas (los notebooks normalizan):**
- `id_producto`: el oficial guarda el EAN crudo de **largo variable (8–20 dígitos**, moda 13); Script 03/diario lo emiten con ceros a 13 (`0000040084107`). Tras `lstrip('0')` de los notebooks ambos coinciden. No tocar.
- Decimales: ~5,6% de los precios oficiales traen 2 decimales (ej. `549999.02`); Script 03 redondea a entero (`Int64`). Diferencia < $1/producto → despreciable.

**⚠️ Recordatorio de unidades:** el junio en `salida_consolidada/` (y el junio dentro del `2026A.zip` ya subido) son de la corrida del 23-jun, **en CENTAVOS** (×100 exacto: comercio 10 generado $399.000 vs oficial $3.990). El código YA está corregido (pesos); al regenerar el día 30 saldrá homogéneo. El autodetect ÷100 por mes de los notebooks lo salva mientras tanto.

**Conclusión:** Script 03 NO requiere cambios — estructura y escala correctas. El flujo del usuario (correr el día 30, localmente) producirá archivos estructuralmente idénticos al oficial del SEPA.

## nb04 — Exclusión de comercios + pestaña analisis_comparativo [2026-06-30]

Cambios en `gen_nb04.py` (regenera `04_precios_seleccion.ipynb`; el usuario commitea y corre en Colab desde el badge del README).

**1. Exclusión de comercios (estaciones de servicio):** CONFIG `EXCLUIR_COMERCIOS = ['3','19']`. Se filtran en CELDA 4 (tras el radio, antes del cap `MAX_SUCURSALES` y antes de leer precios) → salen de **todo** el Excel (hojas por sucursal, General y las comparativas). Comercio 3 = "Cadena 3", comercio 19 = "Comercio 19".

**2. Tres hojas nuevas** (criterio elegido por el usuario: **unidad = ambas (cadena + sucursal)**, **comparabilidad = intersección estricta**):
- `analisis_comparativo` (CELDA 7): matriz **rubro × cadena** con el costo de canasta = suma de precios de los EANs presentes en **todas** las cadenas (config `MIN_CADENAS_COMPARABLE=0`; mínimo forzado 2 → nunca compara un producto de un solo super). Precio de un EAN por cadena = **promedio de sus sucursales** dentro del radio. Cols: `n_productos`, una por cadena, `promedio_cadenas`, `cadena_mas_barata/cara`, `costo_*`, `ahorro_vs_prom_pct`, `brecha_pct`. Fila `TOTAL` = canasta de todos los rubros comparables.
- `resumen_general`: ranking de cadenas por canasta total (col `rubros_es_mas_barata`, `vs_promedio_pct`).
- `comparativo_sucursal`: mismo set comparable por sucursal (`precio_prom_producto` = media de los comparables que tiene, robusto a faltantes; `cobertura_pct`, `distancia_km`, `ranking_en_rubro`, `vs_mejor_pct`).

**3. Reestructura de celdas:** CELDA 6 ya NO escribe/descarga (solo arma `hojas`, `general`, `df_index`). CELDA 7 = análisis. **CELDA 8** = escribe TODAS las hojas (comparativas primero, tras `Sucursales`) y descarga. Notebook pasó de 7 a 9 celdas.

**Validado:** JSON OK, 9 celdas compilan, smoke test con datos sintéticos (promedio por cadena correcto, EAN de un solo super excluido, rankings y TOTAL consistentes). Sufijos de columnas `_pct` (no `%`) para evitar líos. Pendiente: el usuario commitea y corre en Colab.

## Notebook 05 — Evolución de productos individuales [2026-07-07]

Herramienta nueva (`notebooks/gen_nb05.py` → `05_evolucion_productos_representativos.ipynb`, 21 celdas). Pedido del usuario: mismo análisis que nb02 (evolución vs IPC, provincias, mapas, rankings, mapa Folium) pero por **producto individual** en vez de canasta ponderada — ej. seguir Coca-Cola y Fernet por separado, no agrupados.

**Diseño — clon adaptado de `gen_nb02.py`, no una herramienta desde cero:**
- **CELDA 1 (config)**: `EANS_INPUT = '7790895000782, 7790085000010, ...'` — string separado por coma, **sin límite de cantidad**. Se parsea en la CELDA 4 (`re.sub(r'\D','',e)` tolera espacios/guiones, `lstrip('0')` normaliza, dedupe silencioso).
- **CELDA 3 (maestros)**: además del maestro de sucursales/cadenas/provincias (idéntico a nb02, mismos `PROV_NORM`/`PESOS_POBLACION`/`NOMBRES_COMPUESTOS` ya validados), suma la carga de `Maestro de Productos Interno.xlsx` (clave `producto_sepa_id`, **no** `producto_ean`) con el mismo patrón que `gen_nb04.py` (`dtype=str` + `usecols` — evita el bug de floats tipo "40084107.0" en el EAN). `leer_maestro()` ahora acepta `**kwargs` y hace `urllib.parse.quote()` del nombre de archivo (necesario porque "Maestro de Productos Interno.xlsx" tiene espacios; nb02 no lo necesitaba porque solo baja el maestro de sucursales, sin espacios).
- **Cada producto = una "canasta" de 1 EAN, cantidad=1**: sin imputación por mediana nacional — una sucursal solo cuenta para un producto si efectivamente lo vende. Colores/estilos de línea/marcadores se generan dinámicamente (paleta `tab20` cíclica) en vez de los 6 fijos de nb02.
- **CELDA 15 (cobertura)**: a diferencia de nb02 (usa la primera canasta como referencia), acá se calcula sobre la **unión de todos los productos consultados** (más representativo cuando los productos son independientes).
- **CELDA 20 (valores resumen)**: reescrita **genérica**, sin ningún ID de producto hardcodeado (a diferencia de la CELDA 20 de nb02, que asume que existe `cantidad_03`/Media) — itera sobre `_prods_con_datos` y calcula todo (más caro/barato, brecha, dispersión provincial, cadenas, acumulados) sin asumir qué productos están presentes.
- Se **omitió** el equivalente a la CELDA 21 de nb02 (diagnóstico de trazabilidad contra la hoja "Candidatos" de nb01): no aplica porque acá no hay Excel de candidatos, los EANs se tipean a mano.

**Validación exhaustiva (no fue solo smoke test):**
1. Las 20 celdas de código compilan (`compile()` individual, sin errores de sintaxis).
2. Se armó un **dataset SEPA sintético completo** (6 sucursales, 3 comercios/cadenas reales, 3 meses de ZIPs semestrales con parte1/parte2, maestro de productos, IPC.xlsx, ar.json minimal) y se **ejecutaron las 20 celdas reales del notebook generado, en secuencia, contra ese dataset** — no fue una revisión de código nomás, corrió el pipeline completo end-to-end.
3. Este test end-to-end **encontró y permitió corregir 2 bugs reales antes de commitear**:
   - **CELDA 9**: un producto con CERO datos históricos (EAN inexistente o mal tipeado, caso realista dado que acá el usuario tipea EANs a mano) hacía que la agregación quedara con dtype `object` en vez de numérico → `.round()` explotaba con `TypeError`. Fix: guard explícito que arma una serie vacía con columnas tipadas cuando `_dh` (datos históricos filtrados a ese EAN) está vacío, antes de intentar el `.map()`/`.round()`.
   - **CELDA 19 (Excel)**: los nombres de hoja `Prov_/Rank_/Sucs_{producto}` se truncaban a 31 caracteres (límite de Excel) **después** de anteponer el prefijo, lo que en teoría podía hacer coincidir dos productos con descripciones largas casi idénticas. Fix: un único set de nombres-ya-usados compartido entre los tres prefijos, con dedupe en el nombre final (no en el nombre base).
   - Tras los fixes, el test end-to-end volvió a correr limpio, incluyendo casos borde: producto excluido por `CADENAS_FILTRAR`, producto sin metadata en el maestro (fallback a mostrar el EAN), producto con datos parciales (mes en curso), y mes parcial (15/31 días, detectado y marcado igual que en nb02).
4. Se verificó a mano el `.tex` generado por la CELDA 13 (tabla LaTeX): la fila de encabezado sale con `\\` simple (correcto) — deliberadamente reescrita usando f-strings en **todas** las filas (encabezado incluido) para no repetir el bug de escape mixto raw-string/f-string que se encontró en la CELDA 13 de nb02 (ver auditoría de nb02 más abajo/arriba en esta sesión).
5. Se confirmó que el `.ipynb` commiteado es **byte-a-byte idéntico** a lo que generó el script y a lo que se testeó (regenerado y diffeado antes de escribir al repo).

**README actualizado**: nueva fila en la tabla de notebooks + sección detallada "Evolución de productos individuales — `05_evolucion_productos_representativos`" + entrada en "Estructura del repositorio".

**⚠️ BUG #3 encontrado tras el primer uso real (mismo día, corregido)**: el usuario corrió nb05 con Coca-Cola/Fernet y encontró caídas de precio ~100x en meses puntuales. Causa: la detección del factor centavos/pesos usaba la mediana de **solo los EANs pedidos por el usuario** — robusta en nb02 (40-75 productos) pero frágil con 1-2 productos. El "ref_e" de respaldo copiado de nb02 quedaba muerto porque el CSV ya se filtraba a los EANs del usuario antes de buscar la referencia. Fix: `REF_EANS_FACTOR` (mismos 3 EANs que usa nb02) ahora se lee siempre junto con los EANs del usuario, y el factor se ancla a esa referencia (con fallback a la muestra propia si no aparece ese mes). Aplicado en CELDA 6 y CELDA 9. Ver detalle completo en el HANDOFF de arriba. **Validado con caso dirigido** (sin fix: $8.500, con fix: $85, correcto) + re-corrida completa del smoke test end-to-end.

**Pendiente:** el usuario tiene que volver a abrir el notebook desde el badge de Colab (o refrescar la copia en Drive), completar `EANS_INPUT` con los EANs reales, y confirmar que la serie ya no cae en esos meses — no se pudo probar con datos reales de Drive (los tests fueron con datos sintéticos locales).

## Pendientes próxima sesión [actualizado 2026-07-07]

1. **nb05 — confirmar el fix del factor con datos reales**: correr en Colab con Coca-Cola/Fernet (o los EANs que se quieran) y verificar que ago-nov 2024 y jun-2026 ya no caen ~100x.
2. **Bug de LaTeX en nb02 CELDA 13** (encontrado 07-jul, NO corregido — el pedido fue solo diagnóstico): la fila de encabezado de `tabla_canasta_*.tex` sale con `\\` duplicado, rompe la compilación en Overleaf si se usa ese archivo directo. Fix sencillo si el usuario lo pide (usar f-strings consistentes, igual que se hizo en nb05).
3. **Cierre de junio (día 30)**: re-correr Script 03 LOCAL con el `ultimo_mes.zip` completo (junio cerrado, en PESOS) → reemplazar en `2026A.zip` → re-correr nb01 (cargar cantidades a mano) + nb02. Con el mes completo desaparece el aviso "parcial" y la variación mensual se firma en su valor real. **Estado sin confirmar** (no hay evidencia en git de que se haya hecho).
4. **(Opcional) Homogeneizar 2026A**: si se quiere, regenerar junio en pesos ya mismo y reemplazarlo (el junio actual quedó en centavos; el autodetect lo procesa bien, no afecta resultados).
5. **Mapa GitHub Pages** (nb02 CELDA 17): descargar HTML → subir `index.html` al repo `mapa_precios_minoristas`.
6. **Documento LaTeX (Overleaf)**: copiar `Valores_Documento` del `canasta_analisis`; completar Belgrano y Costa Atlántica desde `Sucs_Media`.
7. **Seguridad**: rotar el PAT de GitHub (expuesto dos veces: 24-jun y 07-jul).

## Notebook 07 — Canastas alternativas (Popular/Media/Ejecutiva) semanales + frescos [2026-09-01]

`notebooks/gen_nb07.py` → `07_evolucion_canastas_alternativas.ipynb` (15 celdas). Pedido: mismo análisis que nb02 pero (1) 3 canastas socioeconómicas Popular/Media/Ejecutiva, (2) granularidad **semanal** (ISO week), (3) desagregación **por rubro** con drill-down (Carne es un rubro), (4) **suma frescos** (carne, frutas, verduras, huevos), (5) vs IPC, (6) imprime diagnósticos para refinar iterando.

**Mapeo confirmado con el usuario:** Popular=CANASTA_2_POPULAR, Media=CANASTA_3_MEDIO, Ejecutiva=CANASTA_4_MEDIO_ALTO (respeta percentiles Q2 / Q3-Q4 / Q5). Se descartaron Vulnerable/Celíaca/Vegana para nb07.

**Composición HÍBRIDA (decisión de diseño clave):**
- **Empaquetados por EAN**: de la hoja `Productos unicos` del `canasta_representativa_*.xlsx`, columnas `cantidad_01/02/03`. OJO: esas columnas estaban VACÍAS; se poblaron desde las 3 listas hardcodeadas del usuario (matcheo por EAN → 208/208 productos matchearon, solo 1 con baja comparabilidad: Postre Serenito). Archivo entregado: `canasta_representativa_2026-08_poblada.xlsx` (el usuario lo sube a Drive).
- **Frescos por TIPO/nombre**: el EAN de balanza (prefijo GS1 '2…') cambia por cadena → NO se puede seguir un EAN. Se seleccionan por **regex de nombre** (con `\b` borde de palabra para evitar camPERA→pera) sobre el maestro SEPA completo (motor de nb06). Precio del tipo por sucursal/semana = mediana de las variantes presentes, normalizado a **$/kg** (grams de presentación) o **$/docena** (unidades). Config en `TIPOS_FRESCOS` (CELDA 1): 20 tipos (6 frutas, 8 verduras, 5 carne, huevos), editable.

**Metodología de costo (CELDA 8, vectorizada):** por sucursal-semana, ítem presente usa precio de la tienda, ítem faltante se imputa con la MEDIANA NACIONAL de esa semana (truco: `costo = Σ_presentes(precio_tienda×qty) + [Σ_todos(nac×qty) − Σ_presentes(nac×qty)]`, por rubro). Serie nacional = mediana Y promedio(sin outliers) entre sucursales. Filtro de cobertura: sucursal cuenta si tiene ≥ FRAC_PRODUCTOS_MIN (0.5) de los empaquetados.

**Electrodomésticos/durables: EXCLUIDOS** (evidencia: Informática/Climatización/Cocinas/TV/Heladeras tienen mediana n_cadenas=1, pocas provincias → romperían representatividad geográfica y serie temporal). Solo 29% de durables son geográficamente comparables vs 41% de alimentos.

**Diagnósticos (CELDA 13):** imprime cobertura por EAN (n_cadenas/n_provincias/n_sucursales último mes), flags SIN-datos y baja-comparabilidad, y cobertura por tipo fresco (nº variantes capturadas). El usuario copia esos bloques para refinar. Excel con 27 hojas (Resumen, Sem_*/Mes_*/vsIPC_* por canasta, Rubro_sem_*, Comp_rubro_*, Detalle_* drill-down por producto, Prov_*, Cadena_*, Cobertura_emp, Cobertura_frescos).

**Validación:** las 15 celdas compilan; test end-to-end sintético (2 cadenas × 3 provincias × 3 meses, frescos con EAN distinto por cadena) corre completo — frescos por tipo capturados y normalizados OK ($/kg y $/docena), rubro Carne desagregado, vs IPC, Excel generado. Se corrigió `matplotlib.cm.get_cmap` → `plt.get_cmap` (removido en mpl 3.9). Reusa raw strings `r'''...'''` en el generador (evita el doble-escape de regex que rompió celdas en nb06).

**Requiere en Drive:** `carga/` con ZIPs SEPA + `IPC.xlsx` + `maestro_sepa_completo.csv.gz` (del Script 03) + `carga/output_canasta/canasta_representativa_*.xlsx` con `Productos unicos` poblada.

**Pendiente:** el usuario sube el Excel poblado + `maestro_sepa_completo.csv.gz` a Drive, corre nb07 en Colab con datos reales, y pasa los diagnósticos de cobertura para afinar reglas de frescos y cantidades (quantities alineadas a IPC son un default editable). Mapas coropléticos/folium NO se clonaron de nb02 (se pueden agregar después).

## nb07 — 4ª canasta (Tecnológica) + canastas ancladas a cobertura real [2026-09-03]

Pedido: generar las canastas Popular/Media/Ejecutiva (+ una **Tecnológica** nueva en `cantidad_04`) para cargar en la hoja `Productos unicos`, con **productos homogéneos** (EAN comparable entre cadenas), desagregado por rubro estilo IPC, y dejar nb07 listo para correr en Colab.

**Hallazgo clave:** las canastas curadas desde el *Maestro de Productos Interno.xlsx* fallaban contra el universo real: de 104 EANs, 42 no existían en `Productos unicos` y la mayoría de los presentes tenían **n_cadenas=1** (no comparables). Un EAN específico suele estar en pocas cadenas. **Solución:** elegir por **cobertura real** desde la propia hoja `Productos unicos` (columnas n_cadenas/n_provincias/n_sucursales), exigiendo **cad≥4**. Resultado: **90 EANs, casi todos cad=5 / 24 provincias / miles de sucursales**.

**Entregables** (en `docs/canastas_alternativas/`): `cantidades_dict.py` (dict `CANTIDADES` por sepa_id→cantidad_01..04), `cantidades_productos_unicos.csv` (paste-ready + cobertura), `cantidades_detalle.csv`. Escalera de calidad Popular=2ª marca / Media=líder / Ejecutiva=premium; cantidades mensuales familia-4 escalonadas (tabla `QTY` del builder `scratchpad/build_real.py`). Frescos (frutas/verduras/carne/huevos) siguen por `TIPOS_FRESCOS` (nombre), la Tecnológica no lleva frescos.

**Cambios en `gen_nb07.py`** (regenerado, 16 celdas, compila):
- `CANASTA_COLS` suma `cantidad_04→'Tecnológica'`; `CANASTAS_SIN_FRESCOS={'Tecnológica'}`; colores/markers.
- Frescos mapeados por **nombre** (`_FRESH_POS`), no por índice activo (robusto a la 4ª canasta); Tecnológica=0 frescos. Fix del `Resumen` (usaba índice posicional → IndexError con 4 canastas).
- **Salida a carpeta nueva `output_canasta_alternativa`** (`RESULTS_DIR`): Excel de resultados + caché. La ENTRADA (canasta_representativa_*.xlsx) sigue en `output_canasta`.
- Nueva **CELDA 15 "REPORTE PARA CLAUDE"**: imprime costo/var/acumulado/vs-IPC/composición por rubro + flags de cobertura, en texto plano para copiar y pasar.

**Durables/tecnología**: en SEPA tienen baja cobertura (n_cadenas 4, pocas sucursales ~200-350). Se arma como bundle informativo (qty=1 c/u); vigilar en la 1ª corrida si `FRAC_PRODUCTOS_MIN=0.5` la deja rala.

**Pendiente del usuario:** cargar cantidad_01..04 en `Productos unicos`, subir Excel a `output_canasta`, correr nb07 desde el badge de Colab del README, y pasar el bloque "REPORTE PARA CLAUDE" + `Cobertura_emp` para afinar.

## nb07 — loader de Colab + docs actualizados; a la espera de la 1ª corrida real [2026-09-03]

- **Canastas ancladas a cobertura real confirmadas** con la hoja `Productos unicos` real (2026-08, 59.123 productos con columnas de cobertura). Los 90 EAN elegidos: todos cad≥4 (casi todos cad=5 / 24 provincias). Entregables en `docs/canastas_alternativas/` (dict, CSV paste-ready, detalle, README).
- **Loader de Colab** (`docs/canastas_alternativas/cargar_en_productos_unicos.py`): script autónomo (90 EAN embebidos) que carga `cantidad_01..04` en la hoja `Productos unicos` de un Excel subido, limpia las columnas primero y reporta cobertura + EAN faltantes. (El usuario probó primero un loader de 6 canastas ENGHo, pero se descartó: no coincidía con `CANASTA_COLS` de nb07 y dejaba afuera cantidad_05/06.)
- **Docs actualizados** (2026-09-03): `CONTEXTO.md` §2f (4ª canasta + cobertura real + output_canasta_alternativa + CELDA 15), `BUGS_Y_MEJORAS.md` (entrada 2026-09-03), `canastas_alternativas/README.md` (loader + flujo).
- **Estado**: nb07 commiteado y verificado (16 celdas, compila; RESULTS_DIR→output_canasta_alternativa; cantidad_04→Tecnológica; CELDA 15 "REPORTE PARA CLAUDE"). **Insumos en Drive**: ZIPs SEPA + Excel con cantidades en `carga/output_canasta/` (ENTRADA) + IPC.xlsx (opc) + maestro_sepa_completo.csv.gz (opc, mejora frescos).
- **PENDIENTE**: el usuario corre nb07 en Colab y pasa el bloque "REPORTE PARA CLAUDE" + `Cobertura_emp`/`Cobertura_frescos` → analizar y ajustar cantidades/composición. Vigilar Tecnológica (puede quedar rala por `FRAC_PRODUCTOS_MIN=0.5`).

## nb02 — Excel "datos_econometria" semanal+mensual por nivel [2026-09-03]

Pedido: nuevo Excel `datos_econometria_{MES}.xlsx` (en `output_canasta` del Drive) con series
para econometría avanzada: costo de las **6 canastas** + precio de **10 productos** elegidos,
frecuencia **SEMANAL (ISO)** y **MENSUAL**, a nivel **nacional (ponderado población) / provincia /
cadena**, historia completa.

**Clave**: nb02 era 100% mensual y el detalle geográfico existía SOLO para el mes actual (CELDA 6
descarta el día). Se agregó un **motor nuevo autónomo** (CELDA 22–23 de `gen_nb02.py`) que relee
todos los ZIPs **conservando el día**, agrega por (sucursal, ean, semana/mes), imputa faltantes con
la referencia nacional del período (truco nb07), y agrega a provincia/cadena/nacional. Caché por mes
cerrado (`econ_{hash}.parquet`), mes en curso fresco. Salida **tidy/long** (6 hojas + Diccionario).

- **Config** `PRODUCTOS_ECONOMETRIA` (EAN→nombre) editable arriba de CELDA 22; default de 10 EAN
  verificados (Coca, leche, yerba, aceite, fideos, arroz, azúcar, café, lavandina, Pepsi). **El
  usuario va a pasar sus 10 EAN reales (p.ej. Fernet Branca 750)** para reemplazar el default.
- **Fix semanas de borde**: cada semana ISO se asigna a su mes "dueño" (jueves ISO) para no
  duplicar fragmentos entre archivos mensuales.
- **Validado** con dataset sintético: imputación, provincia (P1=310,P2=340), nacional ponderado
  (320), producto nacional (110), serie semanal y variación %, export a Excel — todos los asserts OK.
- Reusa: `CANASTAS`, `suc_geo_clean`, `PESOS_POBLACION`, `normalizar_ean`, `_pmean`, funciones de
  lectura de ZIP. nb02 lee la hoja **Selección** (no Productos unicos) → las 6 canastas deben estar
  cargadas ahí.

**PENDIENTE**: usuario pasa los 10 EAN → los embebo y re-pusheo; después corre nb02 y revisa.

## nb07 — FIX OOM: colapsar frescos a TIPO en la lectura [2026-09-03]

Síntoma: el usuario corrió nb07, leyó los 31 meses cerrados (~2 hs) y **crasheó por RAM** al
concatenar. Causa: `datos_sem` acumulaba sucursal×EAN×semana con **8.415 EANs de frescos**
(variantes de balanza) × 3.600 sucursales × 31 meses → decenas de millones de filas.

Fix (CELDA 7): nueva `_colapsar(_df)` que colapsa los frescos a su **TIPO** (20) ya en la lectura
mensual — empaquetado item=EAN (90), fresco item=TIPO normalizado a $/kg o $/docena (mediana de
variantes). `datos_sem` pasa de ~8.500 items a ~110 (**77x menos filas**). Caché bumped a
`sem_{hash}_v2.parquet` (esquema item/price). CELDA 8 usa `sval` directo (sin re-normalizar).
CELDA 13 usa `datos_ult_raw` (crudo por-EAN del último mes) para preservar los diagnósticos por
variante. `gc.collect()`/`del` por mes. Validado: `_colapsar` sintético (Banana 2200 $/kg = median
2000/2400), compila 15 celdas, sin refs viejas a datos_sem['ean_norm'].

Nota: el fix arregla la RAM, NO el tiempo de lectura (~2 hs releyendo ZIPs es inherente); pero
ahora completa y **guarda el caché v2** → reruns rápidos. El caché viejo (per-EAN) no se salvó
(OOM antes del save), así que hay que rehacer la lectura una vez.

## nb07 — FIX precios de frescos inflados (selección por categoría) [2026-09-03]

1ª corrida real OK (sin OOM, 1h08, 140 semanas, 3.065 suc, 0 items sin datos). PERO varios
**precios de frescos salían inflados 3-10x**: Banana $16.055/kg, Cebolla $18.356, Papa $11.615,
Zapallo $15.359, Pollo $17.925, Carne picada $29.990.

Causa (diagnóstico con el maestro): la **selección por nombre era demasiado permisiva** — capturaba
procesados con el nombre de la fruta/verdura (jugo en polvo "banana", sazonador "cebolla", ñoquis de
"papa", comida de perro sabor "pollo", suplementos whey, jabón/pintura "manzana"...), todos de pocos
gramos → $/kg altísimo que inflaba la mediana (60-63% de las "variantes" eran basura).

Fix (CELDA 4-5): (a) se lee `categoria` al maestro; (b) los candidatos frescos ahora exigen
**categoría de fresco real** (`Frutas y Verduras` / `Carnicería` / `Huevos`) **O categoría desconocida**
(EANs SEPA-only de balanza que cambian por cadena y no están en el maestro interno); (c) **piso de
gramos ≥250** para kg. Así se descarta el ruido categorizado sin perder los balanza SEPA-only.
Simulado sobre el maestro: los 20 tipos quedan como fresco real a ~1 kg (Banana Ecuador 1 Kg, Cebolla
Morada 1 Kg, Cuarto Trasero Pollo 1 Kg, Carne Picada 1 Kg, Huevos 30 Un). Compila 15 celdas.

Requiere **re-correr nb07** (cambia EANS_FRESCOS → cambia el hash del caché → re-lee ~1h, pero el
universo de frescos es más chico → más rápido y con precios correctos).

## nb07 — canasta más completa: 5ª canasta Representativa + frescos ampliados + región [2026-09-03]

Pedido del usuario: canasta más completa/representativa (más productos), frescos por sucursal
(EAN cambia por cadena — ya funcionaba así), y desagregar por región. Respondió: **las tres**.

Implementado en `gen_nb07.py`:
- **5ª canasta `Representativa`** (`cantidad_05`): consumidor "promedio", marcas líderes, cantidades
  típicas (deriva del producto de Media). `CANASTA_COLS` + `_FRESH_POS['Representativa']=3` + colores.
  Las tuplas `qty` de `TIPOS_FRESCOS` pasaron a 4 elementos (Popular, Media, Ejecutiva, Representativa).
- **Frescos ampliados de 20 a 33 tipos**: +Frutilla/Uva/Durazno/Ciruela, +Acelga/Espinaca/Choclo/
  Brócoli/Ajo, +Matambre/Vacío/Osobuco/Roast beef. (Los nuevos pueden tener cobertura baja; el
  diagnóstico los marca.)
- **Región**: `REGION_PROV` (5 regiones: Centro/Pampeana, NOA, NEA, Cuyo, Patagonia). `region_dict`
  (snapshot último mes) + `serie_region_dict` (semanal) + hojas `Region_*`/`RegionSem_*` + línea en el
  REPORTE PARA CLAUDE.
- **Empaquetados expandidos de 90 a 124** (117 alimentos/bebidas/limpieza/higiene + 7 durables),
  todos cad≥4, resueltos contra el universo real (`scratchpad/build_real2.py`). Más variedad: 2 tipos
  de fideos, harina leudante, polenta, avena, cacao, mate cocido, leche descremada, yogur bebible,
  crema, postre, fiambre, hamburguesas, choclo, legumbres, gaseosa lima-limón, agua saborizada, jugo
  listo, ketchup/mostaza, suavizante, rollo cocina, bolsas, cepillo, acondicionador, toallitas, etc.

Entregables actualizados en `docs/canastas_alternativas/`: `cargar_en_productos_unicos.py` (loader v2,
124 EANs, cantidad_01..05), `cantidades_productos_unicos.csv`, `cantidades_detalle.csv`, `cantidades_dict.py`.
Compila (15 celdas). **La Representativa solo se activa si el usuario carga cantidad_05 en el Excel.**

**PENDIENTE usuario**: re-cargar el Excel con el loader v2 (cantidad_01..05) y re-correr nb07 (cambia
EANS_FRESCOS y empaquetados → re-lectura). Pasar el REPORTE (con región) + Cobertura_frescos.

## nb07 — Representativa calibrada tipo INDEC + gaps + auditoría E2E [2026-09-03]

Usuario pidió evaluar si la canasta está "bien". Diagnóstico honesto: técnicamente sólida
(homogénea, cad≥4) pero NO representativa en sentido INDEC (no ponderada por consumo, faltaban
rubros de alto consumo, cantidades sin calibrar). Decisión del usuario: **"Ambas"** — dejar
Popular/Media/Ejecutiva/Tecnológica como índice comparable y hacer la **Representativa** calibrada.

Hecho:
- **Frescos Representativa (4º elemento de qty en TIPOS_FRESCOS) recalibrado a per cápita familia-4**
  (ref CBA INDEC): papa 8, carne total ~12 kg (asado/picada 3, nalga 2, pollo 4), huevos 3 doc,
  frutas/verduras subidas. P/M/E sin tocar.
- **Gaps tapados** (verificados cad=5 en el universo real): Snacks (alfajor, chocolate/tableta),
  Mascotas (alimento perro + gato), Cuidado del bebé (pañal). +3 rubros. Café ya estaba en Popular.
  Pan de panadería (balanza) queda como gap documentado — casi no está en Productos unicos.
- Empaquetados **123** (antes 117) + 7 durables = **130 EANs**. Rubros 12→15.
- Loader v3 (`docs/canastas_alternativas/cargar_en_productos_unicos.py`, 130 EANs, cantidad_01..05)
  regenerado sin el bug de \n; CSV/dict/detalle actualizados.

**AUDITORÍA E2E**: se ejecutó el notebook 07 COMPLETO (las 15 celdas) contra un dataset SEPA
sintético → todas OK, Excel de 54 hojas (5 canastas × {Sem,Mes,vsIPC,Rubro_sem,Comp_rubro,Detalle,
Prov,Cadena,Region,RegionSem} + Cobertura). Verificado: 5 canastas activas, IPC consistente
(idx canasta vs IPC gral/alim base 100), región (5 regiones), frescos normalizados $/kg y $/doc,
Representativa toma bien sus cantidades, tipos sin datos no rompen. **nb07 corre sin errores.**

PENDIENTE usuario: re-cargar Excel con loader v3 + re-correr nb07.

## ═══ HANDOFF — estado para retomar (2026-09-03) ═══

> ⚠️ **SUPERADO por el HANDOFF [2026-09-04] al inicio de este archivo.** Se conserva como
> historial. Lo que cambió: nb07 pasó a **6 canastas** (196 empaquetados + 59 frescos), semana
> que cierra el jueves e índice encadenado; el loader `cargar_en_productos_unicos.py` fue
> **reemplazado** por `cargar_canastas_v4.py`; el gap de "pan de panadería" quedó **resuelto**
> (tipo fresco `Pan francés`).

**Repo**: github.com/santiagoriverti/precios_minoristas_supermercados (rama main). Local del usuario:
`C:\Users\sriverti\Desktop\INECO\Repositorios\precios_minoristas_supermercados`. NUNCA agregar
atribución de Claude en commits (van solo con Santiago Riverti).

**Notebooks (todos ejecutables en Colab desde badges del README; se editan vía `gen_nbXX.py` → `.ipynb`):**
- nb01 exploración (arma `canasta_representativa_*.xlsx`: hojas Canasta/Candidatos/Selección/Productos unicos, con cantidad_01..06).
- nb02 evolución canastas (lee hoja **Selección**) + **NUEVO Excel `datos_econometria`** (tidy/long,
  semanal+mensual, nacional/provincia/cadena, `valor_mediana`+`valor_promedio`; config
  `PRODUCTOS_ECONOMETRIA` = 23 EAN en CELDA 22). Salida en `output_canasta`.
- nb03 consolidación · nb04 precios geo · nb05 productos individuales · nb06 brecha celíaca.
- nb07 canastas alternativas (lee hoja **Productos unicos**): **5 canastas** (Popular/Media/Ejecutiva/
  Tecnológica/Representativa, `cantidad_01..05`), 130 empaquetados (cad≥4) + 33 frescos por
  categoría, desagregado nacional/provincia/cadena/**región**, vs IPC, salida a
  **`output_canasta_alternativa`**, imprime "REPORTE PARA CLAUDE". Auditado E2E (15 celdas OK).

**Cantidades de canastas nb07**: `docs/canastas_alternativas/` — `cargar_en_productos_unicos.py`
(loader Colab, 130 EAN, cantidad_01..05, editable), `cantidades_*.csv`, `cantidades_dict.py`, README.
> HISTÓRICO: ese loader ya no existe (reemplazado en el commit 097ecac); el vigente es
> `docs/canastas_alternativas/cargar_canastas_v5.py` (267 EANs). Ver el bloque ESTADO ACTUAL nb07 arriba.
Builders (scratchpad, no en repo): `build_real2.py` (empaquetados), lógica de frescos en gen_nb07 CELDA 1/5.

**Insumos en Drive** (`/content/drive/MyDrive/carga/`): ZIPs SEPA `YYYYA/B.zip`, `IPC.xlsx`,
`maestro_sepa_completo.csv.gz` (Script 03), `output_canasta/canasta_representativa_*.xlsx`.
Maestros (`data/`) se bajan de GitHub automáticamente.

**PENDIENTE inmediato**: el usuario (a) re-carga el Excel con el loader v3 (cantidad_01..05) y
re-corre nb07 → pasar "REPORTE PARA CLAUDE" + `Cobertura_frescos` para afinar; (b) corre nb02 y
revisa `datos_econometria`. Vigilar cobertura de los frescos nuevos (frutilla/uva/brócoli/roast
beef pueden ser estacionales/bajos) y de la Tecnológica (rala por FRAC_PRODUCTOS_MIN).

**Ideas futuras**: rollup a divisiones COICOP-IPC; ponderar mascotas/pañales por prevalencia;
pan de panadería (hoy gap — balanza, casi sin cobertura en Productos unicos).

**Seguridad**: rotar PAT de GitHub si se expuso.

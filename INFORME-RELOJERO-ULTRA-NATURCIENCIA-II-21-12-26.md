# INFORME · RELOJERO ULTRA · NATURCIENCIA · ESTUDIO DE LA MATERIA DE LA VIDA II (pestaña «II»: «Agua: del elemento al compuesto», «Fuego: el agua que sale de la llama», «Hierro y bronce: el agua devuelve el metal al mineral», «Mármol y vidrio: lo duro también se disuelve» y «Silencio: el agua sí suena») · 21/12/2026

**Cabecera (II.3, II.7).** Fecha del lanzamiento: 21/12/2026 (el trabajo se interrumpió por el límite de uso y se reanudó después; las fuentes y las medidas son las del entorno de esta sesión). **Primer paso del Ultra sobre esta pestaña en su forma completa**: no existe informe previo de la Norma 62 para NATURCIENCIA II (la nota 338 dice que «ninguna ha pasado por el Ultra completo ni por los lectores»; la nota 362 es la última que toca la pieza: la frase de encuadre de UR). La pieza no ha pasado por la lectura de ocho lectores ni lleva α.
- **Leído entero:** `NORMA-METODO.md`, de la primera a la última línea (líneas 1-1023, 212.879 bytes; Partes I a VII; normas 0 a 63 con 32 bis y 42 bis; secciones I a XXVII; **matriz VI.1 de 112 filas**; medidas VI.2; 18 análisis de VI.3) y `MARCO-ANALISIS-TEXTUAL.md` (558 líneas, 61.747 bytes). Texto de la pieza: `/tmp/ur-trabajo/ultra/pieza_CIENCIA_II_v21.txt` (título, 31 párrafos y 5 `<h4>` de cuerpo, y la glosa de 33 entradas; 7.351 palabras), de la primera a la última línea. El HTML de origen (`urtz.html`, solo lectura; extraído a `/tmp/ur-trabajo/ultra21/CIENCIA_II/pieza_II_urtz.html`) coincide palabra por palabra con ese texto salvo el título y la cabecera de pestaña (comprobado por programa); de él salen el rojo de `ur`, las cursivas (el texto plano no las marca) y la 'T'.
- **Notas de trabajo leídas** (`NATURA-NOTAS-DE-TRABAJO.md`): enteras las 338, 351, 358, 360, 361 y 362 y el resumen de la 365; de la 262 (decisiones de Luis del 04/12 sobre las dos glosas «sin autor ni fecha» de esta pieza) y de las 330-337, 339-350, 352-357, 359 y 363-364, el título o la primera línea. `NOTAS-LA-GRAN-HISTORIA-DEL-AGUA.md` (las primeras 40 líneas, para abrir el libro). `FUENTES.md` (por búsqueda de cada fuente de la pieza).
- **Leído de los informes modelo:** `INFORME-RELOJERO-ULTRA-NATURCIENCIA-III-19-12-26.md` entero (640 líneas); de `INFORME-RELOJERO-ULTRA-NATURPOLITICA-III-20-12-26.md`, la cabecera, la hoja, la lista de apartados y los apartados «Aplicado» y «Firmas de Luis»; de `INFORME-RELOJERO-ULTRA-NATURFILOSOFIA-IV-19-12-26.md`, solo «Aplicado» y «Firmas de Luis».
- **Leído de otras piezas, para el solape:** búsqueda por nombre en todo `urtz.html` de Van Helmont, Lavoisier, flogisto, Hindenburg, Hicacos, Pourbaix, Moratal, Liñán, Sease, De Guichen, Galán, Vitro, Chicote y Colladon; leídos con contexto el pasaje de NATURFILOSOFÍA donde reaparece la historia de Warltire, Macquer y el flogisto (con la misma cita de Menéndez Viso) y el de NATURCIENCIA I donde «Liñán y Urrutia» reaparece. **No leí** esas piezas enteras.
- **Comprobado contra el repositorio (solo lectura):** `git status` limpio al empezar y al terminar (HEAD `51601c8`). No escribí en `urtz.html` ni en ningún archivo existente: solo este informe y los archivos de trabajo de `/tmp/ur-trabajo/ultra21/CIENCIA_II/` (medidas, palabras, análisis, `work/`, `parts/` y la copia `pieza_CIENCIA_II_corregida.txt`).

**Procedencia de las medidas y límites honestos.**
- Medidas con las herramientas del repositorio, guardadas en `/tmp/ur-trabajo/ultra21/CIENCIA_II/`: `medidas_CIENCIA_II.md` (`ultra-medidas.py` con `--frases`; la pieza se localiza con el fragmento de `data-s` «materia de la vida ii»), `palabras_CIENCIA_II.md` (`relojero-ultra-palabras.py`) y `analisis18_CIENCIA_II.md` (`ultra-18-analisis.py`, spaCy 3.8.18; la pieza se pasa con su título exacto «NATURCIENCIA · ESTUDIO DE LA MATERIA DE LA VIDA II», porque «…VIDA I» y «…VIDA II» comparten el resto del título). Los tres `.err` están vacíos. Archivos de trabajo: `work/` (`verify_quotes.py`, que busca cada cita entrecomillada de las entradas en el texto de su fuente; `ctx.py`; `corr_data.py` y `gen_corr.py`, que comprueban y aplican las correcciones sobre una copia; los cuerpos original y corregido para `--texto`).
- **Caché del canon:** `/tmp/ur-canon/datos_canon.pkl` (4.555.575 bytes). Antes de cargarlo comprobé con `pickletools` que es un pickle de datos puros: solo contiene `PROTO`, `FRAME`, `EMPTY_DICT`, `EMPTY_LIST`, `MARK`, `APPEND(S)`, `SETITEMS`, `BINFLOAT`, `BININT1/2`, `SHORT_BINUNICODE`, `MEMOIZE`, `BINGET`, `LONG_BINGET` y `STOP`; ningún `GLOBAL`, `STACK_GLOBAL`, `REDUCE`, `BUILD` ni `NEWOBJ`. Si el coordinador no lo da por válido, las filas 70, 74, 75 y 111 y el apartado 2 pasan a «no medida». **No leí los PDF del canon** (están en `/tmp/ur-canon/`): el Baroja-Orwell (apartado 4) es lectura de esta pieza, declarada como tal, y las cifras del corredor son las del caché.
- **Tres ventanas, la última corta:** el analizador mide 2.942 palabras (la herramienta de medidas cuenta 2.936 en el cuerpo) en 3 ventanas de hasta 1.000; las cifras del apartado 2 son la media de esas tres.
- **Fuentes: dónde las abrí.** Hoy descargué *La gran historia del agua* (Universidad de Oviedo, 2022; Internet Archive, `la-gran-historia-del-agua-cc`, PDF de 28.878.633 bytes, desde `ia600606.us.archive.org`, host permitido) y leí el capítulo I (de la p. 20 a la 36 y la última página, la 42) y la p. 248 del capítulo VII; los demás PDF son los de `/tmp/ur-trabajo/pdf_respaldo/` (Moratal, Mendoza, PA_5, Ruiz Ojeda y Muñoz Leoz, Liñán y Urrutia, Menor-Salván, la guía de células de combustible, la guía de Cruz, Díaz-Jauregui, el volumen de Stanley Price, Andreo et al., Galán, Vitro, el apunte de vidrios, Chicote y Castellote, López Tacoronte y Amor y Arcos), extraídos con `pdftotext` (con y sin `-layout`, porque los de dos columnas —Mendoza, Andreo, Liñán— interpolan columnas). **Todos los fragmentos entrecomillados de las 33 entradas (171) se buscaron por programa en el texto de su fuente** (`work/verify_quotes.py`); las que el programa no halló por columnas, guiones o OCR se localizaron a mano con contexto (`work/ctx.py`) y **difieren de la fuente cinco fragmentos de cuatro entradas** (apartado 7.3: (3), (14), (18) y dos de (28): C45, C51, C56, C63 y C64). La figura 132 de la guía de Cruz (imagen) la vi como imagen (ejes pH y E; regiones de corrosión, pasividad e inmunidad) y de *Amor y Arcos* (copia escaneada sin texto) vi como imagen las páginas 281, 282 y 288-292 del volumen. **Paginación del volumen de Stanley Price confirmada** por la página impresa de cada pasaje (28, 36-40, 48-49 y 51-52). **Liñán y Urrutia:** el PDF tiene OCR muy ruidoso; las citas se localizaron, pero no se comprobó la ortografía letra por letra.
- **No comprobable aquí:** el DLE y el DPD (`dle.rae.es` no responde; los diccionarios de la RAE no están abiertos: *cinc/zinc*, *sonar/sónar*, *tepuy*, *Plioceno* quedan como V2 y V5); el origen griego de «hidrógeno» (V8); la cita de Pourbaix como persona (el cuerpo no la nombra; V9); la fecha exacta del hallazgo de Cavendish (V1); la página del «Plan Provincial de Arqueología de Málaga, 1983» de la entrada (22) entre las páginas que vi (V7); «SUBMON», «NOAA» e «ICCROM» (siglas que la fuente no desarrolla: V12-V13); las traducciones al castellano de las citas de la gran historia, que son de la propia edición castellana (no hay otra que cotejar).
- **No pude medir:** perplejidad; versos accidentales (no aplica: prosa técnica con citas); Marcador (Regla 14); inventario oro/estaño (fila 78); ortografía contra el DLE; duplicados exhaustivos frente a todo URTZ (solo busqué por nombres); caracteres totales; el recuento de enumeraciones de **tres o más** elementos y el hipérbaton, contados **a mano** (15 de 112 frases y 4 inversiones: S95, S99, S108 y S109).
- **Comprobación previa (VIII ter):** la pieza **activa UR** con una sola frase (S18: «UR lee en tres nombres griegos lo que la ciencia supo del agua antes de dar la fórmula…», tesis de Luis, nota 362) y con el fonema (34 `ur` rojos en el cuerpo, medidos). La 'T' no aparece. Activación mínima y decidida (§362); el resto del informe es principal.
- Estados: **C** cumple · **H** hallazgo · **N** no aplica (motivo) · **O** de Luis (lectura preparada) · **D** diferida (cita) · **NM** no medida. Sin porcentaje de cumplimiento y sin oferta de corrección.
- **Pieza (batería y mi recuento coinciden):** cuerpo de **2.936 palabras**, **31 párrafos**, **112 frases** (S1 a S112), 5 `<h4>`, **33 llamadas**; glosa de **33 entradas y 4.378 palabras** (60 % del total de 7.314). Marcas: `☠ NO TOCAR!!! (*-tit) (*-red) (*-nor)` (sin α). Máximos medidos hoy: **frase de 56 palabras (S48) y párrafo de 144 (P20)** (el formato V de Luis pide 58 y 150: **0 pasan**, las dos al límite). Con las 70 correcciones propuestas: 2.926 palabras de cuerpo (frases de 57 como máximo y párrafos de 146 como máximo) y 4.352 de glosa.
- **Contexto respetado (no se corrige, no se propone deshacer):** la regla de redacción de NAT (Luis, 08/12/26 y posteriores: todo en afirmativo; sin «lectura mía», «traducción mía/propia» ni notas de proceso; fechas históricas en AP hasta 1849 y en calendario desde 1850; términos definidos en la primera entrada de glosa donde aparecen; una frase de encuadre de UR por pieza como máximo y «el libro» como sujeto pasa a UR; «Ninguna acepción nombra el agua» y su familia en afirmativo; párrafos de 150 palabras o menos y frases de 58 o menos; la 'T' entre comillas simples; las frases no narran el recorrido del texto ni nombran la «pestaña»; lo que Luis comenta en el chat no va al libro; una corrección de glosa que empiece por «(n)» o cruce la cabecera se da solo sobre el trozo gris); la limpieza mecánica de la nota 338; la frase de UR aplicada el 20/12 (S18, que entra como tesis de Luis; ninguna corrección la toca) y la frase llana «La frase de Menor-Salván hace del agua…» (S55, nota 362); las dos glosas (10) y (16) «sin autor ni fecha» (nota 262, 04/12: «pendiente de que Luis aporte autor y fecha… no se toca la glosa»); el título provisional «Estudio de la materia de la vida II».
- **Qué cambian las correcciones:** C1, C2, C3, C6, C10, C24, C26, C29, C37, C38 y C39 cambian atribuciones o cifras porque la fuente dice otra cosa (el primero que midió; dos onzas; la inflamabilidad que Boyle notó; quién descompuso el agua; qué impidieron las disputas; qué dicen Amor y Arcos de la humedad; «mayor desarrollo» del karst; «mamíferos marinos»; «se comenzó a emplear»); C4, C5, C8, C16-C19, C22, C28, C30, C32, C34, C36, C40 y C41 arreglan la forma o el sujeto sin cambiar el contenido; C9, C12, C27 y C69 sacan del cuerpo y de la glosa las expresiones relativas de lo cercano («todavía», «hoy», «ha agotado», «es hoy»); C42-C70 limpian la glosa (15 notas de proceso, 3 citas que no son literales, 1 dato mal leído) y añaden las definiciones y las equivalencias que el cuerpo da por sabidas. Ninguna toca la frase de UR, las cifras de la fuente (167, 169, 150, 101, 112 y 124 AP; 164 libras, 283, 436, 496, 464 y 244 kJ; 3.000 grados; 97 y 35; 26 m³; 350 g/l; 45, 35 y 15 %; 1.435 y 1.500 m/s) ni los nombres propios.


## HOJA PARA LUIS (solo lo que decide él; detalle y «antes/después» en los apartados 6 y 9)

1. **Autorización ☠:** la pieza es NO TOCAR. Hay **70 correcciones** (apartado 9: **41 de TEXTO y 29 de GLOSA**; 32 automatismos y 38 orgánicas de una salida) y **6 marcas de cursiva** sin aplicar hasta que las autorices. Lo que más pesa:
   - **El cuerpo dice otra cosa que la fuente, o se lee contra ella, en once sitios** (comprobado hoy contra el texto): «Van Helmont fue **el primero** que midió…» (la fuente no lo dice: C1); la tierra perdió **«menos de dos onzas»** (son dos onzas: C2); **«la descompusieron»** (la descomposición con limaduras es de Lavoisier: C6); **«lo impidieron»** (S32: las disputas impidieron conseguir helio, no llenar de hidrógeno: C10); **«describieron lo mismo»** (Amor y Arcos dicen que la humedad es «un factor accesorio»: C24); **«Solo encuentra karst desarrollado donde…»** (la fuente dice «mayor desarrollo»: C26); **«cetáceos»** por «mamíferos marinos» (C37); **«se acuñó el término sonar»** (la fuente dice «se comenzó a emplear»: C39); **«todavía cara»** y **«hoy»** dan por vigentes datos de 2006 y sin fecha (C9, C12); y **«el periodo de ignición» como «factor externo»** (S54: no lo es: C17).
   - **La glosa no cumple la regla de NAT en 15 de sus 33 entradas:** notas de proceso («Leído el capítulo I entero salvo las págs. 15-19», «no los he contrastado», «no la recojo», «no la uso», «leídas como imagen…»). Son 15 correcciones (C42, C47-C50, C52, C55, C57, C58, C60-C63, C65 y C66; las de (23), (24) y (28) añaden además definiciones o corchetes). La nota de la entrada (13) además **lee mal a Moratal** («un 8 % de helio»: son 7 % de helio y 1 % del resto) y discute una cifra que el cuerpo no usa (C50).
   - **Cinco fragmentos entrecomillados de cuatro entradas no son literales** (comprobado contra el texto de la fuente): (3) «llegó incluso a» por «incluso llegó a»; (14) falta la elisión «[…]»; (18) «típicamente de color rojizo» por «típicamente es de color rojizo»; (28) «facilitan el moldeo» (la fuente: «facilitan en moldeo») y «disminuye» (la fuente: «disminuyen»). C45, C51, C56, C63, C64.
   - **El cuerpo afirma más que sus entradas en cinco puntos:** Paracelso en «el siglo XVI» y Cavendish en 1776 (la entrada (6) no los trae y el capítulo de Menéndez Viso dice de Cavendish otra cosa: C46, V1), el bronce que se sella con gel de sílice y se lleva al restaurador (C59), las unidades «libras» y «onzas» (C43), «Plioceno», «karst» y «tepuyes» (C61, C62) y el párrafo de Colladon y Sturm, que no lleva llamada y cuyo «Ese mismo trabajo» no tiene antecedente (C40, C41).
   - **Cálculos y cifras comprobados:** 167, 169, 150, 101, 112 y 124 AP ↔ 1783, 1781, 1800, 1849, 1838 y 1826 ✓; 164 y 200 libras ✓; 283 kJ y 15 → 83 °C ✓; 436 + ½·496 − 2·464 = −244 ✓; 3.000 °C ✓; 97 personas y 35 muertos ✓; 26,4 m³/km²·año = 0,026 mm ✓; 350 g/l, 2 g/l, 200 mg/l y 1-6 mg/l ✓; 3.000-4.000 mm ✓; 45, 35 y 15 % ✓; pH 9 y 9,9 ✓; 70 % de sílice ✓; 1.500 m/s, 100 m y 3.000 m ✓; 1.435 m/s y diez millas ✓. **Páginas impresas del volumen de Stanley Price confirmadas** (28, 36-40, 48-49, 51-52).
   - **Formato V (lo tuyo del 08/12):** cumple (0 párrafos de más de 150 palabras: máximo 144; 0 frases de más de 58: máximo 56), las dos al límite. **Fechas:** ningún año anterior a 1850 sin AP. **'T':** no aparece.
2. **Lo que decides tú (fricciones con más de una salida, apartado 6.1; mi propuesta en cada una):**
   - **F1 · frases breves que abren párrafo (26):** 20 de 31 párrafos empiezan con una frase de 9 palabras o menos; C16, C33 y C36 quitan tres. **Propuesta:** cortar solo las dos que anuncian lo que dice la frase siguiente: S22 («Su reacción es la del agua.») y S56 («También sin llama el resultado es agua.»), y dejar las que llevan una imagen o un dato.
   - **F2 · S8 («Es, a su manera, la química del sodio y la humedad que Vitro describe en el vidrio manchado.»):** nombra a Vitro dos apartados antes de presentarlo, es lectura de la pieza y lleva «a su manera». **Propuesta:** cortarla (S99 recoge la idea con el dato delante).
   - **F3 · nombres sin identificar (55.12):** Van Helmont, Stahl, Cavendish, Laplace, Nicholson y Carlisle, Mendoza, Moratal, Foley, Amor y Arcos, Arias, Vitro, Duffer, Pourbaix, Colladon y Sturm. **Propuesta:** dejarlos (precedente de F3 en CIENCIA III), salvo Moratal (C8 lo presenta como autor de la presentación) y Vitro (nivel 1 de la fuente: «Vitro (anteriormente PPG Industries)»); la frontera es tuya.
   - **F4 · aperturas por preposición (38.1 bis):** 38 de 112 frases (33,9 %; salvaguarda 20 %). **Propuesta:** abrir por el sujeto S90 y S101 («De Guichen explica que…») y dejar el resto (fechas, lugares y «Según» de fuente).
   - **F5 · cifras, fórmulas y fichas en el cuerpo (50, 56):** 48 cifras en 2.936 palabras (16 por mil; mediana del libro 3,2); fórmulas en S23, S41 y S49; ficha de cuatro energías en S28. **Propuesta:** dejarlo todo salvo la fórmula general del hidrocarburo de S41, que pasa a la entrada (12).
   - **F6 · 283 kJ (S23) frente a 244 kJ (S28):** el cuerpo no dice por qué difieren (la entrada (7) sí). **Propuesta:** añadir a S28 «, menos que con la líquida».
   - **F7 · años de edición en el cuerpo (56.2 c):** 1969, 2023, 1982 y 1986. **Propuesta:** dejarlos (F7 de POLÍTICA III).
   - **F8 · la humedad según De Guichen y según Amor y Arcos:** el cuerpo da la humedad como causa (S71) y las dos autoras la llaman «factor accesorio» (entrada (22)). **Propuesta:** C24 (decir qué describen: la enfermedad del bronce) y no más.
   - **F9 · S39 (las barbas de la ballena y la carne que se exporta a Francia):** no habla de luz; P11 acabaría mejor en «ardía sin humo ni olor». **Propuesta:** cortarla (entonces C13 cae).
   - **F10 · S112 (cierre de la pieza):** «cambio de impedancia» y «coeficiente de reflexión» son dos términos opacos en la última frase (29). **Propuesta:** «…recoge que el sonido que llega a la superficie desde el agua se refleja casi entero y sigue en el agua».
   - **F11 · ¿una pieza o dos? (23, 24):** 33 entradas y 2.936 palabras de cuerpo con cinco apartados de arco propio. **Propuesta:** dejar una pieza (el tamaño lo decide el material y la revisión final).
   - **F12 · la cita de Menéndez Viso sobre el flogisto está también en NATURFILOSOFÍA (XVIII):** **Propuesta:** dejarla en las dos (cada pieza se sostiene sola).
3. **Cinco filas de análisis (O), lectura preparada en 2.1.** Marca cada una: ☐ cumple ☐ no cumple ☐ fricción.
   - **6 Semántico:** «reacción» (la global y las etapas), «mezcla», «sale», «manual», «ignición», «pasividad/pasivación», «karst». Propuesta: **fricción** hasta aplicar C22, C29, C34, C53, C61 y C62; **cumple** después.
   - **7 Temático:** tema = el agua en la química y en la conservación de objetos; los cinco `<h4>` coinciden con los cinco subtemas. Propuesta: **cumple**.
   - **10 Pragmático:** sin imperativos ni segunda persona; una frase narra el recorrido (S19: C8). Propuesta: **cumple** una vez aplicada C8.
   - **11 Discurso:** voces de un historiador de la ciencia, un profesor que no da referencias, conservadores y un manual de acústica; once atribuciones desbordan la fuente (las de arriba). Propuesta: **fricción** hasta aplicar C1, C2, C6, C10, C24, C26, C37, C38 y C39.
   - **12 Intención:** informar (qué dice la química y la conservación del agua) y argumentar en una frase (S18). Propuesta: **cumple**.
4. **Otras filas O:** 4 (registro: «lectura de fuentes científicas y técnicas con una frase de UR»), 53 (¿jeroglífico?: S18, «gas es el caos, flogisto lo inflamable e hidrógeno el que genera agua»), 66 (desborde: S18) y 85 (qué imagen vale: lista en 2.1).
5. **Pendiente de ti (nota 262, 04/12):** autor y fecha de `PA_5.pdf` (entrada (10)) y de `cel_comustible.pdf` (entrada (16)); la glosa no se toca.
6. **Reparos de los lectores:** ninguno; la pieza no se ha leído.
7. **Verificar contra fuente antes de decidir (apartados 6.4 y 7):** **V1** (fecha del hallazgo de Cavendish), **V2** (DLE/DPD: cinc/zinc, sonar/sónar), **V5** (Plioceno, karst, tepuyes), **V8** (origen griego de «hidrógeno»), **V14** (los datos del Hindenburg salen de una presentación sin referencias) y los demás.
8. **Los orgánicos restantes los resuelve Claude (Norma 61); los puntos «verificar» los resuelve Claude con los textos cuando estén en el entorno.**


## 1 · La matriz (112 filas, ninguna falta)

Recuento: **cumple 63, hallazgo 26, no aplica 11, de Luis 7, diferida 3, no medida 2** (suma 112). Las filas H llevan los códigos de los apartados 6, 7 y 9: **C** = corrección lista (antes/después exactos, apartado 9), **F** = fricción (6.1), **K** = punto del cotejo cuerpo-glosa (7.2), **V** = verificar contra fuente (6.4), **M** = marcado de cursiva (9.2). Numeración de frases: S1-S112 (batería de `ultra-medidas.py`); párrafos P1-P31.

| Fila | Cubre | Tipo | Estado | Nota |
|---|---|---|---|---|
| 1 | I.1 | X | C | ninguna norma saltada en silencio; lo decidido por Luis (formato V del 08/12, notas 330-362, frase de UR de la nota 362, nota 262 sobre PA_5 y cel_comustible) se respeta; las correcciones no tocan S18 ni S55 |
| 2 | I.2 | X, S | C | cada hallazgo lleva su vía: C1-C70 (A u O con antes/después exactos), M1-M6 (cursiva), F1-F12 (fricción), V1-V14 (verificar contra fuente) y K (cotejo, apartado 7) |
| 3 | I.3 | L, S | C | ninguna frase pide permiso ni explica qué es UR; S18 es la única frase de UR y se declara sin justificación; la 'T' no aparece |
| 4 | I.4 | L, O | O | registro sin fijar por Luis (`(*-red)` abierta): propuesta «lectura de fuentes científicas y técnicas (química, conservación, acústica) con una frase de UR» (apartado 2.1) |
| 5 | I.5 | X | C | comprobación previa VIII ter hecha (fila 16); cada hallazgo con norma, cita, alcance y TEXTO o GLOSA; sin porcentaje de cumplimiento ni oferta de corrección |
| 6 | I.6 | X | C | Ultra completo en el lugar del Plus; la escritura limpia en origen no se verifica desde el texto |
| 7 | I.7 | X | C | la pieza la redactó Claude (nota 338: «limpieza mecánica»; nota 362: frases de encuadre) y Luis no la ha revisado entera; como lleva ☠ los cambios se proponen; los datos dudosos van a K y V una sola vez; nada de lo que Luis comenta en el chat está en la pieza |
| 8 | II.1; II.2; II.3; II.4; II.5; II.6; II.7; II.8; II.9 | X | C | `NORMA-METODO.md` leído entero (1-1023) y `MARCO-ANALISIS-TEXTUAL.md` entero (558 líneas); cinco recorridos y matriz entera; falsos positivos del banco: «cifra de cinco o más dígitos sin punto» = identificadores (Dialnet 832294, Redalyc 10413113); «signos ¿? abre 0 cierra 1» = el «?» de una URL; «falta espacio tras ;» = la URL de Redalyc; «comillas tipográficas “ ”» = las inglesas dentro de las angulares (63.2: correctas); «acentos en desuso» (*sólo*, *éste*) = citas literales de la fuente (63.3 b); «cuerpo/memoria» 0. Reales: «del del» (C54) y los tres puntos ASCII de la entrada (8) (C68) |
| 9 | I–IV | L, O | C | tesis deducible en S18 (qué sabía la ciencia del agua antes de la fórmula: tres nombres) y en los cinco títulos; microhistorias documentadas (el sauce de Van Helmont, el Hindenburg, los pozos de Hicacos, el lago Lemán); la materia es argumentativa (energías, solubilidades, pH) |
| 10 | V y VII | L, O | C | capa material muy fuerte (33 entradas con cifra y fuente, 171 fragmentos entrecomillados cotejados); simbólica en S18 y en las imágenes de S59, S63, S80 y S109; política ausente por diseño: la usurpación del agua es el tema de NATURPOLÍTICA, y la pieza solo lleva el dato de los pozos que agotan manantiales (S84) |
| 11 | VI | L | H | S4 «el primero» sin fuente (C1); S5 «menos de dos onzas» (C2); S9 «vio arder» (C3); S13 «la descompusieron» (C6); S32 «lo impidieron» (C10); S54 periodo de ignición como factor externo (C17); S76 «lo mismo» (C24); S83 «solo» (C26); S106-S107 (C37); S111 «se acuñó» (C39). Gravedad baja salvo S32 y S54 (media). Cruza 13, 44 y 49 |
| 12 | X–XI | L, O | C | una presentación docente, un manual de campo, un TFG y un artículo de divulgación en un mismo tejido sin jerarquía; la discontinuidad la dan los cinco `<h4>` (de titulares de Luis); el mensaje político está en S84, no se declara |
| 13 | XII | L, O | C | el fonema activa el método (34 `ur` rojos en el cuerpo: *Aurelio*, *durante*, *Hindenburg*, *Lakehurst*, *Urrutia* ×2, `UR` de S18, *impuro*, *pura*, *hidrocarburo*, *temperatura*, *restaurador*…); S18 declara la lectura de UR; la 'T' no aparece |
| 14 | VIII | L | C | UR no cultiva la ambigüedad epistémica: S18 es la única hipótesis y lleva su estatus (lectura declarada); las cautelas de las fuentes se atribuyen (S33, S58, S66) |
| 15 | VIII bis | L | C | 0 coletillas del tipo «la coincidencia no demuestra un parentesco» |
| 16 | VIII ter | L | C | la pieza activa UR con una sola frase (S18, agente que lee, tesis de Luis: nota 362) y el fonema; la 'T', URbe y la «usurpación sistémica» no aparecen. Activación mínima, decidida por Luis el 19-20/12; el resto del informe es principal |
| 17 | VIII quater | L | C | UR protagonista en S18 (agente que lee); URbe y la 'T' no aparecen; ningún «el libro» como sujeto de UR (la fuente «el libro» pasa a «el capítulo»/Menéndez Viso: C4) |
| 18 | XIV | L | N | el cuerpo no trata topónimos con UR |
| 19 | XV | L | N | la pieza no desarrolla la epistemología de la intuición |
| 20 | XVI | L, O | N | sin sistema radical |
| 21 | XVII | L, O | N | S18 lee tres nombres griegos pero no como topónimos; no hay lugar que hable |
| 22 | IX y XIII | N | N | sin reglas; no se comprueba |
| 23 | XVIII–XX y XXVI | X, N | H | solapes comprobados en `urtz.html`: con NATURFILOSOFÍA (reaparece la cita «por ser prácticamente el reverso perfecto del oxígeno» de Menéndez Viso y el episodio de Warltire, Macquer, Watt y Priestley, que esta pieza no cuenta: F12); con NATURCIENCIA I (el hidroxilo de Liñán y Urrutia: sin contradicción); con NATURETIMOLOGÍA III (ya no contiene estos apartados: FUENTES.md aún los asigna a esa pestaña: 6.3); calavera respetada. Duplicados exhaustivos frente a todo URTZ: no medidos (busqué por nombres) |
| 24 | XXI | N | N | sin partición en curso (F11 solo pregunta) |
| 25 | XXII | L, A | H | S47 «De golpe no sale el agua» (C16) y S104 «El mar no está callado» (C36) niegan lo que la frase siguiente afirma; S96 «no ocurre» (C31) y S102 «no se debe quitar» (C34) se dan en afirmativo; S15 «No todos lo aceptaron» y S72 «No lavar es la regla de campo» se quedan (la negación es el contenido). Ningún «no… sino» |
| 26 | XXIII | M, L | C | enumeraciones de 3 o más: 15 de 112 (13,4 %: S18, S28, S38, S48, S57, S61, S62, S77, S86, S90, S95, S96, S98, S107 y S108); releídas con las dos pruebas, todas son datos distintos de la fuente (catálogo) salvo la cola de S108, que C38 reduce de 11 a 9; ningún mini-resumen |
| 27 | XXV | L, S | C | el texto no explica sus decisiones; S19 «como se acaba de ver» narra el recorrido (C8) y S100 «confirma la lección» remite al hilo (C33): contados en 25 y 85 |
| 28 | XXVII | M, L, O, D (parcial) | O | pase hecho (apartados 2, 4 y 5); las cinco filas de lectura (6, 7, 10, 11, 12) las firma Luis |
| 29 | 0 | X | C | sin salto de norma ejecutado; las posibles excepciones van como F |
| 30 | 0 (los números son del taller) | X, S | C | los motivos son los de la norma, no cifras |
| 31 | 1 | M, A | C | batería: 0 «no X, sino Y», 0 «lejos de ser», 0 variantes con pero/aunque/si bien |
| 32 | 1 (camuflaje) | L | C | ninguna imagen central (agua, río, UR) enfrentada reflejamente a una categoría abstracta negativa |
| 33 | 2 | L | H | autores y voces de investigación en presente («recuerda», «escribe», «plantea», «calcula»); los hechos únicos con fecha en pasado («midió», «concluyó»); S16 «llamaba» (C7) y S48 «advertían» (C16) en imperfecto (28); sin condicionales timoratos salvo S33 «explicaría» (C11) |
| 34 | 3 | M, A | C | «aquí» 0; «aparece» 0 |
| 35 | 4 | M | H | 17 frases con tres o más «y» (batería); leídas, 14 unen pares de datos o los verbos de una misma acción; cuatro «y» en S38, S90 y S98 (C32 toca S98); sin propuesta para S38 y S90 (cada «y» une un dato distinto de la fuente) |
| 36 | 5 | M | C | andamios 0 («Para el manual» y «Según X» son atribuciones de fuente, no presentaciones profesorales) |
| 37 | 6 | O | C | sin soberbia ni chovinismo ni paraciencia: las fuentes se citan con sus palabras y sus cautelas |
| 38 | 7 | L, O | N | pieza de lectura de fuentes técnicas, no capítulo-álbum |
| 39 | 8 | L, O | N | sin borrado institucional como tema |
| 40 | 9 | L | C | la erudición exacta vive en las 33 entradas; en el cuerpo 0 lugares «(n, n)» ni páginas |
| 41 | 10 | M, L | C | 0 gerundios tras coma; 4 gerundios de manera o medio (añadiendo, oxidando, quitándoles, haciendo en cita) y 1 perífrasis; 12,5 por 10.000 (chequeo 25) |
| 42 | 11 | L | C | la pregunta de la pieza (qué le hace el agua a la materia) se contesta con las fuentes; la lectura de UR se declara sin cierre dogmático |
| 43 | 12 | L | C | UR no afirma parentesco entre palabras ni lenguas (S18 lee tres nombres griegos de la ciencia) |
| 44 | 13 | L, O | C | cada afirmación sabe en qué registro está; S33 y S58 llevan la cautela de la fuente; S55 es lectura de la pieza, aplicada por Luis (nota 362) |
| 45 | 14 | L, O | C | sin suavización: la pieza dice que 35 personas murieron en el Hindenburg y que el bombeo agotó manantiales |
| 46 | 15 | M | C | 34 `ur` rojos en el cuerpo y 72 en la glosa (herramienta), 0 sin marcar; `<span>` equilibrados; la 'T': 0 |
| 47 | 16 | L, A | H | M1-M6: *clicks* y *sonar* (cuerpo) y cuatro retoques en la glosa; la cursiva de «Fe–H2O» del cuerpo sobra (símbolos químicos no van en cursiva); UR nunca en cursiva (S18 en redonda y rojo) |
| 48 | 17 | N, F | N | ninguna pieza de URS lleva «A la mesa» (Luis, 10/10/26) |
| 49 | 18 | A, M | H | 33 llamadas y 33 entradas en orden, sin huérfanas, las 33 antes del signo; los 24 pasajes entrecomillados del cuerpo figuran en alguna entrada; **pero** 15 entradas llevan notas de proceso (IV.2.2), 5 fragmentos de 4 entradas no son literales (C45, C51, C56, C63, C64), la (13) lee mal a Moratal (C50), la (6) no trae «siglo XVI» ni el desacuerdo de Cavendish (C46), la (20) no trae el restaurador (C59), la (17), (23), (24) y (33) no definen términos que el cuerpo usa (C53, C61, C62, C67) y el párrafo P30 no lleva llamada (C40) |
| 50 | 19 | L | C | sin idealización: las fuentes se leen como lo que son (conservadores, ingenieros, un manual de campo) |
| 51 | 20 | L, A | C | sin X negada que sostenga alguien de verdad salvo las dos que cortan C16 y C36 |
| 52 | 21 | L | C | ninguna palabra-solución repetida sin variar (sin cuota): «sale» ×8 con sentidos distintos, absuelta; «según» ×7: F4 |
| 53 | 22 | O | O | ¿cuál es el jeroglífico de la pieza? Candidatas: S18 («gas es el caos, flogisto lo inflamable e hidrógeno el que genera agua») y S99 («Primero toma el agua, pues, el sodio que lo hace fundible»). Decide Luis |
| 54 | 23 | M | H | 33 entradas (referencia 10-15): alarma, no condena; con 2.936 palabras de cuerpo (p90 2.730) la pregunta de la 23 es si hay dos temas con arco propio (F11) |
| 55 | 24 | M | C | informativo: cuerpo 2.936 palabras (zona 1.100-2.000; p90 2.730: por encima, no es incumplimiento); glosa 4.378 palabras, 60 % (zona 24-43 %: por encima, no es incumplimiento); con las 70 correcciones, 2.926 y 4.352; caracteres: no medidos |
| 56 | 25 | M, L, O | C | 5 `<h4>` en 2.936 palabras (1,7 por 1.000; referencia 2-3) con tramos de 460, 998, 553, 663 y 262 palabras; cada `<h4>` marca un giro (elemento→compuesto / llama / hierro y bronce / mármol y vidrio / sonido) y los títulos son de Luis |
| 57 | 25 (seis preguntas, párrafos y secciones) | L, O, D | D | Norma 25, punto 5: «mesa de mezclas, revisión final (`(*-red)`); mientras tanto no se funden ni parten secciones»; sin frase de Luis propia de esta pieza |
| 58 | 26 | M, L | H | 0 párrafos cortos (≤ 25 palabras: 0 de 31); media 95; máximo 144; formato V cumplido; **pero** 20 de 31 párrafos abren con una frase de 9 palabras o menos (F1; la 26 pide que la frase breve no abra la marcha de forma sistemática) |
| 59 | 27 | M, O | H | «agua» 68, «hidrógeno» 26, «sales/sale» 17, «vidrio» 15, «oxígeno» 15, «hierro» 13, «aire» 11, «reacción» 8, «bronce» 8, «sodio» 7: el tema (absueltas); «manual» ×4 con tres referentes (C22, C29, C34); «Sin llama también» (S44) y «También sin llama» (S56): F1; «manchas verdes brillantes» y «enfermedad del bronce» ×2 en P20-P21 (C23); «Según» ×6 al inicio de frase (F4) |
| 60 | 28 | A, L, O | H | pase de verbos: presente de voz de investigación y de fenómeno; pasado para el hecho único con fecha; imperfecto de S16 («llamaba») y de S48 («advertían») sin sentido de costumbre (C7, C16); S84 «ha agotado» un estado de 1998 (C27) |
| 61 | 29 | L | H | sin definir en el cuerpo ni en la glosa: «karst», «Plioceno» (C61), «tepuyes» (C62), SONAR y SOFAR (C67), regiones de corrosión, pasividad e inmunidad (C53), «seis oxígenos» (C14), unidades de la escala de Galán (C28), libras y onzas (C43); términos opacos de S112 (F10); fórmulas en S23, S41 y S49 (F5) |
| 62 | 30 | L, A | C | ninguna fórmula de descarte etimológico |
| 63 | 31 | A, M | C | ningún párrafo termina recapitulando: los 31 cierres aportan dato o imagen con dato; S99 cierra con una inferencia propia que une S94 y S98 (se queda); S55 es la frase de Luis (nota 362) |
| 64 | 32; 32 bis | M, L | H | coberturas: 5 «puede/pueden» de la fuente (S14, S35, S70, S73, S90: capacidad real o modal de la fuente, se quedan) y 2 que no son de la fuente (S33 «explicaría», S103 «pueden destruirlo»: C11, C35); tibiezas: 0 «a veces», 0 «probablemente», 0 «quizá»; «todavía» y «hoy» (C9, C12) |
| 65 | 33 | M, O | C | frases ≤ 8 palabras: 15 de 112 (13,4 %; canon 8,2-26,4); > 40 palabras: 18 de 112 (16,1 %; canon 2,5-11,8: por encima); desviación 13,8; punto y coma 0 (0,0 por mil; UR mediana 5,0; aviso > 11); dos puntos 0,3 por mil; «alguien» 0; «quien» 0; hipérbaton: 4 inversiones (S95, S99, S108, S109: 3,6 %) |
| 66 | 34 | O | O | el único tramo que sube de registro es S18 (la frase de UR); ¿lo ha ganado lo anterior? Decide Luis |
| 67 | 35 | L, S | C | ningún detalle físico inventado: las incrustaciones pardo-rojizas, la costra de las monedas y las manchas verdes están en las fuentes; la descripción física (el barro de los pozos, el lodo rojizo) va antes que la cifra |
| 68 | 36 | L | C | pasiva refleja: S74 «Se sellan… y se llevan» y S96 «se limpia y se seca» son instrucciones de la fuente (sin agente: 36.3); no hay serie «se… se… se» de molde; imperativo de campo de Sease, no del cuerpo |
| 69 | 36.7 | M, A | C | ver fila 26; salvaguarda contra plantilla nueva: las listas son de 3 a 11 elementos distintos |
| 70 | 36.8 | M | C | desviación 13,8 (≥ 9,8); > 40 palabras 16,1 % (≥ 2,5 %); abstracción 2,3 por 100 (teórico 6,6; geografía 4,3); artículo inicial 19,6 % (alarma 35 %); la 36.8 no salta ninguna alarma |
| 71 | 36.9 | M, A | C | molde de la 59: 0 («antes de» aparece en «Antes, Paracelso…» como cronología literal, que C8 quita); molde de la 60: 0 |
| 72 | 37 | X | C | sin críticas externas pendientes: la pieza no ha pasado por lectura de ocho lectores ni por Perplexity |
| 73 | 38 | M, A | H | efecto Massiel 0; consigna 0; esqueleto repetido 6,4 % (alarma 8 %: no salta); pero el molde de atribución «Según X, …» abre 6 frases (S21, S31, S58, S90, S91, S101) y «Para X, …» otras 6 (S6, S60, S68, S73, S75, S102): F4 |
| 74 | 38.1 bis | M, A | H | aperturas por preposición 38 de 112 (33,9 %; salvaguarda 20 %: ↑); artículo inicial 22 de 112 (19,6 %; alarma 35 %); esqueleto repetido 6,4 %; dos primeras palabras repetidas 0,0 %; anáfora 3,3 % (dentro); F4 |
| 75 | 38.1 ter | M, A | H | sujeto «artículo + sustantivo» 39,8 % (alarma 35 %: ↑ del canon; dentro del corredor de URS, p90 57,2); sujeto omitido 20,9 % (dentro); cada párrafo cambia de fuente y de sujeto, y los nombres de fuente abren (Mendoza, Moratal, Sease…); sin muestra propuesta |
| 76 | 38.2 bis | L, M | C | ningún par de cierre simétrico |
| 77 | 39 | M | C | razón entre tramos 3,81 (460, 998, 553, 663, 262; referencia 3,1; alarma < 2,5): no salta |
| 78 | 40 | L, X | NM | no consta inventario oro/estaño de esta pieza; el estaño de la pieza son las dos glosas sin autor ni fecha (nota 262), la presentación del Hindenburg sin referencias (V14) y las definiciones que dependen del DLE (V2, V5) |
| 79 | 41 | M, L | C | 10 frases con tres o más «que»: S18, S20, S33, S35, S38, S43, S45, S90, S91 y S112; las completivas de atribución («recuerda que…, que… y que…») y la relativa de S112 se quedan; C29 arregla S91 (cadena «que… que el ácido las quita… y que…») |
| 80 | 42 | M | C | 0 antítesis «no…, sino/pero»; ningún binomio copulativo de cierre repetido |
| 81 | 42 bis | M, A | C | 1 dos puntos en el cuerpo (S18: 0,3 por mil; umbral 5 o 6); con C20 pasan a 2 (0,7); cláusula + cláusula: S18; punto y coma 0 |
| 82 | 43 | M | C | 5 `<h4>` negros, 0 `<div>` rojos |
| 83 | 44 | N, M | N | sin guiones decorativos |
| 84 | 45 | N, L, O | C | S18 solo se escribe conociendo la historia de gas, flogisto e hidrógeno |
| 85 | 46 | L, A, O | O | inventario de imágenes para Luis (apartado 2.1, fila 85) |
| 86 | 47 | M, A | H | S11 «La prueba llegó» (C5), S10 «una teoría que el capítulo describe» (C4), S69 «Su figura… al decir» (C20), S55 «La frase de Menor-Salván hace…» (sujeto abstracto: frase de Luis, nota 362, se queda), S60 «los diagramas… que llevan por nombre» (C19); los demás sujetos son personas, fuentes o cosas (Van Helmont, Boyle, Lavoisier, el hidrógeno, el hierro, el agua, el vidrio) |
| 87 | 48 | S | C | cada propuesta nombra la carga que conserva o se limita al molde (apartado 9) |
| 88 | 49 | M | C | 0 usos de «memoria» |
| 89 | 50 | M, A | H | F5 y F7: 48 cifras y 5 años de calendario en 2.936 palabras; C9 («todavía»), C12 («hoy») y C27 («ha agotado») sacan expresiones relativas; «tres siglos», «milenios», «Medievo» y «siglo XVI»: escala de siglos, genérico |
| 90 | 51 | X | C | toda propuesta dice TEXTO o GLOSA |
| 91 | 52 | L | H | (2) cierra con una frase que comenta la estructura de otra obra («El libro no hace la relación con el vidrio de Vitro», C44); (15) «Que ese estado sea el agua… lo dice la frase citada» explica una frase de la propia entrada y se queda (cautela del dato) |
| 92 | 53 | A, D | D | Norma 53, puntos 3 a 5: ejecución diferida a la revisión final; sin frase de Luis propia de esta pieza |
| 93 | 54 | M | C | 0 usos de «cuerpo» en el cuerpo |
| 94 | 55 | A, L | H | 33 entradas de 60 a 207 palabras (media 133; objetivo 30-40, tope orientativo): el nivel 2 lleva citas completas y no se poda (55.8); 15 notas de proceso sobran (C42 y siguientes); el nivel 1 de muchas entradas es un titular («Un mapa hecho con agua.», «Aceite que ardía sin humo.») y no una identificación (convención de la serie NAT, sin propuesta) |
| 95 | 55 (punto 12) | L | H | F3: nombres no populares sin identificar en frase ni en entrada: Van Helmont, Stahl, Cavendish, Laplace, Nicholson y Carlisle, Mendoza, Moratal (C8), Foley, Amor y Arcos, Arias, Vitro, Duffer, Pourbaix, Colladon y Sturm; popular: Boyle, Lavoisier, Paracelso, Hindenburg; la frontera la traza Luis |
| 96 | 56 | M, A | H | F5 y F7: inventario de años (1969, 1937, 2023, 1982, 1986 en calendario; 167, 169, 150, 101, 174, 112 y 124 AP): 1937 es hito (se queda); los demás, años de edición (56.2 c) o de cadena de hechos (56.2 b); cifras: la escena, salvo la ficha de S28 y las fórmulas |
| 97 | 57 | L | H | estaño: (a) la presentación del Hindenburg («sin referencias», V14); (b) Cavendish 1776 frente a «unos años antes» (V1); (c) las dos glosas sin autor ni fecha (nota 262); (d) «hidrólisis inversa» (V3); (e) las definiciones que dependen del DLE (V2, V5) |
| 98 | 58 | N | N | no es Etimología Insurgente |
| 99 | 59 | M, A | C | molde de la anterioridad: 0 |
| 100 | 60 | M, A | C | molde «Quien X decide Y»: 0 |
| 101 | 61 | A, L, X | H | `FUENTES.md` tiene fila para las 18 fuentes distintas de la pieza (la gran historia, Moratal, Mendoza, PA_5, Ruiz Ojeda, Liñán y Urrutia, Menor-Salván, las células de combustible, Cruz, Díaz-Jauregui, el volumen de Stanley Price, Amor y Arcos, Andreo, Galán, Vitro, el apunte de vidrios, Chicote y López Tacoronte), pero salvo la de Menor-Salván las asigna a «NATURETIMOLOGÍA III» (la pestaña de entonces): actualizar a NATURCIENCIA II (6.3); la fila de Mendoza guarda ya la cifra del 94 % que C50 saca de la entrada |
| 102 | 62 | L, S, M, O | O | Norma 62 ejecutada entera; las cinco filas las firma Luis |
| 103 | IV.1 | M, L | C | IV.1.1: sin «península»; IV.1.6: la 'T' no aparece; UR personaje: S18; ningún «el libro» como sujeto de UR |
| 104 | IV.2 | L, X | H | IV.2.2: 15 entradas con notas de proceso (C42 y siguientes); IV.2.1: «hoy» de la entrada (7) y de S36, «todavía» de S26 (C9, C12, C69); marcas `☠ NO TOCAR!!! (*-tit) (*-red) (*-nor)` correctas, sin α |
| 105 | IV.3 | X, D | D | el Ultra no puntúa; sin α (no ha pasado por la lectura de ocho lectores) |
| 106 | Regla 14 | A | NM | Marcador no recontado por este informe |
| 107 | Regla 38 | X | C | `urtz.html` no tocado por este lanzamiento; `git status` limpio al empezar y al terminar |
| 108 | Regla 39 | X | C | marcas presentes y sin marcas nuevas |
| 109 | Regla 42 | X | C | antes y después con lo cambiado marcado |
| 110 | Regla 43 | X | C | Ultra completo con el archivo leído entero |
| 111 | XXVII (los 18 análisis) | M, L, O | O | apartado 2: 12 filas medidas con el caché del canon (3 ventanas, 2.942 palabras), 5 de Luis y 1 no aplica |
| 112 | 63 | L, A, X | H | «cinc»/«zinc» (C25), «sónares»/«sonar» (C38), «del del» (C54); las grafías de las citas (*Linan*, *sólo*, *éste*) son literales de la fuente (63.3 b); el DLE y el DPD no se pudieron consultar (V2) |


## 2 · Los 18 análisis (VI.3, recorrido 5)

Corredor = p10 · p50 · p90 del canon (Baroja y Orwell; Martín Santos aparte), del caché `/tmp/ur-canon/datos_canon.pkl`; salida íntegra en `/tmp/ur-trabajo/ultra21/CIENCIA_II/analisis18_CIENCIA_II.md`. Pieza medida en 3 ventanas (2.942 palabras; la última, corta): las cifras son la media de esas tres ventanas y orientan. Alarmas del marco fuera del corredor: **4 de 17** (sujeto «artículo + sustantivo» ↑, sustantivos ↑, verbos ↓, gerundios ↓); la mediana de URS es 10.

| N.º | Análisis | Tipo | Estado | Medida o nota |
|---|---|---|---|---|
| 1 | Fonético y fonológico | M parcial | C | sílabas por frase 49,2 y desviación 26,6 (dentro); agudas al final de frase 14,1 % (dentro); **esdrújulas 10,4 % ↑** (p90 del canon 9,1; p90 de URS 14,3: dentro de URS; vocabulario técnico en posición final, p. ej. *hidrógeno* al cierre de S13); rima asonante 3,8 % y aliteración 4,3 pares por 100 (dentro); versos accidentales: no medida |
| 2 | Morfológico | M | H | **sustantivos 25,0 por 100 ↑** (p90 22,9; p90 de URS 28,9: dentro de URS), **verbos 12,1 ↓** (p10 13,5; p10 de URS 10,8: dentro de URS), **adverbios 3,1 ↓**, **conjunciones coordinantes 5,4 ↑**, adjetivos por sustantivo 0,3 ↓, infinitivos 1,6 ↓ y participios 0,3 ↓ (dentro de URS); **presente 79,7 % ↑ y pasado 19,8 % ↓** (fuera del corredor del canon, dentro del de URS); tercera persona 100 %, primera 0 % |
| 3 | Sintáctico | M | H | profundidad del árbol 4,7 y distancia de dependencia 2,8 (dentro); verbos finitos por frase 2,7 y subordinadas por frase 1,4 (dentro: más hondo que la mediana de URS); pasivas 4,5 por 1.000 (dentro); **sujeto «artículo + sustantivo» 39,8 % ↑** (alarma 35 %; p90 del canon 35,1; p90 de URS 57,2: dentro de URS), «artículo + abstracto» 3,6 %, nombre propio 19,4 % y omitido 20,9 % (dentro); **gerundios 12,5 por 10.000 ↓** (p10 24,4; p10 de URS 0,0: dentro de URS); gerundio posterior tras coma: 0 |
| 4 | Léxico | M | C | densidad léxica 50,1 % (dentro del canon; p10 de URS 49,9); MATTR 0,5 (borde: 0,5 · 0,5 · 0,6 redondeado); hápax 76,9 % y repetición a 50 palabras 18,7 % (dentro); las 10 más usadas 16,0 % (dentro; *agua*, *hidrógeno*, *vidrio*, *oxígeno*, *hierro*); abstractos 2,3 por 100 (dentro; sin meta de reducción) |
| 5 | Textualidad | M parcial | H | **solape léxico con la frase anterior 3,7 % ↑** (p90 3,4; p90 de URS 4,3: dentro de URS) y **frases sin palabra común con la anterior 44,0 % ↓** (p10 59,4; p10 de URS 45,9: fuera de los dos): la cohesión es por repetición de la misma palabra (*agua*, *hidrógeno*, *vidrio*, *hierro*) en una pieza de cinco apartados sobre el mismo elemento; demostrativos 2,3 por mil y marcadores temporales 3,5 por mil ↓ (dentro de URS); conectores aditivos 4,3 y consecutivos 1,8 por mil (dentro); frases con el mismo sujeto que la anterior 4,1 % (dentro) |
| 6 | Semántico | L (O) | O | lectura preparada en 2.1 |
| 7 | Temático | L (O) | O | lectura preparada en 2.1 |
| 8 | Estructural y estilístico | M parcial | C | preguntas 0; exclamaciones 3,1 por 10.000 (la de la cita de Menéndez Viso: «¡es el producto de una mezcla de gases!»); paréntesis 9,4 y rayas 9,4 por 10.000 (dentro); frases que abren con la palabra de la anterior 3,3 % (dentro; p90 7,3); cierres: ningún párrafo cierra con consigna (fila 63) |
| 9 | Legibilidad y complejidad | M | H | **Fernández Huerta 89,5 ↑** (p90 86,4; p90 de URS 87,5: fuera de los dos), INFLESZ 63,0 (dentro: «normal»), sílabas por palabra 1,9 ↓ (dentro de URS) y palabras de 4+ sílabas 11,7 % (dentro): más fácil que el canon por las frases largas pero de palabras cortas y las fórmulas, no por falta de densidad; no es defecto (21) |
| 10 | Pragmático | L (O) | O | lectura preparada en 2.1 |
| 11 | Discurso | L (O) | O | lectura preparada en 2.1 |
| 12 | Intención | L (O) | O | lectura preparada en 2.1 |
| 13 | Narratológico | M parcial | C | tercera persona 100 %, primera 0 %; imperativos 0 y segunda persona 0 %; diálogo 0; sujeto «nombre propio» 19,4 % (análisis 3). Narrador: la voz que presenta y cita a dieciocho fuentes (lectura de esta pieza) |
| 14 | Estilometría | M | C | Delta de Burrows al perfil medio de UR **0,47** (aviso > 0,7; mediana de URS 0,52, p90 0,66, máxima 0,95: la pieza está entre las más cercanas); obras más cercanas (no informan): *Zalacaín* 0,67, *Aurora roja* 0,68, Martín Santos 0,72 |
| 15 | Sentimiento | — | N | no se aplica (el léxico de polaridad falsea ironía, mito y vocabulario técnico; la urgencia de The Clash se mide por las filas 65 y 58) |
| 16 | Entidades (NER) | M | H | entidades 4,6 por 100, personas 1,3, lugares 1,3 y organizaciones 0,4 (dentro); **cifras 1,7 por 100 ↑** (p90 del canon 0,5; p90 de URS 1,4: fuera de los dos): las 48 cifras del cuerpo (F5); frases con entidad o cifra 69,2 % (dentro) |
| 17 | Sinteticidad | M parcial | C | ráfaga CV 0,5 y salto medio entre frases 0,7 (dentro; el salto, en el borde del p90 del canon); secuencias de 4 palabras repetidas 0,8 % (dentro). Perplejidad: no medida |
| 18 | Plantillas | M | C | esqueleto repetido 6,4 % (alarma 8 %: no salta; p90 del canon 7,4); dos primeras palabras repetidas 0,0 %; 4-gramas repetidos 0,8 % (dentro) |

Recuento de los 18: **C 7** (1, 4, 8, 13, 14, 17, 18), **H 5** (2, 3, 5, 9, 16), **O 5** (6, 7, 10, 11, 12), **N 1** (15). Falsos positivos conocidos: «esdrújulas 10,4 %» (vocabulario técnico: *hidrógeno*, *oxígeno*); «Huerta 89,5» (frases largas de palabras cortas y fórmulas); «solape 3,7 % y frases sin palabra común 44,0 %» (el mismo tema y las mismas palabras en todo el cuerpo); «cifras 1,7 por 100» (la pieza trata de energías, solubilidades y concentraciones); «presente 79,7 %» (voz de investigación y fenómeno: normas 2 y 28).

### 2.1 · Las cinco filas de Luis: lectura preparada y propuesta (la firma es de Luis: cumple · no cumple · fricción)

**Textos fijos de contraste.** Epígrafe: «Tras cualquier cobardía se esconde el miedo a pensar». Primer párrafo de la Introducción (tal como lo cita el informe de NATURCIENCIA III del 19/12, que lo comprobó en `urtz.html`; hoy no lo reabrí): «Natura: nacidos de UR. Ura: agua en euskera. Desde esa coincidencia elemental, el euskera opera como la caja negra de una humanidad en colisión permanente… Estas páginas se adentran en una posible cosmogonía paleolingüística y en su posterior usurpación sistémica: la 'T'».

**6 · Semántico.** Términos con más de un sentido o sin declarar: (1) **«reacción»**: la global («2H2 + O2 → 2H2O», S23) y la cadena de reacciones elementales (S48-S49): la pieza las separa con Liñán y Urrutia («una descripción muy parcial») y lo dice; cumple. (2) **«mezcla»**: de gases (S17), de reactivos (S50) y la de Menor-Salván (S52): mismo sentido. (3) **«sale»** ×8: de la materia (S4), del gas (S9), del agua (S24-S25, S47), del metal (S77): verbo corriente, no término propio. (4) **«manual»** ×4 con tres referentes (Sease ×3, Chicote ×1): C22, C29 y C34 los separan. (5) **«ignición»** (S49, S54): «periodo de ignición» de Liñán; no se define en el cuerpo; C17 deja una sola mención. (6) **«pasividad» / «pasivación»** (S61 y entrada (17)): C53 lo define. (7) **«karst»**, **«Plioceno»**, **«tepuyes»**, **SONAR** y **SOFAR**: sin definir hasta C61, C62 y C67. (8) **«agua»**: elemento de Tales (S1-S3), compuesto (S11-S14), producto de la llama (S19 en adelante) y medio (S104): es el tema; sentido declarado en cada apartado. (9) **«cuerpo»**: 0. (10) **«UR»** (S18): la lectura que se declara en una frase; coincide con el glosario. Propuesta: **fricción** hasta aplicar C22, C29, C34, C53, C61, C62 y C67; **cumple** después. Carga que conserva: el agua como tema único de cinco apartados.

**7 · Temático.** Tema principal: lo que el agua hace a la materia, contado con fuentes de química, conservación y acústica: de elemento a compuesto (P1-P5, 460 palabras), producto de la llama y de la vida (P6-P17, 998), lo que devuelve al mineral (hierro y bronce: P18-P22, 553), lo que disuelve (mármol y vidrio: P23-P28, 663) y lo que suena (P29-P31, 262). Los cinco `<h4>` coinciden con los cinco subtemas. **Deriva:** «Fuego» es el tramo mayor (998 palabras, 34 % del cuerpo) y reúne la energía del enlace, el Hindenburg, las ballenas, la fisiología, Liñán y Urrutia, Menor-Salván y las células de combustible; el hilo es «el agua sale de la llama». Los datos huérfanos son los de S39 (barbas y carne de ballena: F9) y S8 (el vidrio de Vitro antes de su apartado: F2). Propuesta: **cumple**. Carga que conserva: los cinco títulos de Luis.

**10 · Pragmático.** Marcadores: imperativos 0 y segunda persona 0, cautelas 0 propias (las de la fuente van atribuidas). Frases que explican el texto o su propio recorrido: S19 («como se acaba de ver»: C8) y S100 («confirma la lección»: C33). Encuadre: S18 es la única frase de UR y no se justifica. Presupone un lector que sabe qué es el hidrógeno, un mol y un pH (F5, F3). Propuesta: **cumple** una vez aplicada C8.

**11 · Discurso.** Voces: un historiador de la ciencia (Menéndez Viso: la ciencia como suma de héroes y de institutos, y él mismo lo señala), un profesor de química inorgánica y un ejercicio sin autor, conservadores de una institución romana de conservación (ICCROM), restauradoras de Málaga, una guía de ingeniería, un trabajo de karstología (Aranzadi) y un manual de acústica; no hay comunidad hablando. Vocabulario cargado y poder: «farsante» y «mago supremo» de Stevenson (con su fecha: 101 AP), «el bombeo ha agotado los manantiales» (S84), «ardiendo por completo en unos escasos cuarenta segundos» (entrada (9)). Sesgo y atribución: once atribuciones desbordan la fuente o se leen contra ella (C1, C2, C6, C10, C24, C26, C37, C38, C39 y las de C9 y C12 y C17); la presentación del Hindenburg va sin referencias (V14); la humedad según De Guichen y según Amor y Arcos se contradice (F8). Propuesta: **fricción** (C1, C2, C6, C10, C24, C26, C37-C39; F8; V14). Carga que conserva: la voz de cada fuente con su cautela.

**12 · Intención.** Dominante: **informar** (qué dicen la química, la conservación y la acústica del agua); subordinada: **argumentar** (S18: la lectura de UR de los tres nombres griegos). Contraste con el epígrafe: la pieza dice lo que las fuentes dicen sin suavizarlo (el Hindenburg, el bronce que se enferma, el vidrio que se disuelve): sin cobardía de dato. Contraste con la Introducción: S18 lee tres nombres (gas, flogisto, hidrógeno) y activa el fonema; no nombra la «usurpación sistémica» ni la 'T' (fila 16; el tema político es el de NATURPOLÍTICA). Registro: marca `(*-red)` aún abierta; propuesta como fila 4. Propuesta: **cumple**.

**Fila 85 · Inventario de imágenes (qué imagen tiene fuerza descomunal lo decide Luis):** «Los ingenieros dibujan el hierro con agua» (S59: imagen con dato: el diagrama de Pourbaix); «Bajo tierra el agua tiene operarios para el hierro» (S63: las bacterias ferruginosas de los pozos de Hicacos); «El mar también dio luz» (S37: el saín de las ballenas); «Del enlace del agua sale el calor» (S27); «Sin llama también queman los animales» (S44); «El mármol tiene fama de eterno, y el agua también lo mide» (S80); «Primero toma el agua, pues, el sodio que lo hace fundible» (S99: inferencia propia que une el sodio de S94 y el de S98); «Escribieron la historia de la acústica submarina un lago y las guerras» (S109); y S18, que es la lectura de UR. Todas llevan un dato verificable en la frase o en la siguiente; las que solo anuncian (S22, S56) van a F1.


## 3 · Concordancia de palabras (recorrido 3)

**(i) `ur` y 'T'.** Cuerpo: 34 `ur` rojos según la herramienta (31 `ur`, 1 `UR` y 2 `Ur`: *Urrutia* ×2); mi recuento sobre el HTML da 36 con el título (`NATURCIENCIA` y su pie), todos rojos; glosa: 72 (66 `ur`, 3 `UR`, 3 `Ur`); `ur` sin marcar: 0 en el cuerpo y en la glosa (herramienta); «rojos que no son `ur`»: ninguno. 'T': **0 apariciones** en el cuerpo y en la glosa (nada que poner entre comillas). El `UR` de S18 va en redonda y en rojo (Norma 16: nunca en cursiva). Las palabras con `ur` consecutivas reales que el HTML marca son, entre otras, *Aurelio*, *durante*, *Hindenburg*, *Lakehurst*, *Urrutia*, *impuro*, *pura*, *hidrocarburo*, *temperatura*, *fisuras*, *picaduras*, *obturación*, *restaurador* y *Sturm*.

**(ii) Palabras de contenido repetidas (cuerpo, 4 o más casos; la herramienta), con sentencia (27):**

| palabra | casos | sentencia |
|---|---|---|
| agua / aguas | 68 | absuelta: es el tema de la pieza y de todas las citas |
| hidrógeno | 26 | absuelta: es el tema de «Fuego» |
| sales / sale | 17 | absuelta: «sale» (de la materia, del gas, del agua, del metal) y «sales» (químicas) son palabras distintas; «sale» ×8 en usos distintos |
| vidrio, oxígeno, hierro, aire | 15, 15, 13, 11 | absueltas: son el objeto de sus apartados |
| tres | 9 | absuelta: «tres siglos», «tres nombres», «tres cuartas partes», «tres moléculas», «tres motores», «tres regiones», «tres muestras», «tres mil» |
| reacción / reacciones, bronce / bronces, sodio, tierra, sílice | 8, 8, 7, 6, 6 | absueltas: el tema |
| **manual** | 4 | **señalada**: tres referentes distintos (Sease en S73, S91, S102; Chicote en S105): C22, C29 y C34 |
| **«Sin llama también» (S44) / «También sin llama» (S56)** | 2 | **señalada** (F1) |
| **«manchas verdes (muy) brillantes» y «enfermedad del bronce»** | 2 y 3 | **señalada**: S71 y S74 las repiten en dos párrafos seguidos (C23; la tercera aparición, S76, la nombra con C24) |
| **«según» / «Según»** | 7 | **señalada** (F4): S21, S31, S58, S90, S91 y S101 abren con el mismo molde (el séptimo no abre frase) |
| «modo» (de modo que ×3), «casi» ×6, «superficie» ×6, «metal» ×6 | 6 | absueltas: «de modo que» une dos hechos distintos cada vez; «casi» y «superficie» no se repiten en la misma frase |
| «enlace(s)», «energía», «libera/liberada» | 5, 4, 4 | absueltas: la energía del enlace (S23-S28) y de los alimentos (S45-S46) |
| «mezcla» ×4, «inflamable» ×4, «nombre(s)» ×4 | 4 | absueltas: son el hilo de S17, S50-S52 y de S18-S21 (las tres palabras de S18 se repiten a propósito) |

Vigiladas: «cuerpo» 0; «memoria» 0; «alguien» 0; «quien/quienes» 0; «a veces» 0; «aquí» 0; «aparece» 0; «hace… años» 0; «pestaña» 0; «el libro» 0 (en el cuerpo ni en la glosa); «el capítulo» 1 en el cuerpo (S10, C4) y 2 en la glosa («cap. I», «el capítulo 3»: referencias de fuente); «hoy» 1 en el cuerpo (S36, C12) y 1 en la glosa (entrada (7), C69); «todavía» 1 (S26, C9); «actual» 1 en el cuerpo («1.500 actuales», S110: la velocidad del sonido no envejece) y 1 en la glosa (cita literal de López Tacoronte); «siglo» 1 (S20, siglo XVI de la presentación); «puede/pueden» 6 en el cuerpo (fila 64).

**(iii) Términos propios contra el glosario y la Norma 49.** `UR` 2 casos con la grafía del glosario (el de S18 y el de «NATURCIENCIA» del título); 'T' 0; «URbe» 0; «memoria» 0.

**(iv) Ortografía, concordancia y tipografía (63).** Espacios dobles 0; falta espacio tras punto 0; comillas rectas 0; comillas «» abiertas 190 y cerradas 190 (cuerpo y glosa); comillas inglesas “ ” (6) dentro de angulares: correctas (63.2); paréntesis 134 y 134; ¡!: 2 y 2; **llamadas antes del signo: las 33** (la de S3 va tras la comilla de cierre y antes del punto: `sentido»{1}.`, correcto). La herramienta marca: «palabra repetida seguida» 1 (**«del del» de la entrada (17): C54**); «tres puntos ASCII» 1 (**«[...]» de la entrada (8): C68**); «acentos en desuso» 4 (*éste*, *sólo* ×3: **citas literales de Moratal, De Guichen y Amor y Arcos; se quedan, 63.3 b**); «cifra de cinco o más dígitos sin punto» 3 (identificadores: Redalyc 10413113, Dialnet 832294 ×2); «signos ¿? abre 0 cierra 1» (el «?» de la URL de Redalyc); «falta espacio tras ;» (la misma URL). **Léxico desconocido: 432 palabras** (nombres propios, términos de química y conservación, y formas de las citas); leídas todas: ninguna errata de letra en la voz de la pieza. Voces españolas que no pude consultar en el DLE (`dle.rae.es` no responde): *cinc/zinc* (C25: el DPD admite las dos y prefiere *cinc*), *sonar/sónar* (C38: unificar), *tepuy*, *Plioceno*, *saín*, *higroscópico*, *obturación* (V2, V5). «Micra» (S65): voz del DLE (micrómetro). «Libras» y «onzas»: unidades históricas con equivalencia en C43.

**(v) Nombres propios, cifras y fechas del cuerpo contra la glosa.** La herramienta detecta 125 (96 con respaldo en su entrada, 10 en otra entrada, 19 sin glosa); el cotejo completo, afirmación por afirmación, está en el apartado 7. Los 19 «sin glosa» son, uno a uno: «Academia de Ciencias de París», «Royal Society» (entradas (4) y (5): «la Academia», «Royal Society» en el capítulo, p. 33), «Nicholson y Carlisle» (entrada (5)), «XVI» y «174» de S20 (la presentación: C46 los trae), «Lakehurst» y «Estados Unidos» (entrada (9): «USA» y «gobierno estadounidense»), «Instituto Nacional de Técnica Aeroespacial» (entrada (14): «INTA»), «OH y O» (entrada (14)), «William Grove» y «112» (entrada (16): «1838» = 112 AP), «Mercedes Amor y Estrella Arcos» (entrada (22): «Álvarez Rubiera… von Haartman»), «Costa del Sol», «Universidad de Málaga» y «0,026» (entrada (23): «Costa del Sol» y «Universidad de Málaga» están en el artículo, no en la entrada; 0,026 es el 0,026 mm/año que la entrada trae), «Paul Duffer» (entrada (27): «Paul F. Duffer»), «1.500» y «1.435» (entrada (33): «1500 m/s», «1435 m/s»; P30 sin llamada: C40). Ninguno queda sin respaldo de fuente; los que quedan sin identificar son los de F3. **Cabeceras de la glosa que no son palabra literal del cuerpo:** las 33 (convención «Fuente: tema» de la serie NAT, 18.7).


## 4 · Baroja-Orwell, de corrido (recorrido 1; Norma 36 con los moldes de la 59 y la 60)

**Declaración.** Es lectura mía del texto entero, cuerpo y glosa, de una sentada; **no he leído a Baroja ni a Orwell para compararlos** (los PDF del canon están en `/tmp/ur-canon/` y no los abrí) y las cifras del corredor del apartado 2 son del caché, no de esta lectura. Registro de la pieza: sin fijar (`(*-red)`); la leo como lectura de fuentes científicas y técnicas con una frase de UR en el cierre del primer apartado.

**Lo que funciona (conservar).** La pieza se parece a un cristal de ventana en lo mejor de sí: cada afirmación va pegada a un objeto o a una cifra y el símbolo llega anclado en un hecho verificable (36.1). Lo más llano es lo mejor: el sauce que gana 164 libras mientras la tierra apenas cambia (S5); el vidrio soluble que «se licúa con la humedad del aire» (S6); el dirigible que ardió con 97 personas a bordo y del que murieron 35, con la fuga de la válvula y el agua de los depósitos cayendo sobre la gente (S31-S33); la pregunta de Liñán y Urrutia, que desarma «2H2 + O2 → 2H2O» con «una descripción muy parcial» (S48); los pozos de Hicacos con incrustaciones pardo-rojizas y bacilos de una micra (S64-S66); el bronce que se enferma con el 45 % de humedad y que se salva con el 35 % (S71); el mármol que pierde 26 metros cúbicos por kilómetro cuadrado y año (S81); el karst de cuarcita bajo 3.000 a 4.000 milímetros de lluvia (S87); el vidrio que «se disuelve» donde el agua se queda (S94-S96); el sonido que baja a 1.500 metros por segundo y que se refleja casi entero en la superficie (S105, S112). La frase de UR (S18) llega después de los tres nombres y no antes: gas, flogisto, hidrógeno, y «los tres dicen lo que nombran»: la lectura la llevan los hechos. La pieza no cierra con consigna: acaba en un dato (S112), sin más solemnidad que un tendero cerrando la persiana (36.4). Los cinco `<h4>` son anclas de un giro real (de elemento a compuesto, la llama, el hierro y el bronce, el mármol y el vidrio, el sonido).

**Lo que no funciona, en el orden en que se oye.**
1. **S4-S5.** «Fue el primero que midió» (C1) y «menos de dos onzas» (C2): la fuente da la experiencia y las dos onzas; el cuerpo mejora la primacía y cambia la cifra.
2. **S8.** «Es, a su manera, la química del sodio y la humedad que Vitro describe en el vidrio manchado»: un nombre sin presentar que adelanta lo que S92-S99 cuentan, y «a su manera» (F2).
3. **S10.** «lo que el metal pierde al quemarse, una teoría que el capítulo describe…»: el apositivo no concuerda y «el capítulo» no tiene antecedente (C4).
4. **S19-S21.** «como se acaba de ver» narra el recorrido; la atribución «Según la presentación…» cuelga de la frase que no la necesita y deja sin ella la de Cavendish y Paracelso (C8).
5. **S32.** «lo impidieron» se puede leer al revés de lo que cuenta la fuente (C10).
6. **S47 y S104.** Dos negaciones («De golpe no sale el agua», «El mar no está callado») que anuncian lo que la frase siguiente o el subtítulo ya afirman (C16, C36).
7. **S54.** El «periodo de ignición» como «factor externo»: un tramo de la reacción confundido con lo que la activa (C17).
8. **S58.** Tres oraciones empalmadas con coma bajo un solo «Según» (C18).
9. **S60 y S69-S70.** «Los diagramas… que llevan por nombre el medio»; «Su figura lo resume al decir…» y un «Sin agua se queda en la superficie» sin sujeto (C19, C20, C21).
10. **S73, S91 y S102.** «El manual de primeros auxilios» es una autora (Sease) y tres referentes distintos de «manual» en un mismo recorrido (C22, C29, C34).
11. **S95-S98.** El pH de 9,9 que parece el del vidrio y no el de la solución (C30); el sujeto de «lleva» que es el predicado de la frase anterior (C32).
12. **S106-S112.** Dos frases sin atribución tras un «recuerdan… que», «cetáceos» por «mamíferos marinos», tsunamis y volcanes contados como fuentes distintas de ruido, «se acuñó», y un «Ese mismo trabajo» que no ha aparecido (C37-C41).
13. **Las cartelas.** 20 de 31 párrafos abren con una frase de 9 palabras o menos; las mejores llevan imagen («Bajo tierra el agua tiene operarios para el hierro»), las peores solo anuncian (S22, S56: F1).
14. **La glosa** (33 entradas, 60 % del total) tiene la erudición bien puesta y cinco citas no literales, 15 notas de proceso, un dato mal leído y varios términos sin definir (karst, Plioceno, tepuyes, SONAR, SOFAR).

**Moldes de la 59 y la 60 (36.9).** «Antes de ser / antes de que / ya estaba / hasta que / sin nombre»: 0 (la única «Antes,» de S20 es cronología literal, que C8 quita); «Quien X decide Y»: 0; «decide(n) + quién/qué»: 0.

**Veredicto de recorrido 1 (sin porcentaje):** no hay voz hueca ni falsa; hay once atribuciones o cifras que no son las de la fuente, dos negaciones previas a una afirmación, un sujeto abstracto, un nombre propio sin presentar y una glosa que cuenta cómo se leyó en vez de decir qué dice. Nada de lo anterior rebaja la carga mitopoética si se corrige el molde y no la imagen (Norma 48, escalón 2): C1-C41 conservan «los ingenieros dibujan el hierro con agua», «operarios», «el mar también dio luz», «lo duro también se disuelve» y la frase de UR.

## 5 · Línea por línea (recorrido 2): veredicto de cada frase

Cada frase se contrastó con las filas L y S; «sin hallazgo» significa que ninguna fila L o S levanta bandera. Numeración de la batería (S1 a S112; 112 frases reales, sin falsos cortes; los números coinciden con `medidas_CIENCIA_II.md`); palabras sin contar las llamadas. «>40» = 18 de 112 frases (S12, S28, S33, S35, S38, S45, S48, S61, S71, S73, S81, S87, S90, S91, S95, S101, S105 y S112); «>58» = ninguna (máximo S48 con 56). Párrafos P1 a P31 (los 5 `<h4>` no cuentan como párrafo). El hallazgo repetido se cuenta cada vez (II.4). Tras el recorrido, la **pasada de sentido** (¿quién hace qué, para qué, tiene sentido?): casi todas las frases tienen un actor que puede hacer lo que se le atribuye; las que dudan son S32 (las disputas que «lo impidieron» y se leen al revés de lo que cuenta la fuente: C10), S54 (un periodo que hace de «factor externo»: C17), S70 (un «se queda» sin sujeto: C21), S100 («el vidrio confirma la lección»: C33) y S112 («ese mismo trabajo» sin antecedente: C41).

| Frase | Párrafo | Palabras | Veredicto |
|---|---|---|---|
| S1 | P1 | 7 | sin hallazgo: «milenios» genérico (50.8); frase breve que abre la pieza |
| S2 | P1 | 14 | sin hallazgo de norma; Menéndez Viso sin identificar (F3); *substantia* y *hypokeímenon* ya en cursiva; K: ✓ |
| S3 | P1 | 15 | sin hallazgo: los dos fragmentos son de la entrada (1); «propuesta» de la fuente = abordar la historia del agua (K parcial) |
| S4 | P2 | 21 | **H**: «el primero que» no es de la fuente (C1); «sale… sale» |
| S5 | P2 | 35 | **H**: «menos de dos onzas» frente a «dos onzas» (C2); 164 y doscientas libras ✓; sin equivalencia de unidades (C43) |
| S6 | P2 | 39 | sin hallazgo de norma; ✓ con la fuente; álcali y sílice sin definir (sin propuesta) |
| S7 | P2 | 18 | sin hallazgo: ✓; *cháos* ya en cursiva |
| S8 | P2 | 18 | **F2**: Vitro sin presentar y adelantado; «a su manera» (tibieza); lectura de la pieza |
| S9 | P3 | 33 | **H** (baja): «vio arder» (C3); «sin darse cuenta…» ✓ (la cita de la entrada no es literal: C45) |
| S10 | P3 | 27 | **H**: apositivo que no concuerda y «el capítulo» sin antecedente (C4) |
| S11 | P4 | 11 | **H** (baja): «La prueba» sin objeto (C5); abre por artículo |
| S12 | P4 | 42 | sin hallazgo: ✓ 167 AP y 169 AP; 42 palabras (> 40); «Laplace» sin identificar (F3) |
| S13 | P4 | 22 | **H**: «la descompusieron» (C6) |
| S14 | P4 | 40 | sin hallazgo de norma: «daba agua y no ácido» es dato de la fuente (no «no X, sino Y»); 40 palabras; tres «y» |
| S15 | P5 | 4 | cartela de 4 palabras que abre párrafo (F1); «No todos lo aceptaron» (negación de transición, sin «sino») |
| S16 | P5 | 39 | **H**: «llamaba» (C7); 101 AP y 150 AP ✓; Nicholson y Carlisle sin identificar (F3) |
| S17 | P5 | 37 | sin hallazgo: ✓ las dos citas son literales de la entrada (5) |
| S18 | P5 | 38 | frase de UR (tesis de Luis, nota 362): no se corrige; «tres nombres griegos»: el origen griego de «hidrógeno» no está en ninguna entrada (V8); tres «que» |
| S19 | P6 | 11 | **H**: «como se acaba de ver» narra el recorrido (C8) |
| S20 | P6 | 32 | **H** (con S21): la atribución de la presentación va en S21 y no aquí; «siglo XVI» y «174 AP» no están en la entrada (C8, C46, V1) |
| S21 | P6 | 23 | **H**: la atribución «Según…» cuelga de una imagen de la pieza (C8) |
| S22 | P7 | 6 | cartela de 6 palabras que anuncia S23 (F1) |
| S23 | P7 | 37 | sin hallazgo: ✓ 283 kJ y 15 → 83 °C; Mendoza sin identificar (F3); 283 frente a 244 (F6) |
| S24 | P7 | 14 | sin hallazgo: ✓ |
| S25 | P7 | 37 | sin hallazgo: ✓ («tres cuartas partes») |
| S26 | P7 | 11 | **H** (baja): «todavía» (C9) |
| S27 | P8 | 7 | cartela de 7 palabras con imagen («Del enlace del agua sale el calor»; F1) |
| S28 | P8 | 53 | sin hallazgo de norma: ✓ 436, 496, 464 y 244 (436 + 248 − 928 = −244); 53 palabras; ficha de cuatro cifras (F5); F6 |
| S29 | P8 | 28 | sin hallazgo: ✓ ~3.000 °C y los tres motores; «funcionaban» pasado ✓ (28) |
| S30 | P9 | 6 | sin hallazgo: imagen con dato (46) |
| S31 | P9 | 23 | sin hallazgo: ✓ 6 de mayo de 1937, 97 y 35; día y mes exactos (F5); «la misma presentación» refiere a S20 tras C8 |
| S32 | P9 | 23 | **H**: «lo impidieron» se lee al revés de la fuente (C10) |
| S33 | P9 | 49 | **H** (baja): «explicaría» (C11); 49 palabras; tres «y» y tres «que» |
| S34 | P10 | 9 | sin hallazgo: «además» liga con S33 |
| S35 | P10 | 49 | sin hallazgo de norma: ✓ (el modal «pueden» es de la fuente); 49 palabras, cuatro «que» |
| S36 | P10 | 17 | **H** (baja): «hoy» (C12) |
| S37 | P11 | 5 | cartela de 5 palabras con imagen («El mar también dio luz»; F1); «dio» en pasado ✓ |
| S38 | P11 | 51 | sin hallazgo de norma: ✓ 15 m, 70 t y saín; cuatro «y» y tres «que»; 51 palabras; Arias sin identificar (F3) |
| S39 | P11 | 21 | **H** (baja): «las barbas» sin antecedente (C13); fuera del hilo de la luz (F9) |
| S40 | P12 | 8 | sin hallazgo: afirmación general que S41 prueba |
| S41 | P12 | 31 | sin hallazgo de norma: ✓; fórmula general CnH2n+2 (F5) |
| S42 | P12 | 31 | sin hallazgo: ✓ cita literal |
| S43 | P12 | 22 | sin hallazgo: ✓ tres «que» (completivas de atribución) |
| S44 | P13 | 6 | cartela de 6 palabras con imagen (F1); «Sin llama también» se repite en S56 |
| S45 | P13 | 44 | **H**: «seis oxígenos» (C14) |
| S46 | P13 | 38 | **H**: sujeto de «resume» (C15) |
| S47 | P14 | 6 | **H**: negación previa a la afirmación de S48 (C16) |
| S48 | P14 | 56 | **H** (baja): «advertían» (C16); 56 palabras (máximo de la pieza; límite 58); 1969 (F7) |
| S49 | P14 | 26 | sin hallazgo: ✓ («las dos primeras» etapas = periodo de ignición) |
| S50 | P15 | 18 | sin hallazgo: lectura de Menor-Salván con su frase delante |
| S51 | P15 | 23 | sin hallazgo: ✓ (Real Sociedad Española de Química; divulgación) |
| S52 | P15 | 37 | sin hallazgo: ✓ cita literal de Menor-Salván |
| S53 | P15 | 19 | sin hallazgo: ✓ cita literal de Menor-Salván |
| S54 | P16 | 20 | **H**: el periodo de ignición no es un factor externo (C17) |
| S55 | P16 | 32 | sin hallazgo de norma (frase llana aplicada el 20/12, nota 362): «destino de la materia que no vive» y «se sostiene con agua» son lectura de la pieza (K parcial); sujeto «La frase» |
| S56 | P17 | 7 | cartela de 7 palabras redundante con S57 (F1) |
| S57 | P17 | 27 | sin hallazgo: ✓ (1838 = 112 AP; «Willian» de la fuente corregido a «William» en el cuerpo) |
| S58 | P17 | 35 | **H**: empalme de tres oraciones bajo un solo «Según» (C18); «hidrólisis inversa» es el término de la fuente (V3) |
| S59 | P18 | 7 | cartela de 7 palabras con imagen (F1; fila 85) |
| S60 | P18 | 20 | **H**: «llevan por nombre el medio» (C19) |
| S61 | P18 | 43 | sin hallazgo de norma: ✓ (ejes pH y E y regiones comprobados en la figura 132); regiones de corrosión, pasividad e inmunidad definidas en C53; 43 palabras |
| S62 | P18 | 32 | sin hallazgo: ✓ cinco metales (catálogo); Karina Cruz sin identificar (F3) |
| S63 | P19 | 9 | cartela con imagen («operarios»; F1; fila 85) |
| S64 | P19 | 26 | sin hallazgo: ✓ (organopónicos; pozos de Hicacos) |
| S65 | P19 | 37 | sin hallazgo: ✓ (tres muestras, micra, *Gallionella* en cursiva en el cuerpo; falta en la entrada: M4); 2023 (F7) |
| S66 | P19 | 27 | sin hallazgo: ✓ |
| S67 | P20 | 7 | cartela de 7 palabras (F1) |
| S68 | P20 | 40 | sin hallazgo: ✓; ICCROM sin desarrollar (V12); 40 palabras |
| S69 | P20 | 24 | **H**: una figura «dice» (C20) |
| S70 | P20 | 23 | **H**: sujeto elíptico (C21) |
| S71 | P20 | 50 | sin hallazgo de norma; K parcial: «se reactivan en el lapso de una hora» omite el «puede producirse» de la fuente; 50 palabras; tres «y» |
| S72 | P21 | 7 | cartela de 7 palabras: «No lavar» es la instrucción (se queda; F1) |
| S73 | P21 | 43 | **H**: «el manual» anónimo (C22) |
| S74 | P21 | 23 | **H**: repite S71 (C23) |
| S75 | P21 | 35 | sin hallazgo: ✓ (1982, 15 %); Foley sin identificar (F3); 1982 (F7) |
| S76 | P22 | 16 | **H**: «lo mismo» (C24; F8) |
| S77 | P22 | 33 | sin hallazgo: ✓; «no sale» es la negación de la fuente («no es factible mediante un simple lavado») |
| S78 | P22 | 26 | **H** (baja): zinc/cinc (C25) |
| S79 | P22 | 25 | sin hallazgo: ✓ |
| S80 | P23 | 12 | cartela con imagen («el agua también lo mide»; fila 85) |
| S81 | P23 | 46 | sin hallazgo: ✓ 26,4 m³/km²·año = 0,026 mm; «triásicos» sin definir (F3); Universidad de Málaga fuera de la entrada (C70) |
| S82 | P23 | 18 | sin hallazgo: ✓ |
| S83 | P23 | 26 | **H**: «Solo encuentra… desarrollado» (C26) |
| S84 | P23 | 25 | **H** (baja): «ha agotado» (C27); «travertinos» sin definir |
| S85 | P24 | 28 | sin hallazgo: ✓ Aranzadi y *Munibe* en cursiva ✓; karst definido en C61 |
| S86 | P24 | 29 | **H**: unidades de la escala (C28) |
| S87 | P24 | 41 | sin hallazgo: ✓ 3.000-4.000 mm; «tepuyes» sin definir (C62) |
| S88 | P24 | 30 | sin hallazgo: ✓ cita literal |
| S89 | P25 | 9 | sin hallazgo: imagen física; «sale» ×1 más |
| S90 | P25 | 44 | sin hallazgo: ✓ 44 palabras; cuatro «y»; abre por «Según» (F4) |
| S91 | P25 | 43 | **H**: cadena de «que» y «el manual» (C29) |
| S92 | P26 | 9 | sin hallazgo: «pasa por inmune y no lo es» (la creencia común sostiene la premisa; no es «no X, sino Y») |
| S93 | P26 | 24 | sin hallazgo: ✓; Vitro y Duffer sin identificar (F3); 1986 (F7) |
| S94 | P26 | 27 | sin hallazgo: ✓ |
| S95 | P26 | 45 | **H**: alcance de «hasta un pH de 9,9» (C30); 45 palabras |
| S96 | P26 | 35 | **H** (baja): «no ocurre» (C31) |
| S97 | P27 | 9 | sin hallazgo: define el vidrio corriente |
| S98 | P27 | 36 | **H** (baja): sujeto de «lleva» (C32); cuatro «y» |
| S99 | P27 | 11 | sin hallazgo: cierre con inferencia propia que une S94 y S98 (31: aporta dato); hipérbaton y «pues» (gusto, fila 85) |
| S100 | P28 | 6 | **H**: remite al hilo de la pieza (C33) |
| S101 | P28 | 55 | sin hallazgo de norma: ✓ 55 palabras; tres «y»; «higroscópico» definido en la entrada (29) |
| S102 | P28 | 32 | **H**: «el manual» anónimo y «no se debe quitar» (C34) |
| S103 | P28 | 23 | **H**: «pueden destruirlo» (C35) |
| S104 | P29 | 5 | **H**: negación que repite el subtítulo (C36) |
| S105 | P29 | 46 | sin hallazgo: ✓ 1.500 m/s y cinco veces; SUBMON y NOAA sin desarrollar (V13); tres «y» |
| S106 | P29 | 11 | **H**: sin atribución; simplificación de la fuente (C37; V6) |
| S107 | P29 | 26 | **H**: «cetáceos» por «mamíferos marinos» y «tres mil» sin unidad (C37); «clicks» (M1) |
| S108 | P29 | 36 | **H**: tsunamis y volcanes como fuentes distintas (C38); lista de 11 elementos de la fuente (catálogo; 36.7) |
| S109 | P30 | 12 | cartela con imagen y dato (fila 85); inversión (sujeto pospuesto) |
| S110 | P30 | 40 | sin hallazgo: ✓ (124 AP = 1826; 1.435 m/s); «Colladon y Sturm» sin identificar (F3); tres «y» |
| S111 | P30 | 31 | **H**: «se acuñó» (C39) y párrafo sin llamada (C40); *sonar* en cursiva (M2) |
| S112 | P31 | 55 | **H**: «Ese mismo trabajo» sin antecedente (C41); términos opacos (F10); 55 palabras; tres «y» y tres «que» |


## 6 · Hallazgos en las cuatro categorías de I.5

Los hallazgos de una sola salida (A u O) están en el apartado 9 con su texto exacto; aquí solo las fricciones (más de una salida), las observaciones y lo que hay que verificar contra fuente. Cada uno lleva norma, cita, alcance y motivo.

### 6.1 · Incumplimientos que requieren decisión y fricciones (solo se apuntan, con norma, cita y motivo)

**F1 · Frases breves que abren párrafo · 26 y 38 · TEXTO.** Cita: S1, S15, S22, S27, S30, S34, S37, S40, S44, S47, S56, S59, S63, S67, S72, S89, S92, S97, S100 y S104 (de 4 a 9 palabras; S19 abre con 11 y C8 la deja en 7). Alcance: **20 de 31 párrafos (64,5 %)** abren con una frase de 9 palabras o menos; C16, C33 y C36 quitan tres (S47, S100, S104) y quedan 17 y, con S19 en 7 palabras tras C8, 18. La 26 pide que la frase breve no abra la marcha «de forma sistemática»; la mayoría lleva una imagen o un dato («Bajo tierra el agua tiene operarios para el hierro», «Esa misma reacción quemó un dirigible», «No lavar es la regla de campo»). Solo dos anuncian lo que dice la frase siguiente: S22 («Su reacción es la del agua.», antes de S23: «2H2 + O2 → 2H2O») y S56 («También sin llama el resultado es agua.», antes de S57: «sin combustión… entrega electricidad, calor y agua»); además S56 repite el molde de S44 («Sin llama también queman los animales»). Salidas: (a) dejarlas todas; (b) cortar S22 y S56, de modo que P7 abre «Aurelio Mendoza escribe la combustión del hidrógeno…» y P17 «Inventada en 112 AP por el inglés William Grove, la célula de combustible…» (las dos abren por nombre propio, 38.1 bis, motivo 1). **Propuesta: (b).** Decide Luis.

**F2 · S8 · 29 (nombre sin presentar), 27 (tibieza «a su manera») y 25 · TEXTO.** Cita: «Es, a su manera, la química del sodio y la humedad que Vitro describe en el vidrio manchado.» Alcance: 1 frase (16 palabras) que cierra P2. Nombra a Vitro dos apartados antes de que S93 lo presente («Vitro lo resume, en un documento técnico…»), es lectura de la pieza (la química del vidrio soluble de Van Helmont y la del vidrio de sosa-cal-sílice) y lleva «a su manera». La entrada (2) ya no la comenta (C44). Salidas: (a) cortarla; (b) dejarla identificando y quitando la tibieza: «Es la química del sodio y la humedad que describe Vitro, fabricante de vidrio, en el vidrio manchado.»; (c) dejarla. **Propuesta: (a)**: S99 («Primero toma el agua, pues, el sodio que lo hace fundible») cierra el vidrio con el dato delante y P2 acaba en la palabra «gas». Decide Luis.

**F3 · Nombres sin identificar · 55.12 y 29 · TEXTO y GLOSA.** Cita: Van Helmont (S4), Stahl (S10), Cavendish (S12), Laplace (S12), Nicholson y Carlisle (S16), Mendoza (S23), Moratal (S28), Karina Cruz (S62), Foley (S75), Amor y Arcos (S76), Arias (S38), Vitro y Duffer (S93), Pourbaix (S60), Colladon y Sturm (S110). Alcance: unos veinte nombres. Lo que ya identifica el cuerpo: Menéndez Viso (solo como autor de la cita), Stevenson («miembro de la Royal Society»), Liñán y Urrutia («del INTA»), Menor-Salván («de la RSEQ»), De Guichen («conservador del ICCROM»), Galán («de Aranzadi»), Chicote y Castellote («de SUBMON y de la NOAA»), Stansfield («ingeniero británico») y Grove («el inglés»); populares: Boyle, Lavoisier, Paracelso, el Hindenburg. Salidas: (a) nivel 1 de ocho palabras o menos en la primera entrada donde aparecen, con lo que la fuente da: *Van Helmont* («fisiólogo flamenco, de Bruselas»: capítulo I, p. 26), *Stahl* («discípulo de Becher, 1659-1734»), *Cavendish* (1731-1810), *Laplace* (1749-1827), *Nicholson* (1753-1811) y *Carlisle* (1768-1840), *Moratal* («catedrático de Química Inorgánica, Universitat de València»), *Cruz* («profesora de Materiales de Ingeniería Química»), *Vitro* («antes PPG Industries»), *Duffer* («el Dr. Duffer, de *Glass Digest*») y *Colladon y Sturm* («Jean-Daniel Colladon y Charles-François Sturm»); *Foley*, *Amor y Arcos*, *Arias* y *Pourbaix* quedan en V9 y V11 porque las páginas que abrí no dicen quiénes son; (b) dejarlos (la prueba del lector general los trata como no populares solo si Luis traza así la frontera; F3 de NATURCIENCIA III se dejó). **Propuesta: (b)**, salvo Moratal (C8, que ya lo presenta como autor de la presentación) y Vitro (una frase de 8 palabras en la entrada (27): «Vitro (anteriormente PPG Industries): vidrio arquitectónico»). Decide Luis.

**F4 · Aperturas por preposición · 38 y 38.1 bis · TEXTO.** Cita: 38 de 112 frases (33,9 %; salvaguarda 20 %: ↑) abren por «En» (12), «Para» (6), «Según» (6), «Con» (5), «Sin», «De», «Entre», «Bajo», «Tras», «Durante», «Hasta» y «Antes»; **«Según X, …» abre 6 frases** (S21, S31, S58, S90, S91 y S101) y «Para X, …» otras 6 (S6, S60, S68, S73, S75 y S102; S68 y S102 son atribuciones). Con las 70 correcciones quedan 36 de 109 (33,0 %): las correcciones no cambian la proporción. La mayoría son fecha o lugar (motivo 2 de la 38.1 bis: «En 124 AP», «En la península de Hicacos», «En las sierras Blanca y Mijas»). Salidas: (a) dejarlas; (b) abrir por la fuente S90 y S101, que son la misma estructura («Según De Guichen, …»): S90 «De Guichen explica que la piedra y la cerámica son porosas, absorben por capilaridad el agua y las sales que lleva disueltas, y lo que se descubre son «piedras con sales, cerámicas con sales o mosaicos con sales», que al secarse cristalizan y pueden fracturarlas{25}.» (45 palabras) y S101 «De Guichen explica que bajo tierra la cal y el óxido de sodio se transforman en carbonatos, lo que da al objeto un aspecto iridiscente, y que si el contenido alcalino es alto el material corroído es higroscópico, de modo que al desenterrarlo el aire húmedo lo carga de agua y el aire seco cristaliza sus sales{29}.» (57 palabras: límite 58). **Propuesta: (b)**, y dejar las demás. Decide Luis (la 38.1 bis consulta cuando el arreglo cambia más que el orden).

**F5 · Cifras, fórmulas y fichas exactas en el cuerpo · 50, 56 y 29 · TEXTO.** Cita: 48 cifras y 5 años de calendario en 2.936 palabras (16,3 cifras por mil; mediana del libro 3,2; el análisis 16 da 1,7 por 100, p90 de URS 1,4); fórmulas en S23 («2H2 + O2 → 2H2O»), S41 («CnH2n+2 más (3n+1)/2 de oxígeno, que da n de dióxido de carbono y n+1 de agua») y S49 («H2 + OH → H2O + H»); la ficha de energías de S28 (436, 496, 464 y 244 kJ). Es una pieza de ciencia y la cifra pequeña y contable es la escena (56.1): 164 libras, 283 kJ, 97 y 35, 26 m³, 45, 35 y 15 %, 1.500 m/s. Pasan el «¿pierde fuerza si se quita?» los casos de narrativa; dudan las fórmulas generales (S41) y la ficha (S28). Salidas: (a) dejarlo todo (decisión de NATURCIENCIA III F5 y de POLÍTICA III F7: no se cambian cifras); (b) dejar todo y pasar a la entrada (12) solo la fórmula general del hidrocarburo: S41 queda «Los apuntes de termoquímica de un curso abierto escriben que la combustión de un hidrocarburo da dióxido de carbono y agua{12}.» (la entrada (12) ya lleva la fórmula completa). **Propuesta: (b).** Decide Luis.

**F6 · 283 kJ (S23) frente a 244 kJ (S28) · 18.5 y 29 · TEXTO.** Cita: S23 «cada mol de hidrógeno, dos gramos, libera 283 kilojulios» y S28 «un saldo de 244 kilojulios por mol de agua gaseosa». Alcance: dos cifras de la misma reacción en párrafos seguidos; la entrada (7) explica la diferencia («por el estado del agua y el redondeo: 286 kJ para el agua líquida en PA_5, 244 kJ para el agua gaseosa»), el cuerpo no. S42 explica más abajo el poder calorífico superior (agua líquida) e inferior (agua en vapor). Salidas: (a) dejarlo (la entrada lo cubre); (b) S28 acaba «…244 kilojulios por mol de agua gaseosa, menos que con la líquida{8}.» (57 palabras). **Propuesta: (b).** Decide Luis.

**F7 · Años de edición en el cuerpo · 56.2 c · TEXTO.** Cita: «En 1969, Liñán y Urrutia» (S48), «Un estudio de 2023» (S65), «un trabajo de 1982» (S75) y «un artículo de Paul Duffer de 1986» (S93). El año de edición de un informe va a la glosa o sale; los cuatro están en sus entradas. Salidas: (a) dejarlos; (b) quitarlos del cuerpo. **Propuesta: (a)** (F7 de POLÍTICA III: «se dejan las cifras y los años exactos»). Decide Luis.

**F8 · La humedad según De Guichen y según Amor y Arcos · 18.5 y 13 · TEXTO.** Cita: S71 «Con el aire húmedo llega la enfermedad del bronce, porque con más de un 45 % de humedad relativa los cloruros… se reactivan» y la entrada (22): «aunque, al contrario de lo que se piensa, no es más que un factor accesorio de la corrosión». Dos fuentes dicen cosas opuestas sobre el papel de la humedad y el cuerpo oye una (S71) y calla la otra: «describieron lo mismo» (S76) las juntaba (C24 lo corrige). Salidas: (a) solo C24; (b) C24 y una cláusula: «En Málaga, Mercedes Amor y Estrella Arcos describieron la enfermedad del bronce en las piezas de sus yacimientos y ven en la humedad un factor accesorio de la corrosión.» (P22 pasa de 100 a 108 palabras). **Propuesta: (a).** La salida (b) contradice el título del apartado («el agua devuelve el metal al mineral») y la decide Luis.

**F9 · S39 («Las barbas… y la carne se salaba y se exportaba a Francia») · 25 y 29 (dato huérfano) · TEXTO.** Alcance: 1 frase (21 palabras). El apartado trata de la luz que da el aceite; las barbas y la carne no. P11 acabaría «…porque ardía sin humo ni olor{11}.» (56 palabras; la llamada {11} pasa de S39 a S38). Salidas: (a) dejarla (con C13); (b) cortarla. **Propuesta: (b)**; con ella C13 cae. Decide Luis.

**F10 · S112 (última frase de la pieza) · 29 · TEXTO.** Cita (tras C41): «Un proyecto de fin de grado de ingeniería naval, el que cuenta esa historia, recoge que en la frontera entre agua y aire el cambio de impedancia es tan grande que el coeficiente de reflexión se acerca a la unidad, y la onda que llega a la superficie se refleja casi entera y sigue en el agua.» Alcance: 57 palabras; «impedancia» y «coeficiente de reflexión» son dos términos opacos sin traducción en la frase (la entrada (33) los trae con la cita); la 29 deja uno por pieza. Salidas: (a) dejarla; (b) «Un proyecto de fin de grado de ingeniería naval, el que cuenta esa historia, recoge que el sonido que llega a la superficie desde el agua se refleja casi entero y sigue en el agua.» (32 palabras). **Propuesta: (b).** Decide Luis.

**F11 · ¿Una pieza o dos? · 23 y 24 (2) · TEXTO.** Cita: 33 entradas (referencia 10-15), 2.936 palabras de cuerpo (p90 2.730) y cinco apartados con título propio. La 23 dice que, si tras la auditoría la glosa sigue alta, el cuerpo «probablemente cuenta dos capítulos en uno»; la 24, que ningún número es incumplimiento y que la pregunta es si hay dos temas con arco propio y título propio. Salidas: (a) dejar una pieza (el tema es único: lo que el agua hace a la materia); (b) partir después de «Fuego» (el agua como compuesto y como producto de la llama | metal, piedra, vidrio y sonido). **Propuesta: (a)**; la 25, punto 5 y la 39 no mandan partir ni fundir hasta la revisión final. Decide Luis.

**F12 · La cita de Menéndez Viso sobre el flogisto está también en NATURFILOSOFÍA · XVIII y 55.12 (d) · TEXTO.** Cita: «prácticamente el reverso perfecto del oxígeno» (S10 aquí; NATURFILOSOFÍA lo cita con la teoría de Kuhn y cuenta además a Warltire, Macquer, Watt y Priestley, que esta pieza no cuenta). Salidas: (a) dejarla en las dos (cada pieza se sostiene sola); (b) quitarla de esta. **Propuesta: (a).** Decide Luis.

### 6.2 · Observaciones de alto nivel sin intervención recomendada

- **Una sola frase de UR y ninguna 'T'.** Es el formato V de Luis; la activación de UR de la fila 16 depende de S18 y del fonema. Sin intervención.
- **S55 («La frase de Menor-Salván hace del agua el destino de la materia que no vive, y de la vida lo que se sostiene lejos de ese destino, y se sostiene con agua.»).** Frase aplicada por Luis el 20/12 (nota 362). El cotejo la deja en parcial: «el destino de la materia que no vive» y «se sostiene con agua» son lectura de la pieza; Menor-Salván dice que un sistema gobernado termodinámicamente conduce a un «sumidero termodinámico» y que, en el caso de hidrógeno y oxígeno, ese estado es el agua (entrada (15)). Sin intervención.
- **S71 y el modal «puede producirse».** El cuerpo dice «se reactivan en el lapso de una hora»; De Guichen: «Esto puede producirse en el lapso de una hora». Cualquier arreglo añade palabras a P20, que ya está en 146 de 150 (con C20 y C21); sin propuesta.
- **Ritmo.** 18 de 112 frases pasan de 40 palabras (16,1 %; p90 del canon 11,8), 15 tienen 8 o menos (13,4 %); desviación 13,8; ninguna pasa de 58 (máximo S48 con 56; con las correcciones, 57). La alarma de la 36.8 es por debajo de 2,5 %: no salta.
- **Glosa más larga que el cuerpo.** 4.378 palabras (60 %) hoy y 4.352 con las correcciones: la 24 no lo cuenta como incumplimiento. El nivel 2 lleva citas completas (55.8) y detalle que el cuerpo no usa (las entalpías de PA_5 en (10), Sudáfrica y Papúa en (24), el sulfito alcalino y el «ion-cloro» en (21)); no se poda.
- **«Hidrólisis inversa».** La fuente de las células de combustible llama así a la combinación de hidrógeno y oxígeno que da agua y electricidad; el término corriente sería «electrólisis inversa». El cuerpo lo entrecomilla y lo atribuye («Según un documento sobre ellas»): V3.
- **«Callister y Shackelford» (28).** La cabecera da como fuente a dos autores de manuales que el apunte de curso (sin autor) cita; la entrada lo dice («que remite a»). Convención «Fuente: tema» de la serie; sin propuesta.
- **Cabeceras y nivel 1.** Muchas entradas abren con un titular («Un mapa hecho con agua.», «Aceite que ardía sin humo.») en lugar de una identificación; es la convención de la serie y no se ha tocado en las otras pestañas; sin propuesta.
- **Dos glosas sin autor ni fecha ((10) y (16)).** Nota 262: pendiente de Luis; no se toca.
- **Fechas.** 0 «a. C.», 0 «d. C.», 0 «BP»; siete fechas en AP (167, 169, 150, 101, 174, 112 y 124), de las que las de (6) y (16) llevan su calendario dentro de una cita; 1969, 1937, 2023, 1982 y 1986 en calendario; «siglo XVI» y «Medievo» en la escala de siglos.

### 6.3 · Hallazgos orgánicos sin texto plano

- **`FUENTES.md`** (Norma 61.10, fila 101): las 18 fuentes de la pieza tienen fila, pero salvo la de Menor-Salván las asigna a «NATURETIMOLOGÍA III» (la pestaña en la que estaban el 04/12). Propongo cambiar el destino a «NATURCIENCIA II» en las filas de la gran historia (cap. I y VII), Moratal, Mendoza, PA_5, Ruiz Ojeda, Liñán y Urrutia, las células de combustible, Cruz, Díaz-Jauregui, el volumen de Stanley Price, Amor y Arcos, Andreo, Galán, Vitro, el apunte de vidrios, Chicote y López Tacoronte, y añadir a la fila de Mendoza que la entrada (13) ya no discute su cifra de abundancia (C50). No lo escribo aquí.
- **Cursivas** (apartado 9.2): M1-M6, a aplicar después de las correcciones.
- **Ortografía:** «cinc/zinc» y «sonar/sónar» (C25, C38): V2.

### 6.4 · Verificar contra fuente (no se dan por falsos; Claude los cierra con los textos cuando estén en el entorno)

- **V1 · Fecha del hallazgo de Cavendish.** La presentación de Moratal: «identificado como elemento por Cavendish (1776)»; el capítulo de Menéndez Viso (p. 32): Scheele lo recogió como «flogisto puro» y «lo mismo había hecho unos años antes Henry Cavendish», antes de 1775. Las dos fuentes difieren en la fecha y en lo que hizo Cavendish. C46 las pone en la entrada; **verificar la fecha con una historia de la química** (de memoria, la publicación de Cavendish sobre el «aire inflamable» es de 1766; dato sin cotejar, no se usa).
- **V2 · DLE y DPD.** *Cinc/zinc* (C25), *sonar/sónar* (C38), *tepuy*, *saín*, *obturación*, *higroscópico*, *micra*; `dle.rae.es` no responde en este entorno.
- **V3 · «Hidrólisis inversa» (S58).** Término de la fuente (células de combustible): comprobar si es el que usa la literatura o un error por «electrólisis inversa».
- **V4 · «Pasividad / pasivación».** La guía de Cruz escribe «pasivación» en el texto y «pasividad» en el pie de la figura 132 («regiones… corrosión, pasividad e inmunidad»); el cuerpo usa «pasividad» (S61) y C53 «pasivación». Igualar con el DLE.
- **V5 · Definiciones propias de C61 y C62.** «Plioceno: hace entre 5,3 y 2,6 millones de años» es dato de memoria; «tepuyes: relieves de meseta en cuarcitas del Grupo Roraima, en la Guayana venezolana» compone datos de Galán. Verificar en una referencia geológica y en el DLE.
- **V6 · «La luz desaparece a partir de los cien metros» (S106, Chicote y Castellote).** Simplificación de la fuente; la literatura de oceanografía da la zona fótica hasta unos 200 m y luz residual a mucha más profundidad (dato de memoria, sin cotejar). Verificar antes de dar la frase por buena; C37 solo la atribuye.
- **V7 · «Plan Provincial de Arqueología de Málaga, 1983» (entrada (22)).** No relocalicé la frase en las páginas del PDF escaneado que vi (281, 282, 288-292); la entrada la da como procedencia de los yacimientos.
- **V8 · «Tres nombres griegos» (S18).** *Gas* (de *cháos*: Menéndez Viso, p. 27) y *flogisto* (de *phlogistós*: p. 28) son griegos en las entradas; *hidrógeno* («generador de agua») lo da el capítulo (p. 33) y Moratal («hidro-gen»), pero ninguna entrada dice que sea griego. Es la frase de UR y no se toca; basta una nota de fuente en la entrada (4) cuando se localice.
- **V9 · Pourbaix.** El cuerpo no lo nombra como persona y la guía de Cruz no dice quién fue; si se identifica (F3), verificar en una fuente.
- **V10 · Ortografía de Liñán y Urrutia.** El PDF tiene OCR ruidoso: las citas se localizaron, no se compararon letra por letra.
- **V11 · Foley, Amor y Arcos y Arias.** Las páginas que abrí no dicen qué cargo o disciplina tienen.
- **V12 · ICCROM.** La entrada (19) lo da como «ICCROM, Roma»; el nombre desarrollado no está en las páginas que abrí.
- **V13 · SUBMON y NOAA.** Las siglas figuran como «SUBMON® y National Marine Mammal Laboratory AFSC/NOAA» en la portada del manual; el cuerpo no las desarrolla.
- **V14 · Datos del Hindenburg (S31-S33).** Solo de la presentación de Moratal, que «no da referencias»: 97 personas, 36 pasajeros y 61 tripulantes, 35 muertos, el helio, la válvula, la electricidad estática y los depósitos de agua. Contrastar con otra fuente antes de dar los pormenores por buenos; la fecha (6 de mayo de 1937), la estación de Lakehurst y la cifra de 97 y 35 son las de la presentación.

### 6.5 · Categoría «sin incumplimientos sustanciales»

No aplica: hay incumplimientos que requieren decisión (6.1) y 70 correcciones propuestas (apartado 9). Las filas C de la matriz son las que cumplen.

### 6.6 · Tabla Margarita

Sin críticas externas pendientes. La pieza no ha pasado por la lectura de ocho lectores ni por Perplexity. El ledger de `analisis-editorial.md` no recibe fila nueva.


## 7 · Cotejo cuerpo-glosa (tarea propia de esta pieza)

### 7.1 · Método y resultado

Para cada afirmación factual y cada cita del cuerpo se buscó su respaldo en la entrada de su llamada {n} y, si no está, en las demás y en la fuente. El cuerpo no puede afirmar más que la entrada o la fuente, y toda cita entrecomillada del cuerpo ha de figurar en alguna entrada. **Todos los fragmentos entrecomillados de las entradas (171), las cifras y las páginas citadas se comprobaron además contra el texto de la fuente** (el capítulo I de *La gran historia del agua* en el PDF de Internet Archive, y los PDF de `pdf_respaldo`; el programa de comprobación y su salida están en `/tmp/ur-trabajo/ultra21/CIENCIA_II/work/verify_quotes.py`: normaliza comillas, guiones de fin de línea, mayúsculas y signos y busca cada fragmento en el texto extraído, con y sin `-layout`; los que no halló por interpolación de columnas se localizaron a mano con contexto, y las páginas escaneadas —Amor y Arcos, la figura 132— se miraron como imagen).

**Resultado:** 85 filas: **59 «sí», 19 parciales, 4 «no» y 3 lecturas de la pieza**. De los **24 pasajes entrecomillados** del cuerpo, los 24 figuran en alguna entrada (los números de página del volumen de Stanley Price son los impresos). **Lo más grave:** «lo impidieron» (S32) frente a la fuente (K en S32: C10), «el primero que midió» (S4: C1), «menos de dos onzas» (S5: C2), «el periodo de ignición» como factor externo (S54: C17), y la entrada (13), que lee mal a Moratal y discute una cifra que el cuerpo no usa (C50).

### 7.2 · Tabla de cotejo

| K | Frase | Afirmación o cita del cuerpo | Entrada | Resultado | Comprobación y cierre |
|---|---|---|---|---|---|
| K01 | S2 | los latinos tradujeron *substantia* del griego *hypokeímenon*, «lo que subyace» | (1) | SÍ | capítulo I, p. 22: «Los latinos usaron la palabra *substantia* para referirse a lo que los griegos llamaban ὑποκείμενον (*hypokeímenon*), es decir, lo que subyace» |
| K02 | S3 | que fuera un compuesto, «hace tan solo tres siglos» no habría tenido «ningún sentido» | (1) | PARCIAL | p. 25: «Hace tan solo tres siglos, semejante propuesta no habría tenido ningún sentido»; la «propuesta» es abordar la historia del agua porque ha dejado de ser elemento; el cuerpo la lee como «que fuera un compuesto» (lectura fiel, sin propuesta) |
| K03 | S4 | Van Helmont fue el primero que midió de dónde sale la materia de una planta | (2) | NO | p. 26: «Van Helmont quería conocer de dónde procede la materia que conforma los vegetales… llevó a cabo una sencilla, aunque paciente, experiencia»; no dice «el primero»: C1 |
| K04 | S4 | concluyó que sale del agua | (2) | SÍ | p. 26: «Van Helmont dedujo que esta masa solo podía provenir del agua» |
| K05 | S5 | doscientas libras de tierra seca, cinco años, agua destilada o de lluvia, el árbol ganó 164 libras | (2) | SÍ | p. 26: «doscientas libras de tierra (algo más de 67 kg), pesadas tras haberlas secado en un horno»; «Durante un lustro»; «agua destilada o de lluvia»; «164 libras (unos 55 kg)» |
| K06 | S5 | la tierra perdió menos de dos onzas | (2) | NO | p. 26: «solo había menguado en dos onzas (menos de 60 gramos)»: C2 |
| K07 | S6 | arena con álcali → silicato de sodio, vidrio soluble o «cristal de agua», se licúa con la humedad; recuperó la sílice con ácido | (2) | SÍ | p. 26, literal («mezcló arena (mayormente sílice) con álcali para obtener silicato de sodio… y después recuperó la misma cantidad de sílice simplemente añadiendo ácido») |
| K08 | S7 | de los vapores de las reacciones sacó la palabra gas, del griego *cháos*, término que Paracelso usó antes | (2) | SÍ | p. 27: «Van Helmont bautizó estas sustancias con el nombre genérico de gas, derivado del griego χάος, que ya había usado Paracelso» |
| K09 | S8 | es la química del sodio y la humedad que Vitro describe en el vidrio manchado | (27) | LECTURA | lectura de la pieza entre S6 y S94-S96; F2 |
| K10 | S9 | Boyle vio arder el hidrógeno que sale del hierro con ácido, el «aire impuro» | (3) | PARCIAL | p. 27: «se apercibió de la inflamabilidad del “aire impuro”… resultado de la reacción de limaduras de hierro con ácido»: C3 |
| K11 | S9 | llegó a sintetizar agua a partir de hidrógeno y oxígeno «sin darse cuenta de lo que estaba haciendo» | (3) | SÍ | p. 27: «Boyle trabajó, sin definirlos, con hidrógeno y oxígeno, e incluso llegó a sintetizar agua a partir de ellos, pero sin darse cuenta de lo que estaba haciendo»; la cita de la entrada no es literal: C45 |
| K12 | S10 | Stahl llamó flogisto, del griego *phlogistós*, «inflamable», lo que el metal pierde al quemarse | (3) | SÍ | p. 28: «Tomó el término del griego φλογιστός (*phlogistós*), que significa inflamable… El flogisto se definía como la materia que el metal pierde cuando se calcina en un medio aéreo» |
| K13 | S10 | «prácticamente el reverso perfecto del oxígeno» | (3) | SÍ | p. 29, literal; la atribución, en C4 |
| K14 | S11 | la prueba llegó en 167 AP, con vidrio y con hierro | (4) | SÍ | p. 33: junio y «unos meses más tarde» de 1783 (1950 − 1783 = 167) |
| K15 | S12 | junio, Lavoisier y Laplace, oxígeno e hidrógeno en una esfera de vidrio, electricidad, agua pura de peso casi igual | (4) | SÍ | p. 33, literal |
| K16 | S12 | como Cavendish había logrado en 169 AP en un recipiente de vidrio | (4) | SÍ | p. 33: «En 1781, Cavendish pudo sintetizar cantidades considerables de agua aplicando electricidad a una mezcla de aire común e hidrógeno… encerrada en un recipiente de vidrio» (1950 − 1781 = 169) |
| K17 | S13 | unos meses después la descompusieron oxidando limaduras de hierro; el hierro tomó el oxígeno y soltó el hidrógeno | (4) | PARCIAL | p. 33: «Lavoisier entendió… Unos meses más tarde, realizó esta descomposición»: el sujeto es Lavoisier (C6) |
| K18 | S14 | en noviembre Lavoisier afirmó ante la Academia de Ciencias de París que el agua no es una sustancia simple…; del aire inflamable, que daba agua y no ácido, hizo el hidrógeno, «generador de agua» | (4) | SÍ | pp. 33-34, literal («Academia de las Ciencias de París, en noviembre de 1783»; «daba lugar a agua pura y no a un ácido»; «generador de agua») |
| K19 | S16 | Stevenson, miembro de la Royal Society, llamaba farsante a Lavoisier, «mago supremo», en un escrito de 101 AP, casi setenta años después | (5) | SÍ | p. 34: «William Ford Stevenson (1811-1852), fellow de la Royal Society de Londres, que acusaba a Lavoisier de ser un farsante («mago supremo», lo llama)… un escrito que se publicó casi setenta años después» (Stevenson, 1849: 11; 1950 − 1849 = 101); tiempo: C7 |
| K20 | S16 | en 150 AP Nicholson y Carlisle ya habían descompuesto agua por electrólisis | (5) | SÍ | p. 34: «en 1800… Nicholson y Carlisle habían logrado descomponer agua… mediante el uso de electricidad (lo que conocemos como electrólisis)» |
| K21 | S17 | Menéndez Viso concluye que el agua, «el líquido más familiar y esencial, ¡es el producto de una mezcla de gases!» | (5) | SÍ | p. 34, literal («resulta que el agua, que es el líquido más familiar y esencial, ¡es el producto de una mezcla de gases!») |
| K22 | S17 | la historia del agua es también la de «nuestro lenguaje (si no de nuestras lenguas)» | (5) | SÍ | p. 42, literal |
| K23 | S18 | UR lee en tres nombres griegos lo que la ciencia supo del agua antes de dar la fórmula: gas = caos, flogisto = inflamable, hidrógeno = el que genera agua | (2), (3), (4), (6) | LECTURA | la frase de UR (tesis de Luis, nota 362); *cháos* y *phlogistós* están en (2) y (3); «generador de agua» en (4) y (6); el origen griego de «hidrógeno» no está en ninguna entrada (V8) |
| K24 | S20 | Paracelso, en el siglo XVI, vio que un ácido sobre hierro soltaba «un aire que se desprendía, y que era inflamable»; Cavendish lo identificó como elemento en 174 AP | (6) | PARCIAL | Moratal, diap. 3-4: «Paracelso (alquimista s. XVI)… “un aire que se desprendía, y que era inflamable”» y «identificado como elemento por Cavendish (1776)»; la entrada no trae «s. XVI» ni 1776 y Menéndez Viso (p. 32) da a Cavendish como quien lo tomó por «flogisto puro» antes de 1775: C8, C46, V1 |
| K25 | S21 | el hierro está en el origen del hidrógeno y el agua en su nombre | (6) | LECTURA | lectura de la pieza sobre dos datos de la entrada (ácido sobre hierro; «hidro-gen»); atribución corregida en C8 |
| K26 | S23 | combustión del hidrógeno 2H2 + O2 → 2H2O; cada mol, dos gramos, libera 283 kJ; calentarían un litro de agua de 15 a 83 grados | (7) | SÍ | Mendoza, p. 101: «2H2 + O2 → 2H2O + 283 kJ/mol» (figura 2); «se liberan 283 kJ… 1 litro de agua a 15° C, aumentaría su temperatura a 83° C» |
| K27 | S24 | la reacción inversa cuesta la misma energía | (7) | SÍ | «tiene un costo energético de igual magnitud» |
| K28 | S25 | el hidrógeno no existe libre en la Tierra; escapa al espacio; combinado con el oxígeno en el agua que cubre las tres cuartas partes | (7) | SÍ | «no existe en forma libre en la Tierra, porque cualquier cantidad que se llegue a producir y a liberar escapa inexorablemente hacia el espacio exterior»; «formando el agua (H2O) que cubre 3/4 de la superficie terrestre» |
| K29 | S26 | la electrólisis, que necesita corriente eléctrica, resulta todavía cara | (7) | PARCIAL | Mendoza (2006): «actualmente la electrólisis del agua es un proceso caro en grado tal que lo hace incosteable»; «todavía» (C9) y «hoy» de la entrada (C69) |
| K30 | S28 | formación de agua espontánea pero necesita una chispa; enlace H–H de 436, medio O=O de 496, dos O–H de 464, saldo de 244 kJ por mol de agua gaseosa | (8) | SÍ | Moratal, diap. 21-22: «ΔGº = −229 kJ… espontánea… si se produce una chispa la reacción es explosiva»; «436 + ½·496 − 2·464 = −244 kJ»; F6 |
| K31 | S29 | sopletes de oxígeno e hidrógeno a unos 3.000 grados; tres motores principales del transbordador | (8) | SÍ | «temperaturas ~3000 ºC»; «los 3 motores principales del transbordador espacial utilizan la formación de H2O(l)» |
| K32 | S31 | el Hindenburg ardió en Lakehurst el 6 de mayo de 1937 con 97 personas a bordo, y murieron 35 | (9) | SÍ | Moratal, diap. 22-23: «6 Mayo, 1937»; «Lakehurst»; «97 personas (36 pasajeros y 61 miembros de la tripulación)»; «falleciendo 35»; V14 (presentación sin referencias) |
| K33 | S32 | se llenó de hidrógeno porque las disputas con el gobierno de EE UU, que controlaba el helio, lo impidieron | (9) | NO | «debido a unas disputas con el gobierno estadounidense, que era el que controlaba las reservas de éste gas, los alemanes tuvieron que arriesgarse»: el cuerpo se lee como si las disputas hubieran impedido el hidrógeno (C10) |
| K34 | S33 | Stansfield descarta el sabotaje y apunta a una fuga por una válvula y la electricidad estática; el agua de los depósitos cayó sobre las personas, lo que explicaría que no murieran todos | (9) | PARCIAL | diap. 24, literal; «explicaría» es del cuerpo (la presentación lo da como hecho: C11) |
| K35 | S35 | sobre las superficies metálicas la molécula de hidrógeno se descompone en átomos que migran y abren fisuras que pueden hacer fallar tanques y tuberías | (10) | SÍ | PA_5: «se puede descomponer… pueden migrar… pueden provocar pequeñas fisuras que causarían fallos» |
| K36 | S36 | la fuente mayoritaria de hidrógeno es hoy tratar gas natural con vapor de agua | (10) | PARCIAL | PA_5: «Actualmente la fuente mayoritaria de H2 gas es por el tratamiento del gas natural con vapor de agua»; sin fecha (C12) |
| K37 | S38 | los balleneros vascos, cántabros y asturianos famosos en el Medievo; ballena franca de unos 15 m y 70 t; grasa → saín para lámparas y candiles, sin humo ni olor | (11) | SÍ | Arias, p. 248 (confirmada la página: PDF 249), literal |
| K38 | S39 | las barbas, de los pocos materiales flexibles de la época; la carne se salaba y se exportaba a Francia | (11) | SÍ | p. 248, literal; «las barbas» sin antecedente (C13) |
| K39 | S41 | combustión de un hidrocarburo: CnH2n+2 + (3n+1)/2 O2 → n CO2 + (n+1) H2O | (12) | SÍ | Ruiz Ojeda y Muñoz Leoz, tema 7 |
| K40 | S42 | poder calorífico superior con el agua líquida; inferior con el agua en vapor; «parte de la energía liberada en la combustión se utiliza en evaporar el agua» | (12) | SÍ | literal |
| K41 | S43 | procesos que ocurren solos: el agua fluye hacia abajo; el hierro en el agua se oxida | (12) | SÍ | «El agua fluye hacía abajo», «El hierro en el agua se oxida» |
| K42 | S45 | fotosíntesis separa el agua; los animales revierten con el metabolismo oxidativo; glucosa con seis oxígenos da seis dióxidos de carbono y seis aguas | (13) | PARCIAL | Mendoza: «C6H12O6 + 6 O2 → 6 CO2 + 6 H2O» (figura 6); «seis oxígenos» (C14) |
| K43 | S46 | la energía de los alimentos se libera quitándoles hidrógeno; «de manera fundamental en todas las etapas de la transducción de energía…» | (13) | SÍ | literal («El hidrógeno participa de manera fundamental en todas las etapas de la transducción de energía que hacen posible la vida sobre nuestro planeta») |
| K44 | S48 | en 1969 Liñán y Urrutia, del INTA, advertían de que 2H2 + O2 → 2H2O es «una descripción muy parcial»; las tres moléculas no chocan a la vez; cadena de reacciones elementales con H, OH y O | (14) | SÍ | introducción: «se está haciendo realmente una descripción muy parcial de la reacción química»; «no ocurre por colisión triple de dos moléculas de hidrógeno con una de oxígeno, sino… un conjunto de reacciones elementales en las que intervienen las especies intermedias H, OH, O, H2O»; «JULIO-AGOSTO 1969» |
| K45 | S49 | en la primera etapa la reacción es H2 + OH → H2O + H; las dos primeras forman el periodo de ignición | (14) | SÍ | «El esquema cinético apropiado para esta etapa resulta ser: H2 + OH → H2O + H»; «junto con la precedente constituye lo que se denomina periodo de ignición» |
| K46 | S51-S53 | Menor-Salván, de la RSEQ, define la vida con hidrógeno y oxígeno; la mezcla «es estable cinéticamente de modo estático…»; un sistema vivo «mantiene estabilidad cinética…» | (15) | SÍ | p. 122, literal; sección «Divulgación de la Química» |
| K47 | S54 | el factor externo es la chispa de Moratal y el periodo de ignición de Liñán y Urrutia | (15), (8), (14) | NO | la chispa sí (Moratal, diap. 21); el periodo de ignición es un tramo de la reacción, no un factor externo (C17) |
| K48 | S55 | la frase de Menor-Salván hace del agua el destino de la materia que no vive, y de la vida lo que se sostiene lejos de ese destino, y se sostiene con agua | (15) | PARCIAL | «sumidero termodinámico» y «formación de agua» sí; «la materia que no vive» y «se sostiene con agua», lectura de la pieza (frase de Luis; sin intervención) |
| K49 | S57 | inventada en 112 AP por el inglés William Grove, la célula de combustible combina hidrógeno y oxígeno del aire sin combustión y entrega electricidad, calor y agua | (16) | SÍ | «inventadas en el año 1838 por el científico ingles Sir Willian Grove»; «combinan las moléculas de un combustible y un oxidante sin el proceso de combustión»; «produciendo agua y calor como subproductos» (1950 − 1838 = 112) |
| K50 | S58 | «hidrólisis inversa»; las PEM se usaron en el programa Gemini de la NASA; el agua humidifica los gases y refrigera la célula | (16) | SÍ | literal; atribución y sintaxis: C18; término: V3 |
| K51 | S60-S62 | diagramas de Pourbaix; sistema Fe–H2O; pH y potencial en los ejes; líneas de estabilidad del agua; regiones de corrosión, pasividad e inmunidad; mismo mapa para Cu, Zn, Ni, Al y Sn; serie galvánica «en presencia de agua de mar» | (17) | PARCIAL | figuras 132 y 133 y tabla 27 de la guía (ejes y regiones vistos en la imagen); «llevan por nombre el medio» no está en la guía (C19) |
| K52 | S64 | tuberías de riego de los huertos urbanos y pozos de Hicacos con incrustaciones pardo-rojizas | (18) | SÍ | «incrustaciones de color pardo-rojizo en las tuberías de los sistemas de regadíos de jardinerías y hortalizas (organopónicos), así como en pozos» |
| K53 | S65 | estudio de 2023: tres muestras de pozo, bacilos de una micra que oxidan el hierro, con las dimensiones del género *Gallionella*, biopelículas de lodo pegajoso y rojizo | (18) | SÍ | «tres muestras de agua (500 mL) en dos pozos»; «0.5 a 1.07 µm»; «coinciden con el género Gallionella»; «lodo pegajoso que típicamente es de color rojizo» (la cita de la entrada: C56) |
| K54 | S66 | los llaman bacterias ferruginosas, agentes indirectos de corrosión y de obturación de los goteros, y piden esperar a la biología molecular para fijar el género | (18) | SÍ | «preferimos denominar como bacterias ferruginosas hasta análisis moleculares confirmatorios»; «agentes indirectos de corrosión e incrustación»; «obturaciones en los emisores de goteo» |
| K55 | S68-S69 | De Guichen: los metales (el oro aparte) son una forma inestable; los minerales, la estable; la corrosión «tiende a reformar nuevamente las sales y óxidos de los cuales se extrajo el metal» | (19) | SÍ | pp. 39-40, literal (figura 3); página impresa 39 y 40 confirmada |
| K56 | S70 | sin agua la corrosión se queda en la superficie; con una película de agua se vuelve electroquímica y puede transformar el objeto a fondo | (19) | SÍ | p. 39, literal (corrosión seca y húmeda) |
| K57 | S71 | con más de un 45 % de humedad relativa los cloruros del bronce desenterrado se reactivan en el lapso de una hora, con manchas verdes muy brillantes; salvaguarda: aire seco, hacia el 35 % | (19) | PARCIAL | p. 40: «Con una humedad relativa sobre el 45 % los cloruros… se reactivan. Esto puede producirse en el lapso de una hora y puede ser muy violento»; «manchas verdes muy brillantes»; «un 35 % de H.R.»; el cuerpo omite el «puede» (observación en 6.2) |
| K58 | S73 | Sease: no lavar con agua un bronce seco (puede desencadenar la corrosión, sobre todo donde el agua es naturalmente salada) ni el hierro (el agua y el oxígeno provocan corrosión) | (20) | SÍ | pp. 51-52 confirmadas, literal; el autor, anónimo en el cuerpo (C22) |
| K59 | S74 | se sellan con gel de sílice y se llevan al restaurador los bronces con manchas verdes brillantes, que son la enfermedad del bronce | (20) | PARCIAL | p. 52: «Embale las piezas que presentan enfermedad del bronce en cajas selladas con gel de sílice y asegúrese de que sean llevadas a un restaurador lo antes posible»; la entrada no lo trae (C59) |
| K60 | S75 | Foley recoge un trabajo de 1982 según el cual el único método fiable de almacenar el hierro sin corrosión, aparte de quitar el oxígeno, es bajar la humedad relativa al 15 % | (21) | SÍ | p. 28 confirmada: «Turgoose, 1982, 97 indica que el único método fiable…» |
| K61 | S76 | Amor y Arcos describieron lo mismo en las piezas de sus yacimientos | (22) | PARCIAL | la enfermedad del bronce sí («manchas… verde pálido… “enfermedad del bronce”», p. 289); «lo mismo» no, por la humedad (C24; F8) |
| K62 | S77 | el cloruro cuproso sigue reaccionando, la superficie se vuelve polvorienta y se mancha, y no sale con un simple lavado, porque es insoluble y está en las capas profundas | (22) | SÍ | p. 289, vista como imagen |
| K63 | S78 | monedas de bronce: reducción electroquímica con zinc y sosa cáustica y baños de agua destilada | (22) | SÍ | p. 290: «reducción electroquímica con zinc y sosa cáustica… calentamiento y enfriamiento en agua destilada» |
| K64 | S79 | los bronces han sobrevivido miles de años por el equilibrio entre la pieza y el suelo; la excavación lo rompe | (22) | SÍ | p. 289: «los bronces han sobrevivido durante miles de años… la explicación debe buscarse en el equilibrio… Pero la excavación y exposición a nuevas condiciones provocan cambios» |
| K65 | S81 | sierras Blanca y Mijas a menos de diez kilómetros del mar; un grupo de la Universidad de Málaga calculó 26 m³/km²·año = 0,026 mm; mármoles triásicos | (23) | SÍ | «en apenas 5-10 km de distancia al mar»; «media de 26,4 m3/km2/año (0,026 mm/año)»; «edad triásica»; la universidad no está en la entrada (C70) |
| K66 | S82 | tasa baja, explicada por la cristalinidad y la menor cobertera vegetal | (23) | SÍ | «el elevado grado de cristalinidad de los mármoles y… la ausencia cada vez mayor de cobertera vegetal» |
| K67 | S83 | solo hay karst desarrollado donde el mármol es calizo (oeste de Sierra Blanca); la disolución fue eficaz desde el Plioceno | (23) | PARCIAL | resumen: «en general, no existe una gran karstificación… un sector… donde se constata un mayor desarrollo»; «debió ser eficaz a partir del Plioceno»: «Solo» (C26) |
| K68 | S84 | los travertinos de Mijas se relacionan con manantiales de épocas cálidas; en Sierra Mijas el bombeo ha agotado los manantiales | (23) | SÍ | «épocas de clima cálido»; «han motivado el agotamiento de los manantiales» (1998; C27) |
| K69 | S85-S86 | Galán, de Aranzadi, en *Munibe*: karst de calizas y de cuarcitas; escala de solubilidad: sal 350 g/l, yeso 2, caliza unos 200 mg, cuarcita 1-6 | (24) | SÍ | «sal: 350 g/lt; yeso: 2 g/lt; caliza: 200 mg/lt; cuarcita: 1-6 mg/lt»; unidades en el cuerpo (C28) |
| K70 | S87 | karsts de sal y yeso en zonas áridas y de cuarcita en los tepuyes de Guayana con 3.000 a 4.000 mm de lluvia | (24) | SÍ | «la karstificación requiere (en el mismo orden) cantidades de agua mayores»; «precipitaciones normalmente alcanzan valores de 3.000-4.000 mm/a o incluso más» |
| K71 | S88 | «la baja solubilidad de la sílice no es un impedimento…» | (24) | SÍ | literal |
| K72 | S90 | De Guichen: piedra y cerámica porosas; capilaridad; «piedras con sales, cerámicas con sales o mosaicos con sales»; al secarse cristalizan y pueden fracturarlas | (25) | SÍ | pp. 36-37 confirmadas, literal (la fuente trae «por lo general no se descubren ni piedras… sino…»; el cuerpo la da en afirmativo) |
| K73 | S91 | Sease: el mármol suele traer sales insolubles que el agua no quita; el ácido las quita pero ataca la piedra; el alabastro es soluble y se limpia en seco | (26) | PARCIAL | p. 49 confirmada: «No use ácido, ya que así como ataca a las incrustaciones también ataca la piedra» (C29) |
| K74 | S93-S96 | Vitro reproduce a Duffer (1986): «Vidrio + Humedad = Mancha»; el agua saca iones de sodio a temperatura ambiente; a pH 9 el hidróxido rompe los enlaces Si–O; picaduras, iridiscencia o neblina; pH de 9,9 en vidrio flotado; láminas apiladas, botellas, dobles acristalamientos; se suprime si se limpia y se seca | (27) | SÍ | texto de Duffer en el documento TD-105; el alcance del «9,9» (C30) y «no ocurre» (C31) |
| K75 | S98 | 70 % de sílice; el resto óxidos de sodio y de calcio; el sodio rompe la red, baja la viscosidad y facilita moldearlo | (28) | SÍ | diap. 5-6: «vidrio típico: 70 % SiO2, resto: Na2O y CaO»; «bajan la viscosidad: facilitan en moldeo»; «interrumpe la red vítrea»; «disminuyen el punto de fusión» (las citas de la entrada: C63 y C64) |
| K76 | S101 | bajo tierra la cal y el óxido de sodio se transforman en carbonatos (iridiscencia); si el contenido alcalino es alto el material es higroscópico; el aire húmedo lo carga de agua y el seco cristaliza sus sales | (29) | SÍ | p. 40 confirmada, literal |
| K77 | S102 | Sease: el vidrio romano es generalmente muy estable y el europeo medieval bastante menos; no quitar la capa iridiscente | (30) | SÍ | p. 48 confirmada: «considerablemente menos»; «No remover o consolidar la fina capa iridiscente» |
| K78 | S103 | Amor y Arcos: el vidrio es un líquido sobreenfriado; las sales higroscópicas pueden destruirlo del todo con el tiempo | (31) | PARCIAL | pp. 291-292 (imagen): «Es un líquido sobreenfriado»; «con el tiempo destruyen totalmente el vidrio» (C35) |
| K79 | S105 | Chicote y Castellote (SUBMON y NOAA): el sonido viaja bajo el agua a unos 1.500 m/s, cinco veces más rápido que en el aire, y llega más lejos | (32) | SÍ | literal (cap. 2) |
| K80 | S106 | la luz desaparece a partir de los cien metros de profundidad | (32) | SÍ | literal; simplificación de la fuente (V6); sin atribución en el cuerpo (C37) |
| K81 | S107 | algunos cetáceos bajan hasta los tres mil, y han construido con el sonido su orientación, su comunicación y su caza, con los clicks de la ecolocalización | (32) | PARCIAL | «algunos de estos animales alcanzan profundidades de hasta 3000 metros» (mamíferos marinos); la ecolocalización es de «algunos cetáceos (odontocetos)» (C37) |
| K82 | S108 | el océano suena con olas, viento, movimientos sísmicos, tsunamis, volcanes, crustáceos, mamíferos marinos, tráfico marítimo, explosiones, sónares y prospecciones | (32) | PARCIAL | cap. 3: «movimientos sísmicos naturales (tsunamis, volcanes, etc)» (C38) |
| K83 | S110 | 124 AP, Colladon y Sturm, lago Lemán, campana y pólvora a diez millas, 1.435 m/s, muy cerca de los 1.500 actuales | (33) | SÍ | «en 1826… lago Geneva… una campana… un explosivo con pólvora, y un receptor situado a 10 millas… 1435 m/s (muy próximo a los resultados actuales, 1500 m/s)» (1950 − 1826 = 124) |
| K84 | S111 | en la Segunda Guerra Mundial se acuñó el término sonar; en la Guerra Fría el canal SOFAR detectaba submarinos a cientos de kilómetros | (33) | PARCIAL | «se comenzó a emplear el término de SONAR»; «Frederick Hunt propuso el canal SOFAR… a cientos de kilómetros» (C39; llamada: C40) |
| K85 | S112 | en la frontera agua-aire el cambio de impedancia es tan grande que el coeficiente de reflexión se acerca a la unidad; la onda se refleja casi entera y sigue en el agua | (33) | SÍ | cap. 5: «el coeficiente de reflexión se aproximará a la unidad… gran parte de la energía se reflectará y continuará su propagación en el agua»; «Ese mismo trabajo» (C41; F10) |

### 7.3 · Fragmentos entrecomillados que no son literales, aritmética interna y numeración

- **Cinco fragmentos de cuatro entradas no son literales de su fuente** (comprobado contra el texto): (3) «llegó incluso a sintetizar agua…» (la fuente: «incluso llegó a sintetizar agua…»): C45; (14) «cuando se da simplemente la reacción global…» sin la elisión «[…]» (la fuente: «Cuando en el estudio de las reacciones químicas se da simplemente…»): C51; (18) «típicamente de color rojizo» (la fuente: «típicamente es de color rojizo»): C56; (28) «facilitan el moldeo» (la fuente: «facilitan en moldeo», errata de la diapositiva): C64; y «disminuye el punto de fusión» (la fuente: «disminuyen»): C63. Los otros 166 fragmentos coinciden, salvo diferencias de espacios, guiones o mayúsculas.
- **Numeración:** 33 llamadas y 33 entradas, en orden y sin huérfanas; las 33 antes del signo ({1} en S3 tras la comilla, {2} en S7, {3} en S10, {4} en S14, {5} en S17, {6} en S21, {7} en S26, {8} en S29, {9} en S33, {10} en S36, {11} en S39, {12} en S43, {13} en S46, {14} en S49, {15} en S53, {16} en S58, {17} en S62, {18} en S66, {19} en S71, {20} en S74, {21} en S75, {22} en S79, {23} en S84, {24} en S88, {25} en S90, {26} en S91, {27} en S96, {28} en S98, {29} en S101, {30} en S102, {31} en S103, {32} en S108, {33} en S112). Los párrafos P30 (Colladon y Sturm, SONAR, SOFAR) y P16 (la frase de Menor-Salván, S54-S55) no llevan llamada propia; el de P30 trae datos de la entrada (33) (C40).
- **Fechas y cifras:** 167, 169, 150, 101, 174, 112 y 124 AP = 1783, 1781, 1800, 1849, 1776, 1838 y 1826 (1950 − año) ✓; 1.435 m/s ≈ 1.500 m/s ✓; 436 + ½·496 − 2·464 = −244 ✓; 283 kJ por mol de hidrógeno frente a 244 kJ por mol de agua gaseosa y 286 kJ por mol de agua líquida (PA_5): la diferencia es el estado del agua y el redondeo (entrada (7); F6); 26,4 m³/km²·año = 0,0264 mm/año ✓ (0,026 en la fuente); 200 libras ≈ 67 kg y 164 libras ≈ 55 kg ✓.
- **Contradicción interna (la única):** S71 (la humedad lleva a la enfermedad del bronce) frente a la entrada (22) (la humedad es «un factor accesorio»): F8. No hay otra: «agua líquida» y «agua en vapor» (S42) con el 283 y el 244 de S23 y S28 concuerdan.


## 8 · Fechas en el cuerpo (a. C., d. C., BP, «siglo» y fechas sin AP)

Regla de Luis (notas 300-301 y 338): fechas históricas en AP hasta 1849; de 1850 en adelante, calendario; no dentro de citas, vidas de autores ni títulos.

| Dónde | Fecha | Estado |
|---|---|---|
| Cuerpo (S11, S12) | «167 AP» (1783) y «169 AP» (1781) | cumple |
| Cuerpo (S16) | «101 AP» (1849) y «150 AP» (1800) | cumple: 1849 es el último año en AP |
| Cuerpo (S20) | «174 AP» (1776) y «siglo XVI» | cumple (los dos son de la presentación: C8, C46) |
| Cuerpo (S57) | «112 AP» (1838) | cumple |
| Cuerpo (S110) | «124 AP» (1826) | cumple |
| Cuerpo (S31) | «6 de mayo de 1937» | cumple: calendario desde 1850; día y mes (F5) |
| Cuerpo (S48, S65, S75, S93) | 1969, 2023, 1982 y 1986 | cumple: calendario; años de edición de un informe (F7) |
| Cuerpo (S3, S38) | «tres siglos», «Medievo» | cumple: escala de siglos, genérico (50.8) |
| Glosa (2) | «(1580-1644)» | vida de autor: se respeta |
| Glosa (4) | «169 AP», «167 AP», «173 AP» (1777) | cumple; las fechas dentro de las citas (1783) no se tocan |
| Glosa (5) | «(1811-1852)», «101 AP», «150 AP» | cumple |
| Glosa (6) | «(1776)» y «2019» | dentro de una cita y año de curso de la presentación: se respeta (C46 añade «1493-1541», la vida de Paracelso) |
| Glosa (14) | «julio-agosto de 1969» | edición de una revista |
| Glosa (16) | «1838» y «Gemini» | dentro de una cita |
| Glosa (27) | «15 de noviembre de 1986» | edición de una revista |
| Glosa (33) | «124 AP» y «julio de 2017» | cumple |

Recuento: **0 «a. C.», 0 «d. C.», 0 «BP», 7 «AP» en el cuerpo (167, 169, 101, 150, 174, 112 y 124), 5 años de calendario (1937, 1969, 2023, 1982 y 1986), 1 siglo («XVI»), 0 «hace unos… años»; 0 fechas históricas anteriores a 1850 sin AP.** Las conversiones están comprobadas: 1950 − 1783 = 167, 1950 − 1781 = 169, 1950 − 1849 = 101, 1950 − 1800 = 150, 1950 − 1776 = 174, 1950 − 1838 = 112 y 1950 − 1826 = 124.


## 9 · Correcciones propuestas (antes/después)

Cada «antes» es un fragmento de `/tmp/ur-trabajo/ultra/pieza_CIENCIA_II_v21.txt` copiado literalmente y **único** en ese archivo (comprobado por programa: `/tmp/ur-trabajo/ultra21/CIENCIA_II/work/corr_data.py`; los 70 «antes» aparecen una sola vez y no se solapan), con las llamadas `{n}` donde las hay. Ninguna corrección cruza un salto de párrafo ni parte un párrafo, así que no se usa « ¶ » (C8 recompone los tres enunciados de P6, C16 funde dos frases de P14 y C40 y C41 van en párrafos distintos). Lo que cambia, en negrita; las cursivas se marcan aparte en 9.2 (M1-M6). **Todas las correcciones de GLOSA van sobre el texto gris de su entrada, nunca sobre «(n)» ni sobre la cabecera** (nota 334): C42-C70. Se redactan en afirmativo: ninguna sustituye una muletilla por otra negación. **Comprobado sobre una copia del archivo** (`/tmp/ur-trabajo/ultra21/CIENCIA_II/pieza_CIENCIA_II_corregida.txt`) con las 70 aplicadas en orden: 31 párrafos de 146 palabras como máximo y frases de 57 como máximo (el formato V se mantiene: 150 y 58); las 33 llamadas y las 33 entradas siguen en orden; 0 «no… sino»; los dos puntos del cuerpo pasan de 1 a 2 (0,7 por mil); el cuerpo pasa de 2.936 a 2.926 palabras y de 112 a 109 frases; la glosa pasa de 4.378 a 4.352 palabras; las aperturas por artículo pasan de 22 a 26 de 109 (23,9 %) y las de preposición de 38 a 36 (33,0 %: F4).

**Cambian cifras, citas o atribuciones solo donde la fuente dice otra cosa:** C1 (la primacía de Van Helmont), C2 (las dos onzas), C3 (lo que Boyle notó), C6 (quién descompuso el agua), C10 (lo que impidieron las disputas), C11 (el condicional), C17 (el factor externo), C24 (lo que describieron Amor y Arcos), C26 (el «mayor desarrollo»), C29 (el ácido), C35 (el modal), C37 (los mamíferos marinos), C38 (los sísmicos naturales) y C39 (el término sonar). En la glosa, C45, C51, C56, C63 y C64 igualan cinco citas a su fuente, C50 corrige la lectura de Moratal y C46 recoge el desacuerdo sobre Cavendish. Ninguna toca las cifras de la fuente (164, 283, 436, 496, 464, 244, 3.000, 97, 35, 26, 350, 45, 35, 15, 1.435 ni los años en AP), los nombres propios ni la frase de UR (S18) ni la de S55. C42-C44, C47-C50, C52, C55, C57, C58, C60-C63, C65 y C66 quitan notas de proceso; C43, C53, C61, C62, C67 y C70 añaden definiciones, equivalencias o identificación que el cuerpo da por sabidas (C61, C62, C67 y las del Plioceno y los tepuyes dependen del diccionario: V2, V5).

### 9.1 · Lote C: sustituciones exactas en texto plano

**C1 · TEXTO · 18.5 (el cuerpo no afirma más que la entrada o la fuente) · vía O**

- Texto exacto a buscar (único en el archivo): `Van Helmont fue el primero que midió de dónde sale la materia de una planta, y concluyó que sale del agua.`
- Antes: Van Helmont **fue el primero que** midió de dónde sale la materia de una **planta,** y concluyó que sale del agua.
- Después: Van Helmont midió de dónde sale la materia de una **planta** y concluyó que sale del agua.
- Motivo: S4: «el primero que midió» no está en la entrada (2) ni en el capítulo de Menéndez Viso (p. 26: «quería conocer de dónde procede la materia que conforma los vegetales… llevó a cabo una sencilla, aunque paciente, experiencia»). El cuerpo afirma una primacía que la fuente no da. Carga que conserva: el experimento y la conclusión.

**C2 · TEXTO · 18.5 y 50 (la cifra del cuerpo es la de la fuente) · vía O**

- Texto exacto a buscar (único en el archivo): `el árbol ganó 164 libras mientras la tierra perdió menos de dos onzas.`
- Antes: el árbol ganó 164 libras mientras la tierra perdió **menos de** dos onzas.
- Después: el árbol ganó 164 libras mientras la tierra perdió dos onzas.
- Motivo: S5: la fuente dice «solo había menguado en dos onzas (menos de 60 gramos)» (p. 26) y la entrada (2) «−2 onzas la tierra»; «menos de dos onzas» es otra cifra. No cambia ninguna otra cifra.

**C3 · TEXTO · 18.5 (la fuente dice «se apercibió de la inflamabilidad», no «vio arder») · vía O**

- Texto exacto a buscar (único en el archivo): `Boyle vio arder el hidrógeno que sale del hierro con ácido,`
- Antes: Boyle **vio arder el** hidrógeno que sale del hierro con ácido,
- Después: Boyle **notó la inflamabilidad del** hidrógeno que sale del hierro con ácido,
- Motivo: S9: Menéndez Viso (p. 27): «Boyle se apercibió de la inflamabilidad del “aire impuro”… resultado de la reacción de limaduras de hierro con ácido»; el texto no dice que lo viera arder. Una palabra más; conserva el «aire impuro» y la síntesis «sin darse cuenta».

**C4 · TEXTO · 47 (el actor es el sujeto), 18.5 y apositivo desajustado · vía O**

- Texto exacto a buscar (único en el archivo): `Stahl llamó flogisto, del griego phlogistós, «inflamable», lo que el metal pierde al quemarse, una teoría que el capítulo describe como «prácticamente el reverso perfecto del oxígeno»{3}.`
- Antes: Stahl llamó flogisto, del griego phlogistós, «inflamable», lo que el metal pierde al **quemarse, una teoría que el capítulo** describe como «prácticamente el reverso perfecto del oxígeno»{3}.
- Después: Stahl llamó flogisto, del griego phlogistós, «inflamable», lo que el metal pierde al **quemarse; Menéndez Viso lo** describe como «prácticamente el reverso perfecto del oxígeno»{3}.
- Motivo: S10: (a) «una teoría» no puede ser aposición de «lo que el metal pierde al quemarse» (el flogisto es la sustancia; la teoría es otra cosa); (b) «el capítulo» no tiene antecedente en la pieza (el autor es Menéndez Viso, nombrado en S2 y S17); (c) la fuente (p. 29) dice «el flogisto pervivió durante un tiempo por ser prácticamente el reverso perfecto del oxígeno». El «lo» recoge «flogisto». La cita queda igual.

**C5 · TEXTO · 47 (sujeto abstracto sin antecedente) y 18.5 · vía O**

- Texto exacto a buscar (único en el archivo): `La prueba llegó en 167 AP, con vidrio y con hierro.`
- Antes: La prueba llegó en 167 AP, con vidrio y con hierro.
- Después: La prueba **de que el agua es un compuesto** llegó en 167 AP, con vidrio y con hierro.
- Motivo: S11: «La prueba» no dice de qué (el párrafo anterior habla de Boyle y Stahl). El complemento recupera el objeto de la prueba con las palabras del título de la pieza. P4 pasa de 115 a 123 palabras con C6.

**C6 · TEXTO · 18.5 (la fuente atribuye la descomposición a Lavoisier) y 47 · vía O**

- Texto exacto a buscar (único en el archivo): `Unos meses después la descompusieron oxidando limaduras de hierro sumergidas en agua,`
- Antes: Unos meses después la **descompusieron** oxidando limaduras de hierro sumergidas en agua,
- Después: Unos meses después **Lavoisier** la **descompuso** oxidando limaduras de hierro sumergidas en agua,
- Motivo: S13: la fuente (p. 33) dice «Lavoisier entendió… Unos meses más tarde, realizó esta descomposición»; el plural «la descompusieron» la atribuye también a Laplace (sujeto de S12). La entrada (4) lleva la frase literal.

**C7 · TEXTO · 28 (hecho único con fecha: pasado simple) · vía A**

- Texto exacto a buscar (único en el archivo): `llamaba farsante a Lavoisier,`
- Antes: **llamaba** farsante a Lavoisier,
- Después: **llamó** farsante a Lavoisier,
- Motivo: S16: el escrito de 101 AP es un hecho único con fecha (norma 28, plano 2); el imperfecto lo vuelve costumbre. La fuente («acusaba… en un escrito que se publicó casi setenta años después») también va en imperfecto, pero la 28 manda el pasado simple.

**C8 · TEXTO · 25 y XXV (el texto no narra su recorrido), 18.5 (atribución) y 55.12 (nombre) · vía O**

- Texto exacto a buscar (único en el archivo): `El nombre del hidrógeno lo dice, como se acaba de ver. Antes, Paracelso había visto en el siglo XVI que un ácido sobre hierro soltaba «un aire que se desprendía, y que era inflamable», y Cavendish lo identificó como elemento en 174 AP. Según la presentación de química inorgánica que lo cuenta, el hierro está en el origen del hidrógeno y el agua en su nombre{6}.`
- Antes: El nombre del hidrógeno lo **dice, como se acaba** de **ver. Antes,** Paracelso había visto en el siglo XVI que un ácido sobre hierro soltaba «un aire que se desprendía, y que era inflamable», y Cavendish lo identificó como elemento en 174 AP. **Según la presentación de química inorgánica que lo cuenta, el** hierro está en el origen del hidrógeno y el agua en su nombre{6}.
- Después: El nombre del hidrógeno lo **dice. Según la presentación** de **química inorgánica de Moratal,** Paracelso había visto en el siglo XVI que un ácido sobre hierro soltaba «un aire que se desprendía, y que era inflamable», y Cavendish lo identificó como elemento en 174 AP. **El** hierro está en el origen del hidrógeno y el agua en su nombre{6}.
- Motivo: P6 (S19-S21): (a) «como se acaba de ver» narra el recorrido; (b) la atribución «Según la presentación…» cuelga de la frase que no la necesita (S21: «el hierro está en el origen del hidrógeno y el agua en su nombre» es de la pieza y se apoya en dos hechos de la entrada) y deja sin ella lo que sí es de la presentación (Paracelso, el siglo, Cavendish y 1776: la entrada (6) avisa de que la atribución a Paracelso es la de la presentación); (c) Moratal, que S28 nombra, se presenta aquí como autor de la presentación; «Antes,» pierde su referente al quitar la primera frase. Carga que conserva: la imagen del hierro y el agua en el nombre. Ver también F3 (identificación de Moratal) y V1.

**C9 · TEXTO · 50.8 (la expresión relativa de lo cercano envejece) y 18.5 · vía O**

- Texto exacto a buscar (único en el archivo): `resulta todavía cara{7}.`
- Antes: resulta **todavía** cara{7}.
- Después: resulta cara{7}.
- Motivo: S26: «todavía» da por vigente en 2026 el juicio de Mendoza de 2006 («incosteable para la producción masiva»); la entrada (7) fecha la fuente en 2006. Sin el adverbio la frase queda en presente de la fuente, sin hacer de testigo del día de hoy.

**C10 · TEXTO · S (pasada de sentido) y 18.5 · vía O**

- Texto exacto a buscar (único en el archivo): `que controlaba las reservas de helio, lo impidieron.`
- Antes: que controlaba las reservas de helio, **lo impidieron.**
- Después: que controlaba las reservas de helio, **impidieron conseguirlo.**
- Motivo: S32: «lo impidieron» deja leer que las disputas impidieron llenar el dirigible de hidrógeno, que es lo contrario de lo que dice la frase y la fuente (Moratal, diap. 23: «todos los expertos aconsejaban que se utilizase helio, pero debido a unas disputas con el gobierno estadounidense, que era el que controlaba las reservas de éste gas, los alemanes tuvieron que arriesgarse»). «Conseguirlo» recupera el helio.

**C11 · TEXTO · 32 (primero indicativo) y 18.5 · vía O**

- Texto exacto a buscar (único en el archivo): `lo que explicaría que no murieran todos{9}.`
- Antes: lo que **explicaría** que no murieran todos{9}.
- Después: lo que **explica** que no murieran todos{9}.
- Motivo: S33: la presentación lo da como hecho («Una de las incógnitas también resueltas es el porqué no murieron todos… es porque… se produjo la rotura de los depósitos de agua»); el condicional lo rebaja sin que la incertidumbre sea del contenido. La cautela sobre la fuente (presentación sin referencias) está en la entrada (9) y en el «la presentación añade» de la frase.

**C12 · TEXTO · 50.8 («hoy» envejece) y 18.5 · vía O**

- Texto exacto a buscar (único en el archivo): `la fuente mayoritaria de hidrógeno es hoy tratar gas natural con vapor de agua{10}.`
- Antes: la fuente mayoritaria de hidrógeno es **hoy** tratar gas natural con vapor de agua{10}.
- Después: la fuente mayoritaria de hidrógeno es tratar gas natural con vapor de agua{10}.
- Motivo: S36: el ejercicio (PA_5) escribe «Actualmente la fuente mayoritaria…» y el PDF no da fecha (entrada (10)); el «hoy» del cuerpo la afirma para el día de hoy. La frase sigue atribuida al ejercicio («Plantea también»).

**C13 · TEXTO · 55.12 y 29 (término identificado en la frase) · vía O**

- Texto exacto a buscar (único en el archivo): `Las barbas eran de los pocos materiales flexibles de la época,`
- Antes: Las **barbas** eran de los pocos materiales flexibles de la época,
- Después: Las **barbas, láminas elásticas de queratina,** eran de los pocos materiales flexibles de la época,
- Motivo: S39: «las barbas» no tiene antecedente en S38 (que habla del aceite) y el lector no sabe que son las de la ballena; la fuente (p. 248) lo define: «láminas elásticas de queratina que las ballenas poseen en el maxilar superior». Si Luis corta S39 (F9) esta corrección cae.

**C14 · TEXTO · 18.5 (precisión de la cifra y del término) · vía O**

- Texto exacto a buscar (único en el archivo): `de modo que la glucosa con seis oxígenos da seis dióxidos de carbono y seis aguas.`
- Antes: de modo que la glucosa con seis **oxígenos** da seis **dióxidos** de carbono y seis **aguas.**
- Después: de modo que la glucosa con seis **moléculas de oxígeno** da seis **de dióxido** de carbono y seis **de agua.**
- Motivo: S45: la entrada (13) trae C6H12O6 + 6 O2 → 6 CO2 + 6 H2O; «seis oxígenos» se lee como seis átomos (serían doce). Con «moléculas» el cuerpo dice lo que dice la ecuación. P13 pasa de 88 a 93 palabras con C15.

**C15 · TEXTO · gramática (sujeto de la coordinada) y 47 · vía A**

- Texto exacto a buscar (único en el archivo): `y resume que el hidrógeno participa «de manera fundamental`
- Antes: y resume que el hidrógeno participa «de manera fundamental
- Después: y **Mendoza** resume que el hidrógeno participa «de manera fundamental
- Motivo: S46: «La energía de los alimentos se libera quitándoles hidrógeno poco a poco, y resume que…» coordina dos verbos con sujetos distintos (la energía / Mendoza); el sujeto de «resume» solo está en S45.

**C16 · TEXTO · 1 y XXII (la afirmación sola basta), 28 (hecho único con fecha) y 38.1 bis · vía A**

- Texto exacto a buscar (único en el archivo): `De golpe no sale el agua. En 1969, Liñán y Urrutia, del Instituto Nacional de Técnica Aeroespacial, advertían de que`
- Antes: **De golpe no sale el agua.** En 1969, Liñán y Urrutia, del Instituto Nacional de Técnica Aeroespacial, **advertían** de que
- Después: En 1969, Liñán y Urrutia, del Instituto Nacional de Técnica Aeroespacial, **advirtieron** de que
- Motivo: S47-S48: (a) «De golpe no sale el agua» es la negación de lo que S48 afirma («el agua es el resultado de una cadena de reacciones elementales»); leída sola, S48 transmite todo (prueba de la XXII) y la negación se borra; (b) el artículo de 1969 es un hecho único con fecha: «advirtieron» en lugar del imperfecto (28). El párrafo abre por una fecha y un nombre propio (motivos 1 y 2 de la 38.1 bis). S48 queda en 56 palabras.

**C17 · TEXTO · S (pasada de sentido) y 18.5 · vía O**

- Texto exacto a buscar (único en el archivo): `El factor externo es la chispa de la presentación de Moratal y el periodo de ignición de Liñán y Urrutia.`
- Antes: El factor externo es la chispa de la presentación de **Moratal y el periodo de ignición de Liñán y Urrutia.**
- Después: El factor externo es la chispa de la presentación de **Moratal.**
- Motivo: S54: el «factor externo» de Menor-Salván es lo que activa la mezcla; el periodo de ignición de Liñán y Urrutia (las dos primeras etapas de la reacción, entrada (14)) es un tramo de la propia reacción y no un factor externo. La chispa de Moratal sí lo es (diap. 21: «si se produce una chispa la reacción es explosiva»). El periodo de ignición queda dicho en S49.

**C18 · TEXTO · 47 y gramática (tres cláusulas con sujetos mezclados) · vía O**

- Texto exacto a buscar (único en el archivo): `Según un documento sobre ellas, eso es «hidrólisis inversa», las de membrana de intercambio protónico se usaron en el programa Gemini de la NASA y el agua humidifica además los gases y refrigera la célula{16}.`
- Antes: **Según un** documento sobre **ellas,** eso **es** «hidrólisis inversa», las de membrana de intercambio protónico se usaron en el programa Gemini de la NASA y el agua humidifica además los gases y refrigera la célula{16}.
- Después: **Un** documento sobre **ellas llama a** eso «hidrólisis inversa», **recuerda que** las de membrana de intercambio protónico se usaron en el programa Gemini de la NASA y **explica que** el agua humidifica además los gases y refrigera la célula{16}.
- Motivo: S58: tras «Según un documento…» la frase encadena tres oraciones independientes con una coma (empalme) y solo la primera queda bajo la atribución. Con el documento de sujeto y tres verbos, las tres cosas siguen siendo suyas (entrada (16): «se produce hidrólisis inversa…», PEM «utilizadas en el programa Gemini», «El agua tiene un papel importante… humidificación… refrigeración»). El término entrecomillado es el de la fuente (V3).

**C19 · TEXTO · 18.5 (la fuente rotula el diagrama «Sistema Fe – H2O»; no dice que lleve el nombre del medio) · vía O**

- Texto exacto a buscar (único en el archivo): `que llevan por nombre el medio.`
- Antes: **que llevan por nombre** el medio.
- Después: **cuyo título nombra el metal y** el medio.
- Motivo: S60: los diagramas llevan el nombre de Pourbaix; lo que la guía de Cruz rotula es «Diagrama de Pourbaix del Sistema Fe – H2O» y «los sistemas Cu, Zn, Ni, Al y Sn – H2O» (figuras 132 y 133). «Por nombre el medio» da a entender otra cosa. S61 («El del hierro es el sistema Fe–H2O») sigue de forma natural.

**C20 · TEXTO · 47 (una figura no «dice») y 18.5 · vía O**

- Texto exacto a buscar (único en el archivo): `Su figura lo resume al decir que la corrosión «tiende a reformar`
- Antes: **Su** figura lo **resume al decir que** la corrosión «tiende a reformar
- Después: **El pie de su** figura lo **resume:** la corrosión «tiende a reformar
- Motivo: S69: la frase atribuye a una figura un decir; la cita es el pie de la figura 3 («La corrosión es un proceso destructivo natural que tiende a reformar nuevamente las sales y óxidos de los cuales se extrajo el metal»). Los dos puntos anuncian una cita (se quedan). Mismo número de palabras.

**C21 · TEXTO · gramática (sujeto elíptico sin antecedente) · vía A**

- Texto exacto a buscar (único en el archivo): `Sin agua se queda en la superficie, y con una película de agua`
- Antes: Sin agua se queda en la superficie, y con una película de agua
- Después: Sin agua **la corrosión** se queda en la superficie, y con una película de agua
- Motivo: S70: tras S69 el último sujeto es «Su figura» (y dentro de la cita, «la corrosión»): «se queda… se vuelve… puede transformar» no tiene sujeto claro. P20 llega a 146 palabras (máximo 150).

**C22 · TEXTO · 47 y 55.12 (autora nombrada; «el manual» es el capítulo de una obra colectiva) · vía O**

- Texto exacto a buscar (único en el archivo): `el manual de primeros auxilios pide no lavar con agua un bronce seco,`
- Antes: el **manual** de primeros auxilios pide no lavar con agua un bronce seco,
- Después: el **capítulo** de primeros auxilios **de Catherine Sease** pide no lavar con agua un bronce seco,
- Motivo: S73: «el manual de primeros auxilios» es el capítulo 4 de Stanley Price (ed.), escrito por Sease (entrada (20)); el cuerpo nombra al autor de todas las demás fuentes y a esta la deja anónima, y «manual» se repite en S91, S102 y S105 con tres referentes distintos. La entrada (20) ya trae el nombre (la 47, g, consulta cuando el nombre que entra en el cuerpo no figura en la glosa: aquí figura). P21 pasa de 108 a 111 palabras con C22 y a 105 con C23.

**C23 · TEXTO · 46 y 27 (repite S71) y 31 · vía A**

- Texto exacto a buscar (único en el archivo): `los bronces con manchas verdes brillantes, que son la enfermedad del bronce{20}.`
- Antes: los bronces con manchas verdes **brillantes, que son la enfermedad del bronce{20}.**
- Después: los bronces con manchas verdes **brillantes{20}.**
- Motivo: S74: S71 ya dijo «llega la enfermedad del bronce… con manchas verdes muy brillantes»; la apostilla repite el término y el signo en el párrafo siguiente. La acción (sellar y llevar al restaurador) es lo nuevo. La entrada (20) conserva la frase de Sease («Esta es la enfermedad del bronce»).

**C24 · TEXTO · 18.5 (la entrada (22) dice que la humedad es «un factor accesorio»; «lo mismo» lo borra) · vía O**

- Texto exacto a buscar (único en el archivo): `describieron lo mismo en las piezas de sus yacimientos.`
- Antes: describieron **lo mismo** en las piezas de sus yacimientos.
- Después: describieron **la enfermedad del bronce** en las piezas de sus yacimientos.
- Motivo: S76: «lo mismo» incluye el papel de la humedad de S71 (De Guichen: «con una humedad relativa sobre el 45 %»), y Amor y Arcos dicen lo contrario («la presencia de humedad, aunque, al contrario de lo que se piensa, no es más que un factor accesorio de la corrosión», entrada (22)). Lo que coincide es la enfermedad. La divergencia sobre la humedad es F8.

**C25 · TEXTO · 63 y 27 (grafía unificada en la pieza) · vía A**

- Texto exacto a buscar (único en el archivo): `con zinc y sosa cáustica y baños de agua destilada.`
- Antes: con **zinc** y sosa cáustica y baños de agua destilada.
- Después: con **cinc** y sosa cáustica y baños de agua destilada.
- Motivo: S78: S62 escribe «el cinc» y S78 «zinc». El DPD admite las dos formas y prefiere «cinc»; la entrada (22) conserva «zinc» porque es cita literal. V2: el DLE no se pudo consultar.

**C26 · TEXTO · 18.5 (la fuente dice «mayor desarrollo», no «solo») · vía O**

- Texto exacto a buscar (único en el archivo): `Solo encuentra karst desarrollado donde el mármol es calizo,`
- Antes: **Solo encuentra** karst **desarrollado** donde el mármol es calizo,
- Después: **Encuentra el mayor desarrollo del** karst donde el mármol es calizo,
- Motivo: S83: Andreo et al.: «en general, no existe una gran karstificación de los mármoles… hay un sector… donde se constata un mayor desarrollo de la karstificación debido, fundamentalmente, a la naturaleza caliza de los mármoles». «Solo… desarrollado» es una exclusividad que el artículo no afirma.

**C27 · TEXTO · 28 (c: estado de 1998 sin saber si sigue vigente) y 50.8 · vía A**

- Texto exacto a buscar (único en el archivo): `y que en Sierra Mijas el bombeo ha agotado los manantiales{23}.`
- Antes: y que en Sierra Mijas el bombeo **ha agotado** los manantiales{23}.
- Después: y que en Sierra Mijas el bombeo **agotó** los manantiales{23}.
- Motivo: S84: la fuente es de 1998 («Sierra Mijas está actualmente en régimen influenciado… han motivado el agotamiento de los manantiales»); el pretérito perfecto lo presenta vigente hoy. La 28 (c) manda fechar o pasar a pasado cuando no se sabe si el estado sigue.

**C28 · TEXTO · 18.5 y 55.12 (unidades de la escala) · vía O**

- Texto exacto a buscar (único en el archivo): `el yeso en 2, la caliza en unos 200 miligramos y la cuarcita entre 1 y 6.`
- Antes: el yeso en **2,** la caliza en unos 200 miligramos y la cuarcita entre 1 y **6.**
- Después: el yeso en **2 gramos,** la caliza en unos 200 miligramos y la cuarcita entre 1 y **6 miligramos.**
- Motivo: S86: la escala de Galán es «sal: 350 g/lt; yeso: 2 g/lt; caliza: 200 mg/lt; cuarcita: 1-6 mg/lt». El cuerpo da unidad a la sal, a la caliza y a nadie más; «2» y «entre 1 y 6» se leen sin magnitud. P24 pasa de 128 a 130 palabras.

**C29 · TEXTO · 47 y 41.1 (cadena de tres «que»), 18.5 («quita» frente a «ataca») · vía O**

- Texto exacto a buscar (único en el archivo): `Según el manual de primeros auxilios, el mármol suele traer incrustaciones de sales insolubles que el agua no quita, que el ácido las quita pero ataca también la piedra, y que el alabastro es soluble en agua y solo se limpia en seco{26}.`
- Antes: Según **el manual de primeros auxilios,** el mármol suele traer incrustaciones de sales insolubles que el agua no **quita, que** el ácido las **quita pero ataca** también la piedra, y **que** el alabastro es soluble en agua y solo se limpia en seco{26}.
- Después: Según **Sease,** el mármol suele traer incrustaciones de sales insolubles que el agua no **quita;** el ácido **ataca** las **incrustaciones y** también la piedra, y el alabastro es soluble en agua y solo se limpia en seco{26}.
- Motivo: S91: (a) la cadena «que… que el ácido las quita… y que…» mezcla relativa y completivas y repite el pronombre («que el ácido las quita»); (b) la fuente (p. 49) dice «No use ácido, ya que así como ataca a las incrustaciones también ataca la piedra»: el ácido «ataca» las incrustaciones, no consta que las «quite»; (c) el autor, como en C22. Pasa de 43 a 38 palabras.

**C30 · TEXTO · gramática (alcance de «hasta un pH de 9,9») · vía O**

- Texto exacto a buscar (único en el archivo): `Se vuelve alcalina la solución, y a partir de un pH de 9 el hidróxido rompe los enlaces de silicio y oxígeno, de modo que el vidrio se disuelve, con picaduras, iridiscencia o una neblina densa, hasta un pH de 9,9 medido en vidrio flotado.`
- Antes: Se vuelve alcalina la solución, y a partir de un pH de 9 el hidróxido rompe los enlaces de silicio y oxígeno, de modo que el vidrio se disuelve, con picaduras, iridiscencia o una neblina **densa, hasta un pH de 9,9 medido en vidrio flotado.**
- Después: Se vuelve alcalina la solución, **hasta un pH de 9,9 medido en vidrio flotado,** y a partir de un pH de 9 el hidróxido rompe los enlaces de silicio y oxígeno, de modo que el vidrio se disuelve, con picaduras, iridiscencia o una neblina **densa.**
- Motivo: S95: «el vidrio se disuelve… hasta un pH de 9,9» se lee como si el vidrio se disolviera hasta un pH; el 9,9 es el valor que alcanza la solución (Duffer: «puede producir valores de pH de la solución de contacto tan altos como 9,9»). Mismas palabras y mismo orden de ideas; el pH vuelve junto a la solución.

**C31 · TEXTO · 1 y XXII (afirmación en lugar de «no ocurre») · vía A**

- Texto exacto a buscar (único en el archivo): `y no ocurre si el vidrio se limpia y se seca bien{27}.`
- Antes: y **no ocurre** si el vidrio se limpia y se seca bien{27}.
- Después: y **cesa** si el vidrio se limpia y se seca bien{27}.
- Motivo: S96: la fuente dice «una vez que el vidrio se ha limpiado y secado adecuadamente, se suprime el proceso de corrosión»; la afirmación («cesa») transmite lo mismo sin la negación.

**C32 · TEXTO · 38.1 ter y 47 (el sujeto de «lleva» es el predicado de S97) · vía O**

- Texto exacto a buscar (único en el archivo): `Típicamente lleva un 70 % de sílice y el resto, sobre todo óxidos de sodio y de calcio,`
- Antes: **Típicamente** lleva un 70 % de sílice y el resto, sobre todo óxidos de sodio y de calcio,
- Después: **El vidrio corriente** lleva **típicamente** un 70 % de sílice y el resto, sobre todo óxidos de sodio y de calcio,
- Motivo: S98: S97 es «Sílice con sosa y cal es el vidrio corriente»; el sujeto de «lleva» sería «el vidrio corriente», que es el predicado. Se nombra. P27 pasa de 56 a 59 palabras.

**C33 · TEXTO · XXV y 46 (la frase habla del hilo de la pieza, no del vidrio) · vía A**

- Texto exacto a buscar (único en el archivo): `Enterrado, el vidrio confirma la lección. Según De Guichen, bajo tierra`
- Antes: **Enterrado, el vidrio confirma la lección.** Según De Guichen, bajo tierra
- Después: Según De Guichen, bajo tierra
- Motivo: S100: «confirma la lección» remite a la argumentación de la propia pieza («lo duro también se disuelve») y no dice nada del vidrio enterrado, que S101 cuenta con su dato. Se corta sin sustituir (46, extirpación inmediata).

**C34 · TEXTO · 47 y 55.12 (autora nombrada), 1 (afirmación en lugar de «no se debe quitar») · vía O**

- Texto exacto a buscar (único en el archivo): `Para el manual de primeros auxilios, el vidrio romano es generalmente muy estable y el europeo medieval bastante menos, y no se debe quitar la capa iridiscente, que es la superficie original{30}.`
- Antes: **Para el manual de primeros auxilios,** el vidrio romano es generalmente muy estable y el europeo medieval bastante menos, y **no** se debe **quitar** la capa iridiscente, que es la superficie original{30}.
- Después: **Según Sease,** el vidrio romano es generalmente muy estable y el europeo medieval bastante menos, y se debe **conservar** la capa iridiscente, que es la superficie original{30}.
- Motivo: S102: mismo nombre de la fuente que en C22 y C29; la instrucción de Sease («No remover o consolidar la fina capa iridiscente… ya que es la superficie original») se da en afirmativo («se debe conservar»).

**C35 · TEXTO · 32 (primero indicativo) y 18.5 · vía A**

- Texto exacto a buscar (único en el archivo): `avisan de que las sales higroscópicas pueden destruirlo del todo con el tiempo{31}.`
- Antes: avisan de que las sales higroscópicas **pueden destruirlo** del todo con el tiempo{31}.
- Después: avisan de que las sales higroscópicas **lo destruyen** del todo con el tiempo{31}.
- Motivo: S103: la fuente dice «las perniciosas sales higroscópicas deben ser eliminadas, porque con el tiempo destruyen totalmente el vidrio» (p. 292); el modal «pueden» no está en ella.

**C36 · TEXTO · 1 (negación previa a la afirmación que ya está en el subtítulo) y 25 · vía A**

- Texto exacto a buscar (único en el archivo): `El mar no está callado. Chicote y Castellote, de SUBMON`
- Antes: **El mar no está callado.** Chicote y Castellote, de SUBMON
- Después: Chicote y Castellote, de SUBMON
- Motivo: S104: el subtítulo («Silencio: el agua sí suena») ya afirma lo que S104 afirma negando («El mar no está callado»); leída sola, S105 transmite todo. Con la corte el párrafo abre por un nombre propio (38.1 bis, motivo 1).

**C37 · TEXTO · 18.5 (atribución a la fuente: «mamíferos marinos», no «cetáceos»; unidad) · vía O**

- Texto exacto a buscar (único en el archivo): `La luz desaparece a partir de los cien metros de profundidad. Algunos cetáceos bajan hasta los tres mil, y han construido con el sonido su orientación, su comunicación y su caza, con los clicks de la ecolocalización.`
- Antes: **La** luz desaparece a partir de los cien metros de profundidad. Algunos **cetáceos** bajan hasta los tres **mil,** y han construido con el sonido su orientación, su comunicación y su caza, con los clicks de la ecolocalización.
- Después: **El manual añade que la** luz desaparece a partir de los cien metros de profundidad. Algunos **mamíferos marinos** bajan hasta los tres **mil metros,** y **los cetáceos** han construido con el sonido su orientación, su comunicación y su caza, con los clicks de la ecolocalización.
- Motivo: S106-S107: (a) tras «recuerdan… que» de S105 las dos frases siguientes quedan sin atribución y son afirmaciones de la fuente (la luz «desaparece… a partir de los 100 metros» es una simplificación suya: V6); (b) la fuente dice que «algunos de estos animales» (los mamíferos marinos) «alcanzan profundidades de hasta 3000 metros»; la ecolocalización es de «algunos cetáceos (odontocetos)»; (c) «tres mil» sin unidad. P29 pasa de 124 a 130 palabras con C36 y C38.

**C38 · TEXTO · 18.5 (tsunamis y volcanes son ejemplos de «movimientos sísmicos naturales»), 36.7 y 63 · vía O**

- Texto exacto a buscar (único en el archivo): `los movimientos sísmicos, los tsunamis, los volcanes, los crustáceos y los mamíferos marinos, y también con el tráfico marítimo, las explosiones, los sónares militares y las prospecciones sísmicas{32}.`
- Antes: los movimientos **sísmicos,** los **tsunamis,** los volcanes, los crustáceos y los mamíferos marinos, y también con el tráfico marítimo, las explosiones, los **sónares** militares y las prospecciones sísmicas{32}.
- Después: los movimientos **sísmicos naturales, como** los **tsunamis y** los volcanes, los crustáceos y los mamíferos marinos, y también con el tráfico marítimo, las explosiones, los **sonares** militares y las prospecciones sísmicas{32}.
- Motivo: S108: la fuente escribe «movimientos sísmicos naturales (tsunamis, volcanes, etc)» y el cuerpo los cuenta como tres fuentes distintas (la lista pasa de 11 a 9 elementos, todos de la fuente); «sónares» pasa a «sonares» para igualar la grafía con «sonar» de S111 (V2: el DLE admite las dos).

**C39 · TEXTO · 18.5 (la fuente dice «se comenzó a emplear el término») · vía O**

- Texto exacto a buscar (único en el archivo): `se acuñó el término sonar,`
- Antes: se **acuñó** el término sonar,
- Después: se **empezó a usar** el término sonar,
- Motivo: S111: López Tacoronte: «Durante esta época se comenzó a emplear el término de SONAR (Sound Navigation And Ranging)»; el cuerpo afirma una acuñación que la fuente no atribuye a la época. Cursiva de *sonar* en M2.

**C40 · TEXTO · 18.7 (llamada y entrada, en orden) y 18.5 · vía O**

- Texto exacto a buscar (único en el archivo): `por el ruido de sus motores.`
- Antes: por el ruido de sus **motores.**
- Después: por el ruido de sus **motores{33}.**
- Motivo: S111: el párrafo P30 (Colladon y Sturm, 124 AP, 1.435 m/s, SONAR, SOFAR) no lleva llamada y la única {33} cierra P31; los datos de P30 son de la entrada (33). La llamada pasa al final de P30 (C41 la quita de P31). Orden de llamadas intacto: {32} antes, sin siguiente.

**C41 · TEXTO · S (antecedente de «Ese mismo trabajo») y 18.7 · vía O**

- Texto exacto a buscar (único en el archivo): `Ese mismo trabajo, un proyecto de fin de grado de ingeniería naval, recoge que en la frontera entre agua y aire el cambio de impedancia es tan grande que el coeficiente de reflexión se acerca a la unidad, y la onda que llega a la superficie se refleja casi entera y sigue en el agua{33}.`
- Antes: **Ese mismo trabajo, un** proyecto de fin de grado de ingeniería naval, recoge que en la frontera entre agua y aire el cambio de impedancia es tan grande que el coeficiente de reflexión se acerca a la unidad, y la onda que llega a la superficie se refleja casi entera y sigue en el **agua{33}.**
- Después: **Un** proyecto de fin de grado de ingeniería naval, **el que cuenta esa historia,** recoge que en la frontera entre agua y aire el cambio de impedancia es tan grande que el coeficiente de reflexión se acerca a la unidad, y la onda que llega a la superficie se refleja casi entera y sigue en el **agua.**
- Motivo: S112: «Ese mismo trabajo» no tiene antecedente (P30 no nombra ningún trabajo: Colladon y Sturm, el sonar y el SOFAR son de la entrada (33)); con C40 la llamada {33} está en P30 y aquí el trabajo se presenta con su naturaleza (proyecto de fin de grado) y por lo que cuenta. S112 pasa de 55 a 57 palabras (máximo 58). La simplificación de los términos opacos de esta frase es F10.

**C42 · GLOSA · IV.2.2 y regla de NAT (sin notas de proceso en la glosa) · vía A**

- Texto exacto a buscar (único en el archivo): `ningún sentido». Leído el capítulo I entero salvo las págs. 15-19.`
- Antes: ningún sentido». **Leído el capítulo I entero salvo las págs. 15-19.**
- Después: ningún sentido».
- Motivo: (1): «Leído el capítulo I entero salvo las págs. 15-19» es nota de proceso. Sobre el trozo gris, sin tocar «(1)» ni la cabecera.

**C43 · GLOSA · 55 (equivalencias de la unidad que el cuerpo usa) y 29 · vía O**

- Texto exacto a buscar (único en el archivo): `(200 libras de tierra seca, cinco años, +164 libras el árbol, −2 onzas la tierra)`
- Antes: (200 libras de tierra seca, cinco años, +164 libras el árbol, −2 onzas la **tierra)**
- Después: (200 libras de tierra seca, cinco años, +164 libras el árbol, −2 onzas la **tierra; 200 libras ≈ 67 kg, 164 libras ≈ 55 kg y 2 onzas < 60 g)**
- Motivo: (2): el cuerpo da «libras» y «onzas» sin equivalencia; el capítulo (p. 26) las da: «doscientas libras de tierra (algo más de 67 kg)», «dos onzas (menos de 60 gramos)», «164 libras (unos 55 kg)».

**C44 · GLOSA · 18.2 (la entrada no comenta el texto ni la estructura) y VIII bis · vía A**

- Texto exacto a buscar (único en el archivo): `que ya había usado Paracelso». El libro no hace la relación con el vidrio de Vitro (agua que extrae sodio).`
- Antes: que ya había usado Paracelso». **El libro no hace la relación con el vidrio de Vitro (agua que extrae sodio).**
- Después: que ya había usado Paracelso».
- Motivo: (2): la frase final comenta la relación entre el capítulo y el cuerpo («El libro no hace la relación…»): es una negación sobre la estructura de otra obra y «el libro» como sujeto. La relación con Vitro es del cuerpo (S8: F2) y la sostiene la entrada (27).

**C45 · GLOSA · 18.3 (la cita es literal) · vía A**

- Texto exacto a buscar (único en el archivo): `«llegó incluso a sintetizar agua`
- Antes: **«llegó incluso** a sintetizar agua
- Después: **«incluso llegó** a sintetizar agua
- Motivo: (3): Menéndez Viso (p. 27): «Boyle trabajó, sin definirlos, con hidrógeno y oxígeno, e incluso llegó a sintetizar agua a partir de ellos, pero sin darse cuenta de lo que estaba haciendo». El orden de «incluso llegó» está invertido en la entrada.

**C46 · GLOSA · 18.3 y 55.8 (cautela del dato: las dos fuentes sobre Cavendish) · vía O**

- Texto exacto a buscar (único en el archivo): `La atribución a Paracelso es la de la presentación.`
- Antes: La **atribución** a Paracelso **es** la de **la presentación.**
- Después: La **presentación da** a Paracelso **como «alquimista s. XVI» (1493-1541) y fecha en 1776** la **identificación** de **Cavendish; La gran historia del agua, p. 32, recoge que Cavendish tomó ese gas por «flogisto puro» unos años antes que Scheele.**
- Motivo: (6): el cuerpo (C8) atribuye a la presentación «siglo XVI» y «174 AP» y la entrada no trae el siglo ni la fecha de Paracelso; además el capítulo de Menéndez Viso, que el cuerpo usa en las cinco entradas anteriores, dice de Cavendish otra cosa que la presentación: «Scheele no lo identificó como hidrógeno, sino como “flogisto puro”. Lo mismo había hecho unos años antes Henry Cavendish» (p. 32). La entrada lo dice con las dos fuentes en afirmativo (V1: la fecha exacta del hallazgo). Cursiva de *La gran historia del agua* en M3.

**C47 · GLOSA · IV.2.2 (sin notas de proceso; 1.ª persona) · vía A**

- Texto exacto a buscar (único en el archivo): `Es una presentación sin referencias, y estos datos del episodio no los he contrastado con otra fuente.`
- Antes: **Es una presentación** sin **referencias, y estos** datos del episodio **no los he contrastado con otra fuente.**
- Después: **Presentación** sin **referencias: los** datos del episodio **proceden solo de ella.**
- Motivo: (9): «no los he contrastado» es nota de proceso en primera persona. La cautela que pertenece al dato (fuente única y sin referencias) se queda en afirmativo (55.5).

**C48 · GLOSA · IV.2.2 (sin notas de proceso) · vía A**

- Texto exacto a buscar (único en el archivo): `10413113; leído completo): «2H2`
- Antes: **10413113; leído completo):** «2H2
- Después: **10413113):** «2H2
- Motivo: (7): «leído completo» es nota de proceso.

**C49 · GLOSA · IV.2.2 (sin notas de proceso) · vía A**

- Texto exacto a buscar (único en el archivo): `como proceso exotérmico. Leídas la definición, las secciones 6 y 7 y la lista de procesos espontáneos; el resto, hojeado.`
- Antes: como proceso exotérmico. **Leídas la definición, las secciones 6 y 7 y la lista de procesos espontáneos; el resto, hojeado.**
- Después: como proceso exotérmico.
- Motivo: (12): «Leídas… el resto, hojeado» es nota de proceso.

**C50 · GLOSA · IV.2.2 y 18 (poda: el cuerpo no usa la abundancia del hidrógeno) y dato erróneo · vía A**

- Texto exacto a buscar (único en el archivo): `que hacen posible la vida sobre nuestro planeta». Su cifra de abundancia del hidrógeno en el universo, «más de 94 % de la masa», no concuerda con el 75 % en masa que dan González-Nuevo y Bonavera; el 92 % de Moratal coincide con el recuento por átomos (un 8 % de helio), y la de Mendoza no la recojo.`
- Antes: que hacen posible la vida sobre nuestro planeta». **Su cifra de abundancia del hidrógeno en el universo, «más de 94 % de la masa», no concuerda con el 75 % en masa que dan González-Nuevo y Bonavera; el 92 % de Moratal coincide con el recuento por átomos (un 8 % de helio), y la de Mendoza no la recojo.**
- Después: que hacen posible la vida sobre nuestro planeta».
- Motivo: (13): la frase final (a) discute una cifra que el cuerpo no usa (el cuerpo no dice nada de la abundancia del hidrógeno: 55.8 y 18, «detalle que el cuerpo no usa»); (b) contiene una nota de proceso («no la recojo»); (c) lee mal a Moratal: la diapositiva «Estado natural» dice «92 % de la materia conocida; 7 % corresponde a Helio y 1 % restante a los demás elementos», no «8 % de helio». Lo que sale va a GLOSAS EXTENDIDAS (55.4) si Luis lo quiere.

**C51 · GLOSA · 18.3 (la cita es literal; elisión entre corchetes) · vía A**

- Texto exacto a buscar (único en el archivo): `«cuando se da simplemente la reacción global,`
- Antes: «cuando se da simplemente la reacción global,
- Después: «cuando **[…]** se da simplemente la reacción global,
- Motivo: (14): la fuente (introducción): «Cuando en el estudio de las reacciones químicas se da simplemente la reacción global, se está haciendo realmente una descripción muy parcial de la reacción química». La elisión no estaba marcada.

**C52 · GLOSA · IV.2.2 (sin notas de proceso) · vía A**

- Texto exacto a buscar (único en el archivo): `refrigeración». Leídas las primeras páginas; el resto, hojeado.`
- Antes: refrigeración». **Leídas las primeras páginas; el resto, hojeado.**
- Después: refrigeración».
- Motivo: (16): «Leídas… hojeado» es nota de proceso.

**C53 · GLOSA · 55.5 y 55.12 (términos definidos en la primera entrada donde aparecen) y la fuente lo da · vía O**

- Texto exacto a buscar (único en el archivo): `los diagramas «permiten predecir las zonas de inmunidad, corrosión y pasivación de un metal en un medio agresivo determinado».`
- Antes: los diagramas «permiten predecir las zonas de inmunidad, corrosión y pasivación de un metal en un medio agresivo determinado».
- Después: los diagramas «permiten predecir las zonas de inmunidad, corrosión y pasivación de un metal en un medio agresivo determinado». **Inmunidad: el metal elemental es la fase estable; corrosión: lo es un catión soluble; pasivación: lo es un compuesto sólido del metal (óxido, hidróxido o hidruro).**
- Motivo: (17): el cuerpo (S61) nombra «la de corrosión, la de pasividad y la de inmunidad» sin decir qué son; la guía (p. 93) lo dice: «Si el metal en su forma elemental es la fase termodinámicamente estable, esto indicará condiciones de inmunidad. La corrosión ocurrirá si un catión soluble del metal es la fase termodinámicamente estable… La pasivación ocurrirá si un compuesto sólido del metal es la fase termodinámicamente estable, como por ejemplo, óxido, hidróxido o hidruros». La guía y el cuerpo escriben «pasivación» y «pasividad» según el pasaje (V4).

**C54 · GLOSA · 63 (errata de palabra) y IV.2.2 (sin notas de proceso) · vía A**

- Texto exacto a buscar (único en el archivo): `y construcción del del hierro (tabla 28)`
- Antes: y construcción del del hierro (tabla 28)
- Después: y construcción del **diagrama** del hierro (tabla 28)
- Motivo: (17): «del del» omite el sustantivo; el texto de la guía es «Construcción del diagrama de Pourbaix del hierro».

**C55 · GLOSA · IV.2.2 (nota de proceso; negación sobre el hierro) · vía A**

- Texto exacto a buscar (único en el archivo): `La interpretación escrita se hace sobre el níquel y el níquel con bromuro, no sobre el hierro. La figura 132 es imagen; del resto se cita el texto.`
- Antes: La **interpretación escrita se hace sobre el** níquel y **el** níquel con **bromuro, no sobre** el **hierro. La** figura **132 es imagen; del resto se cita el texto.**
- Después: La **guía interpreta por escrito los diagramas del** níquel y **del** níquel con **bromuro;** el **del hierro es la** figura **132.**
- Motivo: (17): «La figura 132 es imagen; del resto se cita el texto» es nota de proceso, y «no sobre el hierro» niega por rodeo lo que se dice en afirmativo en la versión nueva. Comprobado: la figura 132 (imagen) trae el pH en el eje horizontal, el potencial E en el vertical y las tres regiones; la guía lo dice solo en el pie.

**C56 · GLOSA · 18.3 (la cita es literal) · vía A**

- Texto exacto a buscar (único en el archivo): `«típicamente de color rojizo»`
- Antes: «típicamente de color rojizo»
- Después: «típicamente **es** de color rojizo»
- Motivo: (18): la fuente: «Las bacterias del hierro producen un lodo pegajoso que típicamente es de color rojizo».

**C57 · GLOSA · IV.2.2 (sin notas de proceso) · vía A**

- Texto exacto a buscar (único en el archivo): `(4 págs., leído completo; https://aes.ucf.edu.cu/index.php/aes)`
- Antes: (4 **págs., leído completo;** https://aes.ucf.edu.cu/index.php/aes)
- Después: (4 **págs.;** https://aes.ucf.edu.cu/index.php/aes)
- Motivo: (18): «leído completo» es nota de proceso. Cursiva del nombre científico en la cita de la entrada: M4.

**C58 · GLOSA · IV.2.2 (sin notas de proceso) · vía A**

- Texto exacto a buscar (único en el archivo): `35 % de H.R.». Leído el capítulo 3 entero; del resto del volumen, los capítulos 2 y 4 en las partes citadas.`
- Antes: 35 % de H.R.». **Leído el capítulo 3 entero; del resto del volumen, los capítulos 2 y 4 en las partes citadas.**
- Después: 35 % de H.R.».
- Motivo: (19): «Leído… los capítulos 2 y 4 en las partes citadas» es nota de proceso.

**C59 · GLOSA · 18.5 (el cuerpo no afirma más que la entrada) y 18.3 · vía O**

- Texto exacto a buscar (único en el archivo): `e indica una corrosión activa»;`
- Antes: e indica una corrosión activa»;
- Después: e indica una corrosión activa»; **las piezas con enfermedad del bronce se embalan «en cajas selladas con gel de sílice» y se llevan «a un restaurador lo antes posible»;**
- Motivo: (20): S74 afirma que los bronces con manchas verdes se sellan con gel de sílice y se llevan al restaurador; la entrada no trae el pasaje. Sease (p. 52): «Embale las piezas que presentan enfermedad del bronce en cajas selladas con gel de sílice y asegúrese de que sean llevadas a un restaurador lo antes posible».

**C60 · GLOSA · IV.2.2 (sin notas de proceso) · vía A**

- Texto exacto a buscar (único en el archivo): `copia escaneada de 14 págs., paginada 282-292 en las leídas; el PDF no identifica la publicación; leídas como imagen las págs. 1-4 y 8-12):`
- Antes: copia escaneada de 14 **págs., paginada 282-292 en** las **leídas;** el PDF no identifica la **publicación; leídas como imagen las págs. 1-4 y 8-12):**
- Después: copia escaneada de 14 **págs.;** las **citadas son las 282-292;** el PDF no identifica la **publicación):**
- Motivo: (22): «leídas como imagen las págs. 1-4 y 8-12» es nota de proceso; «el PDF no identifica la publicación» es la naturaleza de la fuente y se queda.

**C61 · GLOSA · IV.2.2 (nota de proceso) y 55.5 y 55.12 (términos definidos: karst y Plioceno) · vía O**

- Texto exacto a buscar (único en el archivo): `con lluvias de hasta 1.000 mm/año; travertinos de Mijas datados por Durán et al. (1988) y relacionados con manantiales de épocas cálidas; en Sierra Mijas los bombeos «han motivado el agotamiento de los manantiales». Leídos el resumen, la introducción, el cálculo de ablación y las conclusiones; el resto, hojeado.`
- Antes: con lluvias de hasta 1.000 mm/año; travertinos de Mijas datados por Durán et al. (1988) y relacionados con manantiales de épocas cálidas; en Sierra Mijas los bombeos «han motivado el agotamiento de los manantiales». **Leídos el resumen, la introducción, el cálculo** de **ablación** y **las conclusiones; el resto, hojeado.**
- Después: con lluvias de hasta 1.000 mm/año; travertinos de Mijas datados por Durán et al. (1988) y relacionados con manantiales de épocas cálidas; en Sierra Mijas los bombeos «han motivado el agotamiento de los manantiales». **Karst: relieve** de **rocas solubles con drenaje subterráneo (Galán, entrada (24): «la karstificación [es] un proceso asociado al establecimiento de una red de drenaje subterráneo»). Plioceno: época de hace entre 5,3** y **2,6 millones de años.**
- Motivo: (23): se quita la nota de proceso y se definen los dos términos que el cuerpo usa sin definir en esa entrada (S83-S84: «karst», «Plioceno»). La definición de karst es de Galán, literal; la del Plioceno es dato mío (V5: verificar contra fuente).

**C62 · GLOSA · IV.2.2 (nota de proceso) y 55.12 (término definido: tepuyes) · vía O**

- Texto exacto a buscar (único en el archivo): `se dispone de agua y de tiempo en suficientes cantidades». Leídos la introducción, el concepto de karst y la discusión y conclusiones; el resto, hojeado.`
- Antes: se dispone de agua y de tiempo en suficientes cantidades». **Leídos** la **introducción, el concepto de karst y la discusión y conclusiones; el resto, hojeado.**
- Después: se dispone de agua y de tiempo en suficientes cantidades». **Tepuyes: relieves de meseta en cuarcitas del Grupo Roraima, en** la **Guayana venezolana.**
- Motivo: (24): S87 nombra «los tepuyes de Guayana» sin definir el término. Galán describe la Guayana venezolana como «cuarcitas pertenecientes al Grupo Roraima» y habla de «relieve de mesetas» y de «superficie de erosión Auyantepuy»; la definición compone esos datos (V5: el DLE no se pudo consultar). Se quita la nota de proceso.

**C63 · GLOSA · IV.2.2 (nota de proceso) · vía A**

- Texto exacto a buscar (único en el archivo): `«disminuye el punto de fusión». Leídas las diapositivas 1-6; el resto, hojeado.`
- Antes: **«disminuye** el punto de fusión». **Leídas las diapositivas 1-6; el resto, hojeado.**
- Después: **«disminuy[e]** el punto de fusión».
- Motivo: (28): (a) «Leídas… hojeado» es nota de proceso; (b) la diapositiva dice «Rompen la red y disminuyen el punto de fusión» (verbo en plural, por el «los óxidos» del viñeta anterior); la entrada lo pasó a singular sin marcarlo. Con el corchete la cita sigue literal salvo el número del verbo.

**C64 · GLOSA · 18.3 (la cita es literal; corchetes en la corrección de una errata de la fuente) · vía A**

- Texto exacto a buscar (único en el archivo): `«bajan la viscosidad: facilitan el moldeo»`
- Antes: «bajan la viscosidad: facilitan **el** moldeo»
- Después: «bajan la viscosidad: facilitan **[el]** moldeo»
- Motivo: (28): la diapositiva dice «Bajan la viscosidad: facilitan en moldeo» (errata de la fuente); la entrada la corrigió sin marcarlo. Con corchetes la cita sigue literal salvo la errata.

**C65 · GLOSA · IV.2.2 (sin notas de proceso) · vía A**

- Texto exacto a buscar (único en el archivo): `prospecciones sísmicas». Leídos los capítulos 2 y 3; los de equipos y protocolos, hojeados.`
- Antes: prospecciones sísmicas». **Leídos los capítulos 2 y 3; los de equipos y protocolos, hojeados.**
- Después: prospecciones sísmicas».
- Motivo: (32): «Leídos… hojeados» es nota de proceso.

**C66 · GLOSA · IV.2.2 (nota de proceso: «no la uso») y 55.12 (siglas definidas) · vía A**

- Texto exacto a buscar (único en el archivo): `con las etiquetas cambiadas, y no la uso.`
- Antes: con las etiquetas **cambiadas, y no la uso.**
- Después: con las etiquetas **cambiadas.**
- Motivo: (33): «y no la uso» es nota de proceso; que la tabla del PDF trae las etiquetas cambiadas es la naturaleza de la fuente y se queda.

**C67 · GLOSA · 55.12 y 29 (las siglas que el cuerpo usa, definidas en la primera entrada donde aparecen) · vía O**

- Texto exacto a buscar (único en el archivo): `SONAR en la Segunda Guerra Mundial; canal SOFAR de Frederick Hunt, en la Guerra Fría,`
- Antes: SONAR en la Segunda Guerra Mundial; canal SOFAR de Frederick Hunt, en la Guerra Fría,
- Después: SONAR **(Sound Navigation And Ranging)** en la Segunda Guerra Mundial; canal SOFAR **(Sound Fixing And Ranging)** de Frederick Hunt, en la Guerra Fría,
- Motivo: (33): S111 usa «sonar» y «el canal SOFAR» sin desarrollar las siglas; el trabajo las desarrolla («SONAR (Sound Navigation And Ranging)», «SOFAR (Sound Fixing And Ranging)»). Cursivas en M5.

**C68 · GLOSA · 18.3 (elisión de la cita igualada a la del resto de la glosa) · vía A**

- Texto exacto a buscar (único en el archivo): `«espontánea, pero [...] requiere activación»`
- Antes: «espontánea, pero **[...]** requiere activación»
- Después: «espontánea, pero **[…]** requiere activación»
- Motivo: (8): el resto de la glosa marca la elisión con «[…]» (entradas (10), (16) y otras); esta lleva tres puntos ASCII.

**C69 · GLOSA · IV.2.1 y 50.8 («hoy» en la glosa: fechar el dato de la fuente) · vía A**

- Texto exacto a buscar (único en el archivo): `la electrólisis es hoy «incosteable» para la producción masiva`
- Antes: la electrólisis es **hoy** «incosteable» para la producción masiva
- Después: la electrólisis es **en 2006** «incosteable» para la producción masiva
- Motivo: (7): «hoy» fecha el juicio de Mendoza en el día de lectura; el artículo es de 2006 (Ciencia Ergo Sum 13 (1), 2006) y su «actualmente la electrólisis del agua es un proceso caro en grado tal que lo hace incosteable» es de entonces. Es la fuente de S26 (C9).

**C70 · GLOSA · 55.12 y 18.5 (el cuerpo dice «Universidad de Málaga»; la entrada no la trae) · vía O**

- Texto exacto a buscar (único en el archivo): `Iñaki Vadillo, «El karst en los mármoles`
- Antes: Iñaki Vadillo, «El karst en los mármoles
- Después: Iñaki **Vadillo (Andreo, Carrasco y** Vadillo, **del Departamento de Geología de la Universidad de Málaga),** «El karst en los mármoles
- Motivo: (23): S81 dice «un grupo de la Universidad de Málaga» y la entrada no nombra la universidad; el artículo la da en la primera página («(1) Departamento de Geología. Facultad de Ciencias. Universidad de Málaga», con Andreo, Carrasco y Vadillo marcados (1); Cuenca va con la Sociedad Espeleológica Mainake).


### 9.2 · Marcado en cursiva (Normas 16 y 63.2; requiere HTML, no es texto plano)

Se aplican después de las correcciones (el orden en HTML es cursiva en texto plano, entidades, marcado `ur` rojo).

| Id | TEXTO o GLOSA | Dónde | Texto que pasa a cursiva |
|---|---|---|---|
| M1 | TEXTO | S107 | *clicks* («con los *clicks* de la ecolocalización»): anglicismo, como el inglés de las entradas |
| M2 | TEXTO | S111 | *sonar* («el término *sonar*»): mención de la palabra, como *gas* en S7 y *flogisto* en S9, que ya van en cursiva (C39) |
| M3 | GLOSA | (6) | *La gran historia del agua* en la frase que añade C46 (título de obra, como en (1) y (11)) |
| M4 | GLOSA | (18) | *Gallionella* en la cita «coinciden con el género *Gallionella*» (nombre científico: 16; va en cursiva también dentro de una cita; en el cuerpo ya lo está) |
| M5 | GLOSA | (33) | las expansiones inglesas que añade C67: *Sound Navigation And Ranging* y *Sound Fixing And Ranging* |
| M6 | TEXTO | S61 | **quitar** la cursiva de «Fe–H2O» (un símbolo químico no va en cursiva: la 16 no lo lista); la entrada (17) lo escribe en redonda |

UR concepto nunca va en cursiva: S18 va en redonda con el rojo (cumple). Los títulos de piezas de NAT van en redonda. **M7 (sin propuesta):** «Hindenburg» (nombre de un dirigible: la 16 no lista los nombres de naves; en NAT no se ha fijado) y «Lakehurst». **M8 (sin propuesta):** «saín», «karst» y «tepuyes» (voces españolas del DLE o de uso general; V2). Las citas latinas o inglesas de las entradas que ya llevan cursiva se quedan.


## 10 · Estado frente a las decisiones de Luis (§330-§365, nota 262 y la regla de redacción de NAT)

| Decisión de Luis | Estado en el texto de hoy |
|---|---|
| Regla de redacción de NAT (08/12): todo en afirmativo; sin «lectura mía» ni «traducción mía/propia»; sin notas de proceso en el cuerpo ni en la glosa | Cuerpo: 0 «mía», 0 «traducción propia», 0 notas de proceso. **Glosa: 15 entradas con notas de proceso** («Leído…», «no los he contrastado», «no la recojo», «no la uso», «leídas como imagen»; C42-C66). Negaciones en el cuerpo que se dan en afirmativo: S47, S96, S102, S104 (C16, C31, C34, C36) |
| Fechas históricas en AP hasta 1849; calendario desde 1850 | Cumplido (apartado 8) |
| Términos definidos en la primera entrada de glosa donde aparecen | **Faltan:** las regiones de corrosión, pasividad e inmunidad (C53), «karst» y «Plioceno» (C61), «tepuyes» (C62), SONAR y SOFAR (C67), «libras» y «onzas» (C43); a decidir, los nombres de F3 |
| Una sola frase de encuadre de UR por pieza como máximo; «el libro» como sujeto pasa a UR | Cumplido: S18 es la única; 0 «el libro» (la entrada (2) lo usaba para la fuente: C44) |
| «Ninguna acepción nombra el agua» y su familia en afirmativo | N/A: la pieza no la usa |
| Párrafos de 150 palabras o menos y frases de 58 o menos | Cumplido: máximo 144 (P20) y 56 (S48); con las correcciones, 146 y 57 |
| La 'T' siempre entre comillas simples | N/A: 0 apariciones |
| Las frases no narran el recorrido del texto ni nombran la «pestaña» | 0 «pestaña»; S19 «como se acaba de ver» y S100 «confirma la lección» narran el recorrido (C8, C33) |
| Lo que Luis comenta en el chat guía criterio pero no va al libro | Cumplido: nada de lo comentado en el chat (Flickr, consultas aparte) está en la pieza |
| Una corrección de glosa que empiece por «(n)» o cruce la cabecera se da solo sobre el trozo gris | Aplicado en C42-C70 (ninguna toca «(n)» ni la cabecera `<strong>`; las de la entrada (23) y (24) caen en la parte gris) |
| Precedentes: Luis quita del cuerpo los lugares de cita | Cumplido: 0 lugares «(cap. n)» ni páginas en el cuerpo |
| Precedentes: las frases-resumen antes de la frase de UR se funden o recortan | S17 y S16 son datos; la frase de UR (S18) cierra el apartado sin resumen previo |
| Precedentes: los nombres propios sin identificar y las aperturas por preposición van a la corrección final | F3 y F4 |
| Nota 338 (limpieza mecánica): formato V, «traducción propia» ×3 fuera, «el libro» como obra citada pasa a «el capítulo», fechas en AP | Cumplido en el cuerpo; «el capítulo» sin antecedente en S10 (C4); la entrada (2) conserva «El libro no hace la relación…» (C44) |
| Nota 362: frase de UR en «Agua: del elemento al compuesto» y la frase llana «La frase de Menor-Salván hace del agua…»; fuera las cuatro de fuego, hierro y bronce, mármol y vidrio, silencio | Cumplido (S18 y S55); ninguna corrección las toca; las cuatro «Para el libro» no aparecen |
| Nota 262 (04/12): las glosas (10) y (16) «sin autor ni fecha» van como dice el PDF; pendiente de Luis | Sin cambio; pendiente de Luis (hoja, punto 5) |
| Nota 262: el material de Reznikoff y Díaz-Andreu salió a NATURPREHISTORIA I; NATURCIENCIA II queda con 33 glosas y el apartado del sonido con los párrafos del mar | Comprobado: 33 entradas y «Silencio: el agua sí suena» con S104-S112 (el sonido bajo el agua, el lago Lemán y el SOFAR, y la reflexión en la superficie) |


## 11 · Recuento final (II.7)

- Matriz: **112 filas**: **C 63, H 26, N 11, O 7 (4, 28, 53, 66, 85, 102, 111), D 3 (57, 92, 105), NM 2 (78, 106)**.
- 18 análisis: C 7 (1, 4, 8, 13, 14, 17, 18), H 5 (2, 3, 5, 9, 16), O 5 (6, 7, 10, 11, 12), N 1 (15).
- Correcciones del lote C: **70** (41 de TEXTO: C1-C41; 29 de GLOSA: C42-C70; 32 de vía A y 38 de vía O); más 6 marcas de cursiva (M1-M6; M7 y M8 sin propuesta).
- Fricciones abiertas: **12** (F1-F12). Puntos «verificar contra fuente»: **14** (V1-V14).
- **Cotejo cuerpo-glosa: 85 filas (59 «sí», 19 parciales, 4 «no», 3 lecturas de la pieza)**; de los 24 pasajes entrecomillados del cuerpo, los 24 están en alguna entrada; **comprobación contra fuente: 171 fragmentos entrecomillados de las entradas, de los que 166 son literales y 5 (de 4 entradas) no lo son; las 7 fechas en AP y las cifras de la fuente coinciden**; aritmética interna: una sola contradicción (S71 frente a la entrada (22): F8); numeración: 33 llamadas y 33 entradas, en orden, sin huérfanas.
- Fechas: 0 a. C., 0 d. C., 0 BP, 7 AP (S11, S12, S16 ×2, S20, S57, S110) y 5 años de calendario; 0 fechas históricas anteriores a 1850 sin AP.
- Con las 70 correcciones: cuerpo 2.926 palabras (hoy 2.936), 109 frases (hoy 112), párrafo máximo 146 (hoy 144), frase máxima 57 (hoy 56); glosa 4.352 palabras (hoy 4.378); 33 entradas.
- Los cinco más graves hoy: **«lo impidieron» (S32)** frente a la fuente, que se puede leer al revés (C10); **«menos de dos onzas»** (S5, C2) y **«fue el primero que midió»** (S4, C1); **el periodo de ignición como «factor externo»** (S54, C17); y **la glosa con 15 notas de proceso y 5 citas no literales** (C42-C70), con la entrada (13) leyendo mal a Moratal (C50).
- **Reparos de los lectores:** ninguno (la pieza no se ha leído). **Formato V:** cumplido (144 y 56).
- **No medido:** perplejidad; versos accidentales; Marcador; inventario oro/estaño (fila 78); duplicados exhaustivos frente a todo URTZ (solo busqué por nombres); caracteres totales; ortografía contra el DLE (V2, V5); ortografía letra por letra de Liñán y Urrutia (OCR: V10); «Plan Provincial de Arqueología de Málaga» en Amor y Arcos (V7); la identidad de Foley, Amor y Arcos, Arias y Pourbaix (V9, V11); el origen griego de «hidrógeno» (V8); la fecha de Cavendish (V1); el canon (Baroja y Orwell no se leyeron: lectura de esta pieza).

## Aplicado (24/12/2026)

Aplicadas las **70 correcciones** (41 de TEXTO y 29 de GLOSA; C44, que cruza una cursiva, con el texto en bruto) y las cursivas **M1-M6** (*clicks*, *sonar*; *La gran historia del agua* en la entrada (6); *Gallionella* en la cita de la entrada (18); *Sound Navigation And Ranging* y *Sound Fixing And Ranging*; y **sin** cursiva «Fe–H2O» en el cuerpo). **No aplicado:** nada. **Pendiente de verificar contra fuente:** V1-V14 (la fecha del hallazgo de Cavendish; el DLE y el DPD: cinc/zinc, sonar/sónar; Plioceno, karst, tepuyes; el origen griego de «hidrógeno»; los datos del Hindenburg, que solo constan en una presentación sin referencias). Comprobado: 33 llamadas y 33 entradas, 31 párrafos de 150 palabras o menos, ninguna frase de más de 58 palabras, estructura de cada `<li>` intacta, 34 `<em>` abiertos y 34 cerrados, 11 `<sub>` abiertos y 11 cerrados, una sola frase de UR, `errores JS: 3` (los de siempre, Flickr). **Marcador:** −35 palabras y −48 caracteres (URS 2.063.505 · 338.652 ≈1355 pág.; piezas reales 2.582.180 · 427.949 ≈1712; TOTAL 2.687.035 · 445.288 ≈1781; «445.188 palabras = el total»; TOTAL DEL LIBRO 426.174 ≈1705; espejo 138.035).

## Firmas de Luis (24/12/2026)

**Luis:** «Aplicar propuestas.» Se aplican las propuestas de la hoja y se firman las filas de lectura según la propuesta de cada una.

- **F1:** fuera S22 («Su reacción es la del agua.») y S56 («También sin llama el resultado es agua.»). **F2:** fuera «Es, a su manera, la química del sodio y la humedad que Vitro describe…». **F3:** Vitro se identifica en la entrada (27) («anteriormente PPG Industries»); Moratal, con C8. **F4:** S90 y S101 abren «De Guichen explica que…». **F5:** la fórmula general del hidrocarburo pasa a la entrada (12). **F6:** «…244 kilojulios por mol de agua gaseosa, menos que con la líquida.» **F9:** fuera la frase de las barbas y la carne (la llamada {11} pasa a la frase anterior). **F10:** el cierre dice «el sonido que llega a la superficie desde el agua se refleja casi entero y sigue en el agua».
- **F7, F8, F11 y F12:** se dejan (F8 ya con C24). **V1–V14:** a la corrección final. **Pendiente de Luis:** la autoría de `PA_5.pdf` y `cel_comustible.pdf`.
- **Filas O:** 7, 10 y 12 cumple; 6 y 11 fricción pendiente para la corrección final; 4, 53, 66 y 85 abiertas con las de las otras pestañas.

## Firmas de Luis · filas O 4, 53, 66 y 85 (24/12/2026)

**Luis:** «Firmar como propones.» (Corrección final, lote A; hoja `CORRECCION-FINAL-LOTE-A-FILAS-O-24-12-26.md`.)

- **Fila 4 · registro:** cumple. Registro fijado: «lectura de fuentes científicas y técnicas (química, conservación, acústica) con una frase de UR».
- **Fila 53 · jeroglífico:** cumple. Jeroglífico: S99 «Primero toma el agua, pues, el sodio que lo hace fundible».
- **Fila 66 · desborde:** cumple (el único tramo que sube de registro es la frase de UR, ganada por los datos que la preceden).
- **Fila 85 · imágenes:** cumple.


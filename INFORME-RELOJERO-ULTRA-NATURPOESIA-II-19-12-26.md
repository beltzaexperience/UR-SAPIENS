# INFORME · RELOJERO ULTRA · NATURPOESÍA · ESTUDIO DEL CANTO DE LA VIDA II (pestaña «II»: «Virgilio y Lucano: la naturaleza que ordena», «Garcilaso: la artífice y el molde» y «Fray Luis: la palabra que falta») · 19/12/2026

**Cabecera (II.3, II.7).** Fecha del lanzamiento: 19/12/2026. **Primer paso del Ultra sobre esta pestaña**: no existe informe previo de la Norma 62 para NATURPOESÍA II. La única revisión anterior es la de Luis (nota 343: «Revisado y ok»); la pieza no ha pasado por la lectura de ocho lectores ni lleva α.
- **Leído entero:** `NORMA-METODO.md`, de la primera a la última línea (líneas 1-1023, 212.879 bytes; Partes I a VII; normas 0 a 63 con 32 bis y 42 bis; secciones I a XXVII; **matriz VI.1 de 112 filas**; medidas VI.2; 18 análisis de VI.3) y `MARCO-ANALISIS-TEXTUAL.md` (558 líneas, 61.747 bytes). Texto de la pieza: `/tmp/ur-trabajo/ultra/pieza_POESIA_II_v19.txt` (46 líneas, 1.086 palabras con cuerpo y glosa), de la primera a la última línea; además el HTML de origen (`urtz.html`, líneas 5083-5114, solo lectura) para el rojo de `ur`, las cursivas y la 'T'. `BORRADOR-NATURPOESIA-II-18-12-26.md` entero, con su apartado «Reservas» (lo que falta por contrastar y no va al libro); las notas de trabajo 330-353 (`NATURA-NOTAS-DE-TRABAJO.md`, líneas 4751-4846: decisiones de Luis sobre las otras pestañas; §343 es la de esta pieza y §351 trae el «la entradilla no dice «esta pestaña»»); las filas de la pieza en `FUENTES.md` (por búsqueda: 0 coincidencias).
- **Leído del informe modelo de forma:** `INFORME-RELOJERO-ULTRA-NATURPOESIA-I-18-12-26.md` casi entero (líneas 1-553 y 575-701, las 600-640 con cada línea recortada a 300 caracteres: cabecera, hoja, matriz, apartados 2 a 8, bloques C1-C12 y C16-C23, y los apartados 9.2, 10 y 11; **no leí** las líneas 554-574, con los bloques C13-C15). Del de NATURETIMOLOGÍA IV **solo** miré el comienzo del apartado 9 (bloques C1 y C2 y el arranque del 9.2) para confirmar la forma de los bloques; no leí el resto.
- **Comprobado contra el repositorio (solo lectura):** `urtz.html` intacto (`git status` limpio al empezar; al terminar, solo este informe nuevo sin versionar; HEAD `6482e0b`); 3 `<h4>`, 9 `<p>` de cuerpo y 5 entradas en el HTML. No escribí en `urtz.html` ni en ningún archivo existente: solo este informe y los archivos de trabajo de `/tmp/ur-trabajo/ultra17/`.
- **Pieza (batería y mi recuento coinciden):** cuerpo de **664 palabras**, **9 párrafos**, **26 frases** (S1 a S26), 3 `<h4>`, **5 llamadas**; glosa de **5 entradas y 422 palabras** (39 % del total). Marcas: `☠ NO TOCAR!!! (*-tit) (*-red) (*-nor)` (sin α). Máximos medidos hoy: **frase de 42 palabras y párrafo de 107** (el formato V de Luis pide 58 y 150: **0 pasan**).

**Procedencia de las medidas y límites honestos.**
- Medidas con las herramientas del repositorio, guardadas en `/tmp/ur-trabajo/ultra17/`: `medidas_POESIA_II.md` (`ultra-medidas.py`, con `--frases`; la pieza se localiza con el fragmento de `data-s` «naturpoesia naturpoesía poesía canto de la vida virgilio geórgicas deucalión», que distingue a la II de la I), `palabras_POESIA_II.md` (`relojero-ultra-palabras.py`) y `analisis18_POESIA_II.md` (`ultra-18-analisis.py`, spaCy 3.8.18; la pieza se pasa con su título exacto «NATURPOESÍA · ESTUDIO DEL CANTO DE LA VIDA II»). Archivos de trabajo en `/tmp/ur-trabajo/ultra17/POESIA_II/` (`lat.py`, analizador de The Latin Library con su numeración de versos; `verify_quotes.py` y `verify_es.py`, con sus salidas `verify_latin.txt` y `verify_es.txt`; los textos de es.wikisource; `corr.py` y `applyc.py`, que comprueban y aplican las correcciones sobre una copia; y el generador de este informe).
- **Caché del canon:** `/tmp/ur-canon/datos_canon.pkl` (4.555.575 bytes). Antes de cargarlo comprobé con `pickletools` que es un pickle de datos puros: solo contiene `PROTO`, `FRAME`, `EMPTY_DICT`, `EMPTY_LIST`, `MARK`, `APPEND(S)`, `SETITEMS`, `BINFLOAT`, `BININT1/2`, `SHORT_BINUNICODE`, `MEMOIZE`, `BINGET`, `LONG_BINGET` y `STOP`; ningún `GLOBAL`, `STACK_GLOBAL`, `REDUCE`, `BUILD` ni `NEWOBJ`. Si el coordinador no lo da por válido, las filas 70, 74, 75 y 111 y el apartado 2 pasan a «no medida». **No leí los PDF del canon** (están en `/tmp/ur-canon/`): el Baroja-Orwell (apartado 4) es lectura mía, declarada como tal.
- **Una sola ventana, y corta:** el analizador mide 653 palabras (la herramienta de medidas cuenta 664 en el cuerpo), menos de las 1.000 de una ventana completa; las cifras del apartado 2 son de esa única ventana y orientan, no son media de varias.
- **Fuentes comprobadas hoy contra el texto (peticiones con pausas; las copias del 18/12 de las *Geórgicas* I-II, la *Farsalia* V y X, la *Égloga* I y II y la «Vida retirada» coinciden hoy con lo que sirven los sitios: idénticas en The Latin Library y sin una sola línea distinta en el texto de es.wikisource):** **The Latin Library** (Virgilio, *Geórgicas* I y II para las citas y I-IV para el recuento de *natura*; Lucano, *Farsalia* V y X para las citas y I-X para el recuento: los números de verso salen de las marcas de cada cinco versos de la edición, con la línea interpolada X, 122a contada aparte) y **es.wikisource.org** (Garcilaso, *Égloga* I y II, y la III solo para buscar *natur-*; Fray Luis, «Vida retirada»: 85 versos en 17 estrofas). **No comprobable aquí:** las 10 traducciones del latín de la pieza contra una traducción publicada; el sentido de *estampa*, *siler* y *caput* contra Lewis y Short y el DLE (`dle.rae.es` no responde); una edición impresa o comentada de Garcilaso (numeración de versos y reparto de los «cuál» de la *Égloga* I); los datos del *Roman de Silence* (de NATURPOESÍA I: Gómez-Chacón, sin abrir).
- **No pude medir:** perplejidad; versos accidentales (no aplica: las citas son verso); Marcador (Regla 14); inventario oro/estaño (fila 78); ortografía contra el DLE; duplicados exhaustivos frente a todo URTZ (solo busqué por nombres: *Geórgicas*, *Farsalia*, Deucalión, «Vida retirada», *fontana*, *siler*, Garcilaso, Fray Luis, Lucano, Nilo); caracteres totales; y el recuento de enumeraciones de **tres o más** elementos y el hipérbaton, contados **a mano** (4 de 26 frases y 0 inversiones llamativas).
- **Comprobación previa (VIII ter):** la pieza **activa UR** con una sola frase (S26: «UR lee en esos versos el agua que viste el suelo de verdura, dicha con otras palabras») y con el fonema (47 `ur` rojos en el cuerpo). La 'T' no aparece. El resto del informe es principal.
- Estados: **C** cumple · **H** hallazgo · **N** no aplica (motivo) · **O** de Luis (lectura preparada) · **D** diferida (cita) · **NM** no medida. Sin porcentaje de cumplimiento y sin oferta de corrección.
- **Contexto respetado (no se corrige, no se propone deshacer):** la regla de redacción de NAT (Luis, 08/12/26: todo en afirmativo; sin «lectura mía», «traducción mía/propia» ni notas de proceso; fechas históricas en AP hasta 1849 y en calendario desde 1850; términos definidos en la primera entrada de glosa donde aparecen; una frase de encuadre de UR por pieza y «el libro» como sujeto pasa a UR; párrafos de 150 palabras o menos y frases de 58 o menos; la 'T' entre comillas simples; las frases no narran el recorrido del texto ni nombran la «pestaña»; lo que Luis comenta en el chat no va al libro; una corrección de glosa que empiece por «(n)» o cruce la cabecera se da solo sobre el trozo gris); la revisión de Luis (§343); el título provisional «Estudio del canto de la vida»; la frase de UR del cierre (C10 toca solo su lista final).
- **Qué cambian las correcciones:** C2 y C3 cambian dos números de verso porque la fuente dice otro; C3, C5 y C8 cambian traducciones o atribuciones propias de la pieza porque el verso dice otra cosa; ninguna toca el latín ni el castellano citados, ni los nombres. Es la única excepción a «sin cambiar cifras, citas ni nombres» y se marca en cada motivo.

## HOJA PARA LUIS (solo lo que decide él; detalle y «antes/después» en los apartados 6 y 9)

1. **Autorización ☠:** la pieza es NO TOCAR. Hay **13 correcciones** (apartado 9: **10 de TEXTO y 3 de GLOSA**; 2 automatismos y 11 orgánicas de una salida) y **4 marcas de cursiva** sin aplicar hasta que las autorices. Lo que más pesa:
   - **El cuerpo dice más que el verso en cinco sitios** (comprobado hoy contra es.wikisource y The Latin Library): la inclinación «del ave» de la *Égloga* I es la de quien «va de nuevo al oficio» (S19: C8, y C12 en la glosa); «el alma que «volvió […]»» oculta que el sujeto de «volvió» es «el sabio viejo» (C8, C13); «los bienes «de natura o de fortuna»» hace natura también los de fortuna (S20: C9); «donde natura ordena el agua» dice de Virgilio lo que solo hace Lucano (S2: C1); «el catálogo de los árboles» es el catálogo de los modos de nacer (S6: C4).
   - **Dos números de verso desplazados y dos traducciones que el latín no sostiene:** «(I, 62-63)» para *unde homines nati, durum genus*, que es el verso 63 (C2); «(II, 10-12)» para una cita que empieza en el 11 (C3); *late curva tenent* como «de amplias curvas» (C3: *late* va con *tenent*, *curva* con *flumina*) y *arcanum natura caput non prodidit ulli* como «guardó oculta, para todos» (C5). **Las 8 citas latinas del cuerpo y las 10 castellanas coinciden letra por letra con sus fuentes**; los demás lugares de verso (I, 60-61; II, 9; II, 20; X, 238-239; X, 295; V, 634) son los de The Latin Library.
   - **La entradilla narra el recorrido y nombra la «pestaña»** (S2: C1), lo que Luis retiró de NATURCIENCIA III al pasarla (§351) y de NATURPOESÍA I (F1 aplicado el 18/12).
   - **La cita «más de mil moldes» del cuerpo no está en ninguna entrada:** la (3) solo remite a NATURPOESÍA I (S18: C7 y C11). De las 11 citas entrecomilladas de textos ajenos que trae el cuerpo, **10 figuran en una entrada**.
   - **Última frase de UR:** «dicha con otras palabras: río, fontana, huerto» mete el huerto entre las palabras del agua y repite la lista de S22 (C10: «río y fontana»).
   - **Formato V (lo tuyo del 08/12):** cumple (0 párrafos de más de 150 palabras: máximo 107; 0 frases de más de 58: máximo 42). **Fechas:** la pieza no lleva ninguna. **'T':** no aparece.
   - **Normas de forma de una sola salida:** «aparece» ×1 (C6); «la panadera» frente a «una especie de panadera» (C7); «canto» frente a «libro» (C5).
2. **Lo que decides tú (fricciones con más de una salida, apartado 6.1):**
   - **F1 · S24-S26** (el cierre sobre *verdura*: «lo que la palabra verdura nombra» y «NATURETIMOLOGÍA IV sigue verdura…» no tienen entrada en esta pieza; salidas: dejarlos, añadir una entrada (6) con los datos del DLE que ya trae NATURETIMOLOGÍA IV o cortar S25); **F2** (7 de 26 frases abren por preposición: 26,9 %; salvaguarda 20 %); **F3** (números de verso: lo que pediste valorar de Garcilaso y Fray Luis; propuesta: el cuerpo sin ellos y la glosa con los de Fray Luis, que he comprobado; Garcilaso sin número hasta cotejar una edición impresa); **F4** (*siler*, *fontana*, Deucalión y Lucano sin identificar o sin traducir); **F5** (las entradas (3) y (4) son del mismo asunto con anclas casi contiguas); **F6** (grafías de las citas que el Registro de 63.5 no lista: *ésta* con tilde, *apriesa*, *espresa*, *desta*); **F7** (S16: «la naturaleza es un taller con molde» como hecho, no como lectura).
3. **Cinco filas de análisis (O), lectura preparada en 2.1.** Marca cada una: ☐ cumple ☐ no cumple ☐ fricción.
   - **6 Semántico:** *natura* (la personificación a quien se habla) y *natura* («su natura o menester»: la índole), *naturaleza* en la traducción y en Garcilaso, *molde* y *estampa*, *ordenar* y *verdura* (hortaliza, verdor, vestido del suelo). Propuesta: **fricción** (F7: el sentido de «molde»; F1: el de *verdura*).
   - **7 Temático:** tema = qué hace y qué calla cada poeta con la palabra *natura*; los tres subtemas coinciden con los tres `<h4>`. Propuesta: **cumple**.
   - **10 Pragmático:** sin imperativos ni segunda persona reales; una frase narra el recorrido (S2) y la pieza presupone NATURPOESÍA I y NATURETIMOLOGÍA IV. Propuesta: **cumple** una vez aplicada C1.
   - **11 Discurso:** todo es voz de textos primarios con su lugar; las 10 traducciones son de la pieza y no se cotejaron con una publicada. Propuesta: **fricción** (V1; C3, C5).
   - **12 Intención:** informar (qué dice el verso de cada poeta) y argumentar en una frase (S26). Propuesta: **cumple**.
4. **Otras filas O:** 4 (registro: «lectura de textos primarios: tres poetas y una palabra, con una lectura de UR en la última frase»), 53 (¿jeroglífico?: S21 o S16), 66 (desborde: S26) y 85 (qué imagen vale: lista en 2.1).
5. **Reparos de los lectores:** ninguno; la pieza no se ha leído.
6. **Verificar contra fuente antes de decidir (apartados 6.4 y 7):** **V1** (las 10 traducciones del latín contra una publicada), **V2** (*siler*), **V3** (*estampa* como «molde» y la lectura de «la maestra»), **V4** (el reparto de los «cuál» de la *Égloga* I), **V5** (numeración de Garcilaso con edición impresa), **V8** (los datos del *Roman de Silence*) y los demás.
7. **Los orgánicos restantes los resuelve Claude (Norma 61); los puntos «verificar» los resuelve Claude con los textos cuando estén en el entorno.**

## 1 · La matriz (112 filas, ninguna falta)

Recuento: **cumple 68, hallazgo 23, no aplica 9, de Luis 7, diferida 3, no medida 2** (suma 112). Las filas H llevan los códigos de los apartados 6, 7 y 9: **C** = corrección lista (antes/después exactos, apartado 9), **F** = fricción (6.1), **K** = punto del cotejo cuerpo-glosa (7.2), **V** = verificar contra fuente (6.4), **M** = marcado de cursiva (9.2). Numeración de frases: S1-S26 (batería de `ultra-medidas.py`).

| Fila | Cubre | Tipo | Estado | Nota |
|---|---|---|---|---|
| 1 | I.1 | X | C | ninguna norma saltada en silencio; lo decidido por Luis (formato V del 08/12, notas 330-353 y «Revisado y ok», §343) se respeta y no se propone deshacerlo: C1 aplica una regla que él ya fijó (la entradilla no dice «pestaña»: §351) |
| 2 | I.2 | X, S | C | cada hallazgo lleva su vía: C1-C13 (A u O, con antes/después exactos), M1-M4 (cursiva, HTML), F1-F7 (fricción), V1-V10 (verificar contra fuente) y K01-K30 (cotejo) |
| 3 | I.3 | L, S | H | S2 nombra la «pestaña» y narra el recorrido («vuelve a… y pasa a…»: C1); ninguna frase pide permiso ni explica qué es UR; S25 («NATURETIMOLOGÍA IV sigue verdura…») describe otra pieza y es F1. Gravedad media. Cruza 27 |
| 4 | I.4 | L, O | O | registro sin fijar por Luis (`(*-red)` abierta): propuesta «lectura de textos primarios: tres poetas y una palabra, con una lectura de UR en la última frase» (apartado 2.1) |
| 5 | I.5 | X | C | comprobación previa VIII ter hecha (fila 16); norma, cita, gravedad y alcance; TEXTO o GLOSA en cada propuesta; sin porcentaje ni oferta |
| 6 | I.6 | X | C | Ultra completo en el lugar del Plus; la escritura limpia en origen no se verifica desde el texto |
| 7 | I.7 | X | C | ninguna frase de Luis alterada (la pieza la redactó Claude y Luis la revisó: §343); ortografía y puntuación sin erratas (apartado 3, iv); los cambios del cuerpo se proponen porque la pieza lleva ☠; los datos dudosos van a K y V una sola vez; nada de lo que Luis comenta en el chat entra en la pieza |
| 8 | II.1; II.2; II.3; II.4; II.5; II.6; II.7; II.8; II.9 | X | C | `NORMA-METODO.md` leído entero (1-1023, 212.879 bytes) y `MARCO-ANALISIS-TEXTUAL.md` entero (558 líneas, 61.747 bytes); cinco recorridos y matriz entera; falsos positivos del banco: «años y cifras 12» = lugares de verso; «enumeraciones de 4 o más (2)» = datos distintos (S2, S7); «acentos en desuso ×2» = «ésta» dentro de una cita literal (F6); «tres puntos ASCII ×1» = la elisión «[...]» de una cita; «dos puntos 11 (16,6 por mil)»: 8 anuncian una cita, 2 una enumeración y 1 es cláusula + cláusula (S24); «gerundios 61,6 por 10.000»: los 4 son de la cita de Fray Luis |
| 9 | I–IV | L, O | C | tesis deducible en S2 y S26 (cada poeta pone a natura de un modo, y Fray Luis la deja fuera y escribe el agua); pieza de lectura de textos primarios, sin microhistoria ni estudio de apoyo (por diseño); cada afirmación va pegada a un verso con su lugar |
| 10 | V y VII | L, O | C | capa material fuerte (los versos con su lugar, comprobados contra The Latin Library y es.wikisource); simbólica en S24-S26; política solo implícita en «legislar» y «mandar» (S3, S10), sin desarrollar |
| 11 | VI | L | H | K: el cuerpo afirma más que el verso o la entrada en S2 («ordena el agua»: C1), S6 («catálogo de los árboles»: C4), S11 («su origen»: C5), S19 («del ave»: C8), S20 («bienes de fortuna» como natura: C9), S24 y S25 (verdura: F1) y S26 («huerto»: C10); gravedad media. Cruza 13, 18, 44 |
| 12 | X–XI | L, O | C | dos lenguas y tres siglos sin jerarquía (latín, castellano del XVI); discontinuidad entre las tres secciones; el mensaje político explícito no está en esta pieza |
| 13 | XII | L, O | C | el fonema (47 `ur` rojos en el cuerpo: 43 `ur` y 4 `UR`) activa el método; S26 lo declara con «UR lee»; la 'T' no aparece |
| 14 | VIII | L | H | S16 («la naturaleza es un taller con molde») y S24 («hace lo que la palabra verdura nombra») presentan lecturas de la pieza como hechos (F7, F1); S26 sí lleva su estatus («UR lee») |
| 15 | VIII bis | L | C | 0 coletillas del tipo «la coincidencia no demuestra un parentesco»; S26 declara la lectura de UR sin pedir permiso |
| 16 | VIII ter | L | C | la pieza activa UR: una frase de UR (S26: «UR lee en esos versos el agua que viste el suelo de verdura»), el fonema en 47 `ur` rojos y el título; la 'T' y URbe no aparecen. La frase única es la del formato de Luis |
| 17 | VIII quater | L | C | UR protagonista en S26 (agente que lee); URbe y la 'T' no aparecen; ningún «el libro» como sujeto de UR («libro II» y «libro V» son partes de obras) |
| 18 | XIV | L | N | sin topónimos con UR como tema |
| 19 | XV | L | N | la pieza no desarrolla la epistemología de la intuición |
| 20 | XVI | L, O | N | sin sistema radical |
| 21 | XVII | L, O | C | el nombre como lugar hablando: *natura*, *verdura* y *fontana* son las palabras que cada poeta pone o deja fuera para el agua y lo que nace (S21, S24, S26) |
| 22 | IX y XIII | N | N | sin reglas; no se comprueba |
| 23 | XVIII–XX y XXVI | X, N | C | sin duplicados por nombres en URTZ (*Geórgicas*, *Farsalia*, Deucalión, «Vida retirada», *fontana* y *siler*: 0 fuera de esta pieza; Garcilaso: solo el Inca Garcilaso en CURACA y las menciones del organigrama); la imagen de la panadera y *verdura* se citan desde NATURPOESÍA I y NATURETIMOLOGÍA IV por su nombre, sin copiarlas; solape con NATURPOESÍA I S10 («usan poco natura»): sin contradicción (apartado 6.2). Duplicados exhaustivos: no medidos. Calavera respetada |
| 24 | XXI | N | N | sin partición en curso (el cuerpo mide 664 palabras) |
| 25 | XXII | L, A | C | 0 «no X, sino Y»; las ausencias van en afirmativo («la palabra naturaleza falta», «deja fuera la palabra») |
| 26 | XXIII | M, L | H | S26 cierra con una lista (río, fontana, huerto) que repite la de S22 y mete «huerto» entre las palabras del agua (C10); enumeraciones de 3 o más: 4 de 26 frases (S2, S7, S22, S26: 15,4 %), las tres primeras son datos distintos y comprobables |
| 27 | XXV | L, S | H | S2: narra el recorrido y llama «pestaña» a la pieza (C1). Gravedad media. Cruza 3 |
| 28 | XXVII | M, L, O, D (parcial) | O | pase hecho (apartados 2, 4 y 5); las cinco filas de lectura (6, 7, 10, 11, 12) las firma Luis |
| 29 | 0 | X | C | sin salto de norma ejecutado; las posibles excepciones van como F |
| 30 | 0 (los números son del taller) | X, S | C | los motivos son los de la norma, no cifras |
| 31 | 1 | M, A | C | batería: 0 «no X, sino Y»; la lectura no halla otro |
| 32 | 1 (camuflaje) | L | C | ningún enfrentamiento del agua o de UR con una categoría abstracta negativa |
| 33 | 2 | L | C | voces de investigación en presente («Dicen los versos», «UR lee»); los pasados son el mito («Impuso», «lanzó»: S4-S5; excepción a de la 28) y el contenido de los versos citados («guardó», «dotó»: S11, S20) |
| 34 | 3 | M, A | H | 1 «aparece»: S15 («Natura aparece pronto como una artífice»: C6); «aquí»: 0 |
| 35 | 4 | M | H | 2 frases con tres o más «y»: S2 (cinco; C1 la deja en dos) y S7 (tres: «solos y ocupan», «campos y ríos», «álamo y los sauzales»; aviso sin corrección) |
| 36 | 5 | M | C | 0 andamios de entrada (los autores son los textos mismos) |
| 37 | 6 | O | C | sin soberbia ni chovinismo; la lectura de UR se declara con «UR lee…» |
| 38 | 7 | L, O | N | pieza de lectura de textos, no capítulo-álbum |
| 39 | 8 | L, O | N | sin borrado institucional |
| 40 | 9 | L | C | la erudición exacta (lugares de verso, texto latino, edición) vive en las 5 entradas; en el cuerpo quedan 12 cifras, todas lugares de verso (F3) |
| 41 | 10 | M, L | C | 0 gerundios tras coma en la voz de la pieza; los 4 gerundios de la ventana (*corriendo*, *torciendo*, *vistiendo*, *esparciendo*) son de la cita de Fray Luis; 61,6 por 10.000 en la ventana (> 25), todos ajenos |
| 42 | 11 | L | C | la pregunta sostenida es qué hace y qué calla cada poeta con la palabra; S26 es lectura declarada |
| 43 | 12 | L | C | UR no afirma parentesco entre palabras ni lenguas; S26 lee un agua que el poema dice con otras palabras |
| 44 | 13 | L, O | H | S16-S17 y S24 dan como hecho lo que es lectura de la pieza (taller con molde; lo que nombra *verdura*): F7 y F1; S26 declara su registro |
| 45 | 14 | L, O | C | sin suavización: la pieza cita el verso tal cual (S14-S15, S17, S23) |
| 46 | 15 | M | C | 47 `ur` rojos en el cuerpo (43 `ur`, 4 `UR`) y 30 en la glosa (25 `ur`, 4 `UR`, 1 `Ur`); 0 sin marcar; `<span>` equilibrados; la 'T': 0 en la pieza |
| 47 | 16 | L, A | H | M1-M4: cursivas que faltan en el HTML (*Caput*; *Églogas* en la cabecera de la entrada (4); un verso latino de la entrada (1); *siler* si se queda); UR nunca en cursiva: cumple |
| 48 | 17 | N, F | N | ninguna pieza de URS lleva «A la mesa» |
| 49 | 18 | A, M | H | 5 llamadas y 5 entradas, en orden, sin huérfanas, las 5 antes del signo; [P3] y [P6] sin llamada (las cubren (1) y (3)); 2 cabeceras iguales «Garcilaso de la Vega» (el cuerpo dice «Garcilaso»; F5); remisión a otra pieza en (3) (C11); citas del cuerpo que la entrada no trae («más de mil moldes»: C11; «va de nuevo al oficio» y «el sabio viejo»: C12, C13) |
| 50 | 19 | L | C | sin idealización: el huerto y la fontana son los de los versos |
| 51 | 20 | L, A | C | ninguna X negada inventada |
| 52 | 21 | L | C | «hace» ×2 con sentidos distintos (S3 «hace legislar», S24 «hace lo que… nombra»): se queda; sin tic |
| 53 | 22 | O | O | ¿cuál es el jeroglífico de la pieza? Candidatas: S21 («la palabra naturaleza falta», y el título «la palabra que falta») y S16 («la naturaleza es un taller con molde»). Decide Luis |
| 54 | 23 | M | C | 5 entradas (referencia 10-15: por debajo; el termómetro avisa por exceso) |
| 55 | 24 | M | C | cuerpo 664 palabras (zona 1.100-2.000: por debajo; no es incumplimiento); glosa 422 palabras, 39 % (zona 24-43 %); caracteres: no medidos; ningún número es incumplimiento |
| 56 | 25 | M, L, O | H | 3 `<h4>` en 664 palabras (4,5 por 1.000; referencia 2-3) con tramos de 55, 270, 195 y 144 palabras (media 166); informativo, no es condena: cada `<h4>` marca el cambio de autor (ancla); los títulos son de Luis |
| 57 | 25 (seis preguntas, párrafos y secciones) | L, O, D | D | Norma 25, punto 5: «mesa de mezclas, revisión final (`(*-red)`); mientras tanto no se funden ni parten secciones»; sin frase de Luis propia de esta pieza |
| 58 | 26 | M, L | C | 0 de 9 párrafos cortos; media 74 palabras (60-120); máximo 107 ([P3]) y frase máxima 42 (S2): formato V cumplido (150 y 58) |
| 59 | 27 | M, O | H | *natura* 18 y *naturaleza* 11 son el tema (absueltas); *palabra* 5, *agua* 5, *fontana* 5 y *verdura* 4 (absueltas); la apertura «En…» abre 6 frases y «De…» 1 (F2) |
| 60 | 28 | A, L, O | C | sin hecho único con fecha de una persona en presente; el mito va en pasado («Impuso», «lanzó») |
| 61 | 29 | L | H | términos opacos sin traducir en el cuerpo: *siler* (S7) y, en menor grado, *fontana* (S2, S22, S23); los latinos sí llevan traducción en la frase (F4) |
| 62 | 30 | L, A | C | ninguna fórmula de descarte etimológico |
| 63 | 31 | A, M | H | S26 recapitula en una lista («río, fontana, huerto») lo que S22 ya enumeró (C10); la última frase de la pieza es la de UR y no es consigna |
| 64 | 32; 32 bis | M, L | C | 0 coberturas en 26 frases; ninguna «quizá», «probablemente» ni «a veces» |
| 65 | 33 | M, O | C | desviación 10,2 (≥ 9,8); frases de más de 40 palabras 2 de 26 (7,7 %; S2 y S17); de 8 palabras o menos 1 de 26 (S3; 3,8 %; p10 del canon 8,2 %: ↓, informativo); punto y coma 0; «alguien» 0; «quien» 0; hipérbaton: 0 inversiones llamativas |
| 66 | 34 | O | O | los desbordes: S26 es el único tramo que sube de registro («UR lee en esos versos el agua que viste el suelo de verdura»): ¿lo ha ganado lo anterior? Decide Luis |
| 67 | 35 | L, S | C | ningún detalle físico inventado: el huerto en la ladera, la fontana pura, el paso entre los árboles y las flores están en los versos (comprobados hoy) |
| 68 | 36 | L | C | pasiva refleja: ninguna cadena «se… se…»; los «se» son impersonal de dicho («se dice», «se habla») y reflexivos («se pone», «se asusta») |
| 69 | 36.7 | M, A | C | 15,4 % de frases con enumeración de 3 o más (4 de 26, a mano; alarma > 16,7 %); S2 y S7 son datos distintos; S22 son los elementos del poema; S26, C10 |
| 70 | 36.8 | M | C | ninguna alarma de la 36.8 salta: desviación 10,2; > 40 palabras 7,7 %; abstracción 0,8 por 100 (corredor 1,0-2,9: ↓); artículo inicial 19,2 % (5 de 26) |
| 71 | 36.9 | M, A | C | molde de la 59: 0; molde de la 60: 0; «Quien X decide Y»: 0 |
| 72 | 37 | X | C | sin críticas externas pendientes: la pieza no ha pasado por lectura de ocho lectores ni por Perplexity; la revisión de Luis (§343, «Revisado y ok») no es crítica |
| 73 | 38 | M, A | H | F2: 7 de 26 frases abren por preposición (6 «En…» y 1 «De…»); efecto Massiel 0; consigna 0 |
| 74 | 38.1 bis | M, A | H | artículo inicial 19,2 % (5 de 26; alarma 35 %); aperturas por preposición 26,9 % (7 de 26; salvaguarda 20 %: ↑); esqueleto repetido 0,0 %; dos primeras palabras repetidas 10,3 % (↑ sobre el p90 del canon, 8,2; dentro del p90 de URS, 13,9): F2 |
| 75 | 38.1 ter | M, A | C | sujeto «artículo + sustantivo» 24,1 % (alarma 35 %) y omitido 20,7 % (p10 del canon 17,5) |
| 76 | 38.2 bis | L, M | C | ningún par de cierre simétrico: S25-S26 son distintas en forma y en longitud |
| 77 | 39 | M | C | razón entre tramos 4,91 (55, 270, 195, 144; referencia 3,1; alarma < 2,5): no salta |
| 78 | 40 | L, X | NM | no consta inventario oro/estaño de esta pieza en lo leído: el apartado «Reservas» del borrador cumple ese papel para lo no contrastado, pero no es el inventario de lo descartado (Machado, Curtius, Lakoff, C.5) |
| 79 | 41 | M, L | C | 0 frases con tres o más «que»; 0 «mientras»; 0 preguntas en el cuerpo |
| 80 | 42 | M | C | 0 antítesis «no… sino»; ningún binomio copulativo de cierre repetido |
| 81 | 42 bis | M, A | H | 11 dos puntos en 664 palabras (16,6 por mil; umbral 6 teórica; alarma gruesa 20,7): 8 anuncian una cita (S5, S6, S10, S11, S13, S14, S15, S23), 2 una enumeración (S19, S26) y 1 es cláusula + cláusula (S24; 1,5 por mil, bajo el umbral 3 de las teóricas): se quedan; aviso sin corrección propuesta |
| 82 | 43 | M | C | 3 `<h4>` negros, 0 `<div>` rojos |
| 83 | 44 | N, M | C | sin guiones decorativos |
| 84 | 45 | N, L, O | C | S21 («la palabra naturaleza falta») solo se escribe leyendo el poema entero; S26 también |
| 85 | 46 | L, A, O | O | inventario de imágenes para Luis (apartado 2.1, fila 85) |
| 86 | 47 | M, A | C | heurística: 0 de 26; lectura: los sujetos son actores (Virgilio, natura, Lucano, Garcilaso, Fray Luis, los versos, el agua, UR); «la palabra abre el catálogo» (S6) y «el pasaje cierra» (S9) tienen el texto de sujeto (delimitación: la obra que la pieza lee) |
| 87 | 48 | S | C | cada propuesta nombra la carga que conserva o se limita al molde (apartado 9) |
| 88 | 49 | M | C | 0 usos de «memoria» |
| 89 | 50 | M, A | H | F3: 12 cifras en el cuerpo, todas lugares de verso (I, 60-61; I, 62-63; II, 9; II, 10-12; II, 20; X, 238-239; X, 295; V, 634) y 0 años; el lugar de verso es el aparato de quien cita y ya está en la glosa |
| 90 | 51 | X | C | toda propuesta dice TEXTO o GLOSA |
| 91 | 52 | L | C | ninguna entrada explica el arte |
| 92 | 53 | A, D | D | Norma 53, puntos 3 a 5: ejecución diferida a la revisión final; sin frase de Luis propia de esta pieza |
| 93 | 54 | M | C | 0 usos de «cuerpo» |
| 94 | 55 | A, L | H | informativo: 5 entradas de 49 a 111 palabras (media 83; objetivo 30-40, tope orientativo); (1) y (2) repiten los versos del cuerpo con su lugar (es el apoyo de las citas: regla de Luis); (3) remite a otra pieza (C11) |
| 95 | 55 (punto 12) | L | H | F4: nombres no populares sin identificar fuera de su entrada: Lucano, Deucalión y el *Roman de Silence* (este con C11); la frontera la traza Luis |
| 96 | 56 | M, A | C | 0 años; 12 cifras que son lugares de verso (F3) |
| 97 | 57 | L | H | estaño: (a) las 10 traducciones del latín son de la pieza y no se cotejaron con una traducción publicada (V1); (b) los datos del *Roman de Silence* vienen de NATURPOESÍA I (Gómez-Chacón, sin abrir: V8). Las fuentes primarias están ABIERTAS (The Latin Library y es.wikisource.org, comprobadas hoy) |
| 98 | 58 | N | N | no es Etimología Insurgente |
| 99 | 59 | M, A | C | molde de la anterioridad: 0; 0 en apertura, cierre y título |
| 100 | 60 | M, A | C | molde «Quien X decide Y»: 0 |
| 101 | 61 | A, L, X | H | `FUENTES.md` no recoge ninguna de las fuentes de NATURPOESÍA II (Geórgicas, Farsalia, Garcilaso, Fray Luis: 0 coincidencias); hoy abrí y comprobé las cinco; V1-V10 quedan por abrir |
| 102 | 62 | L, S, M, O | O | Norma 62 ejecutada entera; las cinco filas las firma Luis |
| 103 | IV.1 | M, L | C | IV.1.6: la 'T' no aparece; IV.1.1: sin «península»; UR personaje: S26; ningún «el libro» como sujeto de UR |
| 104 | IV.2 | L, X | C | IV.2.2: sin notas de proceso («Texto latino de The Latin Library» nombra la fuente; «la numeración de los versos es la de esa edición, y la grafía u y v está unificada en la cita» dice la naturaleza de la cita); IV.2.1: ningún dato vivo; marcas `☠ NO TOCAR!!! (*-tit) (*-red) (*-nor)` correctas, sin α |
| 105 | IV.3 | X, D | D | el Ultra no puntúa; sin α (no ha pasado por la lectura de ocho lectores) |
| 106 | Regla 14 | A | NM | Marcador no recontado por este informe |
| 107 | Regla 38 | X | C | `urtz.html` no tocado por este lanzamiento; `git status` limpio al empezar; al terminar, solo este informe nuevo sin versionar (HEAD `6482e0b`) |
| 108 | Regla 39 | X | C | marcas presentes y sin marcas nuevas |
| 109 | Regla 42 | X | C | antes y después con lo cambiado marcado |
| 110 | Regla 43 | X | C | Ultra completo con el archivo leído entero |
| 111 | XXVII (los 18 análisis) | M, L, O | O | apartado 2: 12 filas medidas con el caché del canon, 5 de Luis, 1 no aplica |
| 112 | 63 | L, A, X | H | ortografía: 0 erratas de letra y 0 espacios que falten o sobren en la voz de la pieza; F6: grafías de las citas literales que el Registro del punto 5 no lista (*ésta* ×2 con tilde diacrítica, *apriesa*, *espresa*, *desta*); tres puntos ASCII ×1 en la elisión «[...]» de una cita; a verificar en el DLE (no consultable): *artífice*, *fontana*, *siler*, *sauzales* |

## 2 · Los 18 análisis (VI.3, recorrido 5)

Corredor = p10 · p50 · p90 del canon (Baroja y Orwell; Martín Santos aparte), del caché `/tmp/ur-canon/datos_canon.pkl`; salida íntegra en `/tmp/ur-trabajo/ultra17/analisis18_POESIA_II.md`. Pieza medida en 1 ventana de 653 palabras; **una sola ventana y corta: las cifras orientan y no son media de varias**. Alarmas del marco fuera del corredor: **6 de 17** (sustantivos ↑, pronombres ↓, dos primeras palabras repetidas ↑, paréntesis ↑, ráfaga ↓, densidad léxica ↑); la mediana de URS es 10; la de ETIM IV, 9; la de POESÍA I, 7.

| N.º | Análisis | Tipo | Estado | Medida o nota |
|---|---|---|---|---|
| 1 | Fonético y fonológico | M parcial | H | sílabas por frase 40,9 y desviación 18,7 (dentro); **agudas al final de frase 7,4 % ↓** (p10 10,9; p10 de URS 10,1); esdrújulas 0,0 % (dentro); **rima asonante con la frase anterior 20,8 % ↑** (p90 12,1) y **aliteración 6,6 pares por 100 ↑** (p90 6,2; p90 de URS 7,0: dentro): las dos suben por los versos citados (los tercetos de Garcilaso y las liras de Fray Luis tienen su propia rima); versos accidentales: no medida |
| 2 | Morfológico | M | H | **sustantivos 24,5 por 100 ↑** (p90 22,9; p90 de URS 28,9: dentro), verbos 13,6 (dentro; p10 13,5), adjetivos 4,8 ↓, adverbios 2,6 ↓, preposiciones 13,7 ↓, pronombres 5,1 ↓, subordinantes 1,4 ↓, infinitivos 0,8 ↓; **nombres propios 11,4 por 100 ↑** (p90 7,2; p90 de URS 9,5: las palabras latinas que el analizador toma por nombres); presente 72,0 % ↑ y pasado 28,0 % ↓ (fuera del corredor del canon, dentro del de URS); tercera persona 98,7 %, primera 0,0 % |
| 3 | Sintáctico | M | H | profundidad del árbol 4,6 (dentro); **distancia de dependencia 2,9** (en el p90; p90 de URS 3,0: dentro); **frases sin verbo finito 6,9 % ↑** (p90 3,6: 2 de las 29 unidades de la ventana; el analizador cuenta los rótulos de `<h4>` y parte las citas en verso); verbos finitos por frase 2,6; subordinadas 1,4; sujeto «artículo + sustantivo» 24,1 % (alarma 35 %: dentro) y sujeto omitido 20,7 % (p10 17,5: dentro); pasivas 3,1; gerundios 61,6 por 10.000 (dentro de 24,4-113,4) y **gerundio posterior sin coma 46,2 ↑** (p90 39,7): los cuatro son de la cita de Fray Luis (*corriendo*, *torciendo*, *vistiendo*, *esparciendo*) |
| 4 | Léxico | M | H | **densidad léxica 54,7 % ↑** (p90 51,5; p90 de URS 58,2: dentro), **repetición de palabra de contenido a 50 palabras 24,2 % ↑** (p90 19,4) y **las 10 más usadas 20,0 % ↑** (p90 16,8): *natura*, *naturaleza*, *palabra*, *agua*, *fontana*, *verdura*; hápax 71,9 % ↓ (p10 72,2); MATTR 0,5 dentro; abstractos 0,8 por 100 ↓ (sin meta de reducción) |
| 5 | Textualidad | M parcial | H | **solape léxico con la frase anterior 4,1 % ↑** (p90 3,4; p90 de URS 4,3: dentro) y **frases sin palabra común con la anterior 53,6 % ↓** (p10 59,4): la cohesión es por repetición de la misma palabra (*natura*); conectores consecutivos 3,1 por mil ↑ (los «así» de las traducciones de S10: *así mandó*, *así lo pide*), aditivos 4,6 (dentro); demostrativos 7,7 (dentro), marcadores temporales 3,1 ↓ |
| 6 | Semántico | L (O) | O | lectura preparada en 2.1 |
| 7 | Temático | L (O) | O | lectura preparada en 2.1 |
| 8 | Estructural y estilístico | M parcial | H | **paréntesis 123,3 por 10.000 ↑** (p90 21,9; p90 de URS 51,3): son los 8 lugares de verso del cuerpo («(I, 60-61)», «(X, 295)»…: F3); **exclamaciones 30,8 ↑** (p90 29,9) y **rayas 92,4 ↑** (p90 44,3; p90 de URS 53,5): las de las citas de Garcilaso y Fray Luis y los tres incisos con verso o cita entre rayas (S4, S7, S22); preguntas 0; frases que abren con la palabra de la anterior 0,0 % |
| 9 | Legibilidad y complejidad | M | C | Fernández Huerta 91,1 (p90 del canon 86,4; p90 de URS 87,5) con INFLESZ 69,4 (dentro del corredor 51,6-70,1): más fácil que el canon por la frase llana y el verso corto; sílabas por palabra 1,9 y palabras de 4+ sílabas 6,1 % ↓ |
| 10 | Pragmático | L (O) | O | lectura preparada en 2.1 |
| 11 | Discurso | L (O) | O | lectura preparada en 2.1 |
| 12 | Intención | L (O) | O | lectura preparada en 2.1 |
| 13 | Narratológico | M parcial | C | tercera persona 98,7 %; la segunda (1,3 %) es el verbo de la cita («cojas», en el verso dirigido a natura), no de la voz de la pieza; imperativos 0; diálogo 0; sujeto «nombre propio» 27,6 % (dentro): Virgilio, Lucano, Garcilaso, Fray Luis, Natura. Narrador: la voz que presenta el verso y lo traduce (lectura mía) |
| 14 | Estilometría | M | C | Delta de Burrows al perfil medio de UR **0,65** (aviso > 0,7; mediana de URS 0,52, p90 0,66, máxima 0,95); obras más cercanas (no informan): *Zalacaín* 0,85, *Aurora roja* 0,87, Martín Santos 0,88 |
| 15 | Sentimiento | — | N | no se aplica (el léxico de polaridad falsea ironía, mito y vocabulario técnico; la urgencia de The Clash se mide por las filas 65 y 58) |
| 16 | Entidades (NER) | M | H | entidades 5,9 por 100, personas 1,7, lugares 1,7, organizaciones 0,2, otras 2,3 y frases con entidad o cifra 75,9 %: dentro; **cifras 1,8 por 100 ↑** (p90 0,5; p90 de URS 1,4): los lugares de verso (F3) |
| 17 | Sinteticidad | M parcial | H | **ráfaga CV 0,5 ↓** (p10 0,5 al redondear; p10 de URS 0,4: dentro); salto medio entre frases 0,7 (dentro); secuencias de 4 palabras repetidas 0,0 % (dentro). Perplejidad: no medida |
| 18 | Plantillas | M | H | esqueleto repetido 0,0 % (alarma 8 %: no salta); **dos primeras palabras repetidas 10,3 % ↑** (p90 8,2; p90 de URS 13,9: dentro): es la apertura «En + …» (6 frases: F2); 4-gramas repetidos 0,0 % |

Recuento de los 18: C 3 (9, 13, 14), H 9 (1, 2, 3, 4, 5, 8, 16, 17, 18), O 5 (6, 7, 10, 11, 12), N 1 (15). Falsos positivos conocidos: «rima asonante 20,8 %» y «aliteración 6,6» (los versos citados); «segunda persona 1,3 %» (*cojas*, de la cita); «gerundio posterior 46,2» (la cita de Fray Luis); «paréntesis 123,3» (los lugares de verso); «nombres propios 11,4» (el latín citado); «frases sin verbo finito 6,9 %» (rótulos de `<h4>` y cortes de verso).

### 2.1 · Las cinco filas de Luis: lectura preparada y propuesta (la firma es de Luis: cumple · no cumple · fricción)

**Textos fijos de contraste.** Epígrafe: «Tras cualquier cobardía se esconde el miedo a pensar». Primer párrafo de la Introducción: UR/ura, «el euskera opera como la caja negra de una humanidad en colisión permanente… una posible cosmogonía paleolingüística y su posterior usurpación sistémica: la 'T'».

**6 · Semántico.** Términos con más de un sentido: (1) **«natura» / «naturaleza»**: la pieza escribe *natura* para el latín y para el castellano de Garcilaso («¡Oh natura…!», «su natura o menester»), y «naturaleza» para las traducciones («naturaleza madre»), para Garcilaso («a su naturaleza») y para la propia voz («la naturaleza es un taller», S16); y dentro de Garcilaso *natura* es dos cosas que S19 separa por el contexto (la personificación a quien se habla en S15 y la índole de cada ser en S19), sin que ninguna frase lo declare junto. (2) **«molde» / «estampa» / «taller»** (S16-S18): el verso dice *estampa* y *maestra*; «molde» y «taller» son la lectura de la pieza (F7). (3) **«ordena»** (título del primer `<h4>`, S2): imponer leyes (Virgilio), mandar (Lucano) y poner en orden son tres cosas que el verbo reúne. (4) **«verdura»** (S24-S26): en el poema, el verdor con que la fontana viste el suelo; para el diccionario que cita NATURETIMOLOGÍA IV, «hortaliza», «color verde, verdor» y «follaje»: la pieza no declara cuál (F1). (5) **«cabeza»** (S12): lo declara la propia pieza (*caput* es también el nacimiento de un río). (6) **«UR»** (S26): la lectura que se declara en una frase; coincide con el glosario. Propuesta: **fricción** (F7 y F1). Carga que conserva: el contraste entre la *natura* con quien se habla y la *natura* que cada ser trae.

**7 · Temático.** Tema principal: qué hace y qué calla cada poeta con la palabra *natura* (S1-S2 tras C1). Subtemas: (a) Virgilio y Lucano ([P2]-[P4], 270 palabras: natura legisla, crea los árboles, manda sobre el Nilo y se asusta del caos); (b) Garcilaso ([P5]-[P7], 195 palabras: la artífice a quien se habla, la estampa rota, la índole y los bienes); (c) Fray Luis ([P8]-[P9], 144 palabras: la palabra falta y la fontana viste el suelo). Los tres `<h4>` cubren (a)-(c) y coinciden con el título. **Deriva:** ninguna: el último párrafo anuda el hilo de *natura* con el agua; el dato huérfano es S25 (otra pieza sin entrada: F1). Propuesta: **cumple**. Carga que conserva: «natura que ordena», «la artífice y el molde» y «la palabra que falta», los tres títulos de Luis.

**10 · Pragmático.** Marcadores: imperativos 0, segunda persona 1,3 % (el verso de la cita), cautelas 0 (fila 64). Frases que explican el texto o su propio recorrido: S2 («Esta pestaña vuelve a… y pasa a…»: C1). Encuadre: S26 es la única frase de UR. Presupone un lector que conoce NATURPOESÍA I (S1, S18) y NATURETIMOLOGÍA IV (S25), lo que sus entradas no cubren (C11, F1), y que sabe quién son Lucano y Deucalión (F4). Propuesta: **cumple** una vez aplicada C1.

**11 · Discurso.** Voz: la de textos primarios con su lugar y la de la pieza que los traduce y los lee; ningún estudio de apoyo (por diseño). Vocabulario cargado y poder: «legislar», «mandar» y «ordenar» atribuidos a natura (S3, S10), y «impuso leyes y pactos» (S4): todos dichos por Virgilio y Lucano, con su verso. Sesgo y atribución: S19 atribuye al ave lo que el verso dice de quien vuelve al oficio (C8); S20 hace natura los bienes de fortuna (C9); las 10 traducciones del latín son de la pieza, sin cotejo con una publicada (V1), y dos de ellas se apartan de la gramática del verso (C3, C5). Propuesta: **fricción** (V1; C3, C5, C8, C9). Carga que conserva: la atribución nombrada de cada verso y su lugar.

**12 · Intención.** Dominante: **informar** (qué dice cada verso y qué falta en el poema de Fray Luis); subordinada: **argumentar** (S26: UR lee el agua del poema dicha con otras palabras). Contraste con el epígrafe: la pieza cita el verso entero y dice lo que no hay («la palabra naturaleza falta»): sin cobardía de dato. Contraste con la Introducción: activa el fonema (`ur` en *natura*, *naturaleza*, *verdura*, *fontana pura*) y la ausencia de la palabra en el poema es el hueco que S26 lee; la 'T' no aparece. Registro: marca `(*-red)` aún abierta; propuesta como fila 4. Propuesta: **cumple**.

**Fila 85 · Inventario de imágenes (qué imagen tiene fuerza descomunal lo decide Luis):** «Virgilio hace legislar a natura» (S3); «hasta natura se asusta» (S13); «la naturaleza es un taller con molde» (S16); «rompió luego apriesa / la estampa» (S17, del verso); «la palabra naturaleza falta» (S21); «el agua que viste el suelo de verdura» (S26). Todas llevan un dato verificable; S16 es la única que es lectura de la pieza.

## 3 · Concordancia de palabras (recorrido 3)

**(i) `ur` y 'T'.** Cuerpo: 47 `ur` rojos (43 `ur` y 4 `UR`); glosa: 30 (25 `ur`, 4 `UR`, 1 `Ur`); `ur` sin marcar: 0; `<span>` desequilibrados: 0; «rojos que no son `ur`»: ninguno. 'T': **0 apariciones** en el cuerpo y en la glosa (nada que poner entre comillas). Los `UR` del cuerpo son los de los títulos de NAT (NAT**UR**POESÍA I, NAT**UR**ETIMOLOGÍA IV) y el de S26 («UR lee…»), agente que lee, en redonda y en rojo (Norma 16: nunca en cursiva); los de la glosa son los de los títulos y el de `[UR] + E=mc²` del pie. El HTML marca en rojo también el `ur` de «es.wikiso**ur**ce.org» y de «disc**ur**rere»: consecutivas reales, como manda la Norma 15.

**(ii) Palabras de contenido repetidas (cuerpo, 4 o más casos; la herramienta y mi recuento), con sentencia (27):**

| palabra | casos | sentencia |
|---|---|---|
| natura | 18 | absuelta: es el tema; en latín, castellano de Garcilaso y voz de la pieza la palabra es la misma |
| naturaleza | 11 | absuelta: es el tema (traducciones, Garcilaso y la voz de la pieza) |
| palabra | 5 | absuelta: «la palabra» es el objeto del estudio (S1, S2, S6, S21, S24) |
| agua | 5 | absuelta: es el asunto de S2, S14 (dos veces, una en la cita), S24 y S26 |
| fontana | 5 | absuelta: es el sujeto de los versos de Fray Luis (S2, S22, S23, S25, S26) |
| verdura | 4 | absuelta: S23 (la cita), S24, S25 y S26 son la lectura de la pieza |
| hace / hacer / hecha | 2 en voz propia | **señalada**, sin hallazgo: «hace legislar» (S3) y «hace lo que la palabra verdura nombra» (S24); sentidos distintos; verbo de poca carga (21), se queda |
| en (apertura de frase) | 6 + «De…» 1 | **señalada**: molde de apertura (F2) |
| libro / canto | «libro» 3 (II, V, «el libro V») y «canto» 1 | **señalada**: C5 unifica |

Vigiladas: «cuerpo» 0; «memoria» 0; «alguien» 0; «a veces» 0; «quien» 0; «aquí» 0; «aparece» 1 (S15: C6); «hoy» 0; «pestaña» 1 (S2: C1).

**(iii) Términos propios contra el glosario y la Norma 49.** `UR` 2 casos con la grafía del glosario (el del título y el de S26); 'T' 0; «URbe» 0; «memoria» 0.

**(iv) Ortografía, concordancia y tipografía (63).** Espacios dobles 0; falta espacio tras punto 0; comillas rectas 0; comillas tipográficas “ ” 0; «»: 40 abiertas y 40 cerradas; paréntesis 19 y 19; ¿?: 1 y 1; ¡!: 4 y 4. **Llamadas antes del signo: las 5.** Tres puntos ASCII ×1: la elisión «[...]» de la cita de Garcilaso (S19; la entrada (4) trae el verso entero). Acentos en desuso ×2: «ésta» en la cita de la *Égloga* II (S17 y entrada (3)), tilde diacrítica que la ortografía vigente retira y que es la grafía de es.wikisource: cita literal (63.3 b) sin registro en 63.5: F6. Otras grafías de la cita literal que el analizador marca como léxico desconocido: *apriesa*, *espresa*, *desta*, *cojas* (verbo *coger*: la cita lo trae así). Léxico desconocido: 78 palabras (latín citado, grafías de las citas y nombres: Deucalión, Parnaso, Geórgicas, Farsalia, *siler*); sin errata de letra en la voz de la pieza. Palabras a verificar en el DLE (no consultable): *artífice*, *fontana*, *siler*, *sauzales*, *retamas*.

**(v) Nombres propios, cifras y fechas del cuerpo contra la glosa.** La herramienta detecta 32 (15 con respaldo en su entrada, 10 en otra entrada, 7 sin glosa); el cotejo completo, afirmación por afirmación, está en el apartado 7. Los 7 «sin glosa» son, uno a uno: Deucalión (el verso I, 62 de la entrada (1) lo trae), 61 y 62 (lugares de verso de la entrada (1)), Parnaso (popular), 10 (el «10-12» del lugar), Nilo (popular) y «Égloga II de Garcilaso» (entrada (3)); ninguno queda sin respaldo salvo la identificación de Deucalión y de Lucano (F4). **Sin entrada propia:** *Roman de Silence* (la (3) remite a otra pieza: C11) y NATURETIMOLOGÍA IV (S25: F1). Cabeceras de entrada que no son palabra del cuerpo: «Garcilaso de la Vega» ×2 (el cuerpo dice «Garcilaso»): convención «Fuente: tema» de la serie NAT (18.7).

## 4 · Baroja-Orwell, de corrido (recorrido 1; Norma 36 con los moldes de la 59 y la 60)

**Declaración.** Es lectura mía del texto entero, cuerpo y glosa, de una sentada; **no he leído a Baroja ni a Orwell para compararlos** (los PDF del canon están en `/tmp/ur-canon/` y no los abrí) y las cifras del corredor del apartado 2 son del caché, no de esta lectura. Registro de la pieza: sin fijar (`(*-red)`); la leo como lectura comentada de tres poetas sobre una palabra, con una lectura de UR en la última frase.

**Lo que funciona (conservar).** La pieza se parece a un cristal de ventana en lo mejor de sí: cada afirmación va pegada a un verso con su lugar y su traducción, y el símbolo llega anclado en un objeto verificable (36.1): primero el verso, después la lectura. Las mejores frases son las que dejan hablar al texto: «hasta natura se asusta» con *extimuit natura chaos* (S13), el *caput* que es «cabeza» y es también el nacimiento de un río, con el verso vecino de Lucano que lo confirma (*maluit ortus / mirari quam nosse tuos*, X, 297-298: S12), la estampa que se rompe tras una sola obra y la maestra que no basta (S17), y los siete versos de Fray Luis citados enteros, sin una palabra encima (S23). Es la única pieza de NAT en que la ausencia es el argumento: «la palabra naturaleza falta» (S21) solo se escribe leyendo el poema entero (85 versos, 0 *natur-*), y el agua que el poema escribe con otras palabras es la lectura de UR de S26. La entradilla cita a la hermana (S1) y las tres secciones tienen un `<h4>` que es ancla de un cambio de autor.

**Lo que no funciona, en el orden en que se oye.**
1. **La entradilla narra** («Esta pestaña vuelve a… y pasa a…», S2): cinco «y» en una frase de 42 palabras que dice qué va a hacer la pieza y no qué hacen los poetas (C1).
2. **Cinco sitios donde el cuerpo dice más que el verso:** «ordena el agua» (Virgilio no la ordena), «catálogo de los árboles», «su origen», la inclinación «del ave» y los bienes «de fortuna» que son natura (C1, C4, C5, C8, C9). Ninguno es grave solo; juntos son cinco de las 26 frases (19,2 %).
3. **Dos traducciones que se apartan de la gramática del latín** (*late curva*, *non prodidit ulli*: C3, C5) y dos lugares de verso que no son los de la cita (C2, C3).
4. **«En…» abre una de cada cuatro frases** (6 de 26; con «De…», 7: 26,9 %): el catálogo suena a catálogo en las tres secciones (F2).
5. **El cierre.** [P9] es la lectura de la pieza, pero se apoya en otra pieza (NATURETIMOLOGÍA IV, sin entrada: F1) y su última frase acaba en una lista que mete el huerto entre las palabras del agua (C10). Cierra con una frase de UR, no con una consigna: ningún cierre con más solemnidad que un tendero cerrando la persiana (36.4), pero «río, fontana, huerto» repite lo que S22 ya enumeró (XXIII: el mini-resumen no se salva).
6. **Lo que el cuerpo da y la entrada no trae:** una cita («más de mil moldes»: C11) y dos versos de contexto que sostienen S19 (C12, C13); las entradas (1) y (2) repiten los versos del cuerpo con su lugar (apoyo de las citas).

**Veredicto de recorrido 1 (sin porcentaje):** no hay voz hueca ni falsa; hay una entradilla que narra, cinco afirmaciones que desbordan su verso, dos lugares de verso y dos traducciones por corregir, un molde de apertura y un cierre con lista. Nada de lo anterior rebaja la carga mitopoética si se corrige el molde y no la imagen (Norma 48, escalón 2): C1-C10 conservan las imágenes («natura que ordena», «artífice con molde», «la palabra que falta», «el agua que viste el suelo»).

## 5 · Línea por línea (recorrido 2): veredicto de cada frase

Cada frase se contrastó con las filas L y S; «sin hallazgo» significa que ninguna fila L o S levanta bandera. Numeración de la batería (S1 a S26; 26 frases reales, sin falsos cortes); palabras sin contar las llamadas. «>40» = 2 de 26 frases (S2 y S17); «>58» = ninguna (máximo S2 con 42). Párrafos [P1] a [P9] (los 3 `<h4>` no cuentan como párrafo; [P1] es la entradilla: S1-S2; [P2] S3-S5; [P3] S6-S9; [P4] S10-S13; [P5] S14-S15; [P6] S16-S18; [P7] S19-S20; [P8] S21-S23; [P9] S24-S26). Los códigos remiten a los apartados 6, 7 y 9 (C = corrección, F = fricción, K = cotejo, V = verificar, M = cursiva); «(n)» = la entrada de glosa que respalda la frase. El hallazgo repetido se cuenta cada vez (II.4). Tras el recorrido, la **pasada de sentido** (¿quién hace qué, para qué, tiene sentido?): casi todas las frases tienen un actor que puede hacer lo que se le atribuye (Virgilio, natura, Lucano, Garcilaso, Fray Luis, los versos, el agua, UR); las que dudan son S2 (la «pestaña» que «vuelve» y «pasa»: C1), S11 («su origen»: C5), S19 (el «ave» que va al oficio: C8), S20 (los bienes de fortuna que son natura: C9) y S26 (el «huerto» que dice agua: C10).

| Frase | Párrafo | Palabras | Veredicto |
|---|---|---|---|
| S1 | [P1] | 13 | sin hallazgo: cita a la hermana por su nombre, como hacen otras piezas de NAT (NATURFILOSOFÍA IV, NATURPREHISTORIA); «siguió la palabra natura de los poetas latinos a los vascos» coincide con la entradilla de NATURPOESÍA I («de Lucrecio a los poetas vascos del siglo XX»). K01 |
| S2 | [P1] | 42 | **H**: nombra la «pestaña» y narra el recorrido (XXV; §351); «donde natura ordena el agua» dice de Virgilio lo que solo hace Lucano; cinco «y» (Norma 4); 42 palabras (>40). C1. K02-K04. Cruza 3, 27, 35 |
| S3 | [P2] | 8 | sin hallazgo: la única frase de 8 palabras o menos; sujeto actor (Virgilio); «hace legislar» es la imagen de la sección (fila 85); apertura «En» (F2). K05 |
| S4 | [P2] | 34 | sin hallazgo: *continuo has leges aeternaque foedera certis / imposuit natura locis* es I, 60-61 en The Latin Library; la traducción es la del latín («desde el principio» por *continuo*, «lugares determinados» por *certis*); «Impuso» en pasado: es el mito (28.a). K05 |
| S5 | [P2] | 27 | **H**: *unde homines nati, durum genus* es el verso I, 63 (el 62 es el de Deucalión), no «62-63» (C2); «Rigen desde que Deucalión lanzó las piedras» es lo que dice *quo tempore primum Deucalion… iactavit* (I, 61-62). K06 |
| S6 | [P3] | 31 | **H**: «el catálogo de los árboles» es el catálogo de los modos de nacer de los árboles (II, 9-20: por sí solos, de semilla, de raíz): C4; *principio arboribus varia est natura creandis* es II, 9 y la traducción es la del verso; apertura «En» (F2). K07 |
| S7 | [P3] | 35 | **H**: el lugar es II, 11-12 y *late* va con *tenent* y *curva* con *flumina* (C3); «el siler, las retamas, el álamo y los sauzales» son *siler*, *genistae*, *populus* y *salicta* de II, 12-13 (comprobado): *siler* sin traducir (F4, M3); 3 «y» (aviso); dos puntos de cita se quedan. K08 |
| S8 | [P3] | 24 | sin hallazgo: «de semilla sembrada» (*posito… semine*, II, 14), «brotan de la raíz» (*pullulat ab radice*, II, 17) y el laurel de Parnaso «bajo la sombra de la madre» (II, 18-19) coinciden con el texto; la entrada (1) nombra la fuente. K09 |
| S9 | [P3] | 17 | sin hallazgo: *hos natura modos primum dedit* es II, 20 y «estos modos dio primero la naturaleza» lo traduce; el sujeto es el pasaje (delimitación de la 47). K09 |
| S10 | [P4] | 37 | sin hallazgo: *sic iussit natura parens discurrere Nilum, / sic opus est mundo* es X, 238-239 y la traducción es la del verso; «natura parens» es la expresión de Lucano; apertura «En» (F2); los dos «así» son de la traducción. K10 |
| S11 | [P4] | 26 | **H**: «su origen» no dice de quién; *non prodidit ulli* es «no reveló a nadie»; «canto» frente a «libro» (C5); *arcanum natura caput non prodidit ulli* es X, 295 (comprobado). K11 |
| S12 | [P4] | 11 | sin hallazgo de norma: «caput» es «cabeza» y es también «el nacimiento de un río»: lo confirma el propio pasaje (*maluit ortus / mirari quam nosse tuos*, X, 297-298); Lewis y Short sin acceso (V9); M1 (cursiva). K12 |
| S13 | [P4] | 20 | sin hallazgo de norma: *extimuit natura chaos* es V, 634 y está en la tormenta del libro V (los versos vecinos, V, 628-637, describen un cielo cubierto por una noche «infernal» y el estruendo del eje del mundo); «hasta» es la lectura de la pieza (el verso no lo dice) y se queda; apertura «En» (F2). K13 |
| S14 | [P5] | 31 | sin hallazgo: los tres primeros versos de la *Égloga* II son exactos («desta», «helada»); «empieza por el agua» coincide con el comienzo del poema. K14 |
| S15 | [P5] | 25 | **H**: «aparece» (C6; Norma 3); la cita «¡Oh natura, cuán pocas obras cojas / en el mundo son hechas por tu mano!» es exacta y está hacia el comienzo de la égloga (línea 87 de las 2.051 del texto extraído de la página de es.wikisource: menos del 5 %): «pronto» se sostiene. K15 |
| S16 | [P6] | 9 | **F7**: «la naturaleza es un taller con molde» es la lectura de la pieza (el verso dice *estampa* y *maestra*), dada como hecho. K16 |
| S17 | [P6] | 41 | sin hallazgo de norma: «una obra sola quiso la natura / hacer como ésta, y rompió luego apriesa / la estampa do fue hecha tal figura» y «la maestra» son exactos; la mujer dormida es Camila (la ve Albanio); 41 palabras (>40); apertura «De» (F2); «ésta» con tilde: F6. K17 |
| S18 | [P6] | 19 | **H**: «la panadera» frente a «una especie de panadera» de la entrada (7) de NATURPOESÍA I (C7); «más de mil moldes» no está en ninguna entrada de esta pieza (C11); *Roman de Silence* sin identificar (F4, C11). K18 |
| S19 | [P7] | 40 | **H**: «del ave» (C8, C12); «el alma que «volvió […]»» oculta el sujeto «el sabio viejo» (C8, C13); «En Garcilaso» abarca más que las Églogas I y II (C8); «lo que cada ser trae de nacimiento» se sostiene con «su natura o menester» y «a su naturaleza»; apertura «En» (F2); dos puntos que anuncian la enumeración. K19-K21 |
| S20 | [P7] | 30 | **H**: «también son natura los bienes «de natura o de fortuna»» (C9); «la astucia con que dotó a las aves y a los animales, que al fin vence la del cazador» es *A ningún ave o animal natura / dotó de tanta astucia…* (la cita lo dice de «nuestra astucia pura»: la de los cazadores de la égloga). K22-K23 |
| S21 | [P8] | 13 | sin hallazgo: «la palabra naturaleza falta» comprobado (0 *natur-* en los 85 versos de la «Vida retirada» de es.wikisource); apertura «En» (F2); candidata a jeroglífico (fila 53). K24 |
| S22 | [P8] | 29 | sin hallazgo: «campo, monte, río» (v. 21), «del monte en la ladera» (v. 41) y la fontana (vv. 46-55) son los del poema; enumeración de datos (36.7: se queda). K25 |
| S23 | [P8] | 39 | sin hallazgo: la cita (vv. 49-55) es exacta; los cuatro gerundios son de la cita. K26 |
| S24 | [P9] | 14 | **F1**: «hace lo que la palabra verdura nombra» es lectura de la pieza (ninguna entrada trae lo que *verdura* nombra); dos puntos cláusula + cláusula que se quedan (42 bis a). K27 |
| S25 | [P9] | 29 | **F1**: NATURETIMOLOGÍA IV dice en efecto «el sufijo, sobre adjetivos, nombra la cualidad de lo verde» (comprobado en `urtz.html`), pero esta pieza no trae entrada ni el dato del DLE; «sigue verdura» describe a otra pieza; «Fray Luis la pone como el resultado del paso de la fontana por el huerto» es exacto (vv. 51-55). K28-K29 |
| S26 | [P9] | 20 | **H**: la única frase de UR; «dicha con otras palabras: río, fontana, huerto» mete el huerto entre las palabras del agua y repite la lista de S22 (C10; XXIII; F1). K30 |

## 6 · Hallazgos en las cuatro categorías de I.5

Los hallazgos de una sola salida (A u O) están en el apartado 9 con su texto exacto; aquí solo las fricciones (más de una salida), las observaciones y lo que hay que verificar contra fuente. Cada uno lleva norma, cita, alcance y motivo.

### 6.1 · Incumplimientos que requieren decisión y fricciones (solo se apuntan, con norma, cita y motivo)

**F1 · [P9] (S24-S26) · cotejo cuerpo-glosa («el cuerpo no afirma más que la entrada o la fuente»), 18.5, XXV y XXIII · TEXTO y GLOSA.** Cita: «El agua del poema hace lo que la palabra verdura nombra: viste el suelo. NATURETIMOLOGÍA IV sigue verdura en el diccionario como la cualidad de lo verde, y Fray Luis la pone como el resultado del paso de la fontana por el huerto. UR lee en esos versos el agua que viste el suelo de verdura, dicha con otras palabras: río, fontana, huerto.» Alcance: un párrafo de 63 palabras (9,5 % del cuerpo), el único sin llamada ni entrada que lo cubra, y la frase de UR de la pieza. Lo comprobado: NATURETIMOLOGÍA IV (en `urtz.html`, línea 3891 y siguientes) trae el DLE de *verdura* («hortaliza», «color verde, verdor», «follaje que se pinta en lienzos y tapicerías» y «obscenidad») y dice que «el sufijo, sobre adjetivos, nombra la cualidad de lo verde»; no dice que *verdura* nombre el «vestir el suelo». S24 es, pues, lectura de la pieza; S25 describe lo que hace otra pieza («sigue verdura») sin que esta tenga la entrada; los versos 51-55 de Fray Luis sí sostienen «el resultado del paso de la fontana por el huerto». Salidas: (a) dejarlo como está (Luis lo revisó: §343); (b) añadir la llamada {6} al final de S25 y una entrada (6) «**verdura**: DLE, «color verde, verdor» y «follaje que se pinta en lienzos y tapicerías» (datos de la entrada (1) de NATURETIMOLOGÍA IV; el DLE no se pudo consultar hoy); Fray Luis, v. 54: «de verdura vistiendo»»; (c) cortar S25 y dejar S24 con la palabra del verso: «El agua del poema viste el suelo de verdura.» (d) cortar de S26 «, dicha con otras palabras: río, fontana, huerto» entera, en vez de la lista que C10 deja en «río y fontana» (XXIII y 31: la cláusula repite S22). Prefiero (b) con C10: conserva el puente con NATURETIMOLOGÍA IV y cierra el cotejo.

**F2 · Aperturas «En…» · 38 y 38.1 bis · TEXTO.** Cita: «En las Geórgicas, Virgilio…» (S3), «En el libro II la palabra…» (S6), «En Lucano, natura parens…» (S10), «En la tormenta del libro V, hasta natura…» (S13), «De una mujer dormida…» (S17), «En Garcilaso natura es también…» (S19), «En la «Vida retirada» de Fray Luis…» (S21). Alcance: **7 de 26 frases abren por preposición (26,9 %; salvaguarda 20 %: ↑)** y las dos primeras palabras se repiten en el 10,3 % de las frases (p90 del canon 8,2 %). Es el molde de catálogo, la misma apertura que F4 de NATURPOESÍA I. La 38.1 bis avisa de que abrir siempre por complemento es otra plantilla. Salidas (sin cambiar cifras, citas ni nombres): S13 «Hasta natura se asusta en la tormenta del libro V: extimuit natura chaos (V, 634), «la naturaleza temió al caos»»; S21 «La palabra naturaleza falta en la «Vida retirada» de Fray Luis de León.» Con esas dos bajaría a 5 de 26 (19,2 %), bajo el 20 %; S19 («Natura es también, en las Églogas I y II de Garcilaso, lo que cada ser trae de nacimiento:») sería una tercera si hace falta.

**F3 · Lugares de verso: la valoración que pediste para Garcilaso y Fray Luis · 50, 56 y 50.7 · TEXTO y GLOSA.** Hechos de hoy: el cuerpo lleva 8 lugares de verso entre paréntesis (cinco de las *Geórgicas*, tres de la *Farsalia*) y 12 cifras en total; la glosa da los de Virgilio, Lucano y Fray Luis (21, 41-42 y 46-55; los comprobé: el poema tiene **85 versos en 17 estrofas de cinco**, y los tres lugares son exactos) y ninguno de Garcilaso. El texto de es.wikisource trae rótulos de interlocutor y no numera los versos; el borrador contó en él 423 y 1.908 versos frente a los 421 y 1.885 de las ediciones impresas (cifras del borrador, que no repetí hoy): no hay numeración fiable de Garcilaso en el entorno. Respuesta a «valora si hace falta»: **en el cuerpo no hace falta para ninguno de los dos** (la cita lleva el poema y la égloga, y es la unidad completa que el lector busca; la 50.7 y la 56 mandan el lugar exacto a la glosa); en la glosa, **Fray Luis ya lo trae y es correcto**; Garcilaso no puede traerlo sin una edición impresa o un facsímil (V5). Salidas: (a) dejar los lugares de verso del cuerpo (son el aparato de quien cita las *Geórgicas* y la *Farsalia*, como en NATURPOESÍA I; la 56 no los trata como año ni cifra de pegada); (b) quitarlos del cuerpo (la glosa ya trae I, 60-63; II, 9-12 y 20; X, 238-239; X, 295 y V, 634) y dejar el cuerpo sin cifras: la cita deja de ser localizable desde la frase sola. Propongo (a), con C2 y C3 aplicadas, y Garcilaso sin número hasta V5.

**F4 · Términos sin traducir y nombres sin identificar · 29 y 55.12 · TEXTO y GLOSA.** Cita: «como el siler, las retamas, el álamo y los sauzales» (S7); «una fontana que baja por él» (S22); «Deucalión lanzó las piedras» (S5); «En Lucano» (S10). Alcance: 4 términos. *Siler* es el nombre latino de una planta que el castellano no usa; la frase traduce las otras tres (*genistae*, *populus*, *salicta*) pero no esta: el lector no sabe qué es. *Fontana* es voz poética de *fuente* que el verso y la entradilla aclaran por el contexto («una fontana pura… corriendo»). Deucalión y Lucano son nombres que la prueba del lector general (55.12) puede dejar fuera de lo popular; la frontera es de Luis. Salidas: (a) *siler*: traducirlo en la frase («el siler, una mimbrera», si V2 lo confirma) o quitarlo de la lista (pierde un dato distinto de los cuatro); (b) *fontana*, Deucalión y Lucano: nivel 1 de ocho palabras o menos en las entradas (5), (1) y (2) (datos de memoria que habría que cotejar: V2, V7); (c) dejarlos. Si se queda *siler*, va en cursiva (M3).

**F5 · Entradas (3) y (4) · 18.6 y 23 · GLOSA.** Cita: «**Garcilaso de la Vega**: Égloga II.» (3) y «**Garcilaso de la Vega**: Natura en las Églogas I y II.» (4). Alcance: 2 entradas con la misma cabecera y el mismo asunto; anclas en [P5] y [P7], con [P6] (cuyas citas están en (3)) entre medias. La 18.6 funde las de anclas contiguas. Salidas: (a) dejarlas (cada una cubre un párrafo distinto: la (3) las citas de la *Égloga* II de [P5]-[P6] y la (4) las de [P7]); (b) fundirlas en una sola entrada con la llamada en [P7] y renumerar la (5) como (4): [P5]-[P6] quedan sin llamada, cubiertas por la misma entrada, como [P3] lo está por la (1); (c) cabecera propia en la (4) («Natura en las Églogas»). Es de forma; no propongo cuál.

**F6 · Grafías de las citas literales · 63.3 (b) y 63.5 · TEXTO y GLOSA.** Cita: «ésta» (S17 y entrada (3)), «apriesa» (S17 y (3)), «desta» (S14 y (3)) y «espresa» (3), todas del texto de es.wikisource de la *Égloga* II. Alcance: 4 grafías (la tilde diacrítica de *ésta*, que la ortografía vigente retira, y tres formas del castellano del siglo XVI). La 63.3 admite «la cita literal de un texto con ortografía antigua, con su fuente» y dice que «las excepciones todas constan en el Registro»; el Registro de 63.5 solo trae «Geroglífico». Las citas literales no se tocan (I.7.1); no propongo cambiar la norma: lo señalo como lo pide la I.1 (decide Luis si se registra el criterio general o cada grafía; es el mismo caso que F10 de NATURPOESÍA I).

**F7 · S16 · 13 y 46 · TEXTO.** Cita: «Más adelante la naturaleza es un taller con molde.» Alcance: 1 frase (9 palabras). El poema dice *obra*, *estampa* y *maestra*; «taller» y «molde» son la lectura de la pieza, dada como hecho, y el borrador decía que las lecturas «se declaran como lectura de UR en el cierre» (el cierre, S26, solo lee a Fray Luis). Es también la imagen del título de la sección y una candidata de la fila 53. Salidas: (a) dejarla (Luis la revisó: §343); (b) atarla al verso: «Más adelante la naturaleza tiene estampa y maestra.» (pierde la imagen). Decide Luis.

### 6.2 · Observaciones de alto nivel sin intervención recomendada

- **Una sola frase de UR y ninguna 'T'.** Es el formato V de Luis; la activación de UR de la fila 16 depende de S26 y del fonema. Sin intervención.
- **Ritmo.** 2 de 26 frases pasan de 40 palabras (7,7 %; canon p90 11,8 %) y 1 de 26 tiene 8 o menos (3,8 %; p10 del canon 8,2 %). Ninguna pasa de 58. Sin intervención.
- **Solape con NATURPOESÍA I.** Su S10 dice que los poetas de Virgilio a Lucano «usan poco natura» según un estudio; esta pieza muestra *natura* legislando, creando y mandando en esos dos. No se contradicen («poco» es relativo a Lucrecio). Para quien quiera cifras: en The Latin Library hoy cuento *natura* en 5 versos de las *Geórgicas* y 26 de la *Farsalia* (7 y 29 con cualquier forma de *natur-*); la nota 343 dice 6 y 33. La pieza no da cifras: sin efecto en el libro.
- **Las lecturas de la pieza y sus hablantes.** La *Égloga* II comprobada hoy: «¡Oh natura, cuán pocas obras cojas…!» lo dice Salicio, «una obra sola quiso la natura…» Albanio (ante Camila dormida), «bien de natura o de fortuna sea» y «que volvió el alma a su naturaleza» Nemoroso (según los rótulos de interlocutor de es.wikisource). La pieza no atribuye ninguno a un personaje: se queda así (el borrador lo daba como pendiente).
- **Lo que queda para NATURPOESÍA III** (Curtius y Lakoff; C.5; Machado, sin *natura* ni *naturaleza* en *Soledades*): el borrador y la nota 343 lo dejan para esa pieza. La *Égloga* III, abierta hoy, no contiene *natur-* (por eso C8 limita «En Garcilaso» a las Églogas I y II).
- **Las entradas (1) y (2) repiten los versos del cuerpo con su lugar:** es el apoyo de las citas (regla de cotejo de Luis) y su dato nuevo es el lugar y la edición; sin intervención.

### 6.3 · Hallazgos orgánicos sin texto plano

Ninguno. Todos los orgánicos tienen «antes» exacto en el apartado 9.

### 6.4 · Verificar contra fuente (no se dan por falsos; Claude los cierra con los textos cuando estén en el entorno)

- **V1 · Traducciones del latín (10).** Las de la pieza no se cotejaron con una traducción publicada (Reservas del borrador). La gramática de *flumina late curva tenent* (C3) y de *non prodidit ulli* (C5) se resuelve con el propio verso; *continuo* («desde el principio») y *discurrere* («corriera») son lecturas posibles que una traducción publicada confirmaría o matizaría. **Verificar contra una edición bilingüe.**
- **V2 · *Siler* (y *retamas*, *álamo*, *sauzales*).** Lo que el latín nombra *siler*, *lentae genistae*, *populus* y *salicta* (II, 12-13) y su equivalente castellano no se pudo comprobar en Lewis y Short ni en el DLE. **Verificar.**
- **V3 · *Estampa* como «molde» y «la maestra» como oficio de copias** (S16-S17). Se apoya en un comentario de la égloga que no está en el entorno; el texto solo dice *obra*, *estampa* y *maestra*. **Verificar contra una edición comentada.**
- **V4 · Reparto de los «cuál» de la *Égloga* I** (C8, C12): «las aves y animales y la gente: cuál… volando; cuál… paciendo; cuál… va de nuevo al oficio». La sintaxis de la estrofa lo da por sí sola; una edición comentada lo confirmaría. **Verificar.**
- **V5 · Garcilaso, numeración de versos** (borrador, Reservas): el texto de es.wikisource no da numeración fiable; hace falta una edición impresa o un facsímil.
- **V6 · «Vida retirada», testimonio** (borrador, Reservas): la edición de es.wikisource no dice de qué testimonio procede; 85 versos en 17 estrofas contados hoy.
- **V7 · DLE:** *fontana*, *artífice*, *estampa*, *siler*, *sauzales* y las cuatro acepciones de *verdura* que cita NATURETIMOLOGÍA IV (el DLE no responde en este entorno; los datos de *verdura* son los de esa pieza, de segunda mano).
- **V8 · *Roman de Silence*:** los datos (hacia 675 AP, Heldris de Cornuälle, «una especie de panadera», «más de mil moldes») son los de la entrada (7) de NATURPOESÍA I, que los toma de Gómez-Chacón (2023), no abierto (V3 del informe de esa pieza).
- **V9 · *Caput* como «nacimiento de un río»:** Lewis y Short no se pudo abrir; el sentido lo confirma el propio pasaje (X, 297-298: *maluit ortus mirari quam nosse tuos*).
- **V10 · Numeración de Lucano:** la de The Latin Library es coherente consigo misma (marcas cada cinco versos; X, 122a es una línea interpolada marcada «<stat mensas onerans…>» que no cuenta); no la cotejé con una edición impresa.

### 6.5 · Categoría «sin incumplimientos sustanciales»

No aplica: hay incumplimientos que requieren decisión (6.1) y 13 correcciones propuestas (apartado 9). Las filas C de la matriz son las que cumplen.

### 6.6 · Tabla Margarita

Sin críticas externas pendientes. La pieza no ha pasado por la lectura de ocho lectores ni por Perplexity; la revisión de Luis del 18/12 («Revisado y ok»: §343) no es una crítica con hallazgos. El ledger de `analisis-editorial.md` no recibe fila nueva.

## 7 · Cotejo cuerpo-glosa (tarea propia de esta pieza)

### 7.1 · Método y resultado

Para cada afirmación factual y cada cita del cuerpo se buscó su respaldo en la entrada de su llamada {n} y, si no está, en las demás y en la fuente. El cuerpo no puede afirmar más que la entrada o la fuente, y toda cita entrecomillada del cuerpo ha de figurar en alguna entrada. **Todas las citas y los lugares de verso se comprobaron además contra el texto de la fuente**, que el entorno permite abrir: The Latin Library (Virgilio, *Geórgicas* I y II; Lucano, *Farsalia* V y X) y es.wikisource.org (Garcilaso, *Égloga* I y II; Fray Luis, «Vida retirada»); los programas de comprobación y sus salidas están en `/tmp/ur-trabajo/ultra17/POESIA_II/` (`verify_quotes.py` y `verify_latin.txt` para el latín; `verify_es.py` y `verify_es.txt` para el castellano). Para el latín se normalizaron mayúsculas, *u/v* y *j/i* (la edición de The Latin Library escribe *u* por *v*; la pieza escribe *v* y lo dice en la entrada (1)); para el castellano, mayúsculas, signos y apóstrofos.

**Resultado:** 30 filas: **15 «sí», 13 parciales, 1 «no» y 1 lectura de la pieza**. De las **22 citas entrecomilladas** del cuerpo, **10 son traducciones de la propia pieza** del latín (van junto al original en cursiva: no se piden en la entrada), **1 es un título** («Vida retirada») y **11 son citas de textos ajenos**: **10 figuran en una entrada** y **1 («más de mil moldes») no figura en ninguna** (C11 la añade a la (3)). **Las 8 citas latinas del cuerpo y las 10 castellanas de Garcilaso y Fray Luis coinciden letra por letra con la fuente.** Lugares de verso del cuerpo: **6 de 8 coinciden** (I, 60-61; II, 9; II, 20; X, 238-239; X, 295; V, 634) y **2 se desplazan** (I, 62-63 → I, 63: C2; II, 10-12 → II, 11-12: C3); los de la glosa (I, 60-63; II, 9-12 y 20; X, 238-239; X, 295; V, 634; vv. 21, 41-42 y 46-55 de Fray Luis) **coinciden todos**. Las llamadas y las entradas son 5 y 5, en el mismo orden y sin huérfanas; [P3] y [P6] no llevan llamada (las cubren (1) y (3)). **Lo más grave:** cinco frases dicen más que su verso (K02, K07, K19, K22, K11) y dos traducciones se apartan de la gramática latina (K08, K11).

### 7.2 · Tabla de cotejo

| K | Frase | Afirmación o cita del cuerpo | Entrada | Resultado | Comprobación y cierre |
|---|---|---|---|---|---|
| K01 | S1 | NATURPOESÍA I «siguió la palabra natura de los poetas latinos a los vascos» | — | SÍ | coincide con la entradilla de NATURPOESÍA I («de Lucrecio a los poetas vascos del siglo XX») |
| K02 | S2 | Virgilio y Lucano, «donde natura ordena el agua» | (1), (2) | PARCIAL | en Lucano sí (X, 238-239: el Nilo); en las *Geórgicas*, natura impone leyes (I, 60-61) y crea árboles (II, 9-20) y el agua no es su objeto: C1 |
| K03 | S2 | Garcilaso: natura «es una artífice con molde» | (3) | SÍ | «¡Oh natura, cuán pocas obras cojas / en el mundo son hechas por tu mano!»; «la estampa», «la maestra» (lectura de la pieza: F7) |
| K04 | S2 | Fray Luis escribe el campo, el río y la fontana y deja fuera la palabra | (5) | SÍ | vv. 21, 41-42 y 46-55; 0 *natur-* en los 85 versos (comprobado) |
| K05 | S3-S4 | Virgilio hace legislar a natura: *continuo has leges… imposuit natura locis* (I, 60-61) | (1) | SÍ | The Latin Library: I, 60-61 coincide con la cita; la traducción de la pieza es la del latín |
| K06 | S5 | *unde homines nati, durum genus* (I, 62-63); Deucalión lanzó las piedras | (1) | PARCIAL | la entrada da «I, 60-63» bien; el verso citado es el I, 63 (el 62 es el de Deucalión): C2 |
| K07 | S6 | *principio arboribus varia est natura creandis* (II, 9); «abre el catálogo de los árboles» | (1) | PARCIAL | II, 9 coincide; el pasaje II, 9-20 cataloga modos de nacer, no árboles: C4 |
| K08 | S7 | *sponte sua veniunt camposque et flumina late / curva tenent* (II, 10-12); «campos y ríos de amplias curvas»; siler, retamas, álamo y sauzales | (1) | PARCIAL | el lugar es II, 11-12 y *late* va con *tenent*: C3; las cuatro plantas son *siler*, *genistae*, *populus* y *salicta* de II, 12-13 (fuente: sí; entrada: la cita de la (1) llega hasta *curva tenent*) |
| K09 | S8-S9 | semilla, raíz y laurel de Parnaso (II, 14-19); *hos natura modos primum dedit* (II, 20) | (1) | SÍ | comprobados en The Latin Library; la (1) nombra el pasaje y trae II, 9-12 y 20 |
| K10 | S10 | *sic iussit natura parens discurrere Nilum, / sic opus est mundo* (X, 238-239) | (2) | SÍ | The Latin Library: X, 238-239 coincide; «natura parens, naturaleza madre» es la traducción del latín |
| K11 | S11 | *arcanum natura caput non prodidit ulli* (X, 295); «guardó su origen»; «guardó oculta, para todos, la cabeza del río» | (2) | PARCIAL | X, 295 coincide; *non prodidit ulli* es «no reveló a nadie» y «su» no dice de quién: C5 |
| K12 | S12 | *caput* es «cabeza» y es también el nacimiento de un río | — | PARCIAL | sin entrada; lo confirma el propio pasaje (X, 297-298: *maluit ortus mirari quam nosse tuos*); Lewis y Short, sin acceso: V9 |
| K13 | S13 | *extimuit natura chaos* (V, 634), en la tormenta del libro V | (2) | SÍ | The Latin Library: V, 634 coincide y los versos vecinos (V, 628-637) son los de la tormenta |
| K14 | S14 | la *Égloga* II empieza por el agua: «En medio del invierno…» | (3) | SÍ | tres primeros versos exactos |
| K15 | S15 | «¡Oh natura, cuán pocas obras cojas / en el mundo son hechas por tu mano!»: natura aparece pronto como una artífice a quien se habla | (3) | SÍ | cita exacta (la dice Salicio); «pronto»: línea 87 de 2.051 del texto extraído; C6 cambia «aparece» |
| K16 | S16 | «la naturaleza es un taller con molde» | (3) | LECTURA | no consta en la entrada ni en el verso (*obra*, *estampa*, *maestra*): F7; V3 |
| K17 | S17 | «una obra sola quiso la natura / hacer como ésta, y rompió luego apriesa / la estampa do fue hecha tal figura»; «la maestra»; la mujer dormida | (3) | SÍ | citas exactas; la mujer es Camila, dormida, que ve Albanio |
| K18 | S18 | la imagen de la panadera con «más de mil moldes» del *Roman de Silence* | (3) | PARCIAL | la entrada remite a la (7) de NATURPOESÍA I (que dice «una especie de panadera»); la cita no está en ninguna entrada de esta pieza: C7 y C11 |
| K19 | S19 | «la inclinación del ave en la *Égloga* I, «do su natura o menester le inclina»» | (4) | NO | el verso es del tercer «cuál»: «va de nuevo al oficio, / y al usado ejercicio / do su natura o menester le inclina»; el ave es el primero: C8 y C12 (V4) |
| K20 | S19 | el alma que «volvió […] a su naturaleza» (*Égloga* II) | (4) | PARCIAL | la cita de la entrada es «que volvió el alma a su naturaleza»; el sujeto de «volvió» es «el sabio viejo»: C8 y C13 |
| K21 | S19 | «En Garcilaso natura es también lo que cada ser trae de nacimiento» | (4) | PARCIAL | los versos son de las Églogas I y II; la III (abierta hoy) no tiene *natur-*; los sonetos, canciones y la epístola no se abrieron: C8 |
| K22 | S20 | los bienes «de natura o de fortuna» son natura | (4) | PARCIAL | «bien de natura o de fortuna sea» (Nemoroso): natura y fortuna son dos orígenes: C9 |
| K23 | S20 | la astucia con que dotó a las aves y a los animales, que al fin vence la del cazador | (4) | SÍ | «A ningún ave o animal natura / dotó de tanta astucia que no fuese / vencido al fin de nuestra astucia pura» (Albanio) |
| K24 | S21 | en la «Vida retirada» la palabra naturaleza falta | (5) | SÍ | 0 *natur-* en los 85 versos de es.wikisource |
| K25 | S22 | campo, monte y río (v. 21); huerto «del monte en la ladera» (vv. 41-42); la fontana que baja por él | (5) | SÍ | exactos |
| K26 | S23 | «una fontana pura / hasta llegar corriendo se apresura. / Y luego sosegada…» | (5) | SÍ | vv. 49-55 exactos |
| K27 | S24 | «el agua del poema hace lo que la palabra verdura nombra: viste el suelo» | — | PARCIAL | ninguna entrada trae qué nombra *verdura*; NATURETIMOLOGÍA IV da hortaliza, color verde y follaje: F1 |
| K28 | S25 | NATURETIMOLOGÍA IV «sigue verdura en el diccionario como la cualidad de lo verde» | — | PARCIAL | coincide con «el sufijo, sobre adjetivos, nombra la cualidad de lo verde» de esa pieza; sin entrada propia: F1 |
| K29 | S25 | Fray Luis pone la verdura «como el resultado del paso de la fontana por el huerto» | (5) | SÍ | vv. 51-55: «el suelo de pasada / de verdura vistiendo» |
| K30 | S26 | UR lee el agua que viste el suelo de verdura «dicha con otras palabras: río, fontana, huerto» | (5) | PARCIAL | río y fontana son agua en el poema; el huerto es el lugar plantado: C10 |

### 7.3 · Aritmética interna y numeración

- **Numeración:** 5 llamadas y 5 entradas, en orden y sin huérfanas; las 5 llamadas van antes del signo. [P3] (*Geórgicas* II) y [P6] (la estampa) no llevan llamada; las cubren la (1) y la (3).
- **Fechas y cifras:** 85 versos en 17 estrofas de cinco = 85 (comprobado); la entrada (1) da «I, 60-63» (4 versos: 60, 61, 62 y 63) y «II, 9-12 y 20»; los lugares de la (5) (21, 41-42, 46-55) coinciden con el poema. Ningún año, ninguna fecha, ningún dato vivo ni «hoy».
- **Contradicción interna:** «Impuso» (S4) y «Rigen» (S5) conviven en la misma secuencia con sentido distinto (el acto mítico y su vigencia); no es contradicción.

## 8 · Fechas en el cuerpo (a. C., d. C., BP, «siglo» y fechas sin AP)

Regla de Luis (notas 300-301 y 338): fechas históricas en AP hasta 1849; de 1850 en adelante, calendario; no dentro de citas, vidas de autores ni títulos.

| Dónde | Fecha | Estado |
|---|---|---|
| Cuerpo | ninguna | cumple: 0 fechas, 0 años, 0 siglos |
| Glosa | ninguna | cumple: 0 fechas ni años (C11 añade «hacia 675 AP», que es la forma de la regla) |

Recuento: **0 «a. C.», 0 «d. C.», 0 «BP», 0 «AP» en el cuerpo; 0 fechas históricas sin AP**. Sin «hace X años» ni «hoy»: la regla de la 50.8 se cumple. **Virgilio, Lucano, Garcilaso y Fray Luis no llevan fecha ni siglo en el cuerpo**: es una elección del borrador y no incumple ninguna norma (la prueba del lector general de la 55.12 los trata en F4).

## 9 · Correcciones propuestas (antes/después)

Cada «antes» es un fragmento de `/tmp/ur-trabajo/ultra/pieza_POESIA_II_v19.txt` copiado literalmente y **único** en ese archivo (comprobado por programa: `corr.py`), con las llamadas `{n}` donde las hay. Ninguna corrección cruza un salto de párrafo ni parte un párrafo, así que no se usa «¶». Lo que cambia, en negrita; las cursivas se marcan aparte en 9.2 (M1-M4) y se aplican después de las correcciones (el orden en HTML es cursiva en texto plano, entidades, marcado `ur` rojo). **Todas las correcciones de GLOSA van sobre el texto gris (nivel 2) de su entrada, nunca sobre «(n)» ni sobre la cabecera** (nota 334): C11-C13. Se redactan en afirmativo: ninguna sustituye una muletilla por otra negación. **Comprobado sobre una copia del archivo** (`pieza_POESIA_II_corregida.txt`) con las 13 aplicadas en orden: 9 párrafos con 111 palabras como máximo y frases de 52 como máximo (el formato V se mantiene: 150 y 58); las 5 llamadas y las 5 entradas siguen en orden; 0 «aparece»; 0 «pestaña»; solo queda una frase con tres o más «y» (S7).

**Ninguna cambia el latín ni el castellano citados ni los nombres.** Cambian cifras o traducciones de la pieza solo donde la fuente dice otra cosa: C2 (verso I, 62-63 → I, 63), C3 (II, 10-12 → II, 11-12 y la traducción de *late curva tenent*), C5 (la traducción de *non prodidit ulli*) y C8 (a quién se atribuye un verso). C9 y C10 corrigen el sentido de dos frases con las palabras del propio verso; C1, C4, C6 y C7 son de forma o de alcance; C11-C13 añaden a la glosa solo datos que el cuerpo ya da y que están en la fuente abierta hoy o en NATURPOESÍA I (C11).

### 9.1 · Lote C: sustituciones exactas en texto plano

**C1 · TEXTO · XXV y regla de redacción de NAT de Luis (las frases no narran el recorrido del texto ni nombran la «pestaña»; §351: «la entradilla no dice «esta pestaña»»), 38.1 bis y 4 · vía O**

- Texto exacto a buscar (único en el archivo): `Esta pestaña vuelve a Virgilio y a Lucano, donde natura ordena el agua, y pasa a Garcilaso, para quien es una artífice con molde, y a Fray Luis, que escribe el campo, el río y la fontana y deja fuera la palabra.`
- Antes: **Esta pestaña vuelve a Virgilio y a Lucano, donde natura ordena el agua, y pasa a Garcilaso, para quien es una artífice con molde, y a Fray Luis, que escribe** el campo, el río **y** la fontana **y deja fuera la palabra.**
- Después: **Natura legisla en Virgilio, manda sobre el Nilo en Lucano y es una artífice con molde en Garcilaso; Fray Luis escribe** el campo, el río **y** la fontana**, sin la palabra.**
- Motivo: S2: nombra la «pestaña» y narra el recorrido («vuelve a… y pasa a…»), lo que Luis retiró de la entradilla de NATURCIENCIA III al pasarla (§351) y de la de NATURPOESÍA I (F1 de su Ultra, aplicado el 18/12). Además, «donde natura ordena el agua» dice de Virgilio lo que solo hace Lucano: en las *Geórgicas* natura impone leyes (I, 60-61) y crea árboles (II, 9-20), y el agua no es su objeto (K02). El «después» pone el hecho de cada autor con el verbo que el pasaje trae (*imposuit*, *iussit*, *artífice*/*estampa*/*maestra*, falta) y es el mismo contenido que el organigrama da para esta pieza («donde natura legisla, crea los árboles y manda correr al Nilo»). Baja de cinco «y» a dos (Norma 4). Conserva la carga: la palabra *natura* como sujeto que ordena, la artífice con molde y la palabra que falta. S1 («NATURPOESÍA I siguió…») se queda: otras piezas de NAT citan a sus hermanas por el nombre (NATURFILOSOFÍA IV, NATURPREHISTORIA).

**C2 · TEXTO · cotejo con la fuente (el lugar de verso es el del texto citado) · 18.5 · vía O**

- Texto exacto a buscar (único en el archivo): `unde homines nati, durum genus (I, 62-63)`
- Antes: unde homines nati, durum genus (I, **62-63**)
- Después: unde homines nati, durum genus (I, **63**)
- Motivo: S5: *unde homines nati, durum genus* es el comienzo del verso I, 63 de The Latin Library (el verso 62 es *Deucalion uacuum lapides iactauit in orbem*). La frase de la pieza sí habla de Deucalión (62), pero el lugar acompaña al latín citado. La entrada (1) da bien «I, 60-63». Dato con una sola respuesta verificable; cambia una cifra por la que dice la fuente.

**C3 · TEXTO · cotejo con la fuente (lugar de verso y traducción) · 18.5 · vía O**

- Texto exacto a buscar (único en el archivo): `ocupan «campos y ríos de amplias curvas» —sponte sua veniunt camposque et flumina late / curva tenent (II, 10-12)—`
- Antes: ocupan «**campos y ríos de amplias curvas**» —sponte sua veniunt camposque et flumina late / curva tenent (II, **10-12**)—
- Después: ocupan «**ampliamente campos y ríos sinuosos**» —sponte sua veniunt camposque et flumina late / curva tenent (II, **11-12**)—
- Motivo: S7: (a) el lugar: *sponte sua veniunt camposque et flumina late* es el verso II, 11 y *curva tenent* el comienzo de II, 12; el verso 10 (*namque aliae nullis hominum cogentibus ipsae*) no está en la cita (comprobado en The Latin Library). (b) la traducción: en *flumina late curva tenent* el adjetivo *curva* (neutro plural) concuerda con *flumina* («ríos sinuosos») y el adverbio *late* («ampliamente») va con *tenent* («ocupan»); «de amplias curvas» pasa *late* a *curva*. Una sola lectura gramatical posible del hipérbaton; verificar contra una traducción publicada (V1).

**C4 · TEXTO · cotejo con la fuente y 18.5 (el cuerpo no afirma más que la fuente) · vía O**

- Texto exacto a buscar (único en el archivo): `En el libro II la palabra abre el catálogo de los árboles:`
- Antes: En el libro II la palabra abre el catálogo de **los árboles**:
- Después: En el libro II la palabra abre el catálogo de **los modos de nacer de los árboles**:
- Motivo: S6: el pasaje II, 9-20 no cataloga árboles sino maneras de nacer (por sí solos, de semilla, de raíz) y se cierra con *hos natura modos primum dedit* (II, 20), que la pieza cita en S9. Los árboles solo salen como ejemplos (siler, retama, álamo, sauce, laurel). El «después» usa la palabra *modos* del propio verso y enlaza S6 con S9.

**C5 · TEXTO · cotejo con la fuente (traducción y antecedente de «su»), 47 y pasada de sentido; coherencia «libro» / «canto» · vía O**

- Texto exacto a buscar (único en el archivo): `El mismo canto dice que guardó su origen: arcanum natura caput non prodidit ulli (X, 295), «la naturaleza guardó oculta, para todos, la cabeza del río».`
- Antes: El mismo **canto** dice que **guardó su origen**: arcanum natura caput non prodidit ulli (X, 295), «la naturaleza **guardó oculta, para todos,** la cabeza del río».
- Después: El mismo **libro** dice que **natura guardó el origen del Nilo**: arcanum natura caput non prodidit ulli (X, 295), «la naturaleza **no reveló a nadie** la **cabeza oculta del** río».
- Motivo: S11: (a) «guardó su origen» no dice de quién: tras «natura… manda sobre el Nilo», «su» puede leerse como el origen de natura; el antecedente es el Nilo. (b) *non prodidit ulli* es «no reveló a nadie» (*prodo*, «dar a conocer»); «guardó oculta, para todos» puede leerse «guardó oculta en beneficio de todos». (c) el resto de la pieza dice «libro II» y «libro V» (S6, S13); «canto» aparece solo aquí. Las cifras y el latín, iguales. Verificar la traducción contra una publicada (V1).

**C6 · TEXTO · 3 («aparece») · vía A**

- Texto exacto a buscar (único en el archivo): `Natura aparece pronto como una artífice a quien se habla:`
- Antes: Natura **aparece pronto como** una artífice a quien se habla:
- Después: Natura **es pronto** una artífice a quien se habla:
- Motivo: S15: «aparece como» es la muletilla de presencia estática de la Norma 3 (la herramienta lo marca ALARMA: 1 caso); «ser» es el verbo más sencillo de la lista de la norma. «Pronto» se mantiene: el verso está al comienzo de la égloga (es.wikisource: línea 87 de 2.051 del texto extraído de la página, menos del 5 %). Sin cambiar cifras, citas ni nombres.

**C7 · TEXTO · cotejo cuerpo-entrada (3) y NATURPOESÍA I (7), 18.5 (el cuerpo no afirma más que su fuente) · vía A**

- Texto exacto a buscar (único en el archivo): `Es la imagen de la panadera con «más de mil moldes» del Roman de Silence que recoge NATURPOESÍA I.`
- Antes: Es la imagen de **la panadera** con «más de mil moldes» del Roman de Silence que recoge NATURPOESÍA I.
- Después: Es la imagen de **«una especie de panadera»** con «más de mil moldes» del Roman de Silence que recoge NATURPOESÍA I.
- Motivo: S18: la entrada (7) de NATURPOESÍA I (de donde sale la imagen) dice «una especie de panadera», y su Ultra ya corrigió el mismo exceso (C5 del informe del 18/12). Misma imagen, mismas cifras. La cita y su fuente pasan a la entrada (3) con C11.

**C8 · TEXTO · cotejo con la fuente (a quién se atribuye el verso; alcance de «En Garcilaso»), 18.5 y 47 · vía O**

- Texto exacto a buscar (único en el archivo): `En Garcilaso natura es también lo que cada ser trae de nacimiento: la inclinación del ave en la Égloga I, «do su natura o menester le inclina», y el alma que «volvió [...] a su naturaleza» en la Égloga II.`
- Antes: **En Garcilaso** natura es también lo que cada ser trae de nacimiento: la inclinación **del ave** en la Égloga I, «do su natura o menester le inclina», y el alma que «volvió [...] a su naturaleza» en la Égloga II.
- Después: **En las Églogas I y II de Garcilaso** natura es también lo que cada ser trae de nacimiento: la inclinación **de quien vuelve al oficio** en la Égloga I, «do su natura o menester le inclina», y el alma que **el sabio viejo** «volvió [...] a su naturaleza» en la Égloga II.
- Motivo: S19, tres puntos contra es.wikisource: (a) en la Égloga I el sol despierta «las aves y animales y la gente», y los tres «cuál» siguientes los reparten: «cuál por el aire claro va volando» (aves), «cuál… paciendo va segura y libremente» (animales) y «cuál con el sol presente, / va de nuevo al oficio, / y al usado ejercicio / do su natura o menester le inclina» (la gente); el verso citado no es del ave (V4: edición comentada). (b) en la Égloga II «volvió» es transitivo y su sujeto es «el sabio viejo» («Así curó mi mal… el sabio viejo… / que volvió el alma a su naturaleza»); con «el alma que «volvió […]»» el alma parece el sujeto, y la elipsis de «el alma» lo oculta. (c) «En Garcilaso» abarca la obra entera y la pieza solo abre las Églogas I y II (la Égloga III, abierta hoy, no contiene *natur-*; los sonetos, canciones y la epístola no se abrieron). Las citas, iguales. La glosa recibe los versos que faltan en C12 y C13.

**C9 · TEXTO · cotejo con la fuente (sentido: los bienes «de fortuna» no son natura) y pasada de sentido · vía O**

- Texto exacto a buscar (único en el archivo): `También son natura los bienes «de natura o de fortuna» y la astucia con que dotó a las aves y a los animales, que al fin vence la del cazador{4}.`
- Antes: También son natura los bienes **«de natura o de fortuna»** y la astucia con que dotó a las aves y a los animales, que al fin vence la del cazador{4}.
- Después: También son natura los bienes **«de natura», frente a los «de fortuna»,** y la astucia con que dotó a las aves y a los animales, que al fin vence la del cazador{4}.
- Motivo: S20: el verso (*Égloga II*) es «virtud, linaje, haber y todo cuanto / bien de natura o de fortuna sea»: natura y fortuna son dos orígenes de los bienes, y la frase de la pieza hace natura también los «de fortuna». El «después» los separa con las mismas palabras de la entrada (4). Mismas citas y mismos nombres.

**C10 · TEXTO · pasada de sentido, XXIII (la enumeración que repite lo ya narrado) y cotejo con el poema · vía O**

- Texto exacto a buscar (único en el archivo): `dicha con otras palabras: río, fontana, huerto.`
- Antes: dicha con otras palabras: río**, fontana, huerto**.
- Después: dicha con otras palabras: río **y fontana**.
- Motivo: S26: en el poema el agua es el río («¡Oh campo, oh monte, oh río!») y la fontana; el huerto es el lugar plantado «por mi mano» donde la fontana viste el suelo, no una palabra que diga agua. La lista repite además lo que S22 ya enumeró (campo, monte, río, huerto, fontana). Es la única frase de UR de la pieza: si Luis prefiere cortar la cláusula entera («UR lee en esos versos el agua que viste el suelo de verdura»), es F1 (6.1).

**C11 · GLOSA · 18.2 y 55.12 (una remisión a otra pieza no es entrada; cada pieza se sostiene sola) y cotejo cuerpo-glosa (la cita «más de mil moldes» del cuerpo no está en ninguna entrada) · vía O**

- Texto exacto a buscar (único en el archivo): `Roman de Silence: véase la entrada (7) de NATURPOESÍA I.`
- Antes: Roman de Silence: **véase la entrada (7) de NATURPOESÍA I.**
- Después: Roman de Silence **(hacia 675 AP; Heldris de Cornuälle): la Naturaleza, «una especie de panadera» con «más de mil moldes», según Gómez-Chacón (2023).**
- Motivo: Entrada (3), trozo gris: S18 cita «más de mil moldes» y la entrada solo remite a otra pieza. Los datos son los de la entrada (7) de NATURPOESÍA I (hacia 675 AP, Heldris de Cornuälle, «una especie de panadera», «más de mil moldes»); la fuente es la de allí (Gómez-Chacón, 2023: segunda mano para esta pieza, V8). Con ello el *Roman de Silence* queda identificado (nivel 1, 55.12) y la cita, en una entrada.

**C12 · GLOSA · cotejo cuerpo-glosa (S19 dice «quien vuelve al oficio» y la cita de la entrada empieza después) y 18.5 · vía O**

- Texto exacto a buscar (único en el archivo): `Égloga I: «y al usado ejercicio / do su natura o menester le inclina»;`
- Antes: Égloga I: «y al usado ejercicio / do su natura o menester le inclina»;
- Después: Égloga I: «**va de nuevo al oficio, /** y al usado ejercicio / do su natura o menester le inclina»;
- Motivo: Entrada (4), trozo gris: con C8, S19 habla de «quien vuelve al oficio»; el verso «va de nuevo al oficio» es el anterior al de la cita (es.wikisource, Égloga I) y la entrada lo omite. La ampliación solo añade un verso; la cita original queda dentro.

**C13 · GLOSA · cotejo cuerpo-glosa (el sujeto de «volvió» no está en la cita) y 18.5 · vía O**

- Texto exacto a buscar (único en el archivo): `«que volvió el alma a su naturaleza»;`
- Antes: «que volvió el alma a su naturaleza»;
- Después: «**el sabio viejo, como t’he contado, /** que volvió el alma a su naturaleza»;
- Motivo: Entrada (4), trozo gris: con C8, S19 pone «el sabio viejo» como sujeto de «volvió»; la cita de la entrada empieza en «que volvió» y no lo trae. Los versos son los de es.wikisource (Égloga II; la edición usa el apóstrofo tipográfico de «t’he»).

### 9.2 · Marcado en cursiva (Normas 16 y 63.2; requiere HTML, no es texto plano)

Las cursivas que el HTML lleva en la pieza (el latín de las citas y de las entradas, los títulos *Geórgicas*, *Farsalia*, *Égloga* I y *Égloga* II, *Roman de Silence*, *Georg.*) son coherentes en el cuerpo y en las cinco entradas. Faltan estas:

| Id | TEXTO o GLOSA | Dónde | Texto que pasa a cursiva |
|---|---|---|---|
| M1 | TEXTO | S12 [P4] | «**Caput** es «cabeza»» (la palabra latina citada como palabra; *natura parens* de S10 ya va en cursiva) |
| M2 | GLOSA | (4) | «Natura en las **Églogas** I y II» (título de obra en la cabecera; tras C8, también «En las **Églogas** I y II de Garcilaso» en S19) |
| M3 | TEXTO | S7 [P3] | «el **siler**» (nombre latino de una planta: Norma 16), solo si se queda en la lista (F4) |
| M4 | GLOSA | (1) | «**namque aliae nullis hominum cogentibus ipsae**» (el único verso latino de la entrada sin cursiva; los demás sí la llevan) |
| M5 | TEXTO y GLOSA | todas | las palabras españolas citadas como palabra (*natura*, *naturaleza*, *verdura*, *fontana*, *artífice*) van sin cursiva y, en S2 y S24, sin comillas; no propongo nada (la Norma 16 no las lista y la casa lo hace de las dos maneras: M8 de NATURPOESÍA I) |

UR concepto nunca va en cursiva: S26 va en redonda con el rojo (cumple). *Libro II*, *libro V* y *libro X* (partes de obras) van en redonda.

## 10 · Estado frente a las decisiones de Luis (§330-§353 y la regla de redacción de NAT)

| Decisión de Luis | Estado en el texto de hoy |
|---|---|
| Regla de redacción de NAT (08/12): todo en afirmativo; sin «lectura mía» ni «traducción mía/propia»; sin notas de proceso en el cuerpo ni en la glosa | Cuerpo: 0 «mía», 0 «traducción mía», 0 notas de proceso. Glosa: 0 «propia»; «Texto latino de The Latin Library» nombra la fuente y «la numeración de los versos es la de esa edición, y la grafía u y v está unificada en la cita» dice la naturaleza de la cita (IV.2.2): se queda |
| Fechas históricas en AP hasta 1849; calendario desde 1850 | Cumplido (apartado 8: la pieza no lleva fechas; C11 añade «hacia 675 AP») |
| Términos definidos en la primera entrada de glosa donde aparecen | Faltan: *Roman de Silence* (C11) y, a decidir, *siler*, *fontana*, Deucalión y Lucano (F4); los latinos se traducen en la frase |
| Una sola frase de encuadre de UR por pieza como máximo; «el libro» como sujeto pasa a UR | Cumplido: S26 es la única; 0 «el libro» como sujeto de UR |
| «Ninguna acepción nombra el agua» y su familia en afirmativo | N/A: la pieza no la usa («la palabra naturaleza falta», «deja fuera la palabra» son afirmativos) |
| Párrafos de 150 palabras o menos y frases de 58 o menos | Cumplido: máximo 107 ([P3]) y 42 (S2) |
| La 'T' siempre entre comillas simples | N/A: 0 apariciones |
| Las frases no narran el recorrido del texto ni nombran la «pestaña» | **No cumplido** en S2 (C1); Luis lo retiró de NATURPOESÍA I (F1, 18/12) y de NATURCIENCIA III (§351) |
| Lo que Luis comenta en el chat guía criterio pero no va al libro | Cumplido: nada del mosaico, los discos o Flickr (nota 344) está en la pieza |
| Una corrección de glosa que empiece por «(n)» o cruce la cabecera se da solo sobre el trozo gris | Aplicado en C11-C13 |
| §343: «Revisado y ok»; NATURPOESÍA II después de la I; una sola frase de UR; 5 llamadas y 5 entradas | Cumplido en estructura; la entradilla repite «Esta pestaña vuelve a Virgilio y a Lucano» (C1) |
| Reservas del borrador (no van al libro) | Hoy: **numeración de Virgilio y Lucano** comprobada (6 de 8 lugares del cuerpo coinciden; C2 y C3 corrigen los otros dos); **atribución de hablante** de «¡Oh natura…!» resuelta por los rótulos de es.wikisource (Salicio; la pieza no atribuye ninguno); **traducciones del latín** sin cotejar con una publicada (V1); **Garcilaso sin número de verso** (F3, V5); **«cojas»**: se cita sin interpretar (se queda); **Fray Luis, testimonio** (V6); **Machado, Curtius, Lakoff y C.5**: NATURPOESÍA III, por abrir |
| La hoja del Ultra «solo cuando Luis lo ordene» (borrador, Reservas) | Ordenada en esta tanda |

## 11 · Recuento final (II.7)

- Matriz: **112 filas**: **C 68, H 23, N 9, O 7 (4, 28, 53, 66, 85, 102, 111), D 3 (57, 92, 105), NM 2 (78, 106)**.
- 18 análisis: C 3 (9, 13, 14), H 9 (1, 2, 3, 4, 5, 8, 16, 17, 18), O 5 (6, 7, 10, 11, 12), N 1 (15).
- Correcciones del lote C: **13** (10 de TEXTO: C1-C10; 3 de GLOSA: C11-C13; 2 de vía A y 11 de vía O); más 4 marcas de cursiva (M1-M4; M5 sin propuesta).
- Fricciones abiertas: **7** (F1-F7). Puntos «verificar contra fuente»: **10** (V1-V10).
- **Cotejo cuerpo-glosa: 30 filas (15 «sí», 13 parciales, 1 «no», 1 lectura de la pieza)**; de las 22 citas entrecomilladas del cuerpo, 10 son traducciones de la propia pieza, 1 es un título y 11 son citas de textos ajenos, de las cuales 10 están en alguna entrada y 1 no (C11 la añade); **comprobación contra fuente: 8 citas latinas y 10 castellanas exactas; 6 de 8 lugares de verso del cuerpo correctos y 2 desplazados (C2, C3); los de la glosa, todos correctos**; aritmética interna: todo cuadra; numeración: 5 llamadas y 5 entradas, en orden, sin huérfanas.
- Fechas: 0 a. C., 0 d. C., 0 BP y 0 AP en el cuerpo; 0 fechas históricas sin AP.
- Los cinco más graves hoy: **el cuerpo dice más que su verso** en S19 (el verso es de quien vuelve al oficio, no del ave; el sujeto de «volvió» es el sabio viejo: C8, C12, C13), S20 (los bienes de fortuna no son natura: C9), S2 (Virgilio no ordena el agua: C1), S6 (modos de nacer, no catálogo de árboles: C4) y S11 («su origen»: C5); **dos lugares de verso desplazados** (C2, C3) y **dos traducciones que el latín no sostiene** (*late curva*, *non prodidit ulli*: C3, C5); **la entradilla narra el recorrido y nombra la «pestaña»** (C1); **la cita «más de mil moldes» sin entrada** (C11); **el cierre mete el huerto entre las palabras del agua y se apoya en otra pieza sin entrada** (C10, F1).
- **Reparos de los lectores:** ninguno (la pieza no se ha leído). **Formato V:** cumplido (107 y 42).
- **No medido:** perplejidad; versos accidentales; Marcador; inventario oro/estaño (fila 78); duplicados exhaustivos frente a todo URTZ (solo busqué por nombres); caracteres totales; ortografía contra el DLE (V7); cotejo contra una traducción publicada del latín (V1), contra Lewis y Short (V2, V9), contra una edición impresa o comentada de Garcilaso (V3, V4, V5), contra el testimonio de Fray Luis (V6) y contra Gómez-Chacón (V8); numeración de Lucano contra una edición impresa (V10).

## Firmas de Luis

Pendiente: las cinco filas (6, 7, 10, 11, 12), las fricciones F1-F7, la autorización de las 13 correcciones (10 de TEXTO y 3 de GLOSA) y de las marcas de cursiva M1-M4, y las filas 4, 53, 66 y 85, a la espera de tu respuesta a la hoja.

## Aplicado (19/12/2026)

Aplicadas las **13 correcciones** del lote C (10 de TEXTO y 3 de GLOSA, sin fallos) y las cursivas **M1, M2 y M4** (*Caput*, *Églogas*, el verso de la entrada (1)). **No aplicado:** M3 (*siler*, depende de F4). Comprobado: 5 llamadas y 5 entradas, párrafos de 150 palabras o menos y frases de 58 o menos. **Pendiente de Luis:** F1–F7, las filas O 6, 7, 10, 11, 12, 4, 53, 66 y 85, y V1–V10.

## Firmas de Luis (19/12/2026)

**Luis:** «Aplicar propuestas.» Se aplican las propuestas de la hoja y se firman las filas de lectura según la propuesta de cada una.

- **F1:** nueva entrada (6), «DLE: *verdura*» (hortaliza; «color verde, verdor»; follaje pintado en lienzos y tapicerías; remite a NATURETIMOLOGÍA IV, «Verdura y desembocadura»); el cuerpo dice ahora «El diccionario da a *verdura* el sentido de «color verde, verdor»{6}» en lugar de describir lo que sigue NATURETIMOLOGÍA IV.
- **F3:** el cuerpo sin lugares de verso (los de Virgilio, Lucano y Fray Luis quedan en la glosa; Garcilaso, sin número hasta cotejar una edición impresa).
- **F4:** *siler* sale de la lista de árboles (cierra M3).
- **F5 y F7:** se dejan. **F2, F6 y V1–V10:** a la corrección final.
- **Filas O:** 7, 10 y 12 cumple; 6 y 11 fricción pendiente para la corrección final; 4, 53, 66 y 85 abiertas con las de las otras pestañas.

## Firmas de Luis · filas O 4, 53, 66 y 85 (24/12/2026)

**Luis:** «Firmar como propones.» (Corrección final, lote A; hoja `CORRECCION-FINAL-LOTE-A-FILAS-O-24-12-26.md`.)

- **Fila 4 · registro:** cumple. Registro fijado: «lectura de textos primarios: tres poetas y una palabra, con una lectura de UR en la última frase».
- **Fila 53 · jeroglífico:** cumple. Jeroglífico: S21 «la palabra naturaleza falta».
- **Fila 66 · desborde:** cumple (el único tramo que sube de registro es la frase de UR, ganada por los datos que la preceden).
- **Fila 85 · imágenes:** cumple. S16: fricción leve, texto sin tocar.


# INFORME · RELOJERO ULTRA · NATURPOESÍA · ESTUDIO DEL CANTO DE LA VIDA I (pestaña «I»: «Poesía latina», «Poesía medieval», «Poesía en castellano», «Poesía en euskera» y «Jung y Lacan en la cultura popular») · 18/12/2026

**Cabecera (II.3, II.7).** Fecha del lanzamiento: 18/12/2026. **Primer paso del Ultra sobre esta pestaña**: no existe informe previo de la Norma 62 para NATURPOESÍA I. La única revisión anterior es la de Luis (nota 342: «Revisado, me parece bien para completar el mapa de NATUR; puedes ponerlo en su lugar»); la pieza no ha pasado por la lectura de ocho lectores ni lleva α.
- **Leído entero:** `NORMA-METODO.md`, de la primera a la última línea (líneas 1-1023, 212.879 bytes; Partes I a VII; normas 0 a 63 con 32 bis y 42 bis; secciones I a XXVII; **matriz VI.1 de 112 filas**; medidas VI.2; 18 análisis de VI.3) y `MARCO-ANALISIS-TEXTUAL.md` (558 líneas, 61.747 bytes). Texto de la pieza: `/tmp/ur-trabajo/ultra/pieza_POESIA_I_v18.txt` (89 líneas, 2.632 palabras con cuerpo y glosa), de la primera a la última línea; además el HTML de origen (`urtz.html`, líneas 4981-5035, solo lectura) para el rojo de `ur`, las cursivas y la 'T'. `BORRADOR-NATURPOESIA-I-18-12-26.md` entero, con su apartado «Reservas» (lo que falta por contrastar y no va al libro); las notas de trabajo 330-344 (`NATURA-NOTAS-DE-TRABAJO.md`, líneas 4751-4809: decisiones de Luis sobre las otras pestañas y la nota 342 de esta); las filas de la pieza en `FUENTES.md` (líneas 186-200 y 357; las de Jung y Lacan, solo por búsqueda).
- **Leído del informe modelo de forma:** `INFORME-RELOJERO-ULTRA-NATURETIMOLOGIA-IV-18-12-26.md`: cabecera, hoja, la matriz entera (112 filas), los apartados 2, 3 y 4, el comienzo del 9, el 9.2, el 10 y el 11. **No leí** su apartado 5 (más allá del comienzo), los 6, 7 y 8 ni el informe de ETIM III.
- **Comprobado contra el repositorio (solo lectura):** `urtz.html` intacto (`git status` limpio al empezar y al terminar, HEAD `1e3e419`); 5 `<h4>`, 18 `<p>` de cuerpo y 16 entradas en el HTML. No escribí en `urtz.html` ni en ningún archivo existente: solo este informe y los archivos de trabajo de `/tmp/ur-trabajo/ultra17/`.
- **Pieza (batería y mi recuento coinciden salvo donde se dice):** cuerpo de **1.474 palabras**, **18 párrafos**, **53 frases** (la herramienta cuenta 55: parte la frase en «Sgt.» y la cita en «señor.»), 5 `<h4>`, **16 llamadas**; glosa de **16 entradas y 1.110 palabras** (43 % del total). Marcas: `☠ NO TOCAR!!! (*-tit) (*-red) (*-nor)` (sin α). Máximos medidos hoy: **frase de 55 palabras y párrafo de 138** (el formato V de Luis pide 58 y 150: **0 pasan**).

**Procedencia de las medidas y límites honestos.**
- Medidas con las herramientas del repositorio, guardadas en `/tmp/ur-trabajo/ultra17/`: `medidas_POESIA_I.md` (`ultra-medidas.py`, con `--frases`), `palabras_POESIA_I.md` (`relojero-ultra-palabras.py`) y `analisis18_POESIA_I.md` (`ultra-18-analisis.py`, spaCy 3.8.18; la pieza se pasa con su título exacto «NATURPOESÍA · ESTUDIO DEL CANTO DE LA VIDA I», que distingue a la I de la II). Archivos de trabajo en `/tmp/ur-trabajo/ultra17/POESIA_I/` (textos latinos y de es.wikisource descargados, generadores de las correcciones y de este informe).
- **Caché del canon:** `/tmp/ur-canon/datos_canon.pkl` (4.555.575 bytes). Antes de cargarlo comprobé con `pickletools` que es un pickle de datos puros: solo contiene `PROTO`, `FRAME`, `EMPTY_DICT`, `EMPTY_LIST`, `MARK`, `APPEND(S)`, `SETITEMS`, `BINFLOAT`, `BININT1/2`, `SHORT_BINUNICODE`, `MEMOIZE`, `BINGET`, `LONG_BINGET` y `STOP`; ningún `GLOBAL`, `STACK_GLOBAL`, `REDUCE`, `BUILD` ni `NEWOBJ`. Si el coordinador no lo da por válido, las filas 70, 74, 75 y 111 y el apartado 2 pasan a «no medida». **No leí los PDF del canon: el Baroja-Orwell (apartado 4) es lectura mía**, declarada como tal.
- **Una sola ventana de 1.000 palabras:** la pieza son 1.479 palabras con los títulos; las cifras del analizador son de esa única ventana (no media de varias) y orientan.
- **Fuentes comprobadas hoy contra el texto:** **The Latin Library** (Lucrecio I, II y V; Horacio, *Sátiras* I y II, *Odas* I-IV, *Epodos*, *Carmen saeculare*, *Epístolas* I y II y *Arte poética*; Ovidio, *Metamorfosis* I y XV; Virgilio, Églogas IV y V; Cicerón, *De finibus* IV y *De natura deorum* II) y **es.wikisource.org** (el poema de Lorca y el de Rosalía de Castro, con las pausas que pide su límite de peticiones). **No comprobables aquí:** los PDF de Buisel (tres), Disalvo, Gómez-Chacón (texto pegado por Luis), Fuentes, Frangi, Villar Ezcurra, Esnaola, la entrevista de Oleaga y Blanco y la ficha de Oxford University Press (ninguno está en `/tmp/ur-trabajo/viaje/`, `/tmp/ur-trabajo/pdf_respaldo/` ni `/tmp/pdftxt`; los busqué por nombre y por contenido); la Wikipedia, GradeSaver y it.wikisource.org (403); Volpini, Curtius, Chaucer, el DLE, Lewis y Short y el catálogo de Verso (V1-V12). Para esas fuentes el cotejo es contra lo que `FUENTES.md` y el borrador dicen de ellas.
- **No pude medir:** perplejidad; versos accidentales; Marcador (Regla 14); inventario oro/estaño (fila 78); ortografía contra el DLE; duplicados exhaustivos frente a todo URTZ (solo busqué por nombres y versos); caracteres totales; y el recuento de enumeraciones de **tres o más** elementos y el hipérbaton, contados **a mano** (7 de 53 frases y 0 inversiones llamativas).
- **Comprobación previa (VIII ter):** la pieza **activa UR** con una sola frase (S46: «UR lee en esos verbos la acción de nacer que la palabra lleva dentro») y con el fonema (87 `ur` rojos en el cuerpo). La 'T' no aparece. El resto del informe es principal.
- Estados: **C** cumple · **H** hallazgo · **N** no aplica (motivo) · **O** de Luis (lectura preparada) · **D** diferida (cita) · **NM** no medida. Sin porcentaje de cumplimiento y sin oferta de corrección.
- **Contexto respetado (no se corrige, no se propone deshacer):** la regla de redacción de NAT (Luis, 08/12/26: todo en afirmativo; sin «lectura mía», «traducción mía/propia» ni notas de proceso; fechas históricas en AP hasta 1849 y en calendario desde 1850; términos definidos en la primera entrada de glosa donde aparecen; una frase de encuadre de UR por pieza y «el libro» como sujeto pasa a UR; párrafos de 150 palabras o menos y frases de 58 o menos; la 'T' entre comillas simples; las frases no narran el recorrido del texto; lo que Luis comenta en el chat no va al libro; una corrección de glosa que empiece por «(n)» o cruce la cabecera se da solo sobre el trozo gris); la revisión de Luis (nota 342); el título provisional «Estudio del canto de la vida»; que J.6 vaya en esta pestaña; la frase de UR del cierre.

## HOJA PARA LUIS (solo lo que decide él; detalle y «antes/después» en los apartados 6 y 9)

1. **Autorización ☠:** la pieza es NO TOCAR. Hay **23 correcciones** (apartado 9: **12 de TEXTO y 11 de GLOSA**; 11 automatismos y 12 orgánicas de una salida) y **7 marcas de cursiva** sin aplicar hasta que las autorices. Lo que más pesa:
   - **Un error de dato en la glosa:** la entrada (11) llama «poema» a *En las orillas del Sar*, que es el libro (1884); los versos de la pieza son los de «Ya no mana la fuente, se agotó el manantial» (C21; comprobado hoy en es.wikisource).
   - **El cuerpo dice más que sus fuentes:** «los poetas de **todas las lenguas**» (S45: C9), «es una panadera» frente a «una especie de panadera» (S23: C5) y «dicen **lo mismo** con dos palabras» (S41: C8).
   - **Citas del cuerpo que ninguna entrada trae (19 de 55)** y dos datos sin entrada: el «fuego artesano» de los estoicos (S7: C2 y C13) y el confesor Genio (S20: C18); C14 a C23 las añaden (17 de las 19). La entrada (1) remite a «NATURFILOSOFÍA I» y el pasaje de *conservatrix sui* está en NATURFILOLOGÍA II (C13).
   - **Formato V (lo tuyo del 08/12):** cumple (0 párrafos de más de 150 palabras: máximo 138; 0 frases de más de 58: máximo 55).
   - **Fechas en AP:** cumple (810, 790 y 675 AP; nada antes de 1850 en calendario).
   - **Normas de forma de una sola salida:** «aparece» ×3 (C6, C7, C10); pasado para los hechos con fecha (C4, C18); «conservadora de sí misma» traducida (C1); «Un sueño de Jung» (C11); la coda «y la atribución queda como afirmación de la guía» (C12); «cotejado con The Latin Library» ×2 (C15, C16).
2. **Lo que decides tú (fricciones con más de una salida, apartado 6.1):**
   - **F1 · S2** («Esta pestaña sigue natura… y anota quién dice…»: narra el recorrido; propongo «unas veces el poema dice «naturaleza» y otras la dice quien lo comenta»).
   - **F2** (Dante: cinco cifras sin llamada en [P10]), **F3** (la sección de Jung y Lacan: deriva del hilo de *natura* y fuentes de Wikipedia, GradeSaver y resúmenes de buscador), **F4** (12 frases abren «En + autor u obra»; 30,2 % de aperturas por preposición), **F5** (Lucrecio y Cicerón ya están en NATURFILOLOGÍA I y II y NATURFILOSOFÍA I y III, y *daedala* se traduce de tres maneras), **F6** (S40 repite S39), **F7** (años y cifras), **F8** (fichas sin volumen o año), **F9** (diez nombres sin identificar), **F10** (grafías medievales y el Registro de 63.5) y **F11** (S45 como mini-resumen: propongo fundirla con S46).
3. **Cinco filas de análisis (O), lectura preparada en 2.1.** Marca cada una: ☐ cumple ☐ no cumple ☐ fricción.
   - **6 Semántico:** «natura», «naturaleza» y «Naturaleza» (cuatro usos sin declarar juntos), «paisaje» (cuatro sentidos) y «pestaña». Propuesta: **fricción** (F1).
   - **7 Temático:** tema = qué palabra pone cada tradición poética para lo que nace y quién la pone, el poema o su comentarista; la última sección (14 % del cuerpo) no sigue el hilo. Propuesta: **fricción** (F3, F2).
   - **10 Pragmático:** sin imperativos ni segunda persona reales; tres frases hablan del texto (S2, S52, S54). Propuesta: **cumple** una vez aplicada C12 y decidida F1.
   - **11 Discurso:** casi todo es voz de estudios y de textos con atribución nombrada; levantan bandera S45, S23, S55 y las fuentes de [P17]-[P18]. Propuesta: **fricción** (C9, C5, F3, V9, V10).
   - **12 Intención:** informar (qué palabra dice cada poeta) y argumentar en una frase (S46); coherente con el epígrafe (dice sus límites). Propuesta: **cumple**.
4. **Otras filas O:** 4 (registro: «exposición razonada de investigación abierta: antología comentada con una lectura de UR declarada en una frase»), 53 (¿jeroglífico?: S36 o S35), 66 (desborde: S46) y 85 (qué imagen vale: lista en 2.1).
5. **Reparos de los lectores:** ninguno; la pieza no se ha leído.
6. **Verificar contra fuente antes de decidir (apartados 6.4 y 7):** **V1** (Dante: «Inferno XI, 97-99» frente a 99-100 y «il vinco» frente a «lo vinco», de memoria), **V2** («seis veces en el canto VIII» sin fuente; *natura naturata*), **V3** (Gómez-Chacón: Genio, la década del *Anticlaudianus*, las traducciones), **V4** (Buisel: «naturaleza maravillosa», «líricos», «usa poco»), **V12** (la ficha de Oxford) y los demás.
7. **Los orgánicos restantes los resuelve Claude (Norma 61); los puntos «verificar» los resuelve Claude con los textos cuando estén en el entorno.**

## 1 · La matriz (112 filas, ninguna falta)

Recuento: **cumple 63, hallazgo 28, no aplica 9, de Luis 7, diferida 3, no medida 2** (suma 112). Las filas H llevan los códigos de los apartados 6, 7 y 9: **C** = corrección lista (antes/después exactos, apartado 9), **F** = fricción (6.1), **K** = punto del cotejo cuerpo-glosa (7.2), **V** = verificar contra fuente (6.4), **M** = marcado de cursiva (9.2). Numeración de frases: S1-S55 (batería de `ultra-medidas.py`; S48-S49 y S51-S52 son una sola frase cada una).

| Fila | Cubre | Tipo | Estado | Nota |
|---|---|---|---|---|
| 1 | I.1 | X | C | ninguna norma saltada en silencio; lo decidido por Luis (formato V del 08/12 y notas 330-344; §342: «revisado, me parece bien») se respeta y no se propone deshacerlo |
| 2 | I.2 | X, S | C | cada hallazgo lleva su vía: C1-C23 (A u O, con antes/después exactos), M1-M8 (cursiva, HTML), F1-F11 (fricción), V1-V12 y K01-K44 (verificar contra fuente) |
| 3 | I.3 | L, S | H | S2 narra el recorrido del texto y lo llama «pestaña» (F1); S52 declara el estatus de su propia atribución (C12); S54 «según resúmenes de buscador» dice cómo se obtuvo el dato (F3); sin coletillas del tipo «no demuestra un parentesco». Gravedad B. Cruza XXV y 62 |
| 4 | I.4 | L, O | O | registro sin fijar por Luis (`(*-red)` abierta): propuesta «exposición razonada de investigación abierta: antología comentada de cómo cada lengua poética dice natura y naturaleza, con una lectura de UR declarada en una frase» (apartado 2.1) |
| 5 | I.5 | X | C | comprobación previa VIII ter hecha (fila 16); norma, cita, gravedad y alcance; TEXTO o GLOSA en cada propuesta; sin porcentaje ni oferta |
| 6 | I.6 | X | C | Ultra completo en el lugar del Plus; la escritura limpia en origen no se verifica desde el texto |
| 7 | I.7 | X | C | ninguna frase de Luis alterada sin motivo de norma; ortografía y puntuación sin erratas (apartado 3, iv); los cambios del cuerpo se proponen porque la pieza lleva ☠; los datos dudosos van a K y V una sola vez; nada de lo que Luis comenta en el chat (Flickr, discos, tiras) entra en la pieza |
| 8 | II.1; II.2; II.3; II.4; II.5; II.6; II.7; II.8; II.9 | X | C | `NORMA-METODO.md` leído entero (1-1023, 212.879 bytes) y `MARCO-ANALISIS-TEXTUAL.md` entero (558 líneas, 61.747 bytes); cinco recorridos y matriz entera; falsos positivos del banco: la herramienta parte la frase en «Sgt.» (S48-S49) y en «señor.» dentro de la cita (S51-S52) y cuenta 55 frases donde hay 53; «no X, sino Y» de la cita de Gerediaga (es cita: la Norma 1 no toca citas de otros); «gerundio tras coma» de S32 (*quando*, italiano); «mayúscula tras coma» ×2 (abreviatura «ed. de», paréntesis); «primera y segunda persona 1,0 %» (verbos de las citas traducidas: «intento», «gobiernas», «eches»); «paréntesis 150,7 por 10.000» (los lugares de verso del corpus: «(I, 21)»); «sujeto abstracto» de S18 (definición: 47.2) |
| 9 | I–IV | L, O | C | tesis deducible en S1 y S45-S46 (cada lengua dice natura a su manera y UR lee el nacer en los verbos); microhistoria documentada con 16 entradas (Lucrecio, Horacio, Ovidio, el Roman de la Rose, el Libro de Alexandre, Dante, Lorca, Rosalía de Castro, Mujika y Gerediaga); la última sección (Jung y Lacan) no sigue ese hilo (F3) |
| 10 | V y VII | L, O | C | capa material fuerte (versos con su verso y su libro, comprobados contra The Latin Library y es.wikisource); simbólica en S46; la política en la cita de Mujika (S42: «el sol castellano está castigando la tierra vasca») |
| 11 | VI | L | H | K: el cuerpo afirma más que sus entradas o fuentes en S45 («todas las lenguas»: C9), S23 («panadera»: C5), S41 («lo mismo»: C8), S9, S20, S24, S27-S29 y S46 (K09, K20, K24, K26, K40); «la guía… queda como afirmación de la guía» (C12); V1 y V2 (Dante). Gravedad media. Cruza 13, 18, 44 |
| 12 | X–XI | L, O | C | mezcla de lenguas y géneros sin jerarquía (Lucrecio, Horacio, Alfonso X, Dante, Lorca, euskera, cine y música); discontinuidad entre las cinco secciones; el mensaje político explícito viene de la cita de Mujika (S42), no de la voz de la pieza |
| 13 | XII | L, O | C | el fonema (`ur` en natura, naturaleza, lurra, Urdin, Tours, Curtius, cultura; 87 en el cuerpo) activa el método; S46 lo declara; la 'T' no aparece |
| 14 | VIII | L | C | cada hipótesis lleva su estatus («Según Gómez-Chacón», «según un estudio», «para Volpini», «la guía de estudio atribuye», «es lectura de los críticos», «UR lee»); S45 desborda sus fuentes (C9) |
| 15 | VIII bis | L | C | 0 coletillas del tipo «la coincidencia no demuestra un parentesco»; S46 declara la lectura de UR sin pedir permiso |
| 16 | VIII ter | L | C | la pieza activa UR: una frase de UR (S46: «UR lee en esos verbos la acción de nacer que la palabra lleva dentro»), el fonema en 87 `ur` rojos y el título; la 'T' y URbe no aparecen. La frase única es decisión de Luis (§342); la etimología que S46 presupone (*natura*, de *nasci*) falta en las entradas (C13) |
| 17 | VIII quater | L | C | UR protagonista en S46; URbe y la 'T' no aparecen; no hay «el libro» como sujeto de UR (las seis «libro» son libro V, libro X, *Libro de Alexandre*, *Libro de poemas* y *Paisajes*) |
| 18 | XIV | L | N | sin topónimos con UR como tema (Mathew Street y Liverpool no llevan la etimología); no aplica |
| 19 | XV | L | N | la pieza no desarrolla la epistemología de la intuición |
| 20 | XVI | L, O | N | sin sistema radical |
| 21 | XVII | L, O | C | el nombre como lugar hablando: *natura* nombra el nacer en cada lengua (S1, S6, S45-S46); la entrada que lo respalda falta (C13) |
| 22 | IX y XIII | N | N | sin reglas; no se comprueba |
| 23 | XVIII–XX y XXVI | X, N | H | informativo: **Lucrecio y Cicerón ya figuran en otras pestañas** ([P2]-[P3] repiten lo de NATURFILOLOGÍA II (línea 3538: *creatrix* y *gubernans* como nombres de agente; 3542: *conservatrix sui*, con la misma traducción), NATURFILOLOGÍA I (3464: Lucrecio V, *daedala*, «ingeniosa»), NATURETIMOLOGÍA I (3608: *creatrix* en -trix) y NATURFILOSOFÍA III (4189 y 4229: *daedala rerum*, «artesana de las cosas»); el «fuego artesano» está en NATURFILOSOFÍA I (4039)); Disalvo, el *Libro de Alexandre* y Buisel, en NATURETIMOLOGÍA I; F5. Duplicados exhaustivos frente a todo URTZ: no medidos (busqué por nombres y versos). Calavera respetada |
| 24 | XXI | N | N | sin partición en curso (el cuerpo mide 1.474 palabras) |
| 25 | XXII | L, A | C | 0 «no X, sino Y»; las ausencias van en afirmativo («dejan fuera la palabra», «la palabra falta en los versos», «falta»); «ez da zuhaitz bat» (S44) es cita de Gerediaga; «lo que es, más que quién es» (S9) es comparación |
| 26 | XXIII | M, L | H | enumeraciones de 3 o más elementos, contadas a mano: 7 de 53 frases (13,2 %; S10, S12, S27, S34, S37, S45, S48), casi todas datos distintos y comprobables; la de S45 («parir, criar, gobernar, renovar») es un mini-resumen de lo ya narrado (F11) |
| 27 | XXV | L, S | H | S2 («Esta pestaña sigue natura… y anota quién dice…»: F1) y S52 («la atribución queda como afirmación de la guía»: C12); S54 («según resúmenes de buscador»: F3). Gravedad B |
| 28 | XXVII | M, L, O, D (parcial) | O | pase hecho (apartados 2, 4 y 5); las cinco filas de lectura (6, 7, 10, 11, 12) las firma Luis |
| 29 | 0 | X | C | sin salto de norma ejecutado; las posibles excepciones van como F |
| 30 | 0 (los números son del taller) | X, S | C | los motivos son los de la norma, no cifras |
| 31 | 1 | M, A | C | batería: 1 «no X, sino Y» (la cita de Gerediaga en S44, que la Norma 1 no toca); la lectura no halla otro |
| 32 | 1 (camuflaje) | L | C | ningún enfrentamiento del agua o de UR con una categoría abstracta; el contraste «paisaje / Naturaleza» (Lorca) y «poema / ficha» (Rosalía) está ganado con versos |
| 33 | 2 | L | H | S20 (hace/recupera → hizo/recuperó: C4) y S7 («daban» → «dan»: C2); el resto: voces de investigación y obras en presente («Horacio la usa», «Curtius dedica», «Volpini dice», «la guía atribuye», «Gerediaga dice») y hechos únicos en pasado («se describió», «acabó en una estatua») |
| 34 | 3 | M, A | H | 3 «aparece»: S27, S28 y S48 (C6, C7, C10); «aquí»: 0 |
| 35 | 4 | M | H | 3 frases con tres o más «y» (S11, S12, S37): dos son «treinta y cinco/cuatro» más una enumeración y la tercera es la lista de datos de Rosalía; aviso sin corrección propuesta |
| 36 | 5 | M | C | 0 andamios de entrada (los autores son testigos directos: Buisel, Disalvo, Gómez-Chacón, Frangi, Esnaola) |
| 37 | 6 | O | C | sin soberbia ni chovinismo; la lectura de UR se declara con «UR lee…» |
| 38 | 7 | L, O | N | pieza de antología poética, no capítulo-álbum |
| 39 | 8 | L, O | N | sin borrado institucional |
| 40 | 9 | L | C | la erudición exacta vive en las 16 entradas; en el cuerpo quedan 6 años y 29 cifras (F7), casi todas lugares de verso |
| 41 | 10 | M, L | C | 2 candidatos de la herramienta: S35 («contemplando el paisaje», gerundio de simultaneidad: se queda) y S32 (*quando*, italiano: falso positivo); 18,8 gerundios por 10.000 (< 25) |
| 42 | 11 | L | C | límites declarados en el cuerpo («según un estudio», «según Gómez-Chacón», «la atribución… de la guía», «lectura de los críticos») y en las entradas; la pregunta sostenida es «quién dice naturaleza: el poema o quien lo comenta» |
| 43 | 12 | L | C | UR no afirma parentesco entre lenguas; S45-S46 dicen que los verbos de natura son los de nacer y que UR lee ahí la acción |
| 44 | 13 | L, O | H | S45 presenta como hecho («los poetas de todas las lenguas») lo que solo sostienen cuatro lenguas (C9); S46 es lectura declarada de UR; S55 («es lectura de los críticos») y S52 declaran el estatus |
| 45 | 14 | L, O | C | sin suavización: S42 («el sol castellano está castigando la tierra vasca») se cita tal cual |
| 46 | 15 | M | C | 87 `ur` rojos en el cuerpo (85 `ur`, 1 `Ur`, 1 `UR`) y 57 en la glosa (51 `ur`, 4 `UR`, 2 `Ur`); 0 sin marcar; `<span>` equilibrados; la 'T': 0 en la pieza |
| 47 | 16 | L, A | H | M1-M8: cursivas que faltan en el HTML (*Metamorfosis*, *Odas*, *Sátiras*, *Epístolas*, *Inferno*, *Paraíso*, *Matrix*, *Églogas* y *De finibus* en la glosa); doble marca (comillas y cursiva) en el título del poema de las entradas (10) y (11); UR nunca en cursiva: cumple |
| 48 | 17 | N, F | N | ninguna pieza de URS lleva «A la mesa» |
| 49 | 18 | A, M | H | 16 llamadas y 16 entradas, en orden, sin huérfanas; las 16 llamadas van antes del signo; [P3], [P10] y [P16] sin llamada ([P10] la necesita: F2); 6 cabeceras que no son palabra del cuerpo (convención «Fuente: tema»); K: entradas que no traen lo que el cuerpo cita o dice (C13-C23); notas de proceso en la glosa (C15, C16) y remisión a otra pieza (C13) |
| 50 | 19 | L | C | sin idealización; la «naturaleza risueña y amable» de Unamuno y la «divina quietud» de Lorca se citan como lo que dicen sus autores |
| 51 | 20 | L, A | C | ninguna X negada inventada; S9 («más que quién es») es comparación |
| 52 | 21 | L | C | «obra» (S5, S12, S42), «hace» (S5, S20, S31, S45 ×2), «lleva» (S1, S3, S46) y «llama» (S14, S17, S23, S29, S34, S40): palabras de contenido que la pieza repite con sentido propio; sentencia: absueltas (apartado 3, ii) |
| 53 | 22 | O | O | ¿cuál es el jeroglífico de la pieza? Candidatas: S36 («la palabra falta en los versos») y S35 («La Naturaleza del poema es una quietud divina que da fe»). Decide Luis |
| 54 | 23 | M | H | informativo: 16 entradas frente a la referencia 10-15; no es condena |
| 55 | 24 | M | C | cuerpo 1.474 palabras (zona 1.100-2.000); glosa 43 % (zona 24-43 %); caracteres: no medidos; ningún número es incumplimiento |
| 56 | 25 | M, L, O | C | 5 `<h4>` en 1.474 palabras (3,4 por 1.000; referencia 2-3, no incumplimiento); cada uno ancla de un giro de lengua; los títulos son de Luis |
| 57 | 25 (seis preguntas, párrafos y secciones) | L, O, D | D | Norma 25, punto 5: «mesa de mezclas, revisión final (`(*-red)`)»; sin frase de Luis propia de esta pieza |
| 58 | 26 | M, L | C | 0 párrafos pasan de 150 palabras (máximo 138: [P5]) y 0 frases pasan de 58 (máximo 55: S54): formato V cumplido; párrafos cortos 0 de 18; media 82 (60-120) |
| 59 | 27 | M, O | H | «naturaleza» 30, «natura» 27 y «palabra» 9 son el tema (absueltas); «llama/llamaron» 6; la apertura «En + obra o autor» abre 12 frases (F4); «libro» 6 y «paisaje(s)» 7 (distintos sentidos: apartado 3, ii) |
| 60 | 28 | A, L, O | H | S20 y la entrada (6): hechos únicos con fecha en presente (C4, C18); 89,9 % de los verbos finitos en presente (dentro del corredor de URS, fuera del de Baroja y Orwell); sin otra excepción |
| 61 | 29 | L | H | C1: «conservatrix sui» sin traducción; «natura naturans» y «natura naturata», «locus amoenus» y «daedala» sí la llevan en la frase; nombres sin identificar (F9) |
| 62 | 30 | L, A | C | ninguna fórmula de descarte etimológico |
| 63 | 31 | A, M | H | S45 recapitula los verbos de las cuatro secciones anteriores (F11); la última frase de la pieza (S55) no resume; S46 se ancla en los verbos de la pieza y no es consigna |
| 64 | 32; 32 bis | M, L | C | 1 cobertura en la batería («puede dejar de serlo», S32: lectura declarada con el verso delante, caso 3); ninguna «quizá», «probablemente» ni «a veces» |
| 65 | 33 | M, O | C | desviación 13,1 (≥ 9,8); frases de más de 40 palabras 14 de 53 (26,4 %; canon p90 11,8 %); frases de 8 palabras o menos 2 de 53 (3,8 %; p10 del canon 8,2 %: ↓); punto y coma 12 (8,1 por mil; aviso > 11); «alguien» 0; «quien» ×2; hipérbaton: 0 inversiones llamativas a mano |
| 66 | 34 | O | O | los desbordes: S46 es el único tramo que sube de registro («UR lee en esos verbos la acción de nacer…»): ¿lo ha ganado todo lo anterior? Decide Luis |
| 67 | 35 | L, S | C | ningún detalle físico inventado: los árboles, el vaho, las arañas (Lorca) y las aguas, la bruma, los charcos y la gaviota (Rosalía) están en los versos (comprobado hoy) |
| 68 | 36 | L | C | pasiva refleja: ninguna cadena «se… se…»; los verbos con «se» son reflexivos («se irrita», «se dirigen», «se describió») o impersonales de nombre («se llama Paisajes») |
| 69 | 36.7 | M, A | C | 13,2 % de frases con enumeración de 3 o más (7 de 53, a mano; alarma > 16,7 %); casi todas son datos: los versos de Rosalía (9 elementos comprobados uno a uno), los de Lorca y las seis presencias de Jung |
| 70 | 36.8 | M | C | ninguna alarma de la 36.8 salta: desviación 13,1; > 40 palabras 26,4 %; abstracción 0,9 por 100 (corredor 1,0-2,9); artículo inicial 28,3 % (sin porcentaje en la 36.8: lo trata la fila 74) |
| 71 | 36.9 | M, A | C | molde de la 59: 0; molde de la 60: 0; «Quien X decide Y»: 0 |
| 72 | 37 | X | C | sin críticas externas pendientes: la pieza no ha pasado por lectura de ocho lectores ni por Perplexity; la revisión de Luis (§342, «revisado, me parece bien») no es crítica |
| 73 | 38 | M, A | H | F4: «En + autor u obra» abre 12 frases (S8, S14, S21, S22, S24, S26, S28, S33, S36, S41, S44, S51); efecto Massiel 0; consigna: 0 |
| 74 | 38.1 bis | M, A | H | artículo inicial **28,3 %** (15/53; alarma 35 %); aperturas por preposición **30,2 %** (16/53; salvaguarda 20 %: ↑); esqueleto repetido 0,0 %; dos primeras palabras repetidas 15,8 % (↑; p90 canon 8,2): F4; racha de dos artículos: S17-S18 y S6-S7 |
| 75 | 38.1 ter | M, A | C | sujeto «artículo + sustantivo» 31,6 % (alarma 35 %) y omitido 13,2 % (p10 del canon 17,5; en el corredor de URS) |
| 76 | 38.2 bis | L, M | C | un par de cierre posible: S45-S46 (la segunda aterriza en un concepto, pero las dos frases no tienen cadencia simétrica ni la misma longitud); máximo un par: cumple |
| 77 | 39 | M | C | razón entre tramos 11,0 (451/41; referencia 3,1; alarma < 2,5): no salta |
| 78 | 40 | L, X | NM | no consta inventario oro/estaño de esta pieza en lo leído: el apartado «Reservas» del borrador cumple ese papel para lo no contrastado, pero no es el inventario de lo descartado |
| 79 | 41 | M, L | H | 3 frases con tres o más «que» (S9, S24, S34); 0 «mientras»; 0 preguntas en el cuerpo; aviso sin corrección propuesta |
| 80 | 42 | M | C | 0 antítesis «no… sino»; «X, más que Y» ×1 (S9); sin binomios copulativos de cierre |
| 81 | 42 bis | M, A | H | 24 dos puntos en 1.474 palabras (16,3 por mil; umbral 5 crónica, 6 teórica; alarma gruesa 20,7): 21 anuncian una cita, un título o una enumeración (se quedan); 3 son cláusula + cláusula (2,0 por mil; umbral 1,6): S2 (F1), S7 (C2) y S9 (C3) |
| 82 | 43 | M | C | 5 `<h4>` negros, 0 `<div>` rojos |
| 83 | 44 | N, M | C | sin guiones decorativos; los guiones de los nombres propios («Gómez-Chacón», «Châtillon») son de grafía |
| 84 | 45 | N, L, O | C | S36 («la palabra falta en los versos») solo se escribe leyendo el poema entero; S35 también |
| 85 | 46 | L, A, O | O | inventario de imágenes para Luis (apartado 2.1, fila 85) |
| 86 | 47 | M, A | C | heurística: 1 (S18, una definición: 47.2); lectura: los sujetos son actores (los versos, Lucrecio, Horacio, el estudio, Gómez-Chacón, Volpini, la guía, Žižek); un sujeto con antecedente lejano en S50 (C11) |
| 87 | 48 | S | C | cada propuesta nombra la carga que conserva o se limita al molde (apartado 9) |
| 88 | 49 | M | C | 0 usos de «memoria» |
| 89 | 50 | M, A | H | F7: 6 años y 29 cifras en el cuerpo según la herramienta (Dante, 5 cifras; los lugares de verso; 1921, 1902, 2020, 1987); fechas históricas: todas con AP donde corresponde (810, 790, 675 AP; 1850 en adelante en calendario); «hoy» 0 |
| 90 | 51 | X | C | toda propuesta dice TEXTO o GLOSA |
| 91 | 52 | L | C | ninguna entrada explica el arte |
| 92 | 53 | A, D | D | Norma 53, puntos 3 a 5: ejecución diferida a la revisión final; sin frase de Luis propia de esta pieza |
| 93 | 54 | M | C | 0 usos de «cuerpo» |
| 94 | 55 | A, L | H | informativo: 16 entradas de 28 a 105 palabras (media 69); notas de proceso residuales (C15, C16); las entradas (14), (15) y (16) dan datos que el cuerpo no usa (años de El Incal, la estatua de yeso y su reposición de 1993, la réplica larga de la Wikipedia) |
| 95 | 55 (punto 12) | L | H | F9: nombres no populares sin identificar fuera de su entrada: Lucano, Gautier de Châtillon, Bernardo Silvestre de Tours, Alain de Lille, Genio, Curtius, Volpini, Herr, Hasford, Fisher; la frontera la traza Luis |
| 96 | 56 | M, A | H | F7: años de edición (1921, 1902), entrevista de 2020 y estatua de 1987 en el cuerpo; cinco cifras de Volpini; los lugares de verso |
| 97 | 57 | L | H | estaño según `FUENTES.md`: (6) y (7) sin cotejar con los originales (citas «traducidas por la autora»); (9) Volpini sin abrir; (3), (4), (13) sin revista ni año; (14), (15), (16) sin fila en `FUENTES.md` y de segunda mano (Wikipedia, GradeSaver, resúmenes de buscador) |
| 98 | 58 | N | N | no es Etimología Insurgente |
| 99 | 59 | M, A | C | molde de la anterioridad: 0; 0 en apertura, cierre y título |
| 100 | 60 | M, A | C | molde «Quien X decide Y»: 0; «quien» ×2 («quien lo comenta», «quien nace y hace nacer»): relativo con sentido genérico |
| 101 | 61 | A, L, X | H | `FUENTES.md` recoge las entradas (1)-(13) (líneas 186-200 y 357) y no recoge (14), (15) ni (16); hoy abrí contra el texto The Latin Library, es.wikisource y NATURA-NOTAS; faltan por abrir las de V1-V12 |
| 102 | 62 | L, S, M, O | O | Norma 62 ejecutada entera; las cinco filas las firma Luis |
| 103 | IV.1 | M, L | C | IV.1.6: la 'T' no aparece; IV.1.1: sin «península»; UR personaje: S46; ningún «el libro» como sujeto de UR |
| 104 | IV.2 | L, X | H | IV.2.2: notas de proceso en la glosa («cotejado con The Latin Library» ×2: C15, C16); IV.2.1: ningún dato vivo; marcas `☠ NO TOCAR!!! (*-tit) (*-red) (*-nor)` correctas, sin α; la entrada (1) remite a otra pieza (C13) |
| 105 | IV.3 | X, D | D | el Ultra no puntúa; sin α (no ha pasado por la lectura de ocho lectores) |
| 106 | Regla 14 | A | NM | Marcador no recontado por este informe |
| 107 | Regla 38 | X | C | `urtz.html` no tocado por este lanzamiento; `git status` limpio al empezar y al terminar (HEAD 1e3e419) |
| 108 | Regla 39 | X | C | marcas presentes y sin marcas nuevas |
| 109 | Regla 42 | X | C | antes y después con lo cambiado marcado |
| 110 | Regla 43 | X | C | Ultra completo con el archivo leído entero |
| 111 | XXVII (los 18 análisis) | M, L, O | O | apartado 2: 12 filas medidas con el caché del canon, 5 de Luis, 1 no aplica |
| 112 | 63 | L, A, X | H | ortografía: 0 erratas de letra, 0 espacios que falten o sobren, 0 acentos en desuso; F10: las grafías medievales citadas («assi cuemo», «sobrel», «querié», «crïaturas») son citas literales con fuente (63.3 b) que el Registro del punto 5 no lista; a verificar en el DLE (no medida): «junguiano», «lacaniano», «poemario» |

## 2 · Los 18 análisis (VI.3, recorrido 5)

Corredor = p10 · p50 · p90 del canon (Baroja y Orwell; Martín Santos aparte), del caché `/tmp/ur-canon/datos_canon.pkl`; salida íntegra en `/tmp/ur-trabajo/ultra17/analisis18_POESIA_I.md`. Pieza medida en 1 ventana de 1.000 palabras (1.479 palabras con los títulos); **una sola ventana: las cifras orientan y no son media de varias**. Alarmas del marco fuera del corredor: **7 de 17** (sujeto omitido ↓, verbos ↓, dos primeras palabras repetidas ↑, paréntesis ↑, ráfaga ↓, densidad léxica ↑, gerundios ↓); la mediana de URS es 10 y la de ETIM IV, 9.

| N.º | Análisis | Tipo | Estado | Medida o nota |
|---|---|---|---|---|
| 1 | Fonético y fonológico | M parcial | H | sílabas por frase 52,2 (p90 53,2: en el límite) y desviación 22,2; **agudas al final de frase 5,9 % ↓** (p10 10,9; p10 de URS 10,1); esdrújulas 0,0 %, rima asonante 3,4 % y aliteración 4,2 pares por 100: dentro del corredor; versos accidentales: no medida |
| 2 | Morfológico | M | H | sustantivos 21,2 por 100 (dentro); **verbos 10,9 ↓** (p10 13,5; el p10 de URS es 10,8); adjetivos 5,0 ↓, adverbios 1,8 ↓, preposiciones 14,1 ↓, subordinantes 1,5 ↓, participios 0,0 ↓; **nombres propios 16,6 por 100 ↑** (p90 7,2; p90 de URS 9,5: los de las obras y los autores); presente 89,9 % ↑ y pasado 8,1 % ↓ (fuera del corredor del canon, dentro del de URS en el p90); tercera persona 98,0 %, primera 1,0 % |
| 3 | Sintáctico | M | H | sujeto «artículo + sustantivo» 31,6 % (alarma 35 %: dentro) y **sujeto omitido 13,2 % ↓** (p10 17,5; el de URS es 9,2: dentro del de URS); **profundidad del árbol 5,1 ↑** (p90 5,0) y **distancia de dependencia 3,3 ↑** (p90 2,9: las frases llevan verso, traducción y localizador entre comas); verbos finitos por frase 2,6; subordinadas 1,7; gerundios 18,8 por 10.000 ↓ (p10 24,4; el p10 de URS es 0,0); pasivas 0,0 ↓; frases sin verbo finito 0 % |
| 4 | Léxico | M | H | **densidad léxica 53,5 % ↑** (p90 51,5), **repetición de palabra de contenido a 50 palabras 22,2 % ↑** (p90 19,4) y **las 10 más usadas 17,1 % ↑** (p90 16,8): *natura*, *naturaleza*, *rerum*, *palabra*; MATTR 0,5 y hápax 77,7 %: dentro; abstractos 0,9 por 100 ↓ (p10 1,0; sin meta de reducción) |
| 5 | Textualidad | M parcial | H | **solape léxico con la frase anterior 6,5 % ↑** (p90 3,4) y **frases sin palabra común con la anterior 29,7 % ↓** (p10 59,4): la cohesión es por repetición de la misma palabra (*natura*); conectores aditivos y consecutivos 0,0 (dentro); demostrativos 2,8 por mil ↓ y marcadores temporales 2,8 ↓ |
| 6 | Semántico | L (O) | O | lectura preparada en 2.1 |
| 7 | Temático | L (O) | O | lectura preparada en 2.1 |
| 8 | Estructural y estilístico | M parcial | H | **paréntesis 150,7 por 10.000 ↑** (p90 21,9; p90 de URS 51,3): son los lugares de verso «(I, 21)», «(Odas I, 28)», «(copla 2325)» que el cuerpo da en la frase (F7); preguntas 9,4 y exclamaciones 9,4 por 10.000 (las de la cita de Rosalía en S37-S38); rayas 37,7 (dentro); frases que abren con la palabra de la anterior 5,4 % (dentro) |
| 9 | Legibilidad y complejidad | M | C | Fernández Huerta 88,3 (p90 del canon 86,4; p90 de URS 87,5) con INFLESZ 60,4 (dentro del corredor 51,6-70,1): más fácil que el canon por el verso corto y la traducción llana; sílabas por palabra 1,9 (en el p10) y palabras de 4+ sílabas 8,6 % ↓ |
| 10 | Pragmático | L (O) | O | lectura preparada en 2.1 |
| 11 | Discurso | L (O) | O | lectura preparada en 2.1 |
| 12 | Intención | L (O) | O | lectura preparada en 2.1 |
| 13 | Narratológico | M parcial | C | tercera persona 98,0 %; la primera (1,0 %) y la segunda persona (1,0 %) son verbos de las citas traducidas, no de la voz de la pieza («intento», «gobiernas» y «eches»); diálogo 0; sujeto «nombre propio» 26,3 % (dentro): Lucrecio, Horacio, Ovidio, Lorca, Unamuno, Mujika, Gerediaga. Narrador: la voz que presenta el verso y anota quién dice «naturaleza» (lectura mía) |
| 14 | Estilometría | M | C | Delta de Burrows al perfil medio de UR **0,62** (aviso > 0,7; mediana de URS 0,52, p90 0,66, máxima 0,95); obras más cercanas (no informan): *Zalacaín* 0,75, *Aurora roja* 0,77, Martín Santos 0,78 |
| 15 | Sentimiento | — | N | no se aplica (el léxico de polaridad falsea ironía, mito y vocabulario técnico; la urgencia de The Clash se mide por las filas 65 y 58) |
| 16 | Entidades (NER) | M | H | **entidades 8,5 por 100 ↑** (p90 7,4; p90 de URS 8,5), **otras entidades 4,6 ↑** (p90 3,0), **frases con entidad o cifra 97,4 % ↑** (p90 83,3) y **cifras 2,4 por 100 ↑** (p90 0,5; p90 de URS 1,4): casi cada frase lleva un nombre de obra o un lugar de verso (F7); personas 3,1 y lugares 0,7: dentro |
| 17 | Sinteticidad | M parcial | H | **ráfaga CV 0,4 ↓** (p10 0,5; el p10 de URS es 0,4): frases largas y de longitud parecida (media 27,8 palabras; 14 de 53 por encima de 40 y 2 de 8 o menos); salto medio entre frases 0,5 (dentro); secuencias de 4 palabras repetidas 1,2 % (dentro). Perplejidad: no medida |
| 18 | Plantillas | M | H | esqueleto repetido 0,0 % (alarma 8 %: no salta); **dos primeras palabras repetidas 15,8 % ↑** (p90 8,2): es la apertura «En + autor u obra» (12 frases: F4) y «Según + autor» (3); 4-gramas repetidos 1,2 %: dentro |

Recuento de los 18: C 3 (9, 13, 14), H 9 (1, 2, 3, 4, 5, 8, 16, 17, 18), O 5 (6, 7, 10, 11, 12), N 1 (15). Falsos positivos conocidos: «primera y segunda persona 1,0 %» (el «intento» y el «gobiernas» de la traducción de Lucrecio y el «eches» de la de Horacio: voz de la cita); «paréntesis 150,7» (los lugares de verso); «preguntas y exclamaciones 9,4» (la pregunta de la ficha y el «¡Oh, mi amigo el invierno!» de la cita de Rosalía).

### 2.1 · Las cinco filas de Luis: lectura preparada y propuesta (la firma es de Luis: cumple · no cumple · fricción)

**Textos fijos de contraste.** Epígrafe: «Tras cualquier cobardía se esconde el miedo a pensar». Primer párrafo de la Introducción: UR/ura, «el euskera opera como la caja negra de una humanidad en colisión permanente… una posible cosmogonía paleolingüística y su posterior usurpación sistémica: la 'T'».

**6 · Semántico.** Términos con más de un sentido: (1) **«natura» / «naturaleza» / «Naturaleza»** (S1-S46): la palabra latina y medieval *natura*, la Natura personificada de Alain de Lille y del *Roman de la Rose*, la «naturaleza» del castellano moderno (la que reúne la ficha de Rosalía) y la «Naturaleza» con mayúscula de Lorca son cuatro usos que la pieza distingue por el contexto y anuncia en S2 («anota quién dice “naturaleza”»), pero que ninguna frase declara juntos; la pieza escribe «natura» con y sin cursiva según el lugar (como NATURFILOLOGÍA I y II). (2) **«paisaje»**: lo que el caracol contempla (Lorca, S34), el «paisaje ideal» de Curtius (S19), los «paisajes interiores» de Gerediaga (S44) y el libro *Paisajes* de Unamuno (S39-S40): cuatro sentidos, todos con su autor en la frase. (3) **«pestaña»** (S2): la pieza se nombra con una palabra de la estructura de NAT que el libro impreso no explica. (4) **«lectura»** (S46, S55): «UR lee» (la lectura declarada de la pieza) frente a «lectura de los críticos» (la ajena): el contexto las separa. (5) **«poema»** (S3, S36, S43 «poemario»): el de Lucrecio, el de Rosalía, el de Lorca; sin ambigüedad real. (6) **«UR»** (S46): la lectura que se declara en una frase; coincide con el glosario. Propuesta: **fricción** (F1: «pestaña»; el uso de «natura» sin declarar). Carga que conserva: el contraste entre quien dice «naturaleza» (el poema) y quien lo comenta.

**7 · Temático.** Tema principal: qué palabra pone cada tradición poética (latina, medieval, castellana, vasca) para lo que nace y quién la pone, el poema o su comentarista (S1-S2). Subtemas: (a) poesía latina ([P2]-[P6], 451 palabras: Lucrecio, Virgilio, Horacio y Ovidio; natura como sujeto que obra); (b) poesía medieval ([P7]-[P11], 397 palabras: Alfonso X, Gómez-Chacón y la Natura personificada, el *Libro de Alexandre*, Dante); (c) poesía en castellano ([P12]-[P14], 223 palabras: Lorca, Rosalía, Unamuno); (d) poesía en euskera ([P15]-[P16], 156 palabras: Mujika, Gerediaga y la frase de UR); (e) Jung y Lacan en la cultura popular ([P17]-[P18], 206 palabras: Jung en cuatro obras y un sueño; Lacan por sus intérpretes). Los cinco `<h4>` cubren (a)-(e). **Deriva:** (e) no habla de *natura* ni de verso ni de lo que nace, y viene después de la frase de UR que cierra (d) (S45-S46); es el 14 % del cuerpo. Dato huérfano (29): las cinco cifras de Volpini (S27-S28: F2). Propuesta: **fricción** (F3, F2). Carga que conserva: la distinción entre el poema que dice naturaleza y el comentario que la dice por él (S2, S36-S38).

**10 · Pragmático.** Marcadores: imperativos 0,0 por 10.000, segunda persona 1,0 % y primera 1,0 % (verbos de las citas traducidas), cautelas formales 1 (fila 64). Frases que se justifican o explican el texto: S2 («Esta pestaña sigue natura… y anota quién dice…»: F1), S52 («la atribución queda como afirmación de la guía»: C12) y S54 («según resúmenes de buscador»: F3). Encuadre: S46 es la única frase de UR (una sola, decisión de Luis). Presupone un lector que conoce lo que es UR (glosario) y que *natura* viene de *nacer* (no está en ninguna entrada: C13). Propuesta: **cumple** una vez aplicada C12 y decidida F1. Carga que conserva: la declaración del estatus de las dos atribuciones (la guía y los críticos), que sigue en «la guía de estudio atribuye» y en S55.

**11 · Discurso.** Voz: casi todo es voz de estudios y de textos primarios con atribución nombrada (Lucrecio, Horacio, Ovidio, Buisel, Disalvo, Gómez-Chacón, Fuentes, Frangi y Volpini, Lorca, Rosalía de Castro, Villar Ezcurra, Esnaola, Oleaga y Blanco, Mujika y Gerediaga); la voz propia aparece en S1-S2, S5-S7, S9, S18, S34-S35, S40-S41, S45-S47 y S53. Vocabulario cargado y poder: «el sol castellano está castigando la tierra vasca» (S42: cita de Mujika, atribuida), «Vicario General del Creador» (S23: Chaucer) y «divina quietud» (S34-S35: Lorca): todos con autor en la frase. Sesgo y atribución: S45 atribuye a «los poetas de todas las lenguas» lo que cuatro lenguas sostienen (C9); S23 quita «una especie de» (C5); S55 («lectura de los críticos») no nombra a ningún crítico y S54 apoya a Fisher en resúmenes de buscador (F3, V10); Wikipedia ((14), (15)), GradeSaver ((15)) y la ficha escolar de Oxford ((11)) son fuentes de segunda mano declaradas en su entrada. Propuesta: **fricción** (C9, C5, F3, V9, V10). Carga que conserva: la atribución nombrada de cada cita y la ficha escolar como el «comentario» que dice naturaleza.

**12 · Intención.** Dominante: **informar** (qué palabra dice cada poeta y qué dice el comentario); subordinada: **argumentar** (S45-S46: los verbos de natura son los de nacer y UR lee ahí la acción). Contraste con el epígrafe: la pieza dice sus límites sin esconderlos («según un estudio», «según Gómez-Chacón», «la atribución… de la guía», «es lectura de los críticos»); es una pieza sin cobardía de dato. Contraste con la Introducción: activa el fonema (`ur` en *natura*, *naturaleza*, *lurra*, *Urdin*) y la usurpación solo en la cita de Mujika (S42); la 'T' no aparece. Registro: marca `(*-red)` aún abierta; propuesta como fila 4. Propuesta: **cumple**.

**Fila 85 · Inventario de imágenes (qué imagen tiene fuerza descomunal lo decide Luis):** «Los versos de Lucrecio devuelven el nacimiento a la palabra por otro lado» (S6); «la naturaleza como artífice» (S7); «allí natura obra como una persona: avisa, da, ordena» (S12); «naturam expelles furca, tamen usque recurret» (S13, de Horacio); «una quietud divina que da fe» (S35); «la palabra falta en los versos» (S36); «Naturaleza es la palabra con que la ficha reúne todo eso» (S38); «UR lee en esos verbos la acción de nacer que la palabra lleva dentro» (S46). Ninguna es de relleno: todas llevan un dato verificable.


## 3 · Concordancia de palabras (recorrido 3)

**(i) `ur` y 'T'.** Cuerpo: 87 `ur` rojos (85 `ur`, 1 `Ur`, 1 `UR`); glosa: 57 (51 `ur`, 4 `UR`, 2 `Ur`); `ur` sin marcar: 0; `<span>` desequilibrados: 0; «rojos que no son `ur`»: ninguno. 'T': **0 apariciones** en el cuerpo y en la glosa (nada que poner entre comillas). El `UR` suelto del cuerpo es el de S46 («UR lee…»), agente que lee, en redonda y en rojo (Norma 16: nunca en cursiva); los de la glosa son los de `[UR] + E=mc²` del pie y los de los títulos de NAT.

**(ii) Palabras de contenido repetidas (cuerpo, 4 o más casos; la herramienta y mi recuento), con sentencia (27):**

| palabra | casos | sentencia |
|---|---|---|
| naturaleza (+ Naturaleza) | 30 | absuelta: es el tema |
| natura (+ naturae, naturas) | 27 + 5 | absuelta: es el tema; en latín, medieval y castellano la palabra es la misma |
| palabra | 9 | absuelta: «la palabra» es el objeto del estudio (S3, S6, S8, S18, S26, S36, S38, S40, S46) |
| paisaje / paisajes | 7 | absuelta: es el contraste de «naturaleza» en Lorca, Curtius, Gerediaga y Unamuno (cuatro sentidos, cada uno con su autor) |
| libro | 6 | **señalada**, sin hallazgo: «libro V» (S5, S6), «libro X» (S25), *Libro de Alexandre* (S24), *Libro de poemas* (S33) y «El libro se llama Paisajes» (S40); ninguno es UR ni el libro de UR (fila 17) |
| llama / llamaron | 6 | absuelta: son los nombres que cada poeta da (S14, S17, S23, S29, S34, S40); S34 y S40 son «llama paisaje» y «se llama Paisajes» (sentidos distintos) |
| versos | 5 | absuelta: es el material |
| Lucrecio / rerum / poema / cosas / hace / arte | 5 cada una | **señaladas**: «hace» ×5 (S5 «hace de natura un sujeto», S20 «hace de Natura un personaje», S31 la traducción «hace la naturaleza», S45 ×2); «hace» es verbo de poca carga (21); C4 lo cambia a «hizo» en S20 y S45 se queda («hace nacer»: es la definición) |
| dios / diosa | 5 | absuelta: Dios creador (S21, S29, S30), la diosa naturaleza (S19) |
| poetas | 4 | absuelta: S2, S10, S41, S45 |
| creador / creadora / creadores | 4 | absuelta: S5 (*creatrix*), S23, S29, S48 («los creadores» de Jung: otro sentido; C10 lo mantiene) |
| titulado / titula | 4 | **señalada**, sin hallazgo: S8, S36, S39, S43: cuatro títulos de obras, uno cada vez |
| divino / divina | 4 | absuelta: la «divina quietud» (S34-S35) y el «divino intelecto» (S30) son dos citas |
| Lacan | 4 | absuelta: es el tema de [P18] |
| obra / obran (verbo) | 3 | absuelta: «obra» (S5, S12) y «obran» (S42) son la idea de la pieza: natura obra como una persona |
| quien | 2 | absuelta (13 por 10.000; el tic de la 33 es ≈92): «quien lo comenta» (S2) y «quien nace y hace nacer» (S45) son relativos con sentido genérico |

Vigiladas: «cuerpo» 0; «memoria» 0; «alguien» 0; «a veces» 0; «por cierto» 1 (S32, dentro de la traducción: *Natura certo*); «hoy» 0.

**(iii) Términos propios contra el glosario y la Norma 49.** `UR` 1 caso con la grafía del glosario (S46); 'T' 0; «URbe»: 0; «memoria»: 0.

**(iv) Ortografía, concordancia y tipografía (63).** Espacios dobles 0; falta espacio tras punto 0; comillas rectas 0; «»: 101 abiertas y 101 cerradas; paréntesis 65 y 65; ¿?: 1 y 1; ¡!: 1 y 1. **Llamadas antes del signo: las 16.** Acentos en desuso 0. Comillas tipográficas “ ” ×2: las inglesas internas del título de Fuentes en la entrada (8), correctas dentro de angulares (Norma 63.2). Tres puntos ASCII ×1 («señor... Lo junguiano»): es la elipsis de la cita de la Wikipedia en la entrada (15). Decimal con punto ×1 («CC BY-NC-ND 4.0»: nombre de la licencia). «Mayúscula tras coma o minúscula tras punto» ×2: «ed. de Arias Bonet» y «ed. de Mettmann» (abreviatura; falsos positivos). Léxico desconocido: 138 palabras (citas latinas, italianas, vascas y de la edición del *Libro de Alexandre*, más nombres de autores); sin errata de letra en el cuerpo. Grafías medievales citadas («assi cuemo», «sobrel», «querié», «crïaturas»): citas literales con fuente (63.3 b): F10. Palabras a verificar en el DLE (no medida): «junguiano», «lacaniano», «poemario», «artífice».

**(v) Nombres propios, cifras y fechas del cuerpo contra la glosa.** La herramienta detecta 136 (85 con respaldo en su entrada, 23 en otra entrada, 28 sin glosa); el cotejo completo, afirmación por afirmación, está en el apartado 7. Sin glosa: **Genio** (S20: K20), **Séneca** y **Lucano** (S10), **Alejandro** (S24: popular), **Virgen** (S17), **Vita Nuova**, **Convivio** y **canto VIII del Paraíso** (S27-S28: V2), **Beatles** y **Jodorowsky y Moebius** (S48: V9) y **Lynch y Matrix** (S54); los lugares de verso que la herramienta lista (21, 25, 629, 1117, 252, 56, 49, 50…) son los de las citas y están comprobados contra The Latin Library en los casos latinos (apartado 7). 6 cabeceras de entrada no son palabra del cuerpo («Buisel sobre Virgilio», «Buisel sobre Horacio», «Buisel sobre Ovidio», «Fuentes: Libro de Alexandre», «Frangi y Volpini: Dante», «Jung en la cultura popular»): convención «Fuente: tema» de la serie NAT (18.7).


## 4 · Baroja-Orwell, de corrido (recorrido 1; Norma 36 con los moldes de la 59 y la 60)

**Declaración.** Es lectura mía del texto entero, cuerpo y glosa, de una sentada; **no he leído a Baroja ni a Orwell para compararlos** (los PDF del canon están fuera del repositorio) y las cifras del corredor del apartado 2 son del caché, no de esta lectura. Registro de la pieza: sin fijar (`(*-red)`); la leo como antología comentada de investigación abierta con una lectura de UR declarada en una frase.

**Lo que funciona (conservar).** La pieza se parece a un cristal de ventana en su mejor parte: cada afirmación va pegada a un verso con su lugar y su traducción, y el símbolo llega anclado en un objeto verificable (36.1): primero el verso, después la lectura. Las mejores páginas son las que dejan hablar al poema: el caracol de Lorca que contempla «el paisaje» mientras la Naturaleza con mayúscula le da fe (S33-S35: comprobado hoy contra el poema, que termina como empieza); la ficha de Rosalía que dice «naturaleza» donde el poema solo nombra aguas, árboles, bruma, charcos y una gaviota (S36-S38: también comprobada contra el poema); y Horacio, con treinta y cinco veces *natura*, solo una en una oda y las otras donde «obra como una persona» (S11-S13: los 35 recontados en The Latin Library). La honestidad del estatus («según un estudio», «según Gómez-Chacón», «la guía de estudio atribuye», «es lectura de los críticos») sostiene la tesis de S2: quien dice «naturaleza» es el poema o es quien lo comenta.

**Lo que no funciona, en el orden en que se oye.**
1. **El mismo movimiento en cada párrafo.** «En + autor u obra, …» abre 12 de 53 frases y «Según + autor» 3; el catálogo suena a catálogo (F4). Es el método de la pieza (un autor, un verso, una traducción) y a la tercera sección es previsible.
2. **El latín cargado de lugares.** Verso en latín, lugar entre paréntesis y traducción en la misma frase: 14 de 53 frases pasan de 40 palabras y solo 2 llegan a 8 o menos; el oído busca un respiro que no hay (filas 58 y 65). Las frases más largas son las de la cita (S4, S13, S30, S42, S44, S48-S52, S54), todas bajo 58.
3. **Cifras y lugares.** 6 años y 29 cifras en el cuerpo: los lugares de verso son el aparato del que cita; las cinco cifras de Volpini (S27-S28) y los años de edición (1921, 1902) son ficha (F7).
4. **La última sección.** «Jung y Lacan en la cultura popular» (S47-S55) no sigue el hilo de *natura* ni del verso y viene después de la frase de UR que cierra el euskera; su fuente es la Wikipedia, una guía de estudio y resúmenes de buscador (F3).
5. **Lo que el cuerpo da y la entrada no trae.** 19 citas entrecomilladas (sin contar las traducciones de la propia pieza) y dos datos (el fuego artesano, Genio) no están en ninguna entrada, y la entrada (11) llama poema al libro de Rosalía (apartado 7).
6. **El resumen de S45.** Los cuatro verbos «parir, criar, gobernar, renovar» recapitulan lo ya narrado antes de la frase de UR (F11), y «todas las lenguas» desborda las cuatro lenguas de la pieza (C9).
7. **Un molde de apertura de sección.** Cada sección empieza por el autor y su obra y acaba con un verso o una cita; no hay cierre de sección que resuma, salvo S45.

**Veredicto de recorrido 1 (sin porcentaje):** no hay voz hueca ni falsa; hay una apertura en molde, una sección que se sale del hilo, un resumen que desborda sus fuentes, diecinueve citas que las entradas no traen y un error de dato en una entrada (el poema de Rosalía). Nada de lo anterior rebaja la carga mitopoética si se corrige el molde y no la imagen (Norma 48, escalón 2). Ningún cierre con más solemnidad que un tendero cerrando la persiana (36.4): S55 es el cierre más modesto posible.


## 5 · Línea por línea (recorrido 2): veredicto de cada frase

Cada frase se contrastó con las filas L y S; «sin hallazgo» significa que ninguna fila L o S levanta bandera. Numeración de la batería (S1 a S55; **S48-S49 y S51-S52 son una sola frase cada una**, partidas por «Sgt.» y por «señor.» dentro de la cita: 53 frases reales); palabras sin contar las llamadas. «>40» = 14 de 53 frases (26,4 %); «>58» = ninguna (máximo S54 con 55). Párrafos [P1] a [P18] (los 5 `<h4>` no cuentan como párrafo; [P1] es la entradilla). Los códigos remiten a los apartados 6, 7 y 9 (C = corrección, F = fricción, K = cotejo, V = verificar, M = cursiva); «(n)» = la entrada de glosa que respalda la frase. El hallazgo repetido se cuenta cada vez (II.4). Tras el recorrido, la **pasada de sentido** (¿quién hace qué, para qué, tiene sentido?): casi todas las frases de atribución tienen un actor que puede hacer lo que se le atribuye (Lucrecio, Horacio, Ovidio, Gómez-Chacón, Volpini, la ficha, el poema); las que dudan son S2 (la «pestaña» que «sigue» y «anota»: F1), S9 («lo que busca» el estudio: C3), S45 («los poetas de todas las lenguas»: C9), S50 («un sueño suyo»: C11) y S52 («la atribución queda…»: C12).

| Frase | Párrafo | Palabras | Veredicto |
|---|---|---|---|
| S1 | [P1] | 14 | sin hallazgo: tesis de la pieza (cada lengua dice lo que nace a su manera); sin llamada; K01. |
| S2 | [P1] | 27 | **H**: narra el recorrido del texto («Esta pestaña sigue natura…, y anota…») y llama «pestaña» a la pieza (XXV; Luis: las frases no narran el recorrido); dos puntos cláusula + cláusula (42 bis); «quien» ×1. F1. Cruza 3, 27, 81. |
| S3 | [P2] | 14 | sin hallazgo: dos puntos anuncian el título de la obra (se quedan); K02. |
| S4 | [P2] | 45 | sin hallazgo: *quae quoniam rerum naturam sola gubernas* (I, 21) y *quos ego de rerum natura pangere conor* (I, 25) comprobados hoy en The Latin Library (I, 21 y I, 25); la traducción deja fuera *quoniam* («que gobiernas tú sola…»); 45 palabras. K03. |
| S5 | [P2] | 44 | **H**: «conservatrix sui» sin traducción (C1); *rerum natura creatrix* (I, 629; II, 1117) y *natura gubernans* (libro V) comprobados (el libro V no lleva número en la cita); «hace de natura un sujeto que obra»: «hace» (21); 44 palabras (48 tras la corrección). K04. Duplica NATURFILOLOGÍA II (línea 3542): F5. |
| S6 | [P3] | 32 | sin hallazgo de norma; [P3] sin llamada (la cubre (1): «Libros I, II y V»); *tellus ipsa parit naturaque daedala rerum* comprobado (libro V, sin número en la cita); «devuelven el nacimiento a la palabra por otro lado» es la primera imagen de la pieza (fila 85). K05. Duplica NATURFILOLOGÍA II y III (F5). |
| S7 | [P3] | 28 | **H**: «daban» (Norma 2), dos puntos de explicación en un párrafo con otro dos puntos (42 bis), «el fuego artesano» sin entrada (C2, C13); «parere, “parir”» y «daedala, “ingeniosa, hábil”»: traducciones de la pieza (V11); la traducción de *daedala* difiere de las de NATURFILOLOGÍA I («ingeniosa») y NATURFILOSOFÍA III («artesana de las cosas») (F5). K06, K07. |
| S8 | [P4] | 24 | sin hallazgo: «un estudio titulado “Natura en las Églogas IV y V”» (título truncado de la entrada: «…de Virgilio»); que las dos églogas no llevan *natura* está comprobado en The Latin Library (0 apariciones de *natur-* en Églogas IV y V); apertura «En» (F4); M5 (*Églogas*). K08. |
| S9 | [P4] | 20 | **H**: «Lo que busca es la “naturaleza maravillosa”…»: la cita y «lo que es, más que quién es» no están en la entrada (2) (C14; V4); dos puntos de aclaración (C3); 3 «que». K09. |
| S10 | [P5] | 29 | **H**: «según un estudio, “por ser un concepto que tiende a la abstracción”»: la entrada (3) remite a «la cita sobre la abstracción» sin traerla (C15); «de Virgilio a Séneca o Lucano» (Lucano sin identificar: F9); la cita es de Buisel (3). K10. |
| S11 | [P5] | 31 | sin hallazgo: «treinta y cinco veces y solo una en una oda» comprobado (35 en The Latin Library: Odas 1, Sátiras 24, Epístolas 6, Arte poética 4); *non sordidus auctor naturae verique* (Odas I, 28): en la edición va tras «iudice te» (la cita lo omite); 3 «y» (dos son numerales). K11. M2. |
| S12 | [P5] | 29 | sin hallazgo: «las otras treinta y cuatro están en las Sátiras y las Epístolas» comprobado (24 + 10, con el Arte poética como Epístola II, 3); «avisa, da, ordena» corresponde a *monet*, *dedit*, *iuberet* y *imperet* en The Latin Library; «en el verso llano de la conversación» es lectura de la pieza (no está en la entrada). K12. M2. |
| S13 | [P5] | 49 | sin hallazgo: *cognatos, nullo natura labore quos tibi dat* (Sátiras I, 1, 88-89) y *naturam expelles furca, tamen usque recurret* (Epístolas I, 10, 24) comprobados (en la edición el verso lleva mayúscula inicial); dos puntos de cita y punto y coma de contraste (se quedan); 49 palabras. K13. M2. |
| S14 | [P6] | 42 | **H** (M1): *unus erat toto naturae vultus in orbe, quem dixere chaos* (I, 6-7) comprobado; «que la usa poco fuera de las Metamorfosis» no está en la entrada (4) (V4); apertura «En» (F4); *Metamorfosis* sin cursiva. K14, K15. |
| S15 | [P6] | 24 | sin hallazgo: *hanc deus et melior litem natura diremit* (I, 21) comprobado; traducción «un dios y una naturaleza mejor zanjó esta disputa» (singular, como el verbo latino). K15. |
| S16 | [P6] | 40 | sin hallazgo: *nec species sua cuique manet, rerumque novatrix ex aliis alias reparat natura figuras* (XV, 252-253) comprobado, con *reparat* (la entrada (4) dice que el estudio escribe *reddit*); cierre del párrafo con un verso, no con una consigna. K15. |
| S17 | [P7] | 44 | **H**: la Partida, la cantiga 179 y «médica»: la entrada (5) nombra las fuentes y no trae las citas (C17; V5); «Alfonso X» sin siglo (decisión de la fecha de memoria retirada: borrador, Reservas). K16, K17. |
| S18 | [P7] | 10 | sin hallazgo: inferencia de la pieza (castellano en la Partida, gallego-portugués en la cantiga); heurística de la 47 marca «La palabra» como sujeto abstracto: es una definición (47.2). K18. |
| S19 | [P7] | 25 | **H**: Curtius sin identificar en la frase (F9); los dos capítulos («La diosa naturaleza», «el paisaje ideal») no están en la entrada (5) (C17); «de Ovidio al Roman de la Rose» sin respaldo en `FUENTES.md` (V5). K19. |
| S20 | [P8] | 43 | **H**: «hace»/«recupera» para hechos con fecha (C4, y C18 en la entrada); «acompañada de su confesor Genio» y «El lamento de la Naturaleza» no están en la entrada (6) (K20; V3); 810 AP y 790 AP coinciden con 1140 y 1160 de la entrada; 43 palabras. |
| S21 | [P8] | 10 | sin hallazgo: «la intermediaria entre Dios y el mundo» es la cita de (6) sin comillas; «En ellas» = las tres obras; apertura «En» (F4). K21. |
| S22 | [P8] | 31 | sin hallazgo: «martillea sin descanso para renovar todos sus seres con nuevas generaciones» y el Arte que no logra hacer seres vivos, en (7); sujeto elidido (Natura); apertura «En» (F4). K22. |
| S23 | [P8] | 24 | **H**: «es una panadera» frente a «una especie de panadera» de (7) (C5); «Vicario General del Creador» y «más de mil moldes» coinciden con (7); 675 AP sin fecha en calendario en la entrada (coherente). K23. |
| S24 | [P9] | 33 | **H**: las dos citas del Alexandre (copla 2325) no están en la entrada (8) (C19); «se irrita» es lectura de la pieza (V6); 3 «que»; apertura «En» (F4); *crïaturas*, *querié* son grafía de la edición (F10). K24. |
| S25 | [P9] | 13 | sin hallazgo: «adapta el libro X de la Alexandreis» coincide con (8) (versos 6-30 del libro X). K25. |
| S26 | [P10] | 5 | sin hallazgo de norma: afirma «abunda» y S27 da los números; apertura «En» (F4). K26. |
| S27 | [P10] | 30 | **H**: «aparece» (C6); cinco cifras exactas de Volpini sin entrada que las traiga (C20; F7; V2); [P10] sin llamada (F2). K26. |
| S28 | [P10] | 9 | **H**: «aparece» (C7); «seis veces en el canto VIII del Paraíso» no consta en `FUENTES.md` ni en ninguna entrada (V2); *Paraíso* sin cursiva (M3). K26. |
| S29 | [P10] | 17 | sin hallazgo de norma: *natura naturans* y *natura naturata* traducidos en la frase (29); la lectura «Dios creador» consta en `FUENTES.md` como de Volpini; «natura naturata… lo creado» no consta (V2). K26. |
| S30 | [P11] | 41 | **H** (V1): *come natura lo suo corso prende / dal divino intelletto e da sua arte* es, en la numeración habitual de la *Commedia* que recuerdo, *Inferno* XI, 99-100 (la pieza dice 97-99, cifra de Frangi, sin cotejar); «curso» ×2; *Inferno* sin cursiva (M3). K27. |
| S31 | [P11] | 22 | **H** (V1): *il vinco d’amor che fa natura* (*Inferno* XI, 56): el texto que recuerdo dice «lo vinco», no «il vinco»; sin cotejar con una edición. K27. |
| S32 | [P11] | 40 | sin hallazgo de norma: *Natura certo, quando lasciò l’arte / di sì fatti animali, assai fé bene* (*Inferno* XXXI, 49-50, de memoria coincide); «puede dejar de serlo» es lectura con verso delante (32, caso 3); «por cierto» de la traducción; el gerundio que marca la herramienta es *quando* (falso positivo). K27. |
| S33 | [P12] | 16 | sin hallazgo: *Los encuentros de un caracol aventurero* está en *Libro de poemas* (1921), comprobado en es.wikisource (el poema lleva «Diciembre de 1918 (Granada)»); apertura «En» (F4). K28. |
| S34 | [P12] | 41 | sin hallazgo: los árboles, la mañana quieta, el vaho sobre las sementeras y las arañas con «sus caminos de seda» están en los versos; «divina quietud» y «le dio valor y fe» exactos; «Llama paisaje a lo que el caracol contempla» es lectura de la pieza (el poema dice «El paisaje contempla» dos veces y «Naturaleza» una); 3 «que»; 41 palabras. K29. |
| S35 | [P12] | 28 | sin hallazgo: el poema termina como empezó: «Y el caracol, pacífico / Burgués de la vereda, / Aturdido e inquieto, / El paisaje contempla» (el cuerpo omite «aturdido e inquieto»); «da fe» sustituye a «le dio valor y fe» (omite «valor»); «contemplando» es gerundio de simultaneidad (se queda). K30. |
| S36 | [P13] | 26 | sin hallazgo en el cuerpo: *En las orillas del Sar* es el libro (1884) y los versos son los de «Ya no mana la fuente, se agotó el manantial» (es.wikisource); el poema no lleva *natur-*, como dice la frase; la entrada (11) llama poema al libro (C21); apertura «En» (F4). K31. |
| S37 | [P13] | 45 | sin hallazgo: las aguas cenicientas, los árboles desnudos, los montes cenicientos, la bruma parda, las nubes, la lluvia, el viento, los charcos y la gaviota están en el poema; «los airados elementos» y «¡Oh, mi amigo el invierno!» exactos, pero no en la entrada (C21); enumeración de 9 datos comprobados (36.7: se queda); 3 «y». K32. |
| S38 | [P13] | 20 | sin hallazgo de norma: la frase de la ficha («¿Qué elementos de la naturaleza participan en la escena?») no está en la entrada (11) (C21; V12); sujeto «la ficha» es actor; dos puntos de cita. K33. |
| S39 | [P14] | 32 | sin hallazgo de norma: «La Flecha», el ensayo y «naturaleza risueña y amable» están en (12); «en sus escritos de viaje» no (V7); (1902) es año de edición (F7). K34. |
| S40 | [P14] | 15 | **F6**: repite S39 («Paisajes», «ensayo… naturaleza») para dar el contraste; «El libro» es el de Unamuno, no UR; «viene» como «figura» (Norma 3, familia). K35. |
| S41 | [P15] | 13 | **H**: «lo mismo» sin antecedente (C8); apertura «En» (F4). K36. |
| S42 | [P15] | 48 | **H**: los tres versos de Mujika no están en la entrada (13) (C22; V8); «en sus poemas los elementos obran como personas» se apoya en un solo verso (S42, el sol castellano); 48 palabras. K37. |
| S43 | [P15] | 9 | sin hallazgo: «Natura berriak, “naturas nuevas”» coincide con (13). K38. |
| S44 | [P15] | 49 | **H**: las dos citas de la entrevista no están en la entrada (C23; V8); «dice» en presente (voz de un autor: Norma 2); apertura «En» (F4); 49 palabras; la primera cita lleva «no es un árbol: son palabras humanas» dentro (cita de otro: la Norma 1 no la toca). K39. |
| S45 | [P16] | 23 | **H**: «de todas las lenguas» desborda las fuentes (C9); recapitula los verbos de las secciones anteriores (mini-resumen: F11); «quien nace y hace nacer» (relativo genérico). K40. |
| S46 | [P16] | 14 | sin hallazgo de norma: única frase de UR (decisión de Luis); «la acción de nacer que la palabra lleva dentro» supone *natura* de *nasci*, que ninguna entrada dice (C13); es lectura declarada (13). K40. |
| S47 | [P17] | 10 | sin hallazgo de norma: apertura de sección que anuncia el contraste (Jung y Lacan, dos presencias); la sección entera es F3. — |
| S48 | [P17] | 10 | **H**: «aparece» (C10); la herramienta parte la frase en «Sgt.» (S48-S49: una sola frase de 51 palabras); enumeración de seis presencias con dato cada una (se queda); *Sgt. Pepper’s*, *Synchronicity*, *Ænima*, *El Incal*, *Persona* ya en cursiva; «Jodorowsky y Moebius» no está en (14) (V9). K41. |
| S49 | [P17] | 41 | (continuación de S48, falso corte de la herramienta). |
| S50 | [P17] | 19 | **H**: «Un sueño suyo»: antecedente lejano (C11); «Liverpool es el estanque de la vida» y la estatua de 1987 coinciden con (14). K41. |
| S51 | [P17] | 25 | sin hallazgo de norma: «un soldado» = Joker (entrada (15)); «la dualidad del hombre. Lo junguiano, señor» es la traducción del inglés de la entrada (la Wikipedia da la réplica más larga); apertura «En» (F4); 53 palabras (S51-S52 unidas). K42. |
| S52 | [P17] | 28 | **H**: «y la atribución queda como afirmación de la guía» (C12); «Herr» y «Kubrick»: Herr sin identificar (F9). K42. |
| S53 | [P18] | 7 | sin hallazgo de norma: tesis de [P18] en 7 palabras (frase corta ganada: abre la sección; no hay otra más breve en la pieza). |
| S54 | [P18] | 55 | **H**: «según resúmenes de buscador» (F3; XXV y 18.3), «Matrix» sin cursiva (M4); el libro de Žižek y *The Pervert’s Guide to Cinema* coinciden con (16); la parte de Fisher solo la apoyan «resúmenes de buscador» (V10); 55 palabras (máximo del cuerpo). K43. |
| S55 | [P18] | 11 | **F3** (K44): «lacanianos» entre comillas y «los críticos» sin nombre ni entrada; cierre modesto (36.4: cumple). |

## 6 · Hallazgos en las cuatro categorías de I.5

Los hallazgos de una sola salida (A u O) están en el apartado 9 con su texto exacto; aquí solo las fricciones (más de una salida), las observaciones y lo que hay que verificar contra fuente. Cada uno lleva norma, cita, alcance y motivo.

### 6.1 · Incumplimientos que requieren decisión y fricciones (solo se apuntan, con norma, cita y motivo)

**F1 · S2 · XXV y Luis (las frases no narran el recorrido del texto); 3 y 27 · TEXTO.** Cita: «Esta pestaña sigue natura en los versos, de Lucrecio a los poetas vascos del siglo XX, y anota quién dice «naturaleza»: el poema o quien lo comenta.» Alcance: 1 frase (27 palabras, el 1,8 % del cuerpo). La frase dice qué va a hacer la pestaña, no un hecho del mundo, y llama «pestaña» a la pieza, palabra de la estructura que el libro impreso no explica. Es también uno de los 3 dos puntos de cláusula + cláusula. Salidas: (a) dejarla (la revisó Luis en §342); (b) sustituirla por el hecho que sostienen S33-S38: «De Lucrecio a los poetas vascos del siglo XX, unas veces el poema dice «naturaleza» y otras la dice quien lo comenta.» (afirmativo, sin «pestaña» y sin dos puntos; conserva la pregunta de la pieza); (c) cortarla y dejar S1 como entradilla. Prefiero (b).

**F2 · [P10] (S26-S29) · 18.7 y 50/56 · TEXTO.** Cita: «En Dante la palabra abunda. Según Enzo Volpini, en la Enciclopedia dantesca, aparece tres veces en la Vita Nuova, ocho en las Rime, ciento veintiocho en el Convivio y sesenta y nueve en la Commedia. En el canto VIII del Paraíso aparece seis veces.» Alcance: un párrafo de 61 palabras con cinco cifras exactas y cuatro títulos de obra, **sin llamada**: la entrada (9) que lo respalda llega en [P11]. Salidas: (a) mover la llamada {9} al final de [P10] (queda [P11] sin llamada, cubierta por la misma entrada, como [P3] lo está por (1)); (b) dejarlas como están; (c) generalizar las cifras («más de cien veces en el *Convivio*») y dejar las exactas en la entrada (con C20); decide Luis si la cifra es la escena (la prueba de la 56: ¿pierde fuerza política la frase sin el dato?). Además «seis veces en el canto VIII» no consta en ninguna fuente de `FUENTES.md` (V2).

**F3 · [P17]-[P18] (S47-S55) · 18.3, 61.9, XXV, 13 y VIII ter · TEXTO y GLOSA.** Cita: «Jung y Lacan tienen presencias distintas en la cultura popular»; «Según resúmenes de buscador, Žižek lo usa para leer a Hitchcock…»; «Que Lynch o Hitchcock sean «lacanianos» es lectura de los críticos.» Alcance: 7 frases (S47-S55 de la batería; 14 % del cuerpo) y 3 entradas ((14), (15), (16)). (1) **Deriva:** la sección no habla de *natura* ni de verso, y viene tras la frase de UR que cierra el euskera (fila 7). (2) **Fuentes:** la Wikipedia en español (14), (15), una guía de estudio de GradeSaver (15) y «resúmenes de buscador» (16); ninguna tiene fila en `FUENTES.md` (fila 101) y la Norma 61.9 las admite solo como pista para localizar la fuente. (3) **«Según resúmenes de buscador»** dice cómo se obtuvo el dato y no nombra una fuente que el lector pueda buscar (18.3). (4) **«los críticos»** y **«lacanianos»** (S55) no tienen autor ni entrada. (5) Luis la dejó en la pestaña por decisión (§342; el borrador la marcaba «ubicación definitiva dudosa»). Salidas: (a) dejarla como está; (b) conservar solo lo que tiene fuente buscable (el título del libro de Žižek, la lista de películas de *The Pervert's Guide to Cinema* y los datos de la Wikipedia) y cortar la frase de Fisher y S55 hasta abrir el libro; (c) llevar la sección a la pestaña de Lacan que el organigrama deja por abrir (NATURFILOSOFÍA V, §340). No propongo cuál: es de Luis.

**F4 · Aperturas «En + autor u obra» · 38 y 38.1 bis · TEXTO.** Cita: «En Virgilio, un estudio…» (S8), «En Ovidio, que la usa poco…» (S14), «En ellas es…» (S21), «En el Roman de la Rose…» (S22), «En el Libro de Alexandre…» (S24), «En Dante…» (S26), «En el canto VIII…» (S28), «En Los encuentros…» (S33), «En un poema de Rosalía…» (S36), «En euskera…» (S41), «En una entrevista…» (S44), «En Full Metal Jacket…» (S51). Alcance: 12 de 53 frases (22,6 %); con «Según» (3) y «Para» (1), **16 de 53 abren por preposición (30,2 %; salvaguarda 20 %)** y las dos primeras palabras se repiten en el 15,8 % de las frases (p90 8,2 %). Es el molde de catálogo. Salidas (sin cambiar cifras, citas ni nombres; no todas: la 38.1 bis avisa de que abrir siempre por complemento es otra plantilla): S14 «Ovidio la usa poco fuera de las Metamorfosis, y en ellas natura es primero el caos:»; S24 «La Natura del Libro de Alexandre, «que cría todas las crïaturas…», se irrita porque…»; S36 «Un poema de Rosalía de Castro, de En las orillas del Sar, que una ficha escolar titula «Naturaleza gris», deja fuera la palabra.» Bastaría tocar 4 o 5 de las 12 para bajar del 20 %.

**F5 · [P2]-[P3] (S5-S7) · XVIII-XX 1 («no se duplica contenido en URTZ»), 27 y consistencia de términos · TEXTO.** Cita: «Lucrecio hace de natura un sujeto que obra, con el nombre de agente que Cicerón usa en conservatrix sui: rerum natura creatrix (I, 629; II, 1117)… natura gubernans (libro V)» y «tellus ipsa parit naturaque daedala rerum… daedala, «ingeniosa, hábil»… la naturaleza como artífice». Alcance: el agente en **-trix** (*creatrix*, *gubernans*) y el *conservatrix sui* de Cicerón están en NATURFILOLOGÍA II (líneas 3538 y 3542 de `urtz.html`, con la misma traducción de Cicerón) y *creatrix* en NATURETIMOLOGÍA I (3608); *daedala* está como «ingeniosa» en NATURFILOLOGÍA I (3464) y *daedala rerum* como «artesana de las cosas» en NATURFILOSOFÍA III (4189 y 4229); esta pieza lo traduce «artífice de las cosas» (S6) y «ingeniosa, hábil» (S7). Salidas: (a) dejarlo (cada pestaña se sostiene sola: 55.12 d); (b) unificar la traducción de *daedala rerum* en las cuatro; (c) cortar [P3], cuyos versos ya están en otras pestañas, y dejar a Lucrecio en [P2]. La entrada (1) remite a la pieza equivocada («NATURFILOSOFÍA I») y se corrige en C13.

**F6 · S40 · 46 (palabrería) · TEXTO.** Cita: «El libro se llama Paisajes, y la palabra naturaleza viene en el título del ensayo.» Alcance: 1 frase (15 palabras). S39 ya dice «sus Paisajes (1902)» y «un ensayo titulado «El sentimiento de la naturaleza»»; S40 repite los dos datos para dar el contraste (libro «paisajes», ensayo «naturaleza») y «El libro» es el de Unamuno, no UR. Salidas: (a) cortarla (S39 lleva ya el contraste); (b) dejarla como el golpe de caja del párrafo (el contraste «paisaje / naturaleza» cierra Lorca y Unamuno). Es una imagen (fila 85): decide Luis.

**F7 · Cifras y años del cuerpo · 50 y 56 · TEXTO.** Cita: cinco cifras de Volpini (S27-S28); (1921) y (1902), años de edición (S33, S39); «entrevista de 2020» (S44); «en 1987» (S50); 29 cifras en total según la herramienta, la mayoría lugares de verso. Alcance: 6 años y 29 cifras; la 56.2(c) manda que «el año de edición de un libro… vaya a la glosa o salga», y las entradas (10) y (12) ya los traen. Salidas: (a) dejarlos (el lugar de verso es el aparato del que cita y la fecha de 1987 es la escena); (b) quitar (1921) y (1902) del cuerpo; (c) generalizar las de Volpini (F2). Nada de esto cambia cifras o nombres de ninguna entrada.

**F8 · Entradas (3), (4), (13), (2) · 18.3 · GLOSA.** Cita: «María Delia Buisel, «Natura en Horacio», pp. 159 y siguientes» y ««Natura y metamorfosis en Ovidio», pp. 175-193» (sin volumen ni año); «Arantxa M. Esnaola, «Luis Mari Mujikaren poesiaren aide formal batzuk»» (sin revista ni año); la ficha del volumen de Virgilio (2) «sin confirmar» en `FUENTES.md`. Alcance: 4 entradas. La fuente se nombra pero el lector no puede completar la referencia; el borrador ya lo declaraba en «Reservas». Salidas: (a) dejarlas (autor y título bastan para buscar); (b) completar la referencia cuando el PDF o el catálogo de SEDICI la den (V4, V8); no invento volumen ni año.

**F9 · Nombres sin identificar · 55.12 · GLOSA.** Cita: Lucano (S10), Séneca (S10), Gautier de Châtillon (S25), Bernardo Silvestre de Tours (S20), Alain de Lille (S20), Genio (S20), Curtius (S19), Volpini (S27, identificado como autor de la entrada de la *Enciclopedia dantesca*), Herr (S52), Fisher (S54). Hasford y Moebius aparecen solo en la glosa y en el cuerpo respectivamente. Alcance: 10 nombres; la prueba del lector general (adulto con bachillerato que sabe decir su país o su época) la hace una lectura real, no mi intuición. Salidas: los tres o cuatro que Luis marque reciben un nivel 1 de ocho palabras o menos en la entrada de su llamada (para Lucano, Gautier, Bernardo Silvestre, Alain, Genio, Herr y Fisher serían datos de memoria que habría que cotejar: V3, V9, V10). Los demás se dejan.

**F10 · Registro de excepciones ortográficas · 63.3 (b) y 63.5 · GLOSA y TEXTO.** Cita: «assi cuemo resuscitar muerto o andar sobrel agua», «querié conquerir las secretas naturas», «crïaturas» (citas literales de textos medievales, con su fuente en las entradas (5) y (8)). Alcance: 3 citas. La Norma 63.3 admite «la cita literal de un texto con ortografía antigua, con su fuente» y dice que las excepciones «todas constan en el Registro»; el Registro de 63.5 solo lista «Geroglífico». No propongo cambiar la norma: lo señalo como lo pide la I.1 (la decisión de registrarlas es de Luis).

**F11 · S45 · XXIII (mini-resumen) y 31 · TEXTO.** Cita: «Los poetas de todas las lenguas ponen a natura a hacer lo que hace quien nace y hace nacer: parir, criar, gobernar, renovar.» Alcance: 1 frase, cadena de 4 verbos que repite los de las cuatro secciones anteriores y precede a la frase de UR. XXIII dice que el mini-resumen se elimina sin excepción aunque cumpla una función y que «el cierre real es la frase que declara UR». Salidas: (a) dejarla (es la premisa de «esos verbos» en S46); (b) fundir las dos en una: «UR lee en los verbos que los poetas latinos y medievales dan a natura (parir, criar, gobernar, renovar) la acción de nacer que la palabra lleva dentro.» (una sola frase de UR, de 27 palabras; conserva la cadena y la lectura); C9 corrige el alcance de S45 en cualquiera de los dos casos. Decide Luis.

### 6.2 · Observaciones de alto nivel sin intervención recomendada

- **Una sola frase de UR y ninguna 'T'.** Es el formato V de Luis (una frase de encuadre por pieza); la activación de UR de la fila 16 depende de S46 y del fonema. Sin intervención.
- **Ritmo.** 14 de 53 frases pasan de 40 palabras (26,4 %; canon p90 11,8 %) y 2 de 53 llegan a 8 o menos (3,8 %; p10 del canon 8,2 %): la pieza es de cita (verso, lugar y traducción) y no de urgencia. Ninguna frase pasa de 58. La Norma 33 pide alargar donde faltan frases largas; aquí sobran, pero Luis dijo que el formato es el suyo y no propongo cortes.
- **Lo que queda para NATURPOESÍA II y III** (J.5 Curtius y Lakoff; C.5; Garcilaso, Fray Luis y Machado): el borrador y las notas 342-343 lo dejan para esas piezas.
- **Solape con NATURPOESÍA II** (nota 343): S10 dice que los poetas de Virgilio a Lucano «usan poco *natura*» y la pieza II dedica su primer apartado a Virgilio y a Lucano con *natura* que legisla, crea y manda (6 versos en las *Geórgicas* y 33 en la *Farsalia*, según la nota 343). No se contradicen («poco» es relativo a Lucrecio); se leen juntas y conviene que ninguna de las dos diga «poco» y «mucho» de lo mismo. Sin intervención.
- **La ficha escolar como fuente** del comentario de Rosalía es una decisión de la pieza (S36-S38): el comentario que dice «naturaleza» donde el poema no lo hace es el hallazgo, y la ficha es su fuente. Sin intervención.

### 6.3 · Hallazgos orgánicos sin texto plano

Ninguno. Todos los orgánicos tienen «antes» exacto en el apartado 9.

### 6.4 · Verificar contra fuente (no se dan por falsos; Claude los cierra con los textos cuando estén en el entorno)

- **V1 · Dante, *Inferno* XI.** La pieza cita *come natura lo suo corso prende / dal divino intelletto e da sua arte* como «Inferno XI, 97-99» y *il vinco d'amor che fa natura* como «XI, 56». Lo que recuerdo, sin haberlo podido cotejar (it.wikisource.org responde 403 en este entorno), es que esos dos versos son XI, 99-100 y que el segundo dice «pur lo vinco d'amor che fa natura» (con «lo», no «il»). La cifra y la grafía son las que da Frangi (entrada (9)). **Verificar contra una edición (Petrocchi) antes de decidir.**
- **V2 · Volpini (Frangi).** Los recuentos 3, 8, 128 y 69 constan en `FUENTES.md` (Frangi, leído entero); «seis veces en el canto VIII del Paraíso» no consta en ninguna parte y **natura naturata «al conjunto de lo creado»** tampoco (Volpini solo consta para *natura naturans* = Dios creador). Frangi y Volpini no están en el entorno.
- **V3 · Gómez-Chacón (2023).** Citas «traducidas por la autora» sin cotejar con los originales; «Genio, su confesor» (S20); la década de 1160 para el *Anticlaudianus* (que recuerdo posterior al *De planctu*; de memoria); la fecha del *Roman de Silence* (675 AP); «Vicario General del Creador» y «la mano derecha del todopoderoso Dios» frente al inglés de Chaucer (el *Parlement of Foules* y el *Physician's Tale*).
- **V4 · Buisel.** «naturaleza maravillosa» (S9); «por ser un concepto que tiende a la abstracción» y el adjetivo «líricos» para Virgilio, Séneca y Lucano, que escribieron épica, tragedia y didáctica (S10); «que la usa poco fuera de las Metamorfosis» (S14); *reddit* frente a *reparat* (el PDF no está en el entorno; el cuerpo cita *reparat*, comprobado en The Latin Library).
- **V5 · Disalvo.** «médica» (S17); capítulo de Curtius «de Ovidio al Roman de la Rose» (S19); los capítulos VI y X constan en `FUENTES.md`.
- **V6 · Fuentes (*Libro de Alexandre*).** Que las dos citas sean de la copla 2325 y «se irrita» (S24).
- **V7 · Villar Ezcurra.** «en sus escritos de viaje» (S39).
- **V8 · Esnaola y Oleaga-Blanco.** Los originales vascos y sus traducciones (S42-S44) y «dos poetas del siglo XX».
- **V9 · Wikipedia y GradeSaver.** La sección «Cultura» de «Carl Gustav Jung» y la guía «Themes / Duality» de *Full Metal Jacket*: ambas responden 403 en este entorno; «Jodorowsky y Moebius» (S48) no está en la entrada (14); Herr y Hasford (15).
- **V10 · Žižek y Fisher.** Que el libro *Everything You Always Wanted to Know About Lacan (But Were Afraid to Ask Hitchcock)* sea obra de Žižek o un volumen que él coordina (recuerdo lo segundo, de memoria); la lista de películas de *The Pervert's Guide to Cinema*; que Fisher tome «lo Real» de Lacan «a través de Žižek» (solo «resúmenes de buscador»).
- **V11 · Lewis y Short y el DLE.** *daedala* «ingeniosa, hábil»; «junguiano», «lacaniano», «poemario»: no consultables.
- **V12 · La ficha de Oxford University Press.** El título «Naturaleza gris», la pregunta citada en S38 y si presenta el poema como «En las orillas del Sar»; la ficha no está en el entorno. **Lo que sí comprobé:** el poema es «Ya no mana la fuente, se agotó el manantial» (es.wikisource.org) y los versos de S37 son los suyos.

### 6.5 · Categoría «sin incumplimientos sustanciales»

No aplica: hay incumplimientos que requieren decisión (6.1) y 23 correcciones propuestas (apartado 9). Las filas C de la matriz son las que cumplen.

### 6.6 · Tabla Margarita

Sin críticas externas pendientes. La pieza no ha pasado por la lectura de ocho lectores ni por Perplexity; la revisión de Luis del 18/12 («Revisado, me parece bien»: nota 342) no es una crítica con hallazgos. El ledger de `analisis-editorial.md` no recibe fila nueva.


## 7 · Cotejo cuerpo-glosa (tarea propia de esta pieza)

### 7.1 · Método y resultado

Para cada afirmación factual y cada cita del cuerpo se buscó su respaldo en la entrada de su llamada {n} y, si no está, en las demás. El cuerpo no puede afirmar más que la entrada o la fuente, y toda cita entrecomillada del cuerpo ha de figurar en alguna entrada. Los versos latinos y las fechas se comprobaron además contra la fuente que el entorno permite abrir. **Fuentes abiertas hoy:** The Latin Library (Lucrecio I, II y V; Horacio, todas las obras: *Sátiras*, *Odas*, *Epodos*, *Carmen saeculare*, *Epístolas*, *Arte poética*; Ovidio, *Metamorfosis* I y XV; Virgilio, Églogas IV y V; Cicerón, *De finibus* IV y *De natura deorum* II) y es.wikisource.org (el poema de Lorca y el de Rosalía de Castro). **Cerradas o ausentes:** la Wikipedia, GradeSaver y it.wikisource.org responden 403; los PDF de Buisel, Disalvo, Gómez-Chacón (texto pegado), Fuentes, Frangi, Villar Ezcurra, Esnaola, la entrevista de Oleaga y Blanco y la ficha de Oxford University Press no están en `/tmp/ur-trabajo/viaje/`, `/tmp/ur-trabajo/pdf_respaldo/` ni `/tmp/pdftxt` (los busqué por nombre y por contenido). Para esas fuentes el cotejo es contra lo que `FUENTES.md` y el borrador dicen de ellas, y se dice así.

**Resultado:** 44 filas: **17 «sí», 17 parciales, 7 «no», 1 contradice, 1 traducción de la pieza y 1 tesis**. De las **55 citas entrecomilladas** del cuerpo, **15 figuran en alguna entrada**; **21 son traducciones de la propia pieza** de originales que van en el cuerpo en cursiva (Lucrecio, Horacio, Ovidio, Dante, Mujika y Gerediaga: no se piden en la entrada); **19 no figuran en ninguna entrada**: C14-C23 añaden 17 y quedan «médica» (V5) y «lacanianos» (F3). Las llamadas y las entradas son 16 y 16, en el mismo orden y sin huérfanas; [P3], [P10] y [P16] no llevan llamada ([P10] la necesita: F2). **Lo más grave:** la entrada (11) llama poema al libro de Rosalía (K31), el cuerpo da «todas las lenguas» (K40), el cuerpo cita 19 veces lo que ninguna entrada trae, la entrada (1) remite a la pieza equivocada y no trae el «fuego artesano» (K07), y los versos de Dante llevan una numeración que no he podido cotejar (V1).

### 7.2 · Tabla de cotejo

| K | Frase | Afirmación o cita del cuerpo | Entrada | Resultado | Comprobación y cierre |
|---|---|---|---|---|---|
| K01 | S1 | «La poesía de cada lengua lleva su propia manera de decir lo que nace» | — | tesis | tesis de la pieza; no pide entrada |
| K02 | S3 | *De rerum natura* lleva la palabra en el título | (1) | SÍ | título de la obra |
| K03 | S4 | Venus; «quae quoniam rerum naturam sola gubernas» (I, 21); «quos ego de rerum natura pangere conor» (I, 25) | (1) | SÍ | The Latin Library: I, 21 y I, 25 coinciden con la cita; la traducción es de la pieza |
| K04 | S5 | *rerum natura creatrix* (I, 629; II, 1117); *natura gubernans* (libro V); Cicerón, *conservatrix sui* | (1) | SÍ | The Latin Library: I, 629 y II, 1117 coinciden; *natura gubernans* es del libro V; *De finibus* IV, 16: «Omnis natura vult esse conservatrix sui». C1 da la traducción |
| K05 | S6 | *tellus ipsa parit naturaque daedala rerum* (libro V) | (1) | SÍ | verso comprobado en el libro V; [P3] sin llamada (la cubre (1): «Libros I, II y V») |
| K06 | S7 | *parere*, «parir»; *daedala*, «ingeniosa, hábil» | — | traducción | traducción de la pieza; V11 |
| K07 | S7 | «la imagen que los estoicos daban en el fuego artesano» | — | NO | no hay entrada; Cicerón, *De natura deorum* II, 57 (Zenón) lo respalda: C13, C2 |
| K08 | S8 | un estudio titulado «Natura en las Églogas IV y V» empieza por señalar que las dos églogas dejan fuera la palabra *natura* | (2) | PARCIAL | la entrada da el título completo («…de Virgilio») y las páginas; que la palabra falta lo comprobé (0 apariciones de *natur-* en las Églogas IV y V de The Latin Library) y consta en `FUENTES.md` |
| K09 | S9 | «naturaleza maravillosa» del niño de la égloga IV; «lo que es, más que quién es» | (2) | NO | ni la cita ni la lectura están en la entrada; C14; V4 |
| K10 | S10 | «por ser un concepto que tiende a la abstracción»; de Virgilio a Séneca o Lucano | (3) | PARCIAL | la entrada remite a «la cita sobre la abstracción» sin traerla: C15; «líricos» para Virgilio, Séneca y Lucano: V4 |
| K11 | S11 | treinta y cinco veces; solo una en una oda: *non sordidus auctor naturae verique* (Odas I, 28) | (3) | SÍ | The Latin Library: 35 en total (Odas 1; Sátiras 24; Epístolas 6; Arte poética 4); el verso es Odas I, 28 y en la edición va tras «iudice te» (la cita lo omite) |
| K12 | S12 | las otras treinta y cuatro, en las Sátiras y las Epístolas; «avisa, da, ordena»; «en el verso llano de la conversación» | (3) | PARCIAL | 34 = 24 + 10 (comprobado, con el *Arte poética* como Epístola II, 3); *monet*, *dedit*, *iuberet*, *imperet* respaldan «avisa, da, ordena»; «verso llano de la conversación» es lectura de la pieza |
| K13 | S13 | *cognatos, nullo natura labore quos tibi dat* (Sátiras I, 1, 88-89); *naturam expelles furca, tamen usque recurret* (Epístolas I, 10, 24) | (3) | SÍ | comprobados en The Latin Library, con *expelles* (la entrada lo dice) |
| K14 | S14 | Ovidio «la usa poco fuera de las Metamorfosis» | (4) | NO | la entrada da título y páginas; no consta el recuento: V4 |
| K15 | S14-S16 | *unus erat toto naturae vultus in orbe…* (I, 6-7); *hanc deus et melior litem natura diremit* (I, 21); *nec species sua cuique manet…* (XV, 252-253) | (4) | SÍ | comprobados en The Latin Library; *reparat* (la entrada dice que el estudio escribe *reddit*) |
| K16 | S17 | la Primera Partida pide que el milagro sea «contra natura, assi cuemo resuscitar muerto o andar sobrel agua» | (5) | PARCIAL | la entrada nombra la edición (Arias Bonet, 1975) sin la cita; consta en `FUENTES.md`: C17 |
| K17 | S17 | la cantiga 179 llama a la Virgen «física sobre natura», «médica» | (5) | NO | la entrada nombra la cantiga (Mettmann, 1988) sin el texto; «física sobre natura» consta en `FUENTES.md`; «médica» no: C17; V5 |
| K18 | S18 | «La palabra es natura tanto en castellano como en gallego-portugués» | — | SÍ | se sigue de K16 y K17 |
| K19 | S19 | Curtius: «La diosa naturaleza», «de Ovidio al Roman de la Rose»; «paisaje ideal», el *locus amoenus* | (5) | PARCIAL | los capítulos VI y X constan en `FUENTES.md`, no en la entrada: C17; «de Ovidio al Roman de la Rose»: V5 |
| K20 | S20 | Bernardo Silvestre (hacia 810 AP) y Alain de Lille (hacia 790 AP); «El lamento de la Naturaleza»; «acompañada de su confesor Genio» | (6) | PARCIAL | las fechas coinciden (1140 → 810 AP; 1160 → 790 AP); el título traducido y Genio no están: C18; V3 |
| K21 | S21 | «es la intermediaria entre Dios y el mundo» | (6) | SÍ | «la perfecta intermediaria entre Dios y el mundo» |
| K22 | S22 | fragua, «martillea sin descanso para renovar todos sus seres con nuevas generaciones»; el Arte intenta imitarla sin lograr hacer seres vivos | (7) | SÍ | cita exacta y paráfrasis de «nunca logra hacer seres vivos» |
| K23 | S23 | Chaucer, «Vicario General del Creador»; el *Roman de Silence* (hacia 675 AP), «es una panadera con “más de mil moldes”» | (7) | PARCIAL | la entrada dice «una especie de panadera»: C5; 675 AP coincide en cuerpo y entrada |
| K24 | S24 | Natura «que cría todas las crïaturas, / las que son paladinas e las que son escuras»; «querié conquerir las secretas naturas» (copla 2325); «se irrita» | (8) | PARCIAL | la entrada da el título «La Natura que cría todas las crïaturas» y las coplas 2324-2333: C19; V6 |
| K25 | S25 | el pasaje adapta el libro X de la *Alexandreis* | (8) | SÍ | «los versos 6-30 del libro X» |
| K26 | S26-S29 | Volpini: 3, 8, 128 y 69 veces; «seis veces» en el canto VIII; *natura naturans* = Dios creador y *natura naturata* = lo creado | (9) | PARCIAL | los cuatro recuentos y *naturans* constan en `FUENTES.md` (Frangi); «seis veces» y *naturata* no: C20; V2 |
| K27 | S30-S32 | los tres versos de la *Commedia* (*Inferno* XI, 97-99; XI, 56; XXXI, 49-50) | (9) | PARCIAL | «las citas italianas son las que da Frangi»; numeración y «il vinco»: V1 |
| K28 | S33 | *Los encuentros de un caracol aventurero*, del *Libro de poemas* (1921) | (10) | SÍ | es.wikisource: el poema está en el *Libro de poemas* y lleva «Diciembre de 1918 (Granada)» |
| K29 | S34 | los árboles, la mañana quieta, el vaho sobre las sementeras, las arañas «sus caminos de seda»; «divina quietud»; «le dio valor y fe» | (10) | SÍ | versos comprobados; «Llama paisaje a lo que el caracol contempla» es lectura (el poema dice «El paisaje contempla» dos veces y «Naturaleza» una) |
| K30 | S35 | «el poema termina como empezó, con el caracol, “pacífico burgués de la vereda”, contemplando el paisaje» | (10) | SÍ | el poema termina con «Y el caracol, pacífico / Burgués de la vereda, / Aturdido e inquieto, / El paisaje contempla» |
| K31 | S36 | un poema de Rosalía de Castro, de *En las orillas del Sar*, titulado «Naturaleza gris» por una ficha; «la palabra falta en los versos» | (11) | CONTRADICE | el cuerpo dice libro (correcto: 1884); la entrada dice «el poema “En las orillas del Sar”»; el poema es «Ya no mana la fuente, se agotó el manantial» y no contiene *natur-*: C21 |
| K32 | S37 | aguas, árboles, montes cenicientos, bruma parda, nubes, lluvia, viento, charcos, gaviota; «los airados elementos»; «¡Oh, mi amigo el invierno!» | (11) | PARCIAL | los nueve elementos y las dos citas están en el poema; la entrada no trae las citas: C21 |
| K33 | S38 | «¿Qué elementos de la naturaleza participan en la escena?» | (11) | NO | pregunta de la ficha; no está en la entrada: C21; V12 |
| K34 | S39 | «La Flecha»; «El sentimiento de la naturaleza»; «naturaleza risueña y amable»; «en sus escritos de viaje» | (12) | PARCIAL | las tres citas constan; «en sus escritos de viaje» no: V7 |
| K35 | S40 | el libro se llama *Paisajes*; el ensayo lleva «naturaleza» | (12) | SÍ | se sigue de K34 |
| K36 | S41 | dos poetas del siglo XX dicen «lo mismo» con dos palabras | (13) | PARCIAL | la entrada titula «Izadia y natura»; «lo mismo» no se sostiene: C8; «siglo XX»: V8 |
| K37 | S42 | Mujika: «Izadia zait eliza», «Izadia dut nik eliz[a]», «Erdal eguzkia euskal lurra zigortzen ari da» | (13) | PARCIAL | la entrada nombra los tres libros y no los versos: C22; V8 |
| K38 | S43 | Gerediaga titula su poemario *Natura berriak* | (13) | SÍ | consta |
| K39 | S44 | entrevista de 2020 y las dos citas en euskera | (13) | PARCIAL | la entrada da *Argia*, 1 de noviembre de 2020, pp. 44-47 y no las citas: C23; V8 |
| K40 | S45-S46 | «los poetas de todas las lenguas»; «la acción de nacer que la palabra lleva dentro» | — | NO | las lenguas de la pieza son cuatro: C9; que *natura* viene de *nasci* no está en ninguna entrada: C13 |
| K41 | S48-S50 | Jung en *Sgt. Pepper's*, *Synchronicity*, Bowie, *Ænima*, *El Incal* (Jodorowsky y Moebius), *Persona*; «Liverpool es el estanque de la vida»; la estatua de 1987 | (14) | PARCIAL | todo consta salvo «Jodorowsky y Moebius» (V9); C11 da el sujeto de «suyo» |
| K42 | S51-S52 | Kubrick, el casco «Born to Kill»; «la dualidad del hombre. Lo junguiano, señor»; la guía atribuye la dualidad a Jung sobre Herr y Kubrick | (15) | SÍ | consta (la réplica es la traducción del inglés de la entrada); C12 quita la coda |
| K43 | S54 | Žižek y Hitchcock; *The Pervert's Guide to Cinema* (Lynch y Matrix); Fisher toma de Lacan «lo Real» a través de Žižek | (16) | PARCIAL | los dos títulos y las películas constan; Fisher solo «según resúmenes de buscador»: F3; V10 |
| K44 | S55 | «lacanianos»; «es lectura de los críticos» | — | NO | sin entrada y sin autor: F3 |

### 7.3 · Aritmética interna y numeración

- **Numeración:** 16 llamadas y 16 entradas, en orden y sin huérfanas; las 16 llamadas van antes del signo. [P3] (Lucrecio, libro V), [P10] (Dante, recuentos) y [P16] (la frase de UR) no llevan llamada.
- **Fechas y cifras:** 810 AP = 1950 − 1140 y 790 AP = 1950 − 1160 (cuerpo y entrada (6) coinciden); 675 AP (cuerpo y entrada (7) coinciden); «treinta y cinco» = 1 + 34 (comprobado: 1 + 24 + 10); Gerediaga «2020» y *Argia* 1/11/2020 coinciden; «1921» en cuerpo y entrada (10); «1902» en cuerpo y entrada (12); «1987» en cuerpo y entrada (14). Ningún dato vivo ni «hoy».
- **Contradicción interna:** el cuerpo llama «libro» a *En las orillas del Sar* y la entrada (11) lo llama «poema» (K31).


## 8 · Fechas en el cuerpo (a. C., d. C., BP, «siglo» y fechas sin AP)

Regla de Luis (notas 300-301 y 338): fechas históricas en AP hasta 1849; de 1850 en adelante, calendario; no dentro de citas, vidas de autores ni títulos.

| Dónde | Fecha | Estado |
|---|---|---|
| S20 (cuerpo) | «hacia 810 AP» (Bernardo Silvestre) y «hacia 790 AP» (Alain de Lille) | AP: cumple; coinciden con 1140 y 1160 de la entrada (6) |
| S23 (cuerpo) | «hacia 675 AP» (*Roman de Silence*) | AP: cumple; coincide con la entrada (7) |
| S33, S39, S44, S50 (cuerpo) | 1921, 1902, 2020, 1987 | calendario (posteriores a 1850): cumple; años de edición en F7 |
| S41 (cuerpo) | «siglo XX» | referencia de siglo reciente; no es fecha histórica en AP |
| Entrada (6) | «década de 1140 (hacia 810 AP)» y «década de 1160 (hacia 790 AP)» | doble forma (la de la fuente y la AP): no es incumplimiento |
| Entrada (7) | «hacia 675 AP» | AP: cumple |
| Entradas (5), (8), (9), (10), (12), (13), (14) | 1975, 1988, diciembre de 2016 ×2, 2021, 1970, 1921, 1902, 2020, 1980-1988, 1987, 1993; Gómez-Chacón (2023), Villar Ezcurra (2021) | calendario (posteriores a 1850): cumple; fechas de edición, de publicación y de hechos modernos |

Recuento: **0 «a. C.», 0 «d. C.», 0 «BP»; 3 «AP» en el cuerpo (810, 790, 675) y 3 en la glosa; 0 fechas históricas sin AP**. Sin «hace X años» ni «hoy»: la regla de la 50.8 se cumple. En cambio, **Alfonso X, Dante, Lucrecio, Horacio, Ovidio, Chaucer y Gautier de Châtillon no llevan fecha ni siglo en el cuerpo**: es una elección del borrador (la fecha de Alfonso X era de memoria y se quitó) y no incumple ninguna norma.


## 9 · Correcciones propuestas (antes/después)

Cada «antes» es un fragmento de `/tmp/ur-trabajo/ultra/pieza_POESIA_I_v18.txt` copiado literalmente y **único** en ese archivo (comprobado por programa), con las llamadas `{n}` donde las hay. Ninguna corrección cruza un salto de párrafo ni parte un párrafo, así que no se usa «¶». Lo que cambia, en negrita; las cursivas se marcan aparte en 9.2 (M1-M8) y se aplican después de las correcciones (el orden en HTML es cursiva en texto plano, entidades, marcado `ur` rojo). **Todas las correcciones de GLOSA van sobre el texto gris (nivel 2) de su entrada, nunca sobre «(n)» ni sobre la cabecera** (nota 334): C13-C23. Se redactan en afirmativo: ninguna sustituye una muletilla por otra negación (donde la fuente dice que algo falta, el «después» dice «falta»). **Comprobado sobre una copia del archivo** con las 23 aplicadas en orden: párrafos de 138 palabras como máximo y frases de 55 como máximo (el formato V se mantiene: 150 y 58); las 16 llamadas y las 16 entradas siguen en orden.

**Ninguna cambia cifras del cuerpo.** Añaden cifras o nombres que el cuerpo, `FUENTES.md` o las fuentes abiertas hoy ya traen: C11 (el nombre «Jung», antecedente de «suyo»), C13 (Zenón de Citio, *De natura deorum* II, 57 y las pp. 13-29 de Buisel), C15 (los recuentos de Horacio: 35 = 1 + 24 + 10, contados hoy en The Latin Library), C18 (Genio y la traducción del título), C20 (las cifras de Volpini que el cuerpo ya da) y **C21, que añade una cifra y un título que el cuerpo no tiene**: el año del libro (1884, de es.wikisource.org) y el título del poema («Ya no mana la fuente, se agotó el manantial»). C3 y C8 mantienen las palabras del cuerpo; C9 reduce el alcance de una afirmación al de sus fuentes.

### 9.1 · Lote C: sustituciones exactas en texto plano

**C1 · TEXTO · 29 (término opaco sin traducción) y 55.12 · vía A**

- Texto exacto a buscar (único en el archivo): `con el nombre de agente que Cicerón usa en conservatrix sui: rerum natura creatrix (I, 629; II, 1117),`
- Antes: con el nombre de agente que Cicerón usa en conservatrix **sui:** rerum natura creatrix (I, 629; II, 1117),
- Después: con el nombre de agente que Cicerón usa en conservatrix **sui, «conservadora de sí misma»:** rerum natura creatrix (I, 629; II, 1117),
- Motivo: S5: «conservatrix sui» queda sin traducción en la frase ni en la entrada (1), mientras que «creatrix» sí la lleva; la traducción es la que la pieza NATURFILOLOGÍA II ya da de ese verso de Cicerón («conservadora de sí misma»). Con la traducción, la frase tiene 48 palabras (límite 58).

**C2 · TEXTO · 2 (voces de investigación en presente), 42 bis (racha de dos puntos en [P3]) y cotejo (el «fuego artesano» tiene entrada con C13) · vía A**

- Texto exacto a buscar (único en el archivo): `el del artesano: la naturaleza como artífice, la imagen que los estoicos daban en el fuego artesano.`
- Antes: el del **artesano:** la naturaleza como **artífice,** la imagen que los estoicos **daban** en el fuego artesano.
- Después: el del **artesano;** la naturaleza como **artífice es** la imagen que los estoicos **dan** en el fuego artesano.
- Motivo: S7: (1) «daban» archiva la idea de una escuela filosófica (Norma 2: «dan»); (2) [P3] lleva dos dos puntos (S6 anuncia el verso y es cita; S7 explica): el segundo es cláusula + cláusula con la relación «identifica», y la 42 bis (1) y (2) lo sustituye; (3) «es la imagen» deja el predicado claro. Cifras y nombres, iguales. El contenido («fuego artesano») sale ahora en la entrada (1) (C13).

**C3 · TEXTO · 42 bis (cláusula + cláusula: B aclara A) y 46 · vía O**

- Texto exacto a buscar (único en el archivo): `Lo que busca es la «naturaleza maravillosa» del niño de la égloga IV: lo que es, más que quién es{2}.`
- Antes: Lo que busca es la «naturaleza maravillosa» del niño de la égloga **IV:** lo que es, más que quién es{2}.
- Después: Lo que busca es la «naturaleza maravillosa» del niño de la égloga **IV, es decir,** lo que es, más que quién es{2}.
- Motivo: S9: B aclara A y no es demostración breve; «es decir» es el nexo que la 42 bis da para la aclaración. Es la única salida con las mismas palabras. (La cita «naturaleza maravillosa» no está en la entrada (2): C14.)

**C4 · TEXTO · 28 (hecho único con fecha de una persona: pasado), A · vía A**

- Texto exacto a buscar (único en el archivo): `Según Gómez-Chacón, hacia 810 AP Bernardo Silvestre de Tours hace de Natura un personaje de su Cosmographia; hacia 790 AP, Alain de Lille la recupera en De planctu Naturae,`
- Antes: Según Gómez-Chacón, hacia 810 AP Bernardo Silvestre de Tours **hace** de Natura un personaje de su Cosmographia; hacia 790 AP, Alain de Lille la **recupera** en De planctu Naturae,
- Después: Según Gómez-Chacón, hacia 810 AP Bernardo Silvestre de Tours **hizo** de Natura un personaje de su Cosmographia; hacia 790 AP, Alain de Lille la **recuperó** en De planctu Naturae,
- Motivo: S20: escribir una obra en una década es un hecho único con fecha de una persona (Norma 28, plano 2); ninguna de las cinco excepciones se da (no es leyenda, ni el salto final, ni cita). Lo que la obra contiene después («en ellas es la intermediaria…») queda en presente: es el plano 1. Mismo arreglo en la entrada (6): C18.

**C5 · TEXTO · cotejo cuerpo-entrada (7) y 18.5 (la glosa y el cuerpo no se contradicen) · vía A**

- Texto exacto a buscar (único en el archivo): `y en el Roman de Silence, hacia 675 AP, es una panadera con «más de mil moldes»{7}.`
- Antes: y en el Roman de Silence, hacia 675 AP, es **una panadera** con «más de mil moldes»{7}.
- Después: y en el Roman de Silence, hacia 675 AP, es **«una especie de panadera»** con «más de mil moldes»{7}.
- Motivo: S23: la entrada (7) cita a Gómez-Chacón: «una especie de panadera». El cuerpo quita «una especie de» y afirma más que su fuente. Misma imagen y mismas cifras.

**C6 · TEXTO · 3 («aparece»), A · vía A**

- Texto exacto a buscar (único en el archivo): `Según Enzo Volpini, en la Enciclopedia dantesca, aparece tres veces en la Vita Nuova, ocho en las Rime, ciento veintiocho en el Convivio y sesenta y nueve en la Commedia.`
- Antes: Según Enzo Volpini, en la Enciclopedia dantesca, **aparece** tres veces en la Vita Nuova, ocho en las Rime, ciento veintiocho en el Convivio y sesenta y nueve en la Commedia.
- Después: Según Enzo Volpini, en la Enciclopedia dantesca, **figura** tres veces en la Vita Nuova, ocho en las Rime, ciento veintiocho en el Convivio y sesenta y nueve en la Commedia.
- Motivo: S27: «aparece» es el verbo de presencia estática de la Norma 3. «Figurar» dice lo mismo (el recuento de usos de la palabra en cada obra) sin cambiar cifras ni nombres. La herramienta lo marca ALARMA; la lectura lo clasifica como arreglo de un solo verbo.

**C7 · TEXTO · 3 («aparece»), A · vía A**

- Texto exacto a buscar (único en el archivo): `En el canto VIII del Paraíso aparece seis veces.`
- Antes: En el canto VIII del Paraíso **aparece** seis veces.
- Después: En el canto VIII del Paraíso **figura** seis veces.
- Motivo: S28: mismo arreglo que C6. La cifra «seis» no consta en `FUENTES.md` ni en las entradas: va a V2.

**C8 · TEXTO · cotejo cuerpo-entrada (13) y claridad · vía O**

- Texto exacto a buscar (único en el archivo): `En euskera, dos poetas del siglo XX dicen lo mismo con dos palabras.`
- Antes: En euskera, dos poetas del siglo XX dicen **lo mismo** con dos palabras.
- Después: En euskera, dos poetas del siglo XX dicen **«naturaleza»** con dos palabras.
- Motivo: S41: «lo mismo» no tiene antecedente (S42 y S43 muestran que Mujika dice *izadia* y Gerediaga *natura*, pero no que digan lo mismo: Gerediaga habla de «paisajes interiores» más que de naturaleza). Lo que sí se sostiene es la palabra: la entrada (13) titula «Izadia y natura».

**C9 · TEXTO · cotejo cuerpo-entradas (el cuerpo no afirma más que sus fuentes), 13 (hecho, especulación) y 46 · vía O**

- Texto exacto a buscar (único en el archivo): `Los poetas de todas las lenguas ponen a natura a hacer lo que hace quien nace y hace nacer: parir, criar, gobernar, renovar.`
- Antes: Los poetas **de todas las lenguas** ponen a natura a hacer lo que hace quien nace y hace nacer: parir, criar, gobernar, renovar.
- Después: Los poetas **latinos y medievales** ponen a natura a hacer lo que hace quien nace y hace nacer: parir, criar, gobernar, renovar.
- Motivo: S45: los cuatro verbos salen de Lucrecio (parit, gubernans), del Libro de Alexandre (cría) y de Ovidio y el Roman de la Rose (renueva); Lorca, Rosalía, Unamuno, Mujika y Gerediaga no los usan, y «todas las lenguas» desborda las cuatro lenguas y los seis poetas de la pestaña. La frase siguiente (S46, la de UR) queda igual.

**C10 · TEXTO · 3 («aparece») y paralelismo con S53, A · vía A**

- Texto exacto a buscar (único en el archivo): `Jung aparece en los creadores: en la portada de Sgt. Pepper's,`
- Antes: Jung **aparece en** los creadores: en la portada de Sgt. Pepper's,
- Después: Jung **llega por** los creadores: en la portada de Sgt. Pepper's,
- Motivo: S48: «aparece» (Norma 3). «Llega por» es el verbo de la frase hermana S53 («Lacan llega sobre todo por los intérpretes») y dice lo que S47 anuncia: las dos presencias son distintas. El resto de la frase queda igual.

**C11 · TEXTO · 47 (el sujeto es quien actúa) y pasada de sentido (antecedente de «suyo») · vía A**

- Texto exacto a buscar (único en el archivo): `Un sueño suyo, «Liverpool es el estanque de la vida», acabó en una estatua en Mathew Street, en 1987{14}.`
- Antes: Un sueño **suyo,** «Liverpool es el estanque de la vida», acabó en una estatua en Mathew Street, en 1987{14}.
- Después: Un sueño **de Jung,** «Liverpool es el estanque de la vida», acabó en una estatua en Mathew Street, en 1987{14}.
- Motivo: S50: «suyo» tiene su antecedente seis elementos atrás (el sujeto de S48, Jung; el sustantivo más cercano es «los videojuegos Persona»). Con el nombre la frase conserva sus palabras y no pierde la cifra ni la cita; la entrada (14) dice «el sueño de Liverpool» de Jung.

**C12 · TEXTO · 52 y 46 (la frase repite lo que ya dice y declara el estatus de la propia atribución) y XXV · vía A**

- Texto exacto a buscar (único en el archivo): `la guía de estudio atribuye esa dualidad a la influencia de Jung sobre Herr y Kubrick, y la atribución queda como afirmación de la guía{15}.`
- Antes: la guía de estudio atribuye esa dualidad a la influencia de Jung sobre Herr y **Kubrick, y la atribución queda como afirmación de la guía{15}.**
- Después: la guía de estudio atribuye esa dualidad a la influencia de Jung sobre Herr y **Kubrick{15}.**
- Motivo: S52: «la guía atribuye… y la atribución queda como afirmación de la guía» dice dos veces que la afirmación es de la guía. «La guía de estudio atribuye» ya fija el origen (Norma 13: el registro está declarado); la cláusula final narra el estatus del dato y es la nota de proceso que Luis quitó en todo NAT.

**C13 · GLOSA · 18.2 (la entrada no remite a otras piezas), 18.1 (cita traducida), 29 y 55.12, 18.3 · vía O**

- Texto exacto a buscar (único en el archivo): `Cicerón, De finibus IV, 16: conservatrix sui (NATURFILOSOFÍA I).`
- Antes: Cicerón, De finibus IV, 16: conservatrix **sui (NATURFILOSOFÍA I).**
- Después: Cicerón, De finibus IV, 16: **«omnis natura vult esse** conservatrix **sui», «toda naturaleza quiere ser conservadora de sí misma»; De natura deorum II, 57: Zenón de Citio, fundador del estoicismo, define la naturaleza como «ignem esse artificiosum ad gignendum progredientem via», un fuego artesano que avanza hacia la generación. Natura deriva de nasci, «nacer»; «nacimiento» es uno de sus sentidos latinos (Buisel, «Introducción. Polisemia de natura en el pensamiento latino», pp. 13-29, en el volumen de la entrada (2)).**
- Motivo: Entrada (1), trozo gris. (a) «(NATURFILOSOFÍA I)» remite a otra pieza (18.2) y apunta a la equivocada: el pasaje de *conservatrix sui* está en NATURFILOLOGÍA II (línea 3542 de `urtz.html`), y el del fuego artesano, en NATURFILOSOFÍA I. (b) Se da el verso entero (el cuerpo lo traduce y cita el sintagma). Latín cotejado hoy con The Latin Library: *De finibus* IV, 16 («Omnis natura vult esse conservatrix sui») y *De natura deorum* II, 57 («Zeno igitur naturam ita definit, ut eam dicat ignem esse artificiosum ad gignendum progredientem via»). (c) Respalda S7 («los estoicos… el fuego artesano») y S1, S6 y S46 («lo que nace», «el nacimiento», «la acción de nacer que la palabra lleva dentro»), que no tienen ninguna entrada que diga que *natura* viene de *nasci*; `FUENTES.md` registra que Buisel (introducción, pp. 13-29, leída entera) trata el nacimiento entre los sentidos de *natura*. Zenón de Citio, como en la entrada (4) de NATURFILOSOFÍA I.

**C14 · GLOSA · cotejo cuerpo-entrada (2): la cita «naturaleza maravillosa» y lo que dice el estudio · vía O**

- Texto exacto a buscar (único en el archivo): `en Concepción de la naturaleza en la literatura latina (SEDICI, Universidad Nacional de La Plata).`
- Antes: en Concepción de la naturaleza en la literatura latina (SEDICI, Universidad Nacional de La Plata).
- Después: en Concepción de la naturaleza en la literatura latina (SEDICI, Universidad Nacional de La Plata). **La palabra natura falta en las dos églogas; el estudio busca la «naturaleza maravillosa» del niño de la égloga IV.**
- Motivo: S8-S9: la entrada (2) no trae la cita «naturaleza maravillosa» ni lo que el cuerpo atribuye al estudio. Que *natura* falta en las dos églogas lo comprobé en The Latin Library (Égloga IV y V: 0 apariciones de *natur-*) y consta en `FUENTES.md` (el estudio, leído en introducción y conclusión). La cita «naturaleza maravillosa» sale del borrador; V4 pide contrastarla con el PDF.

**C15 · GLOSA · 18.3 (la fuente la nombra con lo que contiene), 50 (recuento en la glosa) y IV.2.2 (notas de proceso) · vía A**

- Texto exacto a buscar (único en el archivo): `María Delia Buisel, «Natura en Horacio», pp. 159 y siguientes, para los recuentos y la cita sobre la abstracción. Texto latino cotejado con The Latin Library: en Epístolas I, 10, 24 la edición dice expelles y el estudio escribe expellas.`
- Antes: María Delia Buisel, «Natura en Horacio», pp. 159 y **siguientes, para los recuentos** y la cita **sobre** la **abstracción.** Texto latino **cotejado con** The Latin Library: en Epístolas I, 10, 24 la edición dice expelles y el estudio escribe expellas.
- Después: María Delia Buisel, «Natura en Horacio», pp. 159 y **siguientes: 35 menciones, una sola en las Odas (24 en las Sátiras y 10 en las Epístolas, con el Arte poética, según The Latin Library),** y la cita **«por ser un concepto que tiende a** la **abstracción».** Texto latino **de** The Latin Library: en Epístolas I, 10, 24 la edición dice expelles y el estudio escribe expellas.
- Motivo: Entrada (3), trozo gris. (a) La entrada remitía a «los recuentos y la cita» sin darlos; el cuerpo (S10-S12) afirma 35, 34 y 1, y la cita entre comillas. Los 35 los cuento hoy en The Latin Library: Odas I 1 (I, 28), Sátiras I y II 24, Epístolas I y II 6 y Arte poética 4 (Epístola II, 3): coinciden con el cuerpo. (b) «cotejado con» es nota de proceso (IV.2.2); el dato que importa (edición y estudio difieren) se queda.

**C16 · GLOSA · IV.2.2 (notas de proceso), A · vía A**

- Texto exacto a buscar (único en el archivo): `Texto latino cotejado con The Latin Library: en Metamorfosis XV, 253 la edición dice reparat y el estudio escribe reddit.`
- Antes: Texto latino **cotejado con** The Latin Library: en Metamorfosis XV, 253 la edición dice reparat y el estudio escribe reddit.
- Después: Texto latino **de** The Latin Library: en Metamorfosis XV, 253 la edición dice reparat y el estudio escribe reddit.
- Motivo: Entrada (4), trozo gris: «cotejado con» es nota de proceso; se queda el dato (la edición dice *reparat*; el cuerpo cita *reparat*: comprobado hoy en The Latin Library, Met. XV, 252-253).

**C17 · GLOSA · cotejo cuerpo-entrada (5): citas del cuerpo que la entrada no trae · vía O**

- Texto exacto a buscar (único en el archivo): `que cita la Primera Partida (ed. de Arias Bonet, 1975), la cantiga 179 (ed. de Mettmann, 1988) y a Ernst R. Curtius, Literatura europea y Edad Media latina.`
- Antes: que cita la Primera Partida (ed. de Arias Bonet, **1975),** la cantiga 179 (ed. de Mettmann, **1988)** y a Ernst R. Curtius, Literatura europea y Edad Media **latina.**
- Después: que cita la Primera Partida (ed. de Arias Bonet, **1975: «contra natura, assi cuemo resuscitar muerto o andar sobrel agua»),** la cantiga 179 (ed. de Mettmann, **1988: «física sobre natura»)** y a Ernst R. Curtius, Literatura europea y Edad Media **latina (cap. VI, «La diosa naturaleza», y cap. X, «El paisaje ideal»).**
- Motivo: Entrada (5), trozo gris: S17 y S19 entrecomillan la Partida, la cantiga y los dos capítulos de Curtius, y la entrada solo nombra las fuentes. Las tres citas y los dos capítulos constan en `FUENTES.md` (Disalvo, presentación leída entera). «Médica» (S17) no consta: V5.

**C18 · GLOSA · cotejo cuerpo-entrada (6): lo que el cuerpo da y la entrada no; 28 (hecho único en pasado) · vía O**

- Texto exacto a buscar (único en el archivo): `Alain de Lille la recupera en la década de 1160 (hacia 790 AP) en De planctu Naturae y en el Anticlaudianus;`
- Antes: Alain de Lille la **recupera** en la década de 1160 (hacia 790 AP) en De planctu **Naturae** y en el Anticlaudianus;
- Después: Alain de Lille la **recuperó** en la década de 1160 (hacia 790 AP) en De planctu **Naturae, «El lamento de la Naturaleza», con su confesor Genio,** y en el Anticlaudianus;
- Motivo: Entrada (6), trozo gris: S20 dice que Alain de Lille la recupera «acompañada de su confesor Genio» y traduce el título entre comillas; la entrada no trae ni Genio ni el título traducido (K20). «Recuperó»: hecho único con fecha en la glosa (Norma 28). V3: Genio y la década del *Anticlaudianus*.

**C19 · GLOSA · cotejo cuerpo-entrada (8): las dos citas del Libro de Alexandre · vía O**

- Texto exacto a buscar (único en el archivo): `que cita las coplas 2324-2333 del Libro de Alexandre y los versos 6-30 del libro X de la Alexandreis de Gautier de Châtillon.`
- Antes: que cita las coplas 2324-2333 del Libro de Alexandre y los versos 6-30 del libro X de la Alexandreis de Gautier de Châtillon.
- Después: que cita las coplas 2324-2333 del Libro de Alexandre **(copla 2325: «que cría todas las crïaturas, / las que son paladinas e las que son escuras» y «querié conquerir las secretas naturas»)** y los versos 6-30 del libro X de la Alexandreis de Gautier de Châtillon.
- Motivo: Entrada (8), trozo gris: S24 entrecomilla dos versos y los sitúa en la copla 2325; la entrada solo da el rango 2324-2333. `FUENTES.md` registra la copla 2325 con «La Natura que cría todas las crïaturas… las secretas naturas». Las grafías con diéresis (*crïaturas*) son las de la edición citada (63.3 b).

**C20 · GLOSA · cotejo cuerpo-entrada (9): los recuentos y la lectura de Volpini · vía O**

- Texto exacto a buscar (único en el archivo): `que cita la entrada «natura» de Enzo Volpini en la Enciclopedia Dantesca (1970) y los versos de la Commedia; las citas italianas son las que da Frangi.`
- Antes: que cita la entrada «natura» de Enzo Volpini en la Enciclopedia Dantesca **(1970)** y los versos de la Commedia; las citas italianas son las que da Frangi.
- Después: que cita la entrada «natura» de Enzo Volpini en la Enciclopedia Dantesca **(1970), con los recuentos de la palabra (3 veces en la Vita Nuova, 8 en las Rime, 128 en el Convivio y 69 en la Commedia) y la lectura de natura naturans como Dios creador,** y los versos de la Commedia; las citas italianas son las que da Frangi.
- Motivo: Entrada (9), trozo gris: S27 y S29 dan los recuentos y la lectura de Volpini y la entrada no los trae (los recoge `FUENTES.md` de Frangi). «Seis veces en el canto VIII» (S28) no consta en ninguna parte: V2. Cifras y nombres, iguales a los del cuerpo.

**C21 · GLOSA · 18.7 y cotejo cuerpo-entrada (11): el poema que la entrada nombra mal y las citas · vía O**

- Texto exacto a buscar (único en el archivo): `con el poema «En las orillas del Sar», de Rosalía de Castro, en Antología (Teide).`
- Antes: con el **poema «En** las orillas del **Sar», de Rosalía de Castro,** en Antología **(Teide).**
- Después: con **versos de «Ya no mana la fuente, se agotó** el **manantial», de Rosalía de Castro (En** las orillas del **Sar, 1884),** en Antología **(Teide), y las citas «los airados elementos», «¡Oh, mi amigo el invierno!» y «¿Qué elementos de la naturaleza participan en la escena?».**
- Motivo: Entrada (11), trozo gris: *En las orillas del Sar* es el libro (1884), no un poema; el cuerpo (S36) lo dice bien y la entrada lo llama poema. Los versos de S37 son los de «Ya no mana la fuente, se agotó el manantial» (es.wikisource.org, comprobados hoy; el poema no contiene *natur-*, como dice S36). Las tres citas entrecomilladas de S37-S38 no estaban en la entrada. La ficha no está en el entorno: V12.

**C22 · GLOSA · cotejo cuerpo-entrada (13): las citas en euskera · vía O**

- Texto exacto a buscar (único en el archivo): `que cita los libros de Mujika Urdin eta burdin, Hitzak eta kezkak y Barren ibarrak;`
- Antes: que cita los libros de Mujika Urdin eta burdin, Hitzak eta kezkak y Barren **ibarrak;**
- Después: que cita los libros de Mujika Urdin eta burdin, Hitzak eta kezkak y Barren **ibarrak («Izadia zait eliza», «Izadia dut nik eliz[a]», «Erdal eguzkia euskal lurra zigortzen ari da»);**
- Motivo: Entrada (13), trozo gris: S42 entrecomilla tres versos de Mujika y la entrada solo nombra los libros. Los versos de Gerediaga (S44) se añaden en C23. Mismo patrón que la entrada (10), que trae «Versos citados».

**C23 · GLOSA · cotejo cuerpo-entrada (13): las citas de la entrevista · vía O**

- Texto exacto a buscar (único en el archivo): `entrevista a Jon Gerediaga sobre Natura berriak (Pamiela), Argia, 1 de noviembre de 2020, pp. 44-47.`
- Antes: entrevista a Jon Gerediaga sobre Natura berriak (Pamiela), Argia, 1 de noviembre de 2020, pp. **44-47.**
- Después: entrevista a Jon Gerediaga sobre Natura berriak (Pamiela), Argia, 1 de noviembre de 2020, pp. **44-47 («Poemetan dagoena ez da zuhaitz bat, giza hitzak dira, sinboloak»; «Paisaia horiek naturarenak baino gehiago barne paisaiak dira»).**
- Motivo: Entrada (13), trozo gris: las dos citas de S44, en el original, no están en ninguna entrada. Igual que C22.


### 9.2 · Marcado en cursiva (Normas 16 y 63.2; requiere HTML, no es texto plano)

Las cursivas que el HTML lleva en la pieza (el latín, el italiano, el euskera, los títulos de obras y de libros: *De rerum natura*, *Roman de la Rose*, *Libro de Alexandre*, *Commedia*, *Libro de poemas*, *Paisajes*, *Natura berriak*, *Sgt. Pepper's*, *Full Metal Jacket*, *Capitalist Realism*…) son coherentes en las cinco secciones. Faltan estas, halladas buscando cada título de obra, latinismo y término extranjero y comprobando si va dentro de `<em>` (HTML de origen, líneas 4981-5035, solo lectura). Tipo A salvo donde se dice.

| Id | TEXTO o GLOSA | Dónde | Texto que pasa a cursiva |
|---|---|---|---|
| M1 | TEXTO | S14 [P6] | «fuera de las **Metamorfosis**» (título de la obra de Ovidio) |
| M2 | TEXTO | S11-S13 [P5] | «(**Odas** I, 28)», «(**Sátiras** I, 1, 88-89)», «(**Epístolas** I, 10, 24)» y «en las **Sátiras** y las **Epístolas**» (S12) |
| M3 | TEXTO | S28 [P10], S30-S32 [P11] | «canto VIII del **Paraíso**» y «(**Inferno** XI, 97-99)», «(**Inferno** XI, 56)», «(**Inferno** XXXI, 49-50)» (títulos de las cánticas de la *Commedia*) |
| M4 | TEXTO | S54 [P18] | «películas de Lynch y **Matrix**» (título de película; en la entrada (16) *The Matrix* ya va en cursiva) |
| M5 | TEXTO y GLOSA | S8 [P4]; entradas (2) y (9) | **Églogas** dentro del título entrecomillado «Natura en las **Églogas** IV y V» (cuerpo y entrada (2)); **Metamorfosis** dentro del título de Frangi (9): un título de obra dentro de un título entrecomillado va en cursiva |
| M6 | GLOSA | (1), (3), (4) | ***De finibus*** (y ***De natura deorum***, tras C13), **Epístolas** en «Epístolas I, 10, 24» y **Metamorfosis** en «Metamorfosis XV, 253» (títulos de obras latinas) |
| M7 | GLOSA | (10), (11) | doble marca: el título del poema va entre comillas **y** en cursiva en (10) («*Los encuentros de un caracol aventurero*») y en (11) («*En las orillas del Sar*»); queda una (tras C21, el poema va entre comillas y el libro en cursiva: coherente). Decide Luis cuál en (10) |
| M8 | TEXTO | S34-S40, S45 | las palabras españolas citadas como palabra (*paisaje*, *Naturaleza*, *naturaleza*, *natura*) van sin cursiva y, en S2, entre comillas; no propongo nada (la Norma 16 no las lista y la casa lo hace de las dos maneras: NATURFILOLOGÍA II, 9 con cursiva frente a 6 sin ella, y NATURFILOSOFÍA I, 3 y 16) |

UR concepto nunca va en cursiva: S46 va en redonda con el rojo (cumple). *Libro V* y *libro X* (partes de obras) van en redonda.

## 10 · Estado frente a las decisiones de Luis (§330-§344 y la regla de redacción de NAT)

| Decisión de Luis | Estado en el texto de hoy |
|---|---|
| Regla de redacción de NAT (08/12): todo en afirmativo; sin «lectura mía» ni «traducción mía/propia»; sin notas de proceso en el cuerpo ni en la glosa | Cuerpo: 0 «mía», 0 «traducción mía», 0 notas de proceso. Glosa: «Citas traducidas al castellano por la autora» (6) es la naturaleza de la fuente (IV.2.2), no «traducción propia»; quedan 2 notas de proceso («cotejado con The Latin Library»: C15, C16) |
| Fechas históricas en AP hasta 1849; calendario desde 1850 | Cumplido (apartado 8) |
| Términos definidos en la primera entrada de glosa donde aparecen | Faltan: «conservatrix sui» (C1) y *natura* de *nasci* (C13); *natura naturans* y *naturata*, *locus amoenus* y *daedala* se traducen en la frase |
| Una sola frase de encuadre de UR por pieza como máximo; «el libro» como sujeto pasa a «UR» | Cumplido: S46 es la única; 0 «el libro» como sujeto de UR |
| «Ninguna acepción nombra el agua» y su familia en afirmativo | N/A: la pieza no la usa («dejan fuera la palabra», «la palabra falta» son afirmativos) |
| Párrafos de 150 palabras o menos y frases de 58 o menos | Cumplido: máximo 138 (P5) y 55 (S54) |
| La 'T' siempre entre comillas simples | N/A: 0 apariciones |
| Las frases no narran el recorrido del texto | **No cumplido** en S2 (F1) y, en parte, en S52 (C12) |
| Lo que Luis comenta en el chat guía criterio pero no va al libro | Cumplido: nada de lo del mosaico, los discos o Flickr (nota 344) está en la pieza |
| Una corrección de glosa que empiece por «(n)» o cruce la cabecera se da solo sobre el trozo gris | Aplicado en C13-C23 |
| §341: borrador; §342: «Revisado, me parece bien»; entrada (2) con el volumen de Buisel | Cumplido: la entrada (2) lleva *Concepción de la naturaleza en la literatura latina* (SEDICI-UNLP) |
| Reservas del borrador (no van al libro) | Hoy: **Lorca** comprobado (título, libro, año 1921 y versos; el poema lleva «Diciembre de 1918, Granada»); **Rosalía** (poema identificado: C21; la ficha, V12); **Alfonso X** (fecha quitada); **Volpini y Frangi** (V1, V2), **Gómez-Chacón** (V3), **Buisel** (V4), **Mujika** (V8), **J.6** (F3) siguen por contrastar; Garcilaso, Fray Luis, Curtius y Lakoff: en NATURPOESÍA II (§343) y III |
| §343: NATURPOESÍA II después de la I | Solape declarado en 6.2; la II dice «Esta pestaña vuelve a Virgilio y a Lucano» |
| La hoja del Ultra «solo cuando Luis lo ordene» (borrador, Reservas) | Ordenada en esta tanda |

## 11 · Recuento final (II.7)

- Matriz: **112 filas**: **C 63, H 28, N 9, O 7 (4, 28, 53, 66, 85, 102, 111), D 3 (57, 92, 105), NM 2 (78, 106)**.
- 18 análisis: C 3 (9, 13, 14), H 9 (1, 2, 3, 4, 5, 8, 16, 17, 18), O 5 (6, 7, 10, 11, 12), N 1 (15).
- Correcciones del lote C: **23** (12 de TEXTO: C1-C12; 11 de GLOSA: C13-C23; 11 de vía A y 12 de vía O); más 8 marcas de cursiva (M1-M8; M8 sin propuesta).
- Fricciones abiertas: **11** (F1-F11). Puntos «verificar contra fuente»: **12** (V1-V12).
- **Cotejo cuerpo-glosa: 44 filas (17 «sí», 17 parciales, 7 «no», 1 contradice, 1 traducción de la pieza, 1 tesis)**; de las 55 citas entrecomilladas del cuerpo, 15 están en alguna entrada, 21 son traducciones de la propia pieza y 19 no están en ninguna (17 con corrección propuesta: C14, C15 y C17-C23; quedan «médica» y «lacanianos»); aritmética interna: todo cuadra; numeración: 16 llamadas y 16 entradas, en orden, sin huérfanas.
- Fechas: 0 a. C., 0 d. C., 0 BP y 3 AP en el cuerpo; 0 fechas históricas sin AP.
- Los cinco más graves hoy: **la entrada (11) llama poema al libro de Rosalía** y el poema es otro (C21); **el cuerpo desborda sus fuentes** («todas las lenguas», C9; «una especie de panadera», C5; «lo mismo», C8); **19 citas entrecomilladas que ninguna entrada trae** (C14-C23) y dos datos sin entrada (el fuego artesano y Genio: C13, C18); **la entrada (1) remite a la pieza equivocada** (NATURFILOSOFÍA I en vez de NATURFILOLOGÍA II: C13); **los versos de Dante con numeración y grafía sin cotejar** (V1) y «seis veces en el canto VIII» sin fuente (V2).
- **Reparos de los lectores:** ninguno (la pieza no se ha leído). **Formato V:** cumplido (138 y 55).
- **No medido:** perplejidad; versos accidentales; Marcador; inventario oro/estaño (fila 78); duplicados exhaustivos frente a todo URTZ (solo busqué por nombres y versos); caracteres totales; ortografía contra el DLE (V11); cotejo contra los PDF de Buisel, Disalvo, Gómez-Chacón, Fuentes, Frangi, Volpini, Villar Ezcurra, Esnaola, Oleaga y Blanco y la ficha de Oxford (no están en el entorno), contra la Wikipedia, GradeSaver, it.wikisource.org y el catálogo de Verso (403 en el entorno) y contra una edición de la *Commedia* (V1-V12).

## Firmas de Luis

Pendiente: las cinco filas (6, 7, 10, 11, 12), las fricciones F1-F11, la autorización de las 23 correcciones (12 de TEXTO y 11 de GLOSA) y de las marcas de cursiva M1-M7, y las filas 4, 53, 66 y 85, a la espera de tu respuesta a la hoja.

## Aplicado (18/12/2026)

Aplicadas las **23 correcciones** del lote C (12 de TEXTO y 11 de GLOSA, sin fallos) y las cursivas **M1 a M6** (*Metamorfosis*, *Odas*, *Sátiras*, *Epístolas*, *Paraíso*, *Inferno*, *Matrix*, *Églogas*, *De finibus*; 23 apariciones en cuerpo y glosa). **No aplicado:** M7 (doble marca del título del poema en la entrada (10): decide Luis) y M8 (palabras españolas citadas como palabra: sin propuesta). Comprobado: 16 llamadas y 16 entradas, estructura de cada `<li>` intacta, párrafos de 150 palabras o menos y frases de 58 o menos. **Pendiente de Luis:** F1–F11, las filas O 6, 7, 10, 11, 12, 4, 53, 66 y 85, y V1–V12.

## Firmas de Luis (18/12/2026)

**Luis:** «Aplicar propuestas.» Se aplican las propuestas de la hoja y se firman las filas de lectura según la propuesta de cada una.

- **F1:** la entradilla pasa a «La palabra natura sigue en los versos, de Lucrecio a los poetas vascos del siglo XX: unas veces el poema dice «naturaleza» y otras la dice quien lo comenta».
- **F2:** la llamada (9) pasa al final del párrafo de las cifras de Dante.
- **F3:** la sección «Jung y Lacan en la cultura popular» sale de NATURPOESÍA I y queda guardada, con sus entradas (14)-(16), en `BORRADOR-NATURPOESIA-III-MATERIAL-RETIRADO-18-12-26.md` para NATURPOESÍA III; en el organigrama, J.6 pasa a «NATURPOESÍA III, por abrir». La pestaña queda con 16 párrafos y 13 entradas.
- **F6:** se deja (S40, el contraste paisaje / naturaleza).
- **F11:** fundida con la frase de UR: «UR lee en los verbos que los poetas latinos y medievales dan a natura —parir, criar, gobernar, renovar— la acción de nacer que la palabra lleva dentro».
- **F4, F5, F7–F10 y V1–V12:** a la corrección final. M7 y M8 quedan abiertas.
- **Filas O:** 10 y 12 cumple; 6, 7 y 11 fricción pendiente para la corrección final; 4, 53, 66 y 85 abiertas con las de las otras pestañas.

## Firmas de Luis · filas O 4, 53, 66 y 85 (24/12/2026)

**Luis:** «Firmar como propones.» (Corrección final, lote A; hoja `CORRECCION-FINAL-LOTE-A-FILAS-O-24-12-26.md`.)

- **Fila 4 · registro:** cumple. Registro fijado: «exposición razonada de investigación abierta: antología comentada de cómo cada lengua poética dice natura y naturaleza, con una lectura de UR declarada en una frase».
- **Fila 53 · jeroglífico:** cumple. Jeroglífico: S36 «la palabra falta en los versos».
- **Fila 66 · desborde:** cumple (el único tramo que sube de registro es la frase de UR, ganada por los datos que la preceden).
- **Fila 85 · imágenes:** cumple.


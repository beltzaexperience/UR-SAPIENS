# INFORME · RELOJERO ULTRA · NATURPREHISTORIA · ESTUDIO DEL VIAJE DE LA VIDA I (pestaña «I»: «Los motivos», «Agua y cerebro: lo que piensa también es agua», «Cueva, gota y nombre: el agua y la prehistoria», «Eco: la cueva también responde», «Pintura y agua: el cuadro junto a la fuente» y «El agua como moneda y como botica») · 08/12/2026

**Cabecera (II.3, II.7).** Fecha del lanzamiento: 08/12/2026. Primer paso del Ultra sobre esta pestaña. `NORMA-METODO.md`: **leído entero**, de la primera a la última línea (líneas 1-1023, 212.879 bytes; Partes I a VII; normas 0 a 63 con 32 bis y 42 bis; secciones I a XXVII; **matriz VI.1 de 112 filas**; medidas VI.2; 18 análisis de VI.3); `verificar-matriz.py`: «todo encabezado tiene fila y toda fila tiene encabezado». `MARCO-ANALISIS-TEXTUAL.md`: leído entero (558 líneas, 61.747 bytes). Modelo de forma: primeras 200 líneas de los informes de VI y de IV (07/12/26). Pieza: cuerpo de 4.522 palabras por mi recuento (4.536 la batería, que cuenta títulos), 51 párrafos (entradilla + 50), 166 frases por mi recuento (la batería cuenta 167: parte «Mount St. / Paul»), 6 `<h4>`, 42 llamadas, glosa de 42 entradas y 6.434 palabras por mi recuento (6.457 la batería), el 59 % del total. Marcas: `☠ NO TOCAR!!! (*-tit) (*-red) (*-nor)`. **No se ha modificado `urtz.html` ni ningún archivo existente del repositorio.** Texto de trabajo: `/tmp/ur-trabajo/ultra/pieza_I.txt`; HTML de origen (solo lectura): `urtz.html`, líneas 4407-4520.

**Procedencia de las medidas y límites honestos.**
- Medidas de forma con las herramientas del repositorio: `/tmp/ur-trabajo/ultra/medidas_i.md` (`ultra-medidas.py`, con `--frases`), `/tmp/ur-trabajo/ultra/palabras_i.md` (`relojero-ultra-palabras.py`) y `/tmp/ur-trabajo/ultra/analisis18_i.md` (`ultra-18-analisis.py`, spaCy 3.8.18, `es_core_news_md`).
- **El caché del canon sí existía, fuera del repositorio:** `/tmp/ur-canon/datos_canon.pkl` (4.555.575 bytes, 02/12/2026; siete obras de Baroja, Orwell y Martín Santos en `/tmp/ur-canon/*.pdf`). Antes de cargarlo comprobé con `pickletools` que es un pickle de datos puros: solo contiene `PROTO`, `FRAME`, `EMPTY_DICT`, `EMPTY_LIST`, `MARK`, `APPEND(S)`, `SETITEMS`, `BINFLOAT`, `BININT`, `SHORT_BINUNICODE`, `MEMOIZE`, `BINGET` y `STOP`; ningún `GLOBAL`, `STACK_GLOBAL`, `REDUCE`, `BUILD` ni `NEWOBJ`. Con él medí los análisis 1-5, 8, 9, 13, 14 y 16-18 frente al corredor. Si el coordinador no da por válido ese caché, esas cifras (apartado 2 y filas 70, 74, 75 y 111) pasan a «no medida». No leí los PDF del canon: **el Baroja-Orwell (apartado 4) es lectura mía**, declarada como tal.
- **Ventanas de 1.000 palabras:** la pieza son 4 ventanas (4.548 palabras medidas, con los títulos); las cifras del analizador son la media de las 4 y orientan, no veredictan.
- **Cifras del encargo frente a las medidas:** el encargo da cuerpo ≈5.400 y glosa ≈5.600 palabras, y una glosa «en torno al 45 %». La batería y mi recuento dan cuerpo 4.522-4.536, glosa 6.434-6.457 y 59 %. No sé de dónde sale la diferencia; la informo y respeto el contexto decidido (no se propone podar ni ampliar la glosa).
- **No medido:** perplejidad (no se calcula), versos accidentales, hipérbaton, Marcador (Regla 14), inventario oro/estaño (fila 78), ortografía contra el DLE (no tengo diccionario: «cauries», «wadis», «kelp», «springbok», «karst» por verificar), duplicados frente a todo URTZ (solo busqué 28 términos), y **todo cotejo de la glosa con los textos de las fuentes (no los tengo, no hay PDF aquí)**: lo dudoso va como «verificar contra fuente», nunca como falso.
- Comprobación previa (VIII ter): la pieza **activa UR** (entradilla, «La hipótesis de UR: Anomalía Rupestre», la sigla UR de [P17]-[P18], dos «Para UR,» y 76 `ur` rojos en el cuerpo). El resto del informe es principal.
- Estados: **C** cumple · **H** hallazgo · **N** no aplica (motivo) · **O** de Luis (lectura preparada) · **D** diferida (cita) · **no medida**. Sin porcentaje de cumplimiento y sin oferta de corrección.
- **Contexto respetado (no se corrige, no se propone deshacer):** el formato V de Luis (todo afirmativo, sin «lectura mía»/«traducción mía»/notas de proceso; fechas de los hechos en AP, con las citas y los títulos en la fecha de su fuente; términos definidos en la primera entrada donde aparecen; párrafos de 150 palabras o menos y frases de 58 o menos: máximos medidos 145 y 58); la premisa de la serie (la lengua se movió con la gente y los materiales); la glosa del 59 % medido (el encargo dice ≈45 %); los dos «Para UR,» (F1, solo se informa).

## HOJA PARA LUIS (solo lo que decide él; detalle y «antes/después» en los apartados 6 y 9)

1. **Autorización ☠:** la pieza es NO TOCAR. Las 28 correcciones del lote C (apartado 9.1) quedan sin aplicar hasta que las autorices; 15 son automatismos (A) y 13 orgánicas (O) con una sola salida. La que más puede chocarte: **C8** (quita «y su coincidencia con UR es de letras», coletilla de VIII bis; deja «El castellano ya trae la licencia» sin su contraste) y **C13** (corta S101, recapitulación).
2. **Cinco filas de análisis (O), lectura preparada en 2.1.** Marca cada una: ☐ cumple ☐ no cumple ☐ fricción.
   - **6 Semántico:** «capítulo» con tres referentes ([P7], [P10], [P11], [P19]: López Martínez y Alonso Llamazares; [P26], [P27]: Rasilla; [P31], [P32]: Reznikoff); «UR» con tres sentidos, los dos primeros declarados en la frase ([P4], [P17]-[P18]); «conciencia»/«consciencia» (C6, C7). Propuesta: **fricción leve** (F2).
   - **7 Temático:** tema = el agua en la prehistoria de la mente, de la cueva y del nombre; subtemas = (a) cerebro y viaje por mar, (b) la cueva y su arte junto al agua, (c) moneda y botica. El título «ESTUDIO DEL VIAJE DE LA VIDA I» solo cubre (a). Propuesta: **cumple**, con F12 (¿dos temas con arco propio?) y la decisión pendiente de «moneda y botica».
   - **10 Pragmático:** sin imperativos ni segunda persona; presupone «las dos primeras partes», Isturitz y NATURCIENCIA II; una coletilla (S54) y dos «Para UR,». Propuesta: **fricción** (F1).
   - **11 Discurso:** casi todo con atribución nombrada; 79 puntos donde el cuerpo dice más o distinto que su entrada (K), entre ellos una litote convertida en afirmación (K08) y una generalización (K50). Propuesta: **fricción** (cotejo, apartado 7).
   - **12 Intención:** informar y argumentar la lectura «el agua como hilo»; sin cobardía: dice lo que sigue siendo hipótesis. Propuesta: **cumple**.
3. **Otras filas O:** 4 (registro: propuesta «exposición de lecturas con tesis declarada»), 53 (¿jeroglífico?: «La boca se hace agua, y su sigla es UR» o «Agua dice el nombre de la cueva»), 66 (desborde de los cierres), 85 (qué imagen vale: lista en la fila).
4. **Fricciones con más de una salida (F1-F17, apartado 6.1):** F1 dos «Para UR,» y frases de encuadre (informativo); F2 «capítulo» con tres referentes; F3 30 de 50 párrafos abren con una frase corta que hace de titular; F4 nueve cierres aforísticos y tres pares; F5 el agua que elige, dice y pone el color (¿mostrar o afirmar?); F6 cifras y años; F7 términos y nombres sin identificar (la prueba del lector general la haces tú); F8 dos puntos; F9 presente o pasado para las voces de investigación; F10 «UR: Anomalía Rupestre» (cursiva del título); F11 el Charco del Agua Amarga de Cabré está también en NATURETIMOLOGÍA IV; F12 tamaño y partición; F13 firma «NATURETIMOLOGÍA»; F14 Registro de excepciones ortográficas para las citas de Cabré; F15 molde de la anterioridad en S158; F16 «habrían»; F17 «bosquimanos».
5. **Verificar contra fuente antes de decidir (apartados 6.4 y 7):** 79 puntos del cotejo cuerpo-glosa (48 NO y 31 parciales); los que más pesan: **V1** (1969 + «veinte años» no llega a 2002), **K08** (litote del simio acuático), **K50** («esas cuevas son huecos que el agua excavó»: la propia entrada lo limita a Ekain), **K22** («Oceanía remota, al este de Melanesia y Polinesia»), **K38** (referencia a NATURCIENCIA II obsoleta), **K60** (UNESCO «en 2007» frente a un documento de 2012), **V5** (el volumen *Archaeoacoustics* es de memoria, sin cotejar), **V6** (págs. 165-166 y 183-190 del cap. V fuera de lo que `FUENTES.md` dice haber leído).
6. **Orgánicos con una excepción posible (tuya):** C3 (orden de «desaparecen antes de las áreas áridas»), C12 (la referencia a NATURCIENCIA II), C14 (puntuación de [P35]), C26 (referencia completa de Arias Rodríguez, con datos de `NOTAS-LA-GRAN-HISTORIA-DEL-AGUA.md`).
7. **Los orgánicos restantes los resuelve Claude (Norma 61); los puntos «verificar» los resuelve Claude con los textos cuando estén en el entorno.**


## 1 · La matriz (112 filas, ninguna falta)

Recuento: **cumple 47, hallazgo 44, no aplica 9, de Luis 7, diferida 3, no medida 2** (suma 112). Las filas H llevan los códigos de los apartados 6, 7 y 9: **C** = corrección lista (antes/después exactos), **F** = fricción, **K** = punto del cotejo cuerpo-glosa, **V** = verificar contra fuente, **O** = orgánico sin texto plano, **M** = marcado en cursiva.

| Fila | Cubre | Tipo | Estado | Nota |
|---|---|---|---|---|
| 1 | I.1 | X | C | ninguna norma saltada en silencio; lo que cae en excepción de Luis (dos «Para UR,», premisa de la serie, formato V) se anota como F1 y no se toca |
| 2 | I.2 | X, S | C | cada hallazgo lleva su vía: C1-C28 (A u O con antes/después exactos), O1-O3 (orgánicos sin texto plano), F1-F17 (fricción), V1-V12 y K01-K79 (verificar contra fuente) |
| 3 | I.3 | L, S | H | F1: dos «Para UR,» ([P28] S86, [P43] S138), frases de encuadre de la serie ([P2] «se declara como tal», [P4] «de difícil demostración») y la coletilla «su coincidencia con UR es de letras» ([P18] S54, C8). El techo es una frase de encuadre por pieza: se informa, no se toca. Gravedad media. Cruza 15, 30, 62 |
| 4 | I.4 | L, O | O | registro sin fijar por Luis (marca `(*-red)` abierta): propuesta «exposición de lecturas de fuentes con una tesis declarada, el agua» (apartado 2.1, fila 12) |
| 5 | I.5 | X | C | comprobación previa VIII ter hecha (fila 16); norma, cita, gravedad y alcance; TEXTO o GLOSA en cada propuesta; sin porcentaje ni oferta |
| 6 | I.6 | X | C | Ultra completo en el lugar del Plus; la escritura limpia en origen no se verifica desde el texto |
| 7 | I.7 | X | C | no se ha tocado ninguna frase; los errores de dato se señalan una vez (V1-V12, K); ortografía y puntuación (C1, C2, C4, C6, C7, C14) se proponen porque la pieza lleva ☠ |
| 8 | II.1; II.2; II.3; II.4; II.5; II.6; II.7; II.8; II.9 | X | C | `NORMA-METODO.md` leído entero (1-1023, 212.879 bytes) y `MARCO-ANALISIS-TEXTUAL.md` entero (558 líneas); cinco recorridos y matriz entera; falsos positivos de la herramienta: «Mount St. / Paul» partido en dos frases (S147-S148) y 3 `)` sin `(` en la cita numerada de (13) |
| 9 | I–IV | L, O | C | tesis deducible desde la entradilla y «Los motivos»; microhistoria documentada con fuente en 42 llamadas; 9 párrafos apoyan su fuente en la llamada del párrafo contiguo ([P14], [P18], [P21], [P22], [P25], [P29], [P30], [P32], [P48]) |
| 10 | V y VII | L, O | C | capa material muy fuerte (42 fuentes); capa simbólica en el nombre de la cueva, la sigla UR y «Para UR»; capa política casi ausente salvo Lascaux y el turismo de masas ([P43]) y la sobreexplotación de las sanguijuelas ([P50]); observación 6.3 |
| 11 | VI | L | H | afirmaciones del cuerpo que superan a su entrada o que la entrada no recoge: 79 puntos K (NO y parciales; apartado 6.4); la mayor, K08 (litote convertida en afirmación) y K50 (cuevas excavadas por el agua, para las de Reznikoff). Gravedad media-alta. Cruza 18, 35, 97 |
| 12 | X–XI | L, O | N | pieza expositiva de lecturas de fuentes; sin mensaje político explícito propio (observación 6.3) |
| 13 | XII | L, O | C | el fonema y el nombre (Sidrón, «se hace agua», UR = sigla) activan el método sin justificarlo salvo la coletilla de [P18] (C8) |
| 14 | VIII | L | C | cada hipótesis lleva su etiqueta de estatus: «sigue siendo una hipótesis» ([P7]), «propuesta de un autor» ([P24]), «sigue en prueba» ([P32]), «lectura que se contrasta» ([P33]); excepción: K08, K27 |
| 15 | VIII bis | L | H | [P18] S54 «su coincidencia con UR es de letras»: distingue la sigla de la lectura de UR (C8). Una instancia. Cruza 3, 62 |
| 16 | VIII ter | L | C | la pieza activa UR desde la entradilla y en [P4] («La hipótesis de UR: Anomalía Rupestre»), [P17]-[P18] (la sigla UR), [P28] y [P43] («Para UR»); 76 `ur` rojos en el cuerpo |
| 17 | VIII quater | L | C | UR protagonista en [P4], [P17]-[P18], [P28], [P43]; URbe y la 'T' no aparecen; ninguno actúa de comodín |
| 18 | XIV | L | C | los topónimos con `ur` (Beliosoro, Ekain, Vero…) entran como lugares de la fuente; ninguna etimología por sistema; la única etimología es la del Sidrón y es de la fuente (Viejo) |
| 19 | XV | L | N | la pieza no desarrolla la epistemología de la intuición |
| 20 | XVI | L, O | N | sin sistema radical en la pieza |
| 21 | XVII | L, O | C | el nombre como lugar hablando es el hilo de [P28] (El Sidrón), [P36] (Charco del Agua Amarga) y [P37] (los 85 nombres de Aragón) |
| 22 | IX y XIII | N | N | sin reglas; no se comprueba |
| 23 | XVIII–XX y XXVI | X, N | H | F11: el Charco del Agua Amarga y Cabré 1915 (Alcañiz) están también en NATURETIMOLOGÍA IV, «Amargura y dulzura»; Reznikoff salió de NATURCIENCIA II (C12). Calavera respetada; `<details>` equilibrados (la herramienta recorta el bloque, 4407-4520). Duplicados frente a todo URTZ: medidos solo por búsqueda de 28 términos, no exhaustivos |
| 24 | XXI | N | N | sin partición en curso (F12 señala la pregunta de la 24; decide Luis) |
| 25 | XXII | L, A | C | 0 «no X, sino Y»; 0 «No es X. Es Y.»; «Sin escritura en arcilla ni en bronce» ([P4]) y «y no de la lluvia local» ([P22]) llevan información; sin espantapájaros |
| 26 | XXIII | M, L | C | enumeraciones de 4 o más elementos: 18 (10,8 % de 167 frases); la mayoría son datos (nombres, cifras, especies, lugares); mini-resumen: ver F4 (S75, S101, S122) |
| 27 | XXV | L, S | H | [P35] S107 «Lo que cuenta es el orden de su frase» (habla de la frase, no del hecho; C14 solo cambia la puntuación); [P2] «se declara como tal» (F1); [P33] S101 (C13). Gravedad baja |
| 28 | XXVII | M, L, O, D (parcial) | O | pase hecho (apartados 2 y 4); las cinco filas de lectura (6, 7, 10, 11, 12) las firma Luis |
| 29 | 0 | X | C | sin salto de norma ejecutado; las posibles excepciones se anotan como F |
| 30 | 0 (los números son del taller) | X, S | C | los motivos dados son los de la norma, no cifras |
| 31 | 1 | M, A | C | batería: 0 «no X, sino Y»; revisión de lectura: 0; «X, y no Y» ×1 ([P22]) con información de la fuente |
| 32 | 1 (camuflaje) | L | C | sin imagen central enfrentada a una categoría negativa sin hecho previo; el contraste arqueólogo/aborígenes ([P48]) cita a las fuentes |
| 33 | 2 | L | H | F9: mezcla de presente y pasado para las voces de investigación: «calculó» ([P29]), «comunicó en 1983», «propusieron en 1988» ([P32]), «anotó» ([P38]) frente a «anota» ([P34]), «propone» ([P24]), «cuenta» ([P47]). Excepción (c)/(d) de la 28 posible: consulta |
| 34 | 3 | M, A | H | cuerpo 0 «aquí»/«aparece»; glosa: «aparece citado» (11) → C21 |
| 35 | 4 | M | H | 24 frases con tres o más «y» (batería); casi todas son series de datos o de verbos con su dato; aviso, sin corrección propuesta |
| 36 | 5 | M | C | 0 andamios de entrada |
| 37 | 6 | O | C | sin soberbia ni paraciencia; la licencia de [P18] es un juego de lengua declarado, sin pretensión de prueba |
| 38 | 7 | L, O | N | pieza de lecturas, no capítulo-álbum |
| 39 | 8 | L, O | N | sin borrado institucional |
| 40 | 9 | L | H | aparato en el cuerpo: 69 cifras, 17 años, 240 nombres propios y cifras (53 por mil); F6. La erudición está en la glosa (42 entradas) |
| 41 | 10 | M, L | C | 0 gerundios tras coma; 5 gerundios en total («siendo» ×3, «diciendo», «buscando»), 11,6 por 10.000, de manera o perífrasis |
| 42 | 11 | L | C | límites declarados («sigue siendo una hipótesis», «sigue en prueba», «propuesta de un autor») |
| 43 | 12 | L | C | la lectura UR del nombre y de la sigla se presenta como lectura («Para UR»), sin parentesco genético |
| 44 | 13 | L, O | H | F5: lecturas de la pieza sin marca de registro: «el agua elige el sitio» (S107), «Son dos lecturas… y se suman» (S74), «tres maneras de decir que la roca pintada habla y trae agua» (S75), «Para otros pueblos la pintura es la lluvia» (S145), «Es el rito el que ata la figura a la fuente» (S154). Gravedad baja |
| 45 | 14 | L, O | C | sin suavización; el turismo de masas y la sobreexplotación se nombran sin rodeo |
| 46 | 15 | M | C | 76 `ur` rojos en el cuerpo (65 `ur`, 11 `UR`) y 106 en la glosa (97 `ur`, 8 `UR`, 1 `Ur`); 0 sin marcar; 0 `<span>` de más o de menos; 0 'T' (sin comillas ni con ellas) |
| 47 | 16 | L, A | H | O1 (tabla M): «Homo» de [P11] y los nombres científicos y títulos de la glosa en redonda; «unconditioned response» en redonda; F10 («UR: Anomalía Rupestre»). «Homo ergaster», «Homo erectus», «Monetaria moneta», «Hirudo verbana bilineata», «Dysidea avara» ([P51]) y «situlum» sí van en cursiva en el cuerpo |
| 48 | 17 | N, F | N | ninguna pieza de URS lleva «A la mesa» |
| 49 | 18 | A, M | H | 42 llamadas y 42 entradas, primeras apariciones 1→42 en orden, sin huérfanas; H: C22-C24 y C26 (referencias de la glosa), K (79 puntos de cotejo), 21 cabeceras que no son palabra del cuerpo (convención de la serie NAT, «Autor: tema») |
| 50 | 19 | L | C | sin idealización; los pueblos del mar y los wondjina se describen por lo que hacen |
| 51 | 20 | L, A | C | sin X negada; sin espantapájaros |
| 52 | 21 | L | H | F2 («capítulo» con tres referentes), F3 (30 de 50 párrafos abren con una frase corta que hace de titular), F4 (cierres aforísticos). Gravedad media |
| 53 | 22 | O | O | ¿«La boca se hace agua, y su sigla es UR» ([P17]) o «Agua dice el nombre de la cueva de El Sidrón» ([P28]) cuentan como el jeroglífico de la pieza? Decide Luis |
| 54 | 23 | M | H | informativo: 42 entradas frente a la referencia 10-15; no es condena; la 23 pregunta si el cuerpo cuenta dos capítulos en uno (F12) |
| 55 | 24 | M | H | informativo, no incumplimiento: cuerpo 4.536 palabras (zona 1.100-2.000); glosa 59 % (zona 24-43 %; el encargo daba ≈45 % y ≈5.400 + ≈5.600 palabras, medida distinta); contexto respetado |
| 56 | 25 | M, L, O | C | 6 `<h4>` en 4.536 palabras (1,3 por 1.000), cada uno ancla de un giro de tema; los títulos son de Luis; observación: «Los motivos» (182 palabras) y «El agua como moneda y como botica» (296) son los tramos más cortos |
| 57 | 25 (seis preguntas, párrafos y secciones) | L, O, D | D | Norma 25, punto 5: «Momento: mesa de mezclas, revisión final (`(*-red)`); mientras tanto no se funden ni parten secciones por la razón de la 39»; sin frase de Luis propia de esta pieza |
| 58 | 26 | M, L | H | media 88,7 palabras por párrafo (60-120): 8 de 51 pasan de 120 (máximo 145, dentro del formato V de 150); párrafos cortos 0 de 51; F3: 30 de 50 párrafos abren con frase de 13 palabras o menos. Gravedad baja |
| 59 | 27 | M, O | H | «capítulo» ×8, «dejó» ×5, «Lo que X, Y» ×3, «Según el capítulo» ×3, verbos de decir (cuenta, recuerda, propone, recoge, dice) ≈45 apariciones, «el agua + verbo humano» (F5); sentencia en el apartado 3 y F2-F5 |
| 60 | 28 | A, L, O | H | F9: 4 grupos de casos entre las normas 2 y 28 (S88, S97, S122/S103, S70); no se proponen cambios sin consulta |
| 61 | 29 | L | H | F7: sin traducción en la frase ni en la entrada: «springbok», «grafías», «ICOMOS»; «Gravetiense» aparece en la entrada (28) sin definir; kelp, sinter, wadis, karst y el resto están definidos en su primera entrada (formato V) |
| 62 | 30 | L, A | H | F1: coletilla de [P18] (C8) y «se declara como tal» ([P2]); misma frase que 3 y 15 |
| 63 | 31 | A, M | H | C13 (S101 recapitula S96 y S99); F4: S57, S75, S95, S112, S122, S131, S134, S154, S167 cierran párrafo con aforismo sin dato nuevo; la última frase de la pieza (S167) no aporta dato que el párrafo no tenga |
| 64 | 32; 32 bis | M, L | H | 9 coberturas (batería): todas con atribución a la fuente salvo «probablemente» ([P15], K27) y «habrían contado» ([P12], F16); 32 bis: sin plantilla repetida; «quizá» ×2 y «pudieron» ×2 vienen de la fuente |
| 65 | 33 | M, O | C | desviación 14,4 (≥ 9,8); > 40 palabras 36 de 166 (21,7 %; ≥ 2,5 %); ≤ 8 palabras 12 (7,2 %); punto y coma 3 (0,7 por mil; aviso > 11); «alguien» 0; «quien» ×2; hipérbaton no medido |
| 66 | 34 | O | O | los desbordes son los cierres ([P19] «La especie que nació del agua…», [P50]-[P51] y S167): ¿lo ha ganado todo lo anterior? Decide Luis |
| 67 | 35 | L, S | H | detalles físicos sin respaldo en la entrada (K47, K48, K55, K70, K71: puntos «de uno o dos centímetros», «zumbido de boca cerrada», «enciende la luz», «por la cuesta que ha bajado el visitante», «tripa de un elefante», «patas y trompa inacabada»): comprobar contra la fuente antes de dejarlos |
| 68 | 36 | L | H | recorrido 1 hecho de corrido (apartado 4); pasiva refleja sin agente repetida («se retiran», «se halló», «se tuvo por», «se datan», «se humedecían», «se encuentran a ciegas», «se criaron… se importaron»): 8 casos; solo [P50] pide agente |
| 69 | 36.7 | M, A | H | informativo: serie de 3 o más elementos en ≈38 de 166 frases (≈23 %, recuento propio; alarma 16,7 %); releídas con las dos pruebas: se quedan (nombres, cifras, especies y verbos con su dato) |
| 70 | 36.8 | M | C | ninguna alarma de la 36.8 salta: desviación 14,4, > 40 palabras 21,7 %, abstracción 1,8 por 100 (herramienta con canon; corredor 1,0-2,9), artículo inicial 27 % (< 35 %) |
| 71 | 36.9 | M, A | H | la detección da 1 molde de la 59: [P50] S158 «Botica fue el agua antes que fábrica de fármacos» (F15); «Quien X decide Y»: 0 |
| 72 | 37 | X | C | sin crítica externa pendiente de esta pieza (la lectura de ocho lectores del 08/12/26 cubre II a VI y no incluye la I) |
| 73 | 38 | M, A | H | aperturas por la misma fórmula: «Según el capítulo,» ×3; «Autor + verbo de decir» (≈45 apariciones de verbos de decir); titulares cortos (F3); efecto Massiel 0 |
| 74 | 38.1 bis | M, A | H | artículo inicial 27 % (45/167; 29,3 % con «lo», recuento propio; alarma 35 %: no salta); aperturas por preposición 24,6 % (41/167; salvaguarda ≤ 20 %: salta); rachas de artículos: S1-S6 (seis), S21-S23 y S112-S114; esqueleto repetido 0,0 % (alarma 8 %) |
| 75 | 38.1 ter | M, A | H | sujeto «artículo + sustantivo» 41,6 % (herramienta; alarma > 35 %: salta; URS 24,6-57,2); sujeto omitido 16,3 % (p10 del canon 17,5) |
| 76 | 38.2 bis | L, M | H | hay más de un par: S94-S95 (cierre de [P31]), S111-S112 (cierre de [P36]), S130-S131 (cierre de [P41]); la segunda frase aterriza en un concepto en los tres (F4) |
| 77 | 39 | M | C | razón entre tramos 8,07 (1.468/182, sin la entradilla); la batería da 56,46 con la entradilla de 26 palabras como tramo; ≥ 2,5: sin alarma |
| 78 | 40 | L, X | no medida | no consta inventario oro/estaño de esta pieza en lo leído |
| 79 | 41 | M, L | H | 14 frases con tres o más «que» (batería); «mientras» 0; 6 preguntas retóricas (¿… ?, entre ellas la entradilla); aviso |
| 80 | 42 | M | H | antítesis «X, no Y»: 1 ([P22] «y no de la lluvia local»); aforismos de cierre con quiasmo: S131, S134 (F4); binomios copulativos de cierre: «lluvia y … saturación» no; sin patrón de 3 o más |
| 81 | 42 bis | M, A | H | 17 dos puntos en el cuerpo (3,7 por mil; umbral de crónica 5, de teóricas 6); 8-9 de cláusula + cláusula (≈1,8-2,0 por mil; crónica 1,6, teóricas 3): salta con el umbral de crónica; [P35] tiene dos (C14); F8 |
| 82 | 43 | M | C | 6 `<h4>` negros, 0 `<div>` rojos |
| 83 | 44 | N, M | C | 0 palabras partidas por guion; guiones legítimos (Al-Hajar, Díaz-Andreu, sama-bajau, Arcy-sur-Cure) |
| 84 | 45 | N, L, O | C | las frases de cierre de [P22], [P37] y [P43] solo se escriben conociendo el expediente |
| 85 | 46 | L, A, O | O | inventario de imágenes para Luis: «la cueva que se creía muerta tenía un río en su karst», «el eco de una cueva pintada es la forma que el agua dejó al irse», «la roca pintada habla y trae agua», «La especie que nació del agua sigue buscando agua cuando mira al cielo», «El agua puso el color, lo guardó y lo gasta», «Lo que el agua dejó, el agua lo quitó después», «El agua trae la amenaza y el remedio en la misma corriente» |
| 86 | 47 | M, A | H | heurística: 3 frases con sujeto abstracto («La hipótesis de UR… se sostiene», «La hipótesis acuática… sigue siendo una hipótesis», «La hipótesis de Reznikoff sigue en prueba»); lectura: «el capítulo» como sujeto de «expone», «recoge», «recuerda», «termina diciendo» (F2, verbos de contenido: el documento puede ser sujeto) |
| 87 | 48 | S | C | cada propuesta nombra la carga que conserva (apartados 6.1-6.3) |
| 88 | 49 | M | C | 0 usos de «memoria» |
| 89 | 50 | M, A | H | F6: 69 cifras y 17 años en el cuerpo; «hace poco» ([P50] S162) y «medio siglo» ([P42]) son expresiones relativas que envejecen (50.8); K73-K75 (cifras sin respaldo) |
| 90 | 51 | X | C | toda propuesta dice TEXTO o GLOSA |
| 91 | 52 | L | C | ninguna entrada explica el arte; la advertencia de (13), «la coincidencia con UR es gráfica», es comentario del texto (cruza C8) y no se propone cortarla en la glosa |
| 92 | 53 | A, D | D | Norma 53, puntos 3 a 5: «ejecución diferida … revisión final»; sin frase de Luis propia de esta pieza |
| 93 | 54 | M | C | 1 uso de «cuerpo» ([P18] S55), a sustituir (C9); control 30 por 10.000: 2 |
| 94 | 55 | A, L | H | informativo: 42 entradas de 41 a 367 palabras (media 153; objetivo 30-40; 5 pasan de 200: (11), (16), (21), (22), (33)); el nivel 2 no se poda (55.8); contexto de glosa respetado |
| 95 | 55 (punto 12) | L | H | F7: nombres no populares sin identificar en la frase ni en la entrada: Isturitz ([P4]), Oxocelhaya, Arcy-sur-Cure, Grotta dei Moscerini, Reznikoff, Waller, Aranzadi, Cogul, La Madeleine…; muchos se identifican solo en la frase; la prueba la hace Luis |
| 96 | 56 | M, A | H | F6: porcentajes, años de edición y listas de nombres en el cuerpo; la cifra exacta vive en la glosa |
| 97 | 57 | L | H | estaño según `FUENTES.md`: Denton «no leído»; Morgado «leído el arranque»; Reznikoff, volumen «de memoria, sin cotejar» (V5); la cautela no figura en el cuerpo para Denton; K |
| 98 | 58 | N | N | no es Etimología Insurgente |
| 99 | 59 | M, A | H | 1 instancia: [P50] S158 «Botica fue el agua antes que fábrica de fármacos» (apertura de párrafo, sin agente ni dato); F15; «Antes que Rasilla» y «antes de las lluvias» son cronología literal |
| 100 | 60 | M, A | C | 0 «Quien X decide Y»; 0 «decide quién/qué» |
| 101 | 61 | A, L, X | H | `FUENTES.md`: filas con pestañas antiguas («NATURHISTORIA», «NATURCIENCIA II») y cap. V sin las págs. 165-166 y 183-190 que la glosa cita (V6); O2 |
| 102 | 62 | L, S, M, O | O | Norma 62 ejecutada entera; las cinco filas las firma Luis |
| 103 | IV.1 | M, L | H | IV.1.1: «península» ×2 en el cuerpo ([P10], [P50]) y ×2 en la glosa ((7), (22)) → C4, C17, C18, C25; 'T' sin comillas 0; F10 («UR: Anomalía Rupestre») |
| 104 | IV.2 | L, X | H | (41) y (42) llevan «hoy»/«actualmente» sin fecha de redacción → C27-C28; firma «NATURETIMOLOGÍA» (F13); marcas `☠ NO TOCAR!!! (*-tit) (*-red) (*-nor)` correctas, sin letra de gama |
| 105 | IV.3 | X, D | D | el Ultra no puntúa; la lectura de ocho lectores del 08/12/26 no incluye la I |
| 106 | Regla 14 | A | no medida | Marcador no recontado por este informe |
| 107 | Regla 38 | X | C | `urtz.html` intacto |
| 108 | Regla 39 | X | C | marcas presentes y sin marcas nuevas |
| 109 | Regla 42 | X | C | antes y después con lo cambiado en negrita |
| 110 | Regla 43 | X | C | Ultra completo con el archivo leído entero |
| 111 | XXVII (los 18 análisis) | M, L, O | O | apartado 2: 13 filas medidas con el caché del canon, 5 de Luis, 1 no aplica |
| 112 | 63 | L, A, X | H | ortografía: «consciencia»/«conciencia» (C6, C7), puntuación (C2, C4, C14), «Tomasso» (V8, nombre propio), citas de Cabré con «á/ó» (F14); «cauries», «wadis», «kelp», «springbok», «karst» a verificar en el DLE (no medida: sin diccionario) |

## 2 · Los 18 análisis (VI.3, recorrido 5)

Corredor = p10 · p50 · p90 del canon (Baroja y Orwell; Martín Santos aparte), del caché `/tmp/ur-canon/datos_canon.pkl`. Pieza medida en 4 ventanas de 1.000 palabras (4.548 palabras). Entre paréntesis, el rango de las piezas de URS cuando la medida cae fuera del corredor del canon y dentro de URS. Alarmas del marco fuera del corredor: **5 de 17** (sujeto «artículo + sustantivo» ↑, sujeto omitido ↓, sustantivos ↑, verbos ↓, gerundios ↓).

| N.º | Análisis | Tipo | Estado | Medida o nota |
|---|---|---|---|---|
| 1 | Fonético y fonológico | M parcial | C | sílabas por frase 51,1 (p90 53,2), desviación 27,1 (p90 32,2), esdrújulas finales 5,1 %, agudas 16,2 %, rima asonante 11,9 % (p90 12,1, en el límite): dentro; aliteración 4,0 (p10 4,1) ↓ marginal. Versos accidentales: no medida |
| 2 | Morfológico | M | H | sustantivos 23,5 por 100 (p90 22,9) ↑; verbos 12,0 (p10 13,5) ↓; adverbios 2,3 (p10 3,3) ↓; infinitivos 1,5 (p10 1,9) ↓; nombres propios 7,2 (p90 7,2) en el límite; presente 72,5 % y pasado 25,4 % (corredor 1,8-40,2 % y 55,0-96,1 %; rango de URS 55,6-96,6 y 2,2-43,4: dentro); primera persona 0,4 % |
| 3 | Sintáctico | M | H | sujeto «artículo + sustantivo» 41,6 % ↑ (p90 35,1; URS 24,6-57,2); sujeto omitido 16,3 % (p10 17,5) ↓; gerundios 11,6 por 10.000 (p10 24,4) ↓; profundidad 5,0 y distancia de dependencia 2,9 y verbos finitos por frase 2,7, los tres en el p90; subordinadas 1,6 por frase: dentro |
| 4 | Léxico | M | C | densidad léxica 49,1 %, MATTR 0,5, hápax 76,6 %, repetición a 50 palabras 16,5 %, abstractos 1,8 por 100: todo dentro del corredor |
| 5 | Textualidad | M parcial | H | solape léxico con la frase anterior 4,5 % (p90 3,4) ↑; frases sin ninguna palabra en común con la anterior 42,2 % (p10 59,4) ↓: la cohesión es por repetición del tema («agua» ×93, «cueva», «nombre»); conectores aditivos 2,0 y consecutivos 1,4 por mil: dentro |
| 6 | Semántico | L (O) | O | lectura preparada en 2.1 |
| 7 | Temático | L (O) | O | lectura preparada en 2.1 |
| 8 | Estructural y estilístico | M parcial | C | paréntesis 16,3 por 10.000 (p90 21,9), preguntas 6,8 (p90 24,2), frases que abren con la palabra de la anterior 5,9 % (p90 7,3), rayas 0: dentro |
| 9 | Legibilidad y complejidad | M | H | Fernández Huerta 89,4 (p90 86,4) ↑ con INFLESZ 61,9 dentro (51,6-70,1); sílabas por palabra 1,9 (p10 1,9) ↓; palabras de 4+ sílabas 10,1 %: dentro. Es fácil por la palabra |
| 10 | Pragmático | L (O) | O | lectura preparada en 2.1 |
| 11 | Discurso | L (O) | O | lectura preparada en 2.1 |
| 12 | Intención | L (O) | O | lectura preparada en 2.1 |
| 13 | Narratológico | M parcial | C | tercera persona 98,9 %, primera 0,4 % (canon p90 13,0); sujeto nombre propio 24,3 % (canon p90 31,7); diálogo 0. Narrador: voz impersonal que cuenta lo que dicen las fuentes (lectura mía) |
| 14 | Estilometría | M | C | Delta de Burrows al perfil medio de UR **0,39** (aviso > 0,7); mediana de URS 0,52, p90 0,66, máxima 0,95; obras más cercanas (no informan): *Aurora roja* 0,60, *Zalacaín* 0,61, Martín Santos 0,66 |
| 15 | Sentimiento | — | N | no se aplica (el léxico de polaridad falsea ironía, mito y vocabulario técnico; la urgencia de The Clash se mide por las filas 65 y 58) |
| 16 | Entidades (NER) | M | H | lugares 3,1 por 100 (p90 2,0; p90 de URS 3,8) ↑; cifras 1,5 por 100 (p90 0,5; p90 de URS 1,4) ↑; entidades 6,2 y frases con entidad o cifra 79,0 %: dentro. Anclaje muy alto de lugares y cifras |
| 17 | Sinteticidad | M parcial | C | ráfaga CV 0,5 y salto medio 0,7 (p90 0,7, en el límite); secuencias de 4 palabras repetidas 1,1 % (p90 1,9): dentro. Perplejidad: no medida |
| 18 | Plantillas | M | C | esqueleto repetido 0,0 % (alarma 8 %); dos primeras palabras repetidas 0,0 % (p90 8,2). El instrumento no ve los moldes de la pieza porque cambian en la cuarta palabra (titular corto + desarrollo, «Según el capítulo,» ×3, «Lo que X, Y» ×3, «Autor + verbo de decir»): los trata el apartado 6 (F3, F4) |

Recuento de los 18: C 7 (1, 4, 8, 13, 14, 17, 18), H 5 (2, 3, 5, 9, 16), O 5 (6, 7, 10, 11, 12), N 1 (15).

### 2.1 · Las cinco filas de Luis: lectura preparada y propuesta (la firma es de Luis: cumple · no cumple · fricción)

**Textos fijos de contraste.** Epígrafe: «Tras cualquier cobardía se esconde el miedo a pensar». Primer párrafo de la Introducción: UR/ura, «el euskera opera como la caja negra de una humanidad en colisión permanente… una posible cosmogonía paleolingüística y su posterior usurpación sistémica: la 'T'».

**6 · Semántico.** Términos con más de un sentido: (1) **«capítulo»** ×8 con tres referentes sin distinguir: el capítulo V de López Martínez y Alonso Llamazares ([P7] «El capítulo expone», [P10] y [P11] «Según el capítulo», [P19] «Termina el capítulo»), el capítulo VI de Rasilla ([P26] «El propio capítulo», [P27] «Según el capítulo») y el capítulo 8 de Reznikoff ([P31] «el sonar de este capítulo», [P32] «su propio capítulo»); el lector solo los separa por la glosa (F2). (2) **«UR»**: el libro/protagonista ([P4] «La hipótesis de UR: Anomalía Rupestre»), la sigla inglesa *unconditioned response* ([P17]-[P18]) y la lectura simbólica («Para UR,»): los dos primeros sentidos se declaran en la frase ([P18] «UR significa ahí…»), correcto. (3) **«conciencia»/«consciencia»** en el mismo apartado (C6, C7). (4) **«hipótesis»** ×7: la del libro ([P4]), la del simio acuático ([P7]-[P8]), la de Reznikoff ([P32]) y la «autopista de algas» ([P13]); coherente con la 13 (cada una lleva su etiqueta). (5) **«agua»** ×93, literal (organismo, lluvia, fuentes) y agente («el agua elige el sitio», «Agua dice el nombre»): F5. (6) **«península»** (IV.1.1: C4, C17, C18, C25). (7) **«partes»** en «Las dos primeras partes están medidas» ([P3]): son las dos primeras partes de la premisa (genética y materiales) y no las pestañas I y II; se entiende por el contexto. Propuesta: una frase de equivalencia en la primera aparición de «capítulo» de cada autor (o nombrar a los autores en lugar de «el capítulo») y unificar «conciencia» (C6, C7). Carga que conserva: la voz de las fuentes; escalón 2 de la Norma 48.

**7 · Temático.** Tema principal: el agua como materia de la mente humana, de la cueva pintada y del nombre. Subtemas: (a) cerebro, cuerpo y viaje por mar ([P5]-[P19], 1.383 palabras); (b) la cueva y su arte junto al agua: formación, datación, nombre, eco, ubicación, tradiciones ([P20]-[P48], 2.635 palabras); (c) moneda y botica ([P49]-[P51], 296 palabras). «Los motivos» ([P2]-[P4], 182 palabras) declara la premisa de la serie (genes, materiales, lengua) que la pieza no retoma después: salvo «travesías» ([P4]) y «Salir de África» ([P12]), el viaje de gente y lengua queda para II-VI. Comparación con título y `<h4>`: «ESTUDIO DEL VIAJE DE LA VIDA I» solo cubre (a); los `<h4>` cubren (a), (b) y (c) con claridad. Deriva: (c) se aparta del hilo prehistoria-cueva y Luis ya lo anotó el 04/12/26 (podría ir a NATURPOLÍTICA). Propuesta: **cumple**, con F12; la deriva (c) es decisión pendiente tuya. Carga que conserva: el agua como hilo.

**10 · Pragmático.** Marcadores: imperativos 7,0 por 10.000 (p90 8,3; probables falsos positivos de la herramienta: «mira» (S57, S91) y «piensa» (el `<h4>` de «Agua y cerebro») son de tercera persona), segunda persona 0,7 % (sin ningún «tú» ni «usted» en el cuerpo: probable falso positivo), 0 primera persona, cautelas formales 9. Frases que se justifican: «y su coincidencia con UR es de letras» (S54, C8) y «se declara como tal» (S2); frases de encuadre: «Para UR,» ×2 (S86, S138), «La hipótesis de UR… de difícil demostración» (S6): la Norma 0 deja una por pieza (F1). Presupone un lector que sabe qué son Isturitz ([P4]) y «las dos primeras partes» ([P3]), y que NATURETIMOLOGÍA III ([P23]) existe. Propuesta: **fricción** (F1); conservar los límites del dato; aplicar C8.

**11 · Discurso.** Voz: casi todo es voz de las fuentes con atribución nombrada (42 entradas); la voz propia aparece en «Para UR,» ×2 y en las lecturas sin marca de registro (F5). Vocabulario cargado: «culto» y «sagrado» (Cabré, Utrilla: citas), «relación religiosa» (Harrod vía Menéndez Viso), «bosquimanos» y «aborígenes» (F17); poder: Lascaux y el turismo de masas ([P43]), sobreexplotación de las sanguijuelas ([P50]); sesgo: la pieza opone Esteve Blanch («visión inmanente y utilitarista») a Reznikoff y concluye «se suman» sin que las fuentes lo digan (S74); atribuciones sin soporte en la glosa: «doctor en antropología social» (K35), «el filólogo Xulio Viejo» (K42). Propuesta: **fricción**: el apartado 7 lista los 79 puntos; los más serios son K08 y K50.

**12 · Intención.** Dominante: **informar** (leer lo que dicen 42 fuentes sobre agua, cerebro, cueva y nombre); subordinada: **argumentar** la lectura del agua como hilo («Lo que cuenta es el orden de su frase: el agua elige el sitio», «Es el rito el que ata la figura a la fuente»); el cierre ([P51]) vuelve a informar. Contraste con el epígrafe: la pieza no se esconde tras una cobardía: dice que la hipótesis acuática «sigue siendo una hipótesis» ([P7]), que la de Reznikoff «sigue en prueba» ([P32]) y que la propuesta de Esteve Blanch es «de un autor» ([P24]). Contraste con la Introducción: activa el fonema y el nombre (Sidrón, sigla UR) sin la 'T' ni la usurpación, que quedan para NATURPOLÍTICA. Registro: marca `(*-red)` aún abierta; propuesta «exposición de lecturas con tesis declarada».

## 3 · Concordancia de palabras (recorrido 3)

**(i) `ur` y 'T'.** Cuerpo: 76 `ur` rojos (65 `ur` y 11 `UR`); glosa: 106 (97 `ur`, 8 `UR`, 1 `Ur`); `ur` sin marcar: 0; `<span>` desequilibrados: 0; «rojos que no son `ur`»: ninguno (esta pieza no lleva `úr` de «Empúries»). En [P17]-[P18] y en la entrada (13) el `UR` de la sigla inglesa de Pavlov va en rojo como cualquier u+r consecutiva (Norma 15). 'T': 0 (ni con comillas ni sin ellas).

**(ii) Palabras de contenido repetidas (cuerpo, 4 o más casos; la herramienta y mi recuento), con sentencia (27):**

| palabra | casos | sentencia |
|---|---|---|
| agua / aguas | 93 | absuelta: es el tema; solo el molde «el agua + verbo humano» se señala (F5) |
| cueva / cuevas | 28 | absuelta: objeto de [P20]-[P33] |
| fuente / fuentes | 17 | absuelta: todas son manantiales («Fuente del Trucho», «fuentes fiables de agua»); ninguna es fuente bibliográfica |
| nombre / nombres / nombra | 16 | absuelta: es el hilo de [P28], [P36], [P37] |
| años | 15 | absuelta: unidad de la datación |
| hace | 12 | absuelta: fechas |
| arte, lugares, puntos, pinturas, lluvia | 10, 10, 9, 9, 9 | absueltas |
| cuenta / cuento / cuentan | 9 | **señalada**: cinco son el verbo de decir (S62, S97, S125, S132, S149); el resto son «la cuenta de probabilidades», «tener en cuenta» (cita), «Lo que cuenta», «si se cuenta», «se contaban» y «el cuento de Mantis» (F4) |
| capítulo | 8 | **señalada**: tres referentes (F2) |
| hipótesis | 7 | absuelta (cada una con su etiqueta), salvo la tautología de S14 («La hipótesis acuática… sigue siendo una hipótesis», 27 y 47) |
| dejó | 5 (S71, S95, S130, S131, S161) | **señalada**: S95, S130 y S131 comparten «el agua dejó» en tres cierres seguidos o próximos (F4) |
| Cabré | 8 | absuelta |
| Sidrón | 5 | absuelta (entradilla, [P26], [P28], [P36]) |
| «Según + sujeto,» abriendo frase | 5 (S9, S24, S29, S81, S98) | **señalada** con «Según el capítulo,» ×3 (F2; 38) |
| «Lo que X, Y» como cierre | 3 (S107, S122, S131) | **señalada** (F4, 42) |
| «Para UR,» | 2 (S86, S138) | **señalada** (F1; contexto decidido por Luis) |
| verbos de decir (cuenta, recuerda, propone, recoge, dice, anota, añade, sostiene, escribe, plantea, sugieren…) | ≈45 | **señalada**: «Autor + verbo de decir» es el andamio de la pieza (F3, F4); ningún verbo pasa de 8 casos |

Vigiladas: «cuerpo» 1 (2 por 10.000; [P18] S55, C9); «memoria» 0; «alguien» 0; «a veces» 0; «quien/quienes» 2 («quien nombró el lugar», S117; «quien avanzaba», S93); «por cierto» 0; «también» 7; «además» 2; «solo» 7; «ya» 4; «hoy» 6.

**(iii) Términos propios contra el glosario y la Norma 49.** `UR` 14 casos con la grafía del glosario; ninguna variante de escritura; «URA», «URbe» y la 'T' no aparecen. «Isturitz» (grafía de la serie), «Ekain», «Beliosoro»: igual que en las demás pestañas y en las entradas. «Memoria»: 0.

**(iv) Ortografía, concordancia y tipografía (63).** Espacios dobles 0; comillas rectas 0; «»: 254 abiertas y 254 cerradas; ¿?: 6 y 6; paréntesis 180/183 (los tres `)` de más son la numeración «1) 2) 3)» de una cita de (13)); apóstrofos tipográficos en los nombres catalanes ( «Barranc de l’Infern») correctos. Errores: «consciencia» frente a «conciencia» en el mismo apartado (C6, C7); puntuación: coma entre dos oraciones en S24 (C4), serie sin delimitar en S18 (C2), coma tras complemento antepuesto en S11 (C1); números con espacio fino en la glosa fuera de cita («90 000», «70 000-60 000»: C19, C20); la glosa conserva «25000», «3500-3000», «94%», «6000 to 1» solo dentro de citas literales, correctas. Nombre propio a verificar: «Tomasso Mattioli» en (22) (V8). Palabras a verificar en el DLE (no medida): «cauries» (¿«cauris»?), «wadis» (¿«uadis»?), «kelp», «springbok», «karst». Citas de Cabré con «á/ó» y «hiciéronse»: F14.

**(v) Nombres propios, cifras y fechas del cuerpo contra la glosa.** La herramienta detecta 244 (133 con respaldo en su entrada, 53 en otra entrada, 58 sin glosa); el cotejo completo, afirmación por afirmación, está en el apartado 7. Sin glosa en todo el libro: «Isturitz» ([P4]) no tiene identificación en ninguna entrada de esta pieza (F7). 21 cabeceras de entrada no son palabra del cuerpo («Autor: tema», convención de la serie NAT; 18.7).

## 4 · Baroja-Orwell, de corrido (recorrido 1; Norma 36 con los moldes de la 59 y la 60)

**Declaración.** Es lectura mía del texto entero, cuerpo y glosa, de una sentada; **no he leído a Baroja ni a Orwell para compararlos** (los PDF del canon están fuera del repositorio) y las cifras del corredor del apartado 2 son del caché, no de esta lectura. Registro de la pieza: sin fijar (`(*-red)`); la leo como exposición de lecturas de fuentes con una tesis, el agua como hilo.

**Lo que funciona (conservar).** En su mejor parte la pieza se parece a un cristal de ventana: casi cada afirmación va pegada a una fuente nombrada, una cifra o un sitio (Orwell: el argumento agarrado al hecho material), y el símbolo llega anclado a un objeto verificable (36.1): el nombre de El Sidrón y la vasija (*situlum*), la sigla UR de Pavlov en una unidad didáctica de 2007, el río que nadie había visto bajo Ekain, los 85 nombres de Aragón con su recuento comprobable (12 + 5 = 17). Hay remates cortos de Baroja bien ganados: «Se piensa con agua.», «La cueva también responde.», «Cabré también nombra con agua.», «Fontein es «fuente» en afrikáans.». La entradilla solo se escribe conociendo el expediente (45). Y la honestidad del límite («sigue siendo una hipótesis», «sigue en prueba», «propuesta de un autor») es lo más fuerte de la pieza.

**Lo que no funciona, en el orden en que se oye.**
1. **La plantilla de párrafo.** A partir de [P20] casi cada párrafo sigue la misma figura: frase corta que hace de titular («Salir de África fue seguir el agua.», «El agua hizo las cuevas donde está el arte.»), desarrollo con atribuciones y, a menudo, aforismo de cierre. 30 de 50 párrafos abren con una frase de 13 palabras o menos y 9 cierran con un aforismo (F3, F4). Baroja alterna 53 palabras con un remate de 2 («Caso triste.»); aquí la alternancia existe, pero es la misma en cada párrafo: es el metrónomo de la 33 a escala de párrafo. La desviación de frase (14,4) está muy por encima del suelo de la 36.8 (9,8): no es alarma, es oído (27: la alarma la enciende la intuición).
2. **«Autor + verbo de decir».** Unas 45 apariciones de «Según…», «X cuenta que», «X recuerda que», «X propone que», «X recoge que»: cada una es cierta, ninguna repite sustantivo ni verbo, y la suma es el andamio de la pieza (27, 38). El tramo [P34]-[P47] es una cadena de atribuciones con la misma forma.
3. **«El capítulo» como sujeto** con tres referentes (47; F2): el lector no sabe de cuál habla hasta que lee la glosa.
4. **El agua que elige, dice, pone el color, deja y quita** («el agua elige el sitio», «Agua dice el nombre de la cueva», «El agua puso el color», «Lo que el agua dejó, el agua lo quitó después»). En «El agua hizo las cuevas donde está el arte» el hecho la sostiene (entradas (15) y (16)); en las demás es la lectura de UR sin marca de registro (11, 13, 46; F5). Criterio de Luis.
5. **Cierres con más solemnidad que un tendero cerrando la persiana (36.4):** «La especie que nació del agua sigue buscando agua cuando mira al cielo.» (S57) y «El agua trae la amenaza y el remedio en la misma corriente.» (S167, última frase de la pieza): imagen sin dato nuevo; es la fuerza descomunal de la 46 o es consigna (38.2): decide Luis (F4).
6. **Pasiva refleja sin agente** (36, punto 3): «se retiran», «se halló», «se tuvo por», «se datan», «se humedecían», «se encuentran a ciegas», «se criaron… y se importaron» (8 casos). Solo el último pide agente: S161 no tiene fuente (K75).
7. **Deícticos en puntos de carga:** «la del sonar de este capítulo» (S93), «ellos miden» (S99), «el mismo seminario» (S123), «el de estas dice dónde está» (S112, que generaliza a las dos cuevas lo que solo vale para la segunda).

**Veredicto de recorrido 1 (sin porcentaje):** no hay voz hueca ni falsa; hay una plantilla de párrafo (titular + atribuciones + aforismo) que se oye a partir de [P20], un molde de atribución, y 79 puntos donde el cuerpo dice más o distinto que su entrada. Nada de lo anterior rebaja la carga mitopoética si se corrige el molde y no la imagen (Norma 48, escalón 2).


## 5 · Línea por línea (recorrido 2): veredicto de cada frase

Cada frase se ha contrastado con las filas L y S; «sin hallazgo» significa que ninguna fila L o S levanta bandera. Numeración de la batería (S1 a S167; **S147 y S148 son una sola frase**, partida por «St.» de «Mount St. Paul», de modo que la pieza tiene 166 frases). Párrafos [P1] (entradilla) a [P51]. Las de más de 40 palabras llevan «>40». Los códigos remiten a los apartados 6, 7 y 9 (C = corrección, K = cotejo, F = fricción, V = verificar, M = marcado).

| S | [P] | palabras | veredicto |
|---|---|---|---|
| 1 | P1 | 26 | K45; racha de artículos S1-S6 (38.1 bis) |
| 2 | P2 | 39 | F1; racha de artículos |
| 3 | P2 | 33 | F16 («habrían interactuado»: premisa de la serie, se respeta); racha de artículos |
| 4 | P3 | 48 | >40; K79; F6; racha de artículos |
| 5 | P4 | 8 | racha de artículos (38.1 bis) |
| 6 | P4 | 37 | F10; F1; sujeto abstracto (47: «La hipótesis… se sostiene»); racha de artículos |
| 7 | P4 | 17 | sin hallazgo |
| 8 | P5 | 4 | F3 |
| 9 | P5 | 41 | >40; F6 |
| 10 | P5 | 48 | >40; K01; F6 |
| 11 | P6 | 20 | K02; C1 |
| 12 | P6 | 42 | >40; sin otro hallazgo |
| 13 | P6 | 32 | K03 |
| 14 | P7 | 10 | F3; 27 y 47 («hipótesis… hipótesis»; sujeto abstracto) |
| 15 | P7 | 37 | K04; F2 |
| 16 | P7 | 22 | K05; F2 |
| 17 | P8 | 12 | K06; F3 |
| 18 | P8 | 44 | >40; K07; C2 |
| 19 | P8 | 18 | K08; V2 |
| 20 | P9 | 7 | F3 |
| 21 | P9 | 48 | >40; K09; racha S21-S23 de «Los» |
| 22 | P9 | 44 | >40; racha S21-S23 de «Los» |
| 23 | P10 | 12 | C3; F3 |
| 24 | P10 | 50 | >40; K10; K11; C4; F2 |
| 25 | P10 | 20 | K12 |
| 26 | P10 | 9 | K13 |
| 27 | P10 | 36 | K14; K15 |
| 28 | P11 | 7 | F3 |
| 29 | P11 | 18 | F2 |
| 30 | P11 | 39 | K16; M1 (Homo en cursiva) |
| 31 | P11 | 38 | K17 |
| 32 | P12 | 7 | F3 |
| 33 | P12 | 46 | >40; K18 |
| 34 | P12 | 35 | K19; K20; F16 |
| 35 | P12 | 22 | sin hallazgo |
| 36 | P12 | 16 | K21 |
| 37 | P13 | 10 | F3 |
| 38 | P13 | 52 | >40; K22; V4 |
| 39 | P13 | 22 | K23 |
| 40 | P13 | 54 | >40; K24 |
| 41 | P14 | 9 | F3 |
| 42 | P14 | 28 | K25 |
| 43 | P14 | 32 | sin hallazgo |
| 44 | P14 | 52 | >40; C5; K26 |
| 45 | P15 | 20 | sin hallazgo |
| 46 | P15 | 24 | K27 |
| 47 | P16 | 10 | F3; C6 |
| 48 | P16 | 30 | C7 |
| 49 | P16 | 26 | sin hallazgo |
| 50 | P17 | 10 | F3; activa UR (VIII ter) |
| 51 | P17 | 49 | >40; K28 |
| 52 | P17 | 34 | sin hallazgo |
| 53 | P17 | 15 | sin hallazgo |
| 54 | P18 | 17 | C8; F1; M2 |
| 55 | P18 | 36 | C9 |
| 56 | P19 | 56 | >40; K29; F2 |
| 57 | P19 | 13 | F4 (cierre de apartado) |
| 58 | P20 | 9 | F3; F5 |
| 59 | P20 | 31 | sin hallazgo |
| 60 | P20 | 29 | sin hallazgo |
| 61 | P21 | 18 | K30 |
| 62 | P21 | 37 | K31 |
| 63 | P21 | 18 | sin hallazgo |
| 64 | P22 | 40 | K32; V1 |
| 65 | P22 | 39 | C10; K33 |
| 66 | P23 | 52 | >40; sin otro hallazgo |
| 67 | P23 | 8 | sin hallazgo |
| 68 | P23 | 31 | K34; F5 |
| 69 | P24 | 9 | F3 |
| 70 | P24 | 38 | K35; K36 |
| 71 | P24 | 50 | >40; sin otro hallazgo |
| 72 | P24 | 16 | C11; K37 |
| 73 | P25 | 22 | C12; K38 |
| 74 | P25 | 16 | F5 |
| 75 | P25 | 20 | F4; F5 |
| 76 | P26 | 13 | F3 |
| 77 | P26 | 47 | >40; K39 |
| 78 | P26 | 13 | sin hallazgo |
| 79 | P26 | 43 | >40; K40; F2 |
| 80 | P27 | 7 | F3 |
| 81 | P27 | 37 | K41; F2 |
| 82 | P27 | 24 | K41 |
| 83 | P28 | 10 | F3; F5 |
| 84 | P28 | 35 | K42 |
| 85 | P28 | 43 | >40; K43 |
| 86 | P28 | 16 | K44; F1 («Para UR,») |
| 87 | P29 | 4 | F3 |
| 88 | P29 | 27 | K46; F9 |
| 89 | P29 | 26 | sin hallazgo |
| 90 | P30 | 41 | >40; K47 |
| 91 | P30 | 31 | K48 |
| 92 | P31 | 48 | >40; sin otro hallazgo |
| 93 | P31 | 26 | K49; F2 |
| 94 | P31 | 12 | K50; V3 |
| 95 | P31 | 15 | F4 (par S94-S95) |
| 96 | P32 | 19 | F2 |
| 97 | P32 | 37 | F9 |
| 98 | P32 | 38 | sin hallazgo |
| 99 | P33 | 31 | sin hallazgo |
| 100 | P33 | 28 | sin hallazgo |
| 101 | P33 | 13 | C13; F4 |
| 102 | P34 | 13 | F3 |
| 103 | P34 | 28 | F9 |
| 104 | P34 | 34 | sin hallazgo |
| 105 | P35 | 58 | >40; F8 |
| 106 | P35 | 9 | sin hallazgo |
| 107 | P35 | 21 | C14; K52; F5; F8 |
| 108 | P36 | 5 | F3 |
| 109 | P36 | 42 | >40; K53; K54; K55 |
| 110 | P36 | 45 | >40; sin otro hallazgo |
| 111 | P36 | 20 | F4 (par S111-S112) |
| 112 | P36 | 21 | F4 |
| 113 | P37 | 9 | F3; racha S112-S114 de artículos |
| 114 | P37 | 16 | sin hallazgo |
| 115 | P37 | 25 | C15; K56 |
| 116 | P37 | 46 | >40; K57; K58 |
| 117 | P37 | 35 | F8 |
| 118 | P38 | 9 | F3 |
| 119 | P38 | 31 | K59 |
| 120 | P38 | 42 | >40; sin otro hallazgo |
| 121 | P38 | 5 | sin hallazgo |
| 122 | P38 | 18 | K60; F4; F9 |
| 123 | P39 | 12 | F3 |
| 124 | P39 | 50 | >40; K61; K62 |
| 125 | P39 | 26 | sin hallazgo |
| 126 | P40 | 44 | >40; K63 |
| 127 | P40 | 32 | sin hallazgo |
| 128 | P41 | 10 | F3 |
| 129 | P41 | 47 | >40; sin otro hallazgo |
| 130 | P41 | 39 | K64 |
| 131 | P41 | 10 | F4 (par S130-S131); F5 |
| 132 | P42 | 30 | sin hallazgo |
| 133 | P42 | 38 | sin hallazgo |
| 134 | P42 | 19 | K65; F4; F5 |
| 135 | P43 | 10 | F3 |
| 136 | P43 | 56 | >40; K66; F2 |
| 137 | P43 | 34 | sin hallazgo |
| 138 | P43 | 35 | F1 («Para UR,») |
| 139 | P44 | 13 | F3 |
| 140 | P44 | 56 | >40; K67 |
| 141 | P44 | 47 | >40; sin otro hallazgo |
| 142 | P45 | 29 | sin hallazgo |
| 143 | P45 | 10 | K68 |
| 144 | P45 | 30 | K68; F5 |
| 145 | P46 | 8 | F3; F5 |
| 146 | P46 | 50 | >40; K69; K70 |
| 147 | P46 | 8 | K71 (frase partida por «St.»: S147-S148 es una sola) |
| 148 | P46 | 38 | K71 |
| 149 | P47 | 47 | >40; sin otro hallazgo |
| 150 | P47 | 35 | sin hallazgo |
| 151 | P47 | 14 | sin hallazgo |
| 152 | P48 | 16 | sin hallazgo |
| 153 | P48 | 27 | sin hallazgo |
| 154 | P48 | 16 | F4; F5 |
| 155 | P49 | 6 | C16; K72; F3 |
| 156 | P49 | 34 | sin hallazgo |
| 157 | P49 | 30 | sin hallazgo |
| 158 | P50 | 9 | F15; F3 |
| 159 | P50 | 32 | K73; K74 |
| 160 | P50 | 12 | sin hallazgo |
| 161 | P50 | 46 | >40; C17; K75; K76 |
| 162 | P50 | 25 | K77; 50.8 («hace poco») |
| 163 | P50 | 21 | sin hallazgo |
| 164 | P51 | 11 | F3 |
| 165 | P51 | 27 | K78 |
| 166 | P51 | 31 | sin hallazgo |
| 167 | P51 | 12 | F4 (cierre de pieza, 36.4) |

Glosa, 42 entradas (cotejadas con el cuerpo; el cotejo con los textos de las fuentes es «verificar contra fuente»):

| Entrada | Palabras | Veredicto |
|---|---|---|
| (1) López Martínez y Alonso Llamazares: el agua del organismo | 160 | K01 |
| (2) López Martínez y Alonso Llamazares: ácidos grasos y cerebro | 156 | K02; K03; V6 |
| (3) López Martínez y Alonso Llamazares: la hipótesis y su crítica | 120 | K04; K05; V6 |
| (4) López Martínez y Alonso Llamazares: el simio acuático | 137 | K06; K07; K08; V6 |
| (5) López Martínez y Alonso Llamazares: los pueblos del mar | 108 | K09; V6 |
| (6) Menéndez Viso: primates y agua | 41 | sin hallazgo |
| (7) López Martínez y Alonso Llamazares: los neandertales y el agua | 152 | K10-K15; C18; C19; V6 |
| (8) López Martínez y Alonso Llamazares: australopitecos y primeros Homo | 108 | K16; K17 |
| (9) López Martínez y Alonso Llamazares: ergaster, Arabia y Australia | 138 | K18-K21; C20 |
| (10) López Martínez y Alonso Llamazares: Oceanía, kelp y Monte Verde | 184 | K22-K24 |
| (11) Mashour y Alkire: la sed y la rana de Denton | 254 | K25-K27; C21 |
| (12) Morgado Bernal: los estados del agua y los de la mente | 98 | sin hallazgo |
| (13) FECYT: «se nos hace agua» y las siglas de Pavlov | 157 | K28; la entrada añade «la coincidencia con UR es gráfica» (cruza C8) |
| (14) López Martínez y Alonso Llamazares: conclusión del capítulo | 67 | K29 |
| (15) Rasilla: agua, cuevas y sitios con arte | 143 | sin hallazgo |
| (16) Galán: el río subterráneo de Ekain | 367 | K30-K34; V1 |
| (17) Esteve Blanch: puntos y rayas como agua | 185 | K35-K37 |
| (18) Rasilla: la calcita, el uranio y el arte neandertal | 160 | K39; K40; C22 |
| (19) Rasilla: el agua y la conservación del arte rupestre | 98 | K41; C23 |
| (20) Rasilla: el nombre de El Sidrón | 100 | K42-K45; C24 |
| (21) Reznikoff: puntos rojos y resonancia | 273 | K46-K50; V5 |
| (22) Díaz-Andreu y otros: pruebas de control | 280 | C25; K51; V8 |
| (23) Cabré: Calapatá y Valrobira | 146 | sin hallazgo |
| (24) Cabré: la predilección por el agua | 148 | K52 |
| (25) Cabré: la Cueva del Charco del Agua Amarga | 190 | K53-K55 |
| (26) Royo Guillén: los nombres de 85 yacimientos de Aragón | 174 | K56-K58 |
| (27) UNESCO-ICOMOS: Twyfelfontein | 119 | K59; K60 |
| (28) Utrilla: el Vero y la Fuente del Trucho | 173 | K61; K62 |
| (29) Fossati: los wadis de Al-Hajar | 151 | K63 |
| (30) Cabré: el dosel y la lluvia | 112 | sin hallazgo |
| (31) Bandi: el clima seco y el sinter | 113 | K64 |
| (32) Bandi: el tratamiento con agua | 172 | sin hallazgo (K65 cruza (31) y (32)) |
| (33) ICOMOS-IAU: Lascaux y el agua estancada | 222 | K66 |
| (34) ICOMOS-IAU: el hueso de Thaïs | 177 | K67 |
| (35) ICOMOS-IAU: el hueso de Ishango | 160 | sin hallazgo |
| (36) ICOMOS-IAU: Nabta Playa | 138 | K68 |
| (37) Holm: el mito de la lluvia | 150 | K69-K71 |
| (38) Lommel: los wondjina y el agua | 187 | sin hallazgo |
| (39) Lommel: Ungud, la serpiente y el agua | 72 | sin hallazgo |
| (40) Arias Rodríguez: cauries y peces sagrados | 104 | K72; C26 (sin referencia de la obra) |
| (41) Arias Rodríguez: sanguijuelas y piel de pez | 132 | K73-K77; C27 |
| (42) Arias Rodríguez: esponjas y fármacos marinos | 108 | K78; C28 |

**Pasada de sentido (II.4.2).** ¿Quién hace qué? ¿Para qué? ¿Tiene sentido?
- [P1] y [P28]: el nombre dice lo que la cueva hace (vasija que recoge agua); tiene sentido. «hoy se oye como un nombre de persona» (K45): la entrada solo dice que el nombre «se vinculaba» a uno.
- [P4] «se decían en cada travesía dónde estaban los mejores nacederos»: sujeto impersonal (los que viajan); es la hipótesis de la premisa; no se toca.
- [P8] S19 «Eso… deja a los medios acuáticos con un papel importante»: la fuente dice que no se puede descartar ese papel (K08).
- [P10] S23: la frase dice lo contrario de lo que quiere decir («desaparecen antes de las áreas áridas»); C3.
- [P12] S35: «debían saber construir balsas y navegar»: la fuente lo dice así («debían, por fuerza»); sentido correcto.
- [P13] S38: «la Oceanía remota, al este de Melanesia y Polinesia»: la ubicación no consta y puede ser errónea (K22).
- [P15] S46: «Ese acoplamiento… es, dicen, probablemente la base del surgimiento de la conciencia»: quien lo dice no consta en la entrada (K27).
- [P18] S54-S55: «su coincidencia con UR es de letras. El castellano ya trae la licencia»: ¿licencia para qué? Para leer la sigla como agua. Sin la coletilla (C8) la «licencia» sigue entendiéndose; con ella, la frase pide perdón antes de afirmar.
- [P22] S64: «Pasaron veinte años… y en 2002»: 1969 + 20 no llega a 2002 (V1).
- [P25] S73: «con la cuenta de probabilidades que NATURCIENCIA II recoge»: ya no la recoge (C12).
- [P31] S94: «Esas cuevas son huecos que el agua excavó, y por eso resuenan»: nadie lo dice en la fuente de Reznikoff; la entrada lo limita a Ekain (K50).
- [P35] S107: el sujeto «agua» elige el sitio; Cabré dice que el hombre primitivo prefería los lugares próximos al agua (K52).
- [P36] S112: «el de estas dice dónde está, junto al agua»: la cueva «de la Cuesta de Pel» se nombra por una cuesta; solo la segunda se nombra por el agua (S111 lo dice bien).
- [P41] S131: «Lo que el agua dejó, el agua lo quitó después»: quien quita es el visitante que moja las pinturas (S132); el agua es instrumento.
- [P46] S145 «Para otros pueblos la pintura es la lluvia»: generaliza a «otros pueblos» la lectura de Holm sobre un cuento; la entrada (37) lo marca como «lectura de Holm».
- [P50] S161: «se criaron… y se importaron»: sin agente ni fuente (K75).
- Cierre: S167 recapitula el párrafo (amenaza = patógenos; remedio = antibióticos); sin dato nuevo.

## 6 · Hallazgos en las cuatro categorías de I.5

Cada hallazgo: norma, cita exacta, gravedad (A alta, M media, B baja), alcance (casos y % del cuerpo de 4.522 palabras o de las 166 frases), vía, TEXTO o GLOSA, antes y después con lo que cambia en **negrita** (Regla 42). Las propuestas no se aplican: la pieza lleva ☠ NO TOCAR. Las correcciones con una sola salida están en el apartado 9 (C1-C28); aquí van las que tienen más de una.

### 6.1 · Incumplimientos que requieren decisión y fricciones (solo se apuntan, con norma, cita y motivo)

**F1 · Normas 0 y I.3, XXV, 30 y VIII bis: encuadre de UR (informativo; contexto decidido por Luis). TEXTO. Gravedad B; alcance 5 frases (3,0 %).**
- Citas: «**Para UR,** el nombre de la cueva de los neandertales dice lo que la cueva hace.» ([P28] S86); «**Para UR,** una cueva pintada es un equilibrio de agua, aire y roca que cada visitante altera…» ([P43] S138); «La premisa de NATURPREHISTORIA es de UR y **se declara como tal**» (S2); «una lectura muy simple y **de difícil demostración**» (S6); «**y su coincidencia con UR es de letras**» (S54, C8).
- La Norma 0 deja una frase de encuadre por pieza. Quedan dos «Para UR,» y dos frases de encuadre de la premisa de la serie. Por indicación de Luis no se tocan y no se propone antes/después; la coletilla de S54 no es del formato V y va en C8.

**F2 · Normas 47, 21, semántico (fila 6): «capítulo» con tres referentes. TEXTO. Gravedad M; alcance 8 usos (4,8 % de las frases).**
- Citas: «**El capítulo** expone que los peces y los moluscos…» ([P7] S15); «**Según el capítulo**, más del 95 %…» (S29); «**Según el capítulo**, se retiran primero…» (S24); «**Termina el capítulo** diciendo…» (S56) (López Martínez y Alonso Llamazares, cap. V); «**El propio capítulo** recuerda que…» (S79); «**Según el capítulo**, la lluvia que cae…» (S81) (Rasilla, cap. VI); «la del sonar de **este capítulo**» (S93); «lo que **su propio capítulo** echaba en falta» (S96) (Reznikoff, cap. 8).
- Los verbos son de contenido de un documento (expone, recoge, recuerda): la 47 deja el documento como sujeto; cambiar el sujeto es consulta.
- Salidas: (A) nombrar al autor: «**Según Rasilla**, la lluvia que cae sobre prados abonados…» (S81) y «**Rasilla recuerda también** que la circulación del agua ha cambiado…» (S79); «**López Martínez y Alonso Llamazares exponen** que los peces y los moluscos…» (S15); (B) dejar (la glosa los separa por la cabecera «Autor: tema»). Carga: la voz de la fuente; (A) la conserva y gana el actor.

**F3 · Normas 26, 33, 38 y 42 (1): 30 de 50 párrafos abren con una frase corta que hace de titular. TEXTO. Gravedad M-B; alcance 30 párrafos (60 %), 23 de ellos con una frase de 10 palabras o menos.**
- Citas (las más cortas): «Se piensa con agua.» (S8, 4 palabras), «La cueva también responde.» (S87, 4), «Cabré también nombra con agua.» (S108, 5), «Del mar salió la primera moneda.» (S155, 6), «Hay pueblos que viven todavía del agua.» (S20), «Entre aguas se movían los primeros humanos.» (S28), «Salir de África fue seguir el agua.» (S32), «Hoy el agua también estropea esas paredes.» (S80), «Botica fue el agua antes que fábrica de fármacos.» (S158)… (lista completa en el apartado 5, columna «F3»).
- La Norma 26 deja la frase breve como herramienta puntual («nunca abre la marcha de forma sistemática»); la 42 (1) llama ilegítimo el aforismo corto como ritmo por defecto. Cada una funciona sola; la suma es una plantilla de párrafo. La norma no fija un máximo y el formato V pide frases de 58 o menos, no mínimos.
- Salidas: dejar (cada titular se gana su sitio con el desarrollo siguiente); fundir en los párrafos donde la segunda frase desarrolla la primera (38.1 bis, técnica 2); o cortar donde repite. Decide el oído de Luis (25: la respiración no se mide).

**F4 · Normas 27, 31, 38.2 bis, 36.4 y 46: cierres aforísticos y pares. TEXTO. Gravedad M-B; alcance 9 cierres de párrafo y 3 pares (7,2 % de las frases).**
- Cierres: S57 «La especie que nació del agua sigue buscando agua cuando mira al cielo.» ([P19]); S75 «…son tres maneras de decir que la roca pintada habla y trae agua.» ([P25]); S95 «El eco de una cueva pintada es la forma que el agua dejó al irse.» ([P31]); S112 «El nombre de El Sidrón dice lo que la cueva hace, y el de estas dice dónde está, junto al agua.» ([P36]); S122 «Lo que Cabré anotó en el Bajo Aragón en 1915, la UNESCO lo escribe en Namibia en 2007.» ([P38]); S131 «Lo que el agua dejó, el agua lo quitó después.» ([P41]); S134 «El agua puso el color, lo guardó y lo gasta, y la peor es la que lleva la mano.» ([P42]); S154 «Es el rito el que ata la figura a la fuente, y la palabra viene detrás.» ([P48]); S167 «El agua trae la amenaza y el remedio en la misma corriente.» ([P51], última de la pieza). Más S101 (C13).
- Pares de frases breves de cadencia simétrica al cierre de párrafo (38.2 bis, máximo uno por pieza): S94-S95, S111-S112, S130-S131; la segunda aterriza en un concepto (forma, «junto al agua», «lo quitó después»), no en un objeto datable.
- «Lo que X, Y» como cierre ×3 (S107, S122, S131); «dejó» ×3 en tres cierres próximos (S95, S130, S131).
- Antes → después (propuesta, S131): «…y lo atribuye al clima seco y a la película de sinter que el agua dejó{31}. **Lo que el agua dejó, el agua lo quitó después.**» → «…y lo atribuye al clima seco y a la película de sinter que el agua dejó{31}.» (corte; la frase repite «dejó» y el párrafo siguiente ya cuenta el agua que quita). Para S122: «Fontein es «fuente» en afrikáans. **Lo que Cabré anotó en el Bajo Aragón en 1915, la UNESCO lo escribe en Namibia en 2007.**» → «Fontein es «fuente» en afrikáans.» (el párrafo abre con «El mismo dato lo firma la UNESCO en África»; el cierre repite la apertura). Para S167: o se deja (cierra el apartado con la imagen) o se corta; no se propone sustituir. Carga que conserva el corte: la afirmación está en la frase anterior; pierde la figura. Decide Luis (46, tipo O).

**F5 · Normas 11, 13, 46 y 47: el agua que elige, dice y pone el color, y lecturas sin marca de registro. TEXTO. Gravedad M-B; alcance 8 frases (4,8 %).**
- «El agua hizo las cuevas donde está el arte.» (S58: respaldada por (15) y (16)); «**Agua dice** el nombre de la cueva de El Sidrón.» (S83); «…son tres maneras de decir que **la roca pintada habla y trae agua**.» (S75); «Son dos lecturas de signos parecidos… y **se suman**.» (S74); «Lo que cuenta es el orden de su frase: **el agua elige el sitio**» (S107; Cabré dice que el hombre primitivo prefería los lugares junto al agua: K52); «**El agua puso el color**, lo guardó y lo gasta» (S134: K65); «**Es el rito el que ata la figura a la fuente**, y la palabra viene detrás.» (S154); «Para otros pueblos **la pintura es la lluvia**.» (S145).
- Prueba de la 6.4 (mostrar o afirmar): solo la primera lleva fuente; las demás son la lectura de UR. El registro (13) no está marcado; la 11 pide osadía en la sospecha y rigor en el límite.
- Salidas: dejar (lectura de UR, mostrar); marcar el registro en las que afirman un hecho («el agua puso el color»); ajustar al dato en S107 («el hombre primitivo prefería los lugares junto al agua; el agua va primero y el culto «luego»»). Decide Luis; es el ilusionismo hídrico y la carga (48) es suya.

**F6 · Normas 50, 56 y 26: cifras y años en el cuerpo. TEXTO. Gravedad B-M; alcance 69 cifras (15 por mil) y 17 años (3,8 por mil).**
- Las cifras pequeñas y contables que son la escena se quedan (56.1): «100 a 1… 60 a 1… 6.000 a 1» (S92), «85 yacimientos», «Diecisiete… dieciocho… doce» (S114-S116). Las magnitudes y medidas técnicas que ya viven exactas en la glosa pueden pasar a genérico: cuatro porcentajes de fisiología en S9 (entrada (1)), distancias de la Oceanía remota en S38 (entrada (10)), «420 metros… sube 17… 94 %» en S66 (entrada (16)).
- Años: 17 en el cuerpo (2021, 2007 ×3, 1969, 2002, 2018 ×2, 2012, 1983, 1988, 1915 ×2, 1961, 1940, 1963, 2001). Los de edición y de título (1915, 2007, 1961) se respetan por decisión de Luis; los de hechos de investigación (1983, 1988, 2012, 2018, 2021) van en la frase como estructura; 56.2 (b) los pasaría a «poco después» con el año en la glosa. Si la cifra o el año es la escena (56.1), se queda. Decide Luis; sin antes/después.

**F7 · Normas 29, 55.12 y 56.3: términos y nombres sin identificar. TEXTO y GLOSA. Gravedad B-M; alcance ≈20 nombres y ≈6 términos.**
- Sin identificar en la frase ni en la entrada: «Isturitz» ([P4], única mención y única sin glosa en toda la pieza), «Oxocelhaya» (S90), «Arcy-sur-Cure» (S89), «Grotta dei Moscerini» (S27, la entrada da su fecha y no qué es), «Reznikoff» y «Waller» (S73, S98), «Aranzadi» (S64), «Cogul» (S132), «La Madeleine» (S146); términos sin definir en su entrada: «springbok» ([P46]), «grafías» (S77, S81, en el sentido de grabados y pinturas), «ICOMOS» (S136) y «Gravetiense» (entrada (28), sin definir; consta en II). «Kelp», «sinter», «wadis», «karst», «Magdaleniense», «Azilense», «encefalización» y «hominino» sí están definidos en su primera entrada (formato V).
- Los demás nombres están identificados en la frase (Le Portel «en el Ariège», Kudaro «en el Cáucaso», Gorham y Vanguard «en Gibraltar», Thaïs «Bourne e Isère», Ishango «lago Eduardo», Nabta Playa «desierto occidental de Egipto», Mergui «archipiélago»; varias de esas identificaciones no están en la glosa: K09, K13, K14). La frontera de «popular» (55.12) la traza Luis con su lectura.

**F8 · Norma 42 bis: dos puntos. TEXTO. Gravedad B; alcance 17 (3,7 por mil).**
- Clasificación: anuncian enumeración, rótulo o cita 7 (S2, S4, S52, S105, S120, S127, S146); título del libro 1 (S6); cláusula + cláusula 9 (S6 tesis + prueba, S44, S55, S85, S91, S93, S107, S117, S152; 2,0 por mil, umbral de crónica 1,6, de teóricas 3). Con el umbral de crónica (5 y 1,6) salta la cláusula + cláusula; con el teórico (6 y 3) no salta nada. El registro lo fija Luis (fila 4).
- Muestra de los 9 con motivo: se quedan por (a) o (b) (B es la demostración inmediata de A, breve): S6, S44, S55, S85, S91, S93, S117, S152; se sustituye uno por (1) racha: S107 (C14). Sin más casos que aplicar sin consulta.

**F9 · Normas 2 y 28: presente o pasado para las voces de investigación. TEXTO. Gravedad B; alcance 6 frases.**
- «Reznikoff, que **comunicó** en 1983 sus primeros resultados, **calculó**…» (S88); «**propusieron** en 1988» (S97); «Lo que Cabré **anotó**… en 1915» (S122) frente a «En su libro de 1915 **anota**» (S103); «propone en un congreso de 2018» (S70); «En 1961 Bandi **se extraña**» (S130). La 2 deja las voces de investigación en presente; la 28 pasa a pasado el hecho único con fecha; la excepción (c)/(d) consulta.
- Antes → después (propuesta, la más clara): «Lo que Cabré **anotó** en el Bajo Aragón en 1915, la UNESCO lo escribe en Namibia en 2007.» → «Lo que Cabré **anota**…» (misma voz que S103). «Reznikoff, que **comunicó** en 1983…, **calculó**» → «…**calcula**» solo si se quiere presente de investigación; «comunicó» es un acto fechado y se queda (y 1983 no tiene respaldo: K46). Decide Luis.

**F10 · Normas IV.1.4 y 16: «La hipótesis de UR: Anomalía Rupestre». TEXTO. Gravedad B; alcance 1 frase.**
- Cita: «La hipótesis de **UR: Anomalía Rupestre** se sostiene en una lectura muy simple» ([P4] S6). En el HTML, «UR» va en rojo y «Anomalía Rupestre» en redonda. IV.1.4: «UR es el personaje del libro, no el libro. Donde UR no encaja como personaje, *Anomalía Rupestre* en cursiva.»
- Salidas: (A) «La hipótesis de ***Anomalía Rupestre*** se sostiene…» (el libro, en cursiva; UR no es personaje aquí); (B) título completo en cursiva con UR en rojo: *UR: Anomalía Rupestre* (16: «cuando coinciden: `<em><span>UR</span></em>`»); (C) dejar. Decide Luis.

**F11 · Norma XVIII-XX y XXVI, regla 1: Cabré y el Charco del Agua Amarga repetidos. TEXTO. Gravedad B; alcance 1 párrafo.**
- [P36] S109-S110 cuenta el Val del Charco del Agua Amarga y la fuente de aguas salitrosas a tres kilómetros para el nombre de dos cuevas; NATURETIMOLOGÍA IV, «Amargura y dulzura», cuenta la misma fuente («En 1915 Juan Cabré describió en el término de Alcañiz una fuente «de aguas salitrosas…», con dos estanques… «el Charco del Agua Amarga»») para el gusto del agua, con su entrada (28). El uso es distinto (el nombre frente al sabor) y el dato es el mismo.
- Salidas: dejar (usos distintos; el cuerpo no se repite literalmente); poner una rayuela; mover. Decide Luis. Además la entrada (25) de esta pieza no lleva «Alcañiz» y la (28) de NATURETIMOLOGÍA IV sí (K53).

**F12 · Normas 23, 24, 25 y 39: tamaño y partición (informativo). Gravedad B.**
- Cuerpo 4.522 palabras (zona 1.100-2.000: 2,3 veces el techo; el percentil 90 es 2.730); glosa 59 % y 42 entradas (referencia 10-15). La 24 dice que ninguna cifra es incumplimiento y la 23 pregunta si el cuerpo cuenta dos capítulos en uno.
- Respuesta a la pregunta de la 24 («dos temas con arco propio y título propio»): sí hay dos arcos, «Agua y cerebro» ([P5]-[P19], 1.383 palabras, entradas (1)-(14)) y «Cueva, nombre, eco y pintura» ([P20]-[P48], 2.635 palabras, entradas (15)-(39)); «moneda y botica» ([P49]-[P51], 296 palabras, entradas (40)-(42)) está pendiente de decisión tuya desde el 04/12/26 (¿NATURPOLÍTICA?). Partir es decisión de Luis; mientras tanto la 25 punto 5 difiere fusiones y particiones a la revisión final.

**F13 · Norma IV.2 (marcas y forma): la firma de la pieza. TEXTO. Gravedad B.**
- Al pie: «· Urtz · **NATURETIMOLOGÍA** · UR + E=mc² = SAPIENS». La misma firma lleva NATURCIENCIA I y II y NATURPOLÍTICA (8 firmas con ese nombre en `urtz.html`, 4 de ellas de NATURETIMOLOGÍA). Si es plantilla de la serie NAT, se deja; si es resto de copia, sería «NATURPREHISTORIA» (la pestaña I lleva `<h3>` y título de NATURPREHISTORIA). Decide Luis.

**F14 · Norma 63 (puntos 3 y 5): Registro de excepciones ortográficas. TEXTO y GLOSA. Gravedad B.**
- Las citas de Cabré (1915) llevan «á», «ó» y «hiciéronse» ([P35], [P41], entradas (23), (24), (25), (30)). La 63.4 dice que las citas literales no se tocan; la 63.3 (b) exige que toda excepción conste en el Registro (punto 5), y el Registro solo lleva «Geroglífico». Decide Luis: añadir una fila («citas literales de Cabré, 1915: ortografía de la época») o dejar la 63.4 como regla.

**F15 · Norma 59: molde de la anterioridad. TEXTO. Gravedad B-M; alcance 1 frase.**
- «**Botica fue el agua antes que fábrica de fármacos.**» ([P50] S158): sujeto vivo (el agua) + verbo de existencia + relator de anterioridad («antes que») + captor en la cola («fábrica de fármacos»), sin agente ni dato en la misma frase, como apertura de párrafo. La 59 (3) admite una por pieza solo si es la tesis y lleva agente y dato; «Antes que Rasilla» (S102) y «antes de las lluvias» (S150) son cronología literal.
- Salidas: (A) cortarla (el párrafo sigue con el hecho: «Plinio dijo… que la naturaleza había distribuido medicinas por todas partes»); (B) fundirla con el dato: «**Plinio dijo hacia 1.900 AP que la naturaleza había distribuido medicinas por todas partes**, y el agua fue botica antes que fábrica» (más larga; mantiene el molde). Se aconseja (A). Carga: la imagen «botica» queda en la cabecera de la entrada (41).

**F16 · Norma 32: «habrían» y «pudieron». TEXTO. Gravedad B; alcance 4 frases.**
- «habrían interactuado» (S3, premisa de la serie: se respeta); «los sapiens **habrían contado** con lluvias monzónicas y con manantiales de agua dulce que hoy están bajo el mar» (S34: la entrada documenta las lluvias y los manantiales; la hipótesis es el cruce de Arabia); «**pudieron** liberar la energía» (S15, K04) y «**pudieron** favorecer las piernas largas» (S31, K17): vienen de la fuente. Caso 3 de la 32 (hipótesis con la incertidumbre en el contenido): se quedan; S34 podría pasar a indicativo en su primera mitad: «**Para cruzar Arabia, hace unos 70.000 años, había** lluvias monzónicas y manantiales de agua dulce que hoy están bajo el mar» (el cruce sigue sin afirmarse). Decide Luis.

**F17 · Normas 14 y 19: «bosquimanos» y «aborígenes». TEXTO. Gravedad B; alcance 2 frases.**
- «Holm recoge de **los bosquimanos** el cuento de Mantis» (S146; la entrada dice «de las notas de Bleek», K69); «los **aborígenes** ven el agua con su figura pintada cerca» (S153, la entrada habla de Australia, «tradición viva»). Las fuentes de 1961 escriben «Bushmen» y «natives»; la elección del término (san, bosquimanos; aborígenes australianos) es de Luis; la 19 vigila el tono, que aquí es descriptivo.

### 6.2 · Observaciones de alto nivel sin intervención recomendada

1. La premisa de la serie (la lengua se movió con la gente y los materiales) se declara en [P2]-[P4]; no se toca. El formato V se cumple: ningún «lectura mía», «traducción mía» ni nota de proceso en el cuerpo ni en la glosa; fechas de los hechos en AP (5 explícitas) sin a. C./d. C./BP en el cuerpo; párrafos de 145 palabras como máximo; frases de 58 como máximo.
2. Las citas inglesas están traducidas al español sin marca en el cuerpo (formato V); los originales están en la glosa entre « ». No se propone cambiar nada.
3. Las entradas (2) y (13) llevan avisos de la propia fuente («cifra que choca con el 85 % de agua que da el propio capítulo»; «la coincidencia con UR es gráfica»); el cuerpo evita el «90 %» de (2): bien.
4. La glosa pesa el 59 % del total, con 42 entradas de 153 palabras de media (5 pasan de 200); contexto respetado; hay aparato de «primera estantería» (ISBN, páginas del PDF, identificadores de Internet Archive: 50.7) que no se propone podar.
5. Capa política casi ausente salvo Lascaux y las sanguijuelas; pieza de lecturas dentro de una serie con ese rasgo.
6. «El agua como moneda y como botica» sigue pendiente de decisión (¿NATURPOLÍTICA?, 04/12/26).
7. La lectura de ocho lectores del 08/12/26 cubre II a VI; la I no se ha leído.
8. Falsos positivos de las herramientas: «Mount St. / Paul» partido en dos frases, tres `)` de la numeración «1) 2) 3)» en una cita de (13), «imperativos» y «segunda persona» por «mira» y «piensa».

### 6.3 · Hallazgos orgánicos sin texto plano (una sola respuesta verificable; Claude los resuelve con la autorización ☠)

| Id | Norma | Cita y alcance | Propuesta |
|---|---|---|---|
| O1 | 16 y 63.2 (TEXTO y GLOSA) | cursivas ausentes: «los primeros Homo» ([P11]) y los nombres científicos y títulos de la glosa, «unconditioned response» ([P18], (13)) | tabla M del apartado 9.2 (20 marcas) |
| O2 | 61.10 (fuera de la pieza) | `FUENTES.md`: las filas de Mashour y Alkire, Morgado, FECYT, Galán (Ekain), Esteve Blanch, Royo, UNESCO-ICOMOS, Cabré, Bandi y Holm, Ruggles y Cotte dicen «NATURHISTORIA»; las de Reznikoff y Díaz-Andreu dicen «NATURCIENCIA II» | «NATURPREHISTORIA I» en todas (el párrafo de Reznikoff y el de Díaz-Andreu pasaron a esta pieza el 04/12/26); y las páginas del cap. V (V6) |
| O3 | 63 (no medida) | «cauries» (¿«cauris»?), «wadis» (¿«uadis»?), «kelp», «springbok», «karst» | verificar en el DLE; si no constan, cursiva (extranjerismo) |

### 6.4 · Verificar contra fuente (no se dan por falsos; Claude los cierra con los textos)

| Id | Cuerpo | Lo que dice la entrada, la fuente conocida o el repositorio | Gravedad |
|---|---|---|---|
| V1 | S62 y S64: Ekain 1 «descubierta en 1969»; «Pasaron veinte años sin hallazgos, y en 2002 las exploraciones… dieron con Ekain 7» | 1969 + 20 = 1989; 2002 está a 33 años. La entrada (16) cita «Pasaron 20 años sin nuevos descubrimientos» sin ancla y avisa de que la cabecera de la fuente lleva «Diciembre de 1992»; `NATURA-NOTAS-DE-TRABAJO.md` (255, banderas) deja sin resolver la fecha | M-A |
| V2 | S19: «deja a los medios acuáticos con un papel importante, incluso definitivo» | litote de la fuente: «esto no significa que los medios acuáticos no jugaran…» (K08) | A |
| V3 | S94: «Esas cuevas son huecos que el agua excavó, y por eso resuenan» | la entrada (21) lo limita a Ekain («lo cuenta Galán para Ekain»); ninguna fuente de Reznikoff dice que el agua excavara Le Portel, Niaux, Arcy-sur-Cure u Oxocelhaya (K50) | A |
| V4 | S38: «la Oceanía remota, al este de Melanesia y Polinesia» | la entrada (10) no sitúa la Oceanía remota; la geografía habitual incluye la Polinesia en la Oceanía remota (K22) | M |
| V5 | entrada (21): «(en *Archaeoacoustics*, C. Scarre y G. Lawson (eds.), McDonald Institute, Cambridge, 2006)» | `FUENTES.md` (fila de Reznikoff): «volumen no nombrado en el PDF, por mis datos previos *Archaeoacoustics*, Cambridge, 2006, sin cotejar»; `NATURA-NOTAS-DE-TRABAJO.md`: «dato de memoria» | M |
| V6 | entradas (2), (3), (4), (5) y (7): pp. 165-166 y 183-190 del cap. V | `NOTAS-LA-GRAN-HISTORIA-DEL-AGUA.md` («Estado final de lectura»): «cap. V (págs. 157-208, con saltos en 160-170 y 183-191)»; `FUENTES.md`: «cap. V págs. 157-160, 170-183 y 191-208». Las mismas notas citan pp. 183-190 en «Pistas» (leídas); pp. 165-166 no constan | M |
| V7 | S122 y S136: «la UNESCO lo escribe en Namibia en 2007»; «El estudio de ICOMOS y la UNESCO» | (27) cita un documento de agosto de 2012 (2007 = inscripción); (33) es «ICOMOS e IAU, en el contexto de la Convención de la UNESCO» (K60, K66) | B |
| V8 | entrada (22): «Tomasso Mattioli» | grafía del nombre propio a cotejar con la ficha de *La Linde* 5 (¿«Tommaso»?); `FUENTES.md` repite «Tomasso» | B |
| V9 | S159-S162: «Plinio dijo hacia 1.900 AP», «Dioscórides… venenos… hasta la Edad Media», «Entre 250 y 100 AP se criaron en estanques de España, Portugal y Francia y se importaron por mar», «descubierta hace poco» | la entrada (41) no fecha a Plinio, no recoge a Dioscórides más allá de la obra, da solo España a mediados del XIX (Madoz) y no fecha el descubrimiento (K73-K75, K77) | M |
| V10 | S18: «Alister Hardy» | la entrada (4) dice «A. C. Hardy, biólogo marino» (K07) | B |
| V11 | S140 y S143-S144: «solsticios»; «se contaban lunas» (Nabta Playa) | (34) dice «lunar and solar observations»; (36) «astronomically aligned» (K67, K68) | B |
| V12 | S62: «con uno de los conjuntos magdalenienses más importantes de la región» | la entrada (16) lo elide con […]; `NATURA-NOTAS-DE-TRABAJO.md` (255): «el pasaje… no se usó en el texto» (K31) | M |

Ninguna de las verificaciones se resuelve en este informe: el Ultra no tiene los textos. Pesan más las fuentes con lectura parcial en `FUENTES.md`: *La gran historia del agua* (cap. V, «ABIERTO PARCIAL»), Mashour y Alkire (pp. 59-60), Morgado (p. 515), FECYT (cap. 1 y Pavlov), Galán (por apartados), Díaz-Andreu et al. (pp. 18, 20, 23 y 24) y Cabré (pp. 9, 133, 150, 154 y 155).

### 6.5 · Categoría «sin incumplimientos sustanciales»

No procede: hay 28 correcciones del lote C, 17 fricciones y 12 puntos «verificar». No se cierra la pieza.

### 6.6 · Tabla Margarita

Sin crítica externa pendiente de esta pieza (fila 72): la lectura de ocho lectores del 08/12/26 no incluye la I. Ledger del Ultra: falsos positivos de la herramienta anotados en 6.2 (8); ninguno de lectores.


## 7 · Cotejo cuerpo-glosa (tarea propia de esta pieza)

### 7.1 · Método y resultado

Se recorrió cada una de las 166 frases del cuerpo y se contrastó cada afirmación factual (cifra, fecha, nombre, lugar, atribución, cita) con la entrada de glosa de su llamada {n}. Las llamadas de [P14], [P18], [P21], [P22], [P25], [P29], [P30], [P32] y [P48] están en el párrafo contiguo; se acepta (la convención de la serie pone la llamada en el último párrafo del grupo). **Respaldo «sí»**: la entrada recoge el dato con cita, cifra o nombre. **«parcial»**: la entrada recoge parte, lo matiza, da otra cifra o la cita del cuerpo no es literal. **«NO»**: la entrada no trae el dato. Todo lo que no es «sí» queda como **«verificar contra fuente»**, nunca como falso: no tengo los PDF y el dato puede estar en la fuente sin estar en la entrada. Las búsquedas de palabras en `urtz.html` para saber si el dato consta en otra pestaña se declaran donde se usan.

**Resultado:** 79 puntos sin respaldo completo, **48 NO y 31 parciales**, repartidos en 71 de las 166 frases y en 42 de los 51 párrafos; 12 de ellos pasan a «verificar contra fuente» con más peso (V1-V12, apartado 6.4). Los puntos K agrupan las afirmaciones de una misma frase que comparten entrada y respaldo, de modo que el recuento de afirmaciones individuales sin respaldo es mayor que 79 (por ejemplo, K09 son dos lugares y K14 son un lugar y una lista de cuatro animales). Las que figuraban en el encargo constan como K35 («doctor en antropología social»), K01 («estrés hídrico»), K59 («rinocerontes, elefantes, avestruces y jirafas»), K62 («época romana»), K75 («Portugal y Francia»), K57 («Albarracín», «Aldehuela de Liestos»), K58 («Baños de Ariño») y K46 («1983»).


### 7.2 · Afirmaciones sin respaldo (NO) o con respaldo parcial: «verificar contra fuente»

| Id | S | [P] | Afirmación del cuerpo | Entrada | Respaldo | Qué falta |
|---|---|---|---|---|---|---|
| K01 | S10 | P5 | «por el estrés hídrico que sufrieron nuestros ancestros» | (1) | NO | La entrada recoge «usar entre un 30 % y un 50 % menos de agua al día» (Pontzer et al., 2021) y no la causa. |
| K02 | S11 | P6 | «el cerebro es el más caro» | (2) | NO | La entrada da 2 % del peso y algo más del 20 % del oxígeno y de la glucosa; no dice «el más caro» ni compara con otros órganos. |
| K03 | S13 | P6 | «se acumulan por la cadena trófica en moluscos y peces» | (2) | parcial | La entrada nombra fitoplancton, algas y «alimentos acuáticos»; la cadena trófica y «moluscos y peces» no constan en ella (moluscos y peces están en (3)). |
| K04 | S15 | P7 | «pudieron liberar la energía que hizo crecer el cerebro» | (3) | parcial | La entrada dice «podrían haber iniciado o acelerado el proceso de encefalización»; «liberar la energía» no consta. |
| K05 | S16 | P7 | «apoyada nutricionalmente por esos alimentos» | (3) | NO | La entrada da la selección sexual (Joordens et al., 2014) y no su apoyo nutricional. |
| K06 | S17 | P8 | «una hipótesis que los manuales dejaron de mencionar» | (4) | parcial | La entrada dice «En la actualidad ni siquiera se menciona»; «dejaron de» presupone que antes se mencionaba. |
| K07 | S18 | P8 | «Alister Hardy»; «rasgos únicos de la humanidad» | (4) | parcial | La entrada escribe «A. C. Hardy» («biólogo marino»); «Alister» y «únicos» no constan. |
| K08 | S19 | P8 | «deja a los medios acuáticos con un papel importante, incluso definitivo» | (4) | parcial | La entrada es una litote: «esto no significa que los medios acuáticos no jugaran un papel importante e incluso definitivo». La fuente lo deja abierto; el cuerpo lo afirma. |
| K09 | S21 | P9 | «entre Malasia y Sumatra»; «de Jolo y Célebes» | (5) | NO | La entrada nombra el archipiélago de Mergui, los orang laut y los sama-bajau, sin ubicaciones. |
| K10 | S24 | P10 | «Oriente Medio» (primeras retiradas) | (7) | NO | La entrada cita «Balcanes y la cuenca de los Cárpatos». |
| K11 | S24 | P10 | «en el noroeste ibérico» (últimos refugios) | (7) | parcial | La entrada dice «el sur de la península, el mar Negro y zonas próximas a la costa atlántica»; omite el mar Negro y no dice «noroeste». |
| K12 | S25 | P10 | «como oasis de agua dulce»; «En las glaciaciones» | (7) | parcial | La entrada dice «acuíferos costeros que brotan en la plataforma emergida al bajar el mar»; «oasis» solo figura en la cabecera. |
| K13 | S26 | P10 | «En Kudaro, en el Cáucaso» | (7) | NO | La entrada nombra Kudaro y las «evidencias indirectas del consumo de salmón»; no dice dónde está. |
| K14 | S27 | P10 | «en Gibraltar»; «moluscos, peces, focas y delfines» | (7) | NO | La entrada solo nombra «Gorham y Vanguard (Finlayson, 2015)». |
| K15 | S27 | P10 | «almejas con las que hacían herramientas» | (7) | parcial | La entrada dice «se cree que se sumergían a varios metros para seleccionar las almejas»; «herramientas» no consta. |
| K16 | S30 | P11 | «Con una gran sequía»; «herramientas de piedra» | (8) | NO | La entrada recoge refugios rocosos que reducen el coste de ir al agua; no la sequía ni las herramientas. |
| K17 | S31 | P11 | «las limitaciones de agua en la estación seca»; «las piernas largas» | (8) | NO | La entrada solo da la cita sobre «capacidad craneal» y «Es una sugerencia de los autores». |
| K18 | S33 | P12 | «peces, tortugas, cocodrilos y mamíferos acuáticos»; «con sus piernas largas… a lo largo del año» | (9) | NO | La entrada dice «restos de especies acuáticas o semiacuáticas «hasta un 7 % de la fauna total»». |
| K19 | S34 | P12 | «hace unos 70.000 años» | (9) | parcial | La entrada da «hace 70 000-60 000 años». |
| K20 | S34 | P12 | «porque la costa de entonces estaba en otro lugar» | (9) | parcial | La entrada dice «manantiales submarinos de agua dulce»; el motivo de que hoy estén bajo el mar es inferencia del cuerpo. |
| K21 | S36 | P12 | «ya las expediciones marítimas de Homo erectus favorecieron una comunicación verbal rudimentaria» | (9) | parcial | La entrada dice que «algunos autores» ven «algún tipo de comunicación verbal (lenguaje rudimentario)»; el vínculo con las expediciones no consta. |
| K22 | S38 | P13 | «la Oceanía remota, al este de Melanesia y Polinesia» | (10) | NO | La entrada no sitúa la Oceanía remota. La geografía habitual incluye la Polinesia en la Oceanía remota: verificar la expresión contra la fuente. |
| K23 | S39 | P13 | «con atolones cuyos únicos recursos eran acuáticos» | (10) | NO | La entrada no menciona atolones. |
| K24 | S40 | P13 | «viaje por la costa del Pacífico»; «en el sur de Chile»; «obligó a abandonar el campamento» | (10) | NO | La entrada dice «Monte Verde, datado en 14 600 años» y la subida del nivel freático; no da la costa del Pacífico ni el sur de Chile (NO) ni el abandono del campamento (parcial). |
| K25 | S42 | P14 | «emociones primitivas que ponen al organismo en alerta y le preparan el cerebro para la acción» | (11) | NO | La entrada cita «extensión de influencias emocionales primitivas muy básicas o primordiales»; el efecto sobre el organismo no consta. |
| K26 | S44 | P15 | «lo que muestra que sus receptores internos funcionan» | (11) | parcial | La entrada dice «lo cual sugiere que funcionan sus interoreceptores» (C5). |
| K27 | S46 | P15 | «Ese acoplamiento… es, dicen, probablemente la base del surgimiento de la conciencia» | (11) | NO | La entrada no recoge ni «acoplamiento» ni «probablemente la base». |
| K28 | S51 | P17 | «una persona que lleva horas sin comer» | (13) | NO | La cita de la entrada arranca en «recordamos aquella paella que comimos hace unos días». |
| K29 | S56 | P19 | «cuando la humanidad sueña con aventuras lejos de la Tierra» | (14) | NO | La entrada solo trae las dos citas de la conclusión. |
| K30 | S61 | P21 | «Ekain, la cueva de los caballos» | (16) | NO | La entrada habla de «pinturas rupestres», no de caballos. |
| K31 | S62 | P21 | «con uno de los conjuntos magdalenienses más importantes de la región» | (16) | NO | La entrada elide ese pasaje con […]. `NATURA-NOTAS-DE-TRABAJO.md` (banderas de la sección 255) dice que ese pasaje «no se usó en el texto»: verificar contra la fuente. |
| K32 | S64 | P22 | «en 2002 las exploraciones de Aranzadi dieron con Ekain 7» | (16) | parcial | La entrada dice «exploraciones de 2002» y firma Galán (Sociedad de Ciencias Aranzadi); la autoría de las exploraciones no consta. Aritmética: V1. |
| K33 | S65 | P22 | «han jugado por tanto un destacado papel en la excavación de conductos» | (16) | parcial | Cita no literal: la entrada dice «deben haber jugado por tanto un destacado papel» (C10). |
| K34 | S68 | P23 | «Los caballos están pintados en un tubo» | (16) | parcial | La entrada dice «galería principal (donde se encuentran las pinturas rupestres)»; «caballos» no consta (K30). |
| K35 | S70 | P24 | «doctor en antropología social» | (17) | NO | La entrada nombra a Jaume Esteve Blanch y el congreso AIBR 2018; no su titulación. |
| K36 | S70 | P24 | «sobre todo las de El Castillo» | (17) | parcial | La entrada pone El Castillo como ejemplo (Fig. VII); «sobre todo» no consta. |
| K37 | S72 | P24 | «interpretaciones trascendentes» | (17) | parcial | Cita incompleta: la entrada dice «interpretaciones trascendentes excesivas» (C11). |
| K38 | S73 | P25 | «con la cuenta de probabilidades que NATURCIENCIA II recoge» | — | NO | Referencia obsoleta: NATURCIENCIA II ya no contiene a Reznikoff (0 apariciones en `urtz.html`); las probabilidades están en [P31] y en (21) (C12). |
| K39 | S77 | P26 | «once cuevas hispanas» | (18) | NO | La entrada dice «Pike et al., 2012, once cuevas»; sin país. |
| K40 | S79 | P26 | «en El Sidrón el método falló por la contaminación de torio» | (18) | NO | La entrada cita «The uranium-series disequilibrium method did not work adequately» (Torres et al., 2010); no da la causa. |
| K41 | S81-S82 | P27 | «prados abonados o con ganado»; «en abrigos al aire libre» | (19) | parcial | La entrada dice «abonos y excrementos» y no menciona abrigos al aire libre. |
| K42 | S84 | P28 | «el filólogo Xulio Viejo»; «con un aumentativo en -on» | (20) | NO | La entrada dice «con consulta a Xulio Viejo (Universidad de Oviedo)»; «filólogo» no consta, y el aumentativo no se da para *situlone*. |
| K43 | S85 | P28 | «un sumidero y un contenedor de agua»; «durante siglos» | (20) | NO | La entrada dice «sitios donde se acumula o se recoge el agua» y «octubre a junio»; ni sumidero ni «siglos». |
| K44 | S86 | P28 | «la cueva de los neandertales» | (20) | parcial | La entrada no dice que El Sidrón sea un yacimiento neandertal; las entradas (7) y (18) lo nombran por separado. |
| K45 | S1 | P1 | «hoy se oye como un nombre de persona» | (20) | parcial | La entrada dice que el nombre «se vinculaba al aumentativo de un nombre de persona o a seres de la mitología asturiana»; el «hoy» no consta. |
| K46 | S88 | P29 | «que comunicó en 1983 sus primeros resultados» | (21) | NO | Ninguna entrada trae 1983; (21) es de 2006. |
| K47 | S90 | P30 | «unos puntos rojos de uno o dos centímetros»; «Entre los signos no figurativos» | (21) | NO | La entrada dice «red dots or marks» sin tamaño. |
| K48 | S91 | P30 | «zumbido de boca cerrada»; «enciende la luz cuando el túnel resuena y mira la pared» | (21) | NO | La entrada dice solo «by blind trial» y «using the sound as a kind of sonar». |
| K49 | S93 | P31 | «casi a oscuras»; «para saber si había espacio delante» | (21) | parcial | La entrada trae «as a kind of sonar»; el fin de la exploración no consta. |
| K50 | S94 | P31 | «Esas cuevas son huecos que el agua excavó, y por eso resuenan» | (21) | NO | La propia entrada limita lo excavado por el agua a Ekain: «Que las cuevas las excavara el agua lo cuenta Galán para Ekain». Para Le Portel, Niaux, Arcy-sur-Cure y Oxocelhaya no hay dato. |
| K51 | S99 | P33 | «ellos miden además en abrigos parecidos sin pinturas» | (22) | parcial | La entrada dice que es «una revisión de la bibliografía y de los proyectos en curso» y que «toman muestras»; quién mide no se precisa. |
| K52 | S107 | P35 | «el agua elige el sitio» | (24) | parcial | La entrada cita «la predilección que… tenía el hombre primitivo»; el sujeto «agua» es lectura de la pieza (F5). |
| K53 | S109 | P36 | «en el término de Alcañiz» | (25) | NO | La entrada (25) no lo dice; consta en la entrada (28) de NATURETIMOLOGÍA IV («La fuente está en el término de Alcañiz (Teruel)»). |
| K54 | S109 | P36 | «un covacho con puntos rojos»; «Val del Charco del Agua Amarga» | (25) | NO | La entrada da las dos denominaciones de Cabré y la fuente salitrosa; no el covacho, los puntos rojos ni el nombre del valle. |
| K55 | S109 | P36 | «por la cuesta que ha bajado el visitante» | (25) | NO | La entrada solo cita «la denominaremos de la Cuesta de Pel». |
| K56 | S115 | P37 | «¿barranco Hondo?» | (26) | parcial | Cita recortada: la entrada dice «¿Abrigo del barranco Hondo?» (C15). |
| K57 | S116 | P37 | «Fuente del Cabrerizo, en Albarracín»; «Fuente del Sapo, en Aldehuela de Liestos» | (26) | NO | La entrada da los números del mapa (57 y 82 llevan «Fuente») y no los nombres ni los municipios. |
| K58 | S116 | P37 | «los Baños de Ariño» | (26) | parcial | La entrada dice «38 (Los Baños)»; «de Ariño» no consta. |
| K59 | S119 | P38 | «con rinocerontes, elefantes, avestruces y jirafas» | (27) | NO | La entrada cita «rock petroglyphs (engravings)» y los «six painted rock shelters»; sin fauna. |
| K60 | S122 | P38 | «la UNESCO lo escribe en Namibia en 2007» | (27) | parcial | La entrada cita un documento de agosto de 2012; 2007 es el año de inscripción («2007 - Twyfelfontein»). Verificar que el texto del valor universal excepcional es de 2007. |
| K61 | S124 | P39 | «el valle del río Vero, en Huesca» | (28) | NO | La entrada no dice Huesca. |
| K62 | S124 | P39 | «hasta el Neolítico, el Bronce y la época romana» | (28) | NO | La entrada dice «hasta el Neolítico». |
| K63 | S126 | P40 | «en Omán» | (29) | NO | La entrada dice «Al-Hajar Mountains, Arabian Peninsula». |
| K64 | S130 | P41 | «Bandi se extraña de que… hayan llegado hasta hoy»; «lo atribuye al clima seco y a la película de sinter» | (31) | parcial | La entrada trae los pasajes («the climate of eastern Spain is very dry»; «they were only to a very limited extent protected by overhanging rocks»; el sinter) sin decir que Bandi se extrañe ni que atribuya la conservación a ellos. |
| K65 | S134 | P42 | «El agua puso el color» | (31)/(32) | NO | Las entradas dicen que el agua dejó una película de sinter y que mojar «saca los colores»; que el agua «puso» el color no consta (imagen: F5). |
| K66 | S136 | P43 | «El estudio de ICOMOS y la UNESCO sobre patrimonio astronómico» | (33) | parcial | La entrada dice «ICOMOS e IAU» (Unión Astronómica Internacional), «en el contexto de la Convención del Patrimonio Mundial de la UNESCO». |
| K67 | S140 | P44 | «un registro día a día de las fases de la luna y de los solsticios» | (34) | parcial | La entrada dice «day-by-day lunar and solar observations»; «solsticios» no consta. |
| K68 | S143-S144 | P45 | «El estudio los lee por las lunas y los astros»; «se contaban lunas» (Nabta Playa) | (36) | NO | La entrada dice «astronomically aligned»; las lunas no constan para Nabta Playa. |
| K69 | S146 | P46 | «recoge de los bosquimanos el cuento de Mantis» | (37) | NO | La entrada dice que Holm lo toma «de las notas de Bleek que dio a conocer su hija Dorothea». |
| K70 | S146 | P46 | «que rescata a su hermana la cría de springbok de la tripa de un elefante»; «la nube que Mantis desgarra» | (37) | NO | La entrada solo trae la lectura de la tormenta (springbok = relámpago difuso, Mantis = rayo, elefante = nube). |
| K71 | S147-S148 | P46 | «en las Drakensberg»; «lluvia en las patas y en la trompa inacabada» | (37) | NO | La entrada dice «Mount St. Paul» y «fine brush-strokes suggesting rain»; ni cordillera ni patas ni trompa. |
| K72 | S155 | P49 | «Del mar salió la primera moneda» | (40) | parcial | La entrada dice «primera moneda documentada de la historia» (C16). |
| K73 | S159 | P50 | «Plinio dijo hacia 1.900 AP» | (41) | NO | La entrada cita a Plinio sin fecha. |
| K74 | S159 | P50 | «Dioscórides recopiló los remedios y venenos de su tiempo, cuyas recetas se usaron hasta la Edad Media» | (41) | NO | La entrada dice solo «Dioscórides, De materia medica». |
| K75 | S161 | P50 | «Entre 250 y 100 AP se criaron en estanques de España, Portugal y Francia y se importaron por mar» | (41) | NO | La entrada dice «Solo en España, a mediados del siglo XIX, el tráfico de importación/exportación […] suponía el trasiego de entre 10 000 y un millón de sanguijuelas al año» (Madoz, 1845-1850); ni la cría en estanques, ni Portugal y Francia, ni «por mar», ni 250 AP. |
| K76 | S161 | P50 | «la sobreexplotación las dejó prácticamente extintas» | (41) | parcial | La entrada cita «prácticamente extintos en la mayor parte de la península ibérica»; la causa solo figura en la cabecera («sobreexplotación»). |
| K77 | S162 | P50 | «descubierta hace poco» | (41) | NO | La entrada no fecha el descubrimiento de la subespecie (y «hace poco» envejece, 50.8). |
| K78 | S165 | P51 | «Filtran las esponjas cada día un gran volumen de agua» | (42) | NO | La entrada no da el volumen ni la frecuencia. |
| K79 | S4 | P3 | «genomas… pulsos que llegan de Italia, de los Balcanes y de la estepa, y sílex, conchas, ámbar, obsidiana y hueso de ballena… más de treinta mil años» | — | NO | Sin llamada ni entrada en esta glosa. Respaldo en otras pestañas por búsqueda de palabras: pulsos (II, III, IV, VI), estepa (V, VI), obsidiana y ámbar (V), hueso de ballena (III): verificar contra sus glosas. |

### 7.3 · Lo que sí respalda cada entrada (respaldo «sí»)

Para cada entrada, las afirmaciones del cuerpo que su cita o su dato recogen. Lo que el cuerpo añade y la entrada no recoge está en 7.2.

| Entrada | Afirmaciones del cuerpo con respaldo «sí» |
|---|---|
| (1) | 60-65 % de un adulto; 85 % de pulmones y cerebro; 75 % de corazón, hígado y riñones; cerca de 95 % de los ojos; un mes sin comer y tres días sin beber; estudio de 2021: entre 30 y 50 % menos de agua que los simios antropomorfos |
| (2) | 2 % del peso y algo más del 20 % del oxígeno y de la glucosa; los lípidos como mayor componente estructural; araquidónico y docosahexaenoico; alimentos acuáticos, fitoplancton y algas; hierro, yodo y vitaminas |
| (3) | peces y moluscos con nutrientes esenciales y hormonas; sequías del Pleistoceno que empujan a las costas; selección direccional, posiblemente sexual (Joordens et al., 2014) |
| (4) | Elaine Morgan, años setenta; rasgos que quería explicar (pelo, grasa, laringe, bipedismo); cita «desde un incómodo silencio a fuertes críticas» |
| (5) | moken (Mergui), orang laut y sama-bajau; buceo a más de cincuenta metros; cerca de quince minutos; enfocar dentro del agua; primates no humanos que se bañan, nadan, vadean y se sumergen |
| (6) | Menéndez Viso: fascinación por el agua y «relación religiosa» (Harrod, 2014) |
| (7) | neandertales fuera de los Balcanes y la cuenca de los Cárpatos; mayor número de yacimientos junto a grandes ríos o costas; acuíferos costeros que brotan al bajar el mar; salmón en Kudaro; Gorham y Vanguard; almejas de la Grotta dei Moscerini; «oído de surfista» |
| (8) | más del 95 % de los yacimientos de australopitecos con agua y árboles; 30 %; refugios rocosos que reducen el coste; cita sobre recordar dónde están las fuentes de agua |
| (9) | hasta un 7 % de la fauna con especies acuáticas; primera especie que sale del continente natal; Arabia con lluvias monzónicas y manantiales submarinos; Australia hace unos 50.000 años, 100 km, balsas y navegación; lenguaje rudimentario en *H. erectus* |
| (10) | Oceanía remota hace 3.500-3.000 años, 40.000 años después de la cercana; 800-2.000 y 2.400-4.100 km; triángulo polinesio; autopista de algas; Monte Verde 14.600 años; nivel freático y turbera |
| (11) | Mashour y Alkire; extensión de emociones primitivas; instintos de Denton (sed, respirar, hambre, deseo sexual); rana deshidratada junto a una fuente al sol, con la cita; lagartija |
| (12) | Morgado Bernal (Instituto de Neurociencia, UAB); la conciencia como estado de la mente; cita de los estados del agua |
| (13) | FECYT, 2007, Dierssen; paella y «se nos hace agua»; Pavlov: US, UR y CS; «prácticamente idéntica»; UR = *unconditioned response* |
| (14) | las dos citas de la conclusión del capítulo |
| (15) | Rasilla: yacimientos cerca del agua; Paleolítico Superior en cuevas y abrigos; el agua genera las cuevas; aguas termales y minero-medicinales; «¿Casualidad o estrategia?» |
| (16) | Ekain 1 (1969), «fósil», red hidrológica activa desconocida, infiltración local en un solo episodio; veinte años sin nuevos descubrimientos; Ekain 7, 102 m, río subterráneo, 25 m bajo el Beliosoro; captura; 420 m, +17 m, génesis freática, pavimentos y coladas, humedad del 94 % |
| (17) | Esteve Blanch, congreso de 2018; cursos, estanques y cascadas; El Castillo; dos líneas de puntos rojos paralelas al suelo; lluvias o deshielos; lecho seco con surcos; «altamente sospechosas…»; «inmanente y utilitarista» |
| (18) | calcita y uranio-torio; Pike et al. 2012 (once cuevas); Hoffmann et al. 2018 (La Pasiega, Maltravieso, Ardales, unos 65.000 años); pérdida de uranio que envejece; circulación del agua cambiante; El Sidrón; estudiar crecimiento, disolución, paradas y arranques |
| (19) | el agua disuelve la caliza y favorece los microorganismos; escorrentía por las paredes con grafías; trapos húmedos y pérdida del color |
| (20) | *situlum*, «vasija… para coger agua», «caldero»; *\*situlone*; agua de octubre a junio; nombre de persona o mitología asturiana |
| (21) | Le Portel 80 %, Niaux 90 %, Salon Noir y «capilla románica», Arcy-sur-Cure más del 80 %; túneles de 6 m (Oxocelhaya) y 10 m (Le Portel) en el punto de máxima resonancia; margen de 10 cm; 100 a 1, 60 a 1, 6.000 a 1; «un millón a uno»; sonar |
| (22) | Díaz-Andreu, García Benito y Mattioli; Reznikoff y Dauvois (1988; Le Portel, Fontanet, Niaux); Waller; Songs of the Caves y sus cinco cuevas; pruebas de control; Barranco del Mortero (Teruel), Valltorta (Castellón), Barranc de l’Infern; barranco = relieve que el agua excava |
| (23) | Cabré (1915), Bajo Aragón, «carencia del agua»; Calapatá y Valrobira |
| (24) | «jamás le falta el agua»; «predilección…»; el «luego» |
| (25) | «de la Cuesta de Pel»; fuente de aguas salitrosas a tres kilómetros; «el Charco del Agua Amarga»; la Cueva del Charco del Agua Amarga |
| (26) | 85 yacimientos; 12 barrancos más 5 nombres de agua; el «¿barranco Hondo?» con interrogante; río Guart, Fuentes de San Cristóbal, Presa de Civán, Pozos Boyetes |
| (27) | Namibia; 2007; mayores concentraciones de grabados de África; seis abrigos con figuras humanas en ocre rojo; cita del valor universal; *Fontein* = fuente |
| (28) | Utrilla; río Vero; desde hace unos 25.000 años; Fuente del Trucho; Neolítico; «un lugar sagrado en la Prehistoria»; oso de 1,5 m; equinoccios y ventana cenital |
| (29) | Fossati; Al-Hajar; tortugas marinas, anémonas o estrellas de mar; wadis como sistema de caminos desde 1.000 a. C. (2.950 AP) |
| (30) | saliente-dosel de Valrobira; ciervo sin saliente en Agua Amarga |
| (31) | Bandi (1961): clima seco; protección parcial por salientes; película de sinter |
| (32) | rociar, frotar y tocar las pinturas; el oxígeno del agua sobre la caliza; medio siglo; «Mujeres danzantes» de Cogul |
| (33) | Lascaux: 1940 y 1963; entrada ensanchada, suelo bajado, luz eléctrica, aire acondicionado y esclusas; turismo de masas desde finales de los cuarenta; hongos desde 2001 |
| (34) | hueso de Thaïs: cueva junto a los ríos Bourne e Isère con galerías de agua; hacia 12.000 AP; hasta tres años y medio |
| (35) | Ishango: entre 25.000 y 16.000 años; terraza de pescadores y recolectores junto al Semliki y el lago Eduardo; bases 10 y 12; lunaciones |
| (36) | Nabta Playa: desierto occidental de Egipto; pastores; monolitos; lago extinguido; alineaciones «muy controvertidas» |
| (37) | cuento de Mantis (Holm, notas de Bleek): springbok = relámpago, Mantis = rayo, elefante = nube; elefante de Mount St. Paul con «finas pinceladas»; hueso de La Madeleine con lluvia en los colmillos |
| (38) | wondjina = personificación de la lluvia; una figura por cada arroyo, charca o fuente; «en una pared de roca en lo alto de la ladera»; el jefe repinta antes de las lluvias; sustancia anímica |
| (39) | Ungud «se identifica con el agua»; «hizo el agua profunda» |
| (40) | cauries (*Monetaria moneta*); antigua China, 2200 a. C. (4.150 AP); conchas como moneda; tilapia y bagre en Egipto |
| (41) | Plinio, cita; *De materia medica*; sanguijuelas desde Grecia y Egipto; entre 10.000 y un millón al año en España a mediados del XIX (hacia 100 AP); prácticamente extintas en la mayor parte de la península ibérica (cita de la entrada); *Hirudo verbana bilineata* en León y Álava; quirófanos e injertos; piel de tilapia |
| (42) | las esponjas filtran agua con patógenos y desarrollan compuestos antibióticos; avarol de *Dysidea avara* y psoriasis; ascidias y el primer fármaco antitumoral marino |

### 7.4 · Aritmética interna

| Comprobación | Resultado |
|---|---|
| 12 barrancos + 5 nombres de agua = 17 ([P37] S115-S116; entrada (26): doce números 4, 5, 12, 14, 26, 51, 57, 62, 64, 66, 67 y 82, y cinco 3, 6, 24, 38 y 43) | cuadra |
| 17 + 1 («¿barranco Hondo?», n.º 46) = 18 | cuadra |
| 85 yacimientos ([P37] S114; entrada (26): «85 números, de Corral de Lafita a Chilos II») | cuadra |
| 100 a 1 × 60 a 1 = 6.000 a 1 ([P31] S92; entrada (21)) | cuadra |
| 2200 a. C. = 4.150 AP ([P49]; entrada (40)); 1.000 a. C. = 2.950 AP ([P40]; entrada (29)); mediados del siglo XIX (Madoz, 1845-1850) = 105-100 AP ([P50]; entrada (41)) | cuadra |
| 1,5 m = «metro y medio»; 3½ años = «tres años y medio»; 3500-3000 = «3.500-3.000» | cuadra |
| 70.000 ([P12]) frente a 70 000-60 000 (entrada (9)) | parcial (K19) |
| «Plinio hacia 1.900 AP» (≈ 50 d. C.): Plinio el Viejo murió en 79 d. C. (≈ 1.871 AP); sin fecha en la entrada | verificar (K73) |
| 1969 + «veinte años» = 1989 frente a 2002 (33 años) | **no cuadra** (V1) |
| «85 % de agua en el cerebro» (S9) frente a «AA y DHA ~90 % de la composición química del cerebro» (entrada (2)) | la entrada avisa de la contradicción de la fuente; el cuerpo evita la cifra de 90 %: cuadra |
| «entre el 60 y el 65 %» ([P5]) = «60-65 %» (entrada (1)) | cuadra |
| Reznikoff: «80 %», «90 %», «más del 80 %» ([P29]) = entrada (21) | cuadra |
| 420 m y +17 m; 102 m y 25 m; 94 % ([P22]-[P23]) = entrada (16) | cuadra |
| 12.000 AP (Thaïs); 25.000-16.000 (Ishango); 14.600 (Monte Verde); 40.000 años; 800-2.000 y 2.400-4.100 km | cuadran con (34), (35), (10) |

### 7.5 · Numeración de llamadas y entradas

42 llamadas {1} a {42} y 42 entradas (1) a (42): iguales, consecutivas y con la primera aparición de cada llamada en orden de lectura; 0 entradas sin llamada y 0 llamadas sin entrada (la batería: «42 llamadas, 42 entradas, orden correcto»). Llamadas dobles al final del párrafo: {5}{6} ([P9]), {30}{31} ([P41]), {34}{35} ([P44]), {38}{39} ([P47]); una llamada a mitad de párrafo: {14} ([P19], tras la segunda cita). Nueve párrafos con afirmaciones de fuente sin llamada propia (apoyadas en la del párrafo contiguo): [P14], [P18], [P21], [P22], [P25], [P29], [P30], [P32], [P48], más [P2]-[P4] (premisa de la serie, sin fuente). Cabeceras «Autor: tema: título» en las 42; 21 no son palabra del cuerpo (convención de la serie NAT; 18.7). La entrada (40) abre con «Mismo capítulo» sin que la anterior, (39), sea del mismo autor; «Mismo capítulo» en (18), (19) y (20) sigue a (17), de otro autor (C22-C26).

### 7.6 · Referencias internas a otras piezas

- [P23] S67 «Es la captura de ríos de NATURETIMOLOGÍA III»: **sí** (NATURETIMOLOGÍA III, «Captura y presa», define la «captura fluvial»: «desmembración de una porción de una corriente fluvial por la cabecera de otra»; verificado por búsqueda en `urtz.html`).
- [P25] S73 «la cuenta de probabilidades que NATURCIENCIA II recoge»: **obsoleta** (K38, C12): NATURCIENCIA II no contiene a Reznikoff; las probabilidades están en [P31].
- [P39] S123 «Dos resúmenes más del mismo seminario»: el seminario (UIMP-Pirineos, Universidad de Zaragoza con ICOMOS-España) solo se nombra en las entradas (28) y (29); no hay antecedente en el cuerpo (informativo).
- [P3] S4 «Las dos primeras partes están medidas»: respaldo en otras pestañas de la serie (K79).


## 8 · Fechas en el cuerpo (a. C., d. C., BP, «siglo» y fechas sin AP)

**Resultado:** en el cuerpo hay **0 «a. C.», 0 «d. C.» y 0 «BP»**; «siglo» aparece 2 veces como duración y ninguna como fecha; **AP explícito: 5 casos**. Las citas y los títulos conservan la fecha de su fuente (formato V); las de la glosa («2200 a. C.», «1,000 BC», «25.000 BP», «mediados del siglo XIX») son literales y no se tocan.

### 8.1 · AP explícito (formato V): conversión comprobada

| S | [P] | Cuerpo | Fecha de la entrada | Conversión |
|---|---|---|---|---|
| S126 | P40 | «desde unos 2.950 AP hasta nuestros días» | (29) «about 1,000 BC» | 1.000 + 1.950 = 2.950: cuadra |
| S156 | P49 | «hacia 4.150 AP» | (40) «hacia el año 2200 a. C.» | 2.200 + 1.950 = 4.150: cuadra |
| S159 | P50 | «Plinio dijo hacia 1.900 AP» | (41) sin fecha | ≈ 50 d. C.; Plinio el Viejo escribió hacia el 77 d. C. (≈ 1.873 AP): sin respaldo en la entrada (K73, V9) |
| S161 | P50 | «Entre 250 y 100 AP se criaron…» | (41) «a mediados del siglo XIX» (Madoz, 1845-1850) | 100 AP = 1850 cuadra; 250 AP (= 1700) no consta (K75) |
| S161 | P50 | «entre diez mil y un millón al año en España hacia 100 AP» | (41) ídem | cuadra |

### 8.2 · «Hace N años» y «N años» sin la sigla AP (informativo)

| S | [P] | Cuerpo | Entrada |
|---|---|---|---|
| S4 | P3 | «a lo largo de más de treinta mil años» | sin llamada |
| S34 | P12 | «hace unos 70.000 años» | (9) «hace 70 000-60 000 años» (K19) |
| S35 | P12 | «hace unos 50.000 años» | (9) «hace alrededor de 50 000 años» |
| S38 | P13 | «hace solo unos 3.500-3.000 años»; «más de 40.000 años después» | (10) «los últimos 3500-3000 años»; «más de 40 000 años» |
| S40 | P13 | «de hace 14.600 años» | (10) «datado en 14 600 años» |
| S77 | P26 | «de unos 65.000 años» | (18) 64,8, 65,5 y 66,7 ka |
| S124 | P39 | «desde hace unos 25.000 años» | (28) «25.000 BP» |
| S140 | P44 | «de hacia 12.000 años» | (34) «hacia 12.000 AP» |
| S141 | P44 | «de entre 25.000 y 16.000 años» | (35) «c. 25,000 BP and 16,000 BP» |

Son 9 expresiones de escala de milenios (50.8: genérico, no envejece). Mezclan «hace N años» (7) y «N años» (2) con el «N AP» de 8.1 (5). Si el formato V pide la sigla AP en todas las fechas, estas 9 pasan a «N AP» (en S140-S141 la entrada ya escribe AP/BP); si solo la pide donde hay conversión desde a. C. o desde siglos, quedan como están. No se propone cambio.

### 8.3 · Años de edición, de hechos y de estudios (respetados por ser posteriores a 1950 o ediciones/títulos)

| Año | S | Qué es | Estado |
|---|---|---|---|
| 1915 | S103, S122 | libro de Cabré | edición: se respeta |
| 1961 | S130 | libro de Bandi | edición: se respeta |
| 2007 | S51 | unidad didáctica de la FECYT | edición: se respeta |
| 2007 | S119, S122 | inscripción de Twyfelfontein; «la UNESCO lo escribe… en 2007» | hecho; la entrada cita un documento de 2012 (K60, V7) |
| 1940, 1963, 2001 | S136-S137 | Lascaux: descubrimiento, cierre al público, hongos | hechos modernos; sin AP (posteriores o cercanos a 1950: 1940 = 10 AP) |
| 1969, 2002 | S62, S64 | descubrimiento de Ekain 1; exploraciones | hechos modernos; aritmética V1 |
| 1983, 1988 | S88, S97 | Reznikoff comunica resultados; Reznikoff y Dauvois proponen | hechos de investigación; 1983 sin respaldo (K46) |
| 2012, 2018 | S77 | Pike et al.; Hoffmann et al. | estudios |
| 2018 | S70 | congreso de Esteve Blanch | estudio |
| 2021 | S10 | estudio sobre el agua que gasta el organismo humano (Pontzer et al.) | estudio |

### 8.4 · Décadas

«en los años setenta» (S18, Elaine Morgan) y «desde finales de los años cuarenta» (S137, Lascaux): ancla fija de las pocas décadas (50.8); no llevan AP.

### 8.5 · Expresiones relativas que envejecen (50.8)

«hace poco» (S162: «Una subespecie ibérica descubierta hace poco», K77); «medio siglo» (S133: «ha causado en medio siglo», que en Bandi es «durante los últimos cincuenta años» hasta 1961); «hoy» ×6 (S1, S34, S80, S130 «hasta hoy», S163, S166), «todavía» (S20), «nuestros días» (S126) y «durante siglos» (S85). Los «hoy» de S163 y S166 piden fecha de redacción en la glosa (C27, C28); «hace poco» y «medio siglo» piden ancla (año o hecho): «descubierta en…» (año que no consta: K77) y «hasta 1961». Las demás no envejecen o son geológicas («hoy están bajo el mar»).

## 9 · Correcciones propuestas (antes/después)

Las **28 correcciones del lote C** son sustituciones exactas sobre el texto plano. Cada «antes» está copiado literalmente de `/tmp/ur-trabajo/ultra/pieza_I.txt`, aparece **una sola vez** en el archivo y no toca las llamadas {n} (salvo C13, que las incluye para cortar la frase que sigue a {22}); cada «después» no cambia cifras, citas ni nombres, salvo C10, C11 y C15, que igualan una cita del cuerpo a la cita literal de la entrada de glosa, y C22-C24 y C26-C28, que añaden a la glosa una referencia o la fecha de redacción (IV.2.1; no son notas de proceso). Tipo **A** = automatismo (se aplica y se muestra); tipo **O** = orgánica con una sola respuesta verificable. Toda propuesta dice TEXTO o GLOSA (51). **Ninguna contradice el formato V** (sin «lectura mía», fechas en AP, términos en la primera entrada, párrafos de 150 y frases de 58 como máximo). Comprobado sobre una copia: aplicadas las 28, no hay solapes, el cuerpo queda con frases de 58 palabras como máximo y párrafos de 145 como máximo (copia en `/tmp/ur-trabajo/ultra/pieza_I_corregida.txt`). **Las piezas ☠ NO TOCAR solo se corrigen con autorización expresa de Luis**; hasta entonces ninguna se ha aplicado.

Las cursivas y el rojo de `ur` no figuran en texto plano (las cursivas que faltan van aparte, 9.2). La columna «Cambia» marca en negrita lo que cambia (Regla 42).


### 9.1 · Lote C: sustituciones exactas en texto plano

| Id | TEXTO o GLOSA | Dónde | Norma | Tipo | Antes (literal de `pieza_I.txt`, único en el archivo) | Después | Cambia |
|---|---|---|---|---|---|---|---|
| C1 | TEXTO | [P6] S11 | 46 (pleonasmo «órganos del organismo»); 63 (coma tras el complemento antepuesto) | A | `Entre los órganos del organismo el cerebro es el más caro` | `Entre los órganos, el cerebro es el más caro` | **órganos del organismo** → **órganos,** |
| C2 | TEXTO | [P8] S18 | I.7.1 y 42 bis (la serie que sigue a «rasgos únicos» se lee como cinco elementos; entre paréntesis queda como aposición) | A | `rasgos únicos de la humanidad, la ausencia de pelo, la grasa subcutánea, el descenso de la laringe y el bipedismo, y recibió` | `rasgos únicos de la humanidad (la ausencia de pelo, la grasa subcutánea, el descenso de la laringe y el bipedismo), y recibió` | **humanidad, la ausencia de pelo, la grasa subcutánea, el descenso de la laringe y el bipedismo** → **humanidad (la ausencia de pelo, la grasa subcutánea, el descenso de la laringe y el bipedismo)** |
| C3 | TEXTO | [P10] S23 | 21, XXII (el orden de la frase dice lo contrario: «desaparecen antes de las áreas áridas») | O | `Los neandertales desaparecen antes de las áreas áridas que de las frías.` | `Los neandertales desaparecen de las áreas áridas antes que de las frías.` | **antes de las áreas áridas** → **de las áreas áridas antes** |
| C4 | TEXTO | [P10] S24 | I.7.1 (dos oraciones unidas por coma: punto y coma); IV.1.1 (península → continente ibérico) | A | `de Oriente Medio, sus últimos refugios están cerca de la costa, en el sur peninsular y en el noroeste ibérico, y el mayor número` | `de Oriente Medio; sus últimos refugios están cerca de la costa, en el sur y en el noroeste del continente ibérico, y el mayor número` | **Medio, sus últimos refugios están cerca de la costa, en el sur peninsular y en el noroeste** → **Medio; sus últimos refugios están cerca de la costa, en el sur y en el noroeste del continente** |
| C5 | TEXTO | [P15] S44 | 18.5 y 32 (la entrada (11) dice «sugiere»; el cuerpo sube a «muestra») | O | `lo que muestra que sus receptores internos funcionan` | `lo que sugiere que sus receptores internos funcionan` | **muestra** → **sugiere** |
| C6 | TEXTO | [P16] S47 | 27 y 63 (la pieza escribe «conciencia» en [P14]-[P15] y «consciencia» en [P16]; ambas son válidas, DPD) | O | `abre la discusión sobre la consciencia.` | `abre la discusión sobre la conciencia.` | **consciencia** → **conciencia** |
| C7 | TEXTO | [P16] S48 | 27 y 63 (ídem) | O | `escribe que la consciencia es un estado de la mente` | `escribe que la conciencia es un estado de la mente` | **consciencia** → **conciencia** |
| C8 | TEXTO | [P18] S54 | VIII bis, 30, XXV (coletilla etimológica: «su coincidencia con UR es de letras») | A | `una sigla del inglés, y su coincidencia con UR es de letras.` | `una sigla del inglés.` | **inglés, y su coincidencia con UR es de letras** → **inglés** |
| C9 | TEXTO | [P18] S55 | 54 (sujeto concreto; la propia pieza escribe «organismo») | A | `la respuesta que el cuerpo da sin aprender` | `la respuesta que el organismo da sin aprender` | **cuerpo** → **organismo** |
| C10 | TEXTO | [P22] S65 | 18.5 y 63.4 (la cita del cuerpo se iguala a la cita literal de la entrada (16): «deben haber jugado») | O | `«han jugado por tanto un destacado papel en la excavación de conductos»` | `«deben haber jugado por tanto un destacado papel en la excavación de conductos»` | **han** → **deben haber** |
| C11 | TEXTO | [P24] S72 | 18.5 (la cita del cuerpo omite «excesivas», que acota la crítica de Esteve Blanch) | O | `frente a las «interpretaciones trascendentes»` | `frente a las «interpretaciones trascendentes excesivas»` | **trascendentes** → **trascendentes excesivas** |
| C12 | TEXTO | [P25] S73 | 18.7 y 55.10 (referencia interna obsoleta: el párrafo de Reznikoff pasó de NATURCIENCIA II a esta pieza el 04/12/26) | O | `con la cuenta de probabilidades que NATURCIENCIA II recoge.` | `con la cuenta de probabilidades del apartado «Eco: la cueva también responde».` | **que NATURCIENCIA II recoge** → **del apartado «Eco: la cueva también responde»** |
| C13 | TEXTO | [P33] S101 | 31 (frase terminal que recapitula S96 y S99 sin dato nuevo; se guarda el texto cortado) | A | `el relieve que el agua excava{22}. La resonancia sigue siendo una lectura que se contrasta con testigos sin pinturas.` | `el relieve que el agua excava{22}.` | **excava{22}. La resonancia sigue siendo una lectura que se contrasta con testigos sin pinturas.** → **excava{22}.** |
| C14 | TEXTO | [P35] S107 | 42 bis (1) (segundo dos puntos del mismo párrafo; B se sostiene sola: punto) | A | `Lo que cuenta es el orden de su frase: el agua elige el sitio` | `Lo que cuenta es el orden de su frase. El agua elige el sitio` | **frase: el** → **frase. El** |
| C15 | TEXTO | [P37] S115 | 18.5 y 63.4 (la cita del cuerpo se iguala a la cita literal de la entrada (26): «¿Abrigo del barranco Hondo?») | O | `dieciocho si se cuenta el «¿barranco Hondo?» que el mapa deja con interrogante` | `dieciocho si se cuenta el «¿Abrigo del barranco Hondo?» que el mapa deja con interrogante` | **¿barranco** → **¿Abrigo del barranco** |
| C16 | TEXTO | [P49] S155 | 18.5 y 55.10 (la entrada (40) dice «primera moneda documentada de la historia») | O | `Del mar salió la primera moneda.` | `Del mar salió la primera moneda documentada.` | **moneda** → **moneda documentada** |
| C17 | TEXTO | [P50] S161 | IV.1.1 | A | `las dejó prácticamente extintas en la mayor parte de la península.` | `las dejó prácticamente extintas en la mayor parte del continente ibérico.` | **de la península** → **del continente ibérico** |
| C18 | GLOSA | (7) | IV.1.1 | A | `últimos refugios en el sur de la península, el mar Negro` | `últimos refugios en el sur del continente ibérico, el mar Negro` | **de la península** → **del continente ibérico** |
| C19 | GLOSA | (7) | 63.2 (el libro escribe 90.000, no «90 000»; las citas entre « » no se tocan) | A | `hace unos 90 000 años` | `hace unos 90.000 años` | **90 000** → **90.000** |
| C20 | GLOSA | (9) | 63.2 (ídem) | A | `hace 70 000-60 000 años` | `hace 70.000-60.000 años` | **70 000-60 000** → **70.000-60.000** |
| C21 | GLOSA | (11) | 3 (aparece) y 47 (actor de sujeto) | A | `Denton aparece citado por ellos.` | `Mashour y Alkire citan a Denton.` | **Denton aparece citado por ellos** → **Mashour y Alkire citan a Denton** |
| C22 | GLOSA | (18) | 18.3 («Mismo capítulo» sigue a la entrada (17), de Esteve Blanch, y no a (15), de Rasilla) | O | `Datar con agua. Mismo capítulo, pp. 228-231` | `Datar con agua. Mismo capítulo de Rasilla (cap. VI), pp. 228-231` | **capítulo** → **capítulo de Rasilla (cap. VI)** |
| C23 | GLOSA | (19) | 18.3 (ídem) | O | `Trapos húmedos y escorrentía. Mismo capítulo, pp. 231-233` | `Trapos húmedos y escorrentía. Mismo capítulo de Rasilla (cap. VI), pp. 231-233` | **capítulo** → **capítulo de Rasilla (cap. VI)** |
| C24 | GLOSA | (20) | 18.3 (ídem) | O | `Situlum. Mismo capítulo, pp. 234-235` | `Situlum. Mismo capítulo de Rasilla (cap. VI), pp. 234-235` | **capítulo** → **capítulo de Rasilla (cap. VI)** |
| C25 | GLOSA | (22) | IV.1.1 | A | `el arte rupestre pintado del este de la península` | `el arte rupestre pintado del este del continente ibérico` | **de la península** → **del continente ibérico** |
| C26 | GLOSA | (40) | 18.3 (fuente buscable: «Mismo capítulo» sigue a la entrada (39), de Lommel, y Arias Rodríguez no tiene referencia en ninguna entrada; los datos salen de la fila VII de `NOTAS-LA-GRAN-HISTORIA-DEL-AGUA.md`) | O | `La primera moneda. Mismo capítulo, p. 247: Monetaria moneta` | `La primera moneda. Andrés Arias Rodríguez, «El agua y la vida: cómo los animales acuáticos cambiaron nuestra historia», cap. VII de La gran historia del agua (García Moreno y Menéndez Viso (eds.), Universidad de Oviedo, 2022), p. 247: Monetaria moneta` | **Mismo capítulo** → **Andrés Arias Rodríguez, «El agua y la vida: cómo los animales acuáticos cambiaron nuestra historia», cap. VII de La gran historia del agua (García Moreno y Menéndez Viso (eds.), Universidad de Oviedo, 2022)** |
| C27 | GLOSA | (41) | IV.2.1 (dato vivo: «actualmente», «hoy», con fecha de redacción) | A | `Botica y sobreexplotación. Mismo capítulo, pp. 252-254:` | `Botica y sobreexplotación. Datos a fecha de redacción (08/12/2026). Mismo capítulo, pp. 252-254:` | **Mismo** → **Datos a fecha de redacción (08/12/2026). Mismo** |
| C28 | GLOSA | (42) | IV.2.1 (dato vivo: el cuerpo dice «se obtiene hoy») | A | `Avarol y antibióticos. Mismo capítulo, pp. 244 y 255-257:` | `Avarol y antibióticos. Datos a fecha de redacción (08/12/2026). Mismo capítulo, pp. 244 y 255-257:` | **Mismo** → **Datos a fecha de redacción (08/12/2026). Mismo** |

### 9.2 · Marcado en cursiva (Normas 16 y 63.2; requiere HTML, no es texto plano)

La Norma 16 pide cursiva para los nombres científicos y latinos, los extranjerismos y los títulos de obras; el cuerpo ya lo hace con *Homo ergaster*, *Homo erectus*, *Monetaria moneta*, *Hirudo verbana bilineata*, *Dysidea avara* ([P51]), *situlum*, *-on* y *\*situlone*. Faltan 20 marcas (tipo A; el orden en HTML es cursiva en texto plano, entidades, marcado `ur` rojo):

| Id | TEXTO o GLOSA | Dónde | Texto que pasa a cursiva |
|---|---|---|---|
| M1 | TEXTO | [P11] S30 | «los primeros **Homo**» |
| M2 | TEXTO | [P18] S54 | «**unconditioned response**» (extranjerismo, 63.2) |
| M3 | GLOSA | (3) | «hasta **Homo sapiens**» |
| M4 | GLOSA | (8) | cabecera «australopitecos y primeros **Homo**» (dentro de la negrita), «los primeros **Homo**» y «el género **Homo**» |
| M5 | GLOSA | (9) | «**Homo ergaster**» (inicio), «sobre **H. erectus**», «**Homo ergaster** y **Homo erectus**», «el género **Homo**» |
| M6 | GLOSA | (13) | «UR es **unconditioned response**» |
| M7 | GLOSA | (20) | «latín **situlum**» y «**\*situlone**» (en el cuerpo ya van en cursiva) |
| M8 | GLOSA | (21) | «en **Archaeoacoustics**» (título del volumen) |
| M9 | GLOSA | (40) | «**Monetaria moneta**» |
| M10 | GLOSA | (41) | «**Hirudo medicinalis**» |
| M11 | GLOSA | (42) | «**Dysidea avara**» (dos veces) y «**Ecteinascidia turbinata**» |

No se propone cursiva para «kelp», «springbok», «wadis», «wondjina», «Ungud» y «Mantis» (extranjerismos y nombres míticos sin norma explícita; frontera subjetiva de la 16): ver O3 y F7; decide Luis.

## 10 · Recuento final (II.7)

- Matriz: **112 filas**: C 47, H 44, N 9, O 7 (4, 28, 53, 66, 85, 102, 111), D 3 (57, 92, 105), no medida 2 (78, 106).
- 18 análisis: C 7 (1, 4, 8, 13, 14, 17, 18), H 5 (2, 3, 5, 9, 16), O 5 (6, 7, 10, 11, 12), N 1 (15).
- Correcciones del lote C: **28** (15 de tipo A y 13 de tipo O): 17 de TEXTO (C1-C17) y 11 de GLOSA (C18-C28); más 20 marcas de cursiva (M1-M11) y 3 orgánicos sin texto plano (O1-O3).
- Fricciones: **17** (F1-F17). Puntos «verificar contra fuente»: **12** (V1-V12).
- **Cotejo cuerpo-glosa: 79 puntos sin respaldo completo en la glosa (48 NO y 31 parciales)**, en 71 de las 166 frases y en 42 de los 51 párrafos; aritmética interna: todo cuadra salvo 1969 + «veinte años» frente a 2002 (V1); numeración: 42 llamadas y 42 entradas, en orden, sin huérfanas.
- Fechas: 0 a. C., 0 d. C., 0 BP en el cuerpo; 5 AP explícitas (conversiones comprobadas, salvo 1.900 AP y 250 AP, sin respaldo); 9 «hace N años» sin sigla AP; 17 años modernos (los de edición se respetan); «hace poco» y «medio siglo» piden ancla.
- Cinco más graves: **K08/V2** (litote de la fuente convertida en afirmación), **K50/V3** (generalización a las cuevas de Reznikoff que la entrada limita a Ekain), **V1** (aritmética de Ekain), **K38/C12** (referencia a NATURCIENCIA II obsoleta) y **K22/V4** (ubicación de la Oceanía remota); y, en la glosa, la entrada (40), de Arias Rodríguez, sin la referencia de su obra (C26).
- **No medido:** perplejidad; versos accidentales; hipérbaton; Marcador; inventario oro/estaño; ortografía contra el DLE; duplicados exhaustivos frente a todo URTZ; y todo cotejo de la glosa con el texto de las fuentes (no están los PDF: los 79 puntos del cotejo son «verificar contra fuente»).


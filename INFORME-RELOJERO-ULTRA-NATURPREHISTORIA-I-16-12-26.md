# INFORME · RELOJERO ULTRA · NATURPREHISTORIA · ESTUDIO DEL VIAJE DE LA VIDA I (pestaña «I»: «Los motivos», «Agua y cerebro: lo que piensa también es agua», «Cueva, gota y nombre: el agua y la prehistoria», «Eco: la cueva también responde», «Pintura y agua: el cuadro junto a la fuente» y «El agua como moneda y como botica») · 16/12/2026

**Cabecera (II.3, II.7).** Fecha del lanzamiento: 16/12/2026 (texto de esa fecha; el informe se cerró el 17/12 tras reponerse el límite de uso; no se perdió trabajo escrito). Segundo paso del Ultra sobre esta pestaña (el primero, el 08/12/2026: `INFORME-RELOJERO-ULTRA-NATURPREHISTORIA-I-08-12-26.md`).
- **Leído entero:** `NORMA-METODO.md`, de la primera a la última línea (líneas 1-1023, 212.879 bytes; Partes I a VII; normas 0 a 63 con 32 bis y 42 bis; secciones I a XXVII; **matriz VI.1 de 112 filas**; medidas VI.2; 18 análisis de VI.3); `herramientas/verificar-matriz.py`: «todo encabezado tiene fila y toda fila tiene encabezado» (111 encabezados con token, 112 filas). `MARCO-ANALISIS-TEXTUAL.md`: leído entero (558 líneas, 61.747 bytes). Texto de la pieza: `/tmp/ur-trabajo/ultra/pieza_I_v16.txt` (313 líneas, 74.478 bytes) leído de la primera a la última línea, cuerpo y glosa.
- **Informe del 08/12:** leí su cabecera, la matriz (112 filas), los apartados 2 a 4 (18 análisis, concordancia, Baroja-Orwell), 6 (hallazgos), 7.1-7.2 y 7.4-7.6 (cotejo, aritmética, numeración, referencias), 8 (fechas), 9 (C1-C28 y M1-M11) y 10. **No leí** su apartado 5 (línea por línea) ni la tabla 7.3 (respaldos «sí»); para comparar estados parseé su matriz (112 filas) con un guion, no a ojo.
- **Comprobado contra el repositorio (solo lectura):** `urtz.html` intacto (`git status` limpio); las 28 correcciones C1-C28 del 08/12 **están todas aplicadas** (cada «después» aparece una vez en `pieza_I_v16.txt` y ningún «antes» sobrevive); la diferencia entre mi copia corregida del 08/12 (`pieza_I_corregida.txt`) y el texto de hoy son exactamente los cambios del 16/12 (premisa, seis atribuciones, frase de la moneda y glosa), más cuatro arreglos de Luis que no estaban en mi lote (K08, K22, K42 y «sonar de este capítulo»). Las cursivas M1-M11 **no están completas** en el HTML (hallazgo 9.2: M12-M16).
- **Pieza (batería y mi recuento):** cuerpo de **4.574 palabras** (la batería y mi suma de párrafos coinciden), **51 párrafos** (entradilla + 50), **168 frases** por mi recuento (la batería cuenta 169: parte «Mount St. / Paul» en S148 y S149), 6 `<h4>`, **42 llamadas**, glosa de **42 entradas y 7.320 palabras** (el 62 % del total; el 08/12, 6.434-6.457 y el 59 %). Marcas: `☠ NO TOCAR!!! (*-tit) (*-red) (*-nor)`. HTML de origen: `urtz.html`, líneas 4407-4520.

**Procedencia de las medidas y límites honestos.**
- Medidas con las herramientas del repositorio, guardadas en `/tmp/ur-trabajo/ultra16/`: `medidas_I.md` (`ultra-medidas.py`, con `--frases`), `palabras_I.md` (`relojero-ultra-palabras.py`) y `analisis18_I.md` (`ultra-18-analisis.py`, spaCy 3.8.18, `es_core_news_md`). (En esa carpeta hay también archivos de II y III de otros pases; no son míos.)
- **Caché del canon:** `/tmp/ur-canon/datos_canon.pkl` (4.555.575 bytes). Antes de cargarlo comprobé con `pickletools` que es un pickle de datos puros: solo contiene `PROTO`, `FRAME`, `EMPTY_DICT`, `EMPTY_LIST`, `MARK`, `APPEND(S)`, `SETITEMS`, `BINFLOAT`, `BININT1/2`, `SHORT_BINUNICODE`, `MEMOIZE`, `BINGET`, `LONG_BINGET` y `STOP`; ningún `GLOBAL`, `STACK_GLOBAL`, `REDUCE`, `BUILD` ni `NEWOBJ`. Con él medí los análisis 1-5, 8, 9, 13, 14 y 16-18 frente al corredor. Si el coordinador no da por válido ese caché, esas cifras (apartado 2 y filas 70, 74, 75 y 111) pasan a «no medida». **No leí los PDF del canon: el Baroja-Orwell (apartado 4) es lectura mía**, declarada como tal.
- **Ventanas de 1.000 palabras:** la pieza son 5 ventanas (4.586 palabras medidas, con los títulos); las cifras del analizador son la media y orientan, no veredictan.
- **No pude medir ni comprobar:** perplejidad (no se calcula); versos accidentales; hipérbaton; Marcador (Regla 14); inventario oro/estaño (fila 78); ortografía contra el DLE (no tengo diccionario: «cauries», «wadis», «kelp», «springbok», «karst», «poljé», «afrikáans» por verificar); duplicados frente a todo URTZ (solo busqué por palabras clave en las seis pestañas de NATURPREHISTORIA); y **todo cotejo de la glosa con el texto de las fuentes (no hay PDF aquí)**. Las citas nuevas de la glosa «ya se cotejaron con los textos» (encargo): las tomo como dadas y solo compruebo su coherencia con el cuerpo; lo que dudo va como «verificar contra fuente», nunca como falso.
- **Comprobación previa (VIII ter):** la pieza **activa UR** (entradilla, «La hipótesis de UR: Anomalía Rupestre», la sigla UR de [P17]-[P18], dos «Para UR,» y 76 `ur` rojos en el cuerpo). El resto del informe es principal.
- Estados: **C** cumple · **H** hallazgo · **N** no aplica (motivo) · **O** de Luis (lectura preparada) · **D** diferida (cita) · **no medida**. Sin porcentaje de cumplimiento y sin oferta de corrección.
- **Contexto respetado (no se corrige, no se propone deshacer):** el formato V de Luis (todo afirmativo, sin «lectura mía» ni notas de proceso; fechas de los hechos en AP, con las citas y los títulos en la fecha de su fuente; términos definidos en la primera entrada de glosa donde aparecen; una frase de UR o de encuadre por pieza; párrafos de 150 palabras o menos y frases de 58 o menos: máximos medidos hoy **145 y 58**); la tesis de la serie (contacto entre la Ibérica, la Itálica y el centro de Europa; que UR viajara en él es hipótesis declarada; el vasco-aquitano sobrevivió y guarda UR, hecho; que lo recibiera o lo diera, hipótesis), tal como la dicen la premisa de [P2] y las demás pestañas: solo compruebo que cada afirmación factual tiene respaldo y que la hipótesis se llama hipótesis; la glosa del 62 % (no se propone podar ni ampliar); los dos «Para UR,» (F1, solo se informa); y las seis atribuciones de hoy y la frase de la moneda (se revisan, no se deshacen).

## HOJA PARA LUIS (solo lo que decide él; detalle y «antes/después» en los apartados 6 y 9)

1. **Autorización ☠:** la pieza es NO TOCAR. Hay **3 correcciones** (apartado 9.1) sin aplicar hasta que las autorices: **C1** (TEXTO: «Recoge también» → «Recogen también»; la causa es la sustitución de hoy: «López Martínez y Alonso Llamazares exponen… Recoge»), **C2** y **C3** (GLOSA: «Mismo capítulo» tras otra obra en las entradas (7) y (14), igual que C22-C24 del 08/12). Y **5 marcas de cursiva** que no están en el HTML aunque M1-M11 figuraban como aplicadas: «Homo sapiens» en (3), «género Homo» en (8) y (9), «primeras especies de Homo» en (8) y «Dysidea avara es una esponja» en (42): M12-M16 (apartado 9.2, requieren HTML).
2. **Lo que traen los cuatro cambios de hoy (lo que más conviene que veas):**
   - **Atribuciones (F18, hallazgo nuevo):** de las seis sustituciones, tres quedan sin antecedente claro: «**Según ellos**, se retiran primero…» ([P10] S25: el último plural es «los neandertales»; los autores están dos párrafos atrás, con Menéndez Viso en medio), «**En su lectura**, más del 95 %…» ([P11] S30) y «**Terminan diciendo**…» ([P19] S57: el párrafo anterior es de la FECYT y de Pavlov; la entrada (14) es de López Martínez y Alonso Llamazares). Hay una salida única (nombrar), pero cambia tu elección de pronombre: lo dejo a tu decisión, con «antes/después» en 9.3. Las otras tres sustituciones (López Martínez y Alonso Llamazares en S16, Rasilla en S80 y S82) quedan claras.
   - **Reznikoff y Rasilla (F19, nuevo):** S95 «Esas cuevas son huecos que el agua excavó, **según Rasilla**, y **por eso resuenan**». La entrada (21) sigue diciendo que lo excavado por el agua «lo cuenta Galán para Ekain», y ninguna entrada dice que resuenen por eso: el «según Rasilla» es nuevo y la causalidad es de la pieza.
   - **Premisa (P2):** la frase de Olalde es la de V y VI a la letra y V (16) la respalda («no siempre fueron acompañados de cambios a lenguas indoeuropeas»); en [P2] no lleva llamada ni entrada (el «véase NATURPREHISTORIA V» hace de remisión). Observación 6.2: S4 («las lenguas siguen su propio camino») y S7 («el lenguaje se movió con la gente y los materiales») se leen en tensión en el mismo apartado; [P2] queda con dos dos puntos (S2 y S4; F8). No se toca.
   - **Moneda (F20, nuevo):** «También cruzan Europa conchas marinas perforadas en NATURPREHISTORIA II, III y V» está **dentro del grupo de la llamada {40}** (Arias Rodríguez, cauries y peces); la entrada no la respalda (la respalda el texto de II y V; en III las conchas perforadas enlazan yacimientos cantábricos, no cruzan Europa; IV también las tiene).
   - **Glosa (22 entradas nuevas):** los respaldos cierran **42 de los 79 puntos** del cotejo del 08/12 (apartado 7), incluida la aritmética de Ekain y la litote del simio acuático. Quedan 42 puntos (13 NO y 29 parciales), 5 de ellos nuevos. Choques entre una entrada nueva y el cuerpo: (21) frente a S95; (41) «siglos XVIII y XIX» frente a «Entre 250 y 100 AP» (V9); (9) no trae «piernas largas… a lo largo del año» (K18); (7) no trae «noroeste» (K11).
3. **Cinco filas de análisis (O), lectura preparada en 2.1.** Marca cada una: ☐ cumple ☐ no cumple ☐ fricción.
   - **6 Semántico:** «capítulo» solo queda ×1 (S97, de Reznikoff, un referente); los pronombres de F18 son el nuevo punto de ambigüedad; «UR» con tres sentidos (los dos primeros declarados en la frase); «conciencia» unificado. Propuesta: **fricción leve** (F18).
   - **7 Temático:** tema = el agua en la prehistoria de la mente, de la cueva y del nombre; subtemas (a) cerebro y viaje por mar, (b) cueva y arte junto al agua, (c) moneda y botica. El título «ESTUDIO DEL VIAJE DE LA VIDA I» solo cubre (a). Propuesta: **cumple**, con F12 y la decisión pendiente de (c) (NATURPOLÍTICA, 04/12).
   - **10 Pragmático:** sin imperativos ni segunda persona; presupone Isturitz, «las dos primeras partes» y NATURPREHISTORIA V (la premisa remite a ella); dos «Para UR,». Propuesta: **fricción** (F1).
   - **11 Discurso:** voz casi siempre con atribución nombrada; los puntos del cotejo bajan de 79 a 42; los que levantan bandera: S95 (F19), S1/S84-S85 (la etimología de Viejo dada en indicativo y atribuida a Viejo cuando la entrada (20) cita a Rasilla et al. con su consulta: F21 y V13) y K18, K65, K68, K70-K71. Propuesta: **fricción**.
   - **12 Intención:** informar y argumentar la lectura «el agua como hilo»; la premisa añade una cautela de método (genes y lengua van por separado). Propuesta: **cumple**.
4. **Otras filas O:** 4 (registro: propuesta «exposición de lecturas con tesis declarada»), 53 (¿jeroglífico?: «La boca se hace agua, y su sigla es UR» o «Agua dice el nombre de la cueva de El Sidrón»), 66 (desborde de los cierres), 85 (qué imagen vale: lista en la fila, con «el mar hecho objeto de intercambio»).
5. **Fricciones con más de una salida (F1, F3-F23, apartado 6.1):** nuevas hoy: **F18** (pronombres), **F19** (S95), **F20** (moneda y llamada {40}), **F21** (S1 y S84 dan como hecho la etimología de Viejo), **F22** (la fecha de redacción de (41) y (42) es 08/12; se ampliaron el 16/12), **F23** (frases de glosa que comentan el texto o remiten a otras entradas). Siguen: F1 «Para UR,», F3 titulares, F4 cierres aforísticos, F5 el agua que elige, F6 cifras y años, F7 términos sin identificar (+«poljé», «zooplancton»), F8 dos puntos, F9 presente o pasado, F10 «UR: Anomalía Rupestre», F11 Cabré duplicado, F12 tamaño, F13 firma, F14 citas de Cabré, F15 molde de la anterioridad, F16 «habrían», F17 «bosquimanos». F2 (el capítulo con tres referentes) queda cerrada por las atribuciones de hoy.
6. **Verificar contra fuente antes de decidir (apartados 6.4 y 7):** los que más pesan: **V3/K50** (S95), **V13** (¿quién propone la etimología: Viejo o Rasilla et al. 2020 con su consulta?), **V9** (cría de sanguijuelas «entre 250 y 100 AP» frente a «siglos XVIII y XIX»; «por mar»), **V5** (el volumen *Archaeoacoustics*, citado de memoria), **V6** (pp. 165-166 y 183-190 del cap. V frente a lo que `FUENTES.md` dice haber leído), **V15** («comunicó en 1983 sus primeros resultados»: la cita de (21) dice «This result, which we reported in 1983» sin decir cuál), **V14** (¿propone Denton la rana o la describen Mashour y Alkire?), **V8** («Tomasso»/«Tommaso» Mattioli).
7. **Lectura de ocho lectores del 16/12/26 (primera vez que lee la I: 4,45, α, la mejor de las seis):** sus reparos pasan por la Tabla Margarita en 6.6; el de «Según el capítulo repetido» queda cerrado por tus sustituciones de hoy.
8. **Los orgánicos restantes los resuelve Claude (Norma 61); los puntos «verificar» los resuelve Claude con los textos cuando estén en el entorno.**

## 1 · La matriz (112 filas, ninguna falta)

Recuento: **cumple 50, hallazgo 41, no aplica 9, de Luis 7, diferida 3, no medida 2** (suma 112). El 08/12: cumple 47, hallazgo 44, no aplica 9, de Luis 7, diferida 3, no medida 2. Entre paréntesis, el estado del 08/12 cuando cambia. Las filas H llevan los códigos de los apartados 6, 7 y 9: **C** = corrección lista (antes/después exactos), **F** = fricción, **K** = punto del cotejo cuerpo-glosa, **V** = verificar contra fuente, **O** = orgánico sin texto plano, **M** = marcado en cursiva. Numeración de frases: batería S1-S169 (S148 y S149 son una sola frase).

| Fila | Cubre | Tipo | Estado | Nota |
|---|---|---|---|---|
| 1 | I.1 | X | C | ninguna norma saltada en silencio; lo que cae en excepción de Luis (premisa de la serie, formato V, dos «Para UR,», frases nuevas de hoy) se anota y no se toca |
| 2 | I.2 | X, S | C | cada hallazgo lleva su vía: C1-C3 (A u O con antes/después exactos), M12-M16 (cursiva, HTML), F1 y F3-F23 (fricción), V3, V5-V9, V11 y V13-V17 y K (verificar contra fuente) |
| 3 | I.3 | L, S | H | F1: dos «Para UR,» (S87, S139) y frases de encuadre de la premisa («se declara como tal», S2; «de difícil demostración», S7). La coletilla «su coincidencia con UR es de letras» (C8 del 08/12) ya no está. Techo: una frase de encuadre por pieza; informativo, contexto decidido por Luis. Gravedad B. Cruza 15, 30, 62 |
| 4 | I.4 | L, O | O | registro sin fijar por Luis (marca `(*-red)` abierta): propuesta «exposición de lecturas de fuentes con una tesis declarada, el agua» (apartado 2.1, fila 12) |
| 5 | I.5 | X | C | comprobación previa VIII ter hecha (fila 16); norma, cita, gravedad y alcance; TEXTO o GLOSA en cada propuesta; sin porcentaje ni oferta |
| 6 | I.6 | X | C | Ultra completo en el lugar del Plus; la escritura limpia en origen no se verifica desde el texto |
| 7 | I.7 | X | C | no se ha tocado ninguna frase; los errores de dato se señalan una vez (V, K); la ortografía y la puntuación de 08/12 (C1, C2, C4, C6, C7, C14) están aplicadas; hoy C1-C3 (concordancia y referencia de glosa) se proponen porque la pieza lleva ☠ |
| 8 | II.1; II.2; II.3; II.4; II.5; II.6; II.7; II.8; II.9 | X | C | `NORMA-METODO.md` leído entero (1-1023, 212.879 bytes) y `MARCO-ANALISIS-TEXTUAL.md` entero (558 líneas); cinco recorridos y matriz entera; falsos positivos de las herramientas: «Mount St. / Paul» partido en dos frases (S148-S149), 3 `)` de la cita numerada de (13), «mira» y «piensa» como imperativo o segunda persona |
| 9 | I–IV | L, O | C | tesis deducible desde la entradilla y «Los motivos»; microhistoria documentada con fuente en 42 llamadas; 9 párrafos apoyan su fuente en la llamada del párrafo contiguo ([P14], [P18], [P21], [P22], [P25], [P29], [P30], [P32], [P48]) |
| 10 | V y VII | L, O | C | capa material muy fuerte (42 fuentes); capa simbólica en el nombre de la cueva, la sigla UR y «Para UR»; capa política casi ausente salvo Lascaux y el turismo de masas ([P43]) y la sobreexplotación de las sanguijuelas ([P50]) |
| 11 | VI | L | H | 42 puntos del cotejo cuerpo-glosa sin respaldo completo (13 NO y 29 parciales; el 08/12 eran 79): los mayores, K50/F19 («y por eso resuenan», con «según Rasilla» que la entrada (21) no recoge), K18 (piernas largas de ergaster «a lo largo del año»), K68 (lunas en Nabta Playa), K70-K71 (cuento de Mantis y Drakensberg) y K65 («el agua puso el color»). Gravedad media. Cruza 18, 35, 97 |
| 12 | X–XI | L, O | N | pieza expositiva de lecturas de fuentes; sin mensaje político explícito propio (observación 6.2) |
| 13 | XII | L, O | C | el fonema y el nombre (Sidrón, «se hace agua», UR = sigla) activan el método sin justificarlo; la coletilla de [P18] ya no está |
| 14 | VIII | L | H (08/12: C) | S95 «Esas cuevas son huecos que el agua excavó, según Rasilla, y por eso resuenan» (hoy): la entrada (21) limita lo excavado por el agua a Ekain (Galán) y ninguna entrada dice que resuenen por eso (F19); S1 y S84 dan en indicativo la etimología que Viejo «propone» y que la entrada llama «conjetural» (F21; no se señaló el 08/12). El resto de las hipótesis lleva etiqueta: «sigue siendo una hipótesis» (S15), «propone» (S71), «sigue en prueba» (S97), «habrían interactuado» (S3) |
| 15 | VIII bis | L | C (08/12: H) | C8 aplicada: 0 coletillas etimológicas en el cuerpo; la frase «la coincidencia con UR es gráfica» sigue en la glosa (13) (la 30 prohíbe en el cuerpo; no se propone cortarla) |
| 16 | VIII ter | L | C | la pieza activa UR desde la entradilla y en [P4] («La hipótesis de UR: Anomalía Rupestre»), [P17]-[P18] (la sigla UR), [P28] y [P43] («Para UR»); 76 `ur` rojos en el cuerpo |
| 17 | VIII quater | L | C | UR protagonista en [P4], [P17]-[P18], [P28], [P43]; URbe y la 'T' no aparecen; ninguno actúa de comodín |
| 18 | XIV | L | C | los topónimos con `ur` (Beliosoro, Ekain, Vero…) entran como lugares de la fuente; la única etimología es la del Sidrón y es de la fuente (Viejo, F21) |
| 19 | XV | L | N | la pieza no desarrolla la epistemología de la intuición |
| 20 | XVI | L, O | N | sin sistema radical en la pieza |
| 21 | XVII | L, O | C | el nombre como lugar hablando es el hilo de [P28] (El Sidrón), [P36] (Charco del Agua Amarga) y [P37] (los 85 nombres de Aragón) |
| 22 | IX y XIII | N | N | sin reglas; no se comprueba |
| 23 | XVIII–XX y XXVI | X, N | H | F11: el Charco del Agua Amarga y Cabré 1915 (Alcañiz) están también en NATURETIMOLOGÍA IV, «Amargura y dulzura»; la frase de Olalde de [P2] se repite a la letra en V y VI por decisión de Luis (no se propone nada); Reznikoff ya no remite a NATURCIENCIA II (C12 aplicada). Calavera respetada; duplicados frente a todo URTZ: no medidos exhaustivamente |
| 24 | XXI | N | N | sin partición en curso (F12 señala la pregunta de la 24; decide Luis) |
| 25 | XXII | L, A | C | 0 «no X, sino Y»; 0 «No es X. Es Y.»; «sin escritura en arcilla ni en bronce» ([P4]) y «y no de la lluvia local» (S66) llevan información; sin espantapájaros |
| 26 | XXIII | M, L | C | enumeraciones de 4 o más elementos: 18 (10,7 % de 168 frases); casi todas son datos (nombres, cifras, especies, lugares) |
| 27 | XXV | L, S | H | S107 «Lo que cuenta es el orden de su frase» (habla de la frase, no del hecho); S2 «se declara como tal» (F1). C13 (S101) aplicada. Gravedad baja |
| 28 | XXVII | M, L, O, D (parcial) | O | pase hecho (apartados 2, 4 y 5); las cinco filas de lectura (6, 7, 10, 11, 12) las firma Luis |
| 29 | 0 | X | C | sin salto de norma ejecutado; las posibles excepciones se anotan como F |
| 30 | 0 (los números son del taller) | X, S | C | los motivos dados son los de la norma, no cifras |
| 31 | 1 | M, A | C | batería: 0 «no X, sino Y»; revisión de lectura: 0; «y no de la lluvia local» (S66, una sola vez, con información de la fuente) |
| 32 | 1 (camuflaje) | L | C | sin imagen central enfrentada a una categoría negativa sin hecho previo; el contraste arqueólogo/aborígenes (S154) cita a las fuentes |
| 33 | 2 | L | H | F9: presente y pasado mezclados para las voces de investigación: «comunicó… calculó» (S89), «propusieron en 1988» (S98), «anotó» (S123) frente a «anota» (S103), «propone» (S71) y «se extraña» (S131). Excepción (c)/(d) de la 28 posible: consulta |
| 34 | 3 | M, A | C (08/12: H) | cuerpo 0 «aquí»/«aparece» (la heurística propia lo daba en «desaparecen», falso positivo); glosa: C21 aplicada («Mashour y Alkire citan a Denton»); en la glosa solo queda «aparece» dentro de una cita de Utrilla |
| 35 | 4 | M | H | 24 frases con tres o más «y» (batería); casi todas son series de datos o de verbos con su dato; aviso, sin corrección propuesta |
| 36 | 5 | M | C | 0 andamios de entrada |
| 37 | 6 | O | C | sin soberbia ni paraciencia; la licencia de [P18] es un juego de lengua declarado, sin pretensión de prueba |
| 38 | 7 | L, O | N | pieza de lecturas, no capítulo-álbum |
| 39 | 8 | L, O | N | sin borrado institucional |
| 40 | 9 | L | H | aparato en el cuerpo: 69 cifras, 17 años (batería); F6. La erudición está en la glosa (42 entradas, 7.320 palabras) |
| 41 | 10 | M, L | C | 0 gerundios tras coma; 4 gerundios en total («siendo» ×2, «diciendo», «buscando»), 7,8 por 10.000, de manera o perífrasis |
| 42 | 11 | L | C | límites declarados («sigue siendo una hipótesis», «sigue en prueba», «propuesta de un autor»; «no siempre vino con un cambio de lengua», S4) |
| 43 | 12 | L | C | la lectura UR del nombre y de la sigla se presenta como lectura («Para UR»), sin parentesco genético |
| 44 | 13 | L, O | H | F5: lecturas de la pieza sin marca de registro: «el agua elige el sitio» (S108), «se suman» (S75), «tres maneras de decir que la roca pintada habla y trae agua» (S76), «Para otros pueblos la pintura es la lluvia» (S146), «Es el rito el que ata la figura a la fuente» (S155), «El agua puso el color» (S135); más S1 y S84 (F21). Gravedad baja-media |
| 45 | 14 | L, O | C | sin suavización; el turismo de masas y la sobreexplotación se nombran sin rodeo |
| 46 | 15 | M | C | 76 `ur` rojos en el cuerpo (65 `ur`, 11 `UR`) y 117 en la glosa (108 `ur`, 8 `UR`, 1 `Ur`); 0 sin marcar; 0 `<span>` de más o de menos; 0 'T' |
| 47 | 16 | L, A | H | M12-M16: 5 nombres científicos sin cursiva en el HTML («Homo sapiens» y «género Homo» en (3), (8) y (9), «Homo» dentro de una cita en (8), «Dysidea avara» en (42)); M1-M11 están aplicadas salvo esos 5 casos; F10 («UR: Anomalía Rupestre»); «kelp», «springbok», «wadis», «wondjina», «Mantis» sin norma explícita |
| 48 | 17 | N, F | N | ninguna pieza de URS lleva «A la mesa» |
| 49 | 18 | A, M | H | 42 llamadas y 42 entradas, primeras apariciones 1→42 en orden, sin huérfanas; C22-C24 y C26 aplicadas; hoy C2-C3 («Mismo capítulo» tras otra obra en (7) y (14)); K (42 puntos); 21 cabeceras que no son palabra del cuerpo (convención de la serie NAT, «Autor: tema») |
| 50 | 19 | L | C | sin idealización; los pueblos del mar y los wondjina se describen por lo que hacen |
| 51 | 20 | L, A | C | sin X negada; sin espantapájaros |
| 52 | 21 | L | H | F3 (31 de 50 párrafos abren con una frase de 13 palabras o menos), F4 (cierres aforísticos). F2 («capítulo» con tres referentes) cerrada por las seis atribuciones de hoy; su efecto es F18. Gravedad media-baja |
| 53 | 22 | O | O | ¿«La boca se hace agua, y su sigla es UR» (S51) o «Agua dice el nombre de la cueva de El Sidrón» (S84) cuentan como el jeroglífico de la pieza? Decide Luis |
| 54 | 23 | M | H | informativo: 42 entradas frente a la referencia 10-15; no es condena; la 23 pregunta si el cuerpo cuenta dos capítulos en uno (F12) |
| 55 | 24 | M | H | informativo, no incumplimiento: cuerpo 4.574 palabras (zona 1.100-2.000); glosa 7.320 palabras, 62 % (zona 24-43 %; 59 % el 08/12); contexto respetado |
| 56 | 25 | M, L, O | C | 6 `<h4>` en 4.574 palabras (1,3 por 1.000), cada uno ancla de un giro de tema; los títulos son de Luis; los tramos más cortos: «Los motivos» (213 palabras) y «El agua como moneda y como botica» (315) |
| 57 | 25 (seis preguntas, párrafos y secciones) | L, O, D | D | Norma 25, punto 5: «Momento: mesa de mezclas, revisión final (`(*-red)`); mientras tanto no se funden ni parten secciones por la razón de la 39»; sin frase de Luis propia de esta pieza |
| 58 | 26 | M, L | H | media 89,7 palabras por párrafo (60-120): 8 de 51 pasan de 120 (máximo 145, dentro del formato V de 150); párrafos cortos 0 de 51; F3 (31 de 50 abren con frase de 13 palabras o menos; 24 con 10 o menos). Gravedad baja |
| 59 | 27 | M, O | H | «capítulo» ×1 (S97; el 08/12, ×8); «Según + sujeto,» abriendo frase ×4 (S10, S25, S82, S99); «dejó» ×5; «Lo que X, Y» ×3 (S107, S123, S132); verbos de decir ≈50; «el agua + verbo humano» (F5); «ellos» y «su lectura» con antecedente dudoso (F18) |
| 60 | 28 | A, L, O | H | F9: grupos de casos entre las normas 2 y 28 (S89, S98/S123/S103, S71, S131); no se proponen cambios sin consulta |
| 61 | 29 | L | H | F7: sin traducción en la frase ni en la entrada: «springbok» (S147), «grafías» (S78, S82), «ICOMOS» (S137); «poljé» y «zooplancton» (dentro de citas de (20) y (2)); «estepárica» y «Olalde» (S4, sin llamada propia: el respaldo está en V (16)); el resto está definido en su primera entrada (formato V) |
| 62 | 30 | L, A | C (08/12: H) | sin fórmula de descarte etimológico en el cuerpo (C8 aplicada); «se declara como tal» (S2) es encuadre, no descarte (F1) |
| 63 | 31 | A, M | H | F4: S58, S76, S96, S113, S123, S132, S135, S155 y S169 cierran párrafo con aforismo sin dato nuevo; C13 (S101) aplicada; la última frase de la pieza (S169) no aporta dato que el párrafo no tenga |
| 64 | 32; 32 bis | M, L | H | 10 coberturas (batería); todas con atribución a la fuente salvo «habrían contado» (S35, F16); «probablemente» (S47) ya lo recoge la entrada (11); 32 bis: sin plantilla repetida |
| 65 | 33 | M, O | C | desviación 14,5 (≥ 9,8); > 40 palabras 36 de 168 (21,4 %; ≥ 2,5 %); ≤ 8 palabras 12 (7,1 %); punto y coma 4 (0,9 por mil; aviso > 11); «alguien» 0; «quien» ×2 (S94, S118); hipérbaton no medido |
| 66 | 34 | O | O | los desbordes son los cierres (S58 «La especie que nació del agua…», S96, S135, S169): ¿lo ha ganado todo lo anterior? Decide Luis |
| 67 | 35 | L, S | H | detalles físicos sin respaldo en la entrada: K55 («por la cuesta que ha bajado el visitante»), K70 («rescata a su hermana la cría de springbok de la tripa de un elefante»), K71 («patas y trompa inacabada»), K68 (lunas); K47 y K48 (puntos de uno o dos centímetros, zumbido, luz) ya los recoge (21) |
| 68 | 36 | L | H | pasiva refleja sin agente repetida: «se decían» (S8), «se retiran» (S25), «se halló» (S62), «se tuvo por», «se datan» (S78), «se humedecían» (S83), «se encuentran a ciegas» (S92), «se criaron… y se importaron» (S163): 9 casos; solo S163 pide agente |
| 69 | 36.7 | M, A | H | informativo: la batería da 18 enumeraciones de 4 o más elementos (igual que el 08/12); el recuento de 3 o más (≈23 % el 08/12) no se rehízo hoy; las frases tocadas no son enumeraciones |
| 70 | 36.8 | M | C | ninguna alarma de la 36.8 salta: desviación 14,5, > 40 palabras 21,4 %, abstracción 1,9 por 100 (herramienta con canon; corredor 1,0-2,9), artículo inicial 26 % (< 35 %) |
| 71 | 36.9 | M, A | H | la detección da 1 molde de la 59: S160 «Botica fue el agua antes que fábrica de fármacos» (F15); «Quien X decide Y»: 0 |
| 72 | 37 | X | C | la lectura de ocho lectores del 16/12/26 incluye por primera vez la I (4,45, α): sus reparos pasan por la Tabla Margarita (apartado 6.6); ninguna otra crítica pendiente |
| 73 | 38 | M, A | H | aperturas por la misma fórmula: «Según + sujeto,» ×4; «Autor + verbo de decir» (≈50 verbos de decir); titulares cortos (F3); efecto Massiel 0. «Según el capítulo,» ×3 ya no está |
| 74 | 38.1 bis | M, A | H | artículo inicial 26 % (44/169; 27,8 % con «lo» (47/169), recuento propio; alarma 35 %: no salta); aperturas por preposición 26,0 % (44/169; salvaguarda ≤ 20 %: salta; 24,6 % el 08/12); rachas de artículos: S1-S5 (cinco), S22-S24 y S113-S115; esqueleto repetido 2,2 % (alarma 8 %) |
| 75 | 38.1 ter | M, A | H | sujeto «artículo + sustantivo» 37,5 % (herramienta; alarma > 35 %: salta; 41,6 % el 08/12; URS 24,6-57,2); sujeto omitido 17,3 % (p10 del canon 17,5) |
| 76 | 38.2 bis | L, M | H | más de un par: S95-S96 (cierre de [P31]), S112-S113 (cierre de [P36]), S131-S132 (cierre de [P41]); la segunda frase aterriza en un concepto en los tres (F4) |
| 77 | 39 | M | C | razón entre tramos 6,9 (1.470/213, sin la entradilla); la batería da 56,5 con la entradilla de 26 palabras como tramo; ≥ 2,5: sin alarma |
| 78 | 40 | L, X | no medida | no consta inventario oro/estaño de esta pieza en lo leído |
| 79 | 41 | M, L | H | 14 frases con tres o más «que» (batería); «mientras» 0; 3 preguntas retóricas en el cuerpo (S6, y dos dentro de cita: S61, S116); aviso |
| 80 | 42 | M | H | antítesis «X, no Y»: 1 (S66 «y no de la lluvia local»); aforismos de cierre con quiasmo: S132, S135 (F4); sin patrón de 3 o más |
| 81 | 42 bis | M, A | H | 19 dos puntos en el cuerpo (4,2 por mil; umbral de crónica 5, de teóricas 6; 17 el 08/12); clasificados: cláusula + cláusula 12 (2,6 por mil: salta con el umbral de crónica, 1,6; no con el de teóricas, 3), anuncian enumeración 2, cita 2, rótulo o título 2, complemento 1; [P2] tiene dos (S2 y S4: racha, 42 bis 1) (F8). La clasificación de hoy es más fina que la del 08/12 (9 de cláusula + cláusula); S4 es nueva |
| 82 | 43 | M | C | 6 `<h4>` negros, 0 `<div>` rojos |
| 83 | 44 | N, M | C | 0 palabras partidas por guion; guiones legítimos (Al-Hajar, Díaz-Andreu, sama-bajau, Arcy-sur-Cure) |
| 84 | 45 | N, L, O | C | las frases de cierre de [P22], [P37] y [P43] solo se escriben conociendo el expediente |
| 85 | 46 | L, A, O | O | inventario de imágenes para Luis: «la cueva que se creía muerta tenía un río en su karst» (S69), «El eco de una cueva pintada es la forma que el agua dejó al irse» (S96), «la roca pintada habla y trae agua» (S76), «La especie que nació del agua sigue buscando agua cuando mira al cielo» (S58), «El agua puso el color, lo guardó y lo gasta» (S135), «Lo que el agua dejó, el agua lo quitó después» (S132), «El agua trae la amenaza y el remedio en la misma corriente» (S169), «el mar hecho objeto de intercambio» (S158, nueva) |
| 86 | 47 | M, A | C (08/12: H) | heurística: 3 frases con sujeto abstracto («La hipótesis de UR… se sostiene», «La hipótesis acuática… sigue siendo una hipótesis», «La hipótesis de Reznikoff sigue en prueba»): estado de una hipótesis, sin actor que la ejerza (límite 2 de la 47). «El capítulo» como sujeto ya no está: los verbos de contenido tienen a los autores de sujeto |
| 87 | 48 | S | C | cada propuesta nombra la carga que conserva (apartados 6 y 9) |
| 88 | 49 | M | C | 0 usos de «memoria» |
| 89 | 50 | M, A | H | F6: 69 cifras y 17 años en el cuerpo; «hace poco» (S164) y «medio siglo» (S134) son expresiones relativas que envejecen (50.8); «Entre 250 y 100 AP» frente a «siglos XVIII y XIX» de la entrada (41) (V9) |
| 90 | 51 | X | C | toda propuesta dice TEXTO o GLOSA |
| 91 | 52 | L | C | ninguna entrada explica el arte; las frases de glosa que comentan el texto o remiten a otras entradas se anotan en F23 (18.2) |
| 92 | 53 | A, D | D | Norma 53, puntos 3 a 5: «ejecución diferida … revisión final»; sin frase de Luis propia de esta pieza |
| 93 | 54 | M | C | 0 usos de «cuerpo» en el cuerpo (C9 aplicada); control 30 por 10.000: 0 |
| 94 | 55 | A, L | H | informativo: 42 entradas de 41 a 434 palabras (media 174; 10 pasan de 200: (7), (10), (11), (16), (21), (22), (26), (28), (33), (41); el 08/12 la media era 153 y pasaban 5); el nivel 2 no se poda (55.8); contexto de glosa respetado |
| 95 | 55 (punto 12) | L | H | F7: nombres no populares sin identificar en la frase ni en la entrada: Isturitz (S7), Oxocelhaya, Arcy-sur-Cure, Grotta dei Moscerini, Reznikoff, Waller, Aranzadi, Cogul, La Madeleine…; muchos se identifican solo en la frase; la prueba la hace Luis |
| 96 | 56 | M, A | H | F6: porcentajes, años de edición y listas de nombres en el cuerpo; la cifra exacta vive en la glosa |
| 97 | 57 | L | H | estaño según `FUENTES.md`: Denton «no leído» (el cuerpo lo cita por Mashour y Alkire, con «Recogen de Denton»); Reznikoff, volumen «sin cotejar» (V5); las pp. del cap. V (V6); la cautela no figura en el cuerpo para Denton |
| 98 | 58 | N | N | no es Etimología Insurgente |
| 99 | 59 | M, A | H | 1 instancia: S160 «Botica fue el agua antes que fábrica de fármacos» (apertura de párrafo, sin agente ni dato); F15; «Antes que Rasilla» y «antes de las lluvias» son cronología literal |
| 100 | 60 | M, A | C | 0 «Quien X decide Y»; 0 «decide quién/qué» |
| 101 | 61 | A, L, X | H | `FUENTES.md` ya dice «NATURPREHISTORIA I» en las filas de la pieza (commit del 16/12); pero la fila de *La gran historia del agua* sigue con cap. V pp. 157-160, 170-183 y 191-208 mientras la glosa cita pp. 165-166 y 183-190 (V6) |
| 102 | 62 | L, S, M, O | O | Norma 62 ejecutada entera; las cinco filas las firma Luis |
| 103 | IV.1 | M, L | H | IV.1.1: «península» ×0 en el cuerpo y en la glosa fuera de citas y títulos (C4, C17, C18, C25 aplicadas); 'T' sin comillas 0; F10 («UR: Anomalía Rupestre») |
| 104 | IV.2 | L, X | H | firma «NATURETIMOLOGÍA» (F13); (41) y (42) llevan «Datos a fecha de redacción (08/12/2026)» pero se ampliaron el 16/12 (F22); marcas `☠ NO TOCAR!!! (*-tit) (*-red) (*-nor)` correctas, sin letra de gama |
| 105 | IV.3 | X, D | D | el Ultra no puntúa; la lectura de ocho lectores del 16/12/26 da a la I 4,45 (α), la mejor de las seis |
| 106 | Regla 14 | A | no medida | Marcador no recontado por este informe |
| 107 | Regla 38 | X | C | `urtz.html` intacto (`git status` limpio) |
| 108 | Regla 39 | X | C | marcas presentes y sin marcas nuevas |
| 109 | Regla 42 | X | C | antes y después con lo cambiado en negrita |
| 110 | Regla 43 | X | C | Ultra completo con el archivo leído entero |
| 111 | XXVII (los 18 análisis) | M, L, O | O | apartado 2: 13 filas medidas con el caché del canon, 5 de Luis, 1 no aplica |
| 112 | 63 | L, A, X | H | ortografía: «Tomasso» (V8, nombre propio), citas de Cabré con «á/ó» y «hiciéronse» (F14); «consciencia»/«conciencia» (C6, C7), puntuación (C2, C4, C14) aplicadas; «cauries», «wadis», «kelp», «springbok», «karst», «poljé» a verificar en el DLE (no medida: sin diccionario) |

## 2 · Los 18 análisis (VI.3, recorrido 5)

Corredor = p10 · p50 · p90 del canon (Baroja y Orwell; Martín Santos aparte), del caché `/tmp/ur-canon/datos_canon.pkl`; salida íntegra en `/tmp/ur-trabajo/ultra16/analisis18_I.md`. Pieza medida en 5 ventanas de 1.000 palabras (4.586 palabras con los títulos); media de las ventanas. Entre paréntesis, el valor del 08/12. Alarmas del marco fuera del corredor: **5 de 17**, las mismas del 08/12 (sujeto «artículo + sustantivo» ↑, sujeto omitido ↓, sustantivos ↑, verbos ↓, gerundios ↓).

| N.º | Análisis | Tipo | Estado | Medida o nota |
|---|---|---|---|---|
| 1 | Fonético y fonológico | M parcial | C | sílabas por frase 49,8 (51,1) y desviación 26,1 (27,1), dentro; agudas 14,9 %, rima asonante 10,2 % (11,9): dentro; **esdrújulas finales 9,8 % (5,1) ↑ y aliteración 4,0 ↓**, las dos marginales (p90 9,1; p10 4,1; sin alarma del marco); versos accidentales: no medida |
| 2 | Morfológico | M | H | sustantivos 23,4 por 100 (23,5) ↑; verbos 11,8 (12,0) ↓; adverbios 2,7 (2,3) ↓; infinitivos 1,4 (1,5) ↓; nombres propios 7,6 (7,2) ↑ (p90 7,2); presente 70,7 % y pasado 27,4 % (72,5 y 25,4: fuera del corredor del canon, dentro del rango de URS); primera persona 0,4 % |
| 3 | Sintáctico | M | H | sujeto «artículo + sustantivo» **37,5 % (41,6)** ↑ (p90 35,1; URS 24,6-57,2); sujeto omitido 17,3 % (16,3) ↓ (p10 17,5); gerundios 7,8 por 10.000 (11,6) ↓; profundidad 5,0, distancia 2,8 y verbos finitos por frase 2,6, los tres en el p90; subordinadas 1,4 por frase: dentro |
| 4 | Léxico | M | C | densidad léxica 50,1 %, MATTR 0,5, hápax 77,7 %, repetición a 50 palabras 15,8 %, abstractos 1,9 por 100: todo dentro del corredor |
| 5 | Textualidad | M parcial | H | solape léxico con la frase anterior 4,1 % (4,5) ↑ (p90 3,4); frases sin ninguna palabra en común con la anterior 47,1 % (42,2) ↓ (p10 59,4): la cohesión es por repetición del tema («agua» ×93, «cueva», «nombre»); conectores aditivos 2,8 y consecutivos 1,2 por mil: dentro |
| 6 | Semántico | L (O) | O | lectura preparada en 2.1 |
| 7 | Temático | L (O) | O | lectura preparada en 2.1 |
| 8 | Estructural y estilístico | M parcial | C | paréntesis 17,6 por 10.000 (p90 21,9), preguntas 5,9 (p90 24,2), frases que abren con la palabra de la anterior 4,5 % (5,9; p90 7,3), rayas 0: dentro |
| 9 | Legibilidad y complejidad | M | H | Fernández Huerta 88,5 (89,4) ↑ (p90 86,4) con INFLESZ 61,9 dentro (51,6-70,1); sílabas por palabra 1,9 ↓ (p10 1,9); palabras de 4+ sílabas 10,4 %: dentro. Es fácil por la palabra |
| 10 | Pragmático | L (O) | O | lectura preparada en 2.1 |
| 11 | Discurso | L (O) | O | lectura preparada en 2.1 |
| 12 | Intención | L (O) | O | lectura preparada en 2.1 |
| 13 | Narratológico | M parcial | C | tercera persona 99,1 %, primera 0,4 % (canon p90 13,0); sujeto nombre propio 26,8 % (24,3; canon p90 31,7); diálogo 0. Narrador: voz impersonal que cuenta lo que dicen las fuentes (lectura mía) |
| 14 | Estilometría | M | C | Delta de Burrows al perfil medio de UR **0,38** (0,39; aviso > 0,7); mediana de URS 0,52, p90 0,66, máxima 0,95; obras más cercanas (no informan): *Aurora roja* 0,59, *Zalacaín* 0,60, Martín Santos 0,65 |
| 15 | Sentimiento | — | N | no se aplica (el léxico de polaridad falsea ironía, mito y vocabulario técnico; la urgencia de The Clash se mide por las filas 65 y 58) |
| 16 | Entidades (NER) | M | H | lugares 3,3 por 100 (3,1) ↑ (p90 2,0; p90 de URS 3,8); cifras 1,5 por 100 ↑ (p90 0,5; p90 de URS 1,4); entidades 6,7 y frases con entidad o cifra 80,4 %: dentro. Anclaje muy alto de lugares y cifras |
| 17 | Sinteticidad | M parcial | C | ráfaga CV 0,5 y salto medio 0,7 (p90 0,7, en el límite); secuencias de 4 palabras repetidas 0,9 % (1,1; p90 1,9): dentro. Perplejidad: no medida |
| 18 | Plantillas | M | C | esqueleto repetido **2,2 % (0,0)** (alarma 8 %); dos primeras palabras repetidas 0,0 % (p90 8,2). El instrumento no ve los moldes de la pieza porque cambian en la cuarta palabra (titular corto + desarrollo, «Lo que X, Y» ×3, «Autor + verbo de decir»): los trata el apartado 6 (F3, F4) |

Recuento de los 18: C 7 (1, 4, 8, 13, 14, 17, 18), H 5 (2, 3, 5, 9, 16), O 5 (6, 7, 10, 11, 12), N 1 (15): **igual que el 08/12**. Lo que se mueve dentro de cada fila: sujeto «artículo + sustantivo» baja de 41,6 a 37,5 % y los gerundios de 11,6 a 7,8 (las seis sustituciones y las correcciones del 08/12 quitaron sujetos «el capítulo»); las esdrújulas finales suben de 5,1 a 9,8 % (no he identificado la causa; la medida es de forma); el esqueleto repetido sube de 0 a 2,2 %.

### 2.1 · Las cinco filas de Luis: lectura preparada y propuesta (la firma es de Luis: cumple · no cumple · fricción)

**Textos fijos de contraste.** Epígrafe: «Tras cualquier cobardía se esconde el miedo a pensar». Primer párrafo de la Introducción: UR/ura, «el euskera opera como la caja negra de una humanidad en colisión permanente… una posible cosmogonía paleolingüística y su posterior usurpación sistémica: la 'T'».

**6 · Semántico.** Términos con más de un sentido: (1) **«capítulo»**: ×1 en el cuerpo (S97 «su propio capítulo», el cap. 8 de Reznikoff: un solo referente; el 08/12 eran ×8 con tres referentes); queda cerrado. (2) **Pronombres de atribución nuevos** («ellos» S25, S99, S100; «su lectura» S30; «Terminan» S57): con la sustitución de «el capítulo» el lector ya no sabe a quién se refieren (F18). (3) **«UR»**: el libro/protagonista ([P4] «La hipótesis de UR: Anomalía Rupestre»), la sigla inglesa *unconditioned response* ([P17]-[P18]) y la lectura simbólica («Para UR,»); los dos primeros se declaran en la frase ([P18] «UR significa ahí…»), correcto. (4) **«conciencia»/«consciencia»**: unificado en el cuerpo («conciencia»); la glosa conserva «consciencia» solo en el título y la cita de Morgado (correcto). (5) **«hipótesis»** ×7: la del libro ([P4]), la del simio acuático ([P7]-[P8]), la de Reznikoff (S97) y la «autopista de algas» (S41); cada una lleva su etiqueta. (6) **«agua»** ×93, literal (organismo, lluvia, fuentes) y agente («el agua elige el sitio», «Agua dice el nombre»): F5. (7) **«partes»** en «Las dos primeras partes están medidas» (S5): son las dos primeras partes de la premisa (genomas y materiales) y no las pestañas I y II; se entiende por el contexto. Propuesta: **fricción leve** (F18: nombrar a los autores donde el pronombre no tiene antecedente). Carga que conserva: la voz de las fuentes; escalón 2 de la Norma 48.

**7 · Temático.** Tema principal: el agua como materia de la mente humana, de la cueva pintada y del nombre. Subtemas: (a) cerebro, cuerpo y viaje por mar ([P5]-[P19], 1.388 palabras); (b) la cueva y su arte junto al agua: formación, datación, nombre, eco, ubicación, tradiciones ([P20]-[P48], 2.632 palabras: tramos «Cueva, gota y nombre», «Eco» y «Pintura y agua»); (c) moneda y botica ([P49]-[P51], 315 palabras). «Los motivos» ([P2]-[P4], 213 palabras) declara la premisa de la serie (genes, materiales, lengua; hoy con la cautela de Olalde) que la pieza no retoma después: salvo «travesías» ([P4]) y «Salir de África» ([P12]), el viaje de gente y lengua queda para II-VI. Comparación con título y `<h4>`: «ESTUDIO DEL VIAJE DE LA VIDA I» solo cubre (a); los `<h4>` cubren (a), (b) y (c) con claridad. Deriva: (c) se aparta del hilo prehistoria-cueva y Luis ya lo anotó el 04/12/26 (podría ir a NATURPOLÍTICA); la frase de hoy sobre las conchas perforadas ata (c) con la serie. Propuesta: **cumple**, con F12; la deriva (c) es decisión pendiente tuya. Carga que conserva: el agua como hilo.

**10 · Pragmático.** Marcadores: imperativos 7,8 por 10.000 (p90 8,3; probables falsos positivos de la herramienta: «mira» y «piensa» son de tercera persona), segunda persona 0,6 % (sin ningún «tú» ni «usted» en el cuerpo: probable falso positivo), 0 primera persona, cautelas formales 10. Frases que piden permiso o se justifican: ninguna desde C8 («y su coincidencia con UR es de letras» ya no está); queda «se declara como tal» (S2, encuadre de la premisa). Frases de encuadre: «Para UR,» ×2 (S87, S139) y «de difícil demostración» (S7): la Norma 0 deja una por pieza (F1). Presupone un lector que sabe qué son Isturitz (S7), «las dos primeras partes» (S5) y la remisión «véase NATURPREHISTORIA V» (S4), y que NATURETIMOLOGÍA III (S68) existe. Propuesta: **fricción** (F1); conservar los límites del dato.

**11 · Discurso.** Voz: casi todo es voz de las fuentes con atribución nombrada (42 entradas); la voz propia aparece en «Para UR,» ×2, en las lecturas sin marca de registro (F5) y, nueva, en S95 («y por eso resuenan»). Vocabulario cargado: «culto» y «sagrado» (Cabré, Utrilla: citas), «relación religiosa» (Harrod vía Menéndez Viso), «bosquimanos» y «aborígenes» (F17); poder: Lascaux y el turismo de masas ([P43]), sobreexplotación de las sanguijuelas ([P50]); sesgo: la pieza opone Esteve Blanch a Reznikoff y concluye «se suman» (S75) sin que las fuentes lo digan; atribuciones: «Xulio Viejo propone» (S85) frente a «Rasilla et al. (2020), con consulta a Xulio Viejo» de (20) (V13); «Denton propone una rana» (S45; V14). Propuesta: **fricción**: el apartado 7 lista los 42 puntos; los más serios son K50/F19 y K18.

**12 · Intención.** Dominante: **informar** (leer lo que dicen 42 fuentes sobre agua, cerebro, cueva y nombre); subordinada: **argumentar** la lectura del agua como hilo («Lo que cuenta es el orden de su frase: el agua elige el sitio», «Es el rito el que ata la figura a la fuente»); la premisa añade la cautela de método de Olalde (S4). El cierre ([P51]) vuelve a informar. Contraste con el epígrafe: la pieza no se esconde tras una cobardía: dice que la hipótesis acuática «sigue siendo una hipótesis» (S15), que la de Reznikoff «sigue en prueba» (S97) y que la propuesta de Esteve Blanch es «de un autor» (entrada (17)). Contraste con la Introducción: activa el fonema y el nombre (Sidrón, sigla UR) sin la 'T' ni la usurpación, que quedan para NATURPOLÍTICA. Registro: marca `(*-red)` aún abierta; propuesta «exposición de lecturas con tesis declarada».

## 3 · Concordancia de palabras (recorrido 3)

**(i) `ur` y 'T'.** Cuerpo: 76 `ur` rojos (65 `ur` y 11 `UR`); glosa: 117 (108 `ur`, 8 `UR`, 1 `Ur`; 106 el 08/12: los 11 nuevos vienen de las citas añadidas); `ur` sin marcar: 0; `<span>` desequilibrados: 0; «rojos que no son `ur`»: ninguno. En [P17]-[P18] y en la entrada (13) el `UR` de la sigla inglesa de Pavlov va en rojo como cualquier u+r consecutiva (Norma 15). 'T': 0 (ni con comillas ni sin ellas). «NATURPREHISTORIA» ×3 en el cuerpo (S2, S4 y S158; las dos últimas nuevas de hoy) lleva su `UR` rojo.

**(ii) Palabras de contenido repetidas (cuerpo, 4 o más casos; la herramienta y mi recuento), con sentencia (27):**

| palabra | casos | sentencia |
|---|---|---|
| agua / aguas | 93 | absuelta: es el tema; solo el molde «el agua + verbo humano» se señala (F5) |
| cueva / cuevas | 21 + 8 | absuelta: objeto de [P20]-[P33] |
| fuente / fuentes | 17 | absuelta: casi todas son manantiales («Fuente del Trucho», «fuentes fiables de agua»); ninguna es fuente bibliográfica |
| nombre / nombres / nombra | 16 | absuelta: es el hilo de [P28], [P36], [P37] |
| años | 15 | absuelta: unidad de la datación |
| hace | 12 | absuelta: fechas |
| arte, lugares, puntos, pinturas, lluvia | 10, 10, 9, 8, 9 | absueltas |
| cuenta / cuento / cuentan | 9 | **señalada**: cuatro son el verbo de decir (S63, S126, S133, S150); el resto son «la cuenta de probabilidades», «tener en cuenta» (cita), «Lo que cuenta», «si se cuenta» y «el cuento de Mantis» (F4) |
| capítulo | 1 (cuerpo) | **cerrada**: el 08/12 eran 8 con tres referentes; hoy solo S97 (Reznikoff, un referente) |
| hipótesis | 7 | absuelta (cada una con su etiqueta), salvo la tautología de S15 («La hipótesis acuática… sigue siendo una hipótesis») |
| dejó | 5 (S72, S96, S131, S132, S163) | **señalada**: S96, S131 y S132 comparten «el agua dejó» en tres cierres próximos (F4) |
| Cabré | 8 | absuelta |
| Sidrón | 5 | absuelta (entradilla, S80, S84-S85, S113) |
| «Según + sujeto,» abriendo frase | 4 (S10, S25, S82, S99) | **señalada**: «Según el capítulo,» ×3 ya no está; las cuatro llevan hoy autor o pronombre (S25 y S99, «Según ellos»; F18) |
| «Lo que X, Y» como cierre | 3 (S107, S123, S132) | **señalada** (F4, 42) |
| «Para UR,» | 2 (S87, S139) | **señalada** (F1; contexto decidido por Luis) |
| verbos de decir (cuenta, recuerda, propone, recoge, dice, anota, añade, sostiene, escribe, plantea, sugieren…) | ≈50 | **señalada**: «Autor + verbo de decir» es el andamio de la pieza (F3, F4); ningún verbo pasa de 8 casos |
| «ellos» / «su lectura» / «Terminan» | «ellos» ×6 (S13, S25, S91, S99, S100, S117), «su lectura» ×2 (S30, S73) | **señalada**: S25, S30, S57 y S100 sin antecedente claro (F18); los demás tienen antecedente en la misma frase |

Vigiladas: «cuerpo» 0 (el 08/12: 1, C9 aplicada); «memoria» 0; «alguien» 0; «a veces» 0; «quien/quienes» 2 («quien avanzaba», S94; «quien nombró el lugar», S118); «por cierto» 0; «también» 9; «además» 2; «solo» 7; «ya» 4; «hoy» 6 (S1, S35, S81, S131, S165, S168).

**(iii) Términos propios contra el glosario y la Norma 49.** `UR` 13 casos con la grafía del glosario; ninguna variante de escritura; «URA», «URbe» y la 'T' no aparecen. «Isturitz» (grafía de la serie), «Ekain», «Beliosoro»: igual que en las demás pestañas y en las entradas. «Memoria»: 0.

**(iv) Ortografía, concordancia y tipografía (63).** Espacios dobles 0; comillas rectas 0; «»: 314 abiertas y 314 cerradas; ¿?: 6 y 6; paréntesis 204 abiertos y 207 cerrados (los tres `)` de más son la numeración «1) 2) 3)» de una cita de (13)); «mayúscula tras coma o minúscula tras punto» 2: falsos positivos («págs. en Internet Archive»). Errores de hoy: **concordancia «exponen… Recoge»** (S16-S17: C1). Aplicadas desde el 08/12: «conciencia» unificado (C6, C7), puntuación (C1, C2, C4, C14), números con punto en la glosa fuera de cita (C19, C20); la glosa conserva «25000», «3500-3000», «94%», «6000 to 1» solo dentro de citas literales, correctas. Nombre propio a verificar: «Tomasso Mattioli» en (22) (V8). Palabras a verificar en el DLE (no medida): «cauries» (¿«cauris»?), «wadis» (¿«uadis»?), «kelp», «springbok», «karst», «poljé», «afrikáans». Citas de Cabré con «á/ó» y «hiciéronse»: F14. Léxico desconocido: 868 palabras (casi todas citas inglesas y nombres; revisadas por encima, sin errata nueva en el cuerpo).

**(v) Nombres propios, cifras y fechas del cuerpo contra la glosa.** La herramienta detecta 254 (153 con respaldo en su entrada, 59 en otra entrada, 42 sin glosa; el 08/12: 244, 133, 53 y 58); el cotejo completo, afirmación por afirmación, está en el apartado 7. Sin glosa en esta pieza: «Isturitz» (S7, F7); «Olalde» y «NATURPREHISTORIA V» (S4, respaldo en V (16)); «Italia» y los pulsos (S5, respaldo en II-IV y VI). 21 cabeceras de entrada no son palabra del cuerpo («Autor: tema», convención de la serie NAT; 18.7).

## 4 · Baroja-Orwell, de corrido (recorrido 1; Norma 36 con los moldes de la 59 y la 60)

**Declaración.** Es lectura mía del texto entero, cuerpo y glosa, de una sentada; **no he leído a Baroja ni a Orwell para compararlos** (los PDF del canon están fuera del repositorio) y las cifras del corredor del apartado 2 son del caché, no de esta lectura. Registro de la pieza: sin fijar (`(*-red)`); la leo como exposición de lecturas de fuentes con una tesis, el agua como hilo.

**Lo que funciona (conservar).** En su mejor parte la pieza se parece a un cristal de ventana: casi cada afirmación va pegada a una fuente nombrada, una cifra o un sitio, y el símbolo llega anclado a un objeto verificable (36.1): el nombre de El Sidrón y la vasija (*situlum*), la sigla UR de Pavlov en una unidad didáctica de 2007, el río que nadie había visto bajo Ekain, los 85 nombres de Aragón con su recuento comprobable (12 + 5 = 17). Hoy se suma algo que mejora: **las atribuciones con nombre** («López Martínez y Alonso Llamazares exponen», «Rasilla recuerda», «Según Rasilla») ponen al autor de sujeto y bajan el sujeto «artículo + sustantivo» de 41,6 a 37,5 %. La entradilla solo se escribe conociendo el expediente (45). La honestidad del límite («sigue siendo una hipótesis», «sigue en prueba», «propuesta de un autor») sigue siendo lo más fuerte de la pieza; la premisa añade ahora la cautela de Olalde y deja las lenguas con camino propio, lo que protege la hipótesis de UR de leerse como parentesco genético (12).

**Lo que no funciona, en el orden en que se oye.**
1. **La plantilla de párrafo.** A partir de [P20] casi cada párrafo sigue la misma figura: frase corta que hace de titular («Salir de África fue seguir el agua.», «El agua hizo las cuevas donde está el arte.»), desarrollo con atribuciones y, a menudo, aforismo de cierre. 31 de 50 párrafos abren con una frase de 13 palabras o menos y 9 cierran con un aforismo (F3, F4). La desviación de frase (14,5) está muy por encima del suelo de la 36.8 (9,8): no es alarma, es oído (27).
2. **«Autor + verbo de decir».** Unas 50 apariciones: cada una es cierta, ninguna repite sustantivo ni verbo, y la suma es el andamio de la pieza (27, 38). Hoy se añade que, al quitar «el capítulo», tres de las seis sustituciones («Según ellos», «En su lectura», «Terminan diciendo») dejan al lector sin saber de quién habla (F18).
3. **El agua que elige, dice, pone el color, deja y quita** (S59, S84, S108, S132, S135, S155): en «El agua hizo las cuevas donde está el arte» el hecho la sostiene (entradas (15) y (16)); en las demás es la lectura de UR sin marca de registro (F5). Criterio de Luis. Hoy se suma S95 («y por eso resuenan»): la causa la pone la pieza, no la fuente (F19).
4. **Cierres con más solemnidad que un tendero cerrando la persiana (36.4):** «La especie que nació del agua sigue buscando agua cuando mira al cielo.» (S58), «El eco de una cueva pintada es la forma que el agua dejó al irse.» (S96) y «El agua trae la amenaza y el remedio en la misma corriente.» (S169, última de la pieza): imagen sin dato nuevo; es la fuerza descomunal de la 46 o es consigna (38.2): decide Luis (F4). La frase nueva del mar («el mar hecho objeto de intercambio», S158) es de la misma familia, aunque va en medio del párrafo.
5. **Pasiva refleja sin agente** (36, punto 3): 9 casos («se decían», «se retiran», «se halló», «se tuvo por», «se datan», «se humedecían», «se encuentran a ciegas», «se criaron… y se importaron»); solo el último pide agente (V9).
6. **Deícticos en puntos de carga:** «ellos miden» (S100), «el mismo seminario» (S124), «el de estas dice dónde está» (S113, que generaliza a las dos cuevas lo que solo vale para la segunda), y los de F18.
7. **La premisa:** S4 («las lenguas siguen su propio camino») va seguida de S5 y S7 («el lenguaje se movió con la gente y los materiales»): el lector oye primero que lengua y genoma no siempre van juntos y después que la lengua viaja con la gente. Es la hipótesis declarada de la serie y no se toca; solo lo anoto para que lo oigas tú (6.2, punto 2).

**Veredicto de recorrido 1 (sin porcentaje):** no hay voz hueca ni falsa; hay una plantilla de párrafo (titular + atribuciones + aforismo) que se oye a partir de [P20], un molde de atribución, tres pronombres sin antecedente y 42 puntos donde el cuerpo dice más o distinto que su entrada. Nada de lo anterior rebaja la carga mitopoética si se corrige el molde y no la imagen (Norma 48, escalón 2).

## 5 · Línea por línea (recorrido 2): veredicto de cada frase

Cada frase se contrastó con las filas L y S; «sin hallazgo» significa que ninguna fila L o S levanta bandera. Numeración de la batería (S1 a S169; **S148 y S149 son una sola frase**, partida por «St.» de «Mount St. Paul»), de modo que la pieza tiene 168 frases; palabras sin contar las llamadas. «>40» = frase de más de 40 palabras (36 de 168, 21,4 %; la más larga, S105, con 58). Párrafos [P1] (entradilla) a [P51]. Los códigos remiten a los apartados 6, 7 y 9 (C = corrección, F = fricción, K = cotejo, V = verificar, M = marcado). El hallazgo repetido se cuenta cada vez (II.4). Tras el recorrido, la **pasada de sentido** (¿quién hace qué, para qué, tiene sentido?): todas las frases de atribución tienen un actor que puede hacer lo que se le atribuye; las únicas con actor dudoso son las de F18 (quién es «ellos» o «Terminan») y S95 (qué autor dice qué).

| Frase | Párrafo | Pal. | Veredicto |
|---|---|---|---|
| S1 | P1 | 26 | K45; F21 |
| S2 | P2 | 39 | F1; F8 (racha con S4) |
| S3 | P2 | 33 | (habrían: decidido, F16) |
| S4 | P2 | 31 | F8; K83; V17; 6.2 |
| S5 | P3 | 48 | >40; K79; F7; 3 «y» |
| S6 | P4 | 8 | F3 |
| S7 | P4 | 37 | F1; F8; F10; F7 (Isturitz) |
| S8 | P4 | 17 | pasiva refleja |
| S9 | P5 | 4 | F3 |
| S10 | P5 | 45 | >40; F6 |
| S11 | P5 | 49 | >40; F6 |
| S12 | P6 | 18 | K02 |
| S13 | P6 | 44 | >40 |
| S14 | P6 | 32 | sin hallazgo |
| S15 | P7 | 10 | F3; 47 (heurística); tautología «hipótesis… hipótesis» |
| S16 | P7 | 40 | F16; C1 (S17) |
| S17 | P7 | 22 | C1; 32 («quizá») |
| S18 | P8 | 12 | F3; K06 |
| S19 | P8 | 44 | >40 |
| S20 | P8 | 20 | sin hallazgo |
| S21 | P9 | 7 | F3 |
| S22 | P9 | 48 | >40 |
| S23 | P9 | 44 | >40; K80 |
| S24 | P10 | 12 | F3 |
| S25 | P10 | 50 | >40; F18; K10; K11; pasiva refleja |
| S26 | P10 | 20 | sin hallazgo |
| S27 | P10 | 9 | sin hallazgo |
| S28 | P10 | 36 | sin hallazgo |
| S29 | P11 | 7 | F3 |
| S30 | P11 | 19 | F18 |
| S31 | P11 | 40 | sin hallazgo |
| S32 | P11 | 38 | K17; F16 |
| S33 | P12 | 7 | F3 |
| S34 | P12 | 47 | >40; K18 |
| S35 | P12 | 35 | F16; K19; K20 |
| S36 | P12 | 22 | sin hallazgo |
| S37 | P12 | 16 | sin hallazgo |
| S38 | P13 | 10 | F3 |
| S39 | P13 | 54 | >40 |
| S40 | P13 | 22 | sin hallazgo |
| S41 | P13 | 54 | >40 |
| S42 | P14 | 9 | F3 |
| S43 | P14 | 28 | sin hallazgo |
| S44 | P14 | 32 | sin hallazgo |
| S45 | P14 | 52 | >40; F8; K81; V14 |
| S46 | P15 | 20 | sin hallazgo |
| S47 | P15 | 24 | 32 («probablemente», con «dicen») |
| S48 | P16 | 10 | F3 |
| S49 | P16 | 30 | sin hallazgo |
| S50 | P16 | 26 | sin hallazgo |
| S51 | P17 | 10 | F3; fila 53 (jeroglífico) |
| S52 | P17 | 49 | >40 |
| S53 | P17 | 34 | F8 |
| S54 | P17 | 15 | sin hallazgo |
| S55 | P18 | 9 | F3 |
| S56 | P18 | 36 | F8; F5 |
| S57 | P19 | 54 | >40; F18; K29 |
| S58 | P19 | 13 | F4 |
| S59 | P20 | 9 | F3 |
| S60 | P20 | 31 | sin hallazgo |
| S61 | P20 | 29 | sin hallazgo |
| S62 | P21 | 18 | K30; pasiva refleja |
| S63 | P21 | 37 | sin hallazgo |
| S64 | P21 | 18 | sin hallazgo |
| S65 | P22 | 40 | sin hallazgo |
| S66 | P22 | 40 | 42 («y no de la lluvia local») |
| S67 | P23 | 53 | >40 |
| S68 | P23 | 8 | sin hallazgo |
| S69 | P23 | 31 | K34; F5 |
| S70 | P24 | 9 | F3 |
| S71 | P24 | 38 | K36; F9 |
| S72 | P24 | 50 | >40 |
| S73 | P24 | 17 | sin hallazgo |
| S74 | P25 | 25 | sin hallazgo |
| S75 | P25 | 16 | F5 |
| S76 | P25 | 20 | F4; F5 |
| S77 | P26 | 13 | F3 |
| S78 | P26 | 47 | >40; K39; pasiva refleja |
| S79 | P26 | 13 | sin hallazgo |
| S80 | P26 | 41 | >40; K40 |
| S81 | P27 | 7 | F3 |
| S82 | P27 | 36 | sin hallazgo |
| S83 | P27 | 24 | pasiva refleja |
| S84 | P28 | 10 | F3; F5; F21 |
| S85 | P28 | 38 | K42; K82; V13 |
| S86 | P28 | 43 | >40; F8 |
| S87 | P28 | 16 | F1; K44 |
| S88 | P29 | 4 | F3 |
| S89 | P29 | 28 | F9; K46; V15 |
| S90 | P29 | 28 | F7 |
| S91 | P30 | 41 | >40; F7 |
| S92 | P30 | 31 | F8; pasiva refleja |
| S93 | P31 | 48 | >40 |
| S94 | P31 | 23 | F8 |
| S95 | P31 | 14 | F19; K50; V3; F4 (par con S96) |
| S96 | P31 | 15 | F4; F5 |
| S97 | P32 | 19 | 47 (heurística); su «capítulo» (un referente) |
| S98 | P32 | 37 | F9 |
| S99 | P32 | 38 | sin hallazgo |
| S100 | P33 | 31 | F18; K51 |
| S101 | P33 | 28 | sin hallazgo |
| S102 | P34 | 13 | F3 |
| S103 | P34 | 28 | F9 |
| S104 | P34 | 34 | sin hallazgo |
| S105 | P35 | 58 | >40 (58); F8; F14 |
| S106 | P35 | 9 | sin hallazgo |
| S107 | P35 | 9 | 27 (habla de la frase); F4 («Lo que X, Y») |
| S108 | P35 | 12 | F5; K52 |
| S109 | P36 | 5 | F3 |
| S110 | P36 | 42 | >40; K53; K54; K55 |
| S111 | P36 | 45 | >40 |
| S112 | P36 | 20 | sin hallazgo |
| S113 | P36 | 21 | F4 |
| S114 | P37 | 9 | F3 |
| S115 | P37 | 16 | sin hallazgo |
| S116 | P37 | 27 | sin hallazgo |
| S117 | P37 | 46 | >40 |
| S118 | P37 | 35 | F8; K |
| S119 | P38 | 9 | F3 |
| S120 | P38 | 31 | sin hallazgo |
| S121 | P38 | 42 | >40; F8 |
| S122 | P38 | 5 | sin hallazgo |
| S123 | P38 | 18 | F4; F9; V7; K60 |
| S124 | P39 | 12 | F3; seminario sin antecedente |
| S125 | P39 | 50 | >40; K61 |
| S126 | P39 | 26 | sin hallazgo |
| S127 | P40 | 44 | >40 |
| S128 | P40 | 32 | F8 |
| S129 | P41 | 10 | F3 |
| S130 | P41 | 47 | >40; F14 |
| S131 | P41 | 39 | K64 |
| S132 | P41 | 10 | F4; F5 |
| S133 | P42 | 30 | sin hallazgo |
| S134 | P42 | 38 | F6 («medio siglo») |
| S135 | P42 | 19 | F4; F5; K65 |
| S136 | P43 | 10 | F3 |
| S137 | P43 | 56 | >40; K66; F7 |
| S138 | P43 | 34 | sin hallazgo |
| S139 | P43 | 35 | F1 |
| S140 | P44 | 13 | F3 |
| S141 | P44 | 56 | >40; K67 |
| S142 | P44 | 47 | >40 |
| S143 | P45 | 29 | sin hallazgo |
| S144 | P45 | 10 | K68 |
| S145 | P45 | 30 | K68 |
| S146 | P46 | 8 | F3; F5 |
| S147 | P46 | 50 | >40; F8; K69; K70; F17 |
| S148-S149 | P46 | 46 | >40; K71 (S148-S149, una sola frase) |
| S150 | P47 | 47 | >40 |
| S151 | P47 | 35 | sin hallazgo |
| S152 | P47 | 14 | sin hallazgo |
| S153 | P48 | 16 | F8 |
| S154 | P48 | 27 | F17 |
| S155 | P48 | 16 | F4; F5 |
| S156 | P49 | 7 | F3 |
| S157 | P49 | 34 | sin hallazgo |
| S158 | P49 | 18 | F20; F8; fila 85 |
| S159 | P49 | 30 | sin hallazgo |
| S160 | P50 | 9 | F3; F15 |
| S161 | P50 | 32 | sin hallazgo |
| S162 | P50 | 12 | sin hallazgo |
| S163 | P50 | 46 | >40; K75; K76; V9; pasiva refleja |
| S164 | P50 | 25 | F6 («hace poco») |
| S165 | P50 | 21 | sin hallazgo |
| S166 | P51 | 11 | F3 |
| S167 | P51 | 27 | sin hallazgo |
| S168 | P51 | 31 | sin hallazgo |
| S169 | P51 | 12 | F4 |

## 6 · Hallazgos en las cuatro categorías de I.5

Cada hallazgo: norma, cita exacta, gravedad (A alta, M media, B baja), alcance (casos y % del cuerpo de 4.574 palabras o de las 168 frases), vía, TEXTO o GLOSA, antes y después con lo que cambia en **negrita** (Regla 42). Las propuestas no se aplican: la pieza lleva ☠ NO TOCAR. Las correcciones con una sola salida están en el apartado 9 (C1-C3); aquí van las que tienen más de una. Numeración de frases: batería S1-S169 (**S148 y S149 son una sola frase**).

### 6.1 · Incumplimientos que requieren decisión y fricciones (solo se apuntan, con norma, cita y motivo)

**F1 · Normas 0 y I.3, XXV, 30 y VIII bis: encuadre de UR (informativo; contexto decidido por Luis). TEXTO. Gravedad B; alcance 4 frases (2,4 %).**
- Citas: «**Para UR,** el nombre de la cueva de los neandertales dice lo que la cueva hace.» ([P28] S87); «**Para UR,** una cueva pintada es un equilibrio de agua, aire y roca que cada visitante altera…» ([P43] S139); «La premisa de NATURPREHISTORIA es de UR y **se declara como tal**» (S2); «una lectura muy simple y **de difícil demostración**» (S7).
- La Norma 0 deja una frase de encuadre por pieza. Quedan dos «Para UR,» y dos frases de encuadre de la premisa. Por indicación de Luis no se tocan y no se propone antes/después. La coletilla de S54 del 08/12 (C8) ya no está.

**F2 · (cerrada hoy)** «El capítulo» con tres referentes: sustituido por López Martínez y Alonso Llamazares, «Según ellos», «En su lectura», «Terminan diciendo» y Rasilla ×2; queda solo S97 («su propio capítulo», un referente). El efecto de la sustitución es F18.

**F3 · Normas 26, 33, 38 y 42 (1): 31 de 50 párrafos abren con una frase corta que hace de titular. TEXTO. Gravedad M-B; alcance 31 párrafos (62 %), 24 de ellos con una frase de 10 palabras o menos (el 08/12: 30 y 23).**
- Citas (las más cortas): «Se piensa con agua.» (S9, 4 palabras), «La cueva también responde.» (S88, 4), «Cabré también nombra con agua.» (S109, 5), «Del mar salió la primera moneda documentada.» (S156, 7), «Hay pueblos que viven todavía del agua.» (S21), «Entre aguas se movían los primeros humanos.» (S29), «Salir de África fue seguir el agua.» (S33), «Hoy el agua también estropea esas paredes.» (S81), «Botica fue el agua antes que fábrica de fármacos.» (S160)…
- La Norma 26 deja la frase breve como herramienta puntual («nunca abre la marcha de forma sistemática»); la 42 (1) llama ilegítimo el aforismo corto como ritmo por defecto. Cada una funciona sola; la suma es una plantilla de párrafo. La norma no fija un máximo y el formato V pide frases de 58 o menos, no mínimos.
- Salidas: dejar (cada titular se gana su sitio con el desarrollo siguiente); fundir en los párrafos donde la segunda frase desarrolla la primera (38.1 bis, técnica 2); o cortar donde repite. Decide el oído de Luis (25: la respiración no se mide).

**F4 · Normas 27, 31, 38.2 bis, 36.4 y 46: cierres aforísticos y pares. TEXTO. Gravedad M-B; alcance 9 cierres de párrafo y 3 pares (7,1 % de las frases).**
- Cierres: S58 «La especie que nació del agua sigue buscando agua cuando mira al cielo.» ([P19]); S76 «…son tres maneras de decir que la roca pintada habla y trae agua.» ([P25]); S96 «El eco de una cueva pintada es la forma que el agua dejó al irse.» ([P31]); S113 «El nombre de El Sidrón dice lo que la cueva hace, y el de estas dice dónde está, junto al agua.» ([P36]); S123 «Lo que Cabré anotó en el Bajo Aragón en 1915, la UNESCO lo escribe en Namibia en 2007.» ([P38]); S132 «Lo que el agua dejó, el agua lo quitó después.» ([P41]); S135 «El agua puso el color, lo guardó y lo gasta, y la peor es la que lleva la mano.» ([P42]); S155 «Es el rito el que ata la figura a la fuente, y la palabra viene detrás.» ([P48]); S169 «El agua trae la amenaza y el remedio en la misma corriente.» ([P51], última de la pieza).
- Pares de frases breves de cadencia simétrica al cierre de párrafo (38.2 bis, máximo uno por pieza): S95-S96, S112-S113, S131-S132; la segunda aterriza en un concepto (forma, «junto al agua», «lo quitó después»), no en un objeto datable. «Lo que X, Y» como cierre ×3 (S107, S123, S132); «dejó» ×3 en tres cierres próximos (S96, S131, S132).
- Antes → después (propuesta, S132): «…y lo atribuye al clima seco y a la película de sinter que el agua dejó{31}. **Lo que el agua dejó, el agua lo quitó después.**» → «…y lo atribuye al clima seco y a la película de sinter que el agua dejó{31}.» (corte; la frase repite «dejó» y el párrafo siguiente ya cuenta el agua que quita). Para S123: «Fontein es «fuente» en afrikáans. **Lo que Cabré anotó en el Bajo Aragón en 1915, la UNESCO lo escribe en Namibia en 2007.**» → «Fontein es «fuente» en afrikáans.» (el párrafo abre con «El mismo dato lo firma la UNESCO en África»; el cierre repite la apertura). Para S169: o se deja o se corta; no se propone sustituir. Carga que conserva el corte: la afirmación está en la frase anterior; pierde la figura. Decide Luis (46, tipo O).

**F5 · Normas 11, 13, 46 y 47: el agua que elige, dice y pone el color, y lecturas sin marca de registro. TEXTO. Gravedad M-B; alcance 8 frases (4,8 %).**
- «El agua hizo las cuevas donde está el arte.» (S59: respaldada por (15) y (16)); «**Agua dice** el nombre de la cueva de El Sidrón.» (S84); «…son tres maneras de decir que **la roca pintada habla y trae agua**.» (S76); «Son dos lecturas de signos parecidos… y **se suman**.» (S75); «**el agua elige el sitio**» (S108; Cabré dice que el hombre primitivo prefería los lugares junto al agua: K52); «**El agua puso el color**, lo guardó y lo gasta» (S135: K65); «**Es el rito el que ata la figura a la fuente**, y la palabra viene detrás.» (S155); «Para otros pueblos **la pintura es la lluvia**.» (S146).
- Prueba de la 6.4 (mostrar o afirmar): solo la primera lleva fuente; las demás son la lectura de UR. El registro (13) no está marcado; la 11 pide osadía en la sospecha y rigor en el límite.
- Salidas: dejar (lectura de UR, mostrar); marcar el registro en las que afirman un hecho («el agua puso el color»); ajustar al dato en S108. Decide Luis; es el ilusionismo hídrico y la carga (48) es suya.

**F6 · Normas 50, 56 y 26: cifras y años en el cuerpo. TEXTO. Gravedad B-M; alcance 69 cifras (15 por mil) y 17 años (3,7 por mil).**
- Las cifras pequeñas y contables que son la escena se quedan (56.1): «100 a 1… 60 a 1… 6.000 a 1» (S93), «85 yacimientos», «Diecisiete… dieciocho… doce» (S115-S117). Las magnitudes y medidas técnicas que ya viven exactas en la glosa pueden pasar a genérico: cuatro porcentajes de fisiología en S10 (entrada (1)), distancias de la Oceanía remota en S39 (entrada (10)), «420 metros… sube 17… 94 %» en S67 (entrada (16)).
- Años: 17 en el cuerpo (2021, 2007 ×3, 1969, 2002, 2018 ×2, 2012, 1983, 1988, 1915 ×2, 1961, 1940, 1963, 2001). Los de edición y de título (1915, 2007, 1961) se respetan por decisión de Luis; los de hechos de investigación van en la frase como estructura; 56.2 (b) los pasaría a «poco después» con el año en la glosa. Si la cifra o el año es la escena (56.1), se queda. **Expresiones relativas que envejecen (50.8):** «hace poco» (S164: «Una subespecie ibérica descubierta hace poco»; la entrada (41) dice «Recientemente, se ha descubierto», sin año) y «medio siglo» (S134, que en Bandi es «las últimas cinco décadas» hasta 1961). Salida: anclar con el año o el hecho cuando conste. Decide Luis; sin antes/después.

**F7 · Normas 29, 55.12 y 56.3: términos y nombres sin identificar. TEXTO y GLOSA. Gravedad B-M; alcance ≈20 nombres y ≈8 términos.**
- Sin identificar en la frase ni en la entrada: «Isturitz» ([P4] S7, única mención y sin glosa en esta pieza), «Oxocelhaya» (S91), «Arcy-sur-Cure» (S90), «Grotta dei Moscerini» (S28; la entrada da su fecha y no qué es), «Reznikoff» y «Waller» (S74, S99), «Aranzadi» (S65), «Cogul» (S134), «La Madeleine» (S149); términos sin definir: «springbok» (S147), «grafías» (S78, S82, en el sentido de grabados y pinturas), «ICOMOS» (S137), «Gravetiense» (entrada (28), sin definir). **Nuevos por las citas añadidas:** «poljé» ((20), dentro de una cita) y «zooplancton» ((2), dentro de una cita); y en la premisa, «ascendencia estepárica» y «Olalde» (S4) sin llamada propia (la remisión «véase NATURPREHISTORIA V» da el respaldo). «Kelp», «sinter», «wadis», «karst», «Magdaleniense», «Azilense», «encefalización» y «hominino» sí están definidos en su primera entrada (formato V).
- Los demás nombres están identificados en la frase (Le Portel «en el Ariège», Kudaro «en el Cáucaso», Gorham y Vanguard «en Gibraltar», Thaïs «Bourne e Isère», Ishango «lago Eduardo», Nabta Playa «desierto occidental de Egipto»); las entradas (7), (9), (10) y otras recogen hoy varias de esas identificaciones. La frontera de «popular» (55.12) la traza Luis con su lectura.

**F8 · Norma 42 bis: dos puntos. TEXTO. Gravedad B; alcance 19 (4,2 por mil).**
- Clasificación: cláusula + cláusula 12 (S2, S4, S7 el segundo, S45, S56, S86, S92, S94, S118, S128, S147, S153; 2,6 por mil, umbral de crónica 1,6, de teóricas 3); anuncian enumeración 2 (S5, S53); anuncian cita 2 (S105, S121); rótulo o título 2 (S7 el primero, que parte «UR: Anomalía Rupestre»; S74, dentro de «Eco: la cueva también responde»); complemento 1 (S158). Con el umbral de crónica (5 y 1,6) salta la cláusula + cláusula; con el teórico (6 y 3) no salta nada. El registro lo fija Luis (fila 4).
- Muestra: se quedan por (a) o (b) (B es la demostración inmediata de A, breve, o A es la tesis y B la prueba): S4, S7, S45, S56, S86, S92, S94, S118, S128, S147, S153. **[P2] tiene dos dos puntos (S2 y S4): racha (42 bis, 1).** Posible reescritura de S4 (decidida por Luis; solo se apunta): «Los genomas cuentan gente y las lenguas siguen su propio camino**;** en Iberia, según Olalde, el aumento de ascendencia estepárica no siempre vino con un cambio de lengua (véase NATURPREHISTORIA V).» (punto y coma en lugar de dos puntos; no cambia palabras).

**F9 · Normas 2 y 28: presente o pasado para las voces de investigación. TEXTO. Gravedad B; alcance 6 frases.**
- «Reznikoff, que **comunicó** en 1983 sus primeros resultados, **calculó**…» (S89); «**propusieron** en 1988» (S98); «Lo que Cabré **anotó**… en 1915» (S123) frente a «En su libro de 1915 **anota**» (S103); «propone en un congreso de 2018» (S71); «En 1961 Bandi **se extraña**» (S131). La 2 deja las voces de investigación en presente; la 28 pasa a pasado el hecho único con fecha; la excepción (c)/(d) consulta.
- Antes → después (propuesta, la más clara): «Lo que Cabré **anotó** en el Bajo Aragón en 1915, la UNESCO lo escribe en Namibia en 2007.» → «Lo que Cabré **anota**…» (misma voz que S103). «comunicó» es un acto fechado y se queda. Decide Luis.

**F10 · Normas IV.1.4 y 16: «La hipótesis de UR: Anomalía Rupestre». TEXTO. Gravedad B; alcance 1 frase.**
- Cita: «La hipótesis de **UR: Anomalía Rupestre** se sostiene en una lectura muy simple» ([P4] S7). En el HTML, «UR» va en rojo y «Anomalía Rupestre» en redonda. IV.1.4: «UR es el personaje del libro, no el libro. Donde UR no encaja como personaje, *Anomalía Rupestre* en cursiva.»
- Salidas: (A) «La hipótesis de ***Anomalía Rupestre*** se sostiene…»; (B) título completo en cursiva con UR en rojo: *UR: Anomalía Rupestre* (16: «cuando coinciden: `<em><span>UR</span></em>`»); (C) dejar. Decide Luis.

**F11 · Norma XVIII-XX y XXVI, regla 1: Cabré y el Charco del Agua Amarga repetidos. TEXTO. Gravedad B; alcance 1 párrafo.**
- [P36] S110-S111 cuenta el Val del Charco del Agua Amarga y la fuente de aguas salitrosas para el nombre de dos cuevas; NATURETIMOLOGÍA IV, «Amargura y dulzura», cuenta la misma fuente para el gusto del agua, con su entrada (28). El uso es distinto (el nombre frente al sabor) y el dato es el mismo.
- Salidas: dejar; poner una rayuela; mover. Decide Luis. Además la entrada (25) de esta pieza no lleva «Alcañiz» y la (28) de NATURETIMOLOGÍA IV sí (K53).

**F12 · Normas 23, 24, 25 y 39: tamaño y partición (informativo). Gravedad B.**
- Cuerpo 4.574 palabras (zona 1.100-2.000: 2,3 veces el techo; el percentil 90 es 2.730); glosa 62 % y 42 entradas (referencia 10-15). La 24 dice que ninguna cifra es incumplimiento y la 23 pregunta si el cuerpo cuenta dos capítulos en uno.
- Respuesta a la pregunta de la 24 («dos temas con arco propio y título propio»): sí hay dos arcos, «Agua y cerebro» ([P5]-[P19], 1.388 palabras, entradas (1)-(14)) y «Cueva, nombre, eco y pintura» ([P20]-[P48], 2.632 palabras, entradas (15)-(39)); «moneda y botica» ([P49]-[P51], 315 palabras, entradas (40)-(42)) está pendiente de decisión tuya desde el 04/12/26 (¿NATURPOLÍTICA?). Partir es decisión de Luis; mientras tanto la 25 punto 5 difiere fusiones y particiones a la revisión final. La lectura de ocho lectores del 16/12 señala el «final disperso» (4 de 8) y la «glosa pesada» (2 de 8).

**F13 · Norma IV.2 (marcas y forma): la firma de la pieza. TEXTO. Gravedad B.**
- Al pie: «· Urtz · **NATURETIMOLOGÍA** · UR + E=mc² = SAPIENS». Si es plantilla de la serie NAT, se deja; si es resto de copia, sería «NATURPREHISTORIA». Decide Luis.

**F14 · Norma 63 (puntos 3 y 5): Registro de excepciones ortográficas. TEXTO y GLOSA. Gravedad B.**
- Las citas de Cabré (1915) llevan «á», «ó» y «hiciéronse» (S105, S130, entradas (23), (24), (25), (30)). La 63.4 dice que las citas literales no se tocan; la 63.3 (b) exige que toda excepción conste en el Registro, y el Registro solo lleva «Geroglífico». Decide Luis: añadir una fila («citas literales de Cabré, 1915») o dejar la 63.4 como regla.

**F15 · Norma 59: molde de la anterioridad. TEXTO. Gravedad B-M; alcance 1 frase.**
- «**Botica fue el agua antes que fábrica de fármacos.**» ([P50] S160): sujeto vivo (el agua) + verbo de existencia + relator de anterioridad («antes que») + captor en la cola («fábrica de fármacos»), sin agente ni dato en la misma frase, como apertura de párrafo. La 59 (3) admite una por pieza solo si es la tesis y lleva agente y dato; «Antes que Rasilla» (S102) y «antes de las lluvias» (S151) son cronología literal.
- Salidas: (A) cortarla (el párrafo sigue con el hecho: «Plinio dijo… que la naturaleza había distribuido medicinas por todas partes»); (B) fundirla con el dato: «**Plinio dijo hacia 1.900 AP que la naturaleza había distribuido medicinas por todas partes**, y el agua fue botica antes que fábrica» (más larga; mantiene el molde). Se aconseja (A). Carga: la imagen «botica» queda en la cabecera de la entrada (41).

**F16 · Norma 32: «habrían» y «pudieron». TEXTO. Gravedad B; alcance 4 frases.**
- «habrían interactuado» (S3, premisa de la serie: se respeta); «los sapiens **habrían contado** con lluvias monzónicas y con manantiales… que hoy están bajo el mar» (S35); «**pudieron** liberar la energía» (S16) y «**pudieron** favorecer las piernas largas» (S32): vienen de la fuente (entradas (3) y (8): «podrían haber iniciado…», «podrían haber intensificado…»). Caso 3 de la 32 (hipótesis con la incertidumbre en el contenido): se quedan. Decide Luis.

**F17 · Normas 14 y 19: «bosquimanos» y «aborígenes». TEXTO. Gravedad B; alcance 2 frases.**
- «Holm recoge de **los bosquimanos** el cuento de Mantis» (S147; la entrada dice «de las notas de Bleek», K69); «los **aborígenes** ven el agua con su figura pintada cerca» (S154). Las fuentes de 1961 escriben «Bushmen» y «natives»; la elección del término es de Luis; la 19 vigila el tono, que aquí es descriptivo.

**F18 · NUEVA. Normas 21, 47 y semántico (fila 6): pronombres de atribución sin antecedente claro tras la sustitución de «el capítulo». TEXTO. Gravedad M; alcance 4 frases (2,4 %).**
- Citas: «**Según ellos**, se retiran primero de los Balcanes…» (S25, [P10]: el último plural es «Los neandertales desaparecen…» de S24; López Martínez y Alonso Llamazares se nombran en [P8] y [P7], con Menéndez Viso en [P9]); «**En su lectura**, más del 95 % de los yacimientos…» (S30, [P11]: «su» se lee como «los primeros humanos»); «**Terminan diciendo** que los sistemas acuáticos han sido…» (S57, [P19]: el párrafo anterior ([P18]) es de la FECYT y de Pavlov; antes están Morgado ([P16]) y Mashour y Alkire ([P14]-[P15]), y los autores de la entrada (14), López Martínez y Alonso Llamazares, se nombran por última vez en [P8]); «**ellos miden** además en abrigos parecidos…» (S100, [P33]: son los autores de S98-S99, pero la entrada (22) dice que es una revisión de la bibliografía y de proyectos). La atribución es un dato con una sola respuesta verificable; el pronombre es elección de Luis (47, autores como sujeto: depende).
- Salidas: (A) nombrar: «**Según López Martínez y Alonso Llamazares**, se retiran primero…»; «**En la lectura de López Martínez y Alonso Llamazares**, más del 95 %…»; «**López Martínez y Alonso Llamazares terminan** diciendo que…»; (B) «Los mismos autores» solo en S25 y S30 (la remisión es a [P8], con [P9] de otros autores en medio); S57 no la admite (tres fuentes en medio). Antes/después en 9.3. Carga: la voz de la fuente; (A) la conserva y repite el nombre dos veces más (en la 38 «Según + sujeto,» ×4 ya es un molde).

**F19 · NUEVA. Normas 13, 32 y 47: S95 «Esas cuevas son huecos que el agua excavó, según Rasilla, y por eso resuenan». TEXTO. Gravedad M; alcance 1 frase.**
- La entrada (21) dice «Que las cuevas las excavara el agua lo cuenta Galán para Ekain, más arriba»; (15) trae a Rasilla («el agua… la responsable principal de la generación de cuevas», en general, no de Le Portel, Niaux, Arcy-sur-Cure ni Oxocelhaya). Ninguna entrada dice que resuenen por haberlas excavado el agua: la causalidad es de la pieza. «Según Rasilla» (nuevo de hoy) atribuye a Rasilla lo que dice de las cuevas en general y no la consecuencia acústica.
- Salidas: (A) cortar la causa: «Esas cuevas son huecos que el agua excavó, según Rasilla.»; (B) separar los autores: «Según Rasilla, el agua excava las cuevas; Reznikoff mide dónde resuenan.»; (C) dejar como lectura de UR (marcar el registro, 13). La entrada (21) tendría que citar a Rasilla en (A) y (B). Carga que conserva (A): la imagen del hueco y la frase siguiente («El eco de una cueva pintada es la forma que el agua dejó al irse»).

**F20 · NUEVA. Normas XVIII-XX (llamadas) y 18.7: «También cruzan Europa conchas marinas perforadas en NATURPREHISTORIA II, III y V». TEXTO. Gravedad B-M; alcance 1 frase.**
- La frase está **antes** de la llamada {40} (Arias Rodríguez: cauries y peces sagrados), que cierra el párrafo: la entrada no la respalda, y el lector la lee dentro del grupo de Arias. En las pestañas: II (White: «conchas marinas perforadas» en el Auriñaciense I; conchas atlánticas y mediterráneas hacia el interior de Francia) y V (Columbella: conchas perforadas a cientos de kilómetros; Tardiglaciar hasta Alemania y Suiza) la respaldan; III habla de conchas perforadas que enlazan El Mirón con Altamira, El Castillo, El Juyo, El Pendo y El Rascaño (red cantábrica, no «Europa»); IV (Riparo, «más de quinientas conchas marinas, casi la mitad perforadas») no se cita.
- Salidas: (A) dejar (la remisión «NATURPREHISTORIA II, III y V» es la del cuerpo y las tres pestañas llevan su glosa); (B) mover la frase detrás de {40}: «…dominar el caos{40}. También cruzan Europa conchas marinas perforadas en NATURPREHISTORIA II, III y V: el mar hecho objeto de intercambio.»; (C) ajustar la lista a lo que dicen las pestañas («II, IV y V»). Decide Luis (es su frase de hoy y el cierre del párrafo cambia con B).

**F21 · NUEVA. Normas 13 y 32 (caso 3): S1 y S84 dan en indicativo la etimología que S85 «propone» y la entrada llama «conjetural». TEXTO. Gravedad B-M; alcance 2 frases.**
- «El nombre de la cueva de El Sidrón **viene del agua**, de la vasija que la recoge, y hoy se oye como un nombre de persona.» (S1); «**Agua dice** el nombre de la cueva de El Sidrón.» (S84); frente a «Xulio Viejo… **propone** que el topónimo remite al latín situlum… y una forma **conjetural** tardorromana *situlone» (S85) y entrada (20): «podría asumirse… una forma conjetural». El 08/12 solo se señaló el «hoy» de S1 (K45).
- Salidas: (A) en la entradilla, atribuir: «El nombre de la cueva de El Sidrón **remite, según Xulio Viejo,** al agua, a la vasija que la recoge, y hoy se oye como un nombre de persona.»; (B) dejar (la entradilla es el gancho; la hipótesis se nombra en S85); (C) marcar el registro de S84. Decide Luis; el atribuyente correcto depende de V13.

**F22 · NUEVA. Norma IV.2.1: fecha de redacción de (41) y (42). GLOSA. Gravedad B.**
- Las dos entradas llevan «Datos a fecha de redacción (08/12/2026)» (C27 y C28 del 08/12) y se ampliaron el 16/12 con citas que traen «actualmente» y «Recientemente». Si «fecha de redacción» es la del último cambio, sería 16/12/2026. Decide Luis; el texto cambia una fecha y no una cifra del libro.

**F23 · NUEVA (informativa). Normas 18.2 y 52: frases de la glosa que comentan el texto o remiten a otras entradas. GLOSA. Gravedad B; alcance 5 frases.**
- (24) «El orden agua, peñón y culto se lee en ese «luego».»; (26) «los nombres son los del autor o los de la comarca, y hablan de quien nombró el lugar» (repite S118); (22) «véase la entrada anterior»; (32) «Coincide con los trapos húmedos que recoge Rasilla (nota anterior sobre la conservación del arte rupestre)»; (21) «más arriba». La 18.2 dice que las entradas que hablan del texto salen; el contexto decidido (glosa con respaldos, no se propone podar) lo deja en informe, sin antes/después.

### 6.2 · Observaciones de alto nivel sin intervención recomendada

1. La premisa de la serie (contacto entre la Ibérica, la Itálica y el centro de Europa; que UR viajara en él es hipótesis declarada) se declara en [P2]-[P4]; no se toca. El formato V se cumple: ningún «lectura mía», «traducción mía» ni nota de proceso en el cuerpo ni en la glosa; fechas de los hechos en AP (5 explícitas) sin a. C./d. C./BP en el cuerpo; párrafos de 145 palabras como máximo; frases de 58 como máximo. Respecto de la tesis: cada afirmación factual de [P2]-[P4] tiene respaldo en las otras pestañas (pulsos en II, III, IV y VI; ámbar y obsidiana en V; hueso de ballena en III; Olalde en V (16)); la hipótesis lleva su etiqueta («habrían interactuado», «se declara como tal», «de difícil demostración»); «el vasco-aquitano sobrevivió y guarda UR» no está en esta pestaña (es de VI).
2. **S4 y S7.** «Los genomas cuentan gente y las lenguas siguen su propio camino» (S4) y «el lenguaje se movió con la gente y los materiales» (S7) están a tres frases de distancia. No son contradictorias (la primera dice que el genoma no prueba la lengua; la segunda es la hipótesis), pero se oyen en tensión. Además, la fuente dice «no siempre fueron acompañados de cambios a lenguas indoeuropeas» (V (16)) y la frase dice «un cambio de lengua»: es la fórmula de V y VI, decidida. No se propone cambio.
3. Las citas inglesas están traducidas al español sin marca en el cuerpo (formato V); los originales están en la glosa entre « ». Hoy la glosa trae más texto original (entradas (7), (9), (10), (21), (27), (29), (36), (37), (41), (42)).
4. Las entradas (2) y (13) llevan avisos de la propia fuente («cifra que choca con el 85 % de agua que da el propio capítulo»; «la coincidencia con UR es gráfica»); el cuerpo evita el «90 %» de (2): bien. La segunda es la coletilla que C8 quitó del cuerpo; la 30 la prohíbe en el cuerpo.
5. La glosa pesa el 62 % del total, con 42 entradas de 174 palabras de media (10 pasan de 200); contexto respetado; hay aparato de «primera estantería» (ISBN, páginas del PDF, identificadores de Internet Archive: 50.7) que no se propone podar.
6. Capa política casi ausente salvo Lascaux y las sanguijuelas; pieza de lecturas dentro de una serie con ese rasgo.
7. «El agua como moneda y como botica» sigue pendiente de decisión (¿NATURPOLÍTICA?, 04/12/26).
8. La lectura de ocho lectores del 16/12/26 incluye por primera vez la I (4,45, α) y la ordena la mejor de las seis; sus reparos, en 6.6.
9. Falsos positivos de las herramientas: «Mount St. / Paul» partido en dos frases, tres `)` de la numeración «1) 2) 3)» en una cita de (13), «imperativos» y «segunda persona» por «mira» y «piensa», «aparece» en «desaparecen» (heurística propia).

### 6.3 · Hallazgos orgánicos sin texto plano (una sola respuesta verificable; Claude los resuelve con la autorización ☠)

| Id | Norma | Cita y alcance | Propuesta |
|---|---|---|---|
| O1 | 16 y 63.2 (TEXTO y GLOSA) | cursivas ausentes en el HTML: «Homo sapiens» en (3), «el género Homo» y «primeras especies de Homo» en (8), «el género Homo» en (9) y «Dysidea avara es una esponja» en (42) | tabla M12-M16 del apartado 9.2 (5 marcas) |
| O2 | 61.10 (fuera de la pieza) | `FUENTES.md` ya dice «NATURPREHISTORIA I» (commit del 16/12); queda la fila de *La gran historia del agua* con cap. V «págs. 157-160, 170-183 y 191-208» frente a las pp. 165-166 y 183-190 que cita la glosa | actualizar la fila al cotejo del 16/12 o cambiar las páginas de la glosa (V6) |
| O3 | 63 (no medida) | «cauries» (¿«cauris»?), «wadis» (¿«uadis»?), «kelp», «springbok», «karst», «poljé» | verificar en el DLE; si no constan, cursiva (extranjerismo) |

### 6.4 · Verificar contra fuente (no se dan por falsos; Claude los cierra con los textos)

**Resueltos desde el 08/12 (no se repiten):** V1 (aritmética de Ekain: la entrada (16) recoge ahora «durante la siguiente década eran halladas tres nuevas cavidades» y «Pasaron 20 años»: el cuerpo, «Pasaron veinte años sin hallazgos, y en 2002…», es coherente con la fuente si se lee como los veinte años anteriores a 2002; no hace falta corregir), V2 (litote del simio acuático: texto cambiado), V4 (Oceanía remota: texto cambiado y entrada), V10 («Alister Hardy»: entrada), V12 («conjuntos magdalenienses»: entrada).

| Id | Cuerpo | Lo que dice la entrada, la fuente conocida o el repositorio | Gravedad |
|---|---|---|---|
| V3 | S95: «Esas cuevas son huecos que el agua excavó, según Rasilla, y por eso resuenan» | (21) limita lo excavado por el agua a Ekain (Galán); (15) trae a Rasilla en general; ninguna entrada trae la causa acústica (K50, F19) | A |
| V5 | entrada (21): «(en *Archaeoacoustics*, C. Scarre y G. Lawson (eds.), McDonald Institute, Cambridge, 2006)» | `FUENTES.md` (fila de Reznikoff): «volumen no nombrado en el PDF, por mis datos previos *Archaeoacoustics*, Cambridge, 2006, sin cotejar» | M |
| V6 | entradas (2), (3), (4), (5) y (7): pp. 165-166 y 183-190 del cap. V | `NOTAS-LA-GRAN-HISTORIA-DEL-AGUA.md` («Estado final de lectura»): «cap. V (págs. 157-208, con saltos en 160-170 y 183-191)»; `FUENTES.md`: «cap. V págs. 157-160, 170-183 y 191-208». Las citas nuevas de (2) y (3) llevan pp. 184 y 185 y las de (4) y (5) pp. 165-166 y 166: el encargo dice que se cotejaron con el texto el 16/12; el registro de lectura de `FUENTES.md` no está al día, y (7) y (14) dan rangos distintos («157-160 y 183-191» y «157-160, 170-183 y 191-208») | M |
| V7 | S123 y S137: «la UNESCO lo escribe en Namibia en 2007»; «El estudio de ICOMOS y la UNESCO» | (27) cita un documento de agosto de 2012 (2007 = inscripción); (33) es «ICOMOS e IAU, en el contexto de la Convención de la UNESCO» (K60, K66) | B |
| V8 | entrada (22): «Tomasso Mattioli» | grafía del nombre propio a cotejar con la ficha de *La Linde* 5 (¿«Tommaso»?); `FUENTES.md` repite «Tomasso» | B |
| V9 | S161-S164: Plinio, Dioscórides, cría, «por mar», «hace poco» | Plinio y Dioscórides ya constan en (41); la cría en estanques es de «los siglos XVIII y XIX» (250-50 AP) frente a «Entre 250 y 100 AP»; «por mar» y la cría «de España, Portugal y Francia» frente a «incluida España y nuestros vecinos Portugal y Francia»: verificar la fecha final y «por mar» (K75) | M |
| V11 | S141 y S144-S145: «solsticios»; «se contaban lunas» (Nabta Playa) | (34) dice «lunar and solar observations»; (36) «astronomically aligned» (K67, K68) | B-M |
| V13 | S85: «Xulio Viejo… propone que el topónimo remite al latín situlum» | (20): «cita a Rasilla et al. (2020: 218-219), con consulta a Xulio Viejo» y Viejo es «el especialista» consultado: ¿propone Viejo o el texto de Rasilla et al.? (K82, F21) | M |
| V14 | S45: «Denton propone una rana deshidratada» | (11), p. 60: la cita empieza en «una rana deshidratada colocada…» sin sujeto; la entrada solo dice «Mashour y Alkire citan a Denton» (K81); `FUENTES.md`: «Denton no leído; lo cito por ellos» | B-M |
| V15 | S89: «Reznikoff, que comunicó en 1983 sus primeros resultados, calculó que en Le Portel… 80 %» | (21): «This result, which we reported in 1983»: la entrada no dice qué resultado (K46) | B |
| V16 | S23: «Los primates no humanos se bañan, nadan…» | (5): «primates antropoideos no humanos» (Kempf, 2009) (K80) | B |
| V17 | S4: «en Iberia, según Olalde, el aumento de ascendencia estepárica no siempre vino con un cambio de lengua» | V (16): «no siempre fueron acompañados de cambios a lenguas indoeuropeas»; sin llamada en I (K83) | B |

Ninguna de las verificaciones se resuelve en este informe: el Ultra no tiene los textos. Pesan más las fuentes con lectura parcial en `FUENTES.md`: *La gran historia del agua* (cap. V, «ABIERTO PARCIAL»), Mashour y Alkire (pp. 59-60; Denton no leído), Morgado (p. 515), FECYT (cap. 1 y Pavlov), Galán (por apartados), Díaz-Andreu et al. (pp. 18, 20, 23 y 24) y Cabré (pp. 9, 133, 150, 154 y 155).

### 6.5 · Categoría «sin incumplimientos sustanciales»

No procede: hay 3 correcciones del lote C, 5 marcas de cursiva, 22 fricciones abiertas y 12 puntos «verificar». No se cierra la pieza.

### 6.6 · Tabla Margarita

Crítica nueva desde el 08/12: la **lectura de ocho lectores del 16/12/26** (`INFORME-LECTURA-OCHO-LECTORES-NATURPREHISTORIA-I-A-VI-16-12-26.md`), que lee la I por primera vez (4,45, α). Reparos de la I (4 o más de 8 lectores), resueltos en este paso:

| Pieza | Hallazgo | Fuente | Veredicto | 🌼 | Motivo |
|---|---|---|---|---|---|
| I | el juego UR = *unconditioned response* resulta «forzado» o «coincidencia gráfica» (4-6 de 8) | lectura 16/12 | Real (es un juego de lengua y el texto lo declara) | QUEDA (decide Luis, tipo O) | el cuerpo dice «una sigla del inglés» y «El castellano ya trae la licencia» sin pretensión de prueba; la 30 y VIII bis prohíben pedir permiso; C8 ya quitó la coletilla. Cruza fila 53 (¿jeroglífico?) |
| I | apoyo en una sola obra colectiva y en hipótesis frágiles (simio acuático, Esteve Blanch, Reznikoff; 6 de 8) | lectura 16/12 | Real en el hecho (18 de las 42 entradas son de *La gran historia del agua*; tres hipótesis) y falso positivo en la crítica (cada una lleva su etiqueta) | QUEDA | «sigue siendo una hipótesis» (S15), «propone… en un congreso» (S71), «sigue en prueba» (S97); filas 14 y 42. Excepción: S95 (F19) |
| I | final disperso (moneda, sanguijuelas, esponjas; 4 de 8) y glosa pesada (2 de 8) | lectura 16/12 | Real | QUEDA (decide Luis) | es F12 (pendiente del 04/12: ¿NATURPOLÍTICA?); la glosa del 62 % es contexto decidido |
| I | «Según el capítulo» repetido | lectura 16/12 | Real el 08/12 (F2) | CORRIGE (ya corregido por Luis hoy) | seis atribuciones sustituidas; su efecto secundario es F18 |

Ledger del Ultra: falsos positivos de la herramienta anotados en 6.2 (9); críticas de lectores: 4 (1 falso positivo parcial, 1 corregida, 2 QUEDA).

## 7 · Cotejo cuerpo-glosa (tarea propia de esta pieza)

### 7.1 · Método y resultado

Se recorrió cada una de las 168 frases del cuerpo y se contrastó cada afirmación factual (cifra, fecha, nombre, lugar, atribución, cita) con la entrada de glosa de su llamada {n} (las llamadas de [P14], [P18], [P21], [P22], [P25], [P29], [P30], [P32] y [P48] están en el párrafo contiguo; se acepta, la convención de la serie pone la llamada en el último párrafo del grupo). Los **79 puntos del 08/12** (K01-K79) se volvieron a medir uno por uno contra el texto y la glosa de hoy; las frases nuevas o cambiadas (S4, S16-S17, S20, S25, S30, S39, S57, S80, S82, S85, S94, S95, S97, S158 y la premisa) se leyeron de nuevo contra sus entradas. **Respaldo «sí»**: la entrada recoge el dato con cita, cifra o nombre. **«parcial» (P)**: la entrada recoge parte, lo matiza, da otra cifra o la cita del cuerpo no es literal. **«NO» (N)**: la entrada no trae el dato. Todo lo que no es «sí» queda como **«verificar contra fuente»**, nunca como falso: no tengo los PDF y el dato puede estar en la fuente sin estar en la entrada. Las citas de la glosa «ya se cotejaron con los textos» (encargo del 16/12): las doy por literales y solo compruebo que no choquen con el cuerpo.

**Resultado:** de los 79 puntos del 08/12, **42 quedan resueltos** (34 por citas nuevas de la glosa del 16/12 y 8 por cambios de texto o por correcciones del 08/12 ya aplicadas: K08, K22, K26, K33, K37, K38, K56 y K72; lista en 7.3) y **37 persisten**; se añaden **5 nuevos** (K80-K84, 7.2). **Total abierto: 42 puntos, 13 NO y 29 parciales** (el 08/12: 79, 48 NO y 31 parciales). Los puntos K agrupan las afirmaciones de una misma frase que comparten entrada y respaldo (K54 son dos nombres; K71, un lugar y una imagen), de modo que el recuento de afirmaciones individuales es mayor.

### 7.2 · Afirmaciones sin respaldo (N) o con respaldo parcial (P): «verificar contra fuente»

| Id | S | [P] | Afirmación del cuerpo | Entrada | Respaldo | Qué falta |
|---|---|---|---|---|---|---|
| K02 | S12 | P6 | «el cerebro es el más caro» (entre los órganos) | (2) | parcial | La entrada recoge ahora «es energéticamente costoso» (p. 183), pero no compara con otros órganos: «el más caro» no consta. |
| K06 | S18 | P8 | «una hipótesis que los manuales dejaron de mencionar» | (4) | parcial | La entrada dice «En la actualidad ni siquiera se menciona»; «dejaron de» presupone que antes se mencionaba. |
| K10 | S25 | P10 | «se retiran primero de… Oriente Medio» | (7) | parcial | La entrada cita Balcanes y Cárpatos como lo primero que dejan; Oriente Medio solo figura en el «Además» («abandonan “la zona de Oriente Medio”»), sin orden. |
| K11 | S25 | P10 | «sus últimos refugios están cerca de la costa, en el sur y en el noroeste del continente ibérico» | (7) | parcial | La entrada dice «sur del continente ibérico, el mar Negro y zonas próximas a la costa atlántica»; «noroeste» no consta y el mar Negro se omite. |
| K17 | S32 | P11 | «las limitaciones de agua en la estación seca pudieron favorecer las piernas largas» | (8) | parcial | La entrada dice «extremidades inferiores que les permitieran moverse rápido» («podrían haber intensificado la presión de selección»); «piernas largas» es paráfrasis del cuerpo. |
| K18 | S34 | P12 | «Homo ergaster, que con sus piernas largas se movía entre fuentes de agua a lo largo del año, comía…» | (9) | NO | Ninguna entrada trae «piernas largas» de ergaster ni «a lo largo del año»; «comía peces, tortugas, cocodrilos y mamíferos acuáticos» sí consta, pero con «Se cree que» que el cuerpo pierde. |
| K19 | S35 | P12 | «hace unos 70.000 años» | (9) | parcial | La entrada da «hace 70.000-60.000 años». |
| K20 | S35 | P12 | «porque la costa de entonces estaba en otro lugar» | (9) | parcial | La entrada dice «manantiales submarinos de agua dulce»; el motivo de que hoy estén bajo el mar es inferencia del cuerpo. |
| K29 | S57 | P19 | «cuando la humanidad sueña con aventuras lejos de la Tierra» | (14) | parcial | La entrada trae las dos citas de la conclusión; el marco «sueña con aventuras» no consta (puede estar en la frase que precede a la cita). |
| K30 | S62 | P21 | «Ekain, la cueva de los caballos» | (16) | NO | La entrada habla de «arte rupestre Magdaleniense», no de caballos (dato de lengua general). |
| K34 | S69 | P23 | «Los caballos están pintados en un tubo» | (16) | parcial | La entrada dice «galería principal (donde se encuentran las pinturas rupestres)»; «caballos» no consta (K30). |
| K36 | S71 | P24 | «sobre todo las de El Castillo» | (17) | parcial | La entrada pone El Castillo como ejemplo (Fig. VII); «sobre todo» no consta. |
| K39 | S78 | P26 | «once cuevas hispanas» | (18) | NO | La entrada dice «Pike et al., 2012, once cuevas»; sin país. |
| K40 | S80 | P26 | «en El Sidrón el método falló por la contaminación de torio» | (18) | NO | La entrada cita «The uranium-series disequilibrium method did not work adequately» (Torres et al., 2010); no da la causa. |
| K42 | S85 | P28 | «con un aumentativo en -on» | (20) | parcial | La entrada dice que el nombre «se vinculaba al aumentativo de un nombre de persona»; no dice que *situlone* sea aumentativo de *situlum*. («el filólogo» ya se retiró.) |
| K44 | S87 | P28 | «la cueva de los neandertales» | (20) | parcial | La entrada no dice que El Sidrón sea un yacimiento neandertal; (7) y (18) lo nombran por separado (dato de lengua general). |
| K45 | S1 | P1 | «hoy se oye como un nombre de persona» | (20) | parcial | La entrada dice que el nombre «se vinculaba» (pasado) al aumentativo de un nombre de persona; el «hoy» no consta. |
| K46 | S89 | P29 | «Reznikoff, que comunicó en 1983 sus primeros resultados» | (21) | parcial | La entrada trae «This result, which we reported in 1983», sin decir qué resultado: el cuerpo lo lee como «sus primeros resultados» y lo ata a Le Portel (V15). |
| K50 | S95 | P31 | «Esas cuevas son huecos que el agua excavó, según Rasilla, y por eso resuenan» | (21), (15) | NO | (21) dice «Que las cuevas las excavara el agua lo cuenta Galán para Ekain»; (15) trae a Rasilla («el agua… la responsable principal de la generación de cuevas», en general); ninguna entrada dice que resuenen por haberlas excavado el agua. La atribución «según Rasilla» es nueva de hoy y no consta en (21) (F19). |
| K51 | S100 | P32 | «ellos miden además en abrigos parecidos sin pinturas» | (22) | parcial | La entrada dice que es «una revisión de la bibliografía y de los proyectos en curso» y que «toman muestras»; quién mide no se precisa. |
| K52 | S108 | P35 | «el agua elige el sitio» | (24) | parcial | La entrada cita «la predilección que… tenía el hombre primitivo»; el sujeto «agua» es lectura de la pieza (F5). |
| K53 | S110 | P36 | «en el término de Alcañiz» | (25) | NO | La entrada (25) no lo dice; consta en la entrada (28) de NATURETIMOLOGÍA IV («La fuente está en el término de Alcañiz (Teruel)»). |
| K54 | S110 | P36 | «un covacho con puntos rojos»; «Val del Charco del Agua Amarga» | (25) | NO | La entrada da las dos denominaciones de Cabré y la fuente salitrosa; no el covacho, los puntos rojos ni el nombre del valle. |
| K55 | S110 | P36 | «por la cuesta que ha bajado el visitante» | (25) | NO | La entrada solo cita «la denominaremos de la Cuesta de Pel». |
| K60 | S123 | P38 | «la UNESCO lo escribe en Namibia en 2007» | (27) | parcial | La entrada cita un documento de agosto de 2012; 2007 es el año de inscripción («2007 - Twyfelfontein»). Verificar que el texto del valor universal excepcional es de 2007. |
| K61 | S125 | P39 | «el valle del río Vero, en Huesca» | (28) | NO | La entrada no dice Huesca (dato de lengua general). |
| K64 | S131 | P41 | «Bandi se extraña de que… hayan llegado hasta hoy»; «lo atribuye al clima seco y a la película de sinter» | (31) | parcial | La entrada trae los pasajes («the climate of eastern Spain is very dry»; «they were only to a very limited extent protected by overhanging rocks»; el sinter) sin decir que Bandi se extrañe ni que atribuya la conservación a ellos. |
| K65 | S135 | P42 | «El agua puso el color» | (31)/(32) | NO | Las entradas dicen que el agua dejó una película de sinter y que mojar «saca los colores»; que el agua «puso» el color no consta (imagen: F5). |
| K66 | S137 | P43 | «El estudio de ICOMOS y la UNESCO sobre patrimonio astronómico» | (33) | parcial | La entrada dice «ICOMOS e IAU» (Unión Astronómica Internacional), «en el contexto de la Convención del Patrimonio Mundial de la UNESCO». |
| K67 | S141 | P44 | «un registro día a día de las fases de la luna y de los solsticios» | (34) | parcial | La entrada dice «day-by-day lunar and solar observations»; «solsticios» no consta. |
| K68 | S144-S145 | P45 | «El estudio los lee por las lunas y los astros»; «se contaban lunas» (Nabta Playa) | (36) | NO | La entrada dice «astronomically aligned»; las lunas no constan para Nabta Playa. |
| K69 | S147 | P46 | «Holm recoge de los bosquimanos el cuento de Mantis» | (37) | parcial | La entrada dice que Holm lo toma «de las notas de Bleek que dio a conocer su hija Dorothea». |
| K70 | S147 | P46 | «que rescata a su hermana la cría de springbok de la tripa de un elefante»; «la nube que Mantis desgarra» | (37) | NO | La entrada solo trae la lectura de la tormenta (springbok = relámpago difuso, Mantis = rayo, elefante = nube). |
| K71 | S148-S149 | P46 | «en las Drakensberg»; «lluvia en las patas y en la trompa inacabada» | (37) | NO | La entrada dice «Mount St. Paul» y «fine brush-strokes suggesting rain»; ni cordillera ni patas ni trompa. |
| K75 | S163 | P50 | «Entre 250 y 100 AP se criaron en estanques de España, Portugal y Francia y se importaron por mar» | (41) | parcial | La entrada recoge la cría en estanques en «los siglos XVIII y XIX» en «España… Portugal y Francia» (XVIII-XIX = 250-50 AP, no 250-100) y el tráfico de importación/exportación en España (Madoz, 1845-1850); «por mar» no consta (V9). |
| K76 | S163 | P50 | «la sobreexplotación las dejó prácticamente extintas» | (41) | parcial | La entrada cita «prácticamente extintos en la mayor parte de la península ibérica»; la causa solo figura en la cabecera («sobreexplotación»). |
| K79 | S5 | P3 | «genomas… pulsos que llegan de Italia, de los Balcanes y de la estepa, y sílex, conchas, ámbar, obsidiana y hueso de ballena… más de treinta mil años» | — | parcial | Sin llamada ni entrada en esta glosa. Comprobado por búsqueda de palabras en urtz.html: pulsos en II, III, IV y VI; ámbar y obsidiana en V; hueso de ballena en III; kilómetros y treinta mil años en II, III, V y VI. Falta cotejar contra sus glosas. |
| K80 | S23 | P9 | «Los primates no humanos se bañan, nadan, vadean a dos patas y se sumergen del todo» | (5) | parcial | La entrada dice «primates antropoideos no humanos» (Kempf, 2009); el cuerpo lo extiende a «primates no humanos». (Nuevo: la entrada (5) se ha ampliado.) |
| K81 | S45 | P14 | «Denton propone una rana deshidratada junto a una fuente de agua al sol» | (11) | parcial | La cita de (11) (p. 60) empieza en «una rana deshidratada colocada cerca de una fuente…» sin el sujeto que la propone: no consta que sea Denton y no Mashour y Alkire (V14). |
| K82 | S85 | P28 | «Xulio Viejo, de la Universidad de Oviedo, propone que el topónimo remite al latín situlum» | (20) | parcial | (20) dice que el texto cita a «Rasilla et al. (2020: 218-219), con consulta a Xulio Viejo» y que Viejo es «el especialista» consultado: quien propone es el texto de Rasilla et al., con Viejo como consulta (V13). |
| K83 | S4 | P2 | «en Iberia, según Olalde, el aumento de ascendencia estepárica no siempre vino con un cambio de lengua» | — (V (16)) | parcial | Sin llamada ni entrada en I; la frase es la de V y VI y V (16) la respalda («no siempre fueron acompañados de cambios a lenguas indoeuropeas»); el cuerpo dice «un cambio de lengua» (V17). |
| K84 | S158 | P49 | «También cruzan Europa conchas marinas perforadas en NATURPREHISTORIA II, III y V» | — ({40}) | parcial | Cae dentro de la llamada {40} (Arias Rodríguez), que no la respalda. Texto de II (White: conchas marinas perforadas), V (Columbella, cientos de kilómetros) sí; en III las conchas perforadas enlazan yacimientos cantábricos (no «cruzan Europa»); IV (Riparo, casi la mitad perforadas) no se cita (F20). |

### 7.3 · Resueltos desde el 08/12 (42)

| Id | Cómo se resolvió |
|---|---|
| K01 | (1) recoge ahora «el estrés hídrico, debido a cambios en el clima, al que nuestros ancestros se vieron sometidos» |
| K03 | (2) recoge «se acumulan… (zooplancton, moluscos, peces, etc.) a través de la cadena trófica» (p. 184) |
| K04 | (3) recoge «liberadores de energía que pudo ser redirigida hacia el crecimiento del cerebro» (p. 185) |
| K05 | (3) recoge «apoyada nutricionalmente por la explotación de recursos alimenticios de alta calidad» (p. 185) |
| K07 | (4) recoge «Hardy, Alister» (bibliografía) y «algunas características únicas de la humanidad» |
| K08 | texto cambiado: «deja abierto que los medios acuáticos jugaran un papel importante e incluso definitivo» (la litote de la entrada) |
| K09 | (5) recoge «habitan entre Malasia, Sumatra y el archipiélago Riau» y «Jolo… Célebes» |
| K12 | (7) recoge «oasis costeros en la plataforma emergida» |
| K13 | (7) recoge Kudaro «en el Cáucaso» |
| K14 | (7) recoge Gibraltar y «moluscos, peces, aves marinas e incluso mamíferos como focas y delfines» |
| K15 | (7) recoge «para transformarlos en herramientas» (Moscerini) |
| K16 | (8) recoge «gran sequía» y «herramientas de piedra» |
| K21 | (9) recoge «hubieran favorecido algún tipo de comunicación verbal» (expediciones marítimas de H. erectus) |
| K22 | texto cambiado («la de las islas más orientales del Pacífico») y (10) lo recoge entre comillas |
| K23 | (10) recoge «muchos atolones cuyos únicos recursos eran acuáticos» |
| K24 | (10) recoge «Al sur de Chile», «abandonaron el campamento apresuradamente» y el movimiento por la costa del Pacífico |
| K25 | (11) recoge «generarían en el organismo la respuesta de estar alerta… prepararía su cerebro para la acción» |
| K26 | C5 aplicada («sugiere») y (11) lo trae |
| K27 | (11) recoge «probablemente sea la base del surgimiento de la conciencia» y el acoplamiento |
| K28 | (13) recoge «Imaginemos que hace muchas horas que no comemos nada» |
| K31 | (16) recoge «uno de los más importantes conjuntos de arte rupestre Magdaleniense… de la región vasco-cantábrica» |
| K32 | (16) recoge «las exploraciones de 2002 de la Sociedad de Ciencias Aranzadi» |
| K33 | C10 aplicada («deben haber jugado») |
| K35 | (17) recoge «El autor firma como “Doctor en Antropología Social”» |
| K37 | C11 aplicada («excesivas») |
| K38 | C12 aplicada («del apartado “Eco: la cueva también responde”») |
| K41 | (19) recoge «prados o zonas de cultivo» y «en algunos abrigos al aire libre» |
| K43 | (20) recoge «es el sumidero» y «el nombre se ha perpetuado a lo largo de los siglos» |
| K47 | (21) recoge «about 1 to 2 cm in diameter» |
| K48 | (21) recoge «in darkness», «puts on the light when maximum resonance is reached and inspects the walls» y «hum with closed mouth» |
| K49 | (21) recoge «might tell whether there is space ahead» (con «casi a oscuras» el cuerpo es más prudente que la fuente) |
| K56 | C15 aplicada («¿Abrigo del barranco Hondo?») |
| K57 | (26) recoge los nombres completos del pie («57.- Barranco de la Fuente del Cabrerizo (Albarracín)», «82.- … (Aldehuela de Liestos)») |
| K58 | (26) recoge «38.- Los Baños (Ariño)» |
| K59 | (27) recoge «rhinoceros, elephant, ostrich and giraffe» |
| K62 | (28) recoge «hasta el Neolítico», el Bronce y «época romana (Bajo Imperio)» |
| K63 | (29) recoge «in the Peninsula of Oman» |
| K72 | C16 aplicada («moneda documentada») |
| K73 | (41) recoge «Plinio (siglo I, hacia 1.900 AP)» |
| K74 | (41) recoge Dioscórides «recopiló […] los remedios naturales y los venenos» y «utilizados hasta la Edad Media» |
| K77 | (41) recoge «Recientemente, se ha descubierto» (queda la expresión relativa «hace poco», 50.8: F6) |
| K78 | (42) recoge «filtrando diariamente un gran volumen de agua» |

### 7.4 · Las 22 entradas ampliadas el 16/12 frente al cuerpo: ¿chocan? ¿el cuerpo dice más que ellas?

| Entrada | Qué trae de nuevo | Frases del cuerpo que respalda | Choque con el cuerpo | El cuerpo dice más que la entrada |
|---|---|---|---|---|
| (1) | «el estrés hídrico… al que nuestros ancestros se vieron sometidos» | S11 | ninguno | ninguno (K01 resuelto) |
| (2) | «es energéticamente costoso» (p. 183); cadena trófica (p. 184) | S12-S14 | ninguno | S12 «el más caro» (K02) |
| (3) | «liberadores de energía…»; «apoyada nutricionalmente…» (p. 185) | S16-S17 | ninguno | ninguno (K04, K05 resueltos) |
| (4) | «Hardy, Alister»; «algunas características únicas de la humanidad» | S18-S20 | ninguno | S18 «dejaron de mencionar» (K06) |
| (5) | ubicaciones de orang laut y sama-bajau | S22 | ninguno | S23 «primates no humanos» (la entrada dice «antropoideos»; K80) |
| (7) | Oriente Medio; Kudaro; Gibraltar; Moscerini; oasis | S25-S28 | ninguno | S25 «primero… Oriente Medio» y «noroeste» (K10, K11) |
| (8) | gran sequía y herramientas; época seca y extremidades | S31-S32 | ninguno | S32 «piernas largas» (K17) |
| (9) | ergaster consumía…; erectus y la comunicación verbal | S34, S37 | ninguno | S34 «con sus piernas largas… a lo largo del año» (K18) y sin el «Se cree que» de la fuente |
| (10) | Oceanía remota; atolones; Monte Verde; autopista de algas | S39-S41 | ninguno | ninguno (K22-K24 resueltos) |
| (11) | efecto alerta; acoplamiento «probablemente» | S43, S47 | ninguno | S45 «Denton propone» la rana (K81) |
| (13) | «Imaginemos que hace muchas horas…» | S52 | ninguno | ninguno (K28 resuelto) |
| (16) | 1969; «la siguiente década… tres nuevas cavidades»; «Pasaron 20 años»; Aranzadi 2002; Magdaleniense | S63-S65 | ninguno (V1 cerrado) | S62 y S69 «caballos» (K30, K34) |
| (17) | «El autor firma como Doctor en Antropología Social» | S71 | ninguno | S71 «sobre todo las de El Castillo» (K36) |
| (19) | abonos en «prados o zonas de cultivo»; trapos en «algunos abrigos al aire libre» | S82-S83 | ninguno | ninguno (K41 resuelto; el cuerpo quita «algunos») |
| (20) | «el especialista»; «es el sumidero»; «a lo largo de los siglos» | S85-S86 | ninguno | S85 «Xulio Viejo propone» (K82) y «aumentativo» (K42) |
| (21) | «reported in 1983»; «1 to 2 cm»; «in darkness»; «puts on the light»; «hum with closed mouth»; «tell whether there is space ahead» | S89-S94 | **S95**: la entrada atribuye lo excavado por el agua a Galán para Ekain; el cuerpo dice «según Rasilla» y añade «por eso resuenan» (K50, F19) | S89 «sus primeros resultados» (K46) |
| (26) | nombres completos del pie (Albarracín, Aldehuela de Liestos, Ariño) | S117 | ninguno | ninguno (K57, K58 resueltos) |
| (27) | rinoceronte, elefante, avestruz y jirafa | S120 | ninguno | ninguno (K59 resuelto) |
| (28) | «hasta el Neolítico… Bronce… época romana» | S125 | ninguno | S125 «en Huesca» (K61) |
| (29) | «in the Peninsula of Oman» | S127 | ninguno | ninguno (K63 resuelto) |
| (41) | Plinio, siglo I (hacia 1.900 AP); Madoz (hacia 100 AP); cría en los siglos XVIII y XIX; «Recientemente, se ha descubierto» | S161-S164 | **S163**: «Entre 250 y 100 AP» frente a «siglos XVIII y XIX» (250-50 AP) (K75, V9) | S163 «por mar» (K75) |
| (42) | «filtrando diariamente un gran volumen de agua» | S167 | ninguno | ninguno (K78 resuelto) |

**Choques con el cuerpo: 2** (entrada (21) frente a S95; entrada (41) frente a S163). **Lugares donde el cuerpo dice más que la entrada ampliada: 11** (K02, K06, K10, K11, K17, K18, K46, K50, K80, K81, K82). El resto de las citas nuevas cuadra con el cuerpo.

### 7.5 · Aritmética interna

| Comprobación | Resultado |
|---|---|
| 12 barrancos + 5 nombres de agua = 17 ([P37] S116-S117; entrada (26): doce números 4, 5, 12, 14, 26, 51, 57, 62, 64, 66, 67 y 82, y cinco 3, 6, 24, 38 y 43) | cuadra |
| 17 + 1 («¿Abrigo del barranco Hondo?», n.º 46) = 18 | cuadra |
| 85 yacimientos ([P37] S115; entrada (26): «85 números, de Corral de Lafita a Chilos II») | cuadra |
| 100 a 1 × 60 a 1 = 6.000 a 1 ([P31] S93; entrada (21)) | cuadra |
| 4.150 AP = 2200 a. C. ([P49]; entrada (40)); 2.950 AP = 1.000 a. C. ([P40]; entrada (29)); 100 AP = mediados del siglo XIX (Madoz, 1845-1850; entrada (41)); 1.900 AP ≈ siglo I (Plinio; entrada (41)) | cuadran |
| 250 AP = 1700; «siglos XVIII y XIX» (entrada (41)) = 249-50 AP | **no cuadra con «Entre 250 y 100 AP»** (V9) |
| 1,5 m = «metro y medio»; 3½ años = «tres años y medio»; 3500-3000 = «3.500-3.000» | cuadra |
| 70.000 ([P12]) frente a 70.000-60.000 (entrada (9)) | parcial (K19) |
| 1969, «la siguiente década… tres nuevas cavidades» y «Pasaron 20 años» hasta 2002 (entrada (16)) = 1979 + 20 = 1999 (la fuente da 2002) | cuadra con la fuente (≈ 3 años de redondeo de Galán); el cuerpo, «Pasaron veinte años sin hallazgos, y en 2002…», no la contradice. V1 cerrado |
| «85 % de agua en el cerebro» (S10) frente a «AA y DHA ~90 %» (entrada (2)) | la entrada avisa de la contradicción de la fuente; el cuerpo evita la cifra de 90 %: cuadra |
| «entre el 60 y el 65 %» ([P5]) = «60-65 %» (entrada (1)) | cuadra |
| Reznikoff: «80 %», «90 %», «más del 80 %» ([P29]) = entrada (21) | cuadra |
| 420 m y +17 m; 102 m y 25 m; 94 % ([P22]-[P23]) = entrada (16) | cuadra |
| 12.000 AP (Thaïs); 25.000-16.000 (Ishango); 14.600 (Monte Verde); 40.000 años; 800-2.000 y 2.400-4.100 km | cuadran con (34), (35), (10) |

### 7.6 · Numeración de llamadas y entradas

42 llamadas {1} a {42} y 42 entradas (1) a (42): iguales, consecutivas y con la primera aparición de cada llamada en orden de lectura; 0 entradas sin llamada y 0 llamadas sin entrada (la batería: «42 llamadas, 42 entradas, orden correcto»). Llamadas dobles al final del párrafo: {5}{6} ([P9]), {30}{31} ([P41]), {34}{35} ([P44]), {38}{39} ([P47]); una llamada a mitad de párrafo: {14} ([P19], tras la segunda cita). Párrafos con afirmaciones de fuente sin llamada propia (apoyadas en la del párrafo contiguo): [P14], [P18], [P21], [P22], [P25], [P29], [P30], [P32], [P48], más [P2]-[P4] (premisa de la serie; S4 remite a V) y S158 (F20). Cabeceras «Autor: tema: título» en las 42; 21 no son palabra del cuerpo (convención de la serie NAT; 18.7). «Mismo capítulo» sigue a otra obra en (7) (tras (6), de Menéndez Viso, cap. I) y en (14) (tras (13), de la FECYT): C2 y C3; en (18)-(20) y (40) ya se corrigió (C22-C26 del 08/12).

### 7.7 · Referencias internas a otras piezas

- [P23] S68 «Es la captura de ríos de NATURETIMOLOGÍA III»: **sí** (NATURETIMOLOGÍA III, «Captura y presa», define la «captura fluvial»; verificado el 08/12 por búsqueda en `urtz.html`).
- [P25] S74 «con la cuenta de probabilidades del apartado «Eco: la cueva también responde»»: **sí** (el `<h4>` existe en esta pestaña; C12 aplicada).
- [P2] S4 «véase NATURPREHISTORIA V»: **sí** (V lleva la misma frase en el apartado del caso vasco y el respaldo de Olalde et al. 2019 en su entrada (16); VI la repite con su entrada (14)).
- [P49] S158 «NATURPREHISTORIA II, III y V»: II y V sí; III solo en red cantábrica; IV también lleva conchas perforadas (F20).
- [P39] S124 «Dos resúmenes más del mismo seminario»: el seminario (UIMP-Pirineos, Universidad de Zaragoza con ICOMOS-España) solo se nombra en las entradas (28) y (29); no hay antecedente en el cuerpo (informativo).
- [P3] S5 «Las dos primeras partes están medidas»: respaldo en otras pestañas de la serie (K79).

## 8 · Fechas en el cuerpo (a. C., d. C., BP, «siglo» y fechas sin AP)

**Resultado:** en el cuerpo hay **0 «a. C.», 0 «d. C.» y 0 «BP»**; «siglo» aparece ×2 como duración y ninguna como fecha; **AP explícito: 5 casos** (igual que el 08/12). Las citas y los títulos conservan la fecha de su fuente (formato V); las de la glosa («2200 a. C.», «1,000 BC», «25.000 BP», «mediados del siglo XIX») son literales y no se tocan; las dos de la glosa (41) que Luis añadió hoy («hacia 1.900 AP», «hacia 100 AP») ya van en AP.

### 8.1 · AP explícito (formato V): conversión comprobada

| S | [P] | Cuerpo | Fecha de la entrada | Conversión |
|---|---|---|---|---|
| S127 | P40 | «desde unos 2.950 AP hasta nuestros días» | (29) «about 1,000 BC» | 1.000 + 1.950 = 2.950: cuadra |
| S157 | P49 | «hacia 4.150 AP» | (40) «hacia el año 2200 a. C.» | 2.200 + 1.950 = 4.150: cuadra |
| S161 | P50 | «Plinio dijo hacia 1.900 AP» | (41) «Plinio (siglo I, hacia 1.900 AP)» | ≈ 50 d. C.; cuadra con el siglo I (K73 resuelto) |
| S163 | P50 | «Entre 250 y 100 AP se criaron…» | (41) «siglos XVIII y XIX» y «Madoz, 1845-1850, hacia 100 AP» | 100 AP = 1850 cuadra con Madoz; la cría es de los siglos XVIII y XIX (250-50 AP): V9 |
| S163 | P50 | «entre diez mil y un millón al año en España hacia 100 AP» | (41) ídem | cuadra |

### 8.2 · «Hace N años» y «N años» sin la sigla AP (informativo)

| S | [P] | Cuerpo | Entrada |
|---|---|---|---|
| S5 | P3 | «a lo largo de más de treinta mil años» | sin llamada |
| S35 | P12 | «hace unos 70.000 años» | (9) «hace 70.000-60.000 años» (K19) |
| S36 | P12 | «hace unos 50.000 años» | (9) «hace alrededor de 50 000 años» |
| S39 | P13 | «hace solo unos 3.500-3.000 años»; «más de 40.000 años después» | (10) «los últimos 3500-3000 años»; «más de 40 000 años» |
| S41 | P13 | «de hace 14.600 años» | (10) «datado en 14 600 años» |
| S78 | P26 | «de unos 65.000 años» | (18) 64,8, 65,5 y 66,7 ka |
| S125 | P39 | «desde hace unos 25.000 años» | (28) «25.000 BP» |
| S141 | P44 | «de hacia 12.000 años» | (34) «hacia 12.000 AP» |
| S142 | P44 | «de entre 25.000 y 16.000 años» | (35) «c. 25,000 BP and 16,000 BP» |

Son 9 expresiones de escala de milenios (50.8: genérico, no envejece) más la de la premisa. Mezclan «hace N años» y «N años» con el «N AP» de 8.1. Si el formato V pide la sigla AP en todas las fechas, estas pasan a «N AP»; si solo la pide donde hay conversión desde a. C. o desde siglos, quedan como están. No se propone cambio (sin frase de Luis que lo decida).

### 8.3 · Años de edición, de hechos y de estudios (respetados por ser posteriores a 1950 o ediciones/títulos)

| Año | S | Qué es | Estado |
|---|---|---|---|
| 1915 | S103, S123 | libro de Cabré | edición: se respeta |
| 1961 | S131 | libro de Bandi | edición: se respeta |
| 2007 | S52 | unidad didáctica de la FECYT | edición: se respeta |
| 2007 | S120, S123 | inscripción de Twyfelfontein; «la UNESCO lo escribe… en 2007» | hecho; la entrada cita un documento de 2012 (K60, V7) |
| 1940, 1963, 2001 | S137-S138 | Lascaux: descubrimiento, cierre al público, hongos | hechos modernos; sin AP |
| 1969, 2002 | S63, S65 | descubrimiento de Ekain 1; exploraciones | hechos modernos; aritmética cerrada (V1) |
| 1983, 1988 | S89, S98 | Reznikoff comunica resultados; Reznikoff y Dauvois proponen | hechos de investigación; 1983 recogido por (21) sin precisar el resultado (K46, V15) |
| 2012, 2018 | S78 | Pike et al.; Hoffmann et al. | estudios |
| 2018 | S71 | congreso de Esteve Blanch | estudio |
| 2021 | S11 | estudio sobre el agua que gasta el organismo humano (Pontzer et al.) | estudio |

### 8.4 · Décadas

«en los años setenta» (S19, Elaine Morgan) y «desde finales de los años cuarenta» (S138, Lascaux): ancla fija de las pocas décadas (50.8); no llevan AP.

### 8.5 · Expresiones relativas que envejecen (50.8)

«hace poco» (S164: «Una subespecie ibérica descubierta hace poco»; (41) dice «Recientemente, se ha descubierto», sin año); «medio siglo» (S134: «ha causado en medio siglo», que en Bandi es «durante los últimos cincuenta años» hasta 1961); «hoy» ×6 (S1, S35, S81, S131 «hasta hoy», S165, S168), «todavía» (S21), «nuestros días» (S127) y «durante siglos» (S86). Los «hoy» de S165 y S168 llevan ya fecha de redacción en la glosa ((41) y (42); F22); «hace poco» y «medio siglo» piden ancla (año o hecho): F6. Las demás no envejecen o son geológicas («hoy están bajo el mar»).

## 9 · Correcciones propuestas (antes/después)

Las **3 correcciones del lote C** son sustituciones exactas sobre el texto plano. Cada «antes» está copiado literalmente de `/tmp/ur-trabajo/ultra/pieza_I_v16.txt`, aparece **una sola vez** en el archivo (comprobado con un guion) y no toca ninguna llamada {n}; cada «después» no cambia cifras, citas ni nombres (C2 y C3 repiten, en la glosa, el nombre de los autores de la obra ya citada en la entrada (4), igual que C22-C24 del 08/12). Tipo **A** = automatismo (se aplica y se muestra); tipo **O** = orgánica con una sola respuesta verificable. Toda propuesta dice TEXTO o GLOSA (51). **Ninguna contradice el contexto decidido** (formato V; tesis de la serie; las seis atribuciones y la frase de la moneda de hoy; glosa con respaldos). Comprobado sobre una copia (`/tmp/ur-trabajo/ultra16/work_I/pieza_I_v16_corregida.txt`): aplicadas las 3, no hay solapes, el cuerpo queda con frases de 58 palabras como máximo y párrafos de 145 como máximo. **Las piezas ☠ NO TOCAR solo se corrigen con autorización expresa de Luis**; hasta entonces ninguna se ha aplicado. De las 3, **1 es de TEXTO (C1) y 2 de GLOSA (C2, C3)**.

Las cursivas y el rojo de `ur` no figuran en texto plano (las cursivas que faltan van aparte, 9.2). La columna «Cambia» marca en negrita lo que cambia (Regla 42).

### 9.1 · Lote C: sustituciones exactas en texto plano

| Id | TEXTO o GLOSA | Dónde | Norma | Tipo | Antes (literal de `pieza_I_v16.txt`, único en el archivo) | Después | Cambia |
|---|---|---|---|---|---|---|---|
| C1 | TEXTO | [P7] S17 | 63 (concordancia: el sujeto de S16 es plural, «López Martínez y Alonso Llamazares exponen»; la causa es la sustitución de «El capítulo expone» de hoy) | A | `Recoge también que algunos autores suman a la dieta una selección direccional` | `Recogen también que algunos autores suman a la dieta una selección direccional` | **Recoge** → **Recogen** |
| C2 | GLOSA | (7) | 18.3 (fuente buscable: «Mismo capítulo» sigue a la entrada (6), de Menéndez Viso, cap. I, y no a las de López Martínez y Alonso Llamazares; igual que C22-C24 del 08/12) | O | `Costa, ríos y oasis. Mismo capítulo, pp. 186-190:` | `Costa, ríos y oasis. Mismo capítulo de López Martínez y Alonso Llamazares (cap. V), pp. 186-190:` | **capítulo** → **capítulo de López Martínez y Alonso Llamazares (cap. V)** |
| C3 | GLOSA | (14) | 18.3 («Mismo capítulo» sigue a la entrada (13), de la FECYT) | O | `Agua y esperanza. Mismo capítulo, p. 207:` | `Agua y esperanza. Mismo capítulo de López Martínez y Alonso Llamazares (cap. V), p. 207:` | **capítulo** → **capítulo de López Martínez y Alonso Llamazares (cap. V)** |

(Las entradas (2), (3), (5), (8) y (9) también dicen «Mismo capítulo», pero siguen a otra entrada de los mismos autores y no son ambiguas; (41) y (42) siguen a (40) y (41) de Arias Rodríguez. C2 y C3 completan el criterio de C22-C24 y C26 del 08/12, que no vi entonces en (7) y (14): omisión mía, declarada.)

### 9.2 · Marcado en cursiva (Normas 16 y 63.2; requiere HTML, no es texto plano)

Las cursivas M1-M11 del 08/12 están aplicadas en el HTML salvo cinco casos que siguen en redonda (hallados por búsqueda de cada nombre científico fuera de `<em>` en las líneas 4407-4520 de `urtz.html`, solo lectura). Tipo A; el orden en HTML es cursiva en texto plano, entidades, marcado `ur` rojo:

| Id | TEXTO o GLOSA | Dónde | Texto que pasa a cursiva |
|---|---|---|---|
| M12 | GLOSA | (3) | «hasta **Homo sapiens**» |
| M13 | GLOSA | (8) | «anteriores al género **Homo**» |
| M14 | GLOSA | (8) | «primeras especies de **Homo**» (dentro de la cita) |
| M15 | GLOSA | (9) | «dos especies antiguas del género **Homo**» |
| M16 | GLOSA | (42) | «**Dysidea avara** es una esponja» |

Dudoso, sin proponer: «los sapiens» (S35, nombre común de la especie), y «kelp», «springbok», «wadis», «wondjina», «Ungud» y «Mantis» (extranjerismos y nombres míticos sin norma explícita; frontera subjetiva de la 16): O3 y F7; decide Luis.

### 9.3 · Propuestas con una salida clara que no van en el lote C (las decide Luis: tocan una frase suya de hoy o su elección de pronombre)

No son correcciones automáticas; llevan «antes» literal (único en el archivo) y «después» como **posible reescritura**, dentro de su hallazgo (I.5.5). TEXTO salvo indicación.

| Hallazgo | Antes (literal) | Después (posible reescritura) | Cambia |
|---|---|---|---|
| F18 · S25 | `Según ellos, se retiran primero de los Balcanes` | `Según López Martínez y Alonso Llamazares, se retiran primero de los Balcanes` | **ellos** → **López Martínez y Alonso Llamazares** |
| F18 · S30 | `En su lectura, más del 95 %` | `En la lectura de López Martínez y Alonso Llamazares, más del 95 %` | **su** → **la de López Martínez y Alonso Llamazares** |
| F18 · S57 | `Terminan diciendo que los sistemas acuáticos` | `López Martínez y Alonso Llamazares terminan diciendo que los sistemas acuáticos` | **Terminan** → **López Martínez y Alonso Llamazares terminan** |
| F19 · S95 | `Esas cuevas son huecos que el agua excavó, según Rasilla, y por eso resuenan.` | (A) `Esas cuevas son huecos que el agua excavó, según Rasilla.` | **, y por eso resuenan** → (corte) |
| F21 · S1 | `El nombre de la cueva de El Sidrón viene del agua, de la vasija que la recoge, y hoy se oye como un nombre de persona.` | `El nombre de la cueva de El Sidrón remite, según Xulio Viejo, al agua, a la vasija que la recoge, y hoy se oye como un nombre de persona.` | **viene del agua, de** → **remite, según Xulio Viejo, al agua, a** |
| F8 · S4 | `siguen su propio camino: en Iberia` | `siguen su propio camino; en Iberia` | **:** → **;** |
| F20 · S158-S159 | `También cruzan Europa conchas marinas perforadas en NATURPREHISTORIA II, III y V: el mar hecho objeto de intercambio. En Egipto, la tilapia del Nilo y el bagre se tuvieron por símbolos del renacimiento, la vida y la fertilidad, y se relacionaron con la habilidad para dominar el caos{40}.` | (B) `En Egipto, la tilapia del Nilo y el bagre se tuvieron por símbolos del renacimiento, la vida y la fertilidad, y se relacionaron con la habilidad para dominar el caos{40}. También cruzan Europa conchas marinas perforadas en NATURPREHISTORIA II, III y V: el mar hecho objeto de intercambio.` | **orden de las dos frases** (la llamada {40} queda entre ellas) |
| F9 · S123 | `Lo que Cabré anotó en el Bajo Aragón en 1915` | `Lo que Cabré anota en el Bajo Aragón en 1915` | **anotó** → **anota** |


## 10 · Comparación con el informe del 08/12/26

**Matriz (112 filas):** el 08/12: C 47, H 44, N 9, O 7, D 3, no medida 2. Hoy: **C 50, H 41, N 9, O 7, D 3, no medida 2**.

| Movimiento | Filas | Cuántas |
|---|---|---|
| **Mejoran** (H → C) | 15 (VIII bis: C8 aplicada), 34 (C21 aplicada), 62 (30: sin coletilla), 86 (47: «el capítulo» ya no es sujeto) | **4** |
| **Empeoran** (C → H) | 14 (VIII: S95 «y por eso resuenan» sin respaldo; S1 y S84 dan en indicativo la etimología de Viejo, que no se señaló el 08/12) | **1** |
| **Siguen igual de estado** | las otras 107: 46 C, 40 H, 9 N, 7 O, 3 D y 2 no medida | **107** |

De las 107 que siguen igual, 40 siguen en H; en 23 de ellas el hallazgo **cambia de contenido** (16 mejoran y 7 empeoran) y en las otras 17 es el mismo:
- **Mejoran dentro de H** (menos puntos o ninguna de las propuestas de entonces): 3 (C8 aplicada), 11 (79 → 42 puntos), 23 (Reznikoff ya no remite a NATURCIENCIA II), 47 (20 marcas → 5), 49 (C22-C26 aplicadas), 52 (F2 cerrada), 59 («capítulo» ×8 → ×1; «Según el capítulo,» ×3 → 0), 63 (C13 aplicada), 64 y 67 (K27, K47, K48 resueltos), 73, 75 (41,6 → 37,5 %), 89 (K73-K75 resueltos en parte), 101 (`FUENTES.md` con los nombres de pestaña corregidos), 103 (C4, C17, C18, C25 aplicadas), 112 (C2, C4, C6, C7, C14 aplicadas).
- **Empeoran dentro de H:** 44 (F5 + F21: S1 y S84), 74 (aperturas por preposición 24,6 → 26,0 %), 81 (dos puntos 17 → 19; [P2] con racha), 94 (glosa 153 → 174 palabras de media; 5 → 10 entradas de más de 200), 55 (glosa 59 → 62 %), 61 (+ «poljé», «zooplancton», «estepárica»), 104 (F22).
- **Filas O, D y N** sin cambio de estado; **filas no medidas** (78 inventario oro/estaño y 106 Marcador) siguen igual.

**18 análisis:** C 7, H 5, O 5, N 1: **igual**. Dentro de cada fila: sujeto «artículo + sustantivo» 41,6 → 37,5 % (mejora; sigue sobre el p90), gerundios 11,6 → 7,8 por 10.000 (más bajo), esdrújulas finales 5,1 → 9,8 % (nueva marginal), esqueleto repetido 0 → 2,2 %, Delta de Burrows 0,39 → 0,38.

**Lote C y cursivas:** C1-C28 del 08/12: **28 de 28 aplicadas** (verificado). Hoy: **3 correcciones nuevas** (1 de TEXTO, 2 de GLOSA) frente a 28. M1-M11: aplicadas salvo cinco casos sueltos dentro de M3, M4, M5 y M11 (hoy M12-M16).

**Fricciones:** el 08/12, F1-F17 (17); hoy, **22 abiertas**: 16 siguen (F1, F3-F17), 1 se cierra (F2) y 6 son nuevas (F18-F23). **Verificar contra fuente:** el 08/12, V1-V12 (12); hoy, 5 resueltos (V1, V2, V4, V10, V12), 7 siguen (V3 reformulado, V5-V9 y V11) y 5 nuevos (V13-V17): **12**. **Cotejo cuerpo-glosa:** 79 → **42** (48 NO → 13; 31 parciales → 29).

**Hallazgos nuevos que introdujeron los cambios de hoy:**
1. **F18:** tres de las seis sustituciones de «el capítulo» dejan pronombres sin antecedente claro («Según ellos», «En su lectura», «Terminan diciendo»), y un «ellos miden» ya existente cobra relieve (S100).
2. **C1:** concordancia rota por la sustitución: «López Martínez y Alonso Llamazares exponen… Recoge».
3. **F19 / V3 / K50:** «según Rasilla, y por eso resuenan» (S95): atribución nueva que la entrada (21) no recoge y causa sin respaldo.
4. **F20 / K84:** la frase de las conchas perforadas cae dentro del grupo de la llamada {40}; III solo las tiene en red cantábrica e IV no se cita.
5. **K83 / V17 / F8:** la premisa nueva no lleva llamada en I (el respaldo está en V (16)); «cambio de lengua» frente a «cambios a lenguas indoeuropeas»; [P2] queda con dos dos puntos; tensión S4-S7 (6.2).
6. **K80-K82 / V13-V16:** las citas añadidas a (5), (11) y (20) revelan tres atribuciones del cuerpo que no coinciden con la entrada: «primates no humanos» (K80), «Denton propone» (K81, V14), «Xulio Viejo propone» (K82, V13; entrada: Rasilla et al. con su consulta).
7. **Citas de glosa que chocan con el cuerpo:** (41) «siglos XVIII y XIX» frente a «Entre 250 y 100 AP» (V9) y (21) frente a S95.
8. **C2, C3, M12-M16:** omisiones del 08/12 que hoy se ven (los «Mismo capítulo» de (7) y (14) y cinco nombres científicos sin cursiva); se declaran como omisiones mías o de la aplicación de M1-M11.
9. **F21:** S1 y S84 dan en indicativo la etimología de Viejo (existía el 08/12; se apunta hoy porque las citas nuevas de (20) la llaman «conjetural»).

**Lo que mejoró de verdad:** 42 de los 79 puntos del cotejo, las 28 correcciones aplicadas, la litote del simio acuático, la Oceanía remota, V1 (la aritmética de Ekain), el sujeto «artículo + sustantivo» (−4,1 puntos), y el contexto de la lectura de ocho lectores del 16/12 (I = 4,45, α, la mejor de las seis).

## 11 · Recuento final (II.7)

- Matriz: **112 filas**: **C 50, H 41, N 9, O 7 (4, 28, 53, 66, 85, 102, 111), D 3 (57, 92, 105), no medida 2 (78, 106)**.
- 18 análisis: C 7 (1, 4, 8, 13, 14, 17, 18), H 5 (2, 3, 5, 9, 16), O 5 (6, 7, 10, 11, 12), N 1 (15).
- Correcciones del lote C: **3** (1 de TEXTO: C1; 2 de GLOSA: C2, C3; 1 de tipo A y 2 de tipo O); más 5 marcas de cursiva (M12-M16) y 3 orgánicos sin texto plano (O1-O3). Propuestas con «antes» literal fuera del lote C (9.3): 8.
- Fricciones abiertas: **22** (F1, F3-F23; F2 cerrada). Puntos «verificar contra fuente»: **12** (V3, V5-V9, V11, V13-V17).
- **Cotejo cuerpo-glosa: 42 puntos abiertos (13 NO y 29 parciales)**, de 79 el 08/12; aritmética interna: todo cuadra salvo «Entre 250 y 100 AP» frente a «siglos XVIII y XIX» (V9); numeración: 42 llamadas y 42 entradas, en orden, sin huérfanas.
- Fechas: 0 a. C., 0 d. C., 0 BP en el cuerpo; 5 AP explícitas (conversiones comprobadas, salvo 250 AP); 9 «hace N años» sin sigla AP; 17 años modernos (los de edición se respetan); «hace poco» y «medio siglo» piden ancla.
- Los cinco más graves hoy: **F19/K50** (S95), **F18** (pronombres sin antecedente), **V13/K82** (¿quién propone la etimología del Sidrón?), **V9/K75** (la cría de sanguijuelas, siglos XVIII-XIX frente a «250-100 AP»), y **K18** («piernas largas» de ergaster «a lo largo del año»).
- **No medido:** perplejidad; versos accidentales; hipérbaton; Marcador; inventario oro/estaño; ortografía contra el DLE; duplicados exhaustivos frente a todo URTZ; recuento de enumeraciones de 3 o más elementos (fila 69); y todo cotejo de la glosa con el texto de las fuentes (no están los PDF: los 42 puntos del cotejo son «verificar contra fuente»).

## Firmas de Luis (17/12/2026)

- **Filas 6, 7, 10, 11 y 12 de los 18 análisis:** **cumple.** Luis acepta las propuestas del Ultra y deja pendientes para la corrección final todas las fricciones «leves» y «con aviso» que cada lectura anota (y las dos fricciones sin adjetivo, la fila 7 de II y la fila 6 de IV, que quedan en el mismo apartado).
- **Fila 4 (registro):** se adopta «exposición de lecturas de fuentes con una tesis declarada» para NATURPREHISTORIA.
- **Filas 28, 102 y 111 (firmas globales):** cerradas con las cinco filas anteriores.
- **Filas 53, 66 y 85 (solo I y VI donde constan):** aceptadas las propuestas del Ultra y de Claude (jeroglífico de I: «La boca se hace agua, y su sigla es UR», con «Agua dice el nombre de la cueva de El Sidrón» como apoyo; desbordes de los cierres de I ganados salvo la nota sobre «La especie que nació del agua sigue buscando agua cuando mira al cielo», que queda anotada para la corrección final; imágenes de I más fuertes: «la cueva que se creía muerta tenía un río en su karst» y «el eco de una cueva pintada es la forma que el agua dejó al irse»).

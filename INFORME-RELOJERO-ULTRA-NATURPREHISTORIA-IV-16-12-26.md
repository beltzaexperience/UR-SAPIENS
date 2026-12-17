# INFORME · RELOJERO ULTRA · NATURPREHISTORIA · ESTUDIO DEL VIAJE DE LA VIDA IV · matriz de 112 filas (16/12/2026)

**Pieza:** pestaña «IV» («Epigravetiense: la península itálica» · «14.000-12.000: el recambio desde Italia»), `urtz.html` línea 4707 (HEAD `5156108`; la pieza no cambia desde el commit `e39be59`, nota 323), marcas `☠ NO TOCAR!!! (*-tit) (*-red) (*-nor)`. Cuerpo: **4.096 palabras** (batería), **128 frases** (S1-S128, numeración de `medidas_IV_frases.md`), 45 párrafos (la entradilla y 44 más) y 2 `<h4>`; en las referencias, «[P#]» es la línea del cuerpo contando la entradilla y los dos títulos (47 líneas; los títulos son [P2] y [P19]). Glosa: **27 entradas**, 3.488 palabras (media 129), **46 %** del total. **No se ha tocado `urtz.html` ni ningún archivo existente**: solo este informe y archivos de trabajo en `/tmp/ur-trabajo/ultra16/`. El Ultra diagnostica; decide Luis. Segundo paso del Ultra sobre esta pestaña (el primero, el 07/12/2026, se aplicó el 08/12).

## Cabecera honesta (II.3, II.7)

- **Lo que leí entero.** `NORMA-METODO.md`, de la línea 1 a la 1.023 (Partes I a VII; secciones I-XXVII; normas 0 a 63 con 32 bis y 42 bis; matriz VI.1 de **112 filas**; medidas VI.2; 18 análisis de VI.3). `MARCO-ANALISIS-TEXTUAL.md`, de la 1 a la 558. El informe anterior de esta pieza (`…-IV-07-12-26.md`, 569 líneas) y `…-II-16-12-26.md` (443 líneas) como modelo. **Leí solo en parte** el de III de hoy (`…-III-16-12-26.md`: cabecera, hoja, apartado 2, el inicio del apartado 10 y el final). Las notas 314-325 de `NATURA-NOTAS-DE-TRABAJO.md` (los cambios de hoy y las decisiones de Luis). `pieza_IV_v16.txt` entero, cuerpo y glosa, y su HTML de origen (pestaña `data-s="naturprehistoria prehistoria viaje de la vida iv epigravetiense…"`).
- **Qué cambió hoy.** Extraje la pestaña de `urtz.html` en nueve commits (`5233d6a^` … `HEAD`) y comparé frase a frase: (1) poda de la muletilla (commit `5233d6a`): **4 frases** (S37, S62, S88, S126) y un cierre («agua en movimiento» → «con el agua por camino», luego sustituido); (2) frase de UR (commit `fd29b78`, nota 316) y su traslado a la entradilla (`e39be59`, nota 323); (3) siglas (commit `7f02125`, nota 319): cuerpo (LGM, Ostuni1b/Ostuni 1, mtDNA, identificadores de Posth, ANE, BIR, WHG, EHG; DATES explicado) y glosa ((4), (14), (21)). Los commits `b9855ed` y `2e7ddd8` (nota 321-322) no tocan IV.
- **Herramientas.** `ultra-medidas.py` → `medidas_IV.md` (y `medidas_IV_frases.md`); `relojero-ultra-palabras.py` → `palabras_IV.md`; `ultra-18-analisis.py` → `analisis18_IV.md` (spaCy 3.8.18, `es_core_news_md`; hay que pasar «VIAJE DE LA VIDA IV» porque «VIDA IV» también encuentra la NATURETIMOLOGÍA IVα). `verificar-matriz.py`: «todo encabezado tiene fila y toda fila tiene encabezado». **Caché del canon** `/tmp/ur-canon/datos_canon.pkl` (4.555.575 bytes): comprobé con `pickletools` que solo contiene `PROTO`, `FRAME`, `EMPTY_DICT`, `EMPTY_LIST`, `MARK`, `APPEND(S)`, `SETITEMS`, `BINFLOAT`, `BININT1/2`, `SHORT_BINUNICODE`, `MEMOIZE`, `BINGET`, `LONG_BINGET` y `STOP`; ni `GLOBAL`, ni `STACK_GLOBAL`, ni `REDUCE`, ni `BUILD`, ni `NEWOBJ`: pickle de datos puros. La pieza son 4 ventanas de 1.000 palabras (4.204 con títulos): las cifras orientan y no veredictan. Mis recuentos propios (frases, aperturas, dos puntos, ecos, n-gramas de 8 palabras contra el resto de `urtz.html`) están hechos con Python sobre el texto plano y se dicen «recuento mío».
- **Cotejo con fuentes** (`/tmp/pdftxt`). Abrí y cotejé, para lo que cambió hoy y una muestra amplia del resto: Fu 2016, Posth 2023, Rathmann 2024, Gelabert 2026 (Ostuni1b), Breslin 2026, Charlton 2022, Naudinot 2019 y 2016, Fasser (tesis), Bertola et al. 2018 (*Palaeolithic Italy*), Montoya (tesis), Mussi y Zampetti y Tomášková (*Beyond Art*) y Scorrano 2022. **Sin texto en el entorno** (van como «verificar contra fuente», nunca como falso): Bortolini 2021, Mathieson 2018, Aneli 2021 y Villalba-Mouco 2019. Cotejé hechos concretos, no cada entrada línea a línea: lo cotejado figura en el apartado 6.
- **No medí:** perplejidad (no se calcula) y versos accidentales (por diseño de la herramienta); inversiones/hipérbaton (33); frases ancladas y «tras otra con artículo» del corredor (36.8); enumeraciones de 3 o más elementos (solo las de 4 o más); Marcador (Regla 14); ortografía contra el DLE (`dle.rae.es` bloquea las consultas automáticas, nota 318); la frontera del «lector general» (55.12, la hace Luis). **El Baroja-Orwell (recorrido 1) es lectura mía**, no medida del canon.
- **Contexto decidido por Luis, respetado y no discutido:** formato V (todo en afirmativo; sin «lectura mía» ni notas de proceso; fechas en AP salvo citas y títulos; términos definidos en la primera entrada de glosa donde aparecen; una sola frase de UR o de encuadre por pestaña; párrafos de 150 palabras o menos y frases de 58 o menos); la tesis de la serie (hubo contacto entre la Ibérica, la Itálica y el centro de Europa; que UR viajara en él es hipótesis declarada, «intuir sin afirmar»); la poda de «queda abierto / dejan abierto / cada fuente va por su lado»; las siglas a la glosa; la frase de UR en la entradilla y el cierre «El Po, el Adriático y el Ródano son las vías de todo esto.». **Ninguna corrección de este informe los contradice** (las de formato V solo cortan frases que pasan de 58 palabras, el máximo que Luis fijó). De la tesis solo compruebo que cada afirmación factual tiene respaldo y que la hipótesis se llama hipótesis; dónde queda eso, en F1, F2 y V1.
- **Estados:** **C** cumple · **H** hallazgo · **N** no aplica (motivo) · **O** de Luis (lectura preparada) · **D** diferida (cita) · **NM** no medida (II.9; nunca «cumple»). Sin porcentaje de cumplimiento y sin oferta de corrección.

---

## HOJA PARA LUIS (solo lo que decides tú; detalle y «antes/después» en los apartados 7, 8 y 9)

1. **Autorización ☠.** La pieza es NO TOCAR. Las **27 correcciones** del apartado 9 (14 de TEXTO y 13 de GLOSA; ninguna cambia cifras, citas ni nombres) quedan sin aplicar hasta que las autorices. **Las que más pueden chocarte:** **C1-C10** (cortan en dos las 10 frases que pasan de 58 palabras, el máximo del formato V: 61, 59, 59, 60, 59, 62, 62, 62, 64 y 63) y **C11-C14** (restos de la muletilla que la poda de hoy no alcanzó: «dejan abierta», «sigue abierta», «queda abierto», «queda fuera de ese artículo»; extienden tu decisión, no la contradicen; si conservas alguno, se descarta).
2. **Cinco filas de análisis (O), lectura preparada en 3.1.** Marca cada una: ☐ cumple ☐ no cumple ☐ fricción.
   - **6 Semántico:** «recambio» con dos sentidos (Věstonice→Villabruna en Italia, hace unos 17.000-13.000 años; Magdaleniense→Villabruna en el oeste, hace unos 14.000); «Villabruna» con cuatro (individuo, yacimiento, clúster, ascendencia); «fuente»/«fuentes» (autor, reservorio, «Otra fuente… apunta»). Propuesta: **fricción** (declarar el sentido en el primer uso).
   - **7 Temático:** tema = el recambio del oeste de Europa hacia 14.000 años venido de Italia; subtemas = genomas de Italia, piedras (sílex y puntas) y arte comparado. Apartados de 1.435 y 2.626 palabras (razón 1,83). Propuesta: **cumple**; los apartados son tuyos (F13).
   - **10 Pragmático:** sin imperativos ni segunda persona; sin permiso ni disculpa; presupone Isturitz, el Fournol y un haplogrupo (F10). Propuesta: **cumple** en 0, 30 y XXV.
   - **11 Discurso:** 17 voces académicas con nombre y atribución; ninguna voz de poder; el libro firma sin marca cuatro lecturas propias (F4). Propuesta: **cumple con aviso**.
   - **12 Intención:** informar (qué dice cada fuente) y argumentar una sola idea, declarada en la entradilla; cierra con el dato del transecto sin genomas, no con consigna. Propuesta: **cumple**.
3. **Los cambios de hoy, resultado.** **Poda:** las cuatro reescrituras (S37, S62, S88, S126) son fieles a su fuente; **quedan 4 restos** en la misma familia (C11-C14). **Siglas:** del cuerpo salieron bien y las definiciones de ANE, WHG, EHG, DATES e identificadores de Ostuni y Posth están donde dijiste; pero **LGM** (usada en (4) y (24)), **FIR** (usada en (12), (22) y (27)) e **IBD** (en (14)) **no se definen en ninguna entrada**, y **BIR** se usa en (12) antes de definirse en (14) (C15-C17). **Frase de UR en la entradilla:** la pestaña tiene ahora **dos frases de UR o de encuadre** («Con ella pudieron llegar palabras, no solo ADN», S2, y «Esta fase es la que más interesa a UR», S46) frente a la una que pide el formato V (F1); «Con ella» tiene dos antecedentes posibles, «gente» e «Italia» (F2); y «Entonces cambió el paisaje» (S3) quedó separada de su «Hacia 14.000 años» por esa frase y por un título (F3). La hipótesis se marca solo con el modal «pudieron» (32, caso 3), sin la palabra «hipótesis» que sí usan II y VI. **Cierre:** «El Po, el Adriático y el Ródano son las vías de todo esto» no lo dice ninguna fuente abierta tal cual (V1) y repite el molde del cierre de V (F8).
4. **Fricciones con más de una salida (apartado 8.2, F1-F14):** F1 dos frases de UR · F2 «Con ella» · F3 «Entonces cambió el paisaje» · F4 cuatro lecturas del libro sin marca (S31, S44, S122, S124) más S128 · F5 «X y su equipo + verbo» ×8 y «secuenciaron» ×4 · F6 la idea «el sílex y los genomas miden cosas distintas» dicha tres veces · F7 recapitulaciones [P46] y S95 · F8 cierre como el de V · F9 glosa: cabeceras «Autor: tema», 46 % · F10 términos sin definir (rama U/I2/C, «basal», interestadial, Tardiglaciar) y Aziliense definido tras su primer uso · F11 aperturas por preposición 21,1 % y dos frases que abren con «Y» · F12 personificaciones de los datos (46, tipo O) · F13 partir en dos o no · F14 claridad menor (S9 «Pertenece», S20 «Goyet», S73 el paréntesis, S99 «ajusta mal», S122 «corredor del Protoauriñaciense»).
5. **Verificar contra fuente antes de decidir (apartado 8.3, V1-V7):** **V1** el cierre S128 · **V2** Bortolini 2021 (S11-S18), sin texto · **V3** Mathieson 2018 (S99-S101, S109), sin texto · **V4** Aneli 2021 y Villalba-Mouco 2019 (S103, S110-S116), sin texto · **V5** tres detalles de Charlton (S58, S60, S61) no localizados · **V6** Montoya S34 («íbice, león y bisonte», «más de quinientas conchas») · **V7** S8 «con toda probabilidad» frente a «most likely her son».
6. **Lo demás lo resuelve Claude (Norma 61)** cuando autorices la pieza.

---
## 1 · La matriz (112 filas, ninguna falta)

Recuento hoy: **cumple 59, hallazgo 26, no aplica 13, de Luis 6, diferida 3, no medida 5** (suma 112). La columna «Estado» da el del 07/12 → el de hoy (una sola letra en negrita = sin cambio). Las filas H llevan los códigos de los apartados 8 y 9: **C** = corrección lista, **F** = fricción, **V** = verificar contra fuente.

| Fila | Cubre | Norma o sección | Tipo | Estado (07/12 → hoy) | Nota |
|---|---|---|---|---|---|
| 1 | I.1 | Aplicación total, sin excepción silenciosa (Fundacional) | X | **C** | Ninguna norma saltada en silencio; lo que no aplica lleva motivo. El contexto decidido de hoy (formato V, poda, siglas a la glosa, frase de UR a la entradilla) se respeta y no se propone deshacerlo. |
| 2 | I.2 | Quién corrige qué: las cuatro vías y las concesiones | X, S | **C** | Cada hallazgo lleva su vía: C1-C27 (A u O, con antes y después), F1-F14 (fricción), V1-V7 (verificar contra fuente). Nada aplicado (☠). |
| 3 | I.3 | Norma Cero Absoluta: UR no mendiga legitimidad | L, S | **C** | Ninguna frase pide permiso ni justifica a UR. «Con ella pudieron llegar palabras, no solo ADN» (S2) y «Esta fase es la que más interesa a UR» (S46) son dos frases de UR o de encuadre: F1. |
| 4 | I.4 | Narrativa y ensayo | L, O | **O** | Registro de la pieza (`(*-red)`) sin fijar por Luis en lo leído. Lectura preparada: estudio expositivo de fuentes con una hipótesis de UR rotulada por modal (S2). De él dependen las filas 70 y 81. |
| 5 | I.5 | Disciplina del informe | X | **C** | Ocho puntos: comprobación previa (fila 16), norma+cita+gravedad+alcance, frases cruzadas, categorías, TEXTO/GLOSA, sin % ni oferta, intervención local. |
| 6 | I.6 | Ciclo de trabajo de una pieza | X | **C** | Ultra completo (cinco recorridos, 112 filas, 18 análisis); nada aplicado; no se relanza. |
| 7 | I.7 | Textos y materiales de Luis: su redacción se aplica tal cual; lo que pega o comenta es material de trabajo; paréntesis con «o»; sin refinamientos no pedidos | X | **C** | No consta qué frases son redacción de Luis; no se toca ninguna. Los cambios de hoy se respetan (apartado 6). Los errores de dato se señalan una vez (V1-V7). |
| 8 | II.1; II.2; II.3; II.4; II.5; II.6; II.7; II.8; II.9 | El Relojero Ultra: alcance, lanzamiento, recorridos, reglas, informe y revisión externa | X | **C** | `NORMA-METODO.md` leído entero (1.023 líneas), `MARCO-ANALISIS-TEXTUAL.md` entero (558); `verificar-matriz.py`: «todo encabezado tiene fila y toda fila tiene encabezado». Falso positivo de la batería: «orden ROTO» de llamadas (81 llamadas, 27 entradas, primeras apariciones 1-27 en orden). |
| 9 | I–IV | Definición del género; tesis, narrativa y crónica material | L, O | **C** | Tesis deducible desde la entradilla: el oeste de Europa cambió de gente hacia 14.000 años y las fuentes genéticas más recientes señalan Italia; microhistoria documentada; la materia (genomas, sílex, puntas) es argumentativa. |
| 10 | V y VII | Doble fondo (material, simbólica, política) e ilusionismo hídrico | L, O | H → **O** | Capa material dominante; capa simbólica ahora en S2 («palabras») y S46 («UR»); política ausente. 07/12: H por falta de simbólica y política; hoy pasa a lectura de Luis (convención de II: tipo L, O). |
| 11 | VI | Núcleo filosófico; mostrar no es afirmar | L | **H** | Afirmar lleva fuente: **S128** «El Po, el Adriático y el Ródano son las vías de todo esto» no la dice ninguna fuente abierta tal cual (V1); datos del cuerpo que la entrada llamada no recoge (C18, C21-C25; resto en V2-V4). Resueltos desde el 07/12: S90-S92 (O-01), S1 («las fuentes genéticas más recientes») y S120 («en gran parte formado», O-17). |
| 12 | X–XI | Constitutivos estéticos | L, O | H → **N** | Pieza de estudio de fuentes: sin collage ni mensaje político explícito por diseño (como II). 07/12: H por ausencia de UR, ahora tratada en fila 16. |
| 13 | XII | Núcleo del método: fonema, 'T', intuición | L, O | **C** | S2: la afirmación de UR (palabras en el contacto) va con modal «pudieron» (32, caso 3: la incertidumbre es del contenido); sin justificación defensiva. Que no use la palabra «hipótesis» (a diferencia de II y VI) va en F1. |
| 14 | VIII | Parientes y diferencias (Sebald, Blue Humanities, psicogeografía) | L | **H** | Cada hipótesis lleva estatus salvo cuatro inferencias del libro que el formato V deja sin marca: S31 («cuando el ADN muestra… el sílex deja de cruzar la llanura»), S44 («esa Italia acabó enviando gente al oeste»), S122 (Arene Candide / corredor del Ródano), S124 («su llegada y no su origen»): F4. 07/12: cinco, con marca «mía» desigual (F-07). |
| 15 | VIII bis | UR símbolo declarado una sola vez | L | **C** | 0 coletillas etimológicas. |
| 16 | VIII ter | Activación de UR: condición de pertenencia al libro | L | H → **C** | UR se activa en la entradilla (S2, «palabras») y en S46 («interesa a UR»); ya no solo el fonema en rojo (07/12 H, F-02). Lectores 5/8: «UR solo en la última línea» (nota 318): resuelto en la forma por la nota 323. |
| 17 | VIII quater | Protagonistas: UR frente a URbe y la 'T' | L | **C** | UR en S46; URbe y la «T»: 0; ninguno se presenta ni es comodín. |
| 18 | XIV | Topónimos UR como anclas, no como paradas | L | **C** | «Liguria» entra como ancla (S122) con su aclaración en (26); sin etimología. |
| 19 | XV | Epistemología de la intuición: UR antes de la palabra | L | **N** | Pieza de estudio de fuentes; no practica el método de la intuición. |
| 20 | XVI | Sistema radical (cuatro etapas, conclusión y esperanza radicales) | L, O | **N** | Sin sistema radical en la pieza. |
| 21 | XVII | Etimología radical y toponimia como cartografía | L, O | **N** | Sin etimología ni toponimia como cartografía; los lugares son de las fuentes. |
| 22 | IX y XIII | Clasificación del género y tabla de correspondencias (solo en el archivo) | N | **N** | Sin reglas. |
| 23 | XVIII–XX y XXVI | Construcción del libro: reglas operativas (contraste con todo URTZ, calavera, mesa de mezclas, tamaño sobre prosa limpia, etiquetas Q, escala, verificación al mover) | X, N | **C** | Calavera respetada (pieza no reabierta); `<details>` sin mover. Contraste con el resto de URTZ **medido** con n-gramas de 8 palabras: 451 de 8.043 palabras (5,6 %) coinciden con otras pestañas, casi todo en la glosa (definiciones y encabezados repetidos por diseño, «cada pieza se sostiene sola») y en el cierre «son las vías de todo esto» (F8). El 07/12 estaba «no medido». |
| 24 | XXI | Método Danubio | N | **H** | Cuerpo 4.096 palabras (p90 2.730) y dos apartados con título propio (1.435 y 2.626 palabras); partir es de Luis (F13); ningún número es incumplimiento. 07/12: 4.265. |
| 25 | XXII | Menos palabras, más acción, menos sintaxis defensiva | L, A | H → **C** | «no X, sino Y»: 0. Antítesis residuales que pasan: «no solo ADN» (S2, aditiva), «más que por el oriental» (S55, de Posth), «y no su origen» (S124, lleva el dato). Resueltos: «y no un calendario» (O-09) y «y no un solo camino» (O-01). |
| 26 | XXIII | Cadenas recurrentes: la enumeración como muletilla | M, L | **H** | Mini-resumen S9 resuelto; queda la lista de S80 («de piedras, de objetos y de genomas»: «piedras» y «objetos» se solapan; prueba de mesa) y el párrafo [P46], que recapitula [P20]-[P21] y [P6] (F7). Enumeraciones de 4 o más: 8 (herramienta), datos distintos. |
| 27 | XXV | Prohibida la justificación narrativa | L, S | H → **C** | 0 «como cuenta el apartado siguiente», 0 «de la pestaña VI», 0 «ninguna fuente leída». «Esta fase es la que más interesa a UR» (S46) es encuadre, no justificación de método (F1). |
| 28 | XXVII | Marco de análisis y Pase final: seis pasos, corredor, alarmas, línea base | M, L, O, D (parcial) | **O** | Pase de 18 análisis hecho (apartado 3); las cinco filas de lectura esperan la firma de Luis. |
| 29 | 0 | Las normas se saltan si el salto se defiende mejor | X | **C** | Ninguna excepción propuesta; las fricciones se apuntan. |
| 30 | 0 (los números son del taller) | Los números no son el motivo que se le da a Luis | X, S | **C** | Los motivos son los de la norma; las cifras se citan como instrumento. |
| 31 | 1 | El descarte «no X, sino Y» (credo absoluto) | M, A | H → **C** | 0 «no X, sino Y» (herramienta y lectura). S41 «ya no se puede oponer… aunque la cronología no esté firme» es una concesión de Mussi y Zampetti, no un descarte previo a una afirmación. 07/12: «no deciden… aunque juzgan» (S26) desaparece con la reescritura. |
| 32 | 1 (camuflaje) | Antítesis afirmativa y periodo largo héroe/villano reflejo | L | **C** | Sin imagen central enfrentada a una categoría negativa. |
| 33 | 2 | Verbos en presente de indicativo | L | H → **C** | Autores y voces de investigación en presente («escriben», «dicen», «formula»); hechos únicos con fecha en pasado («secuenciaron», «volvieron», «comparó»). Desaparecen los pasados que archivan voces del 07/12 (S36, S47, S102). Presente 81,4 % (corredor de UR 55,6-96,6). |
| 34 | 3 | «Aquí» y «aparece» | M, A | **H** | Cuerpo: 0 «aquí» y 0 «aparece» (07/12: 4, ya «surge/surgen»). Glosa: «aparecen» en dos paráfrasis, (17) y (20), que el cuerpo (S71, S90) ya dice «surgen»: C26-C27. |
| 35 | 4 | Saturación de la «y» | M | **H** | 29 de 128 frases con 3 o más «y» (22,7 %; 07/12: 31 de 118, 26 %): listas de datos y «entre X y Y»; informativo. |
| 36 | 5 | Andamios de entrada | M | **C** | 0 andamios de entrada. |
| 37 | 6 | El principio activo: el amor por estandarte | O | **C** | Sin soberbia, chovinismo ni paraciencia. |
| 38 | 7 | Arquitectura sántrica | L, O | **N** | Estudio de fuentes, no capítulo con Actos. |
| 39 | 8 | La ley del típex | L, O | **N** | Sin borrado institucional. |
| 40 | 9 | Carpintería del aparato crítico | L | **H** | Erudición en el cuerpo: 339 nombres propios (83 por mil; mediana del libro 30), 107 cifras y 6 años (07/12: 354, 120 y 13). Los años que quedan son argumento (2004, 1997 ×2, 2016 ×2) o ancla (2026). F5. |
| 41 | 10 | Gerundio de posterioridad | M, L | **C** | 0 gerundios tras coma (herramienta); «enviando» y «pasando» son de manera; 7,3 por 10.000 (umbral 25). |
| 42 | 11 | Honestidad epistémica | L | **C** | Límites declarados: «Está medido que…», «admite dos lecturas», «dejan un hueco de genomas». |
| 43 | 12 | Crítica de la homonimia | L | **C** | Sin parentescos entre palabras; la coincidencia geográfica de S122 se limita («los autores del genoma se quedan en el noroeste de Italia»). |
| 44 | 13 | Los tres registros (hecho, especulación, dadá) | L, O | **H** | S2 va con modal; S122, S124 y S128 afirman lecturas del libro sin registro marcado (F4); S128 sin respaldo directo (V1). |
| 45 | 14 | Contra la moralina | L, O | **C** | Sin moralina. |
| 46 | 15 | Marcado de UR | M | **C** | Cuerpo 102 `ur` y glosa 91, **0 sin marcar**; `<span>` equilibrados; la «T»: 0 (herramienta). |
| 47 | 16 | Cursivas | L, A | **H** | Extranjerismo sin cursiva «chert» en la glosa (19) (C19); el título de revista *Human Genetics* en (25) sin cursiva (C20). Resto de cursivas de la glosa correctas (27 entradas, `et al.`, revistas, *Beyond Art*, *Patella vulgata*). |
| 48 | 17 | El bloque «A la mesa» | N, F | **N** | Ninguna pieza de URS lleva «A la mesa». |
| 49 | 18 | La glosa: forma, propósito y endurecimiento | A, M | **H** | 27 entradas; 81 llamadas (27 números distintos, primera aparición 1-27 en orden, sin huérfanas); siglas LGM, FIR e IBD sin definir y BIR definida después de su primer uso (C15-C17); 27/27 cabeceras «Autor: tema», no la palabra del cuerpo (F9); datos del cuerpo que la entrada no recoge (C18, C21-C25). |
| 50 | 19 | Contra el buen salvaje | L | **C** | Sin buen salvaje. |
| 51 | 20 | La economía por defecto y el espantapájaros | L, A | H → **C** | Sin espantapájaros: «y no un calendario» y «y no un solo camino» (07/12) ya no están; «y no su origen» (S124) lleva el dato. |
| 52 | 21 | La ideología de la sencillez | L | **C** | Sin palabra-solución repetida sin variar en el sentido de la 21; ecos menores en F6. |
| 53 | 22 | La excepción del jeroglífico | O | **C** | 0 jeroglíficos elegidos. |
| 54 | 23 | La glosa como termómetro | M | **H** | 27 entradas (referencia 10-15; alarma, no condena). |
| 55 | 24 | Los tres números del capítulo sano (referencia, no veredicto) | M | **H** | Informativo: cuerpo 4.096 palabras; glosa 3.488 palabras, **46 %** del total (07/12: 3.329, 43,8 %: +159 palabras por las definiciones de siglas y los identificadores); 27 entradas de 129 palabras de media. La 24 prohíbe presentarlo como incumplimiento. |
| 56 | 25 | El respirador como anzuelo; test ancla o respiradero | M, L, O | **C** | 2 `<h4>` con giro real (Italia; el recambio); razón entre apartados 1,83. |
| 57 | 25 (seis preguntas, párrafos y secciones) | Párrafos y secciones por contenido | L, O, D | **D** | Norma 25, punto 5: no se funden ni parten secciones hasta la revisión final. |
| 58 | 26 | El párrafo como unidad | M, L | H → **C** | Media 91 palabras por párrafo (07/12: 203; referencia 60-120); máximo 137; ninguno pasa de 150 (formato V); párrafos de 25 palabras o menos: 0 de 45. |
| 59 | 27 | El aburrimiento como alarma: tres capas, tic dentro de la pieza, todo el texto | M, O | **H** | F6: la idea «el sílex y los genomas miden cosas distintas» se dice tres veces (S32, S80, S88) y el cierre «son las vías de todo esto» repite el de V (F8); 6 aperturas «X y su equipo + verbo» (F3); cierres «límite de la fuente» menos que el 07/12 (S43, S80, S89, S116). |
| 60 | 28 | Los tres tiempos del agua | A, L, O | H → **C** | Pase P/S hecho: hechos únicos con fecha en pasado («cambió», «volvieron», «se extendió»); presentes de estado vigente. 07/12: O-06 resuelto. |
| 61 | 29 | La ley de la escasez y presentación de un término nuevo | L | **H** | Siglas fuera del cuerpo (ANE, BIR, WHG, EHG, LGM, mtDNA, identificadores); DATES explicado en la frase. Quedan sin traducir en la frase ni definir en la glosa: rama U, I2 y C, «basal», interestadial, Tardiglaciar, Dryas reciente (la entrada (17) la define tras su primer uso), Aziliense (definido en (17), primera aparición en (9)). F10. |
| 62 | 30 | UR no se justifica, se declara | L, A | **C** | Ninguna fórmula de descarte etimológico. |
| 63 | 31 | Párrafos terminales de resumen | A, M | **H** | S9 (07/12) resuelto. [P46] (S123-S125) abre recapitulando [P20], [P21] y [P6] y añade un solo dato nuevo (S125: pulsos de 23.000 y 19.200 años). F7. |
| 64 | 32; 32 bis | El «podría» bajo sospecha y la cobertura repetida | M, L | **H** | 12 coberturas (07/12: 14), todas atribuidas a la fuente o con argumento; «quizá» ×3, «probablemente» ×3 (S54, S108, S123: voces de Breslin, Scorrano y la propia frase). Residuos de la muletilla «abierto/queda fuera»: C11-C14. |
| 65 | 33 | La síncopa sintáctica y sus adendas (alargar, punto y coma, «quien/alguien», tandas de ritmo) | M, O | H → **NM** | >40 palabras: 37 de 128 (28,9 %; 07/12: 44 de 118, 37 %); >60: 6; ≤8: 11 (8,6 %); punto y coma 20 (4,9 por mil); «quien/alguien»: 0. No medidas: inversiones (hipérbaton). |
| 66 | 34 | La vía libre del desborde | O | **N** | Sin desborde; no hace falta. |
| 67 | 35 | La mirada del zahorí | L, S | **H** | Nada se inventa que yo sepa (cotejado contra 11 fuentes, apartado 6); el cuerpo sigue llevando el andamiaje (339 nombres, 107 cifras) y la glosa el muro de citas (F5). |
| 68 | 36 | Baroja-Orwell: pasada previa de corrido | L | H → **C** | Recorrido 1 hecho (apartado 5). Resueltos: siglas, frases de 90-106 palabras, doble cautela, S92 falsa. Quedan F1-F4, F7 y F8. 07/12: H. |
| 69 | 36.7 | Enumeraciones y cadenas simétricas | M, A | **H** | Enumeraciones de 4 o más: 8 (herramienta), de datos distintos. Falla la prueba de mesa S80 («de piedras, de objetos y de genomas»). Las de 3 o más no se midieron de nuevo (07/12: 17, 14 %). |
| 70 | 36.8 | Perfil medido (ritmo, artículo, abstracción, enumeración) | M | C → **NM** | Medido: desviación 16,5 (alarma < 9,8); >40 palabras 28,9 %; artículo inicial 24 %; abstractos 2,6 por 100 (p90 2,9); enumeración 8 de 4+. No medidas: frases ancladas y «tras otra con artículo» del corredor. Registro por confirmar (fila 4). |
| 71 | 36.9 | Plantillas de la anterioridad y «Quien X decide Y» (detección) | M, A | **C** | Anterioridad: 1 (S120 «ya estaba en gran parte formado antes de dispersarse»: cronología documentada, tesis de Posth). «Quien X decide Y»: 0. |
| 72 | 37 | La Tabla Margarita | X | **C** | Sin crítica externa pendiente en lo recibido; las objeciones de los lectores (nota 314, 318) ya pasaron por la Tabla Margarita. |
| 73 | 38 | La muleta de apertura y la frase-consigna | M, A | **H** | «X y su equipo + verbo» abre 6 frases (S12, S19, S47, S51, S57, S105; + S67 «y sus colegas», S110 «y su equipo») y «secuenciaron» ×4 (F3). Artículo inicial 24 %; «En» 11 (9 %); efecto Massiel: 0. S1/S3 («Hacia 14.000… cambió» / «Entonces cambió») ya no son consecutivas. |
| 74 | 38.1 bis | La apertura con artículo | M, A | **H** | Aperturas por preposición 27 de 128 (21,1 %; salvaguarda ≤ 20 %); esqueleto repetido 0,0 % (alarma 8 %); artículo 24,2 %. F11. |
| 75 | 38.1 ter | Continuidad del sujeto | M, A | **C** | Sujeto «artículo + sustantivo» 24,2 % (07/12: 22,6 %; alarma 35 %); omitido 21,7 %. |
| 76 | 38.2 bis | El aforismo doble de cierre | L, M | **C** | 0 pares de aforismos dobles («Dos ramas, de dos reservorios.» es una sola frase breve tras una larga: 26). |
| 77 | 39 | La frontera del marcapáginas | M | **H** | Razón entre apartados 1,83 (2.626 / 1.435); la herramienta da 75,0 con la entradilla como tramo (sin sentido). Alarma < 2,5 informativa; fricción para Luis (F13). |
| 78 | 40 | El oro y el estaño: inventario de lo descartado | L, X | **C** | Lo retirado consta en `NATURA-RETIRADOS-07-12-26.md`; los cambios de hoy son reescrituras y movimientos, sin datos descartados. |
| 79 | 41 | Cinco guías del autoanálisis sintáctico de Luis | M, L | **H** | 5 frases con 3 o más «que» (herramienta); «mientras»: 0; preguntas retóricas: 0. Informativo. |
| 80 | 42 | La densidad de pulido | M | H → **C** | Antítesis «X, no Y»: 3 como máximo (S2, S55, S124) y de otro tipo; por debajo del patrón (3 o más con el mismo molde). 07/12: 5. |
| 81 | 42 bis | Los dos puntos | M, A | **H** | 20 dos puntos (4,9 por mil; 07/12: 25, 5,9) y 9 de cláusula + cláusula (2,2 por mil; 07/12: 12). Salta o no según el registro (fila 4). Muestra de los 20 en el apartado 7.1: ninguna racha que sustituir; se quedan todos. |
| 82 | 43 | El subtítulo interno (molde único) | M | **C** | 2 `<h4>` con la forma fija; 0 `<div>` rojos. |
| 83 | 44 | Los guiones del permafrost | N, M | **N** | Sin palabras partidas por guion. |
| 84 | 45 | Marvin Gaye y The Clash | N, L, O | **C** | Las frases finales solo las escribe quien conoce el expediente (el transecto sin genomas entre 15.400 y 13.100 años). |
| 85 | 46 | Las imágenes poéticas; extirpación de palabrería; sustitución por el dato | L, A, O | **O** | Personificaciones de los datos: «da el eslabón» (S7), «las piedras… cuentan un viaje» (S23), «cuentan cosas distintas» (S32), «La arqueología francesa da su propio balance» (S66), «las piedras dicen cambio gradual» (S74), «Otra fuente… apunta» (S81), «Una fuente más mira desde el sur» (S104). ¿Fuerza descomunal o tipo repetido? Decide Luis (F12). Salió «agua en movimiento». |
| 86 | 47 | Los protagonistas son el sujeto de las frases | M, A | H → **C** | «El método DATES fecha ese recambio» (07/12) ya tiene a Breslin y su equipo de sujeto. Informativo: S79 «Esta lectura difiere…» y S108 «La lectura coincide…» (actor nombrado en la frase anterior). |
| 87 | 48 | Las correcciones no rebajan la densidad mitopoética | S | **C** | Cada propuesta conserva su carga (escalón 2). |
| 88 | 49 | «Memoria»: sentido declarado, ancla y registro | M | **C** | 0 usos de «memoria». |
| 89 | 50 | Cifras generalizadas en el cuerpo | M, A | **H** | 107 cifras y 6 años; fechas de hechos con «hace N años», AP y «cal AP»; relativas que envejecían («ahora», «por ahora») resueltas; «desde 2026» es ancla. F5. |
| 90 | 51 | Informes a Luis: texto o glosa en cada cambio | X | **C** | Toda propuesta dice TEXTO o GLOSA. |
| 91 | 52 | La glosa no explica el arte | L | **C** | Ninguna entrada explica el arte; (9) y (10) citan lo que dicen las fuentes. |
| 92 | 53 | La narración se adecúa a la estantería | A, D | **D** | Norma 53, «Ejecución diferida»: puntos 3 a 5 hasta la revisión final. |
| 93 | 54 | «Cuerpo»: sujeto concreto por defecto, alarma y excepciones naturales | M | **C** | 0 usos de «cuerpo». |
| 94 | 55 | La glosa telegráfica de dos niveles | A, L | H → **N** | La forma telegráfica no rige en NATURA (Luis, 03/12/26, nota 258 ter; criterio de II y III). Informativo: 27 entradas, media 129 palabras. El 07/12 se midió contra 30-40 palabras. |
| 95 | 55 (punto 12) | Prueba del lector general: nombres no populares identificados | L | H → **N** | Ídem (55.12 es el nivel 1 de la forma telegráfica). Informativo: sin identificar en cuerpo ni glosa Isturitz, Fournol, Loschbour, Paglicci, Goyet, Kostenki, Mal’ta, Villalba-Mouco, Tomášková, Vado all’Arancio, Grotta Polesini, Levanzo, Protoauriñaciense. |
| 96 | 56 | Pegada política: cifras, años, términos y nombres | M, A | **H** | Inventario (apartado 8): 9 años de edición, apellidos de equipo (S103), «figura 1» y siglas ya fuera; quedan los de argumento (F5). |
| 97 | 57 | El estaño se juzga por el texto | L | **H** | Estaño de hecho: 4 fuentes sin texto en el entorno (Bortolini, Mathieson, Aneli, Villalba-Mouco: V2-V4) y los datos del cuerpo sin respaldo en su entrada (C18, C21-C25). |
| 98 | 58 | Etimología Insurgente | N | **N** | No es Etimología Insurgente. |
| 99 | 59 | Plantilla de la anterioridad | M, A | **C** | 1 molde (S120), cronología documentada; 0 en apertura, cierre y título. |
| 100 | 60 | Plantilla del reparto de poder «Quien X decide Y» | M, A | **C** | 0. |
| 101 | 61 | Redacción final: reparto de trabajo, fuentes y glosa a cargo de Claude | A, L, X | C → **NM** | Cotejo con `/tmp/pdftxt` hecho para lo que cambió hoy y una muestra amplia (apartado 6); **no comprobables aquí**: Bortolini 2021, Mathieson 2018, Aneli 2021 y Villalba-Mouco 2019 (V2-V4). 07/12: C. |
| 102 | 62 | El Relojero Ultra (Norma 62; véase la Parte II) | L, S, M, O | **O** | Los cinco recorridos y las 112 filas, hechos; firma pendiente de las cinco filas de análisis (6, 7, 10, 11, 12). |
| 103 | IV.1 | Léxico y grafías fijas (continente ibérico, Gipuzkoa, Urhāy, UR-Sapiens, guiones, 'T' en títulos) | M, L | H → **C** | «península ibérica» (S14) ya es «continente ibérico» (S15); «península itálica» y «península» en citas literales, exentas. |
| 104 | IV.2 | Forma fija (glosas con datos vivos, notas de proceso, marcas, anexos de la contraportada, criterio de cierre del estaño) | L, X | **C** | Sin notas de proceso en la glosa («el artículo no menciona Isturitz» describe la fuente); marcas ☠ NO TOCAR!!! (*-tit) (*-red) (*-nor); sin datos vivos; sin «traducción mía». |
| 105 | IV.3 | Escala de lectura y metas de nota (α, β, ω) | X, D | **D** | IV.3 y II.3: la lectura de ocho lectores va después del Ultra; la ronda R5 del 16/12 dio IV 3,93 α (nota 314). El Ultra no puntúa. |
| 106 | Regla 14 | Marcador al día | A | N → **NM** | Marcador no cotejado (las notas 319-325 dan los totales). 07/12: N. |
| 107 | Regla 38 | Guardar y publicar | X | **C** | Este informe no publica nada ni toca el HTML. |
| 108 | Regla 39 | Leyenda de marcas | X | **C** | Marcas sin cambios y sin marcas nuevas. |
| 109 | Regla 42 | Antes y después con lo que cambia en negrita | X | **C** | Antes y después con lo que cambia en negrita. |
| 110 | Regla 43 | Procedimiento de mejora final | X | **C** | Ultra completo, con la Norma leída entera. |
| 111 | XXVII (los 18 análisis) | Los 18 análisis de la sección XXVII (véase VI.3) | M, L, O | **O** | Los 18 análisis: 12 medidos con el caché del canon; cinco filas de lectura esperan la firma de Luis. |
| 112 | 63 | Ortografía estricta: la norma académica y solo las excepciones registradas | L, A, X | H → **NM** | Lectura palabra por palabra sin errata nueva (Bølling–Allerød con raya, Mal’ta con apóstrofo curvo, «Goyet Q-2» uniforme, «Laborien» uniforme, «continente ibérico»); no medida contra el DLE (`dle.rae.es` bloquea las consultas automáticas, nota 318) ni contra la Ortografía 2010. 07/12: H. |

## 2 · Recuento de la matriz y comparación con el 07/12

**Hoy:** cumple 59 · hallazgo 26 · no aplica 13 · de Luis 6 · diferida 3 · no medida 5 (suma 112).
**07/12:** cumple 49 · hallazgo 44 · no aplica 11 · de Luis 5 · diferida 3 · no medida 0 (suma 112; lo no medido iba dentro de las notas).

- **Mejoran 12 filas** (H → C): **16** (VIII ter: UR se activa en la entradilla y en S46, no solo el fonema), **25** (no «y no un calendario» ni «y no un solo camino»), **27** (0 «como cuenta el apartado siguiente», 0 «de la pestaña VI», 0 «ninguna fuente leída»), **31** (0 «no X, aunque Y»), **33** (sin pasados que archivan voces), **51** (sin espantapájaros), **58** (media 91 palabras por párrafo, máximo 137; 07/12: 203), **60** (hechos únicos fechados en pasado), **68** (Baroja-Orwell: siglas, frases de 90-106 palabras y S92 falsa, resueltos), **80** (antítesis de 5 a 3 como máximo y de otro tipo), **86** (el actor de DATES de sujeto), **103** («continente ibérico»).
- **Empeoran 0 filas por el texto** (C → H): ninguna cambia de estado hacia peor.
- **Cambian por criterio, no por el texto, 9 filas:** **10** H → O y **12** H → N (convención de II: tipo L, O; pieza de estudio); **65** H → NM (la 33 queda medida salvo el hipérbaton, que no se mide); **70** C → NM, **101** C → NM y **106** N → NM (el 07/12 las dio por cumplidas sin medir frases ancladas, ni cotejar fuentes que no estaban, ni cotejar el Marcador: hoy se dicen «no medida»); **94** y **95** H → N (la forma telegráfica no rige en NATURA, Luis 03/12/26, nota 258 ter); **112** H → NM (sin errata nueva por lectura, pero sin DLE).
- **Siguen igual 91 filas** (las 26 H de hoy ya eran H el 07/12; la fila 34 sigue en H porque el cuerpo ya no dice «aparece» pero dos paráfrasis de la glosa sí; las filas 47 y 49 siguen en H con hallazgos de glosa nuevos).
- **Dentro de las filas que no cambian de estado, mejoran con cifras:** fila 40 (nombres 354 → 339, cifras 120 → 107, años de edición 13 → 6), 35 («y»: 26 % → 22,7 %), 54/55 sin cambio de entradas, 64 (coberturas 14 → 12), 81 (dos puntos 25 → 20, 5,9 → 4,9 por mil; cláusula + cláusula 12 → 9), 77 (razón entre apartados 1,80 → 1,83, igual), 65 (>40 palabras 37 % → 28,9 %; >60: 15 → 6).
- **Empeoran con cifras:** fila 55 (**glosa 43,8 % → 46 %**: 3.329 → 3.488 palabras, +159, por las definiciones de siglas y los identificadores de Ostuni y Posth; media por entrada 122 → 129); fila 75 (sujeto «artículo + sustantivo» 22,6 % → 24,2 %, dentro de la alarma de 35 %; sujeto omitido 19,6 → 21,7 %: mejora); fila 73 («X y su equipo + verbo» ya existía el 07/12 sin contar; hoy 8 aperturas: F5).

**Hallazgos nuevos que introducen los cambios de hoy** (detalle en el apartado 6):
1. **Siglas sin definir en la glosa:** LGM (en (4) y (24)), FIR (en (12), (22), (27)), IBD (en (14)); y BIR se usa en (12) antes de definirse en (14): C15-C17.
2. **Dos frases de UR o de encuadre** en la pestaña (S2 y S46) frente a «una sola»: F1; «Con ella» con dos antecedentes (F2); «Entonces cambió el paisaje» (S3) ya sin su «Hacia 14.000 años» a la vista (F3).
3. **El cierre «El Po, el Adriático y el Ródano son las vías de todo esto»**, ahora sin el dato que lo precedía, es una afirmación sin fuente directa (V1) y repite el molde del cierre de V (F8).
4. **Restos de la poda:** S28, S74, S115 y S65 (C11-C14); «deja la duración en el aire» (S126) y «quedan por cuadrar» (S80) son de la familia pero llevan una idea (F6).
5. **Ambigüedades por quitar los identificadores:** «Pertenece al clúster Věstonice» (S9) sin el sujeto «Ostuni1b», y «Goyet» sin su código frente a «Goyet Q-2» (S20, S58): F14.
6. **Cosas que no vienen de hoy y se detectan ahora:** el corte de frases de formato V no estaba hecho en 10 casos (C1-C10); la glosa conserva dos «aparecen» que el cuerpo ya dice «surgen» (C26-C27); y cinco datos del cuerpo que su entrada no recoge y que las fuentes abiertas sí respaldan (C21-C25).
7. **Mejoras de hoy que confirmo:** «agua en movimiento» fuera; los ocho siglas y el identificador de Posth, definidos donde dijiste; DATES explicado en la frase (coincide con Breslin: «ancestral block sizes … DATES»); el «Entonces» deja de ser S1+S2 consecutivas (la plantilla «Hacia 14.000 años… cambió / cambia» del 07/12 desaparece).

**Resueltos desde el 07/12 (comprobado en el texto):** O-01 (S90-S92), O-02 en gran parte (S58 «al menos unos 600 años» ✓ Charlton; S118 y S125 cuadran con (22), (27) y (12)), O-04, O-05 (queda «había entonces», S38, que es imperfecto de estado pasado), O-06, O-07, O-08, O-09, O-10, O-11 (años de edición fuera del cuerpo), O-12, O-13, O-14 (grafías unificadas; quedan «chert» y la cursiva de *Human Genetics* en la glosa: C19-C20), O-15, O-16, O-17, O-18, O-19; F-01 en parte (S1 «las fuentes genéticas más recientes»), F-12, F-13 (S34 ya no dice «Ródano como límite»), F-18 («apunta al mismo origen»), F-21 en parte. **Persisten:** O-03 en parte (C18, C21-C25 y V2-V6), F-04, F-05, F-08/F-09 (ahora F6, F7), F-11, F-14 (Iberia en [P35]-[P37]: ahora [P37] es de Iberia y [P35] va «hacia el este»), F-15 (F13), F-16 (20 dos puntos), F-17 (F12), F-19.

## 3 · Los 18 análisis (VI.3, recorrido 5)

Medidos con `ultra-18-analisis.py` sobre el caché del canon (corredor = Baroja y Orwell, 270 ventanas; 4 ventanas de la pieza, 4.204 palabras). Delta de Burrows al perfil medio de UR: **0,66** (aviso en 0,7; 07/12: 0,66; mediana de las piezas 0,52; p90 0,66). Alarmas del marco: **3 de 17** (verbos ↓, pronombres ↓, gerundios ↓), las mismas del 07/12; **esqueleto repetido 0,0 %** (alarma 8 %). Obras más cercanas: *Aurora roja* 0,83, *Zalacaín* 0,83, *Homenaje* 0,88 (la «obra más cercana» no informa).

| N.º | Análisis | Tipo | 07/12 → hoy | Medida o nota |
|---|---|---|---|---|
| 1 | Fonético y fonológico | M parcial | H → **H** | sílabas por frase 59,7 (p90 53,2 ↑; 07/12: 66,7); desviación 30,9 (dentro; 07/12 38,1 ↑); aguda 14,4 %, esdrújula 5,8 %, rima asonante 3,0 %, aliteración 4,6: dentro. Versos accidentales: **no medida** |
| 2 | Morfológico | M | H → **H** | verbos 9,1 por 100 (p10 13,5 ↓); adverbios 3,3 (p10 3,3); preposiciones 20,0 (p90 17,9 ↑); pronombres 4,0 ↓; coordinantes 5,3; nombres propios 10,0 (p90 7,2 ↑); presente 81,4 % (corredor de UR 55,6-96,6: dentro; el del canon, en pasado: fuera); tercera persona 99,4 % |
| 3 | Sintáctico | M | H → **H** | árbol 5,6 (p90 5,0 ↑), distancia de dependencia 3,0 (↑), pasivas 1,2 por mil ↓, gerundios 7,3 por 10.000 (p10 24,4 ↓); sujeto «artículo + sustantivo» 24,2 % (**dentro**; p90 35,1); omitido 21,7 % (dentro); verbos finitos por frase 2,6 y subordinadas 1,3 (dentro) |
| 4 | Léxico | M | H → **H** | densidad léxica 48,2 % (dentro); MATTR bajo p10; hápax 67,0 % (p10 72,2 ↓: repite palabras); repetición a 50 palabras 18,8 % (p90 19,4); abstractos 2,6 por 100 (p90 2,9): dentro |
| 5 | Textualidad | M parcial | H → **H** | solape con la frase anterior 4,0 % (p90 3,4 ↑); frases sin palabra común con la anterior 43,3 % (p10 59,4 ↓); demostrativos 11,5 por mil (p90 10,6 ↑): cohesión por repetición del nombre. Coherencia lógica: lectura |
| 6 | Semántico | L (O) | O → **O** | lectura preparada en 3.1 |
| 7 | Temático | L (O) | O → **O** | lectura preparada en 3.1 |
| 8 | Estructural y estilístico | M parcial | C → **C** | paréntesis 9,8 por 10.000, rayas 12,2, preguntas 0, exclamaciones 0, anáfora de apertura 5,6 % (p90 7,3): dentro |
| 9 | Legibilidad y complejidad | M | H → **H** | Fernández Huerta 87,1 (p90 86,4 ↑); INFLESZ 55,2 (dentro; banda «normal» en el límite con «algo difícil»; 07/12: 52,3); sílabas por palabra 1,9; palabras de 4 o más sílabas 11,4 % |
| 10 | Pragmático | L (O) | O → **O** | lectura preparada; imperativos 2,4 por 10.000, segunda persona 0,3 %: dentro |
| 11 | Discurso | L (O) | O → **O** | ídem |
| 12 | Intención | L (O) | O → **O** | ídem |
| 13 | Narratológico | M parcial | C → **C** | tercera persona 99,4 %, primera 0,3 %, sujeto nombre propio 25,8 % (dentro); sin diálogo; narrador impersonal |
| 14 | Estilometría | M | C → **C** | Delta 0,66 (< 0,7) |
| 15 | Sentimiento | — | N → **N** | no se aplica (léxico de polaridad no disponible; la urgencia se mide con indicadores formales: frases ≤ 8 palabras 8,6 %, en el p10 del canon) |
| 16 | Entidades (NER) | M | H → **H** | entidades 9,3 por 100 (p90 7,4 ↑); lugares 6,1 (p90 2,0 ↑); cifras 2,8 por 100 (p90 0,5 ↑); frases con entidad o cifra 92,2 % (p90 83,3 ↑): pieza de datos (F5, decisión de método de Luis, nota 319) |
| 17 | Sinteticidad | M parcial | C → **C** | ráfaga: coeficiente de variación 0,5 y salto 0,6, dentro; 4-gramas repetidos 1,8 %, dentro (p90 1,9). Perplejidad: **no medida** |
| 18 | Plantillas | M | C → **C** | esqueleto repetido **0,0 %** (alarma 8 %); aperturas de dos palabras repetidas 2,3 % (p90 8,2) |

Recuento de los 18: **C 5** (8, 13, 14, 17, 18), **H 7** (1, 2, 3, 4, 5, 9, 16), **O 5** (6, 7, 10, 11, 12), **N 1** (15); igual que el 07/12. Lectura del conjunto: **no es el estilo nominal del libro** (sujeto «artículo + sustantivo» dentro del corredor, esqueleto 0 %); es el de una pieza de datos. El corte de frases largas hizo bajar la desviación de las sílabas y la media (66,7 → 59,7 sílabas por frase) sin tocar las frases cortas. Ninguna cifra autoriza una corrección que baje la carga (48).

### 3.1 · Lecturas preparadas de las cinco filas de Luis (II.5)

Tesis fijas de contraste: el epígrafe «Tras cualquier cobardía se esconde el miedo a pensar» y el primer párrafo de la Introducción (el euskera como caja negra, la cosmogonía paleolingüística y su usurpación sistémica). La pieza no las contradice: cierra en una laguna («Posth pide los de entre 15.000 y 14.000 años para entender la dinámica exacta», S127) y abre con la tesis de la serie: el contacto, y su hipótesis de que con la gente «pudieron llegar palabras» (S2).

**Fila 6 · Semántico.** Frase o tramo que decide la fila: «el clúster Věstonice gravetiense se ve reemplazado por el Villabruna epigravetiense» (S6) y «Es lo que Posth formula a escala europea: desde hace al menos 14.000 años, un recambio casi completo» (S50). «Recambio» nombra dos cosas: Věstonice → Villabruna en Italia (S6, S11; hace unos 17.000-13.000 años) y Magdaleniense → Villabruna en el oeste (S50, S126; desde hace al menos 14.000 años). «Villabruna» nombra cuatro: el individuo (S35, «el yacimiento del genoma»), el yacimiento (S35), el clúster (S4) y la ascendencia (S62). «Fuente» nombra al autor («Otra fuente… apunta», S81; «Una fuente más», S104), un componente genético («una sola fuente», S58; «modelo de cuatro fuentes», S107) y un reservorio («otro reservorio genético», S97). «Ascendencia» ×23 con «linaje» ×10 y «componente» ×6 para lo mismo. «Memoria»: 0. «UR» (S46) y «palabras» (S2): un solo sentido. **Propuesta: fricción** (declarar «recambio» una vez con su hecho: quién, cuándo, dónde).

**Fila 7 · Temático.** Tema principal: el recambio genético del oeste de Europa hacia 14.000 años, venido de Italia. Subtemas: (1) los genomas de Italia ([P3]-[P10]) y su llegada al oeste ([P20]-[P22], [P43]-[P46]); (2) el sílex y las puntas ([P11]-[P13], [P29]-[P34]); (3) el arte comparado ([P14]-[P18]). Contra los títulos: «Epigravetiense: la península itálica» (1.435 palabras) lleva los genomas de Italia, el sílex del Po y el arte; «14.000-12.000: el recambio desde Italia» (2.626) lleva el recambio en el oeste, Gran Bretaña, la arqueología francesa, las puntas y otra vez los genomas de Italia ([P37]-[P47]). Deriva: [P35]-[P37] mezclan el este (Mathieson) con Iberia. Razón entre apartados 1,83. **Propuesta: cumple**; fricción F13 (los apartados y su orden son de Luis).

**Fila 10 · Pragmático.** Sin frases que pidan permiso o se justifiquen: desaparecen «lectura mía», «cotejo mío», «ninguna fuente leída», «como cuenta el apartado siguiente». Imperativos 2,4 por 10.000, segunda persona 0,3 % (etiquetado: no los encuentro). Presupone que el lector sabe qué es Isturitz (S10, S65, nunca identificado en la pieza), el Fournol («Fournol 85», S119), un haplogrupo (definido en (4)) y un clúster (definido en (1)). **Propuesta: cumple** en 0, 30 y XXV; el presupuesto es F10.

**Fila 11 · Discurso.** Voz: casi todo es voz de fuentes con nombre (Fu, Posth, Rathmann, Bortolini, Bertola-Fontana-Visentin, Montoya, Mussi y Zampetti, Tomášková, Breslin, Charlton, Naudinot, Fasser, Mathieson, Villalba-Mouco, Scorrano, Aneli); sin nombre quedan «los autores» ×16 (con el actor en la frase o la glosa) y «varios autores italianos» (S34). Sin vocabulario cargado ni atribución de poder sin fuente. Cuatro lecturas del libro sin marca (S31, S44, S122, S124) y un cierre (S128): F4. **Propuesta: cumple con aviso.**

**Fila 12 · Intención.** Dominante: informar con cautela qué dice cada fuente y argumentar una sola lectura (el recambio vino de Italia); secundaria: proponer la hipótesis de las palabras (S2). Coherente con un registro de estudio expositivo; cierra con dato y laguna (S127), y la frase de cierre S128 es la del libro. **Propuesta: cumple.**

## 4 · `ur` en rojo, la 'T' y concordancia de palabras (recorrido 3)

**`ur` en rojo (i):** cuerpo 102 (101 `ur` y 1 `UR`), glosa 91; **0 sin marcar**; `<span>` equilibrados; la 'T': 0 sin comillas rectas simples (herramienta). 07/12: 107 y 88 (el cambio es de texto, no de marcado).

**Concordancia (ii)**, `palabras_IV.md` y recuentos míos. Cambios desde el 07/12 entre paréntesis.

| Palabra o molde | Casos | Dónde | Sentencia |
|---|---|---|---|
| años / hacia / hace | 57 / 24 / 21 (60 / 25 / 20) | fechas | idioma de datación; absuelto |
| «X y su equipo / sus colegas + verbo» | 8 aperturas (S12, S19, S47, S51, S57, S67, S105, S110) | | plantilla de apertura (38): F5; «secuenciaron» ×4 (S12, S47, S57, S105) |
| ascendencia / linaje / componente | 23 / 10 / 6 | | concepto; sinonimia (fila 6) |
| recambio | 11 | S5, S11, S22, S50, S51, S60, S74, S102, S117, S126 | concepto con dos sentidos (fila 6) |
| «mismo / misma» | 12 + 4 | S23, S34, S35, S36, S45, S48, S55, S64, S74, S76, S81, S94, S96, S105, S122 | eco de enlace; absuelto; S34-S36 repiten «el mismo abrigo», «lo mismo», «el mismo proyecto» en tres frases seguidas (menor) |
| dicen / escriben / leen / proponen | 5 / 5 / 3 / 3 | atribución | absuelta (voz de la fuente) |
| hipótesis / pregunta | 4 / 5 | S43, S62, S73, S89 / S37, S38, S62, S74, S87 | las «preguntas» son la sustitución de «queda abierto»: S37, S62 |
| «abierto/abierta» | 1 + 3 (S28, S74, S115; «abierta a los Balcanes», S112, es literal) | | muletilla residual: C11-C13 |
| «queda/quedan» | 3 + 3 (S15, S65, S115; S5, S80, S122) | | S65 y S115 en C13-C14; S5 es cita; S80 y S122 llevan idea |
| «dos puntos» seguidos | S76-S77-S78 (tres frases) | [P29]-[P30] | S76 enumera, S77 aporta dato, S78 anuncia una cita: se quedan (7.1) |
| 14.000 / 14.200 | 13 y 4 | | concepto central |
| aparece / aquí | 0 (07/12: 4) | | resuelto |
| alguien / a veces / quien | 0 / 0 / 0 | | — |
| cuerpo / memoria / agua / lengua / euskera | 0 / 0 / 0 / 0 / 0 | | «palabras» ×1 (S2); «UR» ×1 (S46) |
| Goyet / Goyet Q-2 | 1 sin código (S20) y 6 «Goyet Q-2» (S58, S64, S107, S119, S120 ×2) | | misma palabra para dos individuos (Q116-1 en S20 y Q-2 en el resto): F14 |
| Bølling–Allerød | 5 con raya (07/12: 5 + 1 con guion) | | resuelto |
| Mal’ta, Laborien, Goyet Q-2 | una sola grafía | | resuelto |

Términos propios contra el glosario y la 49: «UR» en mayúscula 1 vez (S46) y 101 `ur`/`Ur` en rojo dentro de palabra; ninguna variante; sin Urhāy ni Gipuzkoa. Ortografía, concordancia y tipografía (iv): 0 espacios dobles, 0 comillas rectas dobles, `«»` y `()` equilibrados (herramienta); sin errata nueva por lectura. Nombres propios, cifras y fechas contra la glosa (v): ver apartado 6 y C18, C21-C25.

## 5 · Baroja-Orwell, de corrido (recorrido 1; lectura mía, no medida del canon)

Leída entera de corrido (entradilla, dos apartados, cierre) antes de cualquier otra norma, con la comprobación previa VIII ter, la Norma Cero y el registro de estudio expositivo.

**Comprobación previa (VIII ter).** UR se activa: «Con ella pudieron llegar palabras, no solo ADN» (S2, la hipótesis de la serie, con modal) y «Esta fase es la que más interesa a UR» (S46, encuadre). **Mejora respecto del 07/12**, cuando el cuerpo no nombraba UR y solo el fonema en rojo y «interesa al libro» ocupaban el lugar. Norma Cero: ninguna frase pide permiso ni explica qué es UR. La frase de la entradilla es la tesis de la serie dicha una vez; la hipótesis queda marcada por «pudieron» (32, caso 3) y no por la palabra «hipótesis».

**Qué hace bien (cristal de ventana).** Frases con actor y dato verificable («Breslin y su equipo secuenciaron a una niña enterrada en Roc de Cave…», «Fasser… comparó las armaduras de piedra… de seis yacimientos»); límites de la fuente dichos con claridad («Está medido que…», «admite dos lecturas», «dejan un hueco de genomas»); la imagen material de S26 («cazadores que cruzaban la llanura del Po con las armas hechas»); casi sin gerundios; «cuerpo», «memoria» y las siglas a cero; el cierre con dato y laguna (S127); sin consigna.

**Qué ensucia el cristal.** (1) Frases largas: 37 de 128 pasan de 40 palabras (28,9 %; 07/12: 37 %), 10 de 58 (C1-C10). (2) «X y su equipo + verbo» abre 8 frases y «secuenciaron» 4 (F5). (3) La idea «el sílex y los genomas miden cosas distintas» tres veces (S32, S80, S88) y la dirección «de este a oeste / de Italia hacia el oeste» otras dos (S88, S95): F6. (4) Cuatro lecturas del libro sin marca (F4). (5) Personificaciones de los datos (F12). (6) El cierre S128 llega sin dato, como la consigna que la 38 describe («son las vías de todo esto» podría cerrar V con otro sustantivo: de hecho lo cierra, F8). (7) Una de cada cinco frases abre con preposición (21,1 %) y dos abren con «Y» (S64, S115): F11.

**Trampas de la 36.** Cara 1 (cristal sucio): sin «constelación» ni «matriz»; las siglas, que eran el cristal sucio del 07/12, ya no están en el cuerpo. Cara 2 (voz activa a toda costa): no se detecta; la pasiva «Está medido que…» se queda donde la fuente no da agente.

**Cierre.** S128, trece palabras, sin solemnidad: «El Po, el Adriático y el Ródano son las vías de todo esto.» Un tendero cerrando la persiana, pero sin dato propio en la frase (los datos están en los párrafos anteriores) y con un «todo esto» que agrupa tres rutas que las fuentes dan por separado (V1, F8).

## 6 · Los cambios de hoy, uno por uno (comprobación del encargo)

Diferencia exacta entre la pestaña antes de la ronda de lectores (`5233d6a^`) y la de hoy (`HEAD`), por frases, contra las fuentes de `/tmp/pdftxt` cuando las hay.

| N.º | Cambio | Qué dice la fuente | Veredicto |
|---|---|---|---|
| 1 | **Poda de «queda abierto / cada fuente va por su lado»** (commit `5233d6a`, nota 314): S37 «el contacto y su dirección **son otra pregunta**»; S62 «dicen que **es una pregunta**»; S88 «cada fuente **mide lo suyo**»; S126 «Cómo fue el encuentro **admite dos lecturas**» | S37: Montoya, «prudente» al generalizar, sin dirección (entrada (9) ✓). S62: Charlton, la ruta del linaje Villabruna «sigue sin estar clara» (entrada (15) ✓). S88: Fasser mide puntas y Breslin genomas ✓. S126: Posth y Breslin no distinguen migrantes de población local que decayó (entradas (12), (13) ✓) | **Las cuatro reescrituras son afirmativas, fieles y sin muletilla.** La poda no llegó a otras cuatro frases de la misma familia: S28 «dejan abierta la elección», S74 «la pregunta sigue abierta», S115 «lo que queda abierto» y S65 «queda fuera de ese artículo» (nota 314 incluye «queda fuera de las fuentes»): **C11-C14**. «deja la duración en el aire» (S126) y «quedan por cuadrar» (S80) llevan una idea (F6) |
| 2 | **Frase de UR** (commits `fd29b78` y `e39be59`, notas 316 y 323): «Con ella pudieron llegar palabras, no solo ADN.» (S2, entradilla; antes, en el cierre: «Lo que llegó de Italia al oeste de Europa pudo traer palabras, no solo ADN.») | Es la tesis de la serie (nota 316), no un dato: el respaldo factual es la afirmación de S1 («las fuentes genéticas más recientes señalan Italia o sus cercanías»), que sí lo dicen Breslin («originating in or near the Italian Peninsula»), Posth («Italian peninsula… entry point», «Oberkassel ancestry… closer to Arene Candide 16») y Scorrano («Italian genetic cluster… key role») ✓ | **La hipótesis queda marcada por el modal «pudieron» (32, caso 3), no por la palabra «hipótesis»** (II y VI la dicen), y «no solo ADN» es aditivo, no un «no X, sino Y» (1). Observaciones: «Con ella» admite dos antecedentes, «gente» e «Italia» (F2); con S46 son **dos frases de UR o de encuadre** (F1); S3 «Entonces cambió el paisaje» queda separada de «Hacia 14.000 años» por esta frase y por un título (F3) |
| 3 | **Cierre** «El Po, el Adriático y el Ródano son las vías de todo esto.» (S128; antes: «…, agua en movimiento», luego «…, con el agua por camino») | Bertola (el Po: «cruzando la llanura del Po»), Bortolini (el Adriático, sin texto aquí), Naudinot y Montoya (el Ródano como «cruce de circulación»); pero Breslin dice que la ruta del pulso de 14.200 años fue «probablemente encaminada al norte de los Alpes» y Posth «el lado occidental de los Alpes» | **Dato tomado de varias fuentes y dicho como un solo hecho**; ninguna fuente abierta llama «vías de todo esto» a las tres. Es el cierre decidido: V1 y F8 (repite el molde del cierre de V, «Los valles, los ríos y el mar son las vías de todo esto») |
| 4 | **Siglas fuera del cuerpo** (commit `7f02125`, nota 319): ver la tabla siguiente | Breslin: «Balko-Italian refugium (BIR)», «Franco-Iberian refugium (FIR)… sometimes referred to as GoyetQ-2 ancestry», «identity-by-descent (IBD)», «DATES… ancestral block sizes»; Gelabert: «Ostuni1b… most likely her son», haplogrupo C «common for pre-LGM individuals»; Posth: «Paglicci 12, Goyet Q116-1, Kostenki 14, Mal’ta 1» | Cuerpo limpio y legible; la glosa define lo que dijiste **salvo tres siglas** (C15-C17) |
| 5 | **DATES explicado en la frase** (S51): «el método DATES, que fecha una mezcla por el tamaño de los bloques de cada ascendencia» | Breslin: «An analysis based on ancestral block sizes in each genome using the software DATES estimates that this FIR–BIR admixture was recent» ✓ | Fiel. Eco menor «fechan… fecha» en la misma frase |

**Tabla de siglas** (lo que pediste comprobar):

| Sigla o identificador quitado del cuerpo | Cómo queda en el cuerpo | Dónde se define | Veredicto |
|---|---|---|---|
| LGM | «último máximo glaciar» (S6, S8) | **en ninguna entrada**; se usa en (4) «común antes del LGM» y en (24) «durante el LGM» | **H: C15** |
| Ostuni1b / Ostuni 1 | «el feto de Ostuni», «la mujer de Ostuni» (S8) | (4): «los individuos se nombran Ostuni 1 (la mujer) y Ostuni1b (el feto)» ✓ | C (la cabecera de (4) sigue «Ostuni1b y su madre»: F9) |
| mtDNA | «linaje materno» (S12) | (5): «mtDNA es el ADN mitocondrial, de línea materna» ✓ | C |
| Identificadores de la lista de Posth (Paglicci 12, Goyet Q116-1, Kostenki 14, Mal’ta 1) | «Paglicci, Goyet, Kostenki, Mal’ta o Věstonice» (S20) | (6) ✓ | C; «Goyet» sin código frente a «Goyet Q-2» (S58 y siguientes): F14 |
| ANE | «ascendencia del norte de Eurasia» (S97) | (14): «ANE la de los Antiguos Euroasiáticos del Norte» ✓ | C |
| BIR | «ascendencia balcano-itálica» | (14) ✓; **pero se usa antes, en (12)** («ascendencia predominantemente BIR…») | **H: C16** |
| WHG, EHG | «cazadores-recolectores occidentales… orientales» (S99) | (21) ✓ (primer uso en la glosa, tras su cabecera) | C |
| DATES | explicado en la frase (S51) | (14) ✓ | C |
| FIR (no estaba en el cuerpo; sí en (12), (22), (27)) | «franco-ibérico» (S48) | **en ninguna entrada** | **H: C16** |
| IBD (no estaba en el cuerpo; sí en (14)) | «redes de ADN compartido» (S97) | **en ninguna entrada** | **H: C17** |

### 6.1 · Cotejo cuerpo-glosa y glosa-fuente (muestra; no se da por falso nada)

Verificado **sí** (literal o con la misma cifra) contra el texto de la fuente: Fu 2016 (clúster Villabruna: «13 post-Ice Age individuals from 14,000-7,000 years ago»; componente «related to present-day Near Easterners» tras «~14,000 years ago»); Posth 2023 («Epigravettian culture (24-12 ka, from the Italian peninsula to the southeastern European Plain across the Balkans)»; «northeastern Italy as the possible entry point»; «75% Arene Candide 16 and 25% Goyet Q-2 (or 90 % … 10 % Fournol 85)»; «western side of the Alpine region»; «almost complete genetic replacement of the Magdalenian-associated gene pool»; «considerable technological continuity»); Rathmann 2024 («Věstonice cluster by … Villabruna cluster (~17 to 13 ka)»); Gelabert 2026 (Ostuni1b 27.810-27.430 cal AP, haplogrupo M compartido con Isturitz, Y haplogrupo C «common for pre-LGM individuals», «most likely her son»); Breslin 2026 (Roc de Cave 13.320-12.840, «predominantly BIR ancestry with a minor FIR component», «third, temporally distinct, pulse of BIR… around 14.2 kyr bp», «originating in or near the Italian Peninsula», «probably routed north of the Alps», Oberkassel y Bichon, «around 13–63 %» de FIR en Iberia, Lalinde 15.550-15.170 y Hohle Fels, pulsos de 23 y 19,2 kyr, «massive expansion»); Charlton 2022 (15.070-14.610 y 13.770-13.390, «at least 600 years», 84,6 % / 15,4 %, «between the Channel River and the Palaeo-Elbe», «These hypotheses are difficult to test»; Isturitz no aparece); Naudinot 2019 («trois grandes inflexions», «une trentaine d’années», «sept séries», Ardèche y *Patella vulgata*, «frontière culturelle stricte… vallée du Rhône», «first half of the GS1»); Naudinot 2016 («convergence phenomenon», «essential to… identify the common driving forces»); Fasser («Epigravettianization», Chalosse-Grain de mil-Bergeracois y Aude a más de 100 km de Troubat, «difficult to be supported, even if it is the most likely», «important social network»); Bertola et al. 2018 (260 km, «more than 20 years», 14,5 kyr, «alternative hypothesis… different groups… harder to be envisaged»); Montoya (22-24 años, 13190 ± 90 BP, Settecannelle 12.700-12.050 BP); Mussi y Zampetti («reindeer, mammoths, saiga antelopes… did not live in this southern region»); Scorrano 2022 (15.322-14.432 cal BP, U5b2b, «Italian genetic cluster which likely played a key role»).

**Con matiz (V):** véase el apartado 8.3.

## 7 · Línea por línea (recorrido 2): veredicto por párrafo y por entrada

Unidad: la frase. Las 128 frases y las 27 entradas se han leído contra todas las filas L y S, con la pasada de sentido (¿quién hace qué?, ¿para qué?, ¿tiene sentido que lo haga?). Se da el veredicto por párrafo con el id del hallazgo; una frase sin hallazgo no se repite. «✓» = cotejado con la fuente abierta.

| [P] | S | Palabras | Frases | > 58 | Veredicto |
|---|---|---|---|---|---|
| 1 | S1-S2 | 35 | 2 | 0 | S1 ✓ (Breslin, Posth, Scorrano); S2 hipótesis con modal (F2); S2 y S46 dos frases de UR (F1) |
| 3 | S3-S5 | 95 | 3 | 1 | S3 (F3); S4 ✓ Fu; **S5 61 palabras: C1**; «Posth lo sitúa»: «lo» ambiguo (F14); **C18** («sudeste» no está en (2)) |
| 4 | S6 | 59 | 1 | 1 | **S6 59 palabras: C2**; ✓ Rathmann |
| 5 | S7-S10 | 87 | 4 | 0 | S7 «da el eslabón» (F12); S8 ✓ Gelabert (V7); S9 «Pertenece» (F14); «casi la época» ✓ (27.810 frente a 26.030) |
| 6 | S11-S13 | 85 | 3 | 0 | V2 (Bortolini sin texto); «Bølling–Allerød» ✓ (5) |
| 7 | S14-S16 | 74 | 3 | 0 | «continente ibérico» ✓ (IV.1); «lo juzgan más probable»: V2 |
| 8 | S17-S18 | 61 | 2 | 0 | V2; «El Mirón de hace 18.700» frente a «18.770» de S60 (Bortolini frente a Charlton: dos fuentes, dos fechas; V2) |
| 9 | S19-S21 | 126 | 3 | 0 | ✓ Posth (6); «Goyet» sin código (F14); S21 dos puntos (a), se queda |
| 10 | S22 | 55 | 1 | 0 | ✓ Posth (6), (13); 55 palabras ≤ 58 |
| 11 | S23-S26 | 119 | 4 | 0 | S23 «cuentan un viaje» (F12); S24 «más de veinte años» ✓ Bertola (**C22**); S26 ✓ 260 km, «ya fabricado» |
| 12 | S27-S29 | 110 | 3 | 0 | S27 ✓ (8); **S28 C11**; **C21**; S29 ✓ (8) |
| 13 | S30-S32 | 104 | 3 | 0 | ✓ (8); S31 lectura del libro sin marca (F4); S32 «cuentan cosas distintas» (F6) |
| 14 | S33-S35 | 133 | 3 | 1 | S33 «se ha comparado» (voz de las fuentes); **S34 59 palabras: C3**; V6; S35 «y lo mismo se dice de figuras de Settecannelle» ✓ Montoya (**C24**) |
| 15 | S36-S37 | 89 | 2 | 0 | ✓ Montoya; S37 poda de hoy ✓ |
| 16 | S38-S41 | 119 | 4 | 0 | ✓ Mussi y Zampetti; «renos, mamuts ni saigas, que allí no vivían» ✓ (**C23**); S38 «había entonces» (imperfecto de estado pasado de 1997: se queda) |
| 17 | S42-S44 | 64 | 3 | 0 | ✓ (10); S43 cierre «límite de la fuente» (F6); S44 «lo que añaden a ese cuadro» lectura del libro (F4) |
| 18 | S45 | 55 | 1 | 0 | ✓ Tomášková |
| 20 | S46-S50 | 131 | 5 | 0 | S46 (F1); ✓ Breslin; S50 ✓ Posth «almost complete genetic replacement» |
| 21 | S51-S53 | 80 | 3 | 0 | ✓ DATES y clima (6, cambio 5) |
| 22 | S54-S55 | 98 | 2 | 1 | **S54 60 palabras: C4**; S55 ✓ Posth («apunta al mismo origen»: ya no «lo mismo») |
| 23 | S56-S59 | 88 | 4 | 0 | ✓ Charlton; S58 V5 («el grupo magdaleniense al que pertenece El Mirón») |
| 24 | S60-S61 | 75 | 2 | 0 | S60 V5; S61 ✓ «al menos unos 600 años»; «el trato de los muertos» V5 |
| 25 | S62-S65 | 96 | 4 | 0 | S62 poda ✓; S63 ✓ (16); S64 «Y un Cheddar Man» ✓ 15 %/85 % (F11); **S65 C14** |
| 26 | S66-S69 | 110 | 4 | 1 | S66 «da su propio balance» (F12); **S68 59 palabras: C5**; ✓ Naudinot |
| 27 | S70-S72 | 106 | 3 | 1 | ✓ Naudinot; **S71 62 palabras: C6** |
| 28 | S73-S74 | 101 | 2 | 1 | **S73 62 palabras: C7**; paréntesis (F14); **S74 C12**; ✓ Posth «considerable technological continuity» |
| 29 | S75-S77 | 106 | 3 | 0 | ✓ Naudinot 2016; 3 dos puntos seguidos con S78 (7.1) |
| 30 | S78-S80 | 98 | 3 | 0 | ✓; S80 «quedan por cuadrar» y «de piedras, de objetos y de genomas» (filas 26, 69; F6) |
| 31 | S81-S84 | 137 | 4 | 0 | S81 «Otra fuente… apunta» (F12); ✓ Fasser; «armaduras» traducida ✓ |
| 32 | S85-S88 | 123 | 4 | 0 | ✓ Fasser; S88 poda ✓; «de este a oeste» ×2 (F6) |
| 33 | S89-S91 | 81 | 3 | 1 | **S90 62 palabras: C8**; ✓ Fasser «difficult to be supported, even if it is the most likely» |
| 34 | S92-S95 | 83 | 4 | 0 | ✓ Fasser (Chalosse…); S95 repite S88 (F7) |
| 35 | S96-S98 | 78 | 3 | 1 | S96 ✓ (resuelto O-01); **S97 64 palabras: C9**; S98 aforismo breve tras frase larga (26, tipo O) |
| 36 | S99-S101 | 112 | 3 | 0 | V3 (Mathieson sin texto); «que ajusta mal» (F14) |
| 37 | S102-S103 | 52 | 2 | 0 | S102 ✓ Breslin 13-63 %; S103 V4 |
| 38 | S104-S106 | 107 | 3 | 0 | S104 «mira desde el sur» (F12); ✓ Scorrano |
| 39 | S107-S108 | 89 | 2 | 0 | ✓ Scorrano 71 %, «probablemente» |
| 40 | S109 | 42 | 1 | 0 | V3 («hace unos 14.000» frente a «hacia 13.950 AP» de (21): redondeo) |
| 41 | S110-S113 | 123 | 4 | 0 | V4 (Aneli sin texto); S113 58 palabras (límite) |
| 42 | S114-S116 | 67 | 3 | 0 | **S115 C13**; S116 «es de ellos» |
| 43 | S117-S119 | 99 | 3 | 0 | ✓ Posth |
| 44 | S120-S121 | 87 | 2 | 1 | **S120 63 palabras: C10**; ✓ Posth |
| 45 | S122 | 58 | 1 | 0 | F4, F14 («corredor del Protoauriñaciense» sin antecedente en la pieza); (26) aclara la fuente |
| 46 | S123-S125 | 117 | 3 | 0 | ✓ Breslin; recapitulación (F7) |
| 47 | S126-S128 | 82 | 3 | 0 | S126 decidido ✓; S127 ✓; **S128 V1, F8** |

**Resumen por línea:** 128 frases; **con hallazgo** (C, F o V), 62; sin hallazgo o «se queda», 66. Frases de más de 58 palabras: **10** (S5, S6, S34, S54, S68, S71, S73, S90, S97, S120), todas en C1-C10; de más de 40: 37. **Sentido:** las frases que no pasan por sí solas son S2 («Con ella», F2), S3 («Entonces», F3) y S128 («todo esto», V1/F8); el resto pasa.

### 7.1 · Dos puntos (42 bis): muestra de los 20 (A tras muestra)

20 dos puntos (4,9 por mil; 07/12: 25, 5,9) y 9 de cláusula + cláusula (2,2 por mil; 07/12: 12, 2,8). Salta o no según el registro (fila 4): crónica > 5 y > 1,6; teórica > 6 y > 3. Recuento mío, con motivo:

| Caso | Motivo | Veredicto |
|---|---|---|
| S6 «…son distintos: el clúster Věstonice… se ve reemplazado…» | A tesis, B prueba (b) | se queda |
| S12 «…un varón: con el cromosoma Y…» (aposición) | complemento | se queda |
| S19 «…tres, de hace unos 13.000 años: Pradis 1, …» | anuncia una lista | se queda |
| S21 «El árbol de distancias dibuja un mapa: el más basal es…» | B demuestra A (a) | se queda |
| S22 «De ahí sacan dos cosas: que… y que…» | anuncia dos | se queda |
| S26 «…las armas hechas» (aposición tras los dos puntos) | complemento | se queda |
| S36 «…los Alpes del Sur franceses: la serie de Saint-Antoine…» | B demuestra A (a) | se queda |
| S37 «Son comparaciones de estilo…: miden parecidos…» | B desarrolla A (a) | se queda |
| S50 «Es lo que Posth formula…: desde hace al menos…» | complemento | se queda |
| S55 «Posth apunta al mismo origen con otros datos: la ascendencia…» | B demuestra A (a) | se queda |
| S74 «Es la misma tensión…: el ADN dice recambio…» | B demuestra A (a) | se queda |
| S76 «…azilianización»…: simplificación de…» | anuncia enumeración | se queda |
| S77 «…empieza antes en el sur: el Epigravetiense tardío de Riparo Tagliente…» | dato | se queda |
| S78 «…ninguno de esos escenarios»: cita | anuncia una cita | se queda |
| S82 «…de seis yacimientos: Pont d’Ambon y Troubat…» | anuncia lista | se queda |
| S88 «…cada fuente mide lo suyo: el artículo de genética trata de genomas…» | B explica A (a); frase de hoy | se queda (decisión de Luis) |
| S99 «Mathieson da una pista balcánica: en las Puertas de Hierro…» | concreción de lugar | se queda |
| S103 «Cuadra con Villalba-Mouco: todos los cazadores-recolectores…» | B demuestra A (a) | se queda |
| S115 «Y apuntan lo que queda abierto: por qué…» | anuncia dos asuntos | se queda (C13 solo cambia las palabras) |
| S126 «…admite dos lecturas: un recambio de linajes iguala…» | anuncia las dos lecturas | se queda |

Resultado: **20 se quedan, 0 se sustituyen**; no hay racha que la 42 bis (1) mande sustituir (S76-S77-S78 son tres frases seguidas, pero dos anuncian y una da un dato; S76 y S78 se quedan «siempre»). Ninguna corrección de dos puntos que proponer; no hay «A tras muestra» pendiente.

### 7.2 · Glosa, entrada por entrada (27)

Las 27 siguen la forma «Autor: tema» (F9); la forma telegráfica no rige en NATURA. 27 de 27 sin «traducción mía» (formato V). Veredicto contra el cuerpo y contra las reglas de la 18:

| Entr. | Veredicto |
|---|---|
| (1) Fu | ✓ Fu; define «clúster»; sin hallazgo |
| (2) Posth | ✓ Posth; **C18** («sudeste»); «Epigravetiense» definido ✓ |
| (3) Rathmann | ✓ (~17 a 13 ka) |
| (4) Gelabert | ✓; **C15** (LGM); define haplogrupo y los identificadores de Ostuni ✓; «con toda probabilidad» frente a «most likely» (V7) |
| (5) Bortolini | sin texto (V2); define mtDNA y el Bølling–Allerød ✓ |
| (6) Posth | ✓ identificadores; «Continenza» no está en el cuerpo (informativo) |
| (7) Bertola | ✓; **C22** («más de 20 años») |
| (8) Bertola | ✓; **C21** («más difícil de concebir») |
| (9) Montoya | ✓ (13190 ± 90 BP; Settecannelle y «22-24 años» del cuerpo no figuran en la entrada, pero Montoya los respalda: **C24**, **C25**; «más de 500 conchas» no localizado, V6) |
| (10) Mussi y Zampetti | ✓; **C23** (renos, mamuts, saigas) |
| (11) Tomášková | ✓ |
| (12) Breslin | ✓ Roc de Cave; **C16** (BIR y FIR) |
| (13) Posth | ✓ («western side», «almost complete», «considerable technological continuity») |
| (14) Breslin | ✓; **C17** (BIR duplicado, IBD) |
| (15) Charlton | ✓ (fechas, 600 años, 84,6 %, Canal-Paleo-Elba); «tardiglaciar» sin definir (F10) |
| (16) Charlton | ✓ (cita) — anclas contiguas (15)-(16) en [P24] |
| (17) Naudinot | ✓; **C26** («aparecen»); define Aziliense, Dryas reciente y Laborien (el Aziliense, **tras** su primer uso en (9): F10); «no menciona Isturitz» ✓ |
| (18) Naudinot | ✓ |
| (19) Fasser | ✓; **C19** (chert) |
| (20) Fasser | ✓; **C27** («aparecen») |
| (21) Mathieson | sin texto (V3); define WHG y EHG ✓ |
| (22) Breslin | ✓ (13-63 %, sucesos); FIR sin definir (C16) |
| (23) Villalba-Mouco | sin texto (V4) |
| (24) Scorrano | ✓; «LGM» (C15) |
| (25) Aneli | sin texto (V4); **C20** (cursiva) |
| (26) Posth | ✓; «Dato mío» ya fuera; la salvedad «no lo dice el artículo» es la naturaleza de la fuente (se queda) |
| (27) Breslin | ✓ (Lalinde 15.550-15.170, Hohle Fels) |

Norma 1 en la glosa: 0 «no X, sino Y». Norma 52 (arte): ninguna entrada interpreta; las de arte (9), (10) citan. Norma 3 en la glosa: dos «aparecen» en paráfrasis, en (17) y (20) (C26, C27); los de (1) y (17) dentro de comillas son cita traducida y se quedan (excepción (4) de la 3).

## 8 · Hallazgos en las cuatro categorías de I.5

Alcance (número de casos y parte del texto) en cada uno. Los de una sola salida llevan su antes y después en el apartado 9 y **todos esperan la autorización de Luis (☠)**. Las fricciones solo se apuntan, con norma, cita y motivo; ninguna se evalúa ni se prefiere salida.

### 8.1 · Categoría 1 · Incumplimientos que requieren decisión (orgánicos y automatismos: C1-C27)

| Grupo | Ids | Norma | Alcance |
|---|---|---|---|
| Frases de más de 58 palabras (formato V) | C1-C10 | decisión de Luis (formato V) y 21 | 10 de 128 frases (7,8 %); 10 de 45 párrafos |
| Restos de «queda abierto / queda fuera» | C11-C14 | 46, 27 y poda de hoy | 4 frases (3,1 %) |
| Siglas sin definir o definidas tarde en la glosa | C15-C17 | 29 y formato V (término en la primera entrada donde aparece) | 3 siglas (LGM, FIR, IBD) y 1 orden (BIR) en 6 entradas |
| Cuerpo y glosa desiguales | C18, C21-C25 | 18.1, 18.5, 55.10 | 6 datos del cuerpo (S5, S24, S28, S34-S35, S39) que su entrada no recoge y una fuente abierta respalda |
| Extranjerismo y cursiva en la glosa | C19, C20 | 16 | 2 casos |
| «aparecen» en la glosa | C26, C27 | 3 | 2 casos |

### 8.2 · Categoría 2 · Fricciones editoriales, no incumplimiento (14; solo se apuntan)

| Id | Norma | Cita y alcance | Salidas (sin preferir) |
|---|---|---|---|
| F1 | 0, I.3, VIII ter, XXV | **Dos frases de UR o de encuadre:** S2 «Con ella pudieron llegar palabras, no solo ADN.» (la que movió hoy la nota 323) y S46 «Esta fase es la que más interesa a UR, y desde 2026 tiene un genoma del suroeste de Francia.» (de antes de hoy). El formato V pide una por pestaña. La de S46 informa de por qué el libro mira esa fase, no del hecho | dejar las dos; dejar S2 y quitar la primera mitad de S46; quitar una |
| F2 | 13, 32, 47 | S2 «**Con ella** pudieron llegar palabras». «Ella» puede ser «gente» (S1: «cambió de gente») o «Italia» («señalan Italia o sus cercanías»). Además, la hipótesis solo está marcada por «pudieron» (32, caso 3), sin la palabra «hipótesis» de II y VI | dejar; «Con esa gente pudieron llegar palabras»; «Con ella» → «Con esa gente» (misma carga, un antecedente) |
| F3 | 38.1 bis, XXV, sentido | S3 «**Entonces** cambió el paisaje.» tras S2 y el título «Epigravetiense: la península itálica»: «entonces» remite a «Hacia 14.000 años» (S1), ya a dos frases y un título; «el paisaje» es lo que el 07/12 ya preguntaba (¿clima o mapa genético?) | dejar; cortar S3; «Hacia 14.000 años cambió el paisaje» (restablece el anclaje y repite la apertura de S1) |
| F4 | 13, VI (mostrar/afirmar), 32 | Cuatro lecturas del libro dichas como hechos, sin la marca «lectura mía» que el formato V retiró: S31 «cuando el ADN muestra la gran expansión hacia el oeste, hacia 14.200 años, el sílex del Apenino deja de cruzar la llanura» (inferencia: dos fechas que coinciden); S44 «lo que añaden a ese cuadro es que esa Italia acabó enviando gente al oeste»; S122 «Arene Candide es de Liguria… cae en el mismo extremo que el corredor del Protoauriñaciense»; S124 «el pulso de 14.200 años fecha entonces su llegada… y no su origen». Los cuatro son razonables con los datos de la pieza; ninguno lleva modal | dejar (afirmativo, formato V); poner el modal de S2 («pudo cruzar», «cae en»); apoyar cada uno con la frase de la fuente |
| F5 | 38, 21, 27 | «X y su equipo + verbo» abre 8 frases (S12 Bortolini, S19 Posth, S47 y S51 Breslin, S57 Charlton, S67 Naudinot «y sus colegas», S105 Scorrano, S110 Aneli) y «secuenciaron» abre cuatro (S12, S47, S57, S105). El esqueleto repetido da 0,0 % porque las cuatro primeras palabras cambian; el molde es de oído | variar; fundir con elipsis del sujeto (38.1 ter); absolver por fuente |
| F6 | 27, 21 | La idea «el sílex y los genomas dicen cosas distintas» se dice tres veces: S32 «cuentan cosas distintas, y las fuentes las tratan por separado», S80 «Son medidas distintas… y quedan por cuadrar entre sí», S88 «cada fuente mide lo suyo» (esta última, de hoy); la dirección «de este a oeste» otra vez en S88 y S95 («Italia hacia el oeste»). Cierres con el molde «límite de la fuente»: S43, S80, S89, S116 | cortar S80 y dejar S32 y S88; fundir S88 y S95; absolver |
| F7 | 31, 46 | Recapitulaciones: [P46] (S123-S124) vuelve sobre S52-S54, S12-S13 y S124 repite la tesis de S116; solo S125 trae dato nuevo (los pulsos de 23.000 y 19.200 años). S95 repite S88 | cortar S123-S124 y dejar S125; dejar el párrafo como síntesis |
| F8 | 27, 38 (consigna), 59 | S128 «El Po, el Adriático y el Ródano son las vías de todo esto.» repite el molde del cierre de V, «Los valles, los ríos y el mar son las vías de todo esto.» (nota 323); «todo esto» agrupa tres rutas que las fuentes dan por separado (V1) | dejar (decidido); variar el verbo o el sustantivo en una de las dos pestañas |
| F9 | 18.7, 18.1, 23, 24 | 27/27 cabeceras «Autor: tema», no la palabra del cuerpo (la 18.7 pide la palabra del cuerpo); 27 entradas de 129 palabras de media; glosa 46 % (3.488 palabras; hoy +159 por las definiciones); (15)-(16) con anclas contiguas en [P24]; cabecera de (4) «Ostuni1b y su madre» con un nombre que el cuerpo ya no usa | dejar como convención de la serie; encabezar con la palabra del cuerpo; fundir (15) y (16) |
| F10 | 29, 55.12 (informativo), formato V | Términos que la glosa no define o define tarde: «rama U / I2 / C» y «basal» (S8, S12, S21), «interestadial» (S53), «Tardiglaciar» (S15 en (15), S67), «Aziliense» (primer uso en (9), definición en (17)), «clúster Oberkassel». El cuerpo traduce «haplogrupo», «clúster», «DATES» y «armaduras». Más de un término opaco sin traducir: la 29 concede uno | traducir en la frase; definir en la primera entrada; aceptar el registro |
| F11 | 38.1 bis | Aperturas por preposición: 27 de 128 (21,1 %; salvaguarda ≤ 20 %). Dos frases abren con «Y» (S64, S115) | variar tres aperturas; dejar |
| F12 | 46, tipo O | Personificaciones de los datos: «da el eslabón» (S7), «las piedras… cuentan un viaje» (S23), «cuentan cosas distintas» (S32), «La arqueología francesa da su propio balance» (S66), «las piedras dicen cambio gradual» (S74), «Otra fuente… apunta» (S81), «Una fuente más mira desde el sur» (S104). ¿Fuerza descomunal o tipo repetido? Decide Luis | dejar; variar las de «cuentan/dicen»; sustituir por el hecho |
| F13 | 24, 39, XXI | Cuerpo 4.096 palabras (p90 2.730); apartados de 1.435 y 2.626 palabras (razón 1,83; alarma < 2,5, informativa). ¿Dos temas con arco y título propios? Los hay (los dos `<h4>`). Partir es de Luis | dejar; partir por [P18]/[P20] con cierre propio y rayuela |
| F14 | 21, sentido | Claridad menor: S9 «**Pertenece** al clúster Věstonice» (¿el feto, la madre o ambos? Gelabert y Posth los ponen en el clúster); S20 «**Goyet**» (Q116-1) frente a «Goyet Q-2» (individuo distinto) en las seis frases siguientes; S73 «(con la lectura de Fu de 2016, anterior a la de Breslin, **que lo sitúa** en Italia)»: el relativo puede leerse como de Fu; S99 «que **ajusta mal**» (jerga de modelo); S5 «Posth **lo** sitúa»; S122 «el corredor del Protoauriñaciense», que la pieza no ha presentado | concretar; dejar |

### 8.3 · Verificar contra fuente (V1-V7; no se da por falso ninguno)

| Id | Dónde | Qué falta o qué es más fuerte | Vía |
|---|---|---|---|
| V1 | S128 | «El Po, el Adriático y el Ródano son las vías de todo esto». Ninguna fuente abierta lo dice así: Bertola (el Po: sílex a 260 km), Naudinot y Montoya (el Ródano como «cruce de circulación»), Bortolini (el Adriático, sin texto aquí); pero Breslin da la ruta del pulso de 14.200 años como «probablemente encaminada al norte de los Alpes» y Posth «el lado occidental de los Alpes». Es el único enunciado factual de la pieza sin su «probablemente» ni su atribución; **no lo rebajo** (cierre decidido) y no lo doy por falso | TEXTO (decide Luis); o abrir Bortolini 2021 y Foucher-Naudinot sobre el Adriático |
| V2 | S11-S18, entrada (5) | Bortolini 2021 sin texto: 16.980-16.510, «al menos tres mil años», 14.700, los dos escenarios, «lo juzgan más probable», «la distribución arqueológica orienta poco», El Mirón 18.700 | abrir la fuente |
| V3 | S99-S101, S109, entrada (21) | Mathieson 2018 sin texto: 40 individuos, 85 %/15 %, «sistemáticamente», siciliano «hacia 13.950 AP» (S109 «hace unos 14.000») | abrir la fuente |
| V4 | S103, S110-S116, entradas (23), (25) | Villalba-Mouco 2019 y Aneli 2021 sin texto: «ascendencia dual» desde El Mirón; «más de trescientos genomas», 20.000-19.000, «rastros mitocondriales en Paglicci hace 19.000», Grotta d’Oriente | abrir las fuentes |
| V5 | S58, S60, S61 | Charlton: «Goyet Q-2, el grupo magdaleniense al que pertenece El Mirón» (S58), «recambio más significativo en el noroeste que en el suroeste» (S60) y «difieren también en el trato de los muertos» (S61) no los localicé en la muestra; sí «at least 600 years», las fechas, 84,6/15,4 y la ruta Canal-Paleo-Elba | TEXTO o GLOSA si la fuente no lo dice |
| V6 | S34 | Montoya: «grabados naturalistas de íbice, león y bisonte» y «más de quinientas conchas, casi la mitad perforadas» no los localicé; «22-24 años», 13190 ± 90 y Settecannelle sí (C24, C25) | abrir la fuente |
| V7 | S8, entrada (4) | Gelabert: «most likely her son»; el cuerpo y la cita traducida dicen «con toda probabilidad» (más fuerte que «lo más probable»). El 07/12 daba la cita igual | GLOSA/TEXTO («muy probablemente», una palabra) |

### 8.4 · Categoría 3 · Observaciones de alto nivel sin intervención recomendada

- **Voz:** Delta de Burrows 0,66 (aviso en 0,7), 3 de 17 alarmas del marco fuera del corredor y esqueleto repetido 0,0 %: la pieza no tiene el estilo nominal del resto del libro; es una pieza de datos (verbos, pronombres y gerundios bajo el corredor; preposiciones, nombres propios, lugares y cifras sobre él).
- **Cero** casos de «cuerpo», «memoria», «alguien», «a veces», «quien», «aparece» en el cuerpo y «no X, sino Y»; 0 aforismos dobles; 59 y 60: uno solo y documentado (S120).
- **Densidad de nombres y cifras** (339 nombres, 107 cifras): decisión de método de Luis (nota 319), no se propone. La ronda R5 dio a IV 3,93 α (nota 314).
- **Sin alerta:** 0 `ur` sin marcar; 27 llamadas con entrada y en orden de primera aparición, sin huérfanas.

### 8.5 · Categoría 4 · Sin incumplimientos sustanciales

No procede: hay hallazgos abiertos (correcciones, verificaciones y fricciones), de modo que la pieza no puede cerrarse con la frase fija.

## 9 · Correcciones propuestas (antes/después)

Las **27 correcciones** (14 de TEXTO y 13 de GLOSA) son sustituciones exactas sobre el texto plano. Cada «antes» está copiado literalmente de `/tmp/ur-trabajo/ultra/pieza_IV_v16.txt` y aparece **una sola vez** en el archivo (comprobado por programa, con las llamadas `{n}` donde las hay; aplicadas todas a la vez no se pisan: tras aplicarlas, la frase más larga del cuerpo tiene 58 palabras y ningún párrafo pasa de 137). Ninguna cambia cifras, citas ni nombres. **Ninguna contradice el formato V, la poda de «queda abierto», las siglas en la glosa, la frase de UR de la entradilla ni el cierre decidido** (no tocan S2, S46, S128 ni las definiciones de ANE, WHG, EHG, DATES, Ostuni y Posth; C15-C17 y C21-C27 solo añaden o corrigen en la glosa). Tipo **A** = automatismo (C15-C17, C20, C26, C27); tipo **O** = orgánica con una sola respuesta (el resto). Toda propuesta dice TEXTO o GLOSA (51); lo que cambia, en negrita en la última columna. Cursiva marcada con `*…*` (C20) porque el texto plano no la lleva. Todas esperan la autorización de Luis (pieza ☠).

C1-C10 cortan en un punto natural (casi siempre un punto y coma o una coma ante verbo con el mismo sujeto) las diez frases que pasan de 58 palabras; cada mitad queda de 10 a 52 palabras. C11-C14 extienden la poda que decidiste; si prefieres conservar alguno, se descarta esa corrección. C15-C17, C20, C26 y C27 completan las siglas y la cursiva de la glosa; C18 y C21-C25 igualan cuerpo y glosa con lo que dicen las fuentes abiertas.

| Id | TEXTO o GLOSA | Norma | Tipo | Antes (literal de `pieza_IV_v16.txt`, único) | Después | Cambia |
|---|---|---|---|---|---|---|
| C1 | TEXTO | formato V: frases de 58 palabras o menos (S5, 61 palabras) | O | `al sudeste de la llanura europea oriental, con un recambio genético en el sur de Europa` | `al sudeste de la llanura europea oriental. Encuentra un recambio genético en el sur de Europa` | **oriental, con** → **oriental. Encuentra** |
| C2 | TEXTO | formato V (S6, 59 palabras) | O | `(hace unos 17.000-13.000 años), y desde hace al menos 14.000 años un linaje` | `(hace unos 17.000-13.000 años). Desde hace al menos 14.000 años, un linaje` | **años), y desde** → **años). Desde**; **años** → **años,** |
| C3 | TEXTO | formato V (S34, 59 palabras) | O | `estilo franco-cantábrico; en el mismo abrigo, un varón de unos 22-24 años` | `estilo franco-cantábrico. En el mismo abrigo hay un varón de unos 22-24 años` | **franco-cantábrico; en** → **franco-cantábrico. En**; **abrigo,** → **abrigo hay** |
| C4 | TEXTO | formato V (S54, 60 palabras) | O | `posteriores a 14.700 años; la ruta fue, según los autores,` | `posteriores a 14.700 años. La ruta fue, según los autores,` | **años; la** → **años. La** |
| C5 | TEXTO | formato V (S68, 59 palabras) | O | `al final del Paleolítico; el Aziliense reciente perdura` | `al final del Paleolítico. El Aziliense reciente perdura` | **Paleolítico; el** → **Paleolítico. El** |
| C6 | TEXTO | formato V (S71, 62 palabras) | O | `del sudeste de Francia y de Italia, y ven en ellas un testimonio más` | `del sudeste de Francia y de Italia. Ven en ellas un testimonio más` | **Italia, y ven** → **Italia. Ven** |
| C7 | TEXTO | formato V (S73, 62 palabras) | O | `que lo sitúa en Italia o cerca de ella), y que esa hipótesis habrá que confrontarla` | `que lo sitúa en Italia o cerca de ella). Escriben también que esa hipótesis habrá que confrontarla` | **ella), y** → **ella). Escriben también** |
| C8 | TEXTO | formato V (S90, 62 palabras) | O | `a un posible hiato del registro; hacen falta además dataciones fiables` | `a un posible hiato del registro. Hacen falta además dataciones fiables` | **registro; hacen** → **registro. Hacen** |
| C9 | TEXTO | formato V (S97, 64 palabras) | O | `o en la cuenca de los Cárpatos, a juzgar por las fechas de mezcla ya publicadas entre la ascendencia del norte de Eurasia y la balcano-itálica y por la desconexión completa` | `o en la cuenca de los Cárpatos. Lo deducen de las fechas de mezcla ya publicadas entre la ascendencia del norte de Eurasia y la balcano-itálica y de la desconexión completa` | **Cárpatos, a juzgar por** → **Cárpatos. Lo deducen de**; **por** → **de** |
| C10 | TEXTO | formato V (S120, 63 palabras) | O | `ya estaba en gran parte formado antes de dispersarse; Iberia es lo contrario` | `ya estaba en gran parte formado antes de dispersarse. Iberia es lo contrario` | **dispersarse;** → **dispersarse.** |
| C11 | TEXTO | poda de «queda abierto / dejan abierto» (46, 27); S28 | O | `Los autores dejan abierta la elección entre desplazamientos` | `Los autores no eligen entre desplazamientos` | **dejan abierta la elección** → **no eligen** |
| C12 | TEXTO | poda (46: la frase vecina ya lo dice); S74 | O | `y las piedras dicen cambio gradual, y la pregunta sigue abierta.` | `y las piedras dicen cambio gradual.` | **gradual, y la pregunta sigue abierta.** → **gradual.** |
| C13 | TEXTO | poda de «queda abierto»; S115 | O | `Y apuntan lo que queda abierto:` | `Y apuntan dos asuntos:` | **lo que queda abierto:** → **dos asuntos:** |
| C14 | TEXTO | poda de «queda fuera de las fuentes» (nota 314); S65 | O | `Isturitz queda fuera de ese artículo.` | `Ese artículo no menciona Isturitz.` | **Isturitz queda fuera de ese artículo.** → **Ese artículo no menciona Isturitz.** |
| C15 | GLOSA | 29 y formato V (término definido en la primera entrada donde aparece): (4) usa «LGM» sin definirlo; siglas quitadas hoy del cuerpo | A | `común antes del LGM; Ostuni está en el clúster Věstonice` | `común antes del último máximo glaciar (LGM); Ostuni está en el clúster Věstonice` | **LGM;** → **último máximo glaciar (LGM);** |
| C16 | GLOSA | formato V: BIR aparece por primera vez en (12) y se define en (14); FIR no se define en ningún sitio | A | `«ascendencia predominantemente BIR con un componente FIR menor», perfil que comparte` | `«ascendencia predominantemente BIR con un componente FIR menor» (BIR es la ascendencia balcano-itálica y FIR la franco-ibérica, por sus refugios glaciales), perfil que comparte` | **menor»,** → **menor» (BIR es la ascendencia balcano-itálica y FIR la franco-ibérica, por sus refugios glaciales),** |
| C17 | GLOSA | formato V: no se define dos veces (BIR ya en (12)); «IBD» sin definir en (14) | A | `DATES es un método que estima la fecha de una mezcla a partir del propio genoma; BIR es la ascendencia balcano-itálica y ANE la de los Antiguos Euroasiáticos del Norte; identifica` | `DATES es un método que estima la fecha de una mezcla a partir del propio genoma; IBD es el ADN compartido por descender de un antepasado común; ANE es la ascendencia de los Antiguos Euroasiáticos del Norte; identifica` | **BIR** → **IBD es el ADN compartido por descender de un antepasado común; ANE**; − **balcano-itálica y ANE la** |
| C18 | GLOSA | 18.5 y 55.10 (cuerpo y glosa se igualan): el cuerpo (S5) dice «al sudeste de la llanura europea oriental»; Posth: «southeastern European Plain» | O | `de la península itálica a la llanura europea oriental, pasando por los Balcanes` | `de la península itálica al sudeste de la llanura europea oriental, pasando por los Balcanes` | **a** → **al sudeste de** |
| C19 | GLOSA | 16 (extranjerismo sin cursiva) y 46 (el cuerpo dice «sílex» por el mismo material) | O | `y el chert de Umbría y las Marcas llegaba` | `y el sílex de Umbría y las Marcas llegaba` | **chert** → **sílex** |
| C20 | GLOSA | 16 (título de revista en cursiva) | A | `Human Genetics 140: 1417-1431` | `*Human Genetics* 140: 1417-1431` | **Human Genetics** → ***Human Genetics*** |
| C21 | GLOSA | 18.1 y 18.5: el cuerpo (S28) dice que los autores «ven más probable que fueran los mismos grupos»; la entrada no lo recoge. Bertola et al. (2018), Palaeolithic Italy: «The alternative hypothesis that the rockshelter was settled by different groups needs further investigations and is, anyways, harder to be envisaged» | O | `«el mantenimiento de relaciones sociales entre grupos [...] en esos dos territorios»); desde 14,5 kyr` | `«el mantenimiento de relaciones sociales entre grupos [...] en esos dos territorios»), con la alternativa de grupos distintos como «más difícil de concebir»; desde 14,5 kyr` | **territorios»);** → **territorios»), con la alternativa de grupos distintos como «más difícil de concebir»;** |
| C22 | GLOSA | 18.1 y 18.5 (dato del cuerpo, S24, que la entrada llamada no recoge). Bertola et al. (2018): «a research carried out over more than 20 years» | O | `pp. 219-246, pp. 219-220 y 235-237: el Gravetiense usa` | `pp. 219-246, pp. 219-220 y 235-237: investigación de «más de 20 años» en los Prealpes y la llanura veneta; el Gravetiense usa` | + **investigación de «más de 20 años» en los Prealpes y la llanura veneta;** |
| C23 | GLOSA | 18.1 y 18.5 (datos del cuerpo, S39, que la entrada llamada no recoge). Mussi y Zampetti (1997): «reindeer, mammoths, saiga antelopes and other taxa which did not live in this southern region»; «cave paintings are almost completely absent from Italy» | O | `y con el aziliense en el arte esquemático; los cantos azilienses` | `y con el aziliense en el arte esquemático; el arte italiano no incluye renos, mamuts ni saigas, que no vivían en esa región del sur, y casi carece de pintura de cueva; los cantos azilienses` | + **el arte italiano no incluye renos, mamuts ni saigas, que no vivían en esa región del sur, y casi carece de pintura de cueva;** |
| C24 | GLOSA | 18.1 y 18.5 (dato del cuerpo, S35: «figuras de Settecannelle y del sur de Italia», que la entrada (9) no recoge). Montoya (2004), tesis, pp. 284-285: «gravures sur galet» de Settecannelle, niveles del «Épigravettien final» «entre 12 700 et 12 050 B.P.» (D’Errico y Ucelli Gnesutta, 1999), de estilo cercano a Riparo Dalmeri; «plusieurs auteurs» las acercan al arte aziliense franco-cantábrico | O | `con cronologías que Montoya pide examinar con cuidado; el sudeste de Francia` | `con cronologías que Montoya pide examinar con cuidado; lo mismo se dice de los cantos grabados de Settecannelle y de otros yacimientos del sur de Italia (niveles del Epigravetiense final, 12.700-12.050 BP, según D’Errico y Ucelli Gnesutta, 1999); el sudeste de Francia` | + **lo mismo se dice de los cantos grabados de Settecannelle y de otros yacimientos del sur de Italia (niveles del Epigravetiense final, 12.700-12.050 BP, según D’Errico y Ucelli Gnesutta, 1999);** |
| C25 | GLOSA | 18.1 y 18.5 (dato del cuerpo, S34, que la entrada (9) no recoge). Montoya (2004): «un adulte de sexe masculin d’environ 22-24 ans» | O | `en el mismo abrigo, un varón enterrado hacia 13.190` | `en el mismo abrigo, un varón de unos 22-24 años enterrado hacia 13.190` | + **de unos 22-24 años** |
| C26 | GLOSA | 3 («aparece»); el cuerpo (S71) ya dice «surgen» por la excepción (3) de la 3 | A | `con el Dryas reciente aparecen en el Jura` | `con el Dryas reciente surgen en el Jura` | **aparecen** → **surgen** |
| C27 | GLOSA | 3 («aparece»); el cuerpo (S90) ya dice «surgen» | A | `varias innovaciones del Laborien aparecen antes en el nordeste de Italia` | `varias innovaciones del Laborien surgen antes en el nordeste de Italia` | **aparecen** → **surgen** |

**No se proponen como corrección, por tener más de una salida:** S2/S46 (F1) y «Con ella» (F2); S3 (F3); las lecturas sin marca (F4); la repetición de «X y su equipo» (F5); la idea de «medidas distintas» tres veces (F6); las recapitulaciones (F7); el cierre y su respaldo (F8, V1); las personificaciones (F12); la partición de la pieza (F13); «Pertenece», «Goyet» y el paréntesis de S73 (F14); y todo lo que depende de fuentes sin texto en el entorno (V2-V4).
## 10 · Recuento final (II.7)

- **Matriz:** 112 filas: **C 59, H 26, N 13, O 6** (4, 10, 28, 85, 102, 111)**, D 3** (57, 92, 105), **NM 5** (65, 70, 101, 106, 112).
- **18 análisis:** C 5, H 7, O 5, N 1 (igual que el 07/12).
- **Correcciones:** **27** (C1-C27): 14 de TEXTO (C1-C14) y 13 de GLOSA (C15-C27); 6 automáticas (A: C15-C17, C20, C26, C27) y 21 orgánicas (O).
- **Fricciones:** 14 (F1-F14). **Verificar contra fuente:** 7 (V1-V7; 4 fuentes sin texto en el entorno: Bortolini, Mathieson, Aneli, Villalba-Mouco).
- **Frente al 07/12:** mejoran **12 filas** (16, 25, 27, 31, 33, 51, 58, 60, 68, 80, 86, 103); **0 empeoran por el texto**; 9 cambian por criterio o por no poder medirse (10, 12, 65, 70, 94, 95, 101, 106, 112); las 26 filas H de hoy ya eran H. Empeoran con cifras la glosa (43,8 % → 46 %; +159 palabras; media 122 → 129) y, dentro de la alarma, el sujeto «artículo + sustantivo» (22,6 → 24,2 %). **Hallazgos nuevos de hoy:** tres siglas sin definir y una definida tarde (C15-C17), dos frases de UR (F1), «Con ella» (F2), «Entonces» (F3), el cierre sin respaldo directo y con molde repetido (V1, F8), cuatro restos de la poda (C11-C14), «Pertenece» y «Goyet» sin identificador (F14).
- **No medido:** perplejidad y versos accidentales; hipérbaton; frases ancladas y «tras otra con artículo» del corredor; enumeraciones de 3 o más elementos; Marcador; ortografía contra el DLE; la frontera del lector general; el cotejo de Bortolini 2021, Mathieson 2018, Aneli 2021 y Villalba-Mouco 2019, cuyos textos no están en el entorno; y, de las fuentes abiertas, el cotejo línea a línea de todas las entradas (solo una muestra amplia, apartado 6).

## 11 · Tabla Margarita

Sin crítica externa pendiente en esta tarea: nada que litigar. Las objeciones de los lectores (R5, nota 318: siglas 8/8, UR solo en la última línea 5/8) ya pasaron por ella en las notas 319 y 323; este informe solo comprueba su ejecución (apartado 6).

## Firmas de Luis (17/12/2026)

- **Filas 6, 7, 10, 11 y 12 de los 18 análisis:** **cumple.** Luis acepta las propuestas del Ultra y deja pendientes para la corrección final todas las fricciones «leves» y «con aviso» que cada lectura anota (y las dos fricciones sin adjetivo, la fila 7 de II y la fila 6 de IV, que quedan en el mismo apartado).
- **Fila 4 (registro):** se adopta «exposición de lecturas de fuentes con una tesis declarada» para NATURPREHISTORIA.
- **Filas 28, 102 y 111 (firmas globales):** cerradas con las cinco filas anteriores.
- **Filas 53, 66 y 85 (solo I y VI donde constan):** aceptadas las propuestas del Ultra y de Claude (jeroglífico de I: «La boca se hace agua, y su sigla es UR», con «Agua dice el nombre de la cueva de El Sidrón» como apoyo; desbordes de los cierres de I ganados salvo la nota sobre «La especie que nació del agua sigue buscando agua cuando mira al cielo», que queda anotada para la corrección final; imágenes de I más fuertes: «la cueva que se creía muerta tenía un río en su karst» y «el eco de una cueva pintada es la forma que el agua dejó al irse»).

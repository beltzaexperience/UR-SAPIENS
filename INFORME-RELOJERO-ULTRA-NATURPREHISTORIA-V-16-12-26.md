# INFORME · RELOJERO ULTRA · NATURPREHISTORIA · ESTUDIO DEL VIAJE DE LA VIDA V · matriz de 112 filas (16/12/2026)

**Pieza:** pestaña «V» («Mesolítico y Neolítico: conchas, valles y genomas» · «Calcolítico y Bronce: el ámbar y la estepa»): cuerpo de 2.515 palabras, 81 frases, 29 párrafos (entradilla incluida; media 87, máximo 146 palabras), 2 `<h4>`; glosa de 16 entradas y 2.474 palabras (49,6 %); 43 llamadas en 16 entradas. Marcas: `☠ NO TOCAR!!! (*-tit) (*-red) (*-nor)`. **No se ha tocado `urtz.html` ni ningún archivo existente**; el Ultra diagnostica y decide Luis. Segundo paso del Ultra sobre esta pestaña (el primero, el 07/12/2026, aplicado el 08/12). Fecha del texto analizado: 17/12/2026 (el nombre del informe lleva 16-12-26, igual que los de II y III).

## Cabecera honesta (II.3, II.7)

- **Lo que leí entero.** `NORMA-METODO.md`, de la línea 1 a la 1.023 (Partes I a VII; secciones I–XXVII; normas 0 a 63 con 32 bis y 42 bis; matriz VI.1 de **112 filas**; medidas VI.2; los 18 análisis de VI.3). `MARCO-ANALISIS-TEXTUAL.md`, de la línea 1 a la 558. El informe anterior de esta pieza (`INFORME-RELOJERO-ULTRA-NATURPREHISTORIA-V-07-12-26.md`, 304 líneas) y el de III de hoy (680 líneas) como modelo de forma y de lo que se pide. El texto de hoy (`/tmp/ur-trabajo/ultra/pieza_V_v16.txt`) entero, cuerpo y glosa; comprobé que coincide, palabra por palabra, con el HTML de origen (`data-s="naturprehistoria prehistoria viaje de la vida v mesolítico…"`) tras sustituir las llamadas por `{n}`.
- **Qué cambió hoy, medido y no supuesto.** Comparé el HTML actual con la copia previa de hoy a las 12:22 (`/tmp/ur-trabajo/ultra16/w16/urtz_pre.html`). Los cambios de hoy en V son exactamente cinco: (1) entradilla con la frase «En ese cambio de genomas el euskera sigue.»; (2) siglas e identificadores quitados del cuerpo y definidos en las entradas (2), (3) y (14); (3) una frase partida en el párrafo de Baume Bourbon («Llevan entre el 14 y el 28 %…») y otra en el de los cromosomas Y («…otros dos son de una rama próxima, la G2a. El R1b llega solo…»); (4) el párrafo nuevo (P28, frases 74-78) y la entrada (16); (5) el cierre, que pierde «agua en movimiento» y queda «Los valles, los ríos y el mar son las vías de todo esto.» y queda separado del resumen. **La poda de «queda abierto» ya figuraba en la copia previa**: no puedo ver qué se podó (esa copia ya la traía); sí puedo decir qué quedó: dos restos (C2 y C3).
- **Herramientas.** `ultra-medidas.py` (`medidas_V.md`, con `--frases`), `relojero-ultra-palabras.py` (`palabras_V.md`) y `ultra-18-analisis.py` (`analisis18_V.md`), en `/tmp/ur-trabajo/ultra16/`; más recuentos propios sobre el texto (python) y n-gramas de 8 palabras contra el resto de `urtz.html`. **El caché del canon existe** (`/tmp/ur-canon/datos_canon.pkl`, 4.555.575 bytes): antes de cargarlo comprobé con `pickletools` que es un pickle de datos puros (solo `PROTO`, `FRAME`, `EMPTY_DICT`, `EMPTY_LIST`, `MARK`, `APPEND(S)`, `SETITEMS`, `BINFLOAT`, `BININT1/2`, `SHORT_BINUNICODE`, `MEMOIZE`, `BINGET`, `LONG_BINGET`, `STOP`; ningún `GLOBAL`, `REDUCE`, `BUILD` ni `NEWOBJ`). Con él mido el corredor del canon y el Delta de Burrows. Si el coordinador no lo da por válido, las cifras del apartado 3 y las filas 28, 70, 74, 75 y 111 vuelven a «no medida». No leí los PDF del canon: **el Baroja-Orwell (apartado 6) es lectura mía**.
- **Cotejo con fuentes.** Texto principal de Olalde et al. (2019), *Science* 363: 1230-1234, leído entero en https://pmc.ncbi.nlm.nih.gov/articles/PMC6436108/ (HTTP 200; copia de trabajo en `/tmp/ur-trabajo/ultra16/olalde/`), contra el párrafo 28 y la entrada (16), **literalmente** (apartado 8.1). Suplemento de Olalde (`/tmp/pdftxt/4714d06e…`), Posth 2023, Allentoft 2024, Arzelier 2022, Binder et al. 2012, Murillo-Barroso et al. 2025 y el texto de la Columbella (`9683c579…`) para lo que cambió hoy y los puntos «verificar» del 07/12. Lo que no está en esos textos (tablas S1-S5 en `.xlsx`, Villalba-Mouco et al. 2019, entrada 4) va como **«verificar contra fuente»**, nunca como falso.
- **Contexto decidido por Luis, respetado y no discutido:** formato V (todo en afirmativo, sin «lectura mía» ni notas de proceso, fechas en AP, términos definidos en la primera entrada donde aparecen, una sola frase de UR o de encuadre por pestaña, párrafos de 150 palabras o menos y frases de 58 o menos); la tesis de la serie (hubo contacto entre la Ibérica, la Itálica y el centro de Europa; que UR viaje en él es una hipótesis declarada; el euskera sigue hablándose pese al recambio de ADN, hecho; el ADN no registra la lengua). De la tesis solo compruebo que cada afirmación factual tiene respaldo y que la hipótesis se llama hipótesis: en V no se afirma ninguna hipótesis de UR; lo que V afirma como hecho (S2, S75–S78) lo respalda Olalde (apartado 8.1), con dos matices de fidelidad (C5, F1) y una fecha (CF1).
- **No medí:** la perplejidad; los versos accidentales; el hipérbaton; el Marcador (Regla 14); el inventario de oro y estaño (Norma 40); las tablas S1-S5 de Olalde (`.xlsx`: los recuentos de la entrada (2) y los nombres de las ramas); Villalba-Mouco et al. 2019 (entrada 4); la prueba del «lector general» (55.12, la hace Luis); `verificar-matriz.py` no ejecutado; el recuento exacto de enumeraciones de tres o más elementos (por lectura, aproximado).
- **Estados:** C cumple · H hallazgo · N no aplica (motivo) · O de Luis (lectura preparada) · D diferida (cita) · NM no medida. Sin porcentaje de cumplimiento y sin oferta de corrección.

## HOJA PARA LUIS (solo lo que decide él)

1. **Autorización ☠.** La pieza es NO TOCAR: las **25 correcciones** del apartado 10 (6 de TEXTO, 19 de GLOSA; todas con antes y después exactos, sin cambiar cifras, citas ni nombres) quedan sin aplicar hasta que las autorices. Aparte va **CF1**, que corrige una cifra contra su fuente: en la entrada (16), «hacia 4.450 AP» es la fecha de los primeros individuos con ascendencia estepárica; el texto de Olalde fecha el reemplazo del 40 % y de casi todos los cromosomas Y **hacia 2000 a. C. = 3.950 AP**. **Las que más pueden chocarte:** C2 y C3 (restos de la muletilla «queda abierto» que la poda no alcanzó; extienden tu decisión), C5 (el desplazamiento hacia italianos y griegos es *actual*, y la causa romana es «plausible») y C1 (la única frase de más de 58 palabras).
2. **Fidelidad de la frase de Olalde (F1).** El cuerpo dice «no siempre vino con un cambio de lengua»; Olalde dice «no siempre fueron acompañados de cambios *a lenguas indoeuropeas*». Es tu frase y está igual en VI y en la pestaña de encefalización («véase NATURPREHISTORIA V»): si la afinas, hay que hacerlo en las tres. No la toco.
3. **Las cinco filas O (VI.3; lectura en el apartado 3, tú marcas cumple / no cumple / fricción):** **6 Semántico:** «fuente» tiene tres sentidos y «cuadro» dos; propuesta: fricción leve. **7 Temático:** contactos entre Mediterráneo, Pirineo y sur de Francia en conchas, obsidiana, ámbar y genomas; el reemplazo de la estepa y la lengua (P27–P30) caben en el segundo título; S66 (individuo norteafricano) sigue sin conectar con nada; propuesta: cumple, con esa nota. **10 Pragmático:** 0 imperativos y 0 permisos; presupone Isturitz, el «corredor del Paleolítico» y el LGM; propuesta: fricción leve. **11 Discurso:** toda voz con nombre; riesgo: S77 (C5); propuesta: cumple salvo ese. **12 Intención:** informar con límite declarado y plantear que el euskera sigue pese al recambio de ADN; propuesta: cumple.
4. **Otras filas O o D:** 4 (registro de la pieza), 10 (capas), 28, 102 y 111 (las firmas de los análisis); 57, 92 y 105 diferidas por la norma.
5. **Cambios de hoy, resultado.** (a) **Siglas:** todas las equivalencias constan en las entradas **salvo** que (2) no dice que «el R1b», «la G2a» y «la I2a» son los nombres cortos de R1b1a1a2a1a, G2a2a1 e I2a1a1a (C13); además, «mtDNA», «U5b», «cromosoma Y» y «haplogrupo» se usan en (2) antes de definirse (C11, C12) y «AP», «cal», «LGM» y «ka» no se definen en ninguna entrada (C10, C18, C21). (b) **Poda:** dos restos (C2, C3). (c) **Frase de UR de la entradilla:** S2 es la única de UR; S5 («Lo que sigue va de…») es de encuadre: ¿cuentan las dos como «una sola»? (F2). (d) **P28 y entrada (16):** las citas de la entrada coinciden con Olalde; fallan la fecha (CF1), «italianos y griegos de época romana» (C5) y «de esos datos» (C4); la frase «Es una muestra de población: el euskera lo hablan euskaldunes de cualquier origen, y el ADN de la muestra no registra quién lo habla» es tu hecho y no necesita fuente de Olalde (la fuente dice «Basques» actuales como población, no quién habla la lengua). (e) **Frases partidas:** sin hallazgo; el único cuerpo de más de 58 palabras es S8, que hoy no se tocó (C1).
6. **Fricciones con más de una salida (apartado 9.2, F1–F16):** F1 fidelidad de S75 · F2 encuadre S2/S5 · F3 figura camino/barrera ×3 e imágenes · F4 «X y su equipo + verbo» ×9 · F5 «corredor del Paleolítico» sin antecedente · F6 S53 ambigua · F7 dos puntos en P30 · F8 «AP» y «años» · F9 cifras, nombres y siglas · F10 S66 sin conexión · F11 nombres sin identificar y «euskaldunes» · F12 términos sin definir · F13 resumen terminal S79 · F14 razón entre apartados 1,96 · F15 cifras en letra y en número · F16 registro de la pieza.
7. **Verificar contra fuente antes de decidir (apartado 9.3):** VF1 entrada (4) · VF2 la edad de la mujer de Isturitz en S65 · VF3 tablas S1-S5 (ramas y recuentos de (2)) · VF4 «U5a2a» · VF5 entrada (13) de segunda mano · VF6 fila de `FUENTES.md` para el texto principal de Olalde.
8. **Lo demás lo resuelve Claude (Norma 61):** C6, C7, C9, C14–C17, C19, C20, C22 y C24 son automatismos de una salida; el resto, orgánicas.

## 1 · La matriz (112 filas)

Columnas: estado del 07/12 → estado de hoy; «Δ» = mejora (↑), empeora (↓) o igual (=). Cambio de convención sin cambio de fondo (filas 28, 102 y 111: de «cumple» a «de Luis», como en II y III) cuenta como igual.

| Fila | Cubre | 07/12 | Hoy | Δ | Nota |
|---|---|---|---|---|---|
| 1 | I.1 | C | C | = | Ninguna norma saltada en silencio; el contexto decidido de hoy (formato V, siglas fuera del cuerpo, poda, frase de UR en la entradilla, párrafo 28 y entrada 16) se respeta y no se propone deshacerlo. |
| 2 | I.2 | C | C | = | Cada hallazgo lleva su vía (A, O, F, VF) y su antes/después: C1–C25 y CF1. |
| 3 | I.3 Norma Cero | C | C | = | Una sola frase de UR/encuadre decidida (S2 «En ese cambio de genomas el euskera sigue»); ninguna petición de permiso ni coletilla. S5 («Lo que sigue va de…») plantea si cuenta como segunda de encuadre: F2. |
| 4 | I.4 | O | O | = | Registro de la pieza (`(*-red)`) sin fijar por Luis. Propuesta: exposición de lecturas de fuentes con hipótesis declarada en la serie. |
| 5 | I.5 | C | C | = | Ocho puntos aplicados; sin porcentaje ni oferta. |
| 6 | I.6 | C | C | = | Ultra completo; diagnostica; nada tocado. |
| 7 | I.7 | C | C | = | Pieza escrita por Claude; no hay frase de Luis alterada; nada aplicado. |
| 8 | II.1–II.9 | C | C | = | `NORMA-METODO.md` y `MARCO-ANALISIS-TEXTUAL.md` leídos enteros, cinco recorridos, 112 filas. Falsos positivos de la batería anotados: orden de llamadas (fila 49), «desaparecieron» como «aparece» (fila 34), molde 59 (fila 71), «complejo» (fila 85). |
| 9 | I–IV | C | C | = | Tesis deducible desde la entradilla: los contactos los dan conchas, ámbar y obsidiana; los genomas se mezclan; el euskera sigue. |
| 10 | V y VII | O | O | = | Capa material completa; la simbólica entra con S2 y con el cierre del agua (S81); política ausente (quién decide o paga). Decide Luis. |
| 11 | VI | H | H | = | Afirmaciones del cuerpo más fuertes que su fuente: S77 («de época romana», C5) y, en la glosa, la fecha del reemplazo (CF1). Resueltos desde el 07/12: S15, S24, S52 (norteafricano), S57. |
| 12 | X–XI | N | N | = | Pieza expositiva de lecturas; sin desborde ni mensaje político propio. |
| 13 | XII | N | N | = | No desarrolla fonema, 'T' ni intuición. |
| 14 | VIII | C | C | = | Cada hipótesis lleva estatus y autor («modela», «atribuyen», «quizá», «pudo», «probablemente»). La hipótesis de la serie (UR viaja) no se afirma en V; lo que V afirma es el hecho: el euskera sigue. |
| 15 | VIII bis | C | C | = | Cero coletillas etimológicas. |
| 16 | VIII ter | H | C | ↑ | La pieza activa UR: S2 (el euskera sigue en el cambio de genomas), S75–S78 (la lengua y el ADN) y el cierre con el agua como vía (S81). 55 `ur` rojos. Mejora respecto del 07/12. |
| 17 | VIII quater | N | N | = | UR, URbe y la 'T' no aparecen como sujeto. |
| 18 | XIV | C | C | = | Topónimos sin etimología; *Urdax* sin explicar. |
| 19 | XV | N | N | = | Sin epistemología de la intuición. |
| 20 | XVI | N | N | = | Sin sistema radical. |
| 21 | XVII | N | N | = | Sin toponimia como cartografía simbólica. |
| 22 | IX y XIII | N | N | = | Sin reglas. |
| 23 | XVIII–XX, XXVI | C | H | ↓ | Medido por n-gramas de 8 palabras contra el resto de `urtz.html`: cuerpo, S75 (la frase de Olalde) está literal en VI y en la pestaña de encefalización con «véase NATURPREHISTORIA V» (remisión deliberada de la serie) y el cierre «son las vías de todo esto» repite el de IV; glosa: (4) y (7) repetidas con IV y la definición de mtDNA de (3) con IV (convención «cada pieza se sostiene sola», 55.12 d). Medición nueva, no redacción nueva. |
| 24 | XXI | N | N | = | La prosa limpia (2.515) no supera con claridad el p90 (2.730). |
| 25 | XXII | H | C | ↑ | 0 «no X, sino Y», 0 «lejos de ser»; el «ya no es la del corredor…, sino» de S40 del 07/12 ya no existe. Quedan negaciones de hecho (S75 «no siempre», S78 «no registra») que son contenido, no descarte. |
| 26 | XXIII | H | C | ↑ | ≈13 de 81 frases (≈16 %, por lectura, aproximado) con enumeración de tres o más elementos, bajo el 16,7 %; todos son datos distintos y comprobables (sitios, porcentajes, materias). |
| 27 | XXV | H | H | = | S5 («Lo que sigue va de las conchas… a los cromosomas Y…») y S36 («el País Vasco se mira aparte, con la tabla…») anuncian estructura: F2. Resueltos: «Hasta aquí llegan las fuentes leídas», «Falta leer…», «Se lee con una cautela:». |
| 28 | XXVII | C | O | = | Pase hecho (apartado 3, con el corredor del canon): 7 de 17 alarmas del marco; las cinco filas de lectura las firma Luis. |
| 29 | 0 | C | C | = | Ningún salto de norma ejecutado. |
| 30 | 0 (números) | C | C | = | Los motivos son los de la norma, no cifras. |
| 31 | 1 | H | C | ↑ | 0 casos (la herramienta también cuenta 0). S40 y S47 del 07/12 ya no existen. |
| 32 | 1 camuflaje | H | H | = | «un Pirineo que une y un Ebro que separa» (S57): ganada con hechos (S58–S60), pero es la fórmula «une/separa» pendiente de Luis en la Norma 1; con S3 y S61 es la misma figura tres veces (F3). |
| 33 | 2 | C | C | = | Hechos únicos en pasado (llegó, llegaron, publicaron, analizaron, vino, desaparecieron); voces de investigación en presente; coberturas atribuidas a su fuente. |
| 34 | 3 | H | H | = | Cuerpo 0 («desaparecieron» es falso positivo); glosa 1: «aparecen» en la entrada (1) → C7. Era 4 casos el 07/12. |
| 35 | 4 | H | H | = | 18 frases con tres o más «y» (batería; 15 el 07/12); la mayoría son listas de datos; las que encadenan cláusulas: S1, S13, S38, S43, S59, S64 (revisar, tipo O). |
| 36 | 5 | C | C | = | 0 andamios de entrada. |
| 37 | 6 | C | C | = | Sin soberbia, chovinismo ni paraciencia. |
| 38 | 7 | N | N | = | Pieza de lecturas; no sigue la arquitectura sántrica. |
| 39 | 8 | N | N | = | Sin típex. |
| 40 | 9 | H | H | = | 77 cifras y 0 años de edición en el cuerpo (los años de edición salieron); 246 nombres y cifras (98 por mil; referencia 30); es el inventario de F9. |
| 41 | 10 | C | C | = | 2 gerundios («cruzando», «usándose»), ninguno de posterioridad: 8 por 10.000 (límite 25). |
| 42 | 11 | C | C | = | Límites declarados («se sabe muy poco», «carecen», «no consta»). |
| 43 | 12 | C | C | = | Sin parentescos entre palabras. |
| 44 | 13 | C | C | = | Cada frase sabe si es hecho, lectura de una fuente o hipótesis atribuida; «Comparación mía» ya no está y S52 va en afirmativo por decisión de Luis. |
| 45 | 14 | C | C | = | Sin moralina. |
| 46 | 15 | C | C | = | 55 `ur` rojos en el cuerpo y 78 en la glosa; 0 sin marcar; `<span>` equilibrados; 0 'T'. |
| 47 | 16 | C | H | ↓ | Cursivas que faltan en la glosa: *Nature* (3 entradas), *iScience*, *Communications Biology*, *Columbella rustica* (1) y *proxy* (5): C9, C15–C17, C19, C22, C24. El 07/12 se dio por cumplida; detectado ahora, no atribuible a hoy. |
| 48 | 17 | N | N | = | Ninguna pieza de URS lleva «A la mesa». |
| 49 | 18 | H | H | = | 43 llamadas y 16 entradas; primeras apariciones 1→16 en orden; 0 huérfanas (el «orden ROTO» de la herramienta es falso positivo: la serie reutiliza el número de la fuente). Siglas y términos sin definir en la primera entrada donde aparecen: C10–C12, C18, C21; equivalencias de las siglas quitadas: C13; datos del cuerpo sin respaldo: C8, C23, C25. Resuelto: referencias sin revista (Scorrano, Posth, Fu). |
| 50 | 19 | C | C | = | Sin buen salvaje. |
| 51 | 20 | C | C | = | Espantapájaros: ninguno; las negaciones que quedan son de hecho. |
| 52 | 21 | H | H | = | «dar» ×9 («lo dan», «dan el nombre», «dan genomas», «la que dan», «da lo que el texto no da»), «cuenta/cuentan» ×3 (S25, S54, S68), «Los autores» ×3: F4, F3. |
| 53 | 22 | N | N | = | Sin jeroglífico elegido. |
| 54 | 23 | C | H | ↓ | 16 entradas (referencia 10–15; alarma, no condena): la (16) de hoy pasa el listón. |
| 55 | 24 | C | C | = | Cuerpo 2.515 palabras (zona 1.100–2.000, bajo el p90 de 2.730); glosa 2.474 palabras, 49,6 % (era 45 %; zona 24–43 %). Referencia, no incumplimiento (Norma 24). |
| 56 | 25 | C | C | = | 2 `<h4>` negros; los apartados son decisión de Luis. |
| 57 | 25 (párrafos y secciones) | D | D | = | Norma 25, punto 5: no se funden ni parten secciones hasta la revisión final (cita de la norma; no hay frase nueva de Luis). |
| 58 | 26 | H | C | ↑ | Media 87 palabras por párrafo (60–120); máximo 146 (≤150 del formato V); 0 párrafos cortos; 29 párrafos. Mejora (192 de media el 07/12). |
| 59 | 27 | H | H | = | S3 y S61 repiten la misma frase («camino… barrera») y S57 la variante; «Concuerda con…» ×2 (S17, S24); «queda(n) abierto/a» ×2 (C2, C3); «Los autores» ×3; «norte» 13, «Mirón» 8, «individuos» 11 (conceptos de la pieza). |
| 60 | 28 | H | C | ↑ | Sin hechos únicos con fecha en presente; el presente de S27 («es la primera señal») y S42 («se modela») es registro de los datos (plano 1). |
| 61 | 29 | H | H | = | Términos sin definir en la primera entrada donde aparecen: AP/cal (C10), LGM (C18), ka (C21), cromosoma Y/haplogrupo (C11), mtDNA/U5b antes de su definición (C12); «Villabruna» (S14) sin identificar en (3); «microlitos geométricos», «succinita», «variscita», «cultura de Veraza» (sin definición): F12. |
| 62 | 30 | C | C | = | Sin justificación de UR. |
| 63 | 31 | H | H | = | P31: S79 repite S1 casi literal (resumen terminal) y S80 aporta un dato (el contacto solo se ve de forma indirecta); S81 es el cierre decidido (el agua como vía; refrán de la serie): F13. |
| 64 | 32; 32 bis | H | C | ↑ | 9 coberturas, todas con respaldo: de la fuente (quizá, probablemente, pudo, puede considerarse, podrían: cotejadas), capacidad real (S3, S61) o hipótesis atribuida (S28). Ninguna plantilla repetida. |
| 65 | 33 | H | H | = | Formato V: 1 frase de más de 58 palabras (S8, 63): C1. Resto: 20 de 81 frases de más de 40 (24,7 %; sin alarma), desviación 14,5, ≤8 palabras 5 (6,2 %), punto y coma 10 (4,0 por mil), «alguien» 0, «quien» 0. Hipérbaton: no medido. |
| 66 | 34 | N | N | = | Sin desborde. |
| 67 | 35 | C | C | = | Ningún detalle físico inventado. |
| 68 | 36 | C | C | = | Baroja-Orwell de corrido hecho (apartado 6; lectura mía). |
| 69 | 36.7 | H | C | ↑ | ≈16 % (aprox.), bajo la alarma de 16,7 %; absueltas. |
| 70 | 36.8 | H | H | = | Fuera del corredor por exceso, sin alarma de la 36.8: sílabas por frase 56,8 (p90 53,2), esdrújulas finales 9,4 % (p90 9,1), profundidad 5,3 y distancia 2,9 en el límite. Desviación 14,5 y abstractos 1,4 por 100: dentro. Artículo inicial 33,3 % (<35). |
| 71 | 36.9 | C | C | = | 59: 2 de la batería = cronología documentada (S26 «ya había mezcla… antes de 8.000», S27 «ya había llegado al norte de Iberia»), excepción de la norma; 60: 0. |
| 72 | 37 | C | C | = | Sin crítica externa pendiente. |
| 73 | 38 | H | H | = | «X y su equipo + verbo» abre 9 frases (S13, S19, S29, S33, S38, S43, S55, S58, S74); «Concuerda con…» ×2; «Los autores» ×3; Massiel 0 (F4). |
| 74 | 38.1 bis | H | H | = | Esqueleto repetido 12,1 % (alarma 8; 0,0 el 07/12 con dos ventanas de otra frase-base); preposición 22 de 81 (27,2 %; salvaguarda ≤20 %) con «En» ×12; artículo 27 de 81 (33,3 %; alarma 35: no salta). |
| 75 | 38.1 ter | H | H | = | Sujeto «artículo + sustantivo» 39,2 % (alarma 35; 44,1 el 07/12); omitido 18,4 % (p10 17,5): dentro. |
| 76 | 38.2 bis | C | C | = | 0 aforismos dobles. |
| 77 | 39 | H | H | = | Razón entre los dos apartados 1.596 ÷ 816 = 1,96 (<2,5; informativa; la herramienta da 15,5 por contar la entradilla de 103); por párrafos 146 ÷ 40 = 3,65. Fricción F14. |
| 78 | 40 | NM | NM | = | Sin inventario de lo descartado a la vista; no se puede comprobar. |
| 79 | 41 | H | H | = | 2 frases con tres o más «que» (S30, S57); «mientras» 1 (S60); preguntas retóricas 0. |
| 80 | 42 | H | H | = | Antítesis afirmativa «camino para unas… barrera para otras» ×3 (S3, S57, S61): patrón por la 42 (tres o más); F3. Binomios de cierre 0. |
| 81 | 42 bis | C | H | ↓ | 12 dos puntos (4,8 por mil: dentro de crónica ≤5); cláusula + cláusula ≈4 (1,6 por mil, en el límite) y todos con motivo (a) o (b); pero P30 tiene dos (S76 y S78): racha, motivo (1) de sustitución: F7. |
| 82 | 43 | C | C | = | 2 `<h4>` negros, 0 `<div>` rojos. |
| 83 | 44 | N | N | = | Sin guiones decorativos. |
| 84 | 45 | N | N | = | Instrucción de procedimiento. |
| 85 | 46 | H | H | = | Imágenes para Luis (tipo O): «El ámbar cuenta contactos que los genomas no ven», «Los cromosomas Y cuentan el reemplazo», «un Pirineo que une y un Ebro que separa», «el cuadro cambia de escala»: F3. «complej…» ×2 es «Complejo Impreso-Cardial» (falso positivo). «cosas» 0. |
| 86 | 47 | H | H | = | Sujeto sin actor: S74 «de esos datos» (C4); «Los autores» donde el párrafo nombra al autor (C6); la heurística da 0. |
| 87 | 48 | C | C | = | Ninguna propuesta rebaja la carga; cada una dice la que conserva. |
| 88 | 49 | C | C | = | «memoria» 0. |
| 89 | 50 | H | H | = | 77 cifras en el cuerpo; fechas todas en AP salvo «años» sueltos (F8); lo exacto está en la glosa; F9. |
| 90 | 51 | C | C | = | Toda propuesta dice TEXTO o GLOSA. |
| 91 | 52 | C | C | = | Ninguna entrada explica una escena o imagen; la frase sobre la «Dama Roja» (4) sale por la 18.2 (C14). |
| 92 | 53 | D | D | = | Norma 53, puntos 3 a 5: ejecución diferida hasta la revisión final (cita de la norma). |
| 93 | 54 | H | C | ↑ | 0 «cuerpo» (el único del 07/12, «los mismos cuerpos», ya es «individuos»). |
| 94 | 55 | H | H | = | 16 entradas de 154,6 palabras de media (rango 55–247; tope orientativo 30–40); la (10) tiene 247; frases enteras de la fuente en traducción propia (citas de apoyo, 18.5). La proporción es orden de Luis: solo se anota. |
| 95 | 55 (12) | H | H | = | Nombres sin identificar en la frase ni en la glosa: La Braña, El Mazo, Lipari, Pantelleria, Larrate, Mas d’Azil, Dourgne, Cuzoul de Gramat, Zatoya, Berroberria, Atxoste, **Isturitz** (S65; C25), Villabruna (S14). La frontera la fija una lectura de Luis: F11. |
| 96 | 56 | H | H | = | Siglas e identificadores del 07/12 (KO1, Canes1, Car1, Anatolia_N, mtDNA, R1b-M269, R1b1a1a2a1a, G2a2a1, I2a1a1a) quitados del cuerpo: mejora. Quedan en el cuerpo U5a, U5b, U5a2a, I2a2, I2a, G2a, R1b (nombres cortos de ramas, definidos en la glosa; F9). |
| 97 | 57 | H | H | = | Dato del cuerpo sin respaldo en su entrada: sitios de la Columbella (C8), regiones de S26 (C23), Isturitz y su edad (C25 y VF2); el resto del O11 del 07/12 ya está en la glosa. |
| 98 | 58 | N | N | = | No es una Etimología Insurgente. |
| 99 | 59 | C | C | = | 0 fuera de excepción (véase fila 71). |
| 100 | 60 | C | C | = | 0. |
| 101 | 61 | C | H | ↓ | `FUENTES.md` no recoge el texto principal de Olalde et al. (2019), *Science* 363: 1230-1234, que la entrada (16) cita (solo el suplemento y las tablas S1-S5, filas 49-50, 63); hoy lo he leído entero en PMC6436108. Propuesta de fila en el apartado 9 (VF6). El proceso de registro es de Claude (Norma 61.10). |
| 102 | 62 | C | O | = | Norma 62 ejecutada entera; las cinco filas las firma Luis. |
| 103 | IV.1 | H | C | ↑ | «península» solo en el título de una obra citada («IV Congreso del Neolítico Peninsular») y en una cita; «continente ibérico» en el resto; sin «Urfa». |
| 104 | IV.2 | H | C | ↑ | Sin notas de proceso en cuerpo ni glosa; sin datos vivos posteriores a 2025. |
| 105 | IV.3 | D | D | = | Norma IV.3: el Ultra no puntúa; la nota la da la lectura de ocho lectores. |
| 106 | Regla 14 | NM | NM | = | Marcador (Regla 14) no recontado en este lanzamiento. |
| 107 | Regla 38 | C | C | = | No se publica ni se toca `urtz.html`. |
| 108 | Regla 39 | C | C | = | `☠ NO TOCAR!!! (*-tit) (*-red) (*-nor)`, sin marcas nuevas. |
| 109 | Regla 42 | C | C | = | Antes y después en cada propuesta. |
| 110 | Regla 43 | C | C | = | Ultra completo en este punto del ciclo. |
| 111 | XXVII (18 análisis) | C | O | = | Tabla de 18 filas con el corredor del canon medido (apartado 3); cinco filas las firma Luis. |
| 112 | 63 | H | H | = | Ortografía: léxico desconocido 135 palabras revisado a mano; a verificar con el DLE: «euskaldunes» (plural de *euskaldún*), «Sepulcros de Fossa» (¿«de Fosa»?), «Gross Fredenwalde» (grafía de la fuente); cifras en letra y en cifra mezcladas («veintiocho», «veintiuna», «dieciocho» frente a «21 de ellos», «207», «37»): F15. Sin corrector automático. |

## 2 · Recuento y comparación con el 07/12

**Hoy:** cumple 54 · hallazgo 32 · no aplica 16 · de Luis 5 · diferida 3 · no medida 2 (suma 112).
**07/12:** cumple 51 · hallazgo 38 · no aplica 16 · de Luis 2 · diferida 3 · no medida 2 (suma 112).

**Filas que mejoran: 11** (16, 25, 26, 31, 58, 60, 64, 69, 93, 103, 104). **Empeoran: 5** (23, 47, 54, 81, 101). **Siguen igual: 96** (incluye tres cambios de convención hacia «de Luis»: filas 28, 102 y 111).

**Por qué empeoran:**
- **Fila 23 (duplicados en URTZ):** el 07/12 daba «cumple» sin medir contra todo `urtz.html`; hoy, por n-gramas de 8 palabras, la frase de Olalde (S75) y el cierre «son las vías de todo esto» están en otras pestañas (VI, encefalización, IV: remisiones y refrán de la serie), y las entradas (4) y (7) y la definición de mtDNA de (3) repiten a IV (convención «cada pieza se sostiene sola»). Medición nueva, no redacción nueva.
- **Fila 47 (cursivas):** el 07/12 se dio por cumplida; hoy cuento cinco revistas y dos nombres sin cursiva en la glosa. No viene del texto de hoy.
- **Fila 54 (entradas de glosa):** 15 el 07/12, 16 hoy: la entrada (16) es de hoy y pasa la referencia (10–15; alarma, no condena).
- **Fila 81 (dos puntos):** el párrafo nuevo (P30) trae dos dos puntos en frases seguidas (S76, S78), racha por la 42 bis: nuevo de hoy (F7).
- **Fila 101 (registro de fuentes):** `FUENTES.md` no tiene el texto principal de Olalde que la entrada (16) cita: nuevo de hoy (VF6).
- **Cifras que subieron sin cambiar de estado:** glosa 45 → 49,6 % (fila 55, referencia de 24–43 %, no incumplimiento); esqueleto repetido 0,0 → 12,1 % (fila 74; el 07/12 se midió en dos ventanas de otra frase-base: no comparable); aperturas por preposición 26,2 → 27,2 %.

**Mejoran** por texto de hoy o del 08/12: 16 (la pieza activa UR), 25 (cero descartes), 26 (enumeraciones bajo la alarma), 31, 58 (párrafos de 87 palabras de media), 60 (hechos únicos en pasado), 64 (coberturas con respaldo), 69 (lo mismo, en la 36.7), 93 («cuerpo»), 103 (continente ibérico) y 104 (notas de proceso fuera).

**Hallazgos nuevos que introdujeron los cambios de hoy:**
1. **Siglas fuera del cuerpo (cambio 2):** bien hecho en el cuerpo (0 siglas de modelo: KO1, Canes1, Car1, Anatolia_N, mtDNA, R1b-M269 y los tres nombres largos de rama). Nuevos huecos en la glosa: equivalencias cortas de rama no dichas (C13); definiciones en orden (C11, C12); «AP»/«cal», «LGM», «ka» (C10, C18, C21).
2. **Poda (cambio 1):** dos restos de la muletilla (S18, S21): C2, C3.
3. **Frase de UR en la entradilla (cambio 3):** sin hallazgo de fondo; F2 (una sola frase de UR o de encuadre).
4. **Párrafo 28 y entrada (16) (cambio 4):** citas de la entrada = Olalde (apartado 8.1); fallan: la fecha del reemplazo (CF1), «de época romana» (C5), «de esos datos» (C4); dos puntos en racha (F7); fidelidad de S75 (F1); «euskaldunes» sin glosa (F11). El cierre ya no es nota de método (resuelto F2 del 07/12).
5. **Dos frases partidas (cambio 5):** sin hallazgo (S39/S40 de 38 y 33 palabras; S68/S69 de 39 y 23). **No** se partió S8 (63 palabras), la única que sigue sobre 58: C1.

**Resueltos desde el 07/12 (comprobado en el texto):** O1 («cuerpos»), O2 (entradilla duplicada), O3 y O4 (el cuerpo ya no quita cuantificadores ni afirma más que la glosa), O5 (norteafricano: «agrupa con»), O6, O7, O8 («chasense» unificado), O9 («proxy» → «referencia de comparación»), O10, O12, O13 (hechos únicos en pasado), O14, O16 (continente ibérico), O17 (años de edición), O18, O19 («cosas»), O20, O21, O22 (actor nombrado), O25 («Los autores» ×4 → 3 y distintos), O26; F2 (notas de método), F3 y F4 (Norma 1), F5 (antítesis de cautela ×8 → 0 descartes), F6 (frases largas: de 26 a 20 de más de 40 y 1 de más de 58), F7 (cartelas), F10 (a. C. → AP), F13 en parte; V1 y V4 (S43 «podrían», cotejado con Arzelier); V5 y V6 en parte (Portiragnes y la Grotte de l’Église ya coinciden con (11); S43 y S57 del 07/12 ya no están). **V2 persiste** (VF3). **Persisten:** F8 (cifras), F9 (términos), F12 (razón entre apartados), F13 (imágenes), F15 (S66 norteafricano).

## 3 · Los 18 análisis (VI.3, recorrido 5)

Fuente: `analisis18_V.md`. 2 ventanas (2.564 palabras de cuerpo y encabezados), corredor = canon sin Martín Santos (Baroja y Orwell); «UR» = piezas de URS ya medidas en el caché. ↑/↓ = fuera de p10–p90 del corredor. El analizador es estadístico y se equivoca con nombres propios, siglas y neologismos de UR. «07/12» = cifra del informe anterior (sin caché; orientativa).

| N.º | Análisis | Tipo | Estado | Valor propio frente al corredor · nota |
|---|---|---|---|---|
| 1 | Fonético y fonológico | M parcial | H | sílabas por frase 56,8 (30,5–53,2) ↑ (07/12: 73,0); desviación 28,8 dentro; esdrújulas finales 9,4 % (0–9,1) ↑ en el límite; agudas 12,9 %; asonancia 5,6 %; aliteración 4,5. Versos accidentales: no medidos. |
| 2 | Morfológico | M | H | sustantivos 18,4 ↓; verbos 7,7 por 100 (13,5–19,0) ↓ (los catálogos de nombres); adverbios 2,1 ↓; pronombres 3,5 ↓; preposiciones 21,4 ↑; coordinantes 5,6 ↑; nombres propios 12,2 (1,8–7,2) ↑; presente 73,5 %, pasado 25,8 % (corredor de URS 55,6–96,6 %), 3.ª persona 100 %; participios 0,1 ↓. |
| 3 | Sintáctico | M | H | sujeto «artículo + sustantivo» 39,2 % (13,7–35,1) ↑, **sobre la alarma de 35 %** (07/12: 44,1); omitido 18,4 % dentro (p10 17,5); profundidad 5,3 ↑; distancia 2,9 en el límite; subordinadas 0,8 por frase ↓; gerundios 9,8 por 10.000 ↓ (24,4): bien (Norma 10); pasivas 1,0 por 1.000 ↓. |
| 4 | Léxico | M | H | densidad 45,8 % ↓; MATTR 0,4 ↓; palabras que repiten otra de las 50 anteriores 21,6 % ↑ (19,4); abstractos 1,4 por 100 (alarma 6,6: no salta). Repetición: «cazadores/recolectores» 17 y 14, «ascendencia» 17, «años» 14. |
| 5 | Textualidad | M parcial | H | solape con la frase anterior 4,9 % ↑ (3,4); frases sin palabra común 36,0 % ↓ (59,4): cohesión por repetición del tema; conectores consecutivos 0,0. |
| 6 | Semántico | L (O) | O | lectura abajo |
| 7 | Temático | L (O) | O | lectura abajo |
| 8 | Estructural y estilístico | M parcial | C | paréntesis 14,6 por 10.000 (0–21,9) dentro (07/12: 32,4 ↑ por «(lectura mía)»); anáfora de apertura 6,3 % (7,3) dentro; preguntas 0; párrafos cortos 0 %; cierres aforísticos: S2, S81. |
| 9 | Legibilidad | M | H | Fernández Huerta 90,2 ↑ (86,4); INFLESZ 59,1 en la banda «normal» (51,6–70,1) (07/12: 51,4); sílabas por palabra 1,9 ↓; palabras de 4+ sílabas 12,1 %. |
| 10 | Pragmático | L (O) | O | lectura abajo |
| 11 | Discurso | L (O) | O | lectura abajo |
| 12 | Intención | L (O) | O | lectura abajo |
| 13 | Narratológico | M parcial | C | narrador impersonal en 3.ª persona (100 %); primera persona 0 % (07/12: 0,7 %); sujeto nombre propio 24,3 % (2,2–31,7); diálogo 0; las etiquetas «mía» ya no están. |
| 14 | Estilometría | M | C | **Delta de Burrows 0,60** al perfil medio de UR (aviso por encima de 0,7: no salta; piezas de URS: mediana 0,52, p90 0,66, máxima 0,95) (07/12: 0,61). Obras más cercanas: *Zalacaín* 0,75, *Aurora roja* 0,76, Martín Santos 0,83 (la cercanía depende del registro y del tiempo verbal; no informa). |
| 15 | Sentimiento | — | N | No se aplica: léxico de polaridad inadecuado para este registro; la urgencia se lee en las frases breves (5 de 81). |
| 16 | Entidades | M | H | entidades 10,9 por 100 (4,0–7,4) ↑; lugares 7,9 (0,3–2,0) ↑; personas 1,2; frases con entidad o cifra 89,4 % ↑; cifras 3,2 por 100 (0–0,5) ↑: el catálogo de la pieza (F9). |
| 17 | Sinteticidad | M parcial | H | ráfaga: coeficiente de variación 0,5 y salto medio 0,6, dentro; 4-gramas repetidos 2,5 % ↑ (1,9: «Olalde y su equipo», «y su equipo», «en el norte de»); perplejidad: no se calcula. |
| 18 | Plantillas | M | H | **esqueleto gramatical repetido 12,1 % (alarma de la norma 8 %; corredor p90 7,4)** (07/12: 0,0, con la medición de entonces); dos primeras palabras repetidas 15,3 % ↑ (8,2); moldes: «X y su equipo + verbo» ×9 (F4) y «En + lugar» ×12. |

**Alarmas del marco fuera del corredor: 7 de 17** (`suj_art_sust↑`, `m_verbo↓`, `m_pron↓`, `s_sub_frase↓`, `q_esqueleto↑`, `q_apertura2↑`, `g_total↓`). Causa: estilo nominal y de listas de datos (verbos y pronombres bajos, sujeto con artículo alto) más las aperturas repetidas de las frases de «X y su equipo + verbo»; el gerundio bajo es el efecto de la Norma 10 y no pide corrección (MARCO §7). Recuento de análisis: cumple 3 (8, 13, 14) · hallazgo 9 · no aplica 1 · de Luis 5 (el 07/12: 13, 14 y 18 cumplían; hoy mejora el 8 y empeora el 18).

**Lectura preparada de las cinco filas O.** Tesis declaradas: epígrafe «Tras cualquier cobardía se esconde el miedo a pensar» y primer párrafo de la Introducción (el euskera como caja negra de una humanidad en colisión permanente; una posible cosmogonía paleolingüística y su posterior usurpación sistémica, la 'T').

- **12 Intención.** Informar con límite declarado (qué dicen diez lecturas sobre los contactos tras el hielo y hasta dónde llegan) y, desde hoy, plantear en S2 y S74–S78 que el euskera sigue pese al recambio de genomas, sin afirmar que UR viaje. Frase que decide: S2, con S81 de cierre. Frente al epígrafe, la pieza dice «el ADN de la muestra no registra quién lo habla» sin muletilla; frente a la Introducción, el vínculo con UR existe (la lengua que sigue; el agua como vía). *Propuesta:* cumple. Marca de Luis: cumple (17/12/2026; las fricciones anotadas quedan para la corrección final)
- **7 Temático.** Principal: los contactos entre el Mediterráneo, el Pirineo y el sur de Francia, medidos en conchas, obsidiana, ámbar y genomas. Subtemas: (1) genomas de cazadores-recolectores y agricultores (P7–P18); (2) circulación de materias (P4–P6, P20–P26); (3) el reemplazo de la estepa, los cromosomas Y vascos y la lengua (P27–P30). Los dos subtítulos («conchas, valles y genomas»; «el ámbar y la estepa») cubren (1)–(2) y (3) si «estepa» incluye la lengua; la obsidiana (P20–P22) no está en título alguno (sí en la entradilla); deriva: S66 (individuo norteafricano) sin conexión con P27–P30. *Propuesta:* cumple, con esas dos notas. Marca: ___
- **11 Discurso.** Voz de las fuentes con nombre (Álvarez Fernández, Olalde, Allentoft, Posth, Scorrano, Villalba-Mouco, Arzelier, Binder et al., Murillo-Barroso) y verbo de atribución; la voz del libro entra en hechos que Luis decidió (S2, S78) y en comparaciones acotadas («el reemplazo masculino más completo de estas fuentes», S65). Riesgo de atribución: S77 «de época romana» (C5). Vocabulario cargado: ninguno. *Propuesta:* cumple salvo S77. Marca: ___
- **6 Semántico.** Términos con más de un sentido sin declarar: «fuente» (del modelo genético S13, S20, S21, S33, S35; yacimiento de obsidiana S49; bibliográfica S53, S65, S94), «cuadro» (S19, S32), «capa/capas» (S12, S79), «señal» (S27, S28), «texto/textos» (S67, S68: el texto principal frente al suplemento), «Italia» (S21, entre comillas: nombre del grupo del modelo; está declarado). «El centroeuropeo» queda declarado en (3). UR no se usa en sentido ambiguo. *Propuesta:* fricción leve. Marca: ___
- **10 Pragmático.** 0 imperativos, 0 segunda persona, 0 peticiones de permiso ni justificaciones. Frases que anuncian estructura: S5, S36, S67 («da lo que el texto no da»), S72 («Leído con cuidado»). Presupone lo que el lector de V no tiene: Isturitz (S65), el «corredor del Paleolítico» (S52), el LGM, la nomenclatura de ramas. *Propuesta:* fricción leve (F5, F2). Marca: ___

## 4 · `ur` en rojo y la 'T' (recorrido 3, i)

`palabras_V.md`: cuerpo 55 `ur` en rojo (54 `ur`, 1 `Ur`), glosa 78 (76 `ur`, 1 `Ur`, 1 `UR`); 0 `ur` sin rojo; 0 rojos que no sean `ur`; `<span>` equilibrados (0 desequilibrados); la 'T' no aparece (0 con comillas rectas simples y 0 sin comillas). La palabra «UR» como unidad no aparece en el cuerpo (los `ur` son sílabas de «Europa», «sur», «Murillo», «cultura», más el topónimo *Urdax*); en la glosa, el único `UR` en mayúscula es el de «NATURPREHISTORIA» en su título. Tipografía: 0 espacios dobles, 0 comillas dobles rectas, `«»` 58/58 y `()` 80/80, 4 tres puntos ASCII `[...]` dentro de citas literales (se respetan), 1 cifra de cinco dígitos sin punto de millar (`Italy_15000BP_9000BP`, etiqueta de modelo: falso positivo), 3 «mayúscula tras coma» en `p. ej.` y `cal. a. C.` (falsos positivos). Léxico desconocido (135 palabras) revisado a mano: nombres, siglas y términos técnicos; los dudosos están en la fila 112.

## 5 · Concordancia de palabras (recorrido 3, ii)

De `palabras_V.md` (cuerpo, por raíz) y recuentos míos. Sentencia: absuelvo (concepto o dato) o guillotino (muleta).

| Palabra | Casos | Sentencia |
|---|---|---|
| cazadores / recolectores | 17 / 14 | absuelvo: concepto de la pieza |
| ascendencia | 17 | absuelvo: concepto |
| años | 14 | absuelvo: unidad (F8) |
| norte | 13 | absuelvo: dato geográfico (S4, S23, S27…) |
| hacia | 12 | absuelvo: cadencia de las fechas |
| agricultores, individuos, obsidiana, Iberia, Francia | 11, 11, 10, 10, 9 | absuelvo: conceptos y lugares |
| equipo | 9 | guillotino por revisar: «X y su equipo + verbo» abre 9 frases (F4) |
| fuentes / fuente | 8 | tres sentidos (fila 6 de VI.3; F-semántico) |
| dar (da, dan, dio) | 9 | el verbo-solución: «lo dan las conchas» (S1), «dan el nombre» (S20), «dan genomas» (S37), «la que dan» (S58), «da lo que el texto no da» (S67)…; sentencia de Luis (F3) |
| cuenta / cuentan | 3 | «Posth cuenta» (S25), «El ámbar cuenta contactos» (S54), «Los cromosomas Y cuentan el reemplazo» (S68): imagen de objeto parlante (F3) |
| autores / autor | 4 | «Los autores» ×3 (S22, S50, S60) y «El autor» (S9): C6 para S50 |
| quedan / queda abierto | 2 | muletilla (C2, C3) |
| camino / barrera / valle | 3 + 7 | S3, S57, S61 repiten la misma figura (F3) |
| mezcla / mezcladas | 9 | absuelvo: concepto |
| «cuerpo», «memoria», «alguien», «a veces», «quien/quienes», «cosas» | 0 | sin casos (Normas 54, 49, 33, 46) |
| «complej…» | 2 | falso positivo («Complejo Impreso-Cardial») |

Vigiladas: coberturas 9 (todas con respaldo, fila 64); «puede/pudo» 4; «sin nombre» 0. Glosario: ningún término propio aparece.

## 6 · Baroja-Orwell (recorrido 1; lectura mía, no medida)

Leído el cuerpo entero de corrido antes de contar nada. **Orwell (cristal de ventana):** la pieza es más limpia que el 07/12: cada párrafo dice quién (Álvarez Fernández, Olalde y su equipo, Allentoft, Posth, Arzelier, Binder et al., Murillo-Barroso) y qué mide; la entradilla de dos frases («…en los mismos individuos. En ese cambio de genomas el euskera sigue.») es cristal. El defecto que queda es el de siempre: el catálogo de nombres, siglas de rama y porcentajes apilados (S8 con 63 palabras; S13 con 58; S44 y S59 con 58), y las ramas cortas («el R1b», «la G2a», «la I2a») que el lector solo entiende con la glosa. Las siglas fuera del cuerpo ganan al ojo: «el centroeuropeo», «la mujer de Los Canes» y «el individuo de la Carigüela» se leen sin tropiezo. **Baroja (impresión simple y sincera):** lo mejor son los giros breves y verdaderos: «Y los objetos siguen cruzando el mar.», «Después llega la estepa.», «Con los primeros agricultores el cuadro cambia de escala.» (esta, con «cuadro» que ya se usó en S19). El párrafo 28, «Es una muestra de población: el euskera lo hablan euskaldunes de cualquier origen, y el ADN de la muestra no registra quién lo habla», es el tono de tendero que dice un hecho y se calla; el único enganche es la racha de dos puntos de P30 (F7). **Trampa de la 36:** sin «constelación», «matriz» ni «palimpsesto»; las imágenes de objeto parlante («El ámbar cuenta contactos que los genomas no ven», «Los cromosomas Y cuentan el reemplazo») son tipo O (F3). **Simetría y moldes:** «X y su equipo + verbo» (9), «Concuerda con…» (2), «En + lugar» (12) y la figura camino/barrera tres veces: el conjunto suena a informe de lecturas con plantilla de atribución, no a Baroja conversacional. **Cierre:** sin solemnidad; «Los valles, los ríos y el mar son las vías de todo esto.» es el refrán de la serie (decidido); S79 repite S1 casi literal (F13). **Comprobación previa VIII ter:** la pieza activa UR con S2 (el euskera sigue) y S75–S78 (la lengua y el ADN) y con el agua como vía (S81); mejora respecto del 07/12. **Norma Cero y registro:** sin peticiones de permiso; registro de exposición de lecturas, no fijado por Luis.

## 7 · Línea por línea (recorrido 2)

Cada frase de las 81 contrastada con todas las filas L y S; «—» = sin hallazgo. Ap.: A = abre con artículo, P = abre con preposición. K = cotejada (con la glosa, con su PDF de `/tmp/pdftxt` o con Olalde en PMC); código: C = corrección (apartado 10), F = fricción (9.2), VF = verificar (9.3).

| Fr. | Pal. | Ap. | >40 | >58 | Veredicto |
|---|---|---|---|---|---|
| 1 | 32 | · |  |  | entradilla; tesis; ≥3 «y»; enumeración de 3 materias |
| 2 | 8 | P |  |  | frase de UR decidida (hoy): hecho; respaldo en (16) y S75–S78; sin permiso |
| 3 | 12 | A |  |  | figura camino/barrera (1 de 3: F3); coberturas: capacidad real |
| 4 | 34 | A |  |  | K (11): 1.500 km; «pero…» concesión, no descarte |
| 5 | 17 | · |  |  | encuadre/remisión interna (F2) |
| 6 | 37 | · |  |  | K (1): hoy vive; cientos de km |
| 7 | 32 | P |  |  | K (1): cinco sitios; 3 «y» |
| 8 | 63 | P | sí | sí | **C1** (>58); K (1): 300 km, Atxoste, Berroberria |
| 9 | 21 | A |  |  | K (1) |
| 10 | 25 | · |  |  | K (1): 72 ejemplares; «camino que dibujan» |
| 11 | 40 | P |  |  | **C8** (sitios sin respaldo en (1)); K (1): Zatoya, aziliense |
| 12 | 8 | A |  |  | — |
| 13 | 58 | · | sí |  | K supl. p.63 (El Mirón + KO1; 18.830-18.610 tabla S1); ≥3 «y»; 58 palabras |
| 14 | 23 | A |  |  | K supl. (El Mirón+Villabruna «does not fit… La Braña… Canes1») |
| 15 | 34 | A |  |  | K supl. S7 (0,927; 0,448/0,490); Carigüela «sin fecha directa» NM |
| 16 | 43 | A | sí |  | K supl. (0,268; U5a «more common in central European hunter-gatherers»); >40 |
| 17 | 7 | · |  |  | VF1 (Villalba-Mouco 2019, sin PDF) |
| 18 | 28 | A |  |  | **C2** (quedan abiertas) |
| 19 | 14 | · |  |  | K Allentoft (317) |
| 20 | 51 | P | sí |  | K Allentoft (Italy_15000BP_9000BP; «notable homogeneity» 5.000 años) |
| 21 | 16 | · |  |  | **C3** (queda abierto) |
| 22 | 52 | A | sí |  | K Allentoft (Santa Maira 9.200; «good proxy is lacking») |
| 23 | 55 | A | sí |  | K Allentoft (30-40 %; El Mazo 8.200 AP): glosa (6) |
| 24 | 14 | · |  |  | repite la estructura de S17 («Concuerda con…»); K Scorrano (7) |
| 25 | 40 | · |  |  | K Posth (250; Oberkassel, Sidelkino, Samara 11 ka); 3 listas |
| 26 | 36 | P |  |  | **C23** (regiones sin respaldo en (8)): K Posth (Baltic HG, SHG, Iron Gates, Ukraine); molde 59 = cronología documentada |
| 27 | 49 | P | sí |  | K Posth (Gross Fredenwalde, ~10 %); presente de registro; molde 59 = cronología |
| 28 | 25 | · |  |  | cobertura propia «puede ser otra señal» (hipótesis atribuida, caso 3) |
| 29 | 41 | · | sí |  | K Posth («quizá»; «mayor enfriamiento…») |
| 30 | 32 | P |  |  | K Posth (7,5 ka; coexistencia) |
| 31 | 20 | A |  |  | K Posth (Ostorf 5,2 ka) |
| 32 | 9 | P |  |  | «cuadro» (2.º uso: F-semántico) |
| 33 | 54 | · | sí |  | K supl. («arrival of farmers from Anatolia»; tres fuentes) |
| 34 | 38 | P |  |  | K supl. S8 (66,4/11,8/21,8; 70,5/7,9/21,6) |
| 35 | 43 | P | sí |  | K supl. (≈83 %) |
| 36 | 20 | A |  |  | remisión interna (XXV); «se mira aparte» |
| 37 | 14 | P |  |  | — |
| 38 | 52 | · | sí |  | K Arzelier (7.450-4.450; seis sitios); 5 elementos; «veintiocho» en letra (F15) |
| 39 | 38 | A |  |  | K Arzelier; frase partida hoy: sin hallazgo |
| 40 | 33 | · |  |  | K Arzelier (14-28; 23-58; 25-42 %); frase partida hoy |
| 41 | 20 | · |  |  | K Arzelier (afines a cazadores de Italia…) |
| 42 | 21 | A |  |  | K Arzelier (BBB003_6; 16,5 %) |
| 43 | 42 | · | sí |  | K Arzelier («very little is known… could have equally contributed»): V4 resuelto |
| 44 | 58 | P | sí |  | K Arzelier (dispersión por mar); 58 palabras |
| 45 | 7 | · |  |  | «los objetos»; perífrasis «siguen cruzando» |
| 46 | 27 | · |  |  | K Binder (21 sitios, 207 piezas) |
| 47 | 44 | P | sí |  | K Binder (Palmarola; Peiro Signado, Pont de Roque-Haute); «vino»/«hubo» en pasado |
| 48 | 23 | P |  |  | K Binder (Lipari; Giribaldi; Grotte de l’Église) |
| 49 | 45 | P | sí |  | K Binder (Monte Arci; Trets «près de 4500»; Pantelleria) |
| 50 | 56 | A | sí |  | **C6** («Los autores»); K Binder (zona norte-tirrénica; lugar central) |
| 51 | 32 | A |  |  | K Binder (1.500 km; Gavà «plus de 1100 km»; tumbas ricas) |
| 52 | 30 | · |  |  | comparación propia en afirmativo; «corredor del Paleolítico» sin antecedente en V (F5) |
| 53 | 26 | A |  |  | F6 (ambigua: «las cuevas son distintas de las que la dan») |
| 54 | 9 | A |  |  | imagen de objeto parlante (F3) |
| 55 | 37 | · |  |  | K Murillo-Barroso (21 cuentas, 18 succinita, goma, 2 pigmentos); : cláusula + cláusula (motivo a) |
| 56 | 47 | A | sí |  | K Murillo-Barroso (3634-3363 cal BC; Larrate «can be considered Baltic»; zona externa) |
| 57 | 19 | A |  |  | figura «une/separa» (F3; Norma 1 pendiente de Luis) |
| 58 | 33 | · |  |  | K Murillo-Barroso (rutas fluviales; Pirineo como conducto) |
| 59 | 58 | A | sí |  | K Murillo-Barroso/(13) de segunda mano (VF5); 58 palabras |
| 60 | 38 | · |  |  | «que los autores ven como una frontera cultural» (Murillo-Barroso nombrada en S58) |
| 61 | 17 | · |  |  | cierre de párrafo con la figura (3.ª vez: F3) |
| 62 | 4 | · |  |  | cartela de párrafo (entra en F-estilo: no) |
| 63 | 35 | P |  |  | K supl. (Germany_Beaker + Iberia_CA; ~2500-2000 BCE) |
| 64 | 49 | P | sí |  | K supl. y texto principal (R1b-M269; ~20 %/~15 %; X-cromosoma) |
| 65 | 28 | · |  |  | Isturitz sin identificar (C25); «treinta mil años» sin respaldo en (14): VF2 |
| 66 | 19 | P |  |  | K supl. (2473-2030 cal BCE = 4.423-3.980 AP); sin conexión con P27–P30 (F10) |
| 67 | 35 | P |  |  | K tabla S1 (VF3); «da lo que el texto no da» |
| 68 | 39 | A |  |  | equivalencias de rama (C13); : cláusula + cláusula; frase partida hoy: sin hallazgo |
| 69 | 23 | A |  |  | «el R1b»: nombre corto definido en (14); frase partida hoy |
| 70 | 43 | A | sí |  | I2a (La Hoya, I2a1a1a: C13); VF3 |
| 71 | 26 | · |  |  | K tabla S1 (VF3); U5b |
| 72 | 33 | · |  |  | : lista nominal; dato repetido (7 de 37) |
| 73 | 12 | · |  |  | cierra el párrafo con la cautela de la muestra |
| 74 | 13 | · |  |  | **C4** («de esos datos») |
| 75 | 35 | P |  |  | K Olalde (texto principal: «likely marked… not always accompanied by switches to IE languages»): F1; sin muletilla |
| 76 | 40 | · |  |  | K Olalde («only non-IE language in western Europe… overlap genetically with Iron Age populations»); : cláusula + cláusula |
| 77 | 32 | A |  |  | **C5** («de época romana»); K Olalde («plausibly a consequence of the Roman presence») |
| 78 | 24 | · |  |  | hecho decidido por Luis (ADN no registra la lengua); : racha con S76 (F7); «euskaldunes» (F11) |
| 79 | 38 | P |  |  | resumen terminal: repite S1 (F13) |
| 80 | 17 | A |  |  | dato nuevo (el contacto solo se ve de forma indirecta) |
| 81 | 13 | A |  |  | cierre decidido; refrán de la serie (IV) |

**Veredicto agregado:** 81 frases; 20 de más de 40 palabras (24,7 %), 10 de más de 50 y **1 de más de 58 (S8)**; 27 abren con artículo (33,3 %); 22 con preposición (27,2 %); 5 de 8 palabras o menos (6,2 %); desviación de frase 14,5; párrafos de 40 a 146 palabras (≤150: cumple el formato V).

**Pase de sentido (¿quién hace qué, para qué, tiene sentido?).** S74 («sacan de esos datos una conclusión») ata la conclusión a la tabla de los dólmenes, y la conclusión sale del resto del estudio (C4). S77 pone «italianos y griegos» como pobladores de época romana; Olalde los usa como referencia actual (C5). S52 compara con un «corredor del Paleolítico» que V no ha presentado (F5). S53 («las cuevas son distintas de las que la dan») no dice qué cuevas ni qué dan (F6). S65 («mucho después de la mujer de Isturitz») nombra a un personaje de II sin presentarlo (C25, VF2). S66 no se conecta con lo anterior (F10). S78 es el hecho decidido por Luis; no se corrige.

**Pase de verbos P/S (28)** (finitos, con el ruido del analizador; el juicio es de lectura): pasado para hechos únicos de gente o de objetos (S7 «llegaron», S4 «llegó», S47 «vino», S49 «llegó/fue», S51 «llegó/alcanzó», S55 «analizaron», S63 «llegaron», S64 «desaparecieron»); presente para las voces de investigación (Norma 2) y para el estado de los datos («recoge», «interpreta», «es la primera señal», «se modela», «constan»). Sin hechos únicos con fecha en presente.

### 7.3 · Muestra de dos puntos (Norma 42 bis; 12 en total, 4,8 por mil)

Se quedan por regla (anuncian lista, enumeración o rótulo): S8 (corte en C1), S13, S25, S38, S72 y los que acompañan cifras. Cláusula + cláusula, 4 casos, **todos pasan el motivo (a) o (b)**:

| Fr. | Motivo | Antes |
|---|---|---|
| 55 | (a): desglose inmediato | …enterramientos colectivos**:** dieciocho son de succinita báltica, una es de goma y dos… |
| 68 | (a): demostración | …de otra forma que los textos**:** los 7 varones del Neolítico medio-tardío y 7 de los 9… |
| 76 | (b): tesis y prueba, **pero** en el mismo párrafo hay otro (S78) | …la única lengua no indoeuropea del oeste de Europa**:** las personas del País Vasco actual… |
| 78 | (a): demostración breve, **racha** con S76 | Es una muestra de población**:** el euskera lo hablan euskaldunes de cualquier origen… |

Resultado: 4,8 por mil en total (≤5 de crónica) y 1,6 por mil de cláusula + cláusula (en el límite). Sustitución propuesta: ninguna como corrección; F7.

### 7.4 · Glosa, entrada por entrada (16)

| Ent. | Palabras | Veredicto |
|---|---|---|
| 1 | 188 | C7 (aparecen), C8 (sitios), C9 (cursiva); K Álvarez Fernández (texto con Mas d’Azil, Cuzoul, Dourgne) |
| 2 | 200 | C10 (AP/cal), C11 (cromosoma Y), C12 (mtDNA), C13 (ramas); VF3 (tabla S1, `.xlsx` no disponible) |
| 3 | 161 | K supl. (0,448/0,552; 0,490/0,510; 0,268/0,732; 0,927/0,073; U5a «more common in central European hunter-gatherers»; «presence of genetic structure»); define KO1, Canes1, Car1, Anatolia_N ✓; mtDNA se define aquí tras usarse en (2): C12 |
| 4 | 111 | C14 (Dama Roja), C15 (*Nature*); VF1 (Villalba-Mouco 2019 sin PDF) |
| 5 | 129 | C16 (*Nature*), C17 (*proxy*), C18 (LGM); K Allentoft (317; Santa Maira 9.200; «homogeneity… 5,000-year»; «proxy… lacking») |
| 6 | 79 | K Allentoft (30-40 %, El Mazo, microlitos) |
| 7 | 107 | C19 (*Communications Biology*), C20 (Norma 1), C21 (ka) |
| 8 | 202 | C22 (*Nature*), C23 (regiones); K Posth |
| 9 | 116 | sin hallazgo nuevo; «Anatolia_N» ya definida en (3) |
| 10 | 247 | C24 (*iScience*); define Complejo Impreso-Cardial, cerámica lineal, Chasense ✓; K Arzelier («very little is known…») |
| 11 | 219 | K Binder (207/21; Trets «près de 4500»; 1.500 y 1.100 km) |
| 12 | 143 | K Murillo-Barroso (21/18/3634-3363) |
| 13 | 131 | de segunda mano, referida al nordeste (VF5); define Sepulcros de Fossa ✓ |
| 14 | 157 | C25 (Isturitz); define haplogrupos, campaniforme y R1b-M269 ✓; K supl. (Germany_Beaker + Iberia_CA; ~15 % / ~20 %); VF2 |
| 15 | 55 | K supl. (I4246, 2473-2030 cal BCE = 4.423-3.980 AP) |
| 16 | 229 | K Olalde texto principal, **literal** (apartado 8.1); CF1 (4.450 → 3.950) |

## 8 · Cotejo con las fuentes (lo que cambió hoy y lo comprobable)

### 8.1 · Párrafo 28 y entrada (16) contra el texto principal de Olalde et al. (2019)

Texto principal de *Science* 363 (6432): 1230-1234 (PMC6436108, manuscrito de autor), resumen y apartados de la Edad del Hierro y la época histórica. «OK» = coincide; «matiz» = coincide con una salvedad; «falla» = no coincide.

| Dato del cuerpo (P28) o de la entrada (16) | Olalde (texto exacto) | Veredicto |
|---|---|---|
| (16) «la ascendencia estepárica se había extendido no solo a regiones de habla indoeuropea sino también a regiones de habla no indoeuropea» | Resumen: «Steppe ancestry had spread not only into Indo-European-speaking regions but also into non-Indo-European-speaking ones» | OK (traducción) |
| (16) «a diferencia del centro o el norte de Europa, donde la ascendencia estepárica marcó probablemente la introducción de las lenguas indoeuropeas, nuestros resultados indican que en Iberia los aumentos de ascendencia estepárica no siempre fueron acompañados de cambios a lenguas indoeuropeas. Esto es coherente con los vascos actuales, que hablan la única lengua no indoeuropea del oeste de Europa pero se solapan genéticamente con poblaciones de la Edad del Hierro que muestran niveles sustanciales de ascendencia estepárica» | «Unlike central or northern Europe where Steppe ancestry likely marked the introduction of Indo-European languages (12), our results indicate that in Iberia increases in Steppe ancestry were not always accompanied by switches to Indo-European languages. This is consistent with present-day Basques who speak the only non-Indo-European language in western Europe but overlap genetically with Iron Age populations (Fig. 1D) showing substantial levels of Steppe ancestry.» | OK, frase a frase |
| (16) «los vascos actuales se describen mejor como una población típica de la Edad del Hierro, sin los episodios de mezcla que después afectaron al resto de Iberia» | Resumen: «present-day Basques are best described as a typical Iron Age population without the admixture events that later impacted the rest of Iberia» | OK |
| (16) el desplazamiento hacia italianos y griegos actuales se observa también «en poblaciones actuales de Iberia fuera del área vasca» y es «plausiblemente una consecuencia de la presencia romana» | «The same shift is also observed in present-day populations from Iberia outside the Basque area and is plausibly a consequence of the Roman presence in Iberia» (el corrimiento «in the direction of present-day Italians and Greeks» en 10 individuos de L’Esquerda, siglos VII-VIII d. C.) | OK |
| (16) «el artículo da, **hacia 4.450 AP**, el reemplazo del 40 % de la ascendencia ibérica y de casi el 100 % de los cromosomas Y» | Resumen: «**by ~2000 BCE** the replacement of 40% of Iberia’s ancestry and nearly 100% of its Y-chromosomes by people with Steppe ancestry»; texto: primeros 14 individuos «~2500–2000 BCE»; población del Bronce «after 2000 BCE with ~40% ancestry from incoming groups» | **falla**: 2000 a. C. = 3.950 AP; 4.450 AP (2500 a. C.) es el inicio, no el reemplazo: CF1 |
| (16) «El artículo habla de «Basques» actuales, una muestra de población del País Vasco.» | «present-day Basques» (Fig. 1D, PCA de 989 individuos actuales del oeste de Eurasia); el suplemento no desglosa su procedencia | OK, no más preciso que la fuente |
| (16) cita: *Science* 363 (6432): 1230-1234 | Cabecera PMC: «Science. 2019 Mar 15; 363(6432):1230–1234» | OK |
| P28 S75 «A diferencia del centro y del norte de Europa, donde la estepa marcó probablemente la llegada de las lenguas indoeuropeas, en Iberia el aumento de ascendencia estepárica no siempre vino con un cambio de lengua» | arriba: «not always accompanied by switches **to Indo-European languages**» | matiz: la fuente dice «a lenguas indoeuropeas»; el cuerpo, «de lengua» (F1; igual en VI y en encefalización) |
| P28 S76 «Lo conectan con el euskera, la única lengua no indoeuropea del oeste de Europa: las personas del País Vasco actual que estudian se solapan genéticamente con poblaciones de la Edad del Hierro que ya tenían niveles sustanciales de ascendencia estepárica» | arriba | OK |
| P28 S77 «Las describen como una población típica de la Edad del Hierro, sin las mezclas posteriores que afectaron al resto de Iberia, entre ellas el desplazamiento hacia italianos y griegos **de época romana**» | arriba: referencia **actual**; causa «plausibly» Roman presence | **falla**: C5 |
| P28 S74 «sacan de esos datos una conclusión» | La conclusión sale de los individuos de la Edad del Hierro (costa mediterránea, La Angorrilla, La Hoya) y de la PCA de los vascos actuales, no de la tabla S1 de dólmenes del párrafo anterior | matiz: C4 |
| P28 S78 «el euskera lo hablan euskaldunes de cualquier origen, y el ADN de la muestra no registra quién lo habla» | Olalde no dice nada de quién habla la lengua; es el hecho decidido por Luis (el ADN no registra la lengua) | sin fuente necesaria; no se corrige |

Observación sin corrección: la fuente apoya la afirmación con **dos** casos de lengua no indoeuropea (la costa mediterránea de lengua ibérica, 15 individuos, +10–19 %, y los vascos); el párrafo solo da el segundo. Es una omisión legítima del párrafo, no un error. Además La Hoya (Laguardia, Álava) es, para Olalde, un sitio de lengua indoeuropea probable (celtibérica; 28–43 %): es el mismo individuo de la Edad del Hierro que S70 cita por su cromosoma Y.

### 8.2 · Las siglas quitadas del cuerpo: ¿constan las equivalencias?

| En el cuerpo (hoy) | Antes (07/12) | Dónde consta | Veredicto |
|---|---|---|---|
| «el centroeuropeo» | KO1 | (3): «KO1 es el cazador-recolector centroeuropeo del modelo» | consta |
| «la mujer de Los Canes» | Canes1 | (3): «Canes1 la mujer de Los Canes»; (2): «Canes1, mujer» | consta |
| «el individuo de la Carigüela» | Car1 | (3): «Car1 el individuo de la Carigüela» | consta |
| «los agricultores neolíticos de Anatolia» | Anatolia_N | (3): «Anatolia_N, la etiqueta del modelo para los agricultores neolíticos de Anatolia» | consta |
| «una línea materna, la U5a» | un mtDNA, el… | (3): «mtDNA es el ADN mitocondrial, de línea materna, y U5a y U5b son ramas suyas» | consta en (3), pero (2) usa «mtDNA» y «U5b» antes: C12 |
| «el R1b» | R1b-M269 | (14): «R1b-M269 es la rama de la expansión estepárica»; (2): «R1b1a1a2a1a» | consta; la equivalencia «el R1b» = la rama con nombre largo no está dicha: C13 |
| «la G2a» | G2a2a1 | (2): «G2a2a1 para los dos varones calcolíticos» | **no consta** que «la G2a» sea ese nombre corto: C13 |
| «la rama I2a» (La Hoya) | I2a1a1a | (2): «I2a1a1a para La Hoya» | **no consta** como nombre corto: C13. Nota: los neolíticos son I2a2 y La Hoya I2a1a1a; son ramas distintas de la misma I2a, así que «vuelve a la rama I2a» es cierto solo en sentido amplio |

En el suplemento (líneas 2554-2560) R1b-M269 es R1b1a1a2 y las ramas del Bronce llevan nombres como R1b1a1a2a1a2…: el prefijo coincide con el nombre largo de la entrada (2), que sale de la tabla S1 y no he podido abrir (VF3).

### 8.3 · Otros datos comprobados hoy

- **Entrada (3), contra el suplemento:** proporciones 0,448/0,552, 0,490/0,510, 0,268/0,732 y 0,927/0,073 (líneas 3329-3334); el modelo El Mirón + Villabruna «does not fit… La Braña brothers and Canes1» (p. 64); «U5a, which is more common in central European hunter-gatherers» (línea 2717). Coincide con el cuerpo (93 %, 45-49 %, 27 %).
- **Entrada (2):** El Mirón «~16000 cal BCE» en el suplemento (= 17.950 AP: así lo dice la entrada) y «~17000 BCE» en el texto principal; ambas cifras son redondeos de la tabla S1 (18.830-18.610 cal AP = 16.880-16.660 cal a. C.).
- **Entrada (14):** Germany_Beaker + Iberia_CA es el único modelo de dos fuentes que ajusta; ~15 % en el sur y ~20 % en el centro y el norte; R1b-M269 «complete replacement»; la baja proporción de antepasados masculinos locales se infiere del cromosoma X (suplemento, «Sex bias in Bronze Age Iberia»).
- **Entrada (15):** I4246, Camino de las Yeseras, 2473–2030 cal BCE = 4.423-3.980 AP (la conversión confirma que el presente es 1950, C10).
- **Entradas (5), (6), (8), (10), (11), (12):** Allentoft (317 genomas; Santa Maira «approximately 9,200-year-old»; «notable homogeneity across a 5,000-year transect»; «a good source population proxy is lacking»), Posth (Báltico, Escandinavia, Puertas de Hierro y Ucrania con mezcla Oberkassel/Sidelkino «before 8 ka»; Gross Fredenwalde; Ostorf), Arzelier («very little is known about the genetics of local Mesolithic groups, who could have equally contributed…»: **resuelve V4 del 07/12**, S43 «podrían haberlo aportado»), Binder (21 sitios, 207 piezas; Trets «près de 4500 pièces»; «plus de 1100 km»), Murillo-Barroso (21 cuentas, 18 succinita, goma, dos pigmentos, 3634–3363 cal BC, Larrate «can be considered Baltic»).
- **Entrada (1):** Mas d’Azil, Cuzoul-de-Gramat y Dourgne constan en el texto de la fuente; no en la entrada (C8).

## 9 · Hallazgos en las cuatro categorías de I.5

### 9.1 · Incumplimientos que requieren decisión (vía automatismo u orgánica, una sola respuesta): C1–C25 y CF1 (apartado 10)

Alcance (cuerpo: 81 frases; glosa: 16 entradas): C1 1 frase (1,2 %); C2–C3 2 frases (2,5 %); C4–C6 3 frases (3,7 %); C7–C25 en 8 de las 16 entradas de glosa (50 %: 1, 2, 4, 5, 7, 8, 10 y 14); CF1 1 cifra de la entrada (16).

### 9.2 · Fricciones editoriales (más de una salida; solo se apuntan, sin preferencia)

- **F1 · Normas 18.5, 13 y 32 · S75 (fidelidad).** «no siempre vino con un cambio de lengua» frente a Olalde «not always accompanied by switches to Indo-European languages». La misma frase está en VI y en la pestaña de encefalización con «véase NATURPREHISTORIA V». Salidas: dejar (el sentido decidido por Luis es el de la tesis de la serie); «con un cambio a lenguas indoeuropeas» en las tres; «con un cambio de lengua indoeuropea». No se propone.
- **F2 · I.3 y decisión de hoy (una sola frase de UR o de encuadre).** S2 es la de UR; S5 («Lo que sigue va de las conchas del Tardiglaciar a los cromosomas Y de los dólmenes vascos.») y S36 («el País Vasco se mira aparte») son de estructura. Salidas: dejar S5 como encuadre único y contar S2 como UR; cortar S5; cortar S36.
- **F3 · Normas 1 (camuflaje), 38, 42, 46 y 47 · figura «camino/barrera» e imágenes.** S3 «Un valle puede ser camino para unas materias y barrera para otras.», S57 «un Pirineo que une y un Ebro que separa» y S61 (la misma frase de S3 a mitad de párrafo): tres veces; «El ámbar cuenta contactos que los genomas no ven» (S54), «Los cromosomas Y cuentan el reemplazo» (S68), «dar» ×9. S57 es la fórmula «une/separa» pendiente de Luis (Norma 1). Salidas: dejar S3 y S61 como anillo y variar S57; dejar; variar los verbos.
- **F4 · Normas 38.1 y 47 · «X y su equipo + verbo».** Abre S13, S19, S29, S33, S38, S43, S55, S58 y S74 (9). La glosa da los nombres de los equipos. Salidas: variar dos aperturas por párrafo; fundir S58 con S55; dejar (atribución limpia).
- **F5 · Norma 55.12 d · S52.** «en la misma geografía que el corredor del Paleolítico» presupone la serie. Salidas: dejar; «…que la ruta de las conchas del Paleolítico (II)»; cortar la frase.
- **F6 · Norma 21 · S53.** «Las fuentes tratan esa obsidiana y los genomas de Baume Bourbon y de Gazel por separado, y las cuevas son distintas de las que la dan.» No dice qué cuevas (las de Baume Bourbon y Gazel no dan obsidiana en las fuentes leídas) ni qué dan. Salidas: «…y ningún sitio con genomas ha dado obsidiana en las fuentes leídas»; cortar la segunda mitad.
- **F7 · 42 bis · P30.** S76 y S78 llevan dos puntos en frases seguidas (racha). S78 es tu hecho decidido: solo cambiaría el signo. Salidas: S76 con punto y coma; S78 con punto y seguido; dejar.
- **F8 · 50.8 y decisión de hoy (fechas en AP).** AP en S13, S15, S16, S38, S44, S56, S59, S63 y S66; «años» solos en S20, S22, S25–S31 y S79 (por «ka» de la fuente, sin «AP»). Salidas: todo AP (más largo: «hacia 8.000 AP»); dejar «hace N años» solo con «hace».
- **F9 · 50, 56 y 29 · cifras, nombres y siglas.** 77 cifras, 246 nombres y cifras (98 por mil; referencia 30) y siglas de rama en el cuerpo (U5a, U5b, U5a2a, I2a2, I2a, G2a, R1b). La escena es el dato (50.6): lo decide Luis. Salidas: dejar; generalizar porcentajes («algo más de la mitad»); mover los sitios a la glosa.
- **F10 · Normas 7 y 26 · S66.** «un individuo calcolítico de Madrid… agrupa con norteafricanos» no se conecta con el reemplazo del párrafo; persiste desde el 07/12. Salidas: dejar (dato del mismo suplemento); cortar; conectarlo con S63.
- **F11 · 55.12 y 55.3 · nombres y «euskaldunes».** Nombres sin identificar (fila 95); «euskaldunes» sin glosa: si un lector general lo conoce lo decide una lectura tuya. Salidas: dejar; una entrada de nivel 1 en (16).
- **F12 · 29 y decisión de hoy (términos en la primera entrada).** Sin definición en la glosa: «Villabruna» (S14; (4) da su edad y país pero va después), «microlitos geométricos» (S23), «succinita» (S55), «variscita» y «cultura de Veraza» (S59). Salidas: una definición de ocho palabras o menos en la entrada que corresponda; dejar.
- **F13 · 31 y 38.2 bis · P31.** S79 repite S1 con otras palabras; S80 aporta un dato nuevo; S81 es el cierre decidido. Salidas: dejar; cortar S79 y empezar el párrafo por S80.
- **F14 · 39.** Razón entre los dos apartados 1.596 ÷ 816 = 1,96 (<2,5); por párrafos 146 ÷ 40 = 3,65. Informativa; sin fusionar ni partir hasta la revisión final (25.5).
- **F15 · 63.** «veintiocho», «veintiuna», «dieciocho» frente a «21 de ellos», «207», «37», «317»: cifras en letra y en cifra mezcladas. Salidas: todo en cifra; letra hasta diez.
- **F16 · I.4, `(*-red)`.** Registro de la pieza sin fijar: cambia el umbral de dos puntos (5 por mil crónica; 6 teórica).

### 9.3 · Verificar contra fuente («no lo doy por falso»)

- **VF1** Entrada (4): Villalba-Mouco et al. (2019) (citas «ascendencia dual», «no es un grupo externo», 19.000 años) y Fu et al. (2016) (18.720 cal AP): sin PDF aquí; S17.
- **VF2** S65 «la mujer de Isturitz, que vivió hace unos treinta mil años» con llamada {14}: la entrada (14) no trae a la mujer ni la edad; la edad sale de la pestaña II («hace unos treinta mil años»). Falta el respaldo en V o quitar la llamada.
- **VF3** Entrada (2): recuentos y nombres de rama (37 individuos; 10, 17, 7 y 3 por periodo; «7 varones neolíticos, todos I2a2»; 9 calcolíticos con 7 I2a2 y 2 G2a2a1; 3 de El Sotillo y 4 de Valdescusa R1b1a1a2a1a; La Hoya I2a1a1a; U5b en 7): salen de las tablas S1-S5 (`.xlsx`), no disponibles aquí; en el suplemento solo consta R1b-M269 = R1b1a1a2.
- **VF4** S16 «U5a2a, según la tabla de individuos» y S15 «sin fecha directa» (Carigüela): la tabla S1 no la tengo; el suplemento solo dice «U5a» y «Car1 … 0,927»; la entrada (3) no recoge la ausencia de fecha directa.
- **VF5** Entrada (13): Murillo-Barroso et al. (2025), p. 416, «de segunda mano» (el artículo cita a otros para Sepulcros de Fossa y Veraza; el texto de V ya lo avisa en la glosa).
- **VF6** `FUENTES.md`: falta la fila del texto principal de Olalde et al. (2019), *Science* 363 (6432): 1230-1234. Texto propuesto: «Olalde, I., Mallick, S., Patterson, N. *et al.* (2019), «The genomic history of the Iberian Peninsula over the past 8000 years», *Science* 363 (6432): 1230-1234, doi 10.1126/science.aav4040 · **ABIERTA** (texto principal íntegro, manuscrito de autor en PMC6436108, leído el 17/12/26; sin las figuras) · NATURPREHISTORIA V · «la estepa, la lengua y los vascos de hoy» · Resumen y Edad del Hierro: la estepa no siempre trajo lenguas indoeuropeas a Iberia; vascos actuales ≈ población de la Edad del Hierro; reemplazo del 40 % y casi 100 % de los cromosomas Y hacia 2000 a. C.».

### 9.4 · Observaciones de alto nivel sin intervención recomendada

- **Obs. 1** El cierre «Los valles, los ríos y el mar son las vías de todo esto.» y la frase de S75 se repiten en otras pestañas como refrán y remisión de la serie; decididos por Luis.
- **Obs. 2** 49,6 % de glosa y 16 entradas: la glosa subió con (16), (3) y (14); la proporción es orden de Luis (solo se anota).
- **Obs. 3** Cinco filas del marco salen del corredor por estilo nominal y de datos; no piden corrección (VI.4, 48).
- **Obs. 4** El Delta de Burrows (0,60) y la legibilidad (INFLESZ 59,1) están dentro de lo que UR hace en piezas de lecturas.

### 9.5 · Sin incumplimientos sustanciales

Filas sin hallazgo (C o N): 1, 2, 3, 5, 6, 7, 8, 9, 12, 13, 14, 15, 16, 17, 18, 19, 20, 21, 22, 24, 25, 26, 29, 30, 31, 33, 36, 37, 38, 39, 41, 42, 43, 44, 45, 46, 48, 50, 51, 53, 55, 56, 58, 60, 62, 64, 66, 67, 68, 69, 71, 72, 76, 82, 83, 84, 87, 88, 90, 91, 93, 98, 99, 100, 103, 104, 107, 108, 109, 110. Para esas filas: «No hay incumplimientos normativos sustanciales. Las observaciones restantes pertenecen al plano editorial y no deben tratarse como correcciones automáticas». El resto de la pieza lleva los hallazgos de 9.1 a 9.3.

## 10 · Correcciones propuestas (antes/después)

Cada «antes» es un fragmento de `/tmp/ur-trabajo/ultra/pieza_V_v16.txt` copiado literalmente y **único** en ese archivo (comprobado por programa, `/tmp/ur-trabajo/ultra16/v/corr.py`), con las llamadas `{n}` donde las hay. Lo que cambia, en negrita en «Después» solo cuando es corto; las cursivas se marcan con `*…*`. Ninguna cambia cifras, citas ni nombres, salvo **CF1** (aparte). Ninguna contradice el contexto decidido. «Vía» = A automatismo · O orgánica de una sola salida. Todas esperan la autorización de Luis (pieza ☠).

**C1 · TEXTO · formato V: frases de 58 palabras o menos (S8, 63 palabras) · vía O**

- Texto exacto a buscar (único en el archivo): `a más de 300 kilómetros del Mediterráneo: Atxoste, en Álava`
- Antes: a más de 300 kilómetros del Mediterráneo: Atxoste, en Álava
- Después: a más de 300 kilómetros del Mediterráneo. Son Atxoste, en Álava
- Motivo: Única frase de la pieza que pasa de 58 palabras (63). Corte en los dos puntos, donde la lista de dos yacimientos empieza; quedan 43 y 21 palabras. El segundo tramo conserva su verbo («Son») y la llamada {1}.

**C2 · TEXTO · poda de hoy (queda abierto) · afirmativo · vía O**

- Texto exacto a buscar (único en el archivo): `de la ascendencia centroeuropea quedan abiertas.`
- Antes: de la ascendencia centroeuropea quedan abiertas.
- Después: de la ascendencia centroeuropea se desconocen.
- Motivo: Resto de la muletilla «queda abierto» (S18) que la poda no alcanzó: extiende la decisión de Luis, no la contradice. Mismo verbo que usa la pestaña III para el mismo caso («se desconocen»). Conserva la carga: el modelo no da vía ni fecha.

**C3 · TEXTO · poda de hoy (queda abierto) · afirmativo · vía O**

- Texto exacto a buscar (único en el archivo): `de la gente de Dinamarca queda abierto.`
- Antes: de la gente de Dinamarca queda abierto.
- Después: de la gente de Dinamarca se desconoce.
- Motivo: Resto de la muletilla (S21). Misma salida que C2; la entrada (5) dice que el nombre de la fuente indica un grupo de genomas italianos y no da el origen de los daneses.

**C4 · TEXTO · sentido (antecedente de «esos datos») · 18.5 · vía O**

- Texto exacto a buscar (único en el archivo): `Olalde y su equipo sacan de esos datos una conclusión sobre la lengua.`
- Antes: Olalde y su equipo sacan de esos datos una conclusión sobre la lengua.
- Después: Olalde y su equipo sacan de sus datos una conclusión sobre la lengua.
- Motivo: Cotejo con el texto principal de Olalde: la conclusión sobre la lengua sale de las poblaciones de la Edad del Hierro y del análisis de componentes principales de los vascos actuales, no de la tabla de los 37 individuos de dólmenes ni de los cromosomas Y del párrafo anterior, que es a lo que apunta «esos datos». «Sus datos» conserva la frase y no ata la conclusión a la tabla.

**C5 · TEXTO · Norma 18.5 / 13 (la frase afirma más que la fuente) · vía O**

- Texto exacto a buscar (único en el archivo): `entre ellas el desplazamiento hacia italianos y griegos de época romana{16}.`
- Antes: entre ellas el desplazamiento hacia italianos y griegos de época romana{16}.
- Después: entre ellas el desplazamiento hacia los italianos y griegos actuales, que atribuyen con cautela a la presencia romana{16}.
- Motivo: Olalde: el corrimiento es «en dirección a italianos y griegos actuales» (en 10 individuos de L’Esquerda, siglos VII-VIII d. C.) y «plausiblemente una consecuencia de la presencia romana». El cuerpo decía «italianos y griegos de época romana» (otros pobladores) y daba la causa sin la cautela de la fuente; la entrada (16) ya dice «actuales» y «plausiblemente». No cambia cifras ni nombres.

**C6 · TEXTO · Norma 47 (actor en vez de «Los autores») y 38 · vía A**

- Texto exacto a buscar (único en el archivo): `Los autores leen que los primeros colonos`
- Antes: Los autores leen que los primeros colonos
- Después: Binder, Gratuze y Vaquer leen que los primeros colonos
- Motivo: «Los autores» abre un párrafo nuevo (S50) cuyo antecedente está al final del anterior; el actor consta en el cuerpo (S46) y en la entrada (11). Mismo verbo y misma carga.

**C7 · GLOSA · Norma 3 (aparece) · vía A · entrada (1)**

- Texto exacto a buscar (único en el archivo): `y sus conchas aparecen «no solo en sitios cercanos`
- Antes: y sus conchas aparecen «no solo en sitios cercanos
- Después: y sus conchas se hallan «no solo en sitios cercanos
- Motivo: Único «aparecen» de la pieza (glosa, entrada 1): significa «se hallan» y el cuerpo lo dice así (S6). Dentro de la entrada la cita empieza en «no solo», que no se toca.

**C8 · GLOSA · Norma 18.1 y 57 (dato del cuerpo sin respaldo en su entrada) · vía O · entrada (1)**

- Texto exacto a buscar (único en el archivo): `en el interior de Francia es mucho menos común; el ejemplar`
- Antes: en el interior de Francia es mucho menos común; el ejemplar
- Después: en el interior de Francia es mucho menos común (Mas d’Azil, Cuzoul de Gramat y Dourgne); el ejemplar
- Motivo: El cuerpo (S11) nombra los tres sitios; la entrada (1) no. Verificado en el texto de la fuente de /tmp/pdftxt (9683c579-NEOLI_TICO_IBE_RICO.txt: «Mas d’Azil… Cuzoul-de-Gramat… Dourgne»).

**C9 · GLOSA · Norma 16 (nombre científico en cursiva) · vía A · entrada (1)**

- Texto exacto a buscar (único en el archivo): `Columbella rustica vive hoy en el Mediterráneo`
- Antes: Columbella rustica vive hoy en el Mediterráneo
- Después: *Columbella rustica* vive hoy en el Mediterráneo
- Motivo: El cuerpo la lleva en cursiva (S6); la entrada (1) no. Es la forma de la Norma 16 (nombres científicos).

**C10 · GLOSA · Norma 63 (definir «AP» y «calibrado» en la primera entrada donde aparecen) · vía O · entrada (2)**

- Texto exacto a buscar (único en el archivo): `hoja S1 (El Mirón: 18.830-18.610 cal AP, y el texto`
- Antes: hoja S1 (El Mirón: 18.830-18.610 cal AP, y el texto
- Después: hoja S1 (El Mirón: 18.830-18.610 cal AP, es decir, años calibrados antes del presente, que es 1950; el texto
- Motivo: Decisión de hoy: términos definidos en la primera entrada donde aparecen. «AP» y «cal» aparecen por primera vez en la entrada (2) (y en el cuerpo, S13) y no se definen en ninguna entrada de la pieza. Que el presente es 1950 se comprueba con la propia glosa: 2473-2030 cal. a. C. del suplemento = 4.423-3.980 AP en (15). Sustituye «y el texto» por «; el texto» para que la frase no pierda el verbo.

**C11 · GLOSA · decisión de hoy (términos en la primera entrada donde aparecen: cromosoma Y, haplogrupo) · vía O · entrada (2)**

- Texto exacto a buscar (único en el archivo): `cromosoma Y: 7 varones neolíticos`
- Antes: cromosoma Y: 7 varones neolíticos
- Después: cromosoma Y (línea paterna; sus ramas son los haplogrupos Y): 7 varones neolíticos
- Motivo: La entrada (2) es la primera que usa «cromosoma Y» y las ramas I2a2, G2a2a1 y R1b1a1a2a1a; «haplogrupo» solo se define en la (14), que va después.

**C12 · GLOSA · decisión de hoy (primera entrada: mtDNA, U5b) · vía O · entrada (2)**

- Texto exacto a buscar (único en el archivo): `mtDNA: U5b en 7 de los 37`
- Antes: mtDNA: U5b en 7 de los 37
- Después: ADN mitocondrial (mtDNA, línea materna): U5b en 7 de los 37
- Motivo: La entrada (2) usa «mtDNA» y «U5b» antes de que la (3) los defina (en la (3) siguen definidos para U5a). Con este cambio la (3) no necesita tocarse.

**C13 · GLOSA · decisión de hoy (equivalencias de las siglas quitadas del cuerpo) · vía O · entrada (2)**

- Texto exacto a buscar (único en el archivo): `los nombres completos de las ramas son R1b1a1a2a1a para El Sotillo y Valdescusa, G2a2a1 para los dos varones calcolíticos e I2a1a1a para La Hoya`
- Antes: los nombres completos de las ramas son R1b1a1a2a1a para El Sotillo y Valdescusa, G2a2a1 para los dos varones calcolíticos e I2a1a1a para La Hoya
- Después: los nombres completos de las ramas son R1b1a1a2a1a (el R1b del texto) para El Sotillo y Valdescusa, G2a2a1 (la G2a) para los dos varones calcolíticos e I2a1a1a (la I2a) para La Hoya
- Motivo: El cuerpo dice «el R1b», «la G2a» y «la rama I2a»; la entrada da los nombres largos pero no dice que sean las mismas ramas con el nombre corto. Se añade la equivalencia donde ya están los nombres largos (en el suplemento, R1b-M269 es R1b1a1a2 y los R1b de Bronce son R1b1a1a2a1a2… y similares: el prefijo coincide).

**C14 · GLOSA · Norma 18.2 y 1 (la entrada comenta lo que el cuerpo no dice; negación) · vía A · entrada (4)**

- Texto exacto a buscar (único en el archivo): `; ninguno de los dos artículos nombra a la Dama Roja.`
- Antes: ; ninguno de los dos artículos nombra a la Dama Roja.
- Después: .
- Motivo: El cuerpo nunca dice «Dama Roja»: la frase comenta algo que el texto no afirma (18.2) y es un «no» que el cuerpo no necesita. Se conserva la fecha de Fu et al. (2016) que la precede.

**C15 · GLOSA · Norma 16 (cursiva de revista) · vía A · entrada (4)**

- Texto exacto a buscar (único en el archivo): `Fu et al. (2016), Nature 534`
- Antes: Fu et al. (2016), Nature 534
- Después: Fu et al. (2016), *Nature* 534
- Motivo: Las revistas *Science*, *Current Biology*, *European Journal of Archaeology* y *Rubricatum* van en cursiva en esta glosa; *Nature* (tres entradas), *iScience* y *Communications Biology* no. Se igualan.

**C16 · GLOSA · Norma 16 (cursiva de revista) y 16 (extranjerismo) · vía A · entrada (5)**

- Texto exacto a buscar (único en el archivo): `Allentoft et al. (2024), Nature 625`
- Antes: Allentoft et al. (2024), Nature 625
- Después: Allentoft et al. (2024), *Nature* 625
- Motivo: Igual que C15.

**C17 · GLOSA · Norma 16 (extranjerismo) · vía A · entrada (5)**

- Texto exacto a buscar (único en el archivo): `falta un buen proxy»`
- Antes: falta un buen proxy»
- Después: falta un buen *proxy*»
- Motivo: Extranjerismo dentro de una cita traducida; las demás lenguas de la glosa van en cursiva. (La pestaña III propone lo mismo para el mismo caso.)

**C18 · GLOSA · decisión de hoy (sigla LGM en la primera entrada donde aparece) · vía O · entrada (5)**

- Texto exacto a buscar (único en el archivo): `tras el LGM, la división este-oeste`
- Antes: tras el LGM, la división este-oeste
- Después: tras el LGM (último máximo glaciar), la división este-oeste
- Motivo: «LGM» aparece por primera vez en la entrada (5) (después en la (7)) y no se expande en ninguna.

**C19 · GLOSA · Norma 16 (cursiva de revista) · vía A · entrada (7)**

- Texto exacto a buscar (único en el archivo): `Scorrano et al. (2022), Communications Biology 5`
- Antes: Scorrano et al. (2022), Communications Biology 5
- Después: Scorrano et al. (2022), *Communications Biology* 5
- Motivo: Igual que C15.

**C20 · GLOSA · Norma 1 en la glosa (descarte «Y, no X») y afirmativo · vía A · entrada (7)**

- Texto exacto a buscar (único en el archivo): `que toman de referencias anteriores, no de datos propios.`
- Antes: que toman de referencias anteriores, no de datos propios.
- Después: que toman de referencias anteriores.
- Motivo: La afirmación ya está en el texto: «toman de referencias anteriores» dice que no son datos propios. Se cumple la decisión de formato V (todo en afirmativo). Misma carga, sin perder la cautela del dato.

**C21 · GLOSA · decisión de hoy (sigla «ka» en la primera entrada donde aparece) · vía O · entrada (7)**

- Texto exacto a buscar (único en el archivo): `una expansión «desde hace 18 ka»`
- Antes: una expansión «desde hace 18 ka»
- Después: una expansión «desde hace 18 ka» (ka: miles de años antes del presente)
- Motivo: «ka» aparece por primera vez en la entrada (7), que va antes de la (8), donde se repite (14-5 ka, 8,2 ka). No se define en ninguna.

**C22 · GLOSA · Norma 16 (cursiva de revista) · vía A · entrada (8)**

- Texto exacto a buscar (único en el archivo): `Posth et al. (2023), Nature 615`
- Antes: Posth et al. (2023), Nature 615
- Después: Posth et al. (2023), *Nature* 615
- Motivo: Igual que C15.

**C23 · GLOSA · Norma 18.1 y 57 (dato del cuerpo sin respaldo en su entrada) · vía O · entrada (8)**

- Texto exacto a buscar (único en el archivo): `«entre 14 y 8 ka, todos los cazadores-recolectores del oeste y el centro de Europa llevaban solo ascendencia Oberkassel»;`
- Antes: «entre 14 y 8 ka, todos los cazadores-recolectores del oeste y el centro de Europa llevaban solo ascendencia Oberkassel»;
- Después: «entre 14 y 8 ka, todos los cazadores-recolectores del oeste y el centro de Europa llevaban solo ascendencia Oberkassel», mientras en el Báltico, Escandinavia, las Puertas de Hierro y Ucrania ya llevaban ascendencia Oberkassel-Sidelkino mezclada antes de 8 ka;
- Motivo: El cuerpo (S26) dice que en esas cuatro regiones ya había mezcla antes de 8.000; la entrada (8) no lo trae. Verificado en Posth et al. 2023 (6266e61b…): «Baltics (Baltic HG), Scandinavia (SHG), the Balkans (Iron Gates HG) and Ukraine (Ukraine HG)… have already carried an Oberkassel/Sidelkino admixed ancestry before 8 ka».

**C24 · GLOSA · Norma 16 (cursiva de revista) · vía A · entrada (10)**

- Texto exacto a buscar (único en el archivo): `Arzelier, Rivollat, De Belvalet et al. (2022), iScience 25`
- Antes: Arzelier, Rivollat, De Belvalet et al. (2022), iScience 25
- Después: Arzelier, Rivollat, De Belvalet et al. (2022), *iScience* 25
- Motivo: Igual que C15.

**C25 · GLOSA · Norma 55.12 (identificación del nombre no popular) y 57 (respaldo) · vía O · entrada (14)**

- Texto exacto a buscar (único en el archivo): `«Germany_Beaker» muy probablemente no es idéntico al grupo que llegó, y se usa por falta de datos del sur de Francia.`
- Antes: «Germany_Beaker» muy probablemente no es idéntico al grupo que llegó, y se usa por falta de datos del sur de Francia.
- Después: «Germany_Beaker» muy probablemente no es idéntico al grupo que llegó, y se usa por falta de datos del sur de Francia; Isturitz es una cueva del País Vasco francés, justo al norte de la frontera.
- Motivo: El cuerpo (S65) nombra «la mujer de Isturitz» con llamada {14}, y la entrada (14) no menciona Isturitz. La identificación (cueva, País Vasco francés) se tomó del informe de III, que la verificó en el prefacio de Straus y Langlais (2020), p. 12; el texto de ese prefacio consta en /tmp/pdftxt (fbe1223e…). La edad de la mujer («hace unos treinta mil años») no se respalda aquí: VF en el apartado 9.

### Corrección que toca una cifra (fuera de la serie C; decide Luis)

**CF1 · GLOSA · Norma 18.5 / 50.5 (cotejo con Olalde: la fecha del reemplazo) · vía O (toca una cifra) · entrada (16)**

- Texto exacto a buscar (único en el archivo): `el artículo da, hacia 4.450 AP, el reemplazo del 40 % de la ascendencia ibérica`
- Antes: el artículo da, hacia 4.450 AP, el reemplazo del 40 % de la ascendencia ibérica
- Después: el artículo da, hacia 3.950 AP, el reemplazo del 40 % de la ascendencia ibérica
- Motivo: Olalde et al. (2019), resumen y texto principal: «by ~2000 BCE the replacement of 40% of Iberia’s ancestry and nearly 100% of its Y-chromosomes by people with Steppe ancestry»; la Edad del Bronce con ~40 % «after 2000 BCE». 2000 a. C. + 1950 = 3.950 AP; 4.450 AP (2500 a. C.) es la fecha de los primeros 14 individuos con ascendencia estepárica (que el cuerpo S63 y la entrada (14) ya dan bien: «Hacia 4.450-3.950 AP»). La corrección cambia una cifra de la glosa contra su fuente; por eso va aparte de C1-C25 y decide Luis.

**Recuento de correcciones: 25** (TEXTO 6: C1–C6; GLOSA 19: C7–C25) **más CF1** (una cifra de la glosa, contra Olalde).

## 11 · Qué quedó «no medida»

Perplejidad (no se calcula); versos accidentales; hipérbaton; Marcador (fila 106); inventario de oro y estaño (fila 78); recuento exacto de enumeraciones de tres o más elementos (fila 69, por lectura: ≈13 frases); las tablas S1-S5 de Olalde (`.xlsx`) y por tanto los recuentos y nombres de rama de la entrada (2) (VF3, VF4); la entrada (4) (Villalba-Mouco 2019, Fu 2016: VF1); las páginas de las entradas (13) y (11) contra su texto; la frontera del lector general (F11); `verificar-matriz.py` no ejecutado; la procedencia del caché del canon (si no se da por válido, vuelven a «no medida» las cifras del apartado 3 y las filas 28, 70, 74, 75 y 111). Del cuerpo y la glosa de otras pestañas solo comparé n-gramas de 8 palabras; no leí lo que dicen.

## Firmas de Luis (17/12/2026)

- **Filas 6, 7, 10, 11 y 12 de los 18 análisis:** **cumple.** Luis acepta las propuestas del Ultra y deja pendientes para la corrección final todas las fricciones «leves» y «con aviso» que cada lectura anota (y las dos fricciones sin adjetivo, la fila 7 de II y la fila 6 de IV, que quedan en el mismo apartado).
- **Fila 4 (registro):** se adopta «exposición de lecturas de fuentes con una tesis declarada» para NATURPREHISTORIA.
- **Filas 28, 102 y 111 (firmas globales):** cerradas con las cinco filas anteriores.
- **Filas 53, 66 y 85 (solo I y VI donde constan):** aceptadas las propuestas del Ultra y de Claude (jeroglífico de I: «La boca se hace agua, y su sigla es UR», con «Agua dice el nombre de la cueva de El Sidrón» como apoyo; desbordes de los cierres de I ganados salvo la nota sobre «La especie que nació del agua sigue buscando agua cuando mira al cielo», que queda anotada para la corrección final; imágenes de I más fuertes: «la cueva que se creía muerta tenía un río en su karst» y «el eco de una cueva pintada es la forma que el agua dejó al irse»).

# INFORME · RELOJERO ULTRA · NATURPREHISTORIA · ESTUDIO DEL VIAJE DE LA VIDA VIII (los primeros agricultores, Manot, Göbekli Tepe, Uruk y la escritura) · 30/12/2026

**Cabecera (II.3, II.7).** Fecha del lanzamiento: 30/12/2026. **Primer paso del Ultra sobre esta pieza en su forma completa**: no existe informe previo de la Norma 62 para NATURPREHISTORIA VIII (entró en `urtz.html` el 30/12, nota §441 de `NATURA-NOTAS-DE-TRABAJO.md`, commit `c22fbc8`; borrador v2 en `BORRADOR-NATURPREHISTORIA-VIII-30-12-26.md`). La decisión de Luis sobre la pieza es «Insertar» (§441). **Después de preparar mi carpeta, el HEAD pasó a `b74779d` (17:19): la nota §442 recoge una lectura de ocho lectores (3,80 ajustada → α) y el `<summary>` lleva ya `<b>α</b>`.** Mi diagnóstico es sobre la pieza **sin α (`c22fbc8`)**; el `<details>` de hoy en `urtz.html` difiere de él solo en esa marca (85 bytes). Los seis deberes de la nota §442 se tratan en 6.6.
- **Leído entero:** `NORMA-METODO.md`, de la primera a la última línea (líneas 1-1023, 212.879 bytes; Partes I a VII; normas 0 a 63 con 32 bis y 42 bis; secciones I a XXVII; **matriz VI.1 de 112 filas**; medidas VI.2; 18 análisis de VI.3) y `MARCO-ANALISIS-TEXTUAL.md` (558 líneas, 61.747 bytes). De `NOTAS-URTZ.md`, las Reglas 14, 38, 39, 42 y 43 con su entorno (líneas 215-274, 674-745 y 780-850). El informe modelo (`modelo/INFORME-RELOJERO-ULTRA-NATURPOLITICA-V-25-12-26.md`, 599 líneas) entero. Texto de la pieza: `pieza_PH8_v30.txt` (81 líneas) de la primera a la última; el HTML de origen (`pieza_PH8.html`, el `<details>` de la pieza, que comprobé que figura **una sola vez y byte a byte idéntico** en `urtz.html` de `c22fbc8`, solo lectura): leí a mano el cuerpo, el `<summary>`, los `<h3>` y `<h4>` y las entradas (1)-(4) y (14), y el resto, por programa (`ur` en rojo, `<span>`, `<em>`, `<sup>` de las llamadas y la forma de las 14 entradas). Las notas §436-§442 (`NATURA-NOTAS-DE-TRABAJO.md`, líneas 5185-5215) y `FUENTES.md` (líneas 714-728). `BORRADOR-NATURPREHISTORIA-VIII-30-12-26.md`: **no lo abrí** (el encargo lo excluía; lo que dice su apartado «Por comprobar» consta en mi encargo).
- **Leído de las fuentes, para el cotejo (apartado 7):** las 14 de la carpeta `fuentes/`: **once con texto** (Lazaridis 2016, Feldman 2019, Barzilai 2024, Dietrich 2019, Haklay y Gopher 2020, Herrmann y Schmidt 2012 —su transcripción en orden de lectura y la tabla 1—, la UNESCO de Luis, Giosan y Goodman 2025, Schmandt-Besserat 2014, Matthews *et al.* 2025 y Lecompte y Naccaro 2025), cotejadas por programa letra por letra y a mano en lo que el programa no pasó; **cuatro páginas CDLI** enteras; y **dos escaneos con la herramienta Read sobre la imagen**: Englund 1998 (hojas 1-2, 5, 10, 13, 15 y 110: pp. 15-17, 22, 32-33, 39, 43 y 232-233) y Lecompte 2018 (hojas 1-5, 9-11, 34, 40-42 y 59: portada, pp. 81-83, 106, 112-114 y 131). Del resto de ambos escaneos no leí nada.
- **Comprobado contra el repositorio (solo lectura):** `urtz.html` intacto (lo abrí con Python solo para extraer el `<details>` de la pieza, comparar con `c22fbc8` y buscar por nombres: Göbekli, Manot, Natufi, Uruk, tablilla, ficha, cisterna, Eanna, KINGAL, protocuneiforme y los catorce autores); 16 `<p>`, 7 `<h4>`, 14 `<li>`. No escribí en `urtz.html` ni en ningún archivo existente: solo este informe y los archivos de trabajo de `/tmp/ur-trabajo/ultra22/PH8/work/` (`base.py`, `sents.py`, `quotes.py`, `urcheck.py`, `corr.py`, `apply.py`, la copia `pieza_PH8_corregida.txt`, `sents.json`, `C.json` y `parts/`).
- **Pieza (la batería, mi recuento y el del coordinador coinciden en lo que no depende de «a. C.»):** cuerpo de **1.627 palabras** (1.629 en la batería; 1.675 con título y `<h4>`: es la ventana de los 18 análisis; «unas 1.680» del encargo), **16 párrafos** (74, 111, 95, 125, 114, 31, 141, 51, 110, 95, 131, 103, 79, 115, 69 y 183 palabras), **60 frases reales** (la batería numera 79 porque corta en cada «a. C.»: 19 cortes falsos), 7 `<h4>`, **14 llamadas**; glosa de **14 entradas y 2.380 palabras** (2.366 en la batería; 59,4 % del total; con las 40 correcciones, 2.554 y 61,2 %). Marcas: `☠ NO TOCAR!!! (*-tit) (*-red) (*-nor)` (sin α en `c22fbc8`). Máximos medidos hoy: **frase de 66 palabras y párrafo de 183** (formato V de Luis, 58 y 150: **3 pasan**: S5, S57 y P16). Con las 40 correcciones: 1.618 palabras de cuerpo, 17 párrafos, párrafo máximo de 131 y frase máxima de 53.

**Procedencia de las medidas y límites honestos.**
- Medidas con las herramientas del repositorio, **ya ejecutadas por el coordinador** y guardadas en `/tmp/ur-trabajo/ultra22/PH8/`: `medidas_PH8.md` (`ultra-medidas.py`, con las frases numeradas), `palabras_PH8.md` (`relojero-ultra-palabras.py`) y `analisis18_PH8.md` (`ultra-18-analisis.py`); **los tres `.err` están vacíos (0 bytes, comprobado)**. **No relancé las herramientas**; comprobé a mano sus cifras de base (palabras, párrafos, `ur` rojos, `<span>` equilibrados) y coinciden; las que dependen de la frase (artículo inicial, frases de 8 palabras o menos, desviación, preposiciones) las **rehice sobre las 60 frases reales** porque la batería parte cada «a. C.» (apartados 1 y 5).
- **Los 18 análisis:** `analisis18_PH8.md` mide **2 ventanas de 1.000 palabras (1.675 palabras en total)**: ninguna ventana corta; los indicadores que dependen de la extensión (Burrows, ráfaga, plantillas, entidades) se leen como la media de dos ventanas, no de cien. Lo digo en las filas 14, 16, 17 y 18 de la tabla del apartado 2 y en su cabecera.
- **Caché del canon:** la usó el coordinador al ejecutar `ultra-18-analisis.py`; **su procedencia está pendiente de confirmar con Luis (nota §297)**. **No la abrí ni leí los PDF del canon**: el Baroja-Orwell (apartado 4) es lectura mía, declarada como tal.
- **No pude medir:** perplejidad; versos accidentales (no aplica: prosa con citas); Marcador (Regla 14); inventario oro/estaño (fila 78); ortografía contra el DLE (`dle.rae.es` no consultable desde el entorno: V3); duplicados exhaustivos frente a todo URTZ (busqué por nombres); caracteres totales; el número del bien de la UNESCO y los datos del volumen de Englund (V1, V2); el suplemento de Barzilai (V4); la lectura real de la prueba del lector general (55.12).
- **Comprobación previa (VIII ter):** la pieza **activa UR** con una sola frase (S60: «UR junta los pilares de un cerro sin río, las marismas de Uruk y las fichas de arcilla…») y con el fonema (46 `ur` rojos en el cuerpo, más el título). La «T» política no aparece. El resto del informe es principal.
- Estados: **C** cumple · **H** hallazgo · **N** no aplica (motivo) · **O** de Luis (lectura preparada) · **D** diferida (cita) · **NM** no medida. Sin porcentaje de cumplimiento y sin oferta de corrección.
- **Contexto respetado (no se corrige, no se propone deshacer):** la regla de redacción de NAT (todo en afirmativo; sin «lectura mía», «traducción propia» ni notas de proceso; fechas en AP hasta 1849 y en calendario desde 1850; términos definidos en la primera entrada de glosa donde aparecen; una frase de encuadre de UR por pestaña y con «UR» como sujeto; párrafos de 150 palabras o menos y frases de 58 o menos; la 'T' entre comillas simples; sin narrar la ruta ni nombrar la «pestaña»; lo que Luis comenta en el chat no va al libro; una corrección de glosa que empiece por «(n)» o cruce la cabecera se da solo sobre el trozo gris); «Insertar» (§441); los títulos de los siete apartados; los patrones de fecha «hacia 3200 a. C. (5.150 AP)» y «de 8000 a 3500 a. C. (de 9.950 a 5.450 AP)»; las citas inglesas en redonda y las alemanas en cursiva; las frases castellanas que resumen esas fuentes como traducción del autor del libro (cotejadas, sin llamarlas «traducción propia»); la frase de UR última del cuerpo y fundida con el párrafo final (su forma va en F1 y el límite de 150 palabras en C27); la exclusión de las 40 hectáreas de Uruk, las «muescas» del Zarziense, Mithen-Donald, el vínculo Ekain-Uruk y `A- ALTXERRI Y EKAIN`.
- **Qué cambian las correcciones:** **C3, C26 y C27** devuelven al formato V las dos frases y el párrafo que lo superan; **C17** cambia una frase que dice lo contrario que su fuente (S36) y **C28** un dato de la frase de UR (S60); **C4, C5, C6, C11, C14, C21 y C25** devuelven a siete frases la palabra o el verbo de la fuente; **C1, C2, C10 y C19** pasan a pasado cuatro hechos únicos con fecha; **C19, C20, C22 y C24** quitan los cuatro «aparece(n)»; **C7, C8 y C17** devuelven a AP lo que la fuente da en BP; **C1, C11 y C12** ponen entre comillas la 'T' de los pilares; **C15, C16, C18 y C23** afirman cuatro negaciones; **C8, C9, C18 y C27** rompen tres rachas de tres o cuatro aperturas con artículo; **C29-C40** completan, deduplican y corrigen la glosa. Ninguna toca las cifras exactas de las fuentes, los títulos ni la idea de la frase de UR.

## HOJA PARA LUIS (solo lo que decide él; detalle y «antes/después» en los apartados 6 y 9)

1. **Autorización ☠:** la pieza es NO TOCAR. Hay **40 correcciones** (apartado 9: **28 de TEXTO y 12 de GLOSA**; 20 automatismos y 20 orgánicas de una salida) y **1 marca de cursiva** sin aplicar hasta que las autorices. Lo que más pesa:
   - **El formato V (el tuyo del 08/12) se incumple tres veces:** S5 tiene 61 palabras, S57 tiene 66 (máximo 58) y el último párrafo llega a 183 con la frase de UR fundida (máximo 150) (C3, C26, C27). C27 parte el párrafo antes de «La fase anterior» y deja la frase de UR en el último (63 palabras).
   - **Una frase dice lo contrario que su fuente:** S36 escribe «el Uruk anterior a la escritura» y Giosan y Goodman «the preceding proto-literate Uruk period» (el Uruk de las primeras tablillas, que el propio cuerpo cuenta después; `FUENTES.md` ya escribe «Uruk protoliterario») (C17).
   - **La frase de UR cumple «UR como sujeto» y sus tres hechos (cerro sin río, marismas, fichas) tienen respaldo en la glosa, pero una de las dos cláusulas cambia un dato:** «limita cuánta gente se reúne» frente a Dietrich, «permanently present» (y «a workforce of hundreds» para las obras) (C28). Su forma (recapitula S29 y S51; dos pasivas tapan al KINGAL y a los escribas) va en F1.
   - **Siete frases endurecen o suavizan la palabra de su fuente:** «concluyen» por «suggest» (S10), «lo atribuyen» por «may lie» (S48), «se alza» por «stands out» (S11), «de diámetro» sin «interior» (S18), «árida, algo inusual» por «barren… very unusual» (S22), «reúne» en presente para un recuento de 1998 (S56) y «se redujo» sin «drásticamente» (S7) (C4, C5, C6, C11, C14, C21, C25).
   - **Normas de forma de una sola salida:** cuatro presentes de hechos únicos con fecha (S3, S4, S17, S45: C1, C2, C10, C19), cuatro «aparece(n)» (C19, C20, C22, C24), la 'T' de los pilares sin comillas (S3, S18, S19: C1, C11, C12), cuatro negaciones (C15, C16, C18, C23), tres fechas BP dichas con «hace… años» (C7, C8, C17) y tres rachas de tres o cuatro aperturas con artículo (C8, C9, C18, C27).
   - **Glosa:** diez frases o tramos de frase de las fuentes que sostienen el cuerpo no están en las citas (ca. 100 personas, el fuego de Manot, la horquilla U-Th, «yacimiento especializado», la cadena de 2000 a. C., la cautela del golfo, las listas de signos, 300 tipos y sin sintaxis, «may lie») (C31-C36, C39); «Natufiense» sin fecha (C29); «Levante», «Sumer» y «Uruk» definidos dos o tres veces (C30, C37, C40); «et al.» tras cuatro autores (C38).
   - **Cotejo (apartado 7):** **88 de los 90 segmentos entrecomillados de la glosa coinciden letra por letra con su fuente**; los otros dos son traducciones entre comillas («casa del cielo», correcta; «espeleotemas», que la fuente escribe «speleothems»). **Las citas de Englund y de Lecompte 2018, transcritas a mano de la imagen, coinciden con la página, sin divergencia, ni de una coma** (lo que la nota §441 dejaba pendiente). Las cuatro cifras de CDLI (361, 203, 1.893 y 5.955) **sí** están en el recorte. **Ninguna cifra queda atribuida al autor equivocado** entre CDLI (Uruk IV 3350-3200), Lecompte (3200-3100) y Englund; la diferencia es de 100 a 150 años, no «pequeña» (C27). **«A caballo entre el IV y el III milenio a. C. (en torno a 4.950 AP)»** (Matthews: «late fourth-early third millennia BC»): correcta como centro del rango (apartado 8).
2. **Lo que decides tú (fricciones con más de una salida, apartado 6.1):**
   - **F1 · S60, la frase de UR:** forma (recapitula; pasivas con actor nombrable). **Propuesta: dejarla con C28.**
   - **F2 · atribución en el cuerpo:** ocho fuentes con nombre y seis sin él. **Propuesta: dejarlo.**
   - **F3 · el molde «Los autores/Fulano + concluyen/muestran»:** 5 «concluy-», 4 «muestran», 9 de 16 cierres de párrafo; es la «prosa de resumen» que repiten los ocho lectores. **Propuesta: dejarlo tras C5 y C9.**
   - **F4 · cifras y años exactos:** 85 cifras y 21 años; medidas técnicas y recuentos vivos del catálogo en el cuerpo. **Propuesta: generalizar medidas y recuentos vivos; dejar las contables.**
   - **F5 · cinco fechas solo en a. C.** (S31, S45 ×3, S46) y el reparo «la doble datación satura». **Propuesta: dejarlas.**
   - **F6 · siete `<h4>` en 1.627 palabras (4,3 por mil).** **Propuesta: dejarlos hasta la revisión final.**
   - **F7 · S39-S41 dicen como hecho la tesis de Schmandt-Besserat** y la nombran en S42. **Propuesta: atribuirla en S39.**
   - **F8 · S21 «cereales»:** Dietrich los da silvestres. **Propuesta: «cereales silvestres».**
   - **F9 · KINGAL, Eanna y «Pre-Writing» en redonda** (el libro escribe «Abzu» ×15 y «Enki» ×31 sin cursiva). **Propuesta: dejarlos.**
   - **F10 · glosa:** términos que el lector ya sabe y dos citas que el cuerpo no usa. **Propuesta: podar «Paleolítico superior antiguo» y, si fijas la frontera del lector, «Estalagmita», «Cisterna» y «Delta».**
3. **Cinco filas de análisis (O), lectura preparada en 2.1.** Marca cada una: ☐ cumple ☐ no cumple ☐ fricción.
   - **6 Semántico:** «recinto» (la galería de Manot y los edificios de Göbekli Tepe), «escritura», «Uruk» (ciudad, período, fases), «autores» y «limita». Propuesta: **fricción** hasta decidir C17, C27 y C28; **cumple** después.
   - **7 Temático:** tema = el agua, el grano y el signo en el Próximo Oriente; tres subtemas repartidos en siete `<h4>`; deriva leve hacia la contabilidad (54 % del cuerpo). Propuesta: **cumple**.
   - **10 Pragmático:** sin imperativos ni segunda persona; las cuatro cautelas son de la fuente. Propuesta: **cumple**.
   - **11 Discurso:** catorce fuentes y una sola voz propia (S60); falta la voz de quien recibe la ración (las tablillas no la dan). Propuesta: **cumple**; **fricción** si quieres voz antes de S60 (F3).
   - **12 Intención:** informar y argumentar en una frase. Propuesta: **cumple**.
4. **Otras filas O:** 4 (registro: «estudio de catorce fuentes abiertas con una frase de UR en el cierre»), 53 (¿jeroglífico?: «un santuario sin río» o «Las fichas de arcilla acaban en tablillas»), 66 (desborde: S60) y 85 (qué imagen vale: lista en 2.1).
5. **Reparos de los lectores (nota §442, posterior a mi carpeta):** (1) prosa de resumen sin voz propia (F3), (2) tesis pegada al final (F1), (3) la doble datación satura (F5), (4) el recuento de CDLI es lo más frío (F4, C26), (5) el arranque genético enfría (C3) y (6) los colofones enfrían: apartado 6.6.
6. **Verificar contra fuente antes de decidir (apartados 6.4 y 7):** **V1** (n.º 1481 y URL de la UNESCO), **V2** (datos del volumen de Englund y de la enciclopedia de Schmandt-Besserat), **V3** (ortografía y definiciones en el DLE: «zagrio», «natufiense», «protoelamita», «protocuneiforme») y **V4** (el SI Appendix de Barzilai).
7. **Los orgánicos restantes los resuelve Claude (Norma 61); los puntos «verificar» los resuelve Claude con los textos cuando estén en el entorno.**

## 1 · La matriz (112 filas, ninguna falta)

Recuento: ****cumple 59, hallazgo 32, no aplica 9, de Luis 7, diferida 3, no medida 2**** (suma 112). Las filas H llevan los códigos de los apartados 6, 7 y 9: **C** = corrección lista (antes/después exactos, apartado 9), **F** = fricción (6.1), **K** = punto del cotejo cuerpo-glosa (7.2), **V** = verificar contra fuente (6.4), **M** = marcado de cursiva (9.2). Numeración de frases: **S1-S60 son las frases reales de la pieza** (S1-S4, la entradilla; la batería de `ultra-medidas.py` numera 79 «frases» porque corta en cada «a. C.»: 19 cortes falsos, de modo que sus recuentos por frase —artículo inicial 32 %, frases de 8 palabras o menos 10, desviación 10,7— se rehicieron a mano sobre las 60: apartados 2 y 5). Las filas que dependen de la extensión (24, 25, 39, 55, 56, 77, 94 y los umbrales de los 18 análisis) se leen con un cuerpo de 1.627 palabras y 14 entradas: no hay ventana corta (los 18 análisis se midieron en 2 ventanas, 1.675 palabras en total).

| Fila | Cubre | Tipo | Estado | Nota |
|---|---|---|---|---|
| 1 | I.1 | X | C | ninguna norma saltada en silencio; lo decidido por Luis (los patrones de fecha «hacia 3200 a. C. (5.150 AP)», las citas inglesas en redonda y las alemanas en cursiva, la frase de UR fundida con el párrafo final, la exclusión de las 40 hectáreas de Uruk, de las «muescas» del Zarziense, de Mithen-Donald y del vínculo Ekain-Uruk) se respeta; las posibles excepciones van como fricción (F1-F10) |
| 2 | I.2 | X, S | C | cada hallazgo lleva su vía: C1-C40 (A: 20; O: 20), M1 (cursiva), F1-F10, V1-V4 y K01-K70 |
| 3 | I.3 | L, S | C | ninguna frase pide permiso, justifica a UR ni explica qué es UR; S60 es la única frase de UR y se declara sin justificación |
| 4 | I.4 | L, O | O | registro sin fijar por Luis (`(*-red)` abierta): propuesta «estudio de catorce fuentes abiertas (genética, arqueología, hidrología y asiriología) con una frase de UR en el cierre» (apartado 2.1) |
| 5 | I.5 | X | C | comprobación previa VIII ter hecha (fila 16); cada hallazgo con norma, cita, alcance y gravedad; TEXTO o GLOSA en cada propuesta; sin porcentaje ni oferta; Tabla Margarita en 6.6 |
| 6 | I.6 | X | C | Ultra completo en el lugar del Plus; la escritura limpia en origen no se verifica desde el texto |
| 7 | I.7 | X | C | la pieza la redactó Claude (borrador v2) y Luis la pasó con «Insertar»; ninguna frase de Luis alterada; los cambios del cuerpo se proponen porque la pieza lleva ☠; los datos dudosos van a K y V una sola vez; nada de lo que Luis comenta en el chat entra en la pieza |
| 8 | II.1; II.2; II.3; II.4; II.5; II.6; II.7; II.8; II.9 | X | C | `NORMA-METODO.md` leído entero (líneas 1-1023, 212.879 bytes) y `MARCO-ANALISIS-TEXTUAL.md` entero (558 líneas, 61.747 bytes); cinco recorridos y matriz entera; falsos positivos del banco anotados: «frases de 8 palabras o menos 10 de 79», «artículo inicial 32 %» y «desviación 10,7» (fragmentos «C. (5.150 AP).» de la batería), «años y cifras: 21 y 85» (F4), «paréntesis 110 por 10.000» (15 de los 17 son fechas con su conversión a AP), «futuro 3,4 %» (0 verbos en futuro: lo lee en «Irán»), «ür» rojo de «für Assyriologie» (ur con diéresis: lo marca la 15) |
| 9 | I–IV | L, O | H | la tesis política llega solo con S60: la entradilla y el cuerpo son descriptivos (14 fuentes sobre genética, cuevas, cisternas, marismas y tablillas); los hechos que sostienen la frase de UR están en el cuerpo y en la glosa, pero la lectura de UR no se anuncia antes (F1; reparo 2 de los lectores, 6.2.3). Gravedad baja. Cruza 47 |
| 10 | V y VII | L, O | C | capa material sólida (14 fuentes abiertas, 88 de 90 segmentos entrecomillados coinciden letra por letra con su fuente y los otros 2 son traducciones); simbólica y política concentradas en S60, ancladas en lo verificable (cisternas, marismas, raciones y tablillas) |
| 11 | VI | L | H | tres inferencias de los autores pasan a hecho en el cuerpo: S10 «concluyen» (Feldman: «suggest», C5), S14 «se encendió fuego para alumbrar» (Barzilai: «provides evidence», C8 y C31) y S48 «lo atribuyen» (Matthews: «may lie», C21 y C39); S37 conserva «proponen». Gravedad baja. Cruza 14, 44 |
| 12 | X–XI | L, O | C | mezcla sin jerarquía (genómica, espeleología, hidrología, asiriología); discontinuidad por los siete `<h4>`; mensaje político solo en S60 |
| 13 | XII | L, O | C | el fonema activa el método (46 `ur` rojos en el cuerpo, 44 en los párrafos y 2 en los `<h4>`, más el del título); S60 declara la lectura de UR; la «T» política no aparece (los pilares en 'T' son forma: fila 103) |
| 14 | VIII | L | H | cada hipótesis lleva su etiqueta de estatus: S12 «sugieren», S25 «alta probabilidad», S37 «proponen», S43 y S51 «probablemente» sí; S10, S14 y S48 no (fila 11; C5, C8, C21) |
| 15 | VIII bis | L | C | 0 coletillas etimológicas; S60 declara la lectura sin pedir permiso |
| 16 | VIII ter | L | C | la pieza activa UR: una frase de UR (S60), el fonema en 46 `ur` rojos y los títulos NATURPREHISTORIA y «Uruk» (contiene `ur`); sin «T» política ni URbe. El resto del informe es principal |
| 17 | VIII quater | L | C | UR protagonista en S60 («UR junta»; sujeto, sin presentación previa); la «T» y URbe no aparecen; ningún «el libro» como sujeto de UR |
| 18 | XIV | L | C | «Uruk» y «Ur» entran como ciudades con su hecho (marismas, tablillas); ninguna etimología por sistema |
| 19 | XV | L | N | la pieza no desarrolla la epistemología de la intuición |
| 20 | XVI | L, O | N | sin sistema radical |
| 21 | XVII | L, O | N | sin etimología radical |
| 22 | IX y XIII | N | N | sin reglas; no se comprueba |
| 23 | XVIII–XX y XXVI | X, N | C | contraste con URTZ hecho por nombres (Göbekli, Manot, Natufi, Uruk, tablilla, ficha, cisterna, Eanna, KINGAL y los 14 autores): no duplica contenido; solapa en el tema con CULTURA y con «LA 'T' ANTES DE LA LETRA» (6.2.1); calavera: la pieza lleva ☠ y se propone, no se toca |
| 24 | XXI | N | N | sin partición en curso (el cuerpo mide 1.627 palabras y el tema es uno) |
| 25 | XXII | L, A | H | 0 «no X, sino Y»; 4 negaciones de ausencia contra la regla de NAT (afirmativo): S23, S30, S41 y S52 (C15, C16, C18, C23). Gravedad baja |
| 26 | XXIII | M, L | C | enumeraciones de 3 o más: 9 de 60 frases (15 %; alarma > 16,7 %), todas con datos distintos y comprobables; la cadena de cuatro cláusulas de S34 es la cadena causal de la UNESCO; se quedan |
| 27 | XXV | L, S | C | ninguna frase explica una decisión de narración ni anuncia una omisión; los `<h4>` no narran la ruta |
| 28 | XXVII | M, L, O, D (parcial) | O | pase hecho (apartados 2, 4 y 5); las cinco filas de lectura (6, 7, 10, 11, 12) las firma Luis |
| 29 | 0 | X | C | sin salto de norma ejecutado; las posibles excepciones van como F |
| 30 | 0 (los números son del taller) | X, S | C | los motivos son los de la norma, no cifras |
| 31 | 1 | M, A | C | batería: 0; la lectura no halla otro |
| 32 | 1 (camuflaje) | L | C | S60 no enfrenta una imagen (agua, UR) a una categoría abstracta negativa |
| 33 | 2 | L | H | voces de investigación en presente («muestran», «concluyen», «miden», «cuentan», «proponen», «recoge», «tiene por»); S21 «analizaron» es el único pasado (C13) |
| 34 | 3 | M, A | H | batería 4: S45 «aparecen» (C19), S47 «aparecen» (C20), S51 «aparece» (C22) y S55 «aparecen» (C24); «aquí» 0; «sirve para» (S15) no es «sirve como». Gravedad baja |
| 35 | 4 | M | H | batería 10 frases con tres o más «y» (11 en mi recuento); casi todas unen datos distintos o binomios; reales: S55 (tres cláusulas con «y»: C24) y S5 (61 palabras: C3). Gravedad baja |
| 36 | 5 | M | C | 0 andamios de presentación |
| 37 | 6 | O | C | sin soberbia ni paraciencia: cada hecho va con su fuente |
| 38 | 7 | L, O | N | pieza de lectura de fuentes, no capítulo-álbum |
| 39 | 8 | L, O | N | sin borrado institucional como tema declarado |
| 40 | 9 | L | H | el cuerpo carga medidas y cifras técnicas que la 9 manda a la glosa (diámetros, alturas de pilares, 3 y 5 km, 153 y 33,55 m³, 7.000 artefactos, recuentos del catálogo): F4. Gravedad baja |
| 41 | 10 | M, L | C | 0 gerundios en el cuerpo |
| 42 | 11 | L | C | el límite de lo que se sabe se dice como dato («No se conocen manantiales cerca», «difíciles de explicar», «solo se deduce de forma indirecta») |
| 43 | 12 | L | C | UR no afirma parentesco entre palabras ni lenguas |
| 44 | 13 | L, O | H | los tres registros: S10, S14 y S48 dan como hecho lo que la fuente dice como sugerencia (fila 11); S39-S41 da como hecho la tesis de Schmandt-Besserat y solo S42 la nombra (F7). Gravedad baja |
| 45 | 14 | L, O | C | sin suavización: el cuerpo dice lo que dicen las fuentes, incluida la crítica al método de Schmandt-Besserat (S42) |
| 46 | 15 | M | C | 145 secuencias `ur` en la pieza (46 en el cuerpo —44 en los párrafos y 2 en los `<h4>`—, 93 en las entradas, 1 en el `<summary>`, 1 en el `<h3>`, 1 en el rótulo de la glosa y 3 en el pie), **0 sin `<span>` rojo** (mi recuento sobre el HTML); `<span>` 175 abiertos y 175 cerrados; ninguna secuencia roja que no sea `ur`; la «T» política: 0 |
| 47 | 16 | L, A | H | M1: *et al.* en el texto gris de (1)-(4); F9: KINGAL, Eanna y «Pre-Writing»; UR nunca en cursiva (S60 en redonda y rojo: cumple); los títulos de revistas y libros ya van en cursiva y las citas alemanas también (decisión de Luis) |
| 48 | 17 | N, F | N | ninguna pieza de URS lleva «A la mesa» (Luis, 10/10/26) |
| 49 | 18 | A, M | H | 14 llamadas y 14 entradas, en orden, sin huérfanas, las 14 antes del signo; cabeceras «Autor: tema» (serie NAT); fuente buscable en las 14; **90 segmentos entrecomillados: 88 coinciden letra por letra con su fuente y 2 son traducciones entre comillas («casa del cielo»: correcta; «espeleotemas»: la fuente dice «speleothems», C31)**; faltan 10 frases o tramos de frase de las fuentes que sostienen frases del cuerpo (C31-C36, C39), 3 definiciones salen dos o tres veces (C30, C37, C40), «et al.» tras cuatro autores (C38). Gravedad baja |
| 50 | 19 | L | C | sin idealización de los cazadores-recolectores ni de las ciudades: el cuerpo cuenta raciones y contabilidad |
| 51 | 20 | L, A | C | ninguna X negada inventada |
| 52 | 21 | L | H | palabras-solución repetidas sin variar: «concluyen» ×5, «muestran» ×4, «tienen por» ×2, «miden/cuentan» (F3). Gravedad baja |
| 53 | 22 | O | O | ¿cuál es el jeroglífico de la pieza? Candidatas: «un santuario sin río» (S3, S60) o «Las fichas de arcilla acaban en tablillas» (S4): decide Luis |
| 54 | 23 | M | C | 14 entradas (referencia 10-15) |
| 55 | 24 | M | C | cuerpo 1.627 palabras (zona 1.100-2.000: dentro); glosa 2.380 palabras, 59,4 % (zona 24-43 %: por encima; la 24 dice que ningún número es incumplimiento); con C1-C40: cuerpo 1.618 y glosa 2.554 (61,2 %) |
| 56 | 25 | M, L, O | H | F6: 7 `<h4>` en 1.627 palabras (4,3 por 1.000; referencia 2-3); tramos de 74, 207, 125, 145, 192, 205, 313 y 368 palabras (media 204: la 25 llama «costumbre de maqueta» a ~200); cada `<h4>` marca un giro de lugar o de tema y cumple el test ancla. Títulos de Luis (`(*-tit)`) |
| 57 | 25 (seis preguntas, párrafos y secciones) | L, O, D | D | Norma 25, punto 5: «mesa de mezclas, revisión final (`(*-red)`); mientras tanto no se funden ni parten secciones»; sin frase de Luis propia de esta pieza |
| 58 | 26 | M, L | H | 0 de 16 párrafos cortos (≤ 25 palabras; el menor, P6, 31); media 102 (60-120); **formato V de Luis: 3 incumplimientos** (S5 61 palabras, S57 66 y P16 183 con la frase de UR fundida; máximos 58 y 150: C3, C26, C27). Gravedad media |
| 59 | 27 | M, O | H | F3: cinco frases «Los autores/Fulano + concluyen/ven/tienen por» (S10, S16, S20, S28, S48), tres de ellas cierran párrafo; nueve de los 16 cierres de párrafo tienen por sujeto a una fuente con verbo de decir (S10, S16, S20, S21, S28, S30, S38, S42 y S48); palabras repetidas sentenciadas en el apartado 3. Cruza 38, 52. Gravedad baja |
| 60 | 28 | A, L, O | H | hechos únicos con fecha en presente: S3 «se levantan» (C1), S4 «acaban» (C2), S17 «se levanta» (C10) y S45 «aparecen» (C19); S21 «analizaron» contra la 2 (C13); el resto bien: pasado en «derivaban», «se celebraban», «sustituyeron», «imprimieron», «se usó»; presente en lo que sigue siendo cierto («sirve», «limita», «reparte»); el salto final de S60 («en Uruk el grano se reparte») es el plano 3 (excepción b) |
| 61 | 29 | L | H | términos: «natufienses» (S5) sin fecha en la entrada (C29); «Levante», «Sumer» y «Uruk» se definen dos o tres veces (C30, C37, C40); «zagrios» es derivado del autor (glosa (1): Zagros). Un solo término opaco sin glosar: «calcita» (corriente). Gravedad baja |
| 62 | 30 | L, A | C | ninguna fórmula de descarte etimológico |
| 63 | 31 | A, M | H | las últimas frases de párrafo aportan dato (S4, S7, S10, S16, S20, S21, S28, S30, S34, S38, S42, S46, S48, S52, S55) salvo S60, cuya segunda mitad recapitula S29 y S51 (F1). Gravedad baja |
| 64 | 32; 32 bis | M, L | C | 4 coberturas («sugieren», «alta probabilidad», «probablemente» ×2): son la palabra de la fuente y la entrada correspondiente la cita; 0 «podría», «quizá», «a veces»; «podía» (S29) es capacidad real |
| 65 | 33 | M, O | C | desviación 11,6 (≥ 9,8); frases de más de 40 palabras 7 de 60 (11,7 %; ≥ 2,5 %); de 8 o menos 0 de 60 (canon 8,2-26,4 %: por debajo, sin veredicto: ritmo uniforme de frase media-larga, mediana 24,5); punto y coma 1,8 por mil (< 11); «alguien» 0; «quien» 0; sin inversiones llamativas |
| 66 | 34 | O | O | la pieza no sube de registro: S60 es la única frase fuera de la crónica de fuentes; ¿la ha ganado lo anterior? (F1). Decide Luis |
| 67 | 35 | L, S | C | ningún detalle físico inventado: el bloque, los surcos, los pilares, las cisternas y los sobres son de las fuentes; la descripción física precede a la cifra en S11-S16 |
| 68 | 36 | L | H | pasivas reflejas sin agente porque la fuente no lo da (S14 «se encendió», S16 «se celebraban», S20 «se proyectaron», S36 «se deduce»): honestas; S60 «se reparte… se anotan» tapa un actor que el cuerpo sí nombra (el KINGAL, S51; los escribas, S53): F1. Gravedad baja |
| 69 | 36.7 | M, A | C | 9 de 60 frases con enumeración de 3 o más (15 %); releídas con las dos pruebas: datos comprobables, se quedan |
| 70 | 36.8 | M | H | **artículo inicial 25 de 60 (41,7 %; alarma 35 %)**, con tres rachas de 3-4 aperturas (S13-S16, S39-S41, S56-S59; C8, C9, C18, C27) y una de dos (S5-S6); desviación 11,6 y > 40 palabras 11,7 % (no saltan); abstracción 1,4 por 100 (< 4,3). Gravedad baja |
| 71 | 36.9 | M, A | C | molde de la 59: 0; molde de la 60: 0 (la herramienta y la lectura coinciden; «el Uruk anterior a la escritura», S36, es cronología documentada y la corrige C17 por otra razón) |
| 72 | 37 | X | C | sin críticas externas; las de la lectura de ocho lectores (nota 442) pasan por 6.6 |
| 73 | 38 | M, A | H | plantilla «Los autores + verbo de conclusión» (F3) en cinco frases; efecto Massiel 0; la frase-consigna: S60 lleva datos de la pieza (cerro sin río, marismas, fichas) y pasa la prueba de la intercambiabilidad. Gravedad baja |
| 74 | 38.1 bis | M, A | H | artículo inicial 41,7 % (fila 70); aperturas por preposición 15 de 60 (25 %; ≤ 20 %): 9 «En», 2 «Hacia», «Entre», «Desde», «Hasta» y «De», todas de lugar o fecha (motivo 2: se quedan); esqueleto repetido 4,8 % (< 8 %); rachas: C8, C9, C18, C27. Gravedad baja |
| 75 | 38.1 ter | M, A | H | sujeto «artículo + sustantivo» 51,2 % (alarma 35 %); sujeto omitido 2,4 % (p10 canon 17,5 %): la pieza repite el sustantivo con su artículo; la muestra de 10-20 casos para la aplicación (A tras muestra) la decide Luis: C8, C9, C18 y C27 son cuatro de ellos y no se proponen más porque la 48 y los motivos de repetición (distancia, énfasis, cambio de párrafo) cubren los demás |
| 76 | 38.2 bis | L, M | C | ningún par de cierre simétrico |
| 77 | 39 | M | C | razón entre tramos 4,97 (74-368; referencia 3,1; alarma < 2,5): no salta |
| 78 | 40 | L, X | NM | no consta el inventario oro/estaño de esta pieza; el apartado «Por comprobar» del borrador (leído solo en lo que el encargo dice) deja fuera las 40 hectáreas de Uruk del prefacio de Englund (p. 16), las «muescas» del Zarziense, Mithen-Donald, el vínculo Ekain-Uruk y `A- ALTXERRI Y EKAIN` |
| 79 | 41 | M, L | C | 0 frases con tres o más «que»; relativas con dato |
| 80 | 42 | M | C | 0 antítesis «no… sino/pero»; ningún binomio copulativo de cierre repetido |
| 81 | 42 bis | M, A | H | batería 10 dos puntos (6,1 por mil; revisión si > 5 en crónica o > 6 en teóricas); 6 de cláusula + cláusula (3,7 por mil; > 1,6): S14, S23, S41, S51, S58 y S60; se quedan los que anuncian enumeración (S9, S49, S57), definen (S39) o demuestran (S41); S23 y S58 los quitan C15 y C27. Gravedad baja |
| 82 | 43 | M | C | 7 `<h4>` en la forma fija de la 43 (comprobado carácter a carácter), 0 `<div>` rojos |
| 83 | 44 | N, M | C | sin guiones decorativos ni partidos |
| 84 | 45 | N, L, O | C | S60 solo se escribe conociendo las cisternas de Göbekli Tepe, las marismas de Uruk y las fichas |
| 85 | 46 | L, A, O | O | inventario de imágenes para Luis (apartado 2.1, fila 85) |
| 86 | 47 | M, A | H | S55 «eso plantea» sin actor (C24); S60 dos pasivas con actor nombrable (F1); S29 «su capacidad limita» (sujeto abstracto con actor: las cisternas): se queda; el resto de las frases tiene actor (los autores, Englund, Matthews, Herrmann y Schmidt, Giosan y Goodman) o es pasiva honesta. Gravedad baja |
| 87 | 48 | S | C | cada propuesta nombra la carga que conserva o se limita al molde (apartado 9) |
| 88 | 49 | M | C | 0 usos de «memoria» |
| 89 | 50 | M, A | H | F4: 85 cifras y 21 años en el cuerpo (batería); 50.8: «desde hace unos 4.500 años» mezcla un BP con una cuenta desde hoy (C17); «hace entre 38.000 y 36.000 años», «hace 15.000 años»: escala de milenios, se quedan |
| 90 | 51 | X | C | toda propuesta dice TEXTO o GLOSA; sin refinamientos no pedidos (volúmenes, editoriales y páginas no se añaden) |
| 91 | 52 | L | C | ninguna entrada dice qué significa una imagen del libro |
| 92 | 53 | A, D | D | Norma 53, puntos 3 a 5: ejecución diferida a la revisión final; sin frase de Luis propia de esta pieza |
| 93 | 54 | M | C | 0 usos de «cuerpo» en el cuerpo (0 por 10.000); 1 en la glosa («cuerpo de sílice», excepción natural física) |
| 94 | 55 | A, L | H | entradas de 65 a 263 palabras (media 170; objetivo 30-40: el nivel 2, con citas literales, no se poda); nivel 1: «Natufiense» sin cuándo (C29); identificaciones repetidas (C30, C37, C40); F10 (poda) |
| 95 | 55 (punto 12) | L | H | nombres sin identificar por la prueba del lector general: Natufiense (C29); Raqefet entra solo con C29; los demás (Manot, Göbekli Tepe, Edene, Germuş, Mucid Dere, Eanna, KINGAL, Susa, Elam, Sumer, Zagros) se identifican en la frase o en la glosa; la frontera es de Luis (55.12.e) |
| 96 | 56 | M, A | H | F4: 21 años y 85 cifras; los años de hito (3200 a. C., los tres de Uruk) son la cadena de la escritura; los recuentos de CDLI son datos vivos |
| 97 | 57 | L | C | estaño: ningún dato del cuerpo sin fuente abierta; lo no cotejable va a V1-V4 |
| 98 | 58 | N | N | no es Etimología Insurgente |
| 99 | 59 | M, A | C | molde de la anterioridad: 0 (herramienta y lectura coinciden) |
| 100 | 60 | M, A | C | molde «Quien X decide Y»: 0 |
| 101 | 61 | A, L, X | H | `FUENTES.md` (líneas 714-727) ya recoge las 14 fuentes con su estado; faltan datos que este lanzamiento verificó (Englund: páginas leídas; Lecompte 2018: volumen AOAT 440; erratas de las fuentes): apartado 11 |
| 102 | 62 | L, S, M, O | O | Norma 62 ejecutada entera; las cinco filas las firma Luis |
| 103 | IV.1 | M, L | H | IV.1.6: la «T» de los pilares va sin comillas en S3, S18 y S19 (3 casos; CULTURA y «LA 'T' ANTES DE LA LETRA» escriben 'T': C1, C11, C12); IV.1.4: UR personaje ✓; sin «península» ni «Urfa» |
| 104 | IV.2 | L, X | H | IV.2.1: (14) fecha el catálogo («consultado el 30/12/2026») ✓; el cuerpo da recuentos vivos exactos (F4) y el de 1998 en presente (C25); IV.2.2: ninguna nota de proceso en la glosa; marcas ✓ |
| 105 | IV.3 | X, D | D | el Ultra no puntúa; la nota es de la lectura (nota 442: 3,80 ajustada, α) |
| 106 | Regla 14 | A | NM | Marcador no recontado por este informe (la nota 441 lo da al día) |
| 107 | Regla 38 | X | C | `urtz.html` no tocado por este lanzamiento; el `<details>` figura una vez, idéntico byte a byte en `c22fbc8`; HEAD actual `b74779d` solo añade el `<b>α</b>` del `<summary>` |
| 108 | Regla 39 | X | C | marcas `☠ NO TOCAR!!! (*-tit) (*-red) (*-nor)` ✓; la α es posterior a mi carpeta (`b74779d`, nota 442) |
| 109 | Regla 42 | X | C | antes y después con lo cambiado marcado (apartado 9) |
| 110 | Regla 43 | X | C | Ultra completo con el archivo leído entero |
| 111 | XXVII (los 18 análisis) | M, L, O | O | apartado 2: 12 filas medidas con la salida ya ejecutada, 5 de Luis, 1 no aplica |
| 112 | 63 | L, A, X | C | 63 aplicada palabra por palabra al cuerpo y a la glosa: sin errata de letra en la voz de la pieza; la tilde en «Tepe´s» y las comillas inglesas son de la fuente (63.3.b); a verificar en el DLE: «zagrio», «natufiense», «protoelamita», «protocuneiforme» (V3) |
## 2 · Los 18 análisis (VI.3, recorrido 5)

Corredor = p10 · p50 · p90 del canon (Baroja y Orwell; Martín Santos aparte) y de las 66 piezas de URS que da la salida; salida íntegra en `/tmp/ur-trabajo/ultra22/PH8/analisis18_PH8.md`. **Pieza medida en 2 ventanas de 1.000 palabras (1.675 palabras en total, con título y `<h4>`)**: ninguna ventana corta (< 1.000), así que los percentiles se comparan con ventanas del mismo tamaño y las filas que dependen de la extensión (la distancia de Burrows, la ráfaga, las plantillas) se leen sin la cautela de ventana corta; sí con la de **dos ventanas**: una media de dos muestras, no de cien. Alarmas del marco fuera del corredor del canon: **7 de 17** (sujeto «artículo + sustantivo» ↑, sujeto omitido ↓, verbos ↓, pronombres ↓, paréntesis ↑, ráfaga ↓ y gerundios ↓); la mediana de URS es 10: la pieza queda por debajo, y cuatro de las siete son el perfil nominal de todo el libro (análisis 2 y 3). La batería de `ultra-medidas.py` parte las frases en cada «a. C.» y se rehízo a mano (fila 8 de la matriz); la herramienta de los 18 análisis no parece hacerlo (sus 49,9 sílabas por frase y 2,3 verbos finitos por frase corresponden a frases de unas 27 palabras), de modo que los indicadores por frase de esta tabla no están contaminados por ese corte.

| N.º | Análisis | Tipo | Estado | Medida o nota |
|---|---|---|---|---|
| 1 | Fonético y fonológico | M parcial | C | sílabas por frase 49,9 (p90 53,2: dentro), desviación 19,9 (dentro), agudas 12,4 % y esdrújulas 4,8 % (dentro), rima asonante con la frase anterior 5,0 % (dentro), aliteración 4,3 pares por 100 (p10 4,1: dentro). Versos accidentales: no medida |
| 2 | Morfológico | M | H | **verbos 9,2 por 100 ↓** (p10 13,5; p10 de URS 10,8: fuera de los dos), **preposiciones 19,4 ↑** (p90 17,9; de URS 17,1: fuera de los dos), **determinantes 13,5 ↓** (p10 13,7; de URS 15,7: fuera de los dos), **nombres propios 10,9 por 100 ↑** (p90 7,2; de URS 9,5: fuera de los dos), adverbios 2,2 ↓ (dentro de URS), pronombres 4,7 ↓ (dentro de URS), subordinantes 0,9 ↓ (en el borde de URS), infinitivos 0,8 ↓, participios 0,2 ↓; **presente 63,4 %** (↑ del canon; dentro de URS) y pasado 30,9 % (↓ del canon; dentro de URS): la pieza cuenta hechos fechados y lo que sigue siendo cierto (Norma 28); **futuro 3,4 % ↑: falso positivo** (0 verbos en futuro en el cuerpo; lo lee en «Irán»); tercera persona 100 % (ningún «yo»). Es estilo nominal de catálogo: nombres propios, fechas y medidas |
| 3 | Sintáctico | M | H | profundidad del árbol **5,3 ↑** (p90 5,0; de URS 5,2: fuera de los dos: S5, S18, S32, S39, S47 y S57, de 43 a 66 palabras con paréntesis de fecha); **sujeto «artículo + sustantivo» 51,2 % ↑** (alarma 35 %; p90 de URS 57,2: dentro de URS); **sujeto «sustantivo sin artículo» 19,4 % ↑** (p90 14,8; de URS 16,9: «Dietrich y su equipo», «Herrmann y Schmidt», «Uruk, Ur y Eridu»); **sujeto omitido 2,4 % ↓** (p10 17,5; de URS 3,2: bajo los dos); sujeto nombre propio 24,6 % (dentro); gerundios 0 ↓ (dentro de URS); pasivas 8,7 por 1.000 (dentro: «se encendió», «se celebraban», «se proyectaron»: honestas); verbos finitos por frase 2,3 y subordinadas 1,0 (dentro) |
| 4 | Léxico | M | H | densidad léxica 49,7 % (dentro); hápax 73,0 % (dentro); **repetición a 50 palabras 20,8 % ↑** (p90 19,4; de URS 20,7); **las 10 palabras de contenido más usadas 19,2 % ↑** (p90 16,8; de URS 17,0): «Uruk» ×18, «fichas», «escritura», «tablillas»: concordancia en el apartado 3; abstractos 1,4 por 100 (alarma 4,3: no salta) |
| 5 | Textualidad | M parcial | H | **solape léxico con la frase anterior 5,8 % ↑** (p90 3,4; de URS 4,3: fuera de los dos); **frases sin palabra común con la anterior 45,2 % ↓** (p10 59,4; de URS 45,9: bajo los dos): la cohesión es por repetición de «Uruk», «fichas», «tablillas», «autores»; **marcadores temporales 1,4 por 1.000 ↓** (p10 4,8; de URS 2,8): falso positivo parcial (la pieza data con «hacia + fecha» ×8 y la herramienta no lo cuenta como marcador); conectores aditivos 1,4 y consecutivos 0,0 (dentro); demostrativos 5,5 (dentro) |
| 6 | Semántico | L (O) | O | lectura preparada en 2.1 |
| 7 | Temático | L (O) | O | lectura preparada en 2.1 |
| 8 | Estructural y estilístico | M parcial | H | **paréntesis 110,1 por 10.000 ↑** (p90 21,9; de URS 51,3): 15 de los 17 paréntesis del cuerpo son la conversión de una fecha a AP (convención aceptada de la pieza): falso positivo de convención; frases que abren con la palabra de la anterior 5,4 % (dentro); preguntas, exclamaciones y rayas 0 |
| 9 | Legibilidad y complejidad | M | C | Fernández Huerta 86,0 (p90 86,4: dentro), INFLESZ 59,9 (banda «normal», 55-65; dentro del canon 51,6-70,1), sílabas por palabra 1,9 y palabras de 4+ sílabas 12,1 % (dentro) |
| 10 | Pragmático | L (O) | O | lectura preparada en 2.1 |
| 11 | Discurso | L (O) | O | lectura preparada en 2.1 |
| 12 | Intención | L (O) | O | lectura preparada en 2.1 |
| 13 | Narratológico | M parcial | C | tercera persona 100 %; imperativos 0; diálogo 0; sujeto «nombre propio» 24,6 %. Narrador: la voz que presenta a catorce fuentes y las resume (lectura mía); UR, protagonista, entra en S60 como agente que junta |
| 14 | Estilometría | M | C | Delta de Burrows al perfil medio de UR **0,69** (aviso > 0,7: no salta; mediana de URS 0,52, p90 0,66, máxima 0,95: la pieza está sobre el p90 y bajo el aviso); obras más cercanas (no informan): *Zalacaín* 0,80, *Aurora roja* 0,81, *Rebelión en la granja* 0,87. Dos ventanas de 1.000 palabras: sin ventana corta, pero con solo dos muestras |
| 15 | Sentimiento | — | N | no se aplica (el léxico de polaridad falsea ironía, mito y vocabulario técnico; la urgencia de The Clash se mide por las filas 58 y 65) |
| 16 | Entidades (NER) | M | H | entidades 7,4 por 100 (p90 7,4: en el borde); **lugares 3,6 ↑** (p90 2,0; de URS 3,8: dentro de URS); **organizaciones 1,1 ↑** (p90 1,0; de URS 0,5: UNESCO, CDLI y el proyecto de Berlín y Los Ángeles); **frases con entidad o cifra 95,2 % ↑** (p90 83,3; de URS 86,6); **cifras 5,6 por 100 ↑** (p90 0,5; de URS 1,4: muy fuera de los dos): F4 y F2. Dos ventanas de 1.000 palabras (sin ventana corta) |
| 17 | Sinteticidad | M parcial | H | ráfaga (variación de la longitud de frase) 0,4 ↓ (p10 0,5; de URS 0,4: dentro de URS) y salto medio 0,5 (dentro); **secuencias de 4 palabras repetidas 2,4 % ↑** (p90 1,9; de URS 2,2): las fórmulas de fecha («a. C. (de 5.150 a», «de 3500 a 3350 a. C.»): convención, no eco. Perplejidad: no medida. Dos ventanas de 1.000 palabras (sin ventana corta) |
| 18 | Plantillas | M | C | esqueleto gramatical repetido 4,8 % (alarma 8 %: no salta), dos primeras palabras repetidas 7,1 % (p90 8,2: dentro); en dos ventanas de 1.000 palabras la medida de plantillas es estable (sin ventana corta) |

Recuento de los 18: C 5 (1, 9, 13, 14, 18), H 7 (2, 3, 4, 5, 8, 16, 17), O 5 (6, 7, 10, 11, 12), N 1 (15). **Falsos positivos conocidos y de convención:** «futuro 3,4 %», «paréntesis 110», «marcadores temporales 1,4», «4-gramas 2,4 %» (fechas), «cifras 5,6 por 100» y «nombres propios 10,9» (la pieza es un catálogo de fuentes, fechas y lugares), «Delta 0,69» (150 palabras frecuentes sobre dos ventanas).

### 2.1 · Las cinco filas de Luis: lectura preparada y propuesta (la firma es de Luis: cumple · no cumple · fricción)

**Textos fijos de contraste.** Epígrafe: «Tras cualquier cobardía se esconde el miedo a pensar». Primer párrafo de la Introducción: «Natura: nacidos de UR. Ura: agua en euskera. Desde esa coincidencia elemental, el euskera opera como la caja negra de una humanidad en colisión permanente, custodiando una pequeña arqueología de intuiciones, diagramas y signos de resistencia popular. Estas páginas se adentran en una posible cosmogonía paleolingüística y en su posterior usurpación sistémica: la 'T'.»

**6 · Semántico.** Términos con más de un sentido: (1) **«recinto»**: S11 y S15 llaman «recinto» a la galería ritual de Manot (*ritual compound*) y S20 a los grandes edificios circulares de Göbekli Tepe (*enclosures*); la entrada (5) define solo el segundo («Recinto («enclosure»)»). (2) **«escritura»**: el sistema (S39, S42, S46), los primeros signos sobre los sobres (S44) y el período de Uruk «anterior a la escritura» (S36: K34 y C17). (3) **«Uruk»**: la ciudad (S31), el período de 6.000-5.200 AP (S35), las fases Uruk V, IV y III del catálogo (S57) y las de Lecompte (S58); (7) y (14) lo definen como ciudad y como nombre de períodos. (4) **«fichas»** (S4, S40, S43: *tokens*) y **«tablillas»** (S4, S45: tablillas de escritura; S47: tablillas protoelamitas): un solo sentido por palabra. (5) **«autores»** (S10, S16, S28, S58): en S58 no remite a nadie (C27). (6) **«limita»** (S29 y S60): la capacidad de las cisternas limita la gente que vive allí; S60 lo cambia a «se reúne» (C28). (7) **«UR»** (S60): protagonista, sin segundo sentido; «ur» en rojo es la sílaba (46 casos en el cuerpo). Propuesta: **fricción** hasta decidir C17, C27 y C28; **cumple** después. Carga que conserva: «un santuario sin río», «Las fichas de arcilla acaban en tablillas», «UR junta…».

**7 · Temático.** Tema principal: el agua, el grano y el signo en el Próximo Oriente, de los primeros agricultores a las tablillas de Uruk. Subtemas (hasta tres): (a) los primeros agricultores y su origen local (P2-P3, 206 palabras) con Manot, el ritual colectivo de hace 36.000 AP (P4, 125); (b) Göbekli Tepe, planeado y sin agua (P5-P8, 337 palabras); (c) Uruk: las marismas, de la ficha a la tablilla, y las raciones y los escribas (P9-P16, 885 palabras). Los siete `<h4>` reparten esos tres temas en siete tramos (F6). **Deriva leve:** (c) pesa el 54 % del cuerpo y sus dos últimos tramos (313 y 368 palabras con el título) tratan de contabilidad y de escribas, no de agua; la frase de UR los sostiene (grano repartido en raciones, S60). Dato huérfano: los colofones (S53-S55) no enlazan con el agua; los ocho lectores los dan por fríos (nota 442, deber 6). Propuesta: **cumple**, con la deriva anotada. Carga que conserva: los siete títulos de Luis.

**10 · Pragmático.** Marcadores: imperativos 0, segunda persona 0; cautelas: 4 y todas de la fuente (fila 64). Frases que se justifican o piden permiso: ninguna (el cuerpo no explica sus decisiones y los `<h4>` no narran la ruta). Presupone un lector que sabe qué es un genoma y un yacimiento; lo demás lo traduce la glosa (protocuneiforme, protoelamita, colofón: en la frase). S60 no se justifica. Propuesta: **cumple**.

**11 · Discurso.** Voces: catorce fuentes (tres de genética y espeleología, tres de Göbekli Tepe, seis de Uruk y la escritura, la UNESCO y el catálogo CDLI); el cuerpo las resume con su verbo («concluyen», «muestran», «proponen», «tiene por correcta», «fechan») y no añade voz propia más que en S60. Vocabulario cargado: «primeros agricultores» (la pieza lo elige y la fuente lo comparte), «declinaron» (UNESCO), «a cambio de sus servicios» (Lecompte, p. 106: la ración como pago; S51). Atribución de poder sin fuente: ninguna. Lo que falta es la voz de quien recibe la ración: las tablillas no la dan («las tablillas no precisan la función de las personas mencionadas», S52), y S60 la lee como reparto anotado. Reparo de los lectores: prosa de resumen de artículos, sin voz propia (nota 442, deber 1: 8 de 8; F3). Propuesta: **cumple**; **fricción** si Luis quiere que la lectura de las fuentes tenga voz antes de S60.

**12 · Intención.** Dominante: **informar** (qué dicen catorce estudios sobre el origen local de los primeros agricultores, un ritual de hace 36.000 AP, un santuario sin agua y la contabilidad de Uruk); subordinada: **argumentar** (S60, una frase). Contraste con el epígrafe: la pieza no suaviza lo que dicen las fuentes (incluida la crítica al método de Schmandt-Besserat, S42). Contraste con la Introducción: S60 nombra el hilo (agua, reparto, signo) pero no la «usurpación sistémica» ni la 'T' política; el fonema se activa en 46 `ur` rojos. Registro: `(*-red)` abierta; propuesta en la fila 4. Propuesta: **cumple**.

**Fila 85 · Inventario de imágenes (qué imagen tiene fuerza descomunal lo decide Luis):** «un santuario sin río» (S3; con S60 «un cerro sin río»: lleva el dato de las cisternas); «fondo oscuro» (S2 y S14: la fuente dice «dark, deep part of the cave»); «el corazón donde florecieron las primeras ciudades» (S32; UNESCO: «heartland»); «esa llanura de agua cambiante» (S32; «marshy and moving landscape»); «UR junta los pilares de un cerro sin río, las marismas de Uruk y las fichas de arcilla» (S60: lectura de UR, con tres datos verificables). Todas llevan un dato verificable; solo S60 es lectura de UR, decidida con «Insertar».

## 3 · Concordancia de palabras (recorrido 3)

**(i) `ur` y «T».** Cuerpo: **46** `ur` rojos (44 en los párrafos y 2 en los `<h4>`; variantes `ur` 24, `Ur` 21 y `UR` 1); más 1 en el `<h3>`, 1 en el `<summary>`, 93 en las entradas, 1 en el rótulo «GLOSA · NATURPREHISTORIA» y 3 en el pie (145 en total); **`ur` sin marcar: 0** (mi recuento sobre el HTML, con las variantes diacríticas, coincide con el de la herramienta); `<span>` 175 abiertos y 175 cerrados; la herramienta marca un «rojo que no es `ur`» en la glosa: es el «ür» de «für Assyriologie» (u con diéresis y r: lo marca la Norma 15; falso positivo). El `UR` de S60 va en redonda y rojo (Norma 16: nunca en cursiva). **«T»:** 0 como categoría política; 3 como forma de los pilares (S3, S18, S19: «pilares en T», «en forma de T»), sin comillas: en CULTURA y en «LA 'T' ANTES DE LA LETRA» el mismo pilar va entre comillas simples rectas (C1, C11, C12).

**(ii) Palabras de contenido repetidas (cuerpo; 4 o más casos), con sentencia (27):**

| palabra | casos | sentencia |
|---|---|---|
| uruk | 18 | absuelta: es el tema (ciudad, períodos y fases) y la mitad de los casos son «Uruk IV/III/V» del catálogo |
| hacia | 10 | absuelta: «hacia + fecha» ×7 (S4, S35, S39, S43 y S45 ×3: la fórmula de datación aproximada, el *ca.* de las fuentes) y tres de dirección (S27, S34, S38) |
| fichas / tablillas / escritura | 8 / 7 / 8 | absueltas: los tres objetos de la pieza; «escritura» tiene tres sentidos que C17 separa en S36 |
| años / tres / grano (y «gran») | 7 / 7 / 7 | absueltas: «tres» son las cuentas de la ficha (conos, óvalos, cestas, jarras) y los recintos; «grano» es la ración |
| agricultores, cazadores, Levante, Anatolia | 6, 5, 6, 5 | absueltas: la genética (P2-P3) |
| metros | 6 | señalada: S18, S24, S26 (F4); medidas técnicas |
| pilares, ciudades, marismas, agua | 5, 5, 5, 5 | absueltas |
| **autores / concluyen** | 4 / 4 (5 con «concluye») | **señaladas** (F3, 27 capa 3 y 38): «Los autores» abre S10, S16, S28 y S58; «concluy-» aparece en S10, S16, S20, S25 y S48 |
| **muestran / muestra** | 4 | **señalada** (F3): S5, S8, S15 y S21 |
| «X y su equipo» | 3 | **señalada** (F2, F3): «Dietrich y su equipo» ×2 y «Matthews y su equipo» |
| Dietrich | 2 | absuelta: dos hechos distintos de la misma fuente (S21, S30) |

Vigiladas: «cuerpo» 0 (0 por 10.000); «memoria» 0; «alguien» 0; «a veces» 0; «quien/quienes» 0; «aquí» 0; «aparece/aparecen» 4 (fila 34); «hoy» 0 en el cuerpo (3 «hoy» en la glosa, de nombres de lugar: «hoy Warka», «hoy Irak»; estables); «actual» 1 («la costa actual», S32: el litoral cambia en milenios: no envejece); «pestaña» 0; «el libro» 0.

**(iii) Términos propios contra el glosario y la Norma 49.** `UR` 1 caso (S60) con la grafía del glosario (más el del título); «T» 0; «URbe» 0; «memoria» 0; «usurpación sistémica» 0.

**(iv) Ortografía, concordancia y tipografía (63).** Espacios dobles 0; espacio antes de signo 0; falta de espacio tras signo 0; comillas angulares 95 abiertas y 95 cerradas; paréntesis 73 y 73; comillas dobles rectas 0; «¿?» y «¡!» 0 (el signo «?» que marca la herramienta es el del título inglés «What's in a Name?» de la entrada 12; ninguno en la voz de la pieza). **Llamadas antes del signo: las 14.** Léxico desconocido (556, casi todo inglés y alemán de las citas): en la voz de la pieza, **sin errata de letra**; verificar en el DLE (V3): «zagrio», «natufiense», «protoelamita», «protocuneiforme», «yerma» (C14). **Citas con la grafía de la fuente (63.3.b):** «Göbekli Tepe´s» (el acento agudo U+00B4 de Dietrich, comprobado en el original), «m3», «~80–90%» y «85%» (Feldman y Englund). La conversión de «a. C.» con espacio y «AP» sin punto es la grafía del libro.

**(v) Nombres propios, cifras y fechas del cuerpo contra la glosa.** La herramienta detecta 133 (67 con respaldo en su entrada, 22 en otra entrada, 44 «sin glosa»). Los 44 «sin glosa», por grupos: (a) **conversiones a AP** (13.950, 3.350, 11.950, 9.950, 6.950, 4.950, 3.950, 5.150, 5.450, 5.300, 5.050, 10.450): aritmética del apartado 8, y la entrada trae la fecha en a. C. o BP; (b) **nombres y cifras que la entrada trae en inglés o con otro formato** (Israel y Jordania, Edad del Bronce, Europa, Cáucaso, 12.000 y 1.400 = «~12,000-1,400 BCE», 15.000, 90 %, 37.000, 35.000, 36.000, 38.000, 5,5, 7.000, 6.000, 5.200, 4.500, 85 %, 5.410, 5.000): coinciden con la fuente (K); (c) **la entradilla** (P1: 36.000 y 5.150, sin llamada: K02 y K04); (d) «Berlín y Los Ángeles», «Neolítico»: en la entrada (9) y en (11). **Ninguno queda sin respaldo de fuente.** Cabeceras de la glosa que no son una palabra del cuerpo (18.7): «Lazaridis et al.», «Feldman et al.», «Barzilai et al.», «Haklay y Gopher», «UNESCO», «CDLI», y «Dietrich et al.» y «Matthews et al.» frente a «Dietrich y su equipo» y «Matthews y su equipo» del cuerpo: la serie NAT escribe «Autor: tema» (precedente aceptado); la atribución irregular en el cuerpo va en F2.
## 4 · Baroja-Orwell, de corrido (recorrido 1; Norma 36 con los moldes de la 59 y la 60)

**Declaración.** Es lectura mía del texto entero, cuerpo y glosa, de una sentada; **no he leído a Baroja ni a Orwell para compararlos** (no abrí los PDF del canon ni el caché `datos_canon.pkl`) y las cifras del corredor del apartado 2 son de la salida ya ejecutada, no de esta lectura. Registro de la pieza: sin fijar (`(*-red)`); la leo como estudio de catorce fuentes abiertas, con una frase de UR en el cierre. Comprobación previa VIII ter y Norma Cero: hechas en las filas 3 y 16.

**Lo que funciona (conservar).** Es un cristal de ventana en casi todo lo que cuenta: el hecho pegado a su fuente y a su cifra. Lo mejor es lo más material: «Sus surcos dibujan signos geométricos que sugieren una tortuga» (S12), «Una estalagmita… contiene partículas de ceniza de madera: se encendió fuego para alumbrar el fondo oscuro» (S14), «El lugar está en una cresta montañosa… No se conocen manantiales cerca» (S22-S23), «En el flanco oeste cuentan 61 cavidades con aspecto de cisterna, y concluyen que lo son, con alta probabilidad, en su mayoría» (S25), «Las tres se alzaban en el borde de marismas de agua dulce» (S33) y el ciclo del sobre (S43-S45: las fichas «se guardaban en sobres huecos de arcilla hasta el pago», un contable las imprime en la superficie «para comprobar su contenido» y esas marcas «fueron los primeros signos de escritura»). Las tres escenas que los ocho lectores dan por vivas (las 61 cisternas y el cerro sin río, las fichas que pasan a sobres y tablillas, el fuego de Manot) son las más materiales. El orden respeta la 36.1: primero el objeto y el hecho (cisternas, sobres, raciones), después la lectura de UR. Cierra con la lectura, no con un resumen (con la reserva de F1). Los siete `<h4>` son anclas de un giro de lugar o de tema. El ritmo es de crónica de fuentes: frases de 9 a 66 palabras, mediana 24,5, ninguna de ocho palabras o menos y siete de más de 40.

**Lo que no funciona, en el orden en que se oye.**
1. **S5 y S57** pasan del máximo de Luis (61 y 66 palabras contra 58) y **P16 llega a 183 con la frase de UR fundida** (máximo 150): el arranque genético y el cierre del catálogo son las dos frases más densas de la pieza (C3, C26, C27); los lectores dan por fríos el arranque genético (6 de 8) y el recuento del catálogo (8 de 8).
2. **El molde «Los autores / Fulano + concluyen / ven / tienen por / muestran»** ordena la pieza: cinco «concluy-», cuatro «muestran», cuatro «Los autores» y tres «X y su equipo»; **nueve de los 16 cierres de párrafo** tienen por sujeto a una fuente con verbo de decir. Es la manera de separar lo que dice la fuente de lo que añade la pieza, y a la vez la «prosa de resumen de artículos, sin voz propia» que repiten los ocho lectores (F3).
3. **Cuatro rachas de aperturas con artículo** (S13-S16, S39-S41, S56-S59 y S5-S6): artículo inicial 41,7 % y sujeto «artículo + sustantivo» 51,2 % (C8, C9, C18, C27).
4. **Cuatro «aparece(n)»** y **cuatro presentes de hechos únicos con fecha** (S3, S4, S17, S45): lo que la 3 y la 28 mandan arreglar sin consulta (C1, C2, C10, C19-C22, C24).
5. **Cuatro negaciones** de ausencia contra la regla de NAT (S23, S30, S41, S52) y **tres formas de decir la misma fecha** (años, «hace… años» y AP; «a. C.» sin AP en cinco sitios).
6. **Una frase contradice a su fuente** (S36: «el Uruk anterior a la escritura») y **otra cambia un dato** (S60: «se reúne»); siete más suavizan o endurecen el verbo de la fuente (S7, S10, S11, S18, S22, S48 y S56).
7. **S60, la frase de UR**, junta tres datos y los explica con dos cláusulas que recapitulan S29 y S51 (F1).
8. **La glosa** cita con exactitud (88 de 90 segmentos entrecomillados; los otros dos son traducciones) y deja diez frases o tramos de frase de las fuentes fuera de las citas que sostienen el cuerpo; repite tres definiciones (C30, C37, C40) y trae «et al.» tras cuatro autores (C38).

**Moldes de las Normas 59 y 60.** La herramienta marca **0 y 0**; la lectura halla **0 y 0**: ninguna frase tiene la forma «sujeto vivo + relator de anterioridad + captor en la cola» (59; «anterior a la escritura» de S36 es cronología documentada y la corrige C17 por otra razón) ni «Quien X decide Y» (60). **Efecto Massiel:** 0 («la, la, la»); cuatro rachas de dos a cuatro aperturas con artículo no son el efecto, pero sí la plantilla de apertura (38.1 bis, motivo 5).

**Veredicto de recorrido 1 (sin porcentaje):** no hay voz hueca ni falsa; hay una crónica limpia de catorce fuentes cuyo cuerpo acierta en casi todo lo que dice y falla en tres medidas de formato V, en una frase que contradice a su fuente (S36), en una que cambia un dato (S60), en el molde «autor + concluye» y en las fechas; la glosa cita con exactitud y deja huecos de cita que C31-C36 y C39 cierran. Nada de lo anterior rebaja la carga mitopoética si se corrige el molde y no la imagen (Norma 48, escalón 2): C1-C40 conservan «un santuario sin río», «Las fichas de arcilla acaban en tablillas», «el corazón donde florecieron las primeras ciudades» y «UR junta…».

## 5 · Línea por línea (recorrido 2): veredicto de cada frase

Cada frase se contrastó con las filas L y S; «sin hallazgo» significa que ninguna fila L o S levanta bandera. **Numeración: S1 a S60, las frases reales** (la batería numera 79 «frases» porque parte cada «a. C.»; la correspondencia está en `work/sents.json`); palabras sin contar las llamadas. «> 40» = 7 de 60 frases (S5, S18, S32, S39, S47, S57, S60); «> 58» = 2 (S5 con 61 y S57 con 66). Párrafos [P1] a [P16] ([P1] es la entradilla: S1-S4; [P2] S5-S7; [P3] S8-S10; [P4] S11-S16; [P5] S17-S20; [P6] S21; [P7] S22-S28; [P8] S29-S30; [P9] S31-S34; [P10] S35-S38; [P11] S39-S42; [P12] S43-S46; [P13] S47-S48; [P14] S49-S52; [P15] S53-S55; [P16] S56-S60), de 74, 111, 95, 125, 114, 31, 141, 51, 110, 95, 131, 103, 79, 115, 69 y 183 palabras (los 7 `<h4>` no cuentan como párrafo; **P16 pasa de 150**). Los códigos remiten a los apartados 6, 7 y 9 (C = corrección, F = fricción, K = cotejo, V = verificar). El hallazgo repetido se cuenta cada vez (II.4). Tras el recorrido, la **pasada de sentido** (¿quién hace qué, para qué, tiene sentido?): casi todas las frases tienen un actor que puede hacer lo que se le atribuye (los autores, Englund, Matthews, Herrmann y Schmidt, Giosan y Goodman, el catálogo); fallan cinco: S36 (el Uruk «anterior a la escritura» hace lo contrario de lo que dice la fuente), S47 («Más al este»: Elam ya estaba en Irán), S55 («eso plantea»: C24), S58 («Los autores» sin referente: C27) y S60 («el grano se reparte… que se anotan»: el actor, el KINGAL y los escribas, está en S51 y S53; «se reúne»: C28).

| Frase | Párrafo | Palabras | Veredicto |
|---|---|---|---|
| S1 | P1 | 14 | sin hallazgo de norma: resume S5 (K01); «descienden», presente de estado; abre con artículo y se queda (sujeto concepto de la entradilla, 38.1 bis (b)) |
| S2 | P1 | 22 | sin hallazgo de norma: «lleva unos 36.000 años» es el redondeo de la costra de 37-35 ka (K02: parcial; C31 trae a la entrada la horquilla U-Th); repite casi literal S11 (la entradilla resume: precedente aceptado); abre «En» (lugar) |
| S3 | P1 | 19 | **H**: «se levantan» es presente de un hecho único de un pueblo (28: C1); la 'T' de los pilares sin comillas (15 / IV.1.6: C1); K03 ✓ |
| S4 | P1 | 19 | **H**: «acaban» con fecha («hacia 3200 a. C.») en presente (28: C2); «5.150 AP» ✓ (K04); abre con artículo |
| S5 | P2 | 61 | **H**: 61 palabras (formato V: 58; C3); tres «y» (4: resuelto con el corte); 44 habitantes y 12.000-1.400 a. C. ✓ (K05); es la frase de resumen de artículo más larga de la apertura |
| S6 | P2 | 24 | sin hallazgo: K06 ✓; «basal euroasiático» entre comillas es el término de la fuente (glosado en (1)); abre con artículo tras S5 (racha de dos: sujeto concepto, se queda) |
| S7 | P2 | 26 | **H** baja: «la diferenciación se redujo» omite «drásticamente» de Lazaridis (K07: C4); enumeración «zagrios, levantinos y agricultores de Anatolia» de datos distintos (36.7: se queda); tres «y» |
| S8 | P3 | 36 | sin hallazgo: K08 ✓ (omite el «~» de «~80-90 %»); tres «y» de binomios; abre «En» (lugar, motivo 2) |
| S9 | P3 | 20 | sin hallazgo: K09 ✓; los dos puntos anuncian una enumeración (42 bis: se queda); sujeto elidido «Detectan» (38.1 ter ✓) |
| S10 | P3 | 39 | **H**: «concluyen» frente a «suggest» y «anterior a hace 15.000 años» (K10: C5); «Los autores» abre y cierra el párrafo (F3); llamada {2} en S9 |
| S11 | P4 | 29 | **H** baja: «se alza» (la fuente: «stands out»; un bloque de 28 kg y 29 cm: C6, K11); repite casi literal S2; abre «En» |
| S12 | P4 | 9 | sin hallazgo: «sugieren» es el verbo de la fuente (K12 ✓); la frase más breve de la pieza (9 palabras) y una imagen con dato |
| S13 | P4 | 28 | **H**: «de hace entre 37.000 y 35.000 años (AP)» mezcla dos cuentas (C7; K13); abre con artículo (racha S13-S16: C8, C9) |
| S14 | P4 | 19 | **H**: «36.000 años» sin AP y sin «cerca del bloque» (C8; K14); los dos puntos unen un dato con la inferencia de los autores (cláusula + cláusula: se queda; C31 trae su frase a la entrada); pasiva refleja honesta («se encendió»: la fuente no da agente) |
| S15 | P4 | 23 | **H** baja: fusión con S16 (C9); «unas cien personas» no está en la entrada (K15: C31); abre con artículo (racha) |
| S16 | P4 | 17 | **H** baja: «Los autores concluyen» cierra párrafo (F3; C9); «se celebraban» (imperfecto de rituales repetidos) ✓; K16 ✓ |
| S17 | P5 | 25 | **H**: «se levanta» con fecha (28: C10); «de unos 11.950 a unos 9.950 AP» ✓ (K17) |
| S18 | P5 | 47 | **H** baja: «de diámetro» sin «interior» (K18: C11); 'T' sin comillas (C11); tres «y»; enumeración «brazos, manos y ropa» de datos; > 40 palabras (47) |
| S19 | P5 | 12 | **H** baja: 'T' sin comillas (C12); omite «sobre todo los mayores» de Dietrich (K19: matiz que se deja); abre con artículo (racha de dos con S20) |
| S20 | P5 | 30 | sin hallazgo de norma: K20 ✓ («tres de los grandes recintos»); «Un análisis… concluye» cierra párrafo con sujeto-fuente (F3); llamada {5} antes del punto |
| S21 | P6 | 31 | **H**: «analizaron» contra la 2 (C13); «Dietrich y su equipo» (F2, F3); los cereales de Göbekli son silvestres en Dietrich (F8); sin llamada propia (la sostiene (4) de S18) |
| S22 | P7 | 23 | **H** baja: «árida» y «algo inusual» frente a «barren» y «very unusual» (K22: C14) |
| S23 | P7 | 26 | **H**: Edene y Germuş con dos nombres y la misma cifra en S23 y S24 (K23); negación «No se conocen manantiales cerca» (25 y regla de NAT: C15); los dos puntos demuestran A (se quedan; C15 los quita con la negación) |
| S24 | P7 | 30 | **H** baja: «con los manantiales de Edene y de Germuş a unos 5 kilómetros» se engancha a la meseta («miden… una meseta… con los manantiales»); la fuente da la superficie como motivo de que no haya manantiales en el cerro (K24: C15) |
| S25 | P7 | 22 | sin hallazgo: K25 ✓ (61; «alta probabilidad» es de la fuente); sujeto elidido; abre «En» |
| S26 | P7 | 13 | sin hallazgo de norma: «la mayor guarda 33,55» (elipsis de «metros cúbicos» tras «153 metros cúbicos»); 153,12 y 33,55 de la tabla 1 ✓ (K25); medidas técnicas exactas (F4) |
| S27 | P7 | 13 | sin hallazgo de norma; pasada de sentido: «Encima» puede leerse «además» y la fuente dice «oberhalb» (más arriba): 6.2.9; la fuente añade que los canalillos están muy fragmentados y no desembocan en las cisternas, cautela que va en la entrada (6) (K26 ✓) |
| S28 | P7 | 14 | sin hallazgo de norma: K27 ✓; «Los autores las tienen por» cierra párrafo (F3) |
| S29 | P8 | 21 | sin hallazgo: K28 ✓; «podía» es capacidad real (32, caso 2); «su capacidad limita»: sujeto abstracto con actor (las cisternas), se queda (47, límite 3) |
| S30 | P8 | 30 | **H**: «no descartan» (afirmativo: C16); «yacimiento especializado… «edificios especiales»» sin su frase en la entrada (K29: C32); «Dietrich y su equipo» (F2, F3) |
| S31 | P9 | 28 | sin hallazgo de norma: K30 ✓; «entre el IV y el III milenio a. C.» sin AP (F5); «Uruk, Ur y Eridu»: tres datos (36.7) |
| S32 | P9 | 43 | **H** baja: la cifra de 200 km es la de la síntesis de la UNESCO y Giosan y Goodman escriben que el alcance del golfo «has been debated» (K31: C34); conversión 6.950-4.950 AP ✓; > 40 palabras |
| S33 | P9 | 12 | sin hallazgo: K31 ✓; «Las tres» = Uruk, Ur y Eridu (S31) |
| S34 | P9 | 27 | **H** baja: la entrada (7) cita solo hasta «towards the south» (K32: C33); cadena causal de cuatro cláusulas con sujeto y verbo distintos (36.7: causal documentada, se queda); «3.950 AP» ✓ |
| S35 | P10 | 20 | sin hallazgo: K33 ✓ (la fuente dice «before adoption»; «sin riego» es equivalente); «hacia 6.000-5.200 AP» en AP como la fuente |
| S36 | P10 | 34 | **H**: «el Uruk anterior a la escritura» contradice «the preceding proto-literate Uruk period» (K34: C17); «desde hace unos 4.500 años» frente a «c. 4,500 BP» (regla de AP: C17) |
| S37 | P10 | 24 | sin hallazgo: K35 ✓ (omite «plausible»; «proponen» ya es la etiqueta de hipótesis) |
| S38 | P10 | 17 | sin hallazgo: K36 ✓ («recoge»: Englund cita a Adams y Nissen, p. 43); cierra párrafo con sujeto-fuente (F3) |
| S39 | P11 | 48 | **H**: la tesis de Schmandt-Besserat (la única escritura trazable hasta un antecedente prehistórico) va como hecho hasta que S42 nombra su método (F7); K37 ✓; > 40 palabras; abre con artículo (racha S39-S41) |
| S40 | P11 | 20 | **H** baja: racha de aperturas con artículo (C18); K38 ✓ («ovoids» = óvalos) |
| S41 | P11 | 31 | **H**: «no tenían sintaxis» (afirmativo: C18); las frases de «trescientos tipos» y «sin sintaxis» no están en la entrada (K39: C36); los dos puntos demuestran A (se quedan) |
| S42 | P11 | 32 | sin hallazgo de norma: K40 ✓; «especialista en los textos de Uruk» es dato de la pieza; cierra párrafo con sujeto-fuente (F3); atribuye a Schmandt-Besserat por primera vez el método (F7) |
| S43 | P12 | 28 | sin hallazgo: K41 ✓; «probablemente» es el de la fuente; conversión con AP ✓ |
| S44 | P12 | 23 | sin hallazgo: K42 ✓ |
| S45 | P12 | 38 | **H**: «aparecen» (3) y presente de un hecho único (28: C19); tres fechas en a. C. sin AP (F5); K43 ✓ |
| S46 | P12 | 14 | sin hallazgo de norma: K44 ✓; «tercer milenio a. C.» sin AP (F5) |
| S47 | P13 | 43 | **H**: «aparecen» (3) y «Más al este» (Elam ya está en Irán: C20); K45 ✓; «a caballo entre el IV y el III milenio a. C. (en torno a 4.950 AP)» evaluada en el apartado 8; > 40 palabras |
| S48 | P13 | 36 | **H**: «lo atribuyen» (la fuente: «may lie»: C21; cautela a la entrada: C39); «Matthews y su equipo» (F2, F3); cuatro «y» de binomios (se quedan) |
| S49 | P14 | 40 | sin hallazgo de norma: K47 ✓; los dos puntos anuncian una enumeración (se queda); funde en una frase el 85 % (p. 17) y la lista (p. 39) |
| S50 | P14 | 15 | **H** baja: «El resto son listas de signos, que formaban parte de la enseñanza de los escribas» omite el «probably» de Englund y su frase no está en la entrada (K47: C35) |
| S51 | P14 | 37 | **H**: «aparece» (3: C22); K48 ✓ («probablemente» es el de Lecompte); los dos puntos unen el dato y su inferencia (se quedan) |
| S52 | P14 | 23 | **H** baja: «no precisan» (afirmativo: C23); da como hecho del cuerpo la explicación de Lecompte, sin atribución (K49) |
| S53 | P15 | 18 | sin hallazgo: K50 ✓; «notas al dorso de la tablilla» es la definición en la frase |
| S54 | P15 | 19 | sin hallazgo: K50 ✓ (nota 48: 139 y 113; nota 50: 109 de 113) |
| S55 | P15 | 32 | **H**: «aparecen» (3), «eso plantea» sin actor (47) y tres «y» (4): C24; K51 ✓ |
| S56 | P16 | 31 | **H**: «reúne» da en presente el recuento de 1998 (IV.2.1 y 28: C25); K52 ✓; abre con artículo (racha S56-S59) |
| S57 | P16 | 66 | **H**: 66 palabras (formato V: C26); 11 números y 6 paréntesis de fecha (F4, F5); K53 ✓ (conversiones y recuentos); abre con artículo |
| S58 | P16 | 24 | **H**: «Los autores» sin referente, «pequeñas diferencias» y racha de artículos; con el paso de párrafo que baja P16 de 183 a 124 y 63 palabras (K54: C27) |
| S59 | P16 | 17 | sin hallazgo: K55 ✓; abre con artículo (cola de la racha) |
| S60 | P16 | 45 | **H** (F1): K56; «se reúne» cambia el dato de Dietrich (C28); segunda mitad recapitula S29 y S51 (31); dos pasivas reflejas cuyo actor el cuerpo nombra (68, 86); «UR junta» sujeto y protagonista (17); fusionada con el párrafo final (P16 = 183 palabras: C27) |

**Glosa, recorrida igual (entrada por entrada):**

| Entrada | Cabecera | Veredicto |
|---|---|---|
| (1) | Lazaridis et al.: Los primeros agricultores del Próximo Oriente. | cabecera «Autor: tema» (serie NAT); fuente buscable (revista, volumen, páginas, año ✓); 6 segmentos ✓ letra por letra (título, cuatro citas y «Natufian hunter-gatherers»); «Natufiense» sin cuándo y «Levante» sin definir aquí (C29); «Basal euroasiático» ✓ (K57) |
| (2) | Feldman et al.: Anatolia central. | fuente buscable ✓; 6 segmentos ✓ (título y cinco citas) (K58); «Levante» repetido de (1) (C30) |
| (3) | Barzilai et al.: La cueva de Manot. | fuente ✓ (PNAS 121(51), 2024); 8 segmentos: 7 coinciden y «espeleotemas» no es cita (la fuente dice «speleothems») (C31); faltan las frases de «unas cien personas», del fuego y de la horquilla U-Th (C31); «Paleolítico superior antiguo» no sale en el cuerpo (F10); «Estalagmita» es término del lector (F10) (K59) |
| (4) | Dietrich et al.: Göbekli Tepe. | fuente ✓ (PLoS ONE 14(5), 2019); 10 citas ✓ (con el acento agudo de «Tepe´s» de la fuente); falta la frase de «yacimiento especializado» (C32); «Cisterna» y «Fitolito»: el primero es del lector (F10) (K60) |
| (5) | Haklay y Gopher: La planificación de los recintos. | fuente ✓ (CAJ 30(2), 343-357, 2020); 4 segmentos ✓ (título, dos citas y «enclosure»); la segunda cita (alturas de los pilares) repite las de (4) y el cuerpo no usa nada de ella (F10) (K61) |
| (6) | Herrmann y Schmidt: El agua de Göbekli Tepe. | fuente ✓ (pp. 57-67; editores y editorial ✓); 6 citas alemanas en cursiva ✓ (decisión de Luis) y coinciden con el texto de la carpeta (las dos largas, tras unir los cortes de línea); tabla 1: 153,12, 33,55 y 0,08 ✓; mi suma de las 59 filas con volumen da 153,12 (las filas 52 y 57 no traen volumen); la tabla marca 7 filas «Pfanne» (cubetas someras que el texto distingue de las cisternas) y las suma en la fila que rotula «Gesamt Volumen aller Zisternen»: dato de la fuente, no de la pieza (K62) |
| (7) | UNESCO: Los Ahwar del sur de Iraq. | 6 citas ✓ y licencia CC-BY-SA IGO 3.0 ✓ (texto pegado por Luis); «n.º 1481» y la URL no constan en la carpeta (V1); la última cita («centralized control… first writing system») no la usa el cuerpo (F10); «Delta» y «Sumerio»/«Mesopotamia» son términos del lector (F10); la cita de 2000 a. C. se detiene antes de la cadena (C33) (K63) |
| (8) | Giosan y Goodman: El riego de Sumer. | fuente ✓ (PLoS ONE 20(8), 2025); 5 segmentos ✓ (título y cuatro citas); falta la cautela del dato sobre el alcance del golfo (C34); «proto-literate» está en la cita que S36 contradice (C17) (K64) |
| (9) | Englund: Los textos del Uruk tardío. | 8 segmentos: título, seis citas contra la imagen (hojas 2, 10, 13 y 15: p. 17 ×2, p. 32 ×2, p. 39 y p. 43), sin divergencia, ni de coma, y «casa del cielo» (traducción de «House of heaven», p. 33 ✓); p. 15-233 ✓ (hoja 110); autores, serie y editoriales del volumen no constan en el PDF del capítulo (V2); falta la frase de las listas de signos (C35); «Protocuneiforme» y «Eanna» («casa del cielo», p. 33 ✓) bien identificados (K65) |
| (10) | Schmandt-Besserat: De las fichas a la escritura. | fuente ✓ (Elsevier, 2014); 11 segmentos ✓; faltan «trescientos tipos» y «sin sintaxis» (C36); «Sumer» repetido de (7) (C37); «Pictograma» y «Estilete» son definiciones de la pieza (V3) (K66) |
| (11) | Matthews et al.: Fichas, sellos y escritura en Irán. | fuente ✓ (JANEH 12(2), 215-305, 2025; doi ✓); **cuatro autores nombrados y «et al.» detrás** (C38); la cita de la fragilidad empieza tras «One answer may lie in» (C39); «Protoelamita» y «Susa» ✓ (K67) |
| (12) | Lecompte: Las listas arcaicas de oficios. | fuente ✓ (AOAT 440, Ugarit-Verlag, Münster, 2018, pp. 81-131: portada, hojas 1-5); 3 citas contra la imagen: nota 2 (p. 81), p. 106 y p. 113 ✓ sin divergencia; «KINGAL… su significado exacto se discute» ✓ (p. 83); el nombre de la serie y su volumen (440) constan en la portada: `FUENTES.md` los pide (K68) |
| (13) | Lecompte y Naccaro: Los colofones de las listas arcaicas. | fuente ✓ (ZA 115(1), 1-35, 2025, doi ✓); 3 citas ✓; notas 48 y 50 ✓ (139 y 113; 109 de 113) (K69) |
| (14) | CDLI: Los períodos de Uruk. | 4 etiquetas y 4 recuentos ✓ en las cuatro páginas (361, 203, 1.893, 5.955; «30 de diciembre de 2026» en las citas de cada página); «Uruk» repetido de (7) (C40); la página de Uruk III trae en su línea árabe «ca. 2340-2200 BC»: errata de la fuente que la pieza no usa (K70) |

Pasada de sentido de la glosa: cada entrada sostiene al menos una frase del cuerpo; las entradas (5) y (7) llevan una cita que el cuerpo no usa (F10); ninguna entrada dice qué significa una imagen ni resume el cuerpo (18.2, 52).## 6 · Hallazgos en las cuatro categorías de I.5

Los hallazgos de una sola salida (A u O) están en el apartado 9 con su texto exacto; aquí solo las fricciones (más de una salida), las observaciones y lo que hay que verificar contra fuente. Cada uno lleva norma, cita, alcance y motivo.

### 6.1 · Incumplimientos que requieren decisión y fricciones (solo se apuntan, con norma, cita y motivo)

**F1 · S60, la frase de UR · 31, 38, 68 y 86 (47) · TEXTO.** Cita: «UR junta los pilares de un cerro sin río, las marismas de Uruk y las fichas de arcilla: en Göbekli Tepe la lluvia de las cisternas limita cuánta gente se reúne, y en Uruk el grano se reparte en raciones que se anotan en tablillas.» Alcance: 1 frase de 45 palabras, la única de encuadre. **Cumple «UR como sujeto»** («UR junta», sin presentación previa: VIII quater) y **sus tres hechos tienen respaldo en la glosa**: el cerro sin río (Dietrich, «No springs are known near Göbekli Tepe», entrada 4; Herrmann y Schmidt, «An keiner Stelle sind heute Quellen feststellbar», entrada 6), las marismas de Uruk («originally situated on the margins of freshwater marshes», entrada 7) y las fichas de arcilla (entrada 10). Las dos cláusulas tras los dos puntos: la de las cisternas cambia el dato de Dietrich (C28); la del grano está en Englund, p. 39 («records of rations distributed to officials, to workers and to livestock», entrada 9) y en Lecompte, p. 106 («assigned high quantities of grain, which he probably distributed as rations», entrada 12). Lo que se apunta: (a) esas dos cláusulas **recapitulan S29 y S51** (31: «reordena lo dicho para cerrar»; la prueba de borrar la frase solo quita el encuadre); (b) «se reparte… que se anotan» son dos pasivas reflejas que tapan los actores que el cuerpo sí nombra (el KINGAL, S51; los escribas, S53); (c) la tesis llega solo aquí (reparo 2 de los ocho lectores: 8 de 8). La frase de UR por pestaña, con «UR» como sujeto, es regla de Luis y no se discute; se apunta su forma. Salidas: (a) dejarla con C28; (b) cortar lo que sigue a los dos puntos; (c) nombrar los actores. **Posible reescritura de (c)**, que conserva los tres objetos y las dos cláusulas: Antes: «…limita cuánta gente se reúne, y en Uruk **el grano se reparte en raciones que se anotan en tablillas**.» → Después: «…limita cuánta gente **puede vivir allí**, y en Uruk **el KINGAL reparte el grano en raciones que los escribas anotan en tablillas**.» (carga 48 conservada; el KINGAL «probablemente» reparte, según Lecompte). **Propuesta: (a) con C28**; la forma de la frase es de Luis.

**F2 · atribución irregular en el cuerpo · 56.4, 47 («autores como sujeto: depende») y 38 · TEXTO.** El cuerpo **nombra a ocho fuentes** (Dietrich ×2, Herrmann y Schmidt, Giosan y Goodman, Englund ×2, Schmandt-Besserat, Matthews, Lecompte en S58 y el catálogo CDLI) y **calla seis** (Lazaridis en S5, Feldman en S8-S10 con «Los autores», Barzilai en S16, Haklay y Gopher en S20 con «Un análisis geométrico», la UNESCO en S31-S34 sin atribución y Lecompte y Naccaro en S53-S55; Lecompte 2018 sostiene S49-S52 y solo se nombra en S58). La 56.4 manda dejar la cadena de citas en la glosa y los nombres de personaje en el cuerpo; el criterio de la 47 para autores como sujeto es el verbo (mérito: la persona; contenido: el documento). Salidas: (a) dejarlo (la llamada y la cabecera «Autor: tema» dan el nombre); (b) nombrar las seis que callan; (c) quitar los nombres de las ocho (solo «los autores» y la glosa). **Propuesta: (a)**; C27 nombra a Lecompte en S58 solo porque la frase lo necesita y C24 a Lecompte y Naccaro en S55 por la 47.

**F3 · el molde «autor + verbo de decir» · 27 (capa 3), 38 y 52 · TEXTO.** Cita: «**Los autores** ven además un vínculo genético… y **concluyen** que la migración…» (S10), «**Los autores concluyen** que en la cueva se celebraban rituales colectivos…» (S16), «Un análisis geométrico… halla un patrón común y **concluye** que…» (S20), «**Los autores** las tienen por las instalaciones más antiguas…» (S28), «**Matthews y su equipo concluyen** que las sociedades iranias…» (S48). Alcance: «concluy-» ×5, «muestran» ×4, «Los autores» ×4, «X y su equipo» ×3 y nueve de los 16 cierres de párrafo (S10, S16, S20, S21, S28, S30, S38, S42, S48): es el ritmo de la pieza y la «prosa de resumen de artículos» de los lectores (8 de 8). El molde separa lo que dice la fuente de lo que añade la pieza (regla de este lanzamiento) y por eso no se propone quitarlo; lo que la 27 pide es que, al repetirse, cada aparición haga trabajo distinto: S10 pasa a «sugieren» (C5, verbo de la fuente) y S15-S16 se funden (C9). Salidas: (a) dejar el resto; (b) variar los cierres con la cláusula de dato («…, concluyen los autores»); (c) quitar el verbo de decir donde el dato es una observación (S28, S30). **Propuesta: (a)** tras C5 y C9.

**F4 · cifras y años exactos en el cuerpo · 50, 56 e IV.2.1 · TEXTO.** Cita: «entre 10 y 20 metros de diámetro… de hasta 4 metros… 5,5 metros» (S18), «a unos 3 kilómetros… a unos 5» (S23), «153 metros cúbicos, y la mayor guarda 33,55» (S26), «más de 7.000 artefactos» (S21), «203 objetos de Uruk V… 1.893 de Uruk IV… 5.955 de Uruk III» (S57), «suma 361» (S59). Alcance: 85 cifras y 21 años (batería); 56.1 manda decir en genérico «las magnitudes grandes y las medidas técnicas» y dejar exacta «la cifra pequeña y contable que es la escena misma» (44 habitantes, 61 cavidades, 139 y 113 y 109 colofones); IV.2.1: los datos vivos (los recuentos de un catálogo que «cambia con cada alta») van genéricos en el cuerpo y con fecha en la glosa (la entrada 14 los fecha el 30/12/2026). Los ocho lectores dan por lo más frío de la pieza el recuento del catálogo (deber 4). Precedente de la serie: NATURPOLÍTICA III F7 (Luis: «se dejan las cifras y los años exactos») fue para cifras contables de la escena; las medidas de un pilar o de una cisterna no lo son. Salidas: (a) dejarlas; (b) generalizar las medidas técnicas y los recuentos del catálogo y dejar exactas las contables; (c) todo en genérico. **Posible reescritura de (b):** Antes: «Su volumen total es de **153 metros cúbicos**, y la mayor guarda **33,55**.» → Después: «Su volumen total es de **unos 150 metros cúbicos**.» (la exacta ya está en las entradas 4 y 6); Antes: «…203 objetos de Uruk V…, 1.893 de Uruk IV… y 5.955 de Uruk III» → Después: «…**unos doscientos** objetos de Uruk V…, **cerca de dos mil** de Uruk IV… y **casi seis mil** de Uruk III». **Propuesta: (b)**; la decisión es de Luis porque la pieza es de cifras.

**F5 · fechas solo en a. C. · regla de AP de NAT («cuando ayuda») · TEXTO.** Cita: «entre el IV y el III milenio a. C.» (S31), «Hacia 3200 a. C. las tablillas sustituyeron a los sobres; hacia 3100 a. C. aparecen los pictogramas… y hacia 3000 a. C., los signos fonéticos» (S45), «Hasta el tercer milenio a. C.» (S46). Alcance: 5 fechas sin su conversión; las demás expresiones en a. C. de la pieza (14) la llevan. La regla de Luis conserva el patrón «a. C. (AP)» «cuando ayuda»; la de S45 repite S39 (3200) y S43 (3500) y los ocho lectores dicen que la doble datación «satura» (deber 3, 8 de 8). Salidas: (a) dejarlas; (b) añadir el AP: «entre el IV y el III milenio a. C. (de 5.950 a 3.950 AP)», «hacia 3200 a. C. (5.150 AP)… hacia 3100 a. C. (5.050 AP)… hacia 3000 a. C. (4.950 AP)», «Hasta el tercer milenio a. C. (4.950 AP)»; (c) solo AP en todas. **Propuesta: (a).**

**F6 · siete `<h4>` en 1.627 palabras · 25 y 39 · TEXTO.** 7 `<h4>` en 1.627 palabras: 4,3 por 1.000 (referencia 2-3); tramos de 74, 207, 125, 145, 192, 205, 313 y 368 palabras (media 204: la 25 llama «costumbre de maqueta» a ~200). Test ancla: los siete marcan un giro de lugar o de tema (el origen genético; Manot; el santuario; el agua; Uruk; de la ficha a la tablilla; las raciones) y ninguno es un separador de párrafo; algunos títulos informan más que invitan («El agua de Göbekli Tepe», «Los primeros agricultores»). Salidas: (a) dejarlos hasta la revisión final (Norma 25, punto 5: «mientras tanto no se funden ni parten secciones»); (b) fundir «Manot» con «Göbekli Tepe, un santuario planeado» o «De la ficha a la tablilla» con «Raciones, listas y escribas»; (c) quitar alguno. Los títulos son de Luis (`(*-tit)`). **Propuesta: (a).**

**F7 · S39-S41, la tesis de Schmandt-Besserat dicha como hecho · 13 y 44 · TEXTO.** Cita: «La escritura cuneiforme, creada en Mesopotamia hacia 3200 a. C. (5.150 AP), es la única que puede rastrearse hasta un antecedente prehistórico: un sistema de contar y registrar bienes con fichas de arcilla…» (S39); la autora no se nombra hasta S42 («pese a las críticas que ha recibido el método de Schmandt-Besserat»). La fuente es la tesis de la autora (entrada 10) y S42 cuenta que su método tiene críticos: el lector recibe tres frases como hecho y luego descubre de quién son. Salidas: (a) dejarlo (S42 lo corrige y la llamada {10} está en S39); (b) atribuir en S39. **Posible reescritura de (b):** Antes: «La escritura cuneiforme, creada en Mesopotamia hacia 3200 a. C. (5.150 AP), es la única que puede rastrearse hasta un antecedente prehistórico: un sistema de contar…» → Después: «**Schmandt-Besserat rastrea** la escritura cuneiforme, creada en Mesopotamia hacia 3200 a. C. (5.150 AP), **hasta** un sistema de contar y registrar bienes con fichas de arcilla de formas geométricas, usadas de 8000 a 3500 a. C. (de 9.950 a 5.450 AP){10}» (conserva «la única» en la entrada 10; el nombre pasa de S42 a S39). **Propuesta: (b).**

**F8 · S21, los cereales de Göbekli Tepe · 13 y cotejo (K21) · TEXTO.** Cita: «Dietrich y su equipo analizan más de 7.000 artefactos y muestran que la mayoría de las herramientas de molienda sirvió para procesar cereales; los fitolitos confirman la presencia masiva de cereal.» Dietrich escribe que el análisis de los restos y de los fitolitos indica «the presence of wild einkorn and barley» y que distinguir por fitolitos entre silvestres y domesticados «is a challenging task»; CULTURA (α) dice que en Göbekli Tepe «la arquitectura monumental es anterior a la extensión de la agricultura». La pieza trata «los primeros agricultores»: el lector que lee «cereales» en esa sección puede leer agricultura donde Dietrich lee cereal silvestre. Salidas: (a) dejarla; (b) «procesar cereales **silvestres**» (palabra de la fuente). **Propuesta: (b).**

**F9 · cursiva de términos antiguos · 16 y 63.2 · TEXTO y GLOSA.** Cita: «el KINGAL» (S51; entrada 12 ×2), «el sector Eanna» (S56; entrada 9 ×2), «Pre-Writing» (S59; entrada 14). La 16 pide cursiva para «extranjerismos antiguos y mitológicos (*Abzu*, *Zamzam*)»; la práctica del libro es otra: «Abzu» 15 veces en redonda y 0 en cursiva, «Enki» 31 y 0, «Nammu» 15 y 0, «Eanna» 3 y 0; la asiriología escribe los nombres de signos en mayúsculas. Salidas: (a) dejarlos en redonda (el precedente del libro y la convención de la fuente); (b) cursiva para KINGAL y Eanna; (c) también para «Pre-Writing». **Propuesta: (a).**

**F10 · glosa: lo que el lector ya sabe y lo que el cuerpo no usa · 18, 55.3 y 55.12 · GLOSA.** Alcance: (a) términos de la cultura del lector con definición: «Estalagmita» (3), «Cisterna» (4), «Delta» (7), «Cuneiforme» (8), «Pictograma» (10), «Mesopotamia» y «Sumerio» (7), «Monolítico» (5); (b) «Paleolítico superior antiguo» (3) no sale en el cuerpo (18.7: el encabezado es la palabra del cuerpo que anota); (c) la segunda cita de (5) (alturas de los pilares, que da (4)) y la última de (7) («the centralized control of resources and surplus which gave rise to the first writing system») no sostienen ninguna frase del cuerpo. 55.8: el nivel 2 no se poda; la poda actúa sobre el nivel 1 y sobre lo que el cuerpo no usa. Salidas: (a) dejar la glosa (las citas son lo que busca el revisor de fuentes); (b) podar (a) y (b) y llevar (c) a GLOSAS EXTENDIDAS (55.4). La frontera del lector es de Luis (55.12.e: «el adulto culto no especialista, en español»). **Propuesta: (b) solo para «Paleolítico superior antiguo» y, si Luis fija la frontera, «Estalagmita», «Cisterna» y «Delta».**

### 6.2 · Observaciones de alto nivel sin intervención recomendada

1. **Solapes (XVIII, regla 1).** CULTURA (α): Göbekli Tepe («la arquitectura monumental es anterior a la extensión de la agricultura: sus pilares tienen forma de 'T'», «Cada pilar… una figura humana estilizada») y Uruk («unas 5.000 tablillas protocuneiformes, c. 3350-3000 a. C.»); «LA 'T' ANTES DE LA LETRA · DE EKAIN A GÖBEKLI TEPE» (el pilar «en forma de 'T'», 10 menciones de Göbekli); NATURPREHISTORIA VII (define «Natufiense» con otras palabras: «cultura de cazadores-recolectores del Levante»); NATURORGANIGRAMA (apartado de aparato que describe la pieza). **No duplica contenido**: la VIII aporta el origen local de los primeros agricultores, Manot, las 61 cisternas, el ciclo ficha-sobre-tablilla y los colofones, que ninguna de las otras trae. Tres lectores señalan el solape con CULTURA (nota 442); no hay rayuela entre las piezas (la decide Luis). Fechas compatibles: CULTURA «c. 3350-3000 a. C.» = Uruk IV y III del catálogo.
2. **Cinco cronologías de la escritura conviven**: Schmandt-Besserat (tablillas hacia 3200 a. C.; S45), el catálogo (Uruk IV de 3350 a 3200 con 1.893 objetos; S57), Lecompte (Uruk IV de 3200 a 3100; nota 2), Englund (fig. 2, p. 22: Uruk tardío de 3400 a 3100 aprox.; p. 16: «ca. 3200-2700 B.C.» para los niveles Uruk IV y III) y CULTURA (c. 3350-3000). La pieza reconoce una diferencia (la de Lecompte con el catálogo: C27) y no la de Schmandt-Besserat con el catálogo (tablillas desde 3200 frente a Uruk IV desde 3350). Ninguna cifra está atribuida al autor equivocado; la pieza no cita el cuadro de Englund.
3. **La tesis llega con la última frase.** Es la regla de NAT (una frase de encuadre por pestaña) y la de Luis; el reparo 2 de los lectores (8 de 8) se anota para el análisis 12 y para la fila 9; F1 apunta la forma.
4. **Lectura de ocho lectores (nota 442, posterior a mi carpeta).** Nota 3,80 ajustada → α; reparos de 4 o más de 8: (1) prosa de resumen sin voz propia (F3, fila 73), (2) tesis pegada (F1), (3) doble datación (F5), (4) recuento de CDLI (F4, C26), (5) arranque genético (S5: C3) y (6) colofones (sin norma; análisis 7). Lo vivo: las 61 cisternas y el cerro sin río, las fichas que pasan a sobres y tablillas, Manot (el fuego para alumbrar el fondo oscuro). Decisión sobre los deberes: pendiente de Luis (nota 442). El Ultra no puntúa.
5. **Datos que el cuerpo da y que ninguna fuente cita como la pieza**: «Englund, especialista en los textos de Uruk» (S42): descripción de la pieza, cierta y verificable por el capítulo; se queda.
6. **La síntesis de la UNESCO como fuente de un dato científico.** «Unos 200 kilómetros tierra adentro» (S32) es la cifra de la «Brief Synthesis» del bien, no de un artículo; Giosan y Goodman, que la pieza cita después, dicen que el alcance del golfo «has been debated» y tratan los 200 km como el alcance de la marea en el Shatt al-Arab. C34 lleva la cautela a la glosa.
7. **Dietrich cita a Herrmann y Schmidt** (su referencia [117]) para el volumen de 153 m³: el cuerpo atribuye las 61 cavidades a Herrmann y Schmidt y deja el volumen sin autor (S26); no hay contradicción.
8. **La suma de la tabla 1.** Las 59 filas con volumen suman 153,12 m³ e incluyen 7 filas «Pfanne» que el texto distingue de las cisternas; «su volumen total es de 153 metros cúbicos» (S26) es el dato de la fuente, que lo rotula «Gesamt Volumen aller Zisternen».
9. **S27 «Encima, canalillos…»**: «encima» puede leerse «además»; la fuente dice «oberhalb der Zisternen» (más arriba). Se anota sin corrección porque el contexto («tallados en la roca», «hacia ellas») lo desambigua.
10. **Las 40 hectáreas del prefacio de Englund** (p. 16: «a size of some 40 hectares 5100 years ago») **no se usan** (decisión de Luis; comprobado: 0 apariciones de «hect» en el cuerpo y en la glosa), tampoco las «muescas» del Zarziense, Mithen-Donald, el vínculo Ekain-Uruk ni `A- ALTXERRI Y EKAIN` (0 apariciones).
11. **Un hecho de método: la errata de una fuente.** La página de CDLI de Uruk III trae en su línea árabe «ca. 2340-2200 BC» y en su nombre inglés «ca. 3200-3000 BC»; la pieza usa el nombre inglés. Errata de la fuente.

### 6.3 · Hallazgos orgánicos sin texto plano

- **Cursivas M1** (9.2).
- **`FUENTES.md` (Norma 61, punto 10):** el registro ya recoge las 14 fuentes (líneas 714-727); faltan datos que este lanzamiento verificó: filas propuestas en el apartado 11 (no se escribe en `FUENTES.md`).
- **Citas literales con la ortografía de la fuente:** «Tepe´s» (acento agudo), «m3», «~80–90%» y «85%», y las comillas inglesas (63.3.b): se quedan.

### 6.4 · Verificar contra fuente (no se dan por falsos; Claude los cierra con los textos cuando estén en el entorno)

- **V1 · «n.º 1481» y `whc.unesco.org/en/list/1481` (entrada 7).** El texto de la carpeta (pegado por Luis) no trae el número del bien ni la dirección; `FUENTES.md` los da. No verificable en la carpeta; de memoria coincide.
- **V2 · Datos del volumen de Englund (entrada 9).** Autores del volumen (Bauer, Englund y Krebernik), título («Mesopotamien: Späturuk-Zeit und Frühdynastische Zeit»), serie (OBO 160/1), ciudades y editoriales («Friburgo y Gotinga: Universitätsverlag y Vandenhoeck & Ruprecht») no constan en el PDF, que solo contiene el capítulo (pp. 15-233, verificadas en la hoja 110). **Y en la entrada 10:** la carpeta dice «James Wright, ed.» y «INTERNATIONAL ENCYCLOPEDIA OF SOCIAL AND BEHAVIORAL SCIENCES»; la entrada escribe «James D. Wright» y «…of the Social & Behavioral Sciences». No verificable en la carpeta; de memoria coinciden.
- **V3 · Ortografía y definiciones que dependen del DLE** (`dle.rae.es` no es consultable desde el entorno): «zagrio», «natufiense», «protoelamita», «protocuneiforme», «yerma» (C14), y las definiciones de nivel 1 que son de la pieza («Pictograma», «Estilete», «Fitolito», «Delta», «Cuneiforme», «Zagros»).
- **V4 · El suplemento (SI Appendix) de Barzilai.** La horquilla U-Th de los surcos (59,3-27,8 ka) y el método de Jacobs se leen del texto principal; las figuras S14 y S16 no están en la carpeta.

### 6.5 · Categoría «sin incumplimientos sustanciales»

Lo que queda tras C1-C40: «No hay incumplimientos normativos sustanciales. Las observaciones restantes pertenecen al plano editorial y no deben tratarse como correcciones automáticas»: F1-F10 y las observaciones 1-11 de 6.2 son editoriales; V1-V4 son de fuente.

### 6.6 · Tabla Margarita

Críticas entrantes: los seis deberes de la lectura de ocho lectores (nota 442; el único trabajo externo pendiente) y lo que el borrador y la nota 441 dejan fuera. Se resuelven aquí:

| Pieza | Hallazgo | Fuente | Veredicto | 🌼 | Motivo |
|---|---|---|---|---|---|
| NATURPREHISTORIA VIII | prosa de resumen de artículos, sin voz propia ni hilo narrativo (8 de 8) | nota 442, deber 1 | Real | QUEDA | la regla de NAT (una sola frase de UR por pestaña; sin «lectura mía») hace de la voz de las fuentes la de la pieza; se corrige el molde repetido (C5, C9) y se anota F3 |
| NATURPREHISTORIA VIII | la tesis de UR llega solo en la última frase, pegada (8 de 8) | nota 442, deber 2 | Real | QUEDA | decisión de Luis (frase de encuadre única, al final); F1 apunta su forma |
| NATURPREHISTORIA VIII | la doble datación a. C./AP en cada cifra satura (8 de 8) | nota 442, deber 3 | Real | QUEDA | los patrones son decisión de Luis; F5 |
| NATURPREHISTORIA VIII | el recuento de objetos de CDLI es lo más frío (8 de 8) | nota 442, deber 4 | Real | CORRIGE | S57 supera el máximo de 58 palabras (C26) y las cifras vivas van a F4 |
| NATURPREHISTORIA VIII | el arranque genético enfría (6 de 8) | nota 442, deber 5 | Real | CORRIGE | S5 supera el máximo de 58 palabras (C3); el resto son los datos de Lazaridis y Feldman |
| NATURPREHISTORIA VIII | el tramo de colofones enfría (6 de 8) | nota 442, deber 6 | Real | QUEDA | sin norma que lo corrija; deriva leve (fila 7); decisión de contenido de Luis |
| NATURPREHISTORIA VIII | solapamiento con Cultura en Göbekli Tepe y Uruk (3 lectores) | nota 442 | Falso positivo | N-A | el tema es común y el contenido no se duplica (6.2.1) |
| NATURPREHISTORIA VIII | las 40 hectáreas de Uruk del prefacio de Englund | borrador («Por comprobar») | Real | QUEDA | la cifra está en la p. 16 y no entra: ni cuerpo ni glosa la usan |
## 7 · Cotejo cuerpo-glosa (tarea propia de esta pieza)

### 7.1 · Método y resultado

**Fuentes y cómo se leyeron.** Once fuentes con texto (Lazaridis, Feldman, Barzilai, Dietrich, Haklay y Gopher, Giosan y Goodman, Schmandt-Besserat, Matthews, Lecompte y Naccaro, la UNESCO de Luis y Herrmann y Schmidt en su transcripción en orden de lectura) se cotejaron **por programa, letra por letra** (sin espacios ni cortes de línea, pero **conservando las comillas tipográficas y el acento de «Tepe´s»**); lo que no pasó el programa se leyó a mano. Las dos fuentes escaneadas se leyeron **con la herramienta Read sobre la imagen**: **Englund 1998** (hojas 1-2, 5, 10, 13, 15 y 110: pp. 15-17, 22, 32-33, 39, 43 y 232-233; p. 17 y p. 32 ampliadas a 200 y 230 ppp) y **Lecompte 2018** (hojas 1-5, 9-11, 34, 40-42 y 59: portada, pp. 81-83, 106, 112-114 y 131). Las cuatro páginas CDLI se leyeron enteras (el recorte de 6.000 caracteres **sí** trae los recuentos: 361, 203, 1.893 y 5.955). **Las citas de Englund y de Lecompte 2018 son transcripción manual de esas imágenes: no hallé divergencia con la página, ni de una coma.** Límite: la imagen de Englund está a unos 100 ppp; cada cita se leyó en la hoja entera y el arranque de las de las pp. 17, 32, 39 y 43 se amplió a 200-230 ppp; una coma frente a un punto y coma en el resto de cada cita tiene ese límite de resolución. Lecompte 2018 es un PDF tipografiado y se lee sin límite.

**Resultado.** De los **90 segmentos entrecomillados de las 14 entradas, 88 coinciden letra por letra con su fuente** (14 títulos, 4 etiquetas de CDLI, «Natufian hunter-gatherers», «enclosure», las citas inglesas, las seis alemanas y las seis de Englund contra la imagen) y **2 son traducciones entre comillas**: «casa del cielo» (Eanna; correcta: «House of heaven», Englund p. 33) y «espeleotemas» (la entrada la atribuye a los autores y Barzilai escribe «speleothems»: C31). Las cinco citas del cuerpo («basal euroasiático», «edificios especiales», «tres cestas de grano y tres jarras de aceite», «escriba», «Pre-Writing») están en una entrada. **Divergencias de sentido** (traducción del autor del libro frente al original): K34 (no coincide) y, parciales, K02, K07, K10, K11, K14, K15, K18, K22, K23, K29, K32, K39, K46, K47, K52, K54 y K56 en el cuerpo, y K59, K60 y K67 en la glosa. **Errata de la fuente frente a errata de la pieza:** ninguna errata de la pieza en las citas; erratas de las fuentes que la pieza no usa: la línea árabe de CDLI para Uruk III («ca. 2340-2200 BC»); la tabla 1 de Herrmann y Schmidt deja sin volumen las filas 52 y 57. **Paginación:** Herrmann y Schmidt pp. 57-67 ✓ (índice y bibliografía); Englund pp. 15-233 ✓ (hojas 1 y 110) y las páginas citadas (17, 32, 39, 43) ✓; Lecompte pp. 81-131 ✓ (hojas 9 y 59) y la nota 2 (p. 81), p. 106 y p. 113 ✓; Lecompte y Naccaro notas 48 y 50 ✓.

### 7.2 · Tabla de cotejo

| K | Frase | Qué afirma el cuerpo | Entrada | ¿Sostenido? | Comprobación contra fuente |
|---|---|---|---|---|---|
| K01 | S1 | los primeros agricultores del Próximo Oriente descienden de poblaciones locales muy distintas entre sí | (1) | sí | Lazaridis: «The first farmers of the southern Levant… and Zagros Mountains… were strongly genetically differentiated, and each descended from local hunter-gatherers»; es el resumen de S5 (generaliza «del Próximo Oriente»; Feldman añade Anatolia) |
| K02 | S2 | un bloque grabado con signos geométricos lleva unos 36.000 años en el fondo oscuro | (3) | **parcial** | Barzilai: las costras de los surcos coinciden con espeleotemas de «~37 to 35 ka BP» (fecha de la costra, posterior al grabado); la datación U-Th de los surcos da «before 27.8 ka and post 59.3 ka»; «unos 36.000» es el centro de 37-35 (C31 trae la horquilla a la entrada) |
| K03 | S3 | tres recintos de pilares en T se levantan con un solo plan | (5) | sí | Haklay y Gopher: «three of the stone-built large enclosures were planned and initially built as a single project»; tiempo y 'T': C1 |
| K04 | S4 | las fichas de arcilla acaban en tablillas en Uruk, ciudad entre marismas, hacia 3200 a. C. (5.150 AP) | (7), (10) | sí | Schmandt-Besserat: «ca. 3200 BC»; UNESCO: «margins of freshwater marshes»; 3200 + 1950 = 5.150 ✓ |
| K05 | S5 | ADN de 44 habitantes, de 12.000 a 1.400 a. C. (de 13.950 a 3.350 AP); los primeros agricultores del Levante meridional y de los Zagros, poblaciones muy distintas; cada una de cazadores-recolectores locales | (1) | sí | Lazaridis, resumen: «44 ancient Near Easterners ranging in time between ~12,000-1,400 BCE, from Natufian hunter-gatherers to Bronze Age farmers»; «strongly genetically differentiated»; 12.000 + 1.950 = 13.950 ✓ y 1.400 + 1.950 = 3.350 ✓; el cuerpo quita el «~» |
| K06 | S6 | cerca de la mitad de su ascendencia de un linaje «basal euroasiático», sin apenas mezcla con neandertales | (1) | sí | «derived around half their ancestry from a ‘Basal Eurasian’ lineage that had little if any Neanderthal admixture»; definición de la entrada ✓ («separated from other non-African lineages prior to their separation from each other») |
| K07 | S7 | en la Edad del Bronce zagrios, levantinos y agricultores de Anatolia se habían mezclado… y la diferenciación se redujo | (1) | **parcial** | «had mixed with each other and with the hunter-gatherers of Europe to drastically reduce genetic differentiation»: el cuerpo calla «drastically» (C4) |
| K08 | S8 | genoma de un cazador-recolector de unos 15.000 años y de siete agricultores de Anatolia y del Levante: continuidad del 80 al 90 % | (2) | sí | Feldman: «15,000-year-old Anatolian hunter-gatherer… seven Anatolian and Levantine early farmers… high genetic continuity (~80–90%)» ✓ |
| K09 | S9 | dos aportes posteriores: uno temprano, emparentado con Irán y el Cáucaso; otro más tardío, ligado al Levante | (2) | sí | «two distinct incoming ancestries: an early Iranian/Caucasus related one and a later one linked to the ancient Levant» ✓ |
| K10 | S10 | vínculo genético entre el sur de Europa y el Próximo Oriente anterior a hace 15.000 años; concluyen que la migración tuvo un papel limitado | (2) | **parcial** | «a genetic link between southern Europe and the Near East predating 15,000 years ago» ✓; «Our results **suggest** a limited role of human migration»: la fuente sugiere y el cuerpo «concluyen» (C5) |
| K11 | S11 | en Manot, un bloque grabado se alza en la parte más profunda, dentro de un recinto separado de las zonas donde se vivía | (3) | **parcial** | «engraved boulder stands out», «deepest part of Manot Cave», «segregated from the living areas» ✓; el bloque pesa 28 kg y mide 29 × 22 × 25 cm, «set in a niche adjacent to the northeastern gallery wall»: «se alza» no es «stands out» (C6) |
| K12 | S12 | los surcos dibujan signos geométricos que sugieren una tortuga | (3) | sí | «displaying geometric signs suggesting a unique representation of a tortoise» ✓ |
| K13 | S13 | las costras de calcita tienen valores isotópicos que coinciden con los de las estalagmitas de hace entre 37.000 y 35.000 años (AP) | (3) | sí | «alignment with values found in speleothems from the cave dated to ~37 to 35 ka BP» ✓; BP → AP (C7) |
| K14 | S14 | una estalagmita de 36.000 años contiene partículas de ceniza de madera: se encendió fuego para alumbrar el fondo oscuro | (3) | **parcial** | «Examination of stalagmite laminae (36 ka BP) near the engraved boulder revealed a significant presence of wood ash particles» ✓; «se encendió fuego para alumbrar» = «This finding provides evidence for using fire to illuminate the dark, deep part of the cave during rituals» (inferencia de los autores; su frase no está en la entrada: C31); omite «near the engraved boulder» (C8) |
| K15 | S15 | pruebas acústicas: el recinto sirve para conversar y escuchar discursos; en sus 100 m² caben unas cien personas | (3) | **parcial** | «well suited for communal gatherings, facilitating conversations, speeches, and hearing» ✓; «spans an area of 100 m2» ✓; «unas cien personas» = «could easily accommodate a substantial group of people (ca. 100 individuals; Jacobs’ method… 0.93 m2 per person)»: frase que la entrada no trae (C31) |
| K16 | S16 | los autores concluyen que se celebraban rituales colectivos hace entre 38.000 y 36.000 años | (3) | sí | «approximately 38,000 to 36,000 y ago»; «this study provides a conclusive response» ✓ |
| K17 | S17 | Göbekli Tepe, en el sureste de Anatolia, se levanta entre el X y el IX milenio a. C. (de unos 11.950 a unos 9.950 AP) | (4) | sí | «southeastern Anatolia (10th / 9th millennium BC)» ✓; el X milenio a. C. empieza en 10.000 a. C. (11.950 AP) y el IX termina en 8.000 a. C. (9.950 AP) ✓; tiempo: C10 |
| K18 | S18 | edificios redondos u ovalados de 10 a 20 m de diámetro; pilares de caliza en T en los muros, de hasta 4 m, alrededor de dos centrales de hasta 5,5 m; brazos, manos y ropa en relieve | (4) | **parcial** | «inner diameters of 10–20 m»; «pillars in the walls stand up to 4 m high… two bigger central pillars, reaching 5.5 m. Depictions of arms, hands and clothing on some pillars» ✓; el cuerpo quita «inner» (C11) y escribe «en relieve» (Dietrich llama relieves a los animales y símbolos de «many pillars») |
| K19 | S19 | los edificios rectangulares, posteriores, tienen pilares en T de hasta 2 m | (4) | sí | «Especially the larger buildings feature up to 2 m high T-shaped pillars»; «partially younger layer» ✓; omite «sobre todo los mayores» y «mostly undecorated»: matiz que se deja |
| K20 | S20 | un análisis geométrico halla un patrón común y concluye que tres de los grandes recintos se proyectaron y empezaron a levantar como un solo proyecto | (5) | sí | «an underlying geometric pattern… three of the stone-built large enclosures were planned and initially built as a single project» ✓ |
| K21 | S21 | más de 7.000 artefactos; la mayoría de las herramientas de molienda sirvió para procesar cereales; los fitolitos confirman la presencia masiva de cereal | (4) | sí | «We analyzed more than 7000 artifacts»; «most of which have been used for the processing of cereals»; «phytolith analysis confirms the massive presence of cereals» ✓; los cereales son silvestres en el artículo («wild einkorn and barley»): F8 |
| K22 | S22 | cresta montañosa árida, algo inusual entre los asentamientos neolíticos contemporáneos, que suelen estar junto a fuentes de agua | (4) | **parcial** | «remote location on a barren mountain ridge is very unusual compared to the setting of contemporaneous Neolithic settlements, which are regularly located next to water sources»: «barren» no es «árida» y «very» no es «algo» (C14) |
| K23 | S23 | no se conocen manantiales cerca: el arroyo estacional Mucid Dere a unos 3 km al oeste y los lagos más próximos a unos 5 | (4), (6) | **parcial** | «No springs are known near Göbekli Tepe… the Mucid Dere, runs at a distance of ca. 3 km to the west; the nearest outlet lakes are located ca. 5 km away at Edene to the northeast and Germuş to the southwest» ✓; los «lagos» de Dietrich son los «manantiales» de Edene y Germuş que S24 cuenta con otra cifra de Herrmann y Schmidt (C15) |
| K24 | S24 | una meseta de caliza de menos de un km², con los manantiales de Edene y de Germuş a unos 5 km en línea recta | (6) | sí | «weniger als einen Quadratkilometer messenden Plateaufläche, die als potentieller Einzugsbereich für Quellen zur Verfügung steht»; «Quelltopf von Edene… Quelle von Germuş… 5 km Luftlinie» ✓; el cuerpo no dice por qué se mide la meseta (C15) |
| K25 | S25-S26 | 61 cavidades con aspecto de cisterna en el flanco oeste, con alta probabilidad la mayoría lo son; volumen total 153 m³, la mayor 33,55 | (6) | sí | «insgesamt 61 Anlagen festgestellt, die zisternenartigen Charakter besitzen»; «mit hoher Wahrscheinlichkeit mehrheitlich um Zisternen»; tabla 1: 153,12 y 33,55 ✓ (suma de las 59 filas con volumen = 153,12; incluye 7 «Pfanne») |
| K26 | S27 | canalillos tallados en la roca llevan hacia ellas el agua de lluvia | (6) | sí | «Die Rinnen orientieren sich… und ermöglichten – auch wenn sie nur sehr fragmentarisch erhalten sind – bei Niederschlägen die Füllung der Zisternen»; el texto añade que «münden aber nicht direkt in diese und bilden auch kein System von Zuleitungskanälen»: la cautela va en la cita (nivel 2) |
| K27 | S28 | las instalaciones más antiguas conocidas para obtener agua potable | (6) | sí | «die bisher ältesten bekannten Anlagen zur Gewinnung von Trinkwasser» ✓ |
| K28 | S29 | la lluvia de otoño e invierno llena las cisternas; su capacidad limita cuánta gente podía vivir allí de forma permanente | (4) | sí | «rainwater would only be constantly available during autumn/winter to refill the cisterns… limits the possible number of people permanently present on site» ✓ |
| K29 | S30 | yacimiento especializado, con una gran concentración de «edificios especiales»; no descartan que un grupo pequeño residiera allí todo el año | (4) | **parcial** | «We see these peculiarities as evidence for a specialized site, with a high concentration of ‘special buildings’» (frase que la entrada no trae: C32); «This does not rule out the possibility that a smaller group of people actually lived at Göbekli Tepe permanently» ✓ (C16 la afirma) |
| K30 | S31 | Uruk, Ur y Eridu, ciudades sumerias, entre el IV y el III milenio a. C. en el delta pantanoso del Tigris y el Éufrates | (7) | sí | «Sumerian cities and settlements that developed… between the 4th and the 3rd millennium BCE in the marshy delta of the Tigris and Euphrates rivers» ✓ |
| K31 | S32-S33 | entre 5000 y 3000 a. C. (de 6.950 a 4.950 AP) el mar llegó a unos 200 km tierra adentro; esa llanura fue el corazón donde florecieron las primeras ciudades; las tres, en el borde de marismas de agua dulce | (7) | sí | «Between 5000 and 3000 BC, sea water level reached its maximum extent some 200 km inland of the present coastline… The marshy and moving landscape of this deltaic plain was the heartland where the first cities flourished… originally situated on the margins of freshwater marshes» ✓; Giosan y Goodman: el alcance del golfo «has been debated» (C34) |
| K32 | S34 | desde 2000 a. C. (3.950 AP) el mar retrocedió; clima más árido, marismas secas, ciudades en declive | (7) | **parcial** | «Starting in 2000 BC, the sea regressed… more arid environment leading to the drying up of the ancient marshes and in turn to the decline of the great cities» ✓; la cita de la entrada se detiene en «the south» (C33) |
| K33 | S35 | en el período de Uruk, hacia 6.000-5.200 AP, los excedentes agrícolas resultan difíciles de explicar sin riego a gran escala | (8) | sí | «Uruk period (c. 6,000–5,200 y BP)»; «contemporary agricultural surpluses are hard to explain before adoption of large-scale irrigation systems» ✓ |
| K34 | S36 | textos y canales prueban obras hidráulicas grandes desde hace unos 4.500 años; en el Uruk anterior a la escritura el riego solo se deduce de forma indirecta | (8) | **no** | «Cuneiform texts and radiocarbon-dated canals attest to such large-scale hydraulic works from c. 4,500 BP, but during the preceding proto-literate Uruk period, irrigation is only indirectly inferred»: el Uruk «proto-literate» es el de las primeras tablillas (el cuerpo lo cuenta en S39-S45); «anterior a la escritura» dice lo contrario (C17); `FUENTES.md` ya escribe «Uruk protoliterario» |
| K35 | S37 | Giosan y Goodman proponen que el riego por mareas arrancó la agricultura intensiva y diversificada que impulsó la urbanización | (8) | sí | «We propose that tidal irrigation offers a plausible jumpstarting mechanism for high-yield, diversified agriculture providing an impetus for urbanization» ✓ («proponen» conserva la etiqueta; se pierde «plausible») |
| K36 | S38 | Englund recoge un gran movimiento de población hacia la región que rodea a Uruk | (9) | sí | p. 43: «As Adams and Nissen have shown, the Uruk period saw a substantial population movement into the Babylonian alluvial plain, above all into the region surrounding the southern center of Uruk» ✓ (Englund cita a Adams y Nissen: «recoge») |
| K37 | S39 | la escritura cuneiforme, creada en Mesopotamia hacia 3200 a. C. (5.150 AP), es la única que puede rastrearse hasta un antecedente prehistórico: fichas de arcilla de formas geométricas, de 8000 a 3500 a. C. (de 9.950 a 5.450 AP) | (10) | sí | «The cuneiform script… ca. 3200 BC… is also the only writing system which can be traced to its earliest prehistoric origin»; «clay tokens… (8000–3500 BC)»; «mostly of geometric forms» ✓; es la tesis de la autora (F7) |
| K38 | S40 | un cono y una esfera, una medida pequeña y otra grande de grano; los óvalos, jarras de aceite | (10) | sí | «a cone and a sphere stood respectively for a small and a large measure of grain, and ovoids represented jars of oil» ✓ |
| K39 | S41 | repertorio de unos trescientos tipos; sin sintaxis; tres conos y tres óvalos, en cualquier orden, «tres cestas de grano y tres jarras de aceite» | (10) | **parcial** | «The repertory of some three hundred types of counters»; «the token system made no use of syntax»; «Three cones and three ovoids, scattered in any way…» ✓: las dos primeras no están en la entrada (C36) |
| K40 | S42 | Englund tiene por correcta esa derivación pese a las críticas al método de Schmandt-Besserat | (9) | sí | p. 17: «Despite occasionally heavy-handed criticism of her methodology, there can be little doubt that her general proposition of the derivation of proto-cuneiform writing from these early discrete symbols… is correct» ✓ |
| K41 | S43 | hacia 3500 a. C. (5.450 AP), en Sumer y en Elam, las fichas que probablemente representaban una deuda se guardaban en sobres huecos | (10) | sí | «around 3500 BC, Elam was under Sumerian domination… tokens, probably representing a debt, were stored in envelopes until payment»; «hollow ball» ✓ |
| K42 | S44 | algunos contables imprimieron las fichas en la superficie del sobre para comprobar su contenido; esas marcas, los primeros signos de escritura | (10) | sí | «Some accountants… impressed the tokens on the surface of the envelope… so that the shape and number of counters held inside could be verified… These markings were the first signs of writing» ✓ |
| K43 | S45 | hacia 3200 las tablillas sustituyeron a los sobres; hacia 3100 los pictogramas con estilete y los números; hacia 3000 los signos fonéticos para nombres de personas | (10) | sí | «About 3200 BC… clay tablets… replaced the envelopes»; «Pictographs… appeared about 3100 BC»; «numerals»; «About 3000 BC, the creation of phonetic signs» («to transcribe the name of individuals») ✓; tiempo: C19 |
| K44 | S46 | hasta el tercer milenio a. C. la escritura se usó solo para la contabilidad | (10) | sí | «Writing was used exclusively for accounting until the third millennium BC» ✓ |
| K45 | S47 | fichas modeladas desde el Neolítico antiguo; tablillas protoelamitas, a caballo entre el IV y el III milenio a. C. (en torno a 4.950 AP), en ocho yacimientos, sobre todo en Susa | (11) | sí | «deliberately modelled shapes, which appear from the Early Neolithic onwards»; «Proto-Elamite tablets, found so far at eight sites of late fourth-early third millennia BC date across Iran, but with a heavy emphasis on Susa» ✓; **la conversión «a caballo entre el IV y el III milenio (en torno a 4.950 AP)»** se evalúa en el apartado 8: correcta como centro del rango; «Más al este»: C20 |
| K46 | S48 | Matthews y su equipo concluyen que las sociedades iranias tuvieron una relación más vacilante y episódica con el sellado y la escritura que sus vecinas mesopotámicas, y lo atribuyen a la fragilidad de sus sistemas agrícolas | (11) | **parcial** | «a more hesitant and episodic engagement with sealing and writing compared to their Mesopotamian neighbours» ✓; «**One answer may lie in** the essential fragility of the agricultural systems»: la fuente propone una causa; el cuerpo «lo atribuyen» (C21) y la cita de la entrada empieza después de «One answer may lie in» (C39) |
| K47 | S49-S50 | más del 85 % de los textos arcaicos de Uruk son documentos administrativos: listas de personal, raciones…; el resto, listas de signos de la enseñanza de los escribas | (9) | **parcial** | p. 17: «over 85% of all archaic texts are administrative documents recording above all quantitative data» ✓ (la fuente dice «all archaic texts», los de Uruk IV y III y los niveles siguientes, p. 16); p. 39: «lists of personnel, records of rations distributed to officials, to workers and to livestock, accounts of products deriving from agricultural households and from craftsmen» ✓; «For fewer texts contained lists of signs… probably forming part of the curriculum of early scribes» (p. 39): no está en la entrada y el cuerpo omite «probably» (C35) |
| K48 | S51 | en una lista de oficios figura el KINGAL, funcionario de rango alto que recibe grandes cantidades de grano: probablemente las repartía en raciones | (12) | sí | p. 106: «the official KINGAL is assigned high quantities of grain, which he probably distributed as rations to workers under his responsibility in exchange for performed services»; «one of the high-ranking officials» (p. 106); «names whose meaning is still debated, such as KINGAL» (p. 83) ✓ |
| K49 | S52 | las oficinas solo se interesaban por anotar gastos y repartos; las tablillas no precisan la función de las personas | (12) | sí | p. 113: «Since offices and institutions were only interested in recording expenses and distribution of goods, there was no need to indicate the functions of the persons and administrators mentioned» ✓; es la explicación de la autora y el cuerpo la da sin atribución |
| K50 | S53-S54 | colofones al dorso desde las primeras listas; de 139, 113 de Uruk, y 109 de esas 113 de Uruk III | (13) | sí | «As early as the first lexical lists… scribes added colophons to the reverse of tablets»; nota 48: «Out of the 139 Archaic Colophons (AC), 113 originate from Uruk-Warka»; nota 50: «109 of the 113 tablets studied here are classified as “Uruk III.”» ✓ |
| K51 | S55 | falta un término inequívoco para «escriba»; oficios sin relación aparente con la escritura; plantea cómo se formaban los escribas y cómo se organizaba la escritura | (13) | sí | «The lack of an unambiguous term for “scribe” and the occurrence of several professional designations not seemingly connected with writing raise questions about the training of scribes and the broader social organization of writing» ✓ |
| K52 | S56 | el proyecto de Berlín y Los Ángeles reúne unas 5.410 tablillas y fragmentos de Uruk IV y III, unos 5.000 del sector Eanna, el centro monumental | (9) | **parcial** | p. 32: «The data base of the Berlin-Los Angeles research project *Archaische Texte aus Uruk* **currently** comprises some 5410 numbers… fully 5000… the district Eanna of Uruk» ✓ pero de 1998, dado en presente (C25); «monumental center of Uruk» (p. 16); «Eanna, ‘House of heaven’» (p. 33) ✓ |
| K53 | S57 | el catálogo: 203 objetos de Uruk V (3500-3350), 1.893 de Uruk IV (3350-3200), 5.955 de Uruk III (3200-3000), con sus AP | (14) | sí | las páginas `cdli.earth/periods/2, 3 y 4`: «There are 203 / 1893 / 5955 related artifacts»; fechas ✓; 3500 → 5.450, 3350 → 5.300, 3200 → 5.150, 3000 → 4.950 ✓; consultadas el «December 30, 2026» |
| K54 | S58 | Lecompte da de 3200 a 3100 a. C. (de 5.150 a 5.050 AP) para Uruk IV; «pequeñas diferencias» | (12) | **parcial** | nota 2 (p. 81): «the Uruk IV and Uruk III / Jemdet Nasr periods, respectively ca. 3200–3100 BC and 3100–3000 BC» ✓: la cifra es de Lecompte y no hay ninguna atribuida a otro autor; el catálogo da Uruk IV de 3350 a 3200: 150 años en el comienzo y 100 en el final, no «pequeñas diferencias» (C27) |
| K55 | S59 | la fase anterior, «Pre-Writing», de 8500 a 3500 a. C. (de 10.450 a 5.450 AP), suma 361 | (14) | sí | «Pre-Writing (ca. 8500-3500 BC)… There are 361 related artifacts» ✓ |
| K56 | S60 | la frase de UR: cerro sin río, marismas de Uruk, fichas; cisternas limitan cuánta gente se reúne; grano en raciones anotadas en tablillas | (4), (6), (7), (9), (10), (12) | **parcial** | los tres objetos: K22-K24 y K28, K30-K31, K37-K43 ✓; «limita cuánta gente se reúne» ≠ «permanently present» y Dietrich da «a workforce of hundreds of people» para las obras (C28); «el grano se reparte en raciones que se anotan en tablillas»: p. 39 y p. 106 ✓ (F1) |
| K57 | (1) | Lazaridis et al., *Nature* 536, 419-424 (2016): Iosif Lazaridis, Dani Nadel, Gary Rollefson | (1) | sí | cabecera de PMC: «Nature. 2016 Aug 25;536(7617):419–424. doi: 10.1038/nature19310»; autores en ese orden ✓; 6 segmentos ✓; «Natufiense» sin fecha y «Levante» sin definir aquí (C29): «Epipaleolithic Natufian hunter-gatherers from Raqefet Cave in the Levant (12,000-9,800 BCE)» |
| K58 | (2) | Feldman et al., *Nature Communications* 10, 1218 (2019) | (2) | sí | «Nat Commun. 2019 Mar 19;10:1218»; autores Feldman, Fernández-Domínguez, Reynolds ✓; 6 segmentos ✓ |
| K59 | (3) | Barzilai et al., *PNAS* 121, e2404632121 (2024) | (3) | **parcial** | «Proc Natl Acad Sci U S A. 2024 Dec 9;121(51):e2404632121»; autores Barzilai, Marder, Tejero ✓; 8 segmentos: 7 ✓ y «espeleotemas» (C31) |
| K60 | (4) | Dietrich et al., *PLoS ONE* 14 (5): e0215214 (2019) | (4) | **parcial** | «PLoS One. 2019 May 1;14(5):e0215214»; autores Laura Dietrich, Julia Meister, Oliver Dietrich, Jens Notroff ✓; 10 segmentos ✓; falta una frase (C32) |
| K61 | (5) | Haklay y Gopher, *Cambridge Archaeological Journal* 30 (2), 343-357 (2020) | (5) | sí | «Volume 30, Issue 2, May 2020, pp. 343-357»; 4 segmentos ✓ |
| K62 | (6) | Herrmann y Schmidt en Klimscha, Eichmann, Schuler y Fahlbusch (eds.), Rahden/Westf.: Leidorf, 2012, pp. 57-67 | (6) | sí | portada, índice (p. 57) y bibliografía (p. 67) ✓; 6 citas alemanas coinciden con el texto de la carpeta; tabla 1 ✓ |
| K63 | (7) | UNESCO, n.º 1481 (whc.unesco.org/en/list/1481), CC-BY-SA IGO 3.0 | (7) | sí (V1) | texto pegado por Luis: título ✓, «Description is available under license CC-BY-SA IGO 3.0» ✓, 6 citas ✓; el número y la URL no están en el texto (V1) |
| K64 | (8) | Giosan y Goodman, *PLoS ONE* 20, e0329084 (2025) | (8) | sí | «PLoS One. 2025 Aug 20;20(8):e0329084» ✓; 5 segmentos ✓ |
| K65 | (9) | Englund, en Bauer, Englund y Krebernik, OBO 160/1, 1998, pp. 15-233 | (9) | sí (V2) | pp. 15 y 233 ✓ (hojas 1 y 110); las páginas citadas ✓; los datos del volumen no constan (V2); «Protocuneiforme: la forma más antigua de la escritura cuneiforme» ✓ (p. 16: «proto-cuneiform script… Uruk IV and III»); «Eanna… casa del cielo» ✓ (p. 33) |
| K66 | (10) | Schmandt-Besserat, *International Encyclopedia of the Social & Behavioral Sciences*, Elsevier, 2014 | (10) | sí (V2) | «Published in James Wright, ed., INTERNATIONAL ENCYCLOPEDIA OF SOCIAL AND BEHAVIORAL SCIENCES, Elsevier, 2014»; 11 segmentos ✓; faltan dos frases (C36) |
| K67 | (11) | Matthews, Richardson, Fazeli Nashli, de Groene, *JANEH* 12, 215 (2025), doi | (11) | **parcial** | «J Anc Near East Hist. 2025 Apr 23;12(2):215–305. doi: 10.1515/janeh-2024-0027»: **cuatro autores en total** y la entrada añade «et al.» (C38); 5 segmentos ✓; cautela (C39) |
| K68 | (12) | Lecompte, en Garcia-Ventura (ed.), *What's in a Name?*, AOAT, Münster: Ugarit-Verlag, 2018, pp. 81-131 | (12) | sí | portada (hojas 1-5): «Alter Orient und Altes Testament, Band 440… 2018, Ugarit-Verlag, Münster»; título y subtítulo ✓; pp. 81 y 131 ✓; 3 citas ✓ |
| K69 | (13) | Lecompte y Naccaro, *Zeitschrift für Assyriologie* 115 (1), 1-35 (2025), doi | (13) | sí | «Zeitschrift für Assyriologie 2025; 115(1): 1–35… doi.org/10.1515/za-2025-0001» ✓; 3 citas y notas 48 y 50 ✓ |
| K70 | (14) | CDLI, «Periods», consultado el 30/12/2026 | (14) | sí | las cuatro páginas, con fecha de consulta «December 30, 2026» ✓; Uruk III: la línea árabe trae «ca. 2340-2200 BC» (errata de la fuente, no usada) |

Recuento de la columna «¿Sostenido?»: **sí 49 · parcial 20 · no 1 · lectura 0** (70 filas). Ninguna cita del cuerpo contradice su fuente en una cifra atribuida al autor equivocado; **una frase del cuerpo contradice a su fuente en el sentido (K34)**.

### 7.3 · Aritmética interna y numeración

**Conversiones a AP (base 1950):** 3200 a. C. = 5.150 ✓; 12.000 a. C. = 13.950 ✓; 1.400 a. C. = 3.350 ✓; X milenio a. C. (desde 10.000) = 11.950 ✓ y IX milenio (hasta 8.000) = 9.950 ✓; 5000 a. C. = 6.950 ✓; 3000 a. C. = 4.950 ✓; 2000 a. C. = 3.950 ✓; 8000 a. C. = 9.950 ✓; 3500 a. C. = 5.450 ✓; 3350 a. C. = 5.300 ✓; 3100 a. C. = 5.050 ✓; 8500 a. C. = 10.450 ✓. **«En torno a 4.950 AP»** (S47): 3000 a. C. es el límite entre el IV y el III milenio; «finales del IV y principios del III» (Matthews) es un rango de unos dos siglos alrededor de esa fecha: la cifra es el centro y no el rango. **Entre 6.000 y 5.200 AP** (S35: 4050-3250 a. C.): el Uruk IV del catálogo (3350-3200) cae dentro. **Numeración:** 14 llamadas `{1}` a `{14}` en el cuerpo (en S5, S9, S11, S18, S20, S24, S31, S37, S38, S39, S48, S51, S53 y S57), todas antes del signo, en orden y sin repetir; 14 entradas `(1)` a `(14)`, en orden, sin huérfanas. La entradilla no lleva llamada; una llamada por entrada.

## 8 · Fechas en el cuerpo (a. C., AP, «hace… años» y fechas sin AP)

Regla de Luis (regla de redacción de NAT, 08/12/26): fechas históricas en AP hasta 1849 (base 1950) y en calendario desde 1850; no dentro de citas, fechas de vida ni títulos. Patrones aceptados de la pieza: «hacia 3200 a. C. (5.150 AP)» y «de 8000 a 3500 a. C. (de 9.950 a 5.450 AP)»; lo que las fuentes dan ya en BP se conserva como AP.

| Dónde | Fecha | Estado |
|---|---|---|
| Cuerpo (S4, S39) | «hacia 3200 a. C. (5.150 AP)» | cumple (patrón aceptado; K04) |
| Cuerpo (S5) | «de 12.000 a 1.400 a. C. (de 13.950 a 3.350 AP)» | cumple (K05) |
| Cuerpo (S17) | «entre el X y el IX milenio a. C. (de unos 11.950 a unos 9.950 AP)» | cumple (K17) |
| Cuerpo (S32) | «Entre 5000 y 3000 a. C. (de 6.950 a 4.950 AP)» | cumple (K31) |
| Cuerpo (S34) | «Desde 2000 a. C. (3.950 AP)» | cumple (K32) |
| Cuerpo (S35) | «hacia 6.000-5.200 AP» | cumple: la fuente da «c. 6,000–5,200 y BP» y se conserva como AP |
| Cuerpo (S39, S43, S47 y S57-S59) | «de 8000 a 3500 a. C. (de 9.950 a 5.450 AP)», «Hacia 3500 a. C. (5.450 AP)», recuentos del catálogo con sus AP, «de 3200 a 3100 a. C. (de 5.150 a 5.050 AP)», «de 8500 a 3500 a. C. (de 10.450 a 5.450 AP)» | cumple: 14 expresiones «a. C. (AP)» en total |
| Cuerpo (S47) | «a caballo entre el IV y el III milenio a. C. (en torno a 4.950 AP)» | **evaluada: correcta como centro del rango.** Matthews escribe «late fourth-early third millennia BC»: el límite entre los dos milenios es 3000 a. C. = 4.950 AP; «en torno a» declara que es un punto. La conversión no fija el rango (la fuente no da año); el cuerpo no dice más que ella. «A caballo» es la traducción del autor de «late… early» |
| Cuerpo (S31) | «entre el IV y el III milenio a. C.» | **a. C. sin AP** (F5) |
| Cuerpo (S45) | «hacia 3200 a. C.… hacia 3100 a. C.… hacia 3000 a. C.» | **a. C. sin AP** ×3 (F5) |
| Cuerpo (S46) | «Hasta el tercer milenio a. C.» | **a. C. sin AP** (F5) |
| Cuerpo (S10) | «anterior a hace 15.000 años» | la fuente dice «predating 15,000 years ago»: se queda como «hace» (no es BP); la expresión se arregla en C5 |
| Cuerpo (S13) | «de hace entre 37.000 y 35.000 años (AP)» | **mezcla «hace» y AP**; la fuente dice «ka BP» (C7) |
| Cuerpo (S14) | «de 36.000 años» | la fuente dice «36 ka BP» (C8) |
| Cuerpo (S36) | «desde hace unos 4.500 años» | la fuente dice «c. 4,500 BP»; la frase anterior ya dice «6.000-5.200 AP» (C17) |
| Cuerpo (S2, S16) | «unos 36.000 años», «hace entre 38.000 y 36.000 años» | escala de milenios (50.8): se quedan; S16 traduce «y ago», que no es BP |
| Cuerpo (S56) | «en 1998» (nuevo, C25) | calendario ✓ (≥ 1850) |
| Glosa | «~12,000-1,400 BCE», «~37 to 35 ka BP», «36 ka BP», «(10th / 9th millennium BC)», «c. 6,000–5,200 y BP», «ca. 3200 BC»… | citas literales: se quedan en la lengua y el sistema de la fuente (63.3.b) |
| Glosa (1), (11), (14) | «12.000 a 9.800 a. C.» (C29), «de finales del IV a principios del III milenio a. C.», «ca. 8500-3500 BC»… | nivel 2 en a. C. sin conversión (precedente de la serie: se queda) |

Recuento: **14 expresiones «a. C. (AP)» en el cuerpo, 5 fechas en a. C. sin AP (S31, S45 ×3, S46), 1 AP solo (S35), 6 «hace… años» o «años» donde la fuente da BP o «y ago» (S2, S10, S13, S14, S16, S36), 0 BP, 0 «d. C.» y 1 fecha de calendario nueva (1998)**. Ninguna fecha de vida, de cita ni de título en el cuerpo.

## 9 · Correcciones propuestas (antes/después)

Cada «antes» es un fragmento de `/tmp/ur-trabajo/ultra22/PH8/pieza_PH8_v30.txt` copiado literalmente y **único** en ese archivo (comprobado por programa: `work/corr.py`; los 40 «antes» aparecen una sola vez y no se solapan), con las llamadas `{n}` donde las hay. El «¶» marca un salto de párrafo (solo C27). Lo que cambia, en negrita. Las cursivas se marcan aparte en 9.2 (M1) y se aplican después de las correcciones (el orden en HTML es cursiva en texto plano, entidades, marcado `ur` rojo). **Todas las correcciones de GLOSA van sobre el texto gris (nivel 2) de su entrada, nunca sobre «(n)» ni sobre la cabecera** (regla de Luis): C29-C40. Se redactan en afirmativo. **Comprobado sobre una copia del archivo** (`work/pieza_PH8_corregida.txt`) con las 40 aplicadas en orden: 17 párrafos de 131 palabras como máximo y frases de 53 como máximo (el formato V se cumple: 150 y 58); las 14 llamadas y las 14 entradas siguen en orden; el cuerpo pasa de 1.627 a 1.618 palabras y de 16 a 17 párrafos; el artículo inicial baja de 25 a 22 de 60 frases (36,7 %); la desviación de frase pasa de 11,6 a 11,3 (≥ 9,8); la glosa pasa de 2.380 a 2.554 palabras (61,2 % del total; no es incumplimiento).

**Cambian citas, cifras o atribuciones solo donde la fuente dice otra cosa:** C17 (el Uruk «anterior a la escritura» y el AP), C28 (el dato de Dietrich de la frase de UR), C27 (una atribución y el tamaño de la diferencia de fechas), C5, C6, C11, C14, C21 (el verbo o la palabra de la fuente) y C25 (el año del recuento). **Ninguna toca las cifras exactas de las fuentes** (44, 61, 153, 33,55, 5.410, 5.000, 139, 113, 109 ni los recuentos del catálogo), los títulos ni la idea de la frase de UR. Las C que añaden citas a la glosa (C31-C36, C39) son literales de las fuentes (comprobadas por programa en las de texto y sobre la imagen en la de Englund). **Páginas, volumen y editorial no se añaden** (51.2 y 50.7).

### 9.1 · Lote C: sustituciones exactas en texto plano

**C1 · TEXTO · 28 y 15 / IV.1.6 · vía A**

- Texto exacto a buscar (único en el archivo): `tres recintos de pilares en T se levantan con un solo plan.`
- Antes: tres recintos de pilares en **T** se **levantan** con un solo plan.
- Después: tres recintos de pilares en **'T'** se **levantaron** con un solo plan.
- Motivo: S3 (entradilla): el levantamiento de los recintos es un hecho único de un pueblo (plano 2: pasado, como ya hace S20 «se proyectaron y empezaron a levantar»); y los pilares en forma de T llevan la 'T' entre comillas simples rectas («siempre», IV.1.6), como en CULTURA («forma de 'T'») y en «LA 'T' ANTES DE LA LETRA» («en forma de 'T'»).

**C2 · TEXTO · 28 · vía A**

- Texto exacto a buscar (único en el archivo): `Las fichas de arcilla acaban en tablillas en Uruk`
- Antes: Las fichas de arcilla **acaban** en tablillas en Uruk
- Después: Las fichas de arcilla **acabaron** en tablillas en Uruk
- Motivo: S4 (entradilla): proceso único con fecha («hacia 3200 a. C.») de un pueblo; plano 2: pasado (el cuerpo lo cuenta en pasado en S45: «las tablillas sustituyeron a los sobres»).

**C3 · TEXTO · formato V (frases de 58 o menos), 26 y 4 · vía O**

- Texto exacto a buscar (único en el archivo): `eran poblaciones muy distintas y que cada una descendía de cazadores-recolectores locales{1}.`
- Antes: eran poblaciones muy distintas **y que cada** una descendía de cazadores-recolectores locales{1}.
- Después: eran poblaciones muy distintas**. Cada** una descendía de cazadores-recolectores locales{1}.
- Motivo: S5 tiene 61 palabras (máximo de Luis: 58). Se parte donde la frase ya cambia de sujeto lógico («cada una»); la primera queda en 53 palabras y la segunda en 6. Mismo contenido y misma llamada.

**C4 · TEXTO · K07 (cotejo con Lazaridis) · vía O**

- Texto exacto a buscar (único en el archivo): `y la diferenciación se redujo.`
- Antes: y la diferenciación se redujo.
- Después: y la diferenciación se redujo **drásticamente**.
- Motivo: S7: Lazaridis escribe «to drastically reduce genetic differentiation»; el cuerpo calla la magnitud. Una palabra, la de la fuente (48: conserva la carga).

**C5 · TEXTO · K10 (cotejo con Feldman) y 11 · vía O**

- Texto exacto a buscar (único en el archivo): `un vínculo genético entre el sur de Europa y el Próximo Oriente anterior a hace 15.000 años, y concluyen que la migración tuvo un papel limitado`
- Antes: un vínculo genético entre el sur de Europa y el Próximo Oriente **anterior a hace** 15.000 años, y **concluyen** que la migración tuvo un papel limitado
- Después: un vínculo genético entre el sur de Europa y el Próximo Oriente **de hace más de** 15.000 años, y **sugieren** que la migración tuvo un papel limitado
- Motivo: S10: Feldman escribe «Our results suggest a limited role of human migration» (no «concluyen»); y «anterior a hace» sustituye con claridad a «predating 15,000 years ago». El hedge es el del verbo de la fuente, no una tibieza del redactor (32, caso 3).

**C6 · TEXTO · K11 (cotejo con Barzilai) · vía O**

- Texto exacto a buscar (único en el archivo): `un bloque grabado se alza en la parte más profunda`
- Antes: un bloque grabado **se alza** en la parte más profunda
- Después: un bloque grabado **destaca** en la parte más profunda
- Motivo: S11: la fuente dice «an engraved boulder stands out» (destaca) y mide el bloque: 28 kg, 29 × 22 × 25 cm, en un nicho de la pared del fondo de la galería; «se alza» pide un bloque vertical y mayor.

**C7 · TEXTO · regla de AP de NAT (la fuente da «ka BP») · vía A**

- Texto exacto a buscar (único en el archivo): `de las estalagmitas de la cueva, de hace entre 37.000 y 35.000 años (AP).`
- Antes: de las estalagmitas de la cueva, de **hace** entre 37.000 y 35.000 **años (AP)**.
- Después: de las estalagmitas de la cueva, de entre 37.000 y 35.000 **AP**.
- Motivo: S13: Barzilai da «~37 to 35 ka BP»; la regla conserva como AP lo que la fuente ya da en BP. «De hace … años (AP)» mezcla una cuenta desde hoy y una desde 1950 en el mismo sintagma.

**C8 · TEXTO · regla de AP; K14 (cotejo); 38.1 bis (racha S13-S16, técnica 1) · vía A**

- Texto exacto a buscar (único en el archivo): `Una estalagmita de 36.000 años contiene partículas de ceniza de madera:`
- Antes: **Una** estalagmita de 36.000 **años** contiene partículas de ceniza de madera:
- Después: **Cerca del bloque, una** estalagmita de 36.000 **AP** contiene partículas de ceniza de madera:
- Motivo: S14: Barzilai da «stalagmite laminae (36 ka BP) near the engraved boulder»: la fuente la sitúa junto al bloque y la fecha en BP. «Cerca del bloque» abre con complemento de lugar y rompe la racha de cuatro aperturas con artículo (S13-S16); no cambia el sujeto.

**C9 · TEXTO · 38.1 bis (racha, técnica 2) y 38 (plantilla «Los autores concluyen») · vía A**

- Texto exacto a buscar (único en el archivo): `y en sus 100 metros cuadrados caben unas cien personas. Los autores concluyen que en la cueva`
- Antes: caben unas cien personas**. Los** autores concluyen que en la cueva
- Después: caben unas cien personas**; los** autores concluyen que en la cueva
- Motivo: S15-S16: la segunda desarrolla la primera (el recinto apto para reunir a cien personas; los rituales colectivos): se funde con punto y coma. Quita una apertura con artículo de la racha S13-S16 y una de las cinco frases «Los autores/Fulano concluyen» que cierran párrafo (F3). Una fusión con punto y coma en el párrafo.

**C10 · TEXTO · 28 · vía A**

- Texto exacto a buscar (único en el archivo): `se levanta entre el X y el IX milenio a. C.`
- Antes: se **levanta** entre el X y el IX milenio a. C.
- Después: se **levantó** entre el X y el IX milenio a. C.
- Motivo: S17: la construcción de Göbekli Tepe, con fecha, es un hecho único de un pueblo (plano 2: pasado).

**C11 · TEXTO · K18 (cotejo con Dietrich) y 15 / IV.1.6 · vía O**

- Texto exacto a buscar (único en el archivo): `miden entre 10 y 20 metros de diámetro y llevan pilares de caliza en forma de T encajados`
- Antes: miden entre 10 y 20 metros de diámetro y llevan pilares de caliza en forma de **T** encajados
- Después: miden entre 10 y 20 metros de diámetro **interior** y llevan pilares de caliza en forma de **'T'** encajados
- Motivo: S18: Dietrich da «inner diameters of 10–20 m»; sin «interior» el lector entiende el diámetro exterior (mayor). Y la 'T' de los pilares va entre comillas simples.

**C12 · TEXTO · 15 / IV.1.6 · vía A**

- Texto exacto a buscar (único en el archivo): `Los edificios rectangulares, posteriores, tienen pilares en T de hasta 2 metros.`
- Antes: pilares en **T** de hasta 2 metros
- Después: pilares en **'T'** de hasta 2 metros
- Motivo: S19: la 'T' de los pilares entre comillas simples rectas, como en la S3 y la S18.

**C13 · TEXTO · 2 · vía A**

- Texto exacto a buscar (único en el archivo): `Dietrich y su equipo analizaron más de 7.000 artefactos y muestran`
- Antes: Dietrich y su equipo **analizaron** más de 7.000 artefactos y muestran
- Después: Dietrich y su equipo **analizan** más de 7.000 artefactos y muestran
- Motivo: S21: voz de investigación: presente (la misma frase ya dice «muestran»); «analizaron» archiva el trabajo en pasado.

**C14 · TEXTO · K22 (cotejo con Dietrich) y 46 · vía O**

- Texto exacto a buscar (único en el archivo): `una cresta montañosa árida, algo inusual entre`
- Antes: una cresta montañosa **árida, algo** inusual entre
- Después: una cresta montañosa **yerma, muy** inusual entre
- Motivo: S22: Dietrich escribe «barren mountain ridge» (yerma, pelada) y «very unusual»; «árida» introduce una aridez que la fuente no dice y «algo» rebaja el «very». Se conserva el sentido de la fuente (48).

**C15 · TEXTO · K23 (cotejo), XXII y regla de NAT (afirmativo), 4 · vía O**

- Texto exacto a buscar (único en el archivo): `No se conocen manantiales cerca: el arroyo estacional Mucid Dere corre a unos 3 kilómetros al oeste y los lagos más próximos están a unos 5. Herrmann y Schmidt miden además una meseta de caliza de menos de un kilómetro cuadrado, con los manantiales de Edene y de Germuş a unos 5 kilómetros en línea recta{6}.`
- Antes: **No se conocen manantiales cerca: el** arroyo estacional Mucid Dere corre a unos 3 kilómetros al oeste **y los lagos más próximos están a unos 5**. Herrmann y Schmidt miden además una meseta de caliza de menos de un kilómetro cuadrado, **con** los manantiales **de Edene y de Germuş a unos 5 kilómetros** en línea recta{6}.
- Después: **El** arroyo estacional Mucid Dere corre a unos 3 kilómetros al oeste. Herrmann y Schmidt miden además una meseta de caliza de menos de un kilómetro cuadrado, **y sitúan los** manantiales **más próximos, los de Edene y de Germuş, a unos 5 kilómetros** en línea recta{6}.
- Motivo: S23-S24: (a) Edene y Germuş salen dos veces en el mismo párrafo con dos nombres («los lagos más próximos», Dietrich; «los manantiales», Herrmann y Schmidt) y la misma cifra (5 km): el lector cuenta cuatro lugares donde hay dos; (b) «No se conocen manantiales cerca» es la negación que Herrmann y Schmidt convierten en dato («An keiner Stelle sind heute Quellen feststellbar», glosa 6), y la frase que sigue ya da el manantial más próximo; (c) la meseta de menos de un kilómetro cuadrado era el motivo por el que no hay manantiales en el cerro: se conserva. Carga (48): el cerro sin manantial, el arroyo estacional y los 5 km.

**C16 · TEXTO · XXII y regla de NAT (afirmativo) · vía O**

- Texto exacto a buscar (único en el archivo): `y no descartan que un grupo pequeño residiera allí todo el año.`
- Antes: y **no descartan** que un grupo pequeño residiera allí todo el año.
- Después: y **admiten** que un grupo pequeño residiera allí todo el año.
- Motivo: S30: Dietrich escribe «This does not rule out the possibility that…»; el cuerpo repite la litotes. «Admiten» es el afirmativo de la misma cautela (la cita literal queda en la glosa 4).

**C17 · TEXTO · K34 (cotejo con Giosan y Goodman) y regla de AP · vía O**

- Texto exacto a buscar (único en el archivo): `prueban obras hidráulicas grandes desde hace unos 4.500 años, y en el Uruk anterior a la escritura el riego solo se deduce de forma indirecta.`
- Antes: desde **hace** unos 4.500 **años**, y en el Uruk anterior a **la escritura** el riego
- Después: desde unos 4.500 **AP**, y en el Uruk anterior a **esas obras** el riego
- Motivo: S36: Giosan y Goodman escriben «from c. 4,500 BP» (se conserva como AP; la frase anterior ya dice «6.000-5.200 AP») y «the preceding proto-literate Uruk period»: protoliterario es el Uruk de las primeras tablillas, que el propio cuerpo cuenta más abajo (S39-S45). «Anterior a la escritura» dice lo contrario; «anterior a esas obras» dice lo que la fuente dice.

**C18 · TEXTO · 38.1 bis (racha S39-S41, técnica 2) y XXII (afirmativo) · vía A**

- Texto exacto a buscar (único en el archivo): `Un cono y una esfera eran una medida pequeña y otra grande de grano, y los óvalos, jarras de aceite. El repertorio llegó a unos trescientos tipos, y las fichas no tenían sintaxis: tres conos`
- Antes: jarras de aceite**. El** repertorio llegó a unos trescientos tipos, y las fichas **no tenían** sintaxis: tres conos
- Después: jarras de aceite**; el** repertorio llegó a unos trescientos tipos, y las fichas **carecían de** sintaxis: tres conos
- Motivo: S40-S41: la segunda amplía el inventario de la primera; se funden con punto y coma (51 palabras) y la racha de tres aperturas con artículo queda en dos. «No tenían sintaxis» pasa a «carecían de sintaxis» (Schmandt-Besserat: «made no use of syntax»).

**C19 · TEXTO · 3 y 28 · vía A**

- Texto exacto a buscar (único en el archivo): `hacia 3100 a. C. aparecen los pictogramas trazados con estilete`
- Antes: hacia 3100 a. C. **aparecen** los pictogramas trazados con estilete
- Después: hacia 3100 a. C. **surgieron** los pictogramas trazados con estilete
- Motivo: S45: «aparecen» (3) y presente para un hecho único con fecha (28). «Surgieron» es el verbo de la lista de la 3; el verbo elidido de «hacia 3000 a. C., los signos fonéticos» pasa también a pasado.

**C20 · TEXTO · 3 y pasada de sentido · vía O**

- Texto exacto a buscar (único en el archivo): `Más al este, en Irán, las fichas modeladas aparecen desde el Neolítico antiguo`
- Antes: **Más al este, en** Irán, las fichas modeladas **aparecen** desde el Neolítico antiguo
- Después: **En** Irán, las fichas modeladas **se documentan** desde el Neolítico antiguo
- Motivo: S47: (a) «aparecen» (3): aquí significa que algo consta en una fuente, caso (3) de la 3 que se consulta: «se documentan»; (b) «Más al este» deja a Elam fuera de Irán, cuando S43 y la glosa (10) lo sitúan «en el oeste de Irán» y la propia frase da Susa (Elam) como el yacimiento principal.

**C21 · TEXTO · K46 (cotejo con Matthews) y 11 · vía O**

- Texto exacto a buscar (único en el archivo): `y lo atribuyen a la fragilidad de sus sistemas agrícolas{11}.`
- Antes: y **lo atribuyen a** la fragilidad de sus sistemas agrícolas{11}.
- Después: y **proponen como causa** la fragilidad de sus sistemas agrícolas{11}.
- Motivo: S48: Matthews et al. escriben «We consider how these differences may be contingent on…» y «One answer may lie in the essential fragility of the agricultural systems»: proponen una causa posible; «lo atribuyen» la da por establecida. «Proponen como causa» es el verbo de la fuente en afirmativo (la cautela «may lie» va al nivel 2: C39).

**C22 · TEXTO · 3 · vía A**

- Texto exacto a buscar (único en el archivo): `En una de las listas de oficios aparece el KINGAL,`
- Antes: En una de las listas de oficios **aparece** el KINGAL,
- Después: En una de las listas de oficios **figura** el KINGAL,
- Motivo: S51: «aparece» pasa a «figura» (verbo de la lista de la 3; no cambia el sentido).

**C23 · TEXTO · XXII y regla de NAT (afirmativo) · vía O**

- Texto exacto a buscar (único en el archivo): `las tablillas no precisan la función de las personas mencionadas.`
- Antes: las tablillas **no precisan** la función de las personas mencionadas.
- Después: las tablillas **omiten** la función de las personas mencionadas.
- Motivo: S52: Lecompte escribe «there was no need to indicate the functions»; «omiten» es la forma afirmativa del mismo hecho.

**C24 · TEXTO · 3, 47 y 4 · vía A**

- Texto exacto a buscar (único en el archivo): `Falta en ellos un término inequívoco para «escriba» y aparecen oficios sin relación aparente con la escritura, y eso plantea cómo se formaban los escribas y cómo se organizaba socialmente la escritura.`
- Antes: y **aparecen** oficios sin relación aparente con la escritura**, y eso plantea** cómo se formaban
- Después: y **figuran** oficios sin relación aparente con la escritura**: Lecompte y Naccaro preguntan** cómo se formaban
- Motivo: S55: «aparecen» (3); sujeto «eso» sin actor (47: quien plantea la pregunta son Lecompte y Naccaro, ya nombrados en la entrada 13, y la fuente dice «raise questions»); y tres «y» seguidas (4). Con dos puntos y el actor la frase pasa de 32 a 33 palabras.

**C25 · TEXTO · IV.2.1 (datos vivos) y 28 · vía O**

- Texto exacto a buscar (único en el archivo): `El proyecto de Berlín y Los Ángeles reúne unas 5.410 tablillas`
- Antes: El proyecto de Berlín y Los Ángeles **reúne** unas 5.410 tablillas
- Después: El proyecto de Berlín y Los Ángeles **reunía en 1998** unas 5.410 tablillas
- Motivo: S56: Englund escribe «currently comprises some 5410 numbers» en 1998 (p. 32); el cuerpo lo da en presente, y la frase siguiente da el catálogo actual con 1.893 + 5.955 objetos para los mismos períodos. Con el año, los dos recuentos no se contradicen.

**C26 · TEXTO · formato V (frases de 58 o menos) y 33 (elipsis) · vía O**

- Texto exacto a buscar (único en el archivo): `El catálogo de la Cuneiform Digital Library Initiative reparte la documentación en períodos que llevan el nombre de Uruk: 203 objetos de Uruk V (de 3500 a 3350 a. C., de 5.450 a 5.300 AP), 1.893 de Uruk IV (de 3350 a 3200 a. C., de 5.300 a 5.150 AP) y 5.955 de Uruk III (de 3200 a 3000 a. C., de 5.150 a 4.950 AP){14}.`
- Antes: períodos que llevan el nombre de Uruk**:** 203 objetos de Uruk V (de 3500 a 3350 a. C., de 5.450 a 5.300 AP)**,** 1.893 de Uruk IV (de 3350 a 3200 a. C., de 5.300 a 5.150 AP) **y** 5.955 de Uruk III
- Después: períodos que llevan el nombre de Uruk**. Uruk V suma** 203 objetos (de 3500 a 3350 a. C., de 5.450 a 5.300 AP)**;** Uruk IV**,** 1.893 (de 3350 a 3200 a. C., de 5.300 a 5.150 AP)**; y** Uruk III**,** 5.955
- Motivo: S57 tiene 66 palabras. Se parte tras «de Uruk» y la serie pasa a elipsis del verbo con punto y coma (las dos frases quedan en 19 y 45 palabras). Mismas cifras, mismas fechas, misma llamada. Con C24, C25 y C27 el párrafo P16 queda en dos de 124 y 63 palabras.

**C27 · TEXTO · K54 (cotejo con Lecompte y CDLI), 38.1 bis (racha S56-S59, motivo 1), 47 y formato V (párrafos de 150 palabras o menos) · vía O**

- Texto exacto a buscar (único en el archivo): `Los autores fechan los períodos con pequeñas diferencias: Lecompte da de 3200 a 3100 a. C. (de 5.150 a 5.050 AP) para Uruk IV. La fase anterior,`
- Antes: **Los autores fechan los períodos con pequeñas diferencias:** Lecompte da de 3200 a 3100 a. C. (de 5.150 a 5.050 AP) para Uruk IV**.** La fase anterior,
- Después: Lecompte da de 3200 a 3100 a. C. (de 5.150 a 5.050 AP) para Uruk IV**, de cien a ciento cincuenta años de diferencia con el catálogo. ¶** La fase anterior,
- Motivo: S58 y paso de párrafo. (a) «Los autores» no es nadie en la frase anterior (el catálogo no es autor); (b) «pequeñas diferencias»: CDLI da Uruk IV de 3350 a 3200 y Lecompte, de 3200 a 3100 (nota 2): 150 años en el comienzo y 100 en el final, y el Uruk IV de Lecompte cae dentro del Uruk III del catálogo; (c) abre con el protagonista con nombre y rompe la racha de cuatro aperturas con artículo (S56-S59); (d) P16 tiene 183 palabras con la frase de UR fundida (máximo de Luis: 150): se parte antes de «La fase anterior» y queda P16a = 124 y P16b = 63 palabras (con C24 a C27); la frase de UR sigue fundida con el párrafo final. Ninguna cifra cambia de autor.

**C28 · TEXTO · K56 (frase de UR: respaldo en la glosa) · vía O**

- Texto exacto a buscar (único en el archivo): `en Göbekli Tepe la lluvia de las cisternas limita cuánta gente se reúne, y`
- Antes: limita cuánta gente **se reúne**, y
- Después: limita cuánta gente **puede vivir allí**, y
- Motivo: S60: Dietrich escribe «This limits the possible number of people permanently present on site» (glosa 4) y el cuerpo dice lo mismo en S29 («cuánta gente podía vivir allí de forma permanente»); S60 lo cambia a «se reúne», que la fuente no dice y que choca con el propio Dietrich: las construcciones monumentales «would have necessitated a workforce of hundreds of people», reunida en «work feasts». Carga (48): intacta; la frase de UR sigue juntando cisternas, marismas y fichas.

**C29 · GLOSA · 55.12 (nivel 1: qué, dónde y cuándo), 29 (término definido en la primera entrada donde aparece) y K57 · vía O**

- Texto exacto a buscar (único en el archivo): `Natufiense: de los cazadores-recolectores del Levante que los autores llaman «Natufian hunter-gatherers». Basal euroasiático:`
- Antes: Natufiense: **de los** cazadores-recolectores del Levante **que** los autores llaman «Natufian hunter-gatherers». Basal euroasiático:
- Después: Natufiense: cazadores-recolectores del Levante**, de 12.000 a 9.800 a. C. (muestras de Raqefet), que** los autores llaman «Natufian hunter-gatherers». **Levante: la costa oriental del Mediterráneo.** Basal euroasiático:
- Motivo: Entrada (1): «Natufiense» no dice cuándo (Lazaridis: «Epipaleolithic Natufian hunter-gatherers from Raqefet Cave in the Levant (12,000-9,800 BCE)»), y la frase tal como está («de los cazadores-recolectores… que los autores llaman») no define. «Levante» aparece por primera vez en el cuerpo en S2 y en la llamada {1} («Levante meridional»): se define aquí y no en (2) y (3) (C30, C31).

**C30 · GLOSA · 29 y 55.12 (no se repite la identificación dentro de la pieza) · vía A**

- Texto exacto a buscar (único en el archivo): `«Our results suggest a limited role of human migration in the emergence of agriculture in central Anatolia». Levante: la costa oriental del Mediterráneo.`
- Antes: …central Anatolia». **Levante: la costa oriental del Mediterráneo.**
- Después: …central Anatolia».
- Motivo: Entrada (2): «Levante» ya está definido en (1) (C29); la definición vuelve a aparecer en (2) y en (3).

**C31 · GLOSA · K02, K11 a K16 y K59 (cotejo con Barzilai), 18.5 y 55.5-55.6 (cautela del dato) · vía O**

- Texto exacto a buscar (único en el archivo): `«The ritual compound spans an area of 100 m2»; «approximately 38,000 to 36,000 y ago». Paleolítico superior antiguo: primera parte del Paleolítico superior, a la que los autores asignan la cueva. Levante: la costa oriental del Mediterráneo. Estalagmita: depósito mineral que crece desde el suelo de una cueva; los autores llaman «espeleotemas» a esos depósitos.`
- Antes: «The ritual compound spans an area of 100 m2»; «approximately 38,000 to 36,000 y ago». … Levante: la costa oriental del Mediterráneo. … los autores llaman «espeleotemas» a esos depósitos.
- Después: «The ritual compound spans an area of 100 m2 **and, therefore, could easily accommodate a substantial group of people (ca. 100 individuals; Jacobs’ method, considering a light crowd with 0.93 m2 per person)**»; **«This finding provides evidence for using fire to illuminate the dark, deep part of the cave during rituals»; «The U-Th dates obtained (SI Appendix, Fig. S14B) reveal that the grooves were created before 27.8 ka and post 59.3 ka»**; «approximately 38,000 to 36,000 y ago». … los autores llaman «**speleothems**» a esos depósitos.
- Motivo: Entrada (3): (a) el cuerpo dice «unas cien personas» (S15): la cita da solo los 100 m²; (b) «se encendió fuego para alumbrar» (S14) es inferencia de los autores y su frase no está en la entrada; (c) el cuerpo da «unos 36.000 años» al bloque (S2) y la fuente da para los surcos una horquilla U-Th de 59,3 a 27,8 ka (la de 37-35 ka sale de comparar isótopos de la costra): cautela del dato que se queda (55.6); (d) «espeleotemas» va entre comillas como cita y la fuente dice «speleothems»; (e) «Levante» ya está en (1).

**C32 · GLOSA · K29 y K60 (cotejo con Dietrich) y 18.5 · vía A**

- Texto exacto a buscar (único en el archivo): `«The overall capacity of the cisterns found so far is 153 m3. This limits the possible number of people permanently present on site, as rainwater would only be constantly available during autumn/winter to refill the cisterns»; «This does not rule out`
- Antes: …to refill the cisterns»; «This does not rule out
- Después: …to refill the cisterns**. We see these peculiarities as evidence for a specialized site, with a high concentration of ‘special buildings’**»; «This does not rule out
- Motivo: Entrada (4): S30 dice «yacimiento especializado, con una gran concentración de «edificios especiales»»; la frase de Dietrich que lo sostiene está entre las dos citas y no figura. Se completa la cita (la frase intermedia es literal).

**C33 · GLOSA · K32 y K63 (cotejo con la UNESCO) y 18.5 · vía A**

- Texto exacto a buscar (único en el archivo): `«Starting in 2000 BC, the sea regressed towards the south»;`
- Antes: «Starting in 2000 BC, the sea regressed towards the south»;
- Después: «Starting in 2000 BC, the sea regressed towards the south**. This led to another climatic change towards a more arid environment leading to the drying up of the ancient marshes and in turn to the decline of the great cities of southern Mesopotamia**»;
- Motivo: Entrada (7): S34 cuenta la cadena entera (más árido, marismas secas, ciudades en declive) y la cita se detiene en «the south». La continuación es literal.

**C34 · GLOSA · 55.5-55.6 (la cautela del dato se queda), 18.5, K31 y K64 · vía O**

- Texto exacto a buscar (único en el archivo): `«We propose that tidal irrigation offers a plausible jumpstarting mechanism for high-yield, diversified agriculture providing an impetus for urbanization». Riego por mareas:`
- Antes: …urbanization». Riego por mareas:
- Después: …urbanization»**; «the inland extent of the Persian Gulf in antiquity has been debated since archaeological interest in Mesopotamia began in the early 19th century»**. Riego por mareas:
- Motivo: Entrada (8): S32 da «unos 200 kilómetros tierra adentro» de la síntesis de la UNESCO (entrada 7) y Giosan y Goodman, la fuente que va justo después, escriben que hasta dónde llegó el golfo «has been debated». La cautela es del dato y va en el nivel 2.

**C35 · GLOSA · K47 y K65 (cotejo con Englund) y 18.5 · vía O**

- Texto exacto a buscar (único en el archivo): `«over 85% of all archaic texts are administrative documents recording above all quantitative data» (p. 17);`
- Antes: …quantitative data» (p. 17);
- Después: …quantitative data» (p. 17)**; «texts could be roughly divided into two major categories […] For fewer texts contained lists of signs and sign combinations which […] represented archaic lexical compendia probably forming part of the curriculum of early scribes» (p. 39)**;
- Motivo: Entrada (9): S50 dice que «el resto son listas de signos, que formaban parte de la enseñanza de los escribas»; la cita de la p. 39 trae solo la primera categoría. Frase de Englund (p. 39: «texts could be roughly divided into two major categories. […] For fewer texts contained lists of signs…»); el «probably» de la fuente queda en la cita.

**C36 · GLOSA · K39 y K66 (cotejo con Schmandt-Besserat) y 18.5 · vía A**

- Texto exacto a buscar (único en el archivo): `«Three cones and three ovoids, scattered in any way, were to be translated ‘three baskets of grain, three jars of oil.’»;`
- Antes: «Three cones and three ovoids,
- Después: **«The repertory of some three hundred types of counters»; «the token system made no use of syntax»;** «Three cones and three ovoids,
- Motivo: Entrada (10): S41 da «unos trescientos tipos» y «no tenían sintaxis»; las dos frases son de la fuente y no figuran en las citas.

**C37 · GLOSA · 29 y 55.12 (identificación una sola vez en la pieza) · vía A**

- Texto exacto a buscar (único en el archivo): `Sumer: el sur de Mesopotamia, hoy en Irak. Elam:`
- Antes: Sumer: el sur de Mesopotamia, hoy en Irak. Elam:
- Después: Elam:
- Motivo: Entrada (10): «Sumer» ya queda definido en la entrada (7) («Sumerio: de Sumer, el sur de Mesopotamia»), que precede a la primera aparición de «Sumer» en el cuerpo (S37).

**C38 · GLOSA · 18.3 (fuente buscable) y K67 · vía A**

- Texto exacto a buscar (único en el archivo): `Matthews et al.: Fichas, sellos y escritura en Irán. Roger Matthews, Amy Richardson, Hassan Fazeli Nashli, Donna de Groene et al., «Information`
- Antes: Hassan Fazeli Nashli, Donna de Groene **et al.**,
- Después: Hassan Fazeli Nashli**, y** Donna de Groene,
- Motivo: Entrada (11): el artículo tiene cuatro autores y la entrada los nombra a los cuatro y añade «et al.».

**C39 · GLOSA · 55.5-55.6 (cautela del dato), K46 y K67 · vía A**

- Texto exacto a buscar (único en el archivo): `«the essential fragility of the agricultural systems that underpinned Iranian societies from the Neolithic onwards». Protoelamita:`
- Antes: «the essential fragility
- Después: «**One answer may lie in** the essential fragility
- Motivo: Entrada (11): la cita se corta justo antes de «One answer may lie in», que es la cautela de los autores; el cuerpo (S48) dice «lo atribuyen». La frase completa es literal.

**C40 · GLOSA · 29 y 55.12 · vía A**

- Texto exacto a buscar (único en el archivo): `Cuneiform Digital Library Initiative, «Periods» (consultado el 30/12/2026): «Pre-Writing (ca. 8500-3500 BC)», 361 objetos; «Uruk V (ca. 3500-3350 BC)», 203; «Uruk IV (ca. 3350-3200 BC)», 1.893; «Uruk III (ca. 3200-3000 BC)», 5.955. Las cifras son las del catálogo ese día y cambian con cada alta. Uruk: ciudad del sur de Mesopotamia que da nombre a esos períodos.`
- Antes: …cambian con cada alta. **Uruk: ciudad del sur de Mesopotamia que da nombre a esos períodos.**
- Después: …cambian con cada alta.
- Motivo: Entrada (14): «Uruk» ya está definido en (7).

### 9.2 · Marcado en cursiva (Normas 16 y 63.2; requiere HTML, no es texto plano)

| Id | TEXTO o GLOSA | Dónde | Texto que pasa a cursiva |
|---|---|---|---|
| M1 | GLOSA | texto gris de las entradas (1), (2), (3) y (4) | *et al.* tras «Gary Rollefson», «Luke Reynolds», «José-Miguel Tejero» y «Jens Notroff» (latinismo, Norma 16). Los cinco «et al.» de las cabeceras en negrita no llevan cursiva (la 16: «los headwords de la glosa: la negrita basta»). **Criterio abierto:** el libro escribe «et al.» de las dos formas (154 con `<em>` y 147 sin él en `urtz.html`): se propone la de la 16 y la decide Luis |

**Sin propuesta:** KINGAL, Eanna y «Pre-Writing» (F9: el libro escribe sus nombres antiguos en redonda); «Natufian hunter-gatherers», «enclosure» y las citas inglesas (en redonda, decisión de Luis); los títulos de revistas y libros y las citas alemanas ya van en cursiva; UR nunca va en cursiva (S60 en redonda y rojo: cumple); la «T» política no aparece, y la 'T' de los pilares entra con comillas en C1, C11 y C12.
## 10 · Estado frente a las decisiones de Luis (regla de redacción de NAT y notas §436-§442)

| Decisión de Luis | Estado en el texto de hoy |
|---|---|
| Regla de redacción de NAT (08/12): todo en afirmativo; sin «lectura mía» ni «traducción mía/propia»; sin notas de proceso en el cuerpo ni en la glosa | Cuerpo: 0 «mía», 0 «traducción», 0 notas de proceso; **4 negaciones de ausencia** (S23, S30, S41, S52: C15, C16, C18, C23); 4 cautelas, todas con la palabra de la fuente y su cita en la glosa. Glosa: 0 notas de proceso; «Las cifras son las del catálogo ese día y cambian con cada alta» es la naturaleza de la fuente (IV.2.1) |
| Citas de fuentes en inglés o alemán entre comillas: literales; las inglesas en redonda y las alemanas en cursiva | Cumplido: 88 de 90 segmentos letra por letra; las 6 alemanas llevan `<em>`; las inglesas, no. Las frases castellanas que resumen esas fuentes son traducción del autor del libro: se cotejaron con el original (apartado 7) y no se marcan como «traducción propia» |
| Fechas históricas en AP hasta 1849; calendario desde 1850; patrones «hacia 3200 a. C. (5.150 AP)» y «de 8000 a 3500 a. C. (de 9.950 a 5.450 AP)»; lo que las fuentes dan en BP se conserva como AP | 14 expresiones con el patrón; **5 en a. C. sin AP** (F5); 3 «hace… años» donde la fuente da BP (C7, C8, C17); «a caballo entre el IV y el III milenio a. C. (en torno a 4.950 AP)» evaluada y correcta como centro del rango (apartado 8) |
| Períodos de Uruk con diferencias entre CDLI (Uruk IV 3350-3200), Lecompte (3200-3100) y el cuadro de Englund (Uruk tardío 3400-3100): cada cifra con su autor | Cumplido: ninguna cifra queda atribuida al autor equivocado (K53, K54); la pieza cita a CDLI y a Lecompte y no el cuadro de Englund; la diferencia es de 100 a 150 años, no «pequeña» (C27) |
| Términos definidos en la primera entrada de glosa donde aparecen | Definidos: «Basal euroasiático», «Zagros», «Fitolito», «Protocuneiforme», «Eanna», «KINGAL», «Colofón», «Protoelamita». **Faltan o sobran:** «Natufiense» sin fecha (C29); «Levante», «Sumer» y «Uruk» repetidos (C30, C37, C40) |
| Una sola frase de encuadre de UR por pestaña, con «UR» como sujeto | Cumplido: S60 es la única; «UR junta…»; tres hechos con respaldo; el cuarto dato (cisternas) lo corrige C28 (F1) |
| Párrafos de 150 palabras o menos y frases de 58 o menos | **3 incumplimientos**: S5 (61), S57 (66) y P16 (183): C3, C26, C27 |
| La 'T' siempre entre comillas simples rectas | La 'T' política no aparece; la forma de los pilares va sin comillas en S3, S18 y S19 (CULTURA y «LA 'T' ANTES DE LA LETRA» las llevan): C1, C11, C12 |
| Las frases no narran el recorrido del texto ni nombran la «pestaña» | Cumplido: 0 «pestaña»; los `<h4>` son títulos, no narración; la entradilla resume (precedente: NATURPOLÍTICA III F1, Luis: «se deja la entradilla») |
| Lo que Luis comenta en el chat no va al libro | Cumplido: nada de «Insertar», «Hacer la v2», «Pasar Ultra y lectores», «A- ALTXERRI Y EKAIN», «nota 441» ni «α pendiente» está en la pieza |
| Cada llamada `<sup class="gr">(n)</sup>` se numera por primera aparición y es única de un lugar | Cumplido: 14 llamadas en orden y una por entrada (S5, S9, S11, S18, S20, S24, S31, S37, S38, S39, S48, S51, S53, S57) |
| Entradas `<li><span rojo (n)> <strong>Autor</strong>: Subtítulo. <span gris>texto</span></li>` | Cumplido en las 14 (comprobado con una expresión regular; las cinco con `ur` rojo en el subtítulo pasan la forma con los `<span>` de la 15) |
| Toda secuencia «ur» en span rojo | Cumplido: 145 secuencias, 0 sin marcar |
| Las citas con «a veces», «podría» o negaciones son de la fuente y se dejan | Aplicado: «This does not rule out…» (entrada 4) y el resto de cautelas de las citas no se tocan; solo el cuerpo (C16, C21) |
| La cifra de unas 40 hectáreas de Uruk del prefacio de Englund no se usa; las «muescas» del Zarziense, Mithen-Donald y el vínculo Ekain-Uruk no entran; `A- ALTXERRI Y EKAIN` no se cita | Cumplido: 0 apariciones en el cuerpo y en la glosa |
| La frase de UR, última del cuerpo y fundida con el párrafo final | Respetada: C27 parte P16 antes de «La fase anterior» y deja la frase de UR en el último párrafo (de 63 palabras) |
| §441: «Pendiente de cotejo contra la página: las citas de Englund (pp. 17, 32, 39, 43) y de Lecompte 2018 (pp. 81-83, 106, 112-114), transcritas de la imagen» | **Hecho hoy:** sin divergencia, ni de una coma (apartado 7); la nota 48 y la 50 de Lecompte y Naccaro, también |
| §441: «el Marcador al día», «Índice y organigrama» | No recontado (fila 106) |
| §442: ocho lectores, 3,80 ajustada, α; deberes pendientes de Luis | Posterior a mi carpeta (HEAD `b74779d`); los seis deberes pasan por la Tabla Margarita (6.6); el Ultra no puntúa |

## 11 · Recuento final (II.7)

- Matriz: **112 filas**: **C 59, H 32, N 9, O 7 (4, 28, 53, 66, 85, 102, 111), D 3 (57, 92, 105), NM 2 (78, 106)**.
- 18 análisis: C 5 (1, 9, 13, 14, 18), H 7 (2, 3, 4, 5, 8, 16, 17), O 5 (6, 7, 10, 11, 12), N 1 (15). Dos ventanas de 1.000 palabras (1.675): sin ventana corta.
- Correcciones del lote C: **40** (**28 de TEXTO**: C1-C28; **12 de GLOSA**: C29-C40; **20 de vía A** y 20 de vía O); más 1 marca de cursiva (M1).
- Fricciones abiertas: **10** (F1-F10). Puntos «verificar contra fuente»: **4** (V1-V4). Observaciones de alto nivel: **11** (6.2).
- **Cotejo cuerpo-glosa: 70 filas (49 «sí», 20 parciales, 1 «no», 0 lecturas)**; de los **90 segmentos entrecomillados de las entradas, 88 coinciden letra por letra con su fuente y 2 son traducciones entre comillas**; las **5 citas del cuerpo** están en una entrada; las citas de **Englund y de Lecompte 2018, transcritas a mano, coinciden con la página, sin divergencia, ni de coma**; páginas: Herrmann y Schmidt pp. 57-67, Englund pp. 15-233 (y las pp. 17, 32, 39, 43 citadas), Lecompte pp. 81-131 (y la nota 2, pp. 106 y 113), Lecompte y Naccaro notas 48 y 50: correctas; **no hay cifra atribuida al autor equivocado**; las cuatro cifras de CDLI (361, 203, 1.893, 5.955) **sí figuran** en el recorte; aritmética interna: las conversiones a AP cuadran (apartado 7.3).
- Fechas: 14 expresiones «a. C. (AP)», 5 fechas en a. C. sin AP (F5), 3 expresiones «hace… años» donde la fuente da BP (C7, C8, C17); 0 d. C.
- **Los seis más graves hoy:** **(1) S36 dice «el Uruk anterior a la escritura» y Giosan y Goodman escriben «the preceding proto-literate Uruk period»: el protoliterario es el Uruk de las primeras tablillas, que el propio cuerpo cuenta en S39-S45** (C17; K34); **(2) S60, la frase de UR, cambia un dato de Dietrich: «limita cuánta gente se reúne» frente a «permanently present»** (y Dietrich cuenta «a workforce of hundreds of people» para las obras) (C28); **(3) el formato V de Luis se incumple tres veces: S5 (61 palabras), S57 (66) y el último párrafo (183 con la frase de UR fundida)** (C3, C26, C27); **(4) siete verbos o palabras de las fuentes endurecidos o suavizados:** «concluyen» por «suggest» (S10), «lo atribuyen» por «may lie» (S48), «se alza» por «stands out» (S11), «de diámetro» sin «interior» (S18), «árida» y «algo inusual» por «barren» y «very unusual» (S22), «reúne» en presente para un recuento de 1998 (S56) y «se redujo» sin «drásticamente» (S7) (C4, C5, C6, C11, C14, C21, C25); **(5) cuatro presentes de hechos únicos con fecha** (S3, S4, S17, S45: C1, C2, C10, C19), **cuatro «aparece(n)»** (S45, S47, S51, S55: C19, C20, C22, C24) y **cinco fechas en a. C. sin AP** (F5); **(6) la glosa deja fuera diez frases o tramos de frase de las fuentes que sostienen el cuerpo** (ca. 100 personas, el fuego de Manot, la horquilla U-Th, «yacimiento especializado», la cadena de 2000 a. C., la cautela del golfo, las listas de signos, los 300 tipos y la falta de sintaxis, «may lie»), repite tres definiciones y trae «et al.» tras cuatro autores (C30-C40).
- **Reparos de los lectores (nota 442, posterior a la carpeta):** los seis deberes están en 6.6 y 6.2.4; el Ultra no puntúa. **Formato V:** 3 incumplimientos (S5, S57, P16).
- **No medido:** perplejidad; versos accidentales (no aplica: prosa con citas); Marcador (Regla 14); inventario oro/estaño (fila 78); ortografía contra el DLE (V3); duplicados exhaustivos frente a todo URTZ (solo busqué por nombres: Göbekli, Manot, Natufi, Uruk, tablilla, ficha, cisterna, Eanna, KINGAL, protocuneiforme y los 14 autores); caracteres totales; el número del bien de la UNESCO y los datos del volumen de Englund (V1, V2); el suplemento de Barzilai (V4); la prueba del lector general de la 55.12 (necesita una lectura real); el canon (Baroja y Orwell no se leyeron: lectura mía); el recuento de enumeraciones de tres o más (15 %) y el hipérbaton, contados a mano; las páginas de Englund y Lecompte más allá de las citadas (el resto de ambas fuentes no se leyó: solo las hojas indicadas en el apartado 7); `herramientas/ultra-*.py` no se relanzaron.

### Filas propuestas para `FUENTES.md` (Norma 61, punto 10; no se escriben en este lanzamiento)

| Fuente | Estado | Nota |
|---|---|---|
| Englund, R. K. (1998), «Texts from the Late Uruk Period», OBO 160/1, pp. 15-233 | ABIERTA (escaneo sin capa de texto; leído: pp. 15-17, 22 —fig. 2—, 32-33, 39, 43 y 232-233, hojas 1-2, 5, 10, 13, 15 y 110) | las citas de las pp. 17 (×2), 32 (×2), 39 y 43 de la glosa (9) coinciden con la imagen, sin divergencia; p. 16: «archaic texts» = Uruk IV y III («ca. 3200-2700 B.C.»), 40 ha (no se usan); p. 22, fig. 2: Uruk tardío 3400-3100; p. 33: «Eanna, ‘House of heaven’». El PDF es solo el capítulo: autores, serie y editoriales del volumen no constan (V2) |
| Lecompte, C. (2018), «The Archaic Lists of Professions…», pp. 81-131 | ABIERTA (PDF tipografiado con texto cifrado; leídas pp. 81-83, 106, 112-114 y 131, y la portada) | la portada da **«Alter Orient und Altes Testament, Band 440», Münster: Ugarit-Verlag, 2018**; las citas de la nota 2 (p. 81), de la p. 106 y de la p. 113 coinciden; p. 83: KINGAL «still debated»; el campo «El número de volumen de la serie no consta» de `FUENTES.md` puede cerrarse |
| Matthews, Richardson, Fazeli Nashli, de Groene (2025), *JANEH* 12 (2), 215-305 | ABIERTA (texto completo) | **cuatro autores**: la entrada de la glosa añade «et al.» (C38); «One answer may lie in the essential fragility…» (la cautela, C39) |
| Barzilai, Marder, Tejero *et al.* (2024), *PNAS* 121 (51), e2404632121 | ABIERTA (texto completo; sin el SI Appendix) | bloque de 28 kg, 29 × 22 × 25 cm; U-Th de los surcos: antes de 27,8 ka y después de 59,3 ka; 37-35 ka BP por la comparación isotópica de la costra; «ca. 100 individuals (Jacobs’ method)» |
| Giosan y Goodman (2025), *PLoS ONE* 20 (8), e0329084 | ABIERTA (texto completo) | «the inland extent of the Persian Gulf in antiquity has been debated since… the early 19th century»; los 200 km son el alcance de la marea en el Shatt al-Arab |
| Cuneiform Digital Library Initiative, «Periods» (`cdli.earth/periods/1` a `/4`) | ABIERTA | los recortes de 6.000 caracteres **contienen** los cuatro recuentos y la fecha de consulta; la página de Uruk III trae en su línea árabe «ca. 2340-2200 BC» (errata de la fuente) |
| Dietrich *et al.* (2019), *PLoS ONE* 14 (5), e0215214 | ABIERTA (texto completo) | los cereales de Göbekli Tepe son silvestres («wild einkorn and barley»; distinguir por fitolitos «is a challenging task»); «a workforce of hundreds of people» para las obras monumentales |

## Aplicado (30/12/2026)

**«Autorizar C» (Luis):** las 40 correcciones C (28 de TEXTO, 12 de GLOSA) y la marca M1 (*et al.* en las entradas 1 a 4) aplicadas a `urtz.html` (commit `289a76d`; nota 444). **«Aplicar propuestas» (Luis):** F4 (b) (medidas técnicas y recuentos vivos del catálogo en genérico, con la cifra exacta en la glosa), F7 (b) (la tesis de las fichas atribuida a Schmandt-Besserat desde S39), F8 (b) («cereales silvestres», con la cita de Dietrich en la entrada 4) y F10 (b) (fuera «Paleolítico superior antiguo»); F1, F2, F3, F5, F6 y F9 se dejan como están (commit `897c061`; nota 445).

## Firmas de Luis (30/12/2026)

| Fila | Firma | Nota |
|---|---|---|
| 4 · registro | **Fijado** | «estudio de catorce fuentes abiertas (genética, arqueología, hidrología y asiriología) con una frase de UR en el cierre». La marca `(*-red)` del resumen la quita Luis. |
| 6 · semántico | **Cumple** | Tras C17, C27 y C28. |
| 7 · temático | **Cumple** | Con la deriva leve a la contabilidad anotada. |
| 10 · pragmático | **Cumple** | |
| 11 · discurso | **Cumple** | Sin voz propia antes de S60 (F3, dejado). |
| 12 · intención | **Cumple** | |
| 53 · jeroglífico | **«Un santuario sin río»** | |
| 66 · desborde | **La frase de UR ha ganado su sitio** | Queda como está, con C28. |
| 85 · imagen de fuerza descomunal | **«Un santuario sin río»** | |


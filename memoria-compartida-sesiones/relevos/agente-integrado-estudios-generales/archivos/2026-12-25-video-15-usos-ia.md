# Destilación de un video: «15 usos que casi nadie conoce» — 25-dic-2026

Encargo de Francisco: leer la transcripción completa, destilar las skills que contiene y **aplicarlas**.
Video `youtu.be/1tzz17YDtz8`, canal Xavier Mitjana, 5-nov-2026, 16 minutos y 35 segundos.
**Por qué existe este archivo:** para que nadie vuelva a triar lo mismo. Lo integrado ya vive en sus
skills; aquí quedan la casilla y la razón de cada uso.

**Cómo se leyó.** Los subtítulos completos (500 segmentos, del segundo 0 al 994 de 995). Son automáticos:
sirven para la estructura, no para nombres ni cifras. Por eso cada caso que se aprovechó se abrió en su
fuente. Texto en `E:\vars\var 5\YouTube-jjmobijuesa\transcripciones\_manuales\1tzz17YDtz8__1tzz17YDtz8.md`.

| Casilla | De los 15 |
|---|---|
| Amplía una skill existente | 6 |
| Ya cubierto | 4 |
| Descartado con razón | 5 |
| **Skills nuevas** | **0** |

Además ampliaron dos piezas que el video no cuenta entre los quince: el estudio de los 52 programadores
y las tres preguntas del cierre.

## Los quince usos

| # | Minuto | Uso | Casilla | Qué se tomó, o por qué no | Destino |
|---|---|---|---|---|---|
| 1 | 00:43 | Quitar los anuncios de la tele con la ficha del modelo | Descartado | Anécdota sin fuente, y supone modificar un aparato. Lo aprovechable, dar el material real, ya estaba | `politica-de-delegacion-a-subagentes` |
| 2 | 01:10 | Liberar un lector Kindle | Descartado | Igual razón | — |
| 3 | 01:20 | Subir el Wi-Fi de 90 a 292 Mbps | **Amplía** | Medir **a través del aparato** antes de tocar el router. Aplicado en casa: el enlace pasa de 54 Mbps, y eso prueba que el WMM ya está encendido. Nada que corregir | nota de la red de casa |
| 4 | 02:41 | Mac lento con un minero dentro | **Amplía** | Pedir las horas acumuladas y no la foto del momento; preguntar quién firma; pedir permiso antes de limpiar | `diagnostico-reparacion-windows-rendimiento` |
| 5 | 05:05 | Pantalla de coche con programas ajenos | **Amplía** | El mismo apartado que el 4 | ídem |
| 6 | 05:46 | Una aspiradora abre 7.000 | **Amplía** | Haber entrado no es tener permiso. Prueba: con la credencial del aparato A, pedir los datos del B | `del-miedo-al-requisito-verificable` · propuesta para los surtidores de agua |
| 7 | 06:30 | Revisar un alojamiento desde el portátil | Descartado | Es sondear una red ajena, y un «no hay nada» no certifica: el propio video lo dice | — |
| 8 | 07:04 | Aplicación para el bebé, hecha por su padre | Ya cubierto | Confirmado en The Star; las «cuatro páginas», no | `pagina-web-cuatro-pasos-con-ia` · `auditoria-evidencia-cuatro-niveles` |
| 9 | 07:50 | Traducir páginas a 48 idiomas | Descartado | No aplica a la casa | — |
| 10 | 08:16 | Mercadillo de agentes | **Amplía** | Quien pierde no se entera: toda delegación con dinero se compara con una referencia de fuera | `politica-de-delegacion-a-subagentes` |
| 11 | 10:52 | Candidato a planeta y 74 pruebas para tumbarlo | Ya cubierto | Es la clase 43. Sin resultado publicado. ⏳ revisar 2027-03-24 | `rigor-matematico-filtro-pseudociencia` |
| 12 | 11:49 | Empresa de fármacos de una sola persona | Descartado | No se verificó y no traslada | — |
| 13 | 12:21 | 950 agentes y un sistema de enzimas | Ya cubierto | MIT Technology Review discute que se le llame descubrimiento | `arquitectura-consejo-multiagente` |
| 14 | 13:19 | Un manual con 83 episodios de podcast | Ya cubierto | No verificado; el método ya es nuestro | `youtube-corpus-jjmobijuesa` |
| 15 | 14:26 | 17 agentes reconstruyen un juego | **Amplía** | El revisor que oye las razones del autor acaba dándole la razón. Y descompilar no es sala limpia | `bucle-verificacion-garantia-vs-sugerencia` · `sala-limpia-reimplementacion-licita` |
| + | 13:45 | 52 programadores aprenden con IA y sin ella | **Amplía** | No decide usarla, sino para qué | `deuda-epistemica-esfuerzo-primero` |
| + | 15:32 | Las tres preguntas | **Amplía** | Molestia que se repite, material que ya se tiene, prueba que dirá si quedó bien | `disenar-agente-cinco-compuertas` |

## Qué cambió al abrir las fuentes

| Caso | El video dice | La fuente dice |
|---|---|---|
| Juego reconstruido | «El 99 % del código» | El 99 % de las funciones existe; idénticas byte a byte, el 83 % (blog del autor, 9-oct-2026) |
| Mercadillo | Sacaba 2,68 dólares más al vender | También compraba 2,45 más barato, y las dos partes calificaron igual la justicia del trato |
| 52 programadores | 50 % contra 67 % | Cierto; y quienes pidieron explicaciones sacaron 65 % o más. Una sola sesión, grupos de dos a siete |
| Aspiradora | «Corregido con dos actualizaciones» | Cierto (8 y 10-feb-2026); quien la halló dice que quedan otras fallas |

**Sin verificar, y por eso sin citar:** la tele, el lector, los 90 y 292 Mbps, el minero, la pantalla del
coche, la empresa de fármacos y los podcasts.

🚦 **Intereses declarados.** El canal tiene patrocinador, enlaces de afiliado y una guía a cambio del
correo: no se recomienda nada de eso. Tres de los estudios son de Anthropic, y quien triaja es un modelo
de Anthropic: van con sus límites escritos.

## Cómo se aplicó en los agentes

| Pieza | Qué hace ahora | Comprobación |
|---|---|---|
| `quien_gasta_procesador.ps1` (nuevo, dentro de la skill de Windows) | Dice quién gasta, desde cuándo y quién lo firma. Solo lectura | 17 de 17 casos |
| `extraer_transcripciones.py` (reescrito) | Un intento por vía, nunca escribe ante un bloqueo, declara la cobertura | 20 de 20; caza 5 de 5 defectos plantados; un video real, idéntico palabra por palabra |
| `guardian_red.py` | **Las pruebas solo crecen:** avisa si a una batería le quitan o le cambian un caso, y corre todas las baterías | 26 de 26; caza 7 de 7 defectos plantados |
| `barrer.py` y su batería | De 94 a 109 consultas; hoy acierta las 109, 88 en primer puesto | Primera medida, sin corregir: 10 de 15 |
| `linkedin-guardados-fedphd` | Cuenta los dos modos y la avería del límite de 15 minutos | Contrastado con el registro de la tarea |
| Clase 42 del Aula | Caso nuevo: «La predicción se cumplió esa misma noche» | Comprobador en OK, PDF al día |

Se revisó además el equipo de Francisco con el guion nuevo. **Lo hallado se le informa a él y queda en la
memoria local; aquí no se escribe.**

Doce skills ampliadas o corregidas: las citadas arriba, `biohacking-agente-longevidad` (se contradecía
sobre las cookies), `regla-del-primer-tropiezo` y `skills-versionado-git-github`: en `main` no existe el
guardado «solo local», porque el gancho del relevo sube la rama entera.

## Lo que esta tanda enseñó sobre quien triaja

1. **El defecto que no da error es el caro.** El extractor nuevo trajo el video en árabe: 100 % de
   cobertura, código 0. Con doblaje automático hay varias pistas «original». Lo delató leer una línea.
2. **Un ensayo puede actuar de verdad.** Se taparon órdenes peligrosas con funciones del mismo nombre; al
   cargarse un módulo, las reales pisaron a las falsas. La detuvo la falta de permisos, no el ensayo.
   Desde entonces, en la copia se **renombran**.
3. **Hallarlo y no decirlo es no hallarlo.** La autoprueba del guardián daba por visto un defecto que su
   informe no imprimía. Ahora solo cuenta lo que se lee.
4. **Añadir texto a una skill mueve el buscador.** Un caso de la víspera cayó al cuarto puesto por tres
   centésimas. La batería completa se corre después de cada ampliación, no solo al final.

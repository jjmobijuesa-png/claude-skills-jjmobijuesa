# RELEVO — Asistente bursátil

| Campo | Valor |
|---|---|
| **TURNO** | PC |
| Principal | Sesión local "Asistente bursátil" (PC) |
| Espejo | Sesión nube "Espejo — Asistente bursátil" |
| Último checkpoint | 2026-12-25 (consulta de fondo del comparativo) |
| Motivo del último relevo | — |

## 🚦 Regla de datos de este canal — leer antes de escribir aquí
`archivos/` transporta **resúmenes y punteros en Markdown, nunca el documento fuente**
(`.gitignore` bloquea todo lo que no sea `.md`). El hook publica esta carpeta en `main`
de forma automática: lo que entra sale de la PC y queda en el historial de GitHub.
**No salen de la PC:** cédulas, nombres de personas naturales, escrituras, cifras de deuda,
DSCR, cierres mensuales ni modelos financieros con datos reales. Rige
`gobernanza-datos-financieros-ia`. Para pasar un documento: **ruta local + resumen de lo concluido**.

## Tema / objetivo del hilo
Soporte interno del canal de análisis bursátil: S&P 500 y empresas de vanguardia, enfoque crítico tipo Burry.
🚦 Solo investigar y analizar: no comprar, vender ni mover dinero. No es asesoría de inversión.

## Razonamiento en curso
- Nvidia (trimestre al 25-oct-2026): días de cobro 45,4 → 63,7 en dos trimestres; dos clientes = 35 % de lo pendiente.
- Guía del 4T con 14 semanas: ventas semanales +4,2 %, utilidad bruta semanal casi plana (cálculo propio).
- Compromisos 518 mil M y avales hasta 118 mil M. En contra de la tesis bajista: caja libre 43,8 mil M y producto terminado a la baja.
- Técnica: Yahoo por `curl` con 4 conexiones funciona; `urllib` en lote se colgó. SEC: `data.sec.gov` responde; los HTML de `www.sec.gov` piden identificarse con correo: no dar el de Francisco ni esquivarlo; usar el 8-K que publica Nvidia.
- NotebookLM: usar `war_room_tmp/nlm_dominio.py`. Gemini Pro: sin respuesta útil el 22-dic.
- Ecuador: la API pública de la Bolsa de Guayaquil da precios (57 valores) e índices. El sitio de la Bolsa de Quito rechaza la lectura automática (406): no forzar; el Ecuindex sale del boletín de los lunes de Mercapital (uso interno, no reproducir).
- Ojo: los precios de Guayaquil no traen fecha de última operación y difieren del boletín (Cervecería 52 y 56; Holcim 45 y 50). El rendimiento por dividendo del boletín no cuadra con efectivo/precio en varios emisores.

- **Orden de Francisco (22-dic): mantener los criterios de Burry como eje, datos al máximo de actualidad, sin inventar, y Perplexity para hallar enlaces confiables.** Todo dato de Perplexity se abre en su origen: el 22-dic atribuyó al banco la solvencia de 13,40 %, que es el promedio de la banca (la del banco es 14,44 %, sep-26).
- Criterios de Burry, fuente primaria: https://substack.com/@michaeljburry/note/c-191040794
- Banco Guayaquil: mora igual (2,43 %) pero castigos ene-nov +56 %; utilidad jul-nov −6,1 %; 2,1 veces libros; matriz con préstamo de 83 M para el aumento de capital. Provisiones cubren lo impago, refinanciado y reestructurado.
- JPRFM-2026-051-F: lo diferido por El Niño (hasta 90 días) no cuenta como vencido: la mora bancaria informará menos.
- Boletín de Mercapital: acciones y precios desactualizados en Banco Guayaquil; recalcular siempre múltiplos y dividendos.
- Grupo Ecuador (en `ecuador.py`): Banco Guayaquil, Pichincha, Produbanco, Bolivariano, Favorita, Cervecería Nacional, Holcim, Inversancarlos, San Carlos, Bolsa de Quito.

- **Criterios complementarios (orden de Francisco, 22-dic):** cuaderno NotebookLM 9e54d4fa-933f-4395-9d64-dfe88b88bc55 (Buffett). **Burry es prioritario**; Buffett es segundo filtro. Chocan en rentabilidad sobre patrimonio.
- Cervecería Nacional: reparte 100 % de la utilidad; marcas en BBPC desde 2019 (ingresos de BBPC = 28 % de las ventas); operación 2025 +3,7 % frente a utilidad +15 %; dividendos sumados +2 % en ocho años; 2026 con volumen récord, ayudado por ICE cero del 12-jun al 19-jul.
- Falta de Cervecería: estados auditados 2025 completos (flujo de caja, deuda, partes relacionadas) y contrato de regalía.
- API BVG: `issuers/E.A1` (CNC), `/dividends`, `issuers/material-events/search?dateFrom&dateTo&originatorCode` (rango máximo corto: consultar por trimestres). `financial-info/audited` son balances de la propia bolsa, no de emisores.
- Santa Fe Valores prohíbe la extracción automatizada: consultar solo a mano, no meterla en los scripts.

- Corporación Favorita (E.B9): 0,92 veces patrimonio del grupo, deuda neta 329 M (2024), valor de empresa 5,5 veces EBITDA; Panamá ganó 1,2 M sobre 618 M; margen neto 7,4 → 6,1 % desde 2014; Daroco compró 693.722 acciones en diciembre de 2026. Fuente clave: informe financiero 2024 en corporativo.mercapital.ec (84 páginas, consolidado en pp. 76-81).
- Falta de Favorita: consolidado y flujo de caja 2025, utilidad neta 2025 de Grupo Rey.

- Inversancarlos (E.20, ISC): US$ 2,29; 0,79 veces patrimonio; utilidad real 2025 16,6 M (la publicada, 14,9, descuenta 10 % de reserva legal). Papelera Nacional 40,4 → 4,8 M (2022-2025); Cartonera Colombia (94,15 %) 12,5 M. Solo 4,43 % de San Carlos. Aranceles de Colombia feb-jun 2026 y zafra suspendida, sin reflejar en balances. Fuentes: informe 2023 en inversancarlos.com.ec, vitela.ai (superintendencias), boletín de los lunes de Mercapital.
- Falta de Inversancarlos: informes 2024 y 2025, deuda y flujo consolidados, vigencia del Decreto 455 de Colombia.

- Holcim Ecuador (E.42; HLC en Guayaquil, HLE en Quito): US$ 50 en Quito (17-dic), 45 en Guayaquil; 3,2 veces patrimonio; utilidad 2025 85,0 M (142,7 en 2014); margen bruto 47,7 → 39,8 % (2023-2025). Dividendo en marzo y otro mayor en diciembre: 760 M aprobados 2019-2026 frente a 766 M ganados 2018-2025. UNACEM +20,2 % en el 3T-2026 con mercado +8,1 % (Banco Central).
- CORRECCIÓN: es falso que Holcim suspendiera el dividendo, y no hay respaldo de un cambio de dueño. No repetirlo.
- Por confirmar: resolución del 14-dic-2026 en la API de la BVG, solo fracciones; por proporción, unos US$ 4,10 por acción y nominal de 3 a 5. Falta el acta. holcim.com.ec responde 403: no esquivarlo.
- 🚦 23-dic: el disco USB (D: y E:) cayó a las 20:11 y volvió a las 20:26; archivos del hilo íntegros y Holcim copiado. Copia de Holcim y Produbanco también en Descargas.

- Produbanco (B.23; PRD en Guayaquil, PRE en Quito): US$ 2,10; 1,58 veces patrimonio y 11,5 veces utilidad (Guayaquil 2,06 y 13,5). Utilidad ene-nov 100,6 M (+32 %). Impago más rehecho 5,6 % de cartera, cubierto 79 % (Guayaquil 101 %, sistema 113 %). Provisiones −3 % con cartera +9 %. Solvencia 12,48 % (primario 8,9 puntos). Los documentos del banco están ahora en cdn.grupopromerica.com; los enlaces /media/ dan 404.
- `ecuador.py`: corregida la nota falsa de Holcim («dividendo suspendido y dueño»), origen del error dicho a Francisco.

- Banco Pichincha (B.19; PCH en Guayaquil, PCD en Quito): US$ 190; 1,39 veces patrimonio y 12,2 veces utilidad. Utilidad ene-nov 222,6 M (+13 %). Impago más rehecho 6,4 %, cubierto 176 %. Castigos ene-nov entre 462 y 492 M (cálculo propio; 384 en todo 2025). Solvencia 13,47 % (nov, Capital.ec). Colombia perdió 104.752 M de pesos a septiembre. Sin verificar: que esa pérdida sea 13 % menor que un año antes.

- Comparativo Burry (8 empresas): más cerca Favorita e Inversancarlos; dependen de un dato Pichincha, Nvidia y Holcim; sin margen Guayaquil, Produbanco y Cervecería. Archivos: `Comparativo_Burry_2026-12-23.html` y PDF, `INSTRUCCIONES_SEGUIMIENTO.md`, `hechos.py` (comunicados), `a_pdf.py`, carpeta `lecturas`.
- Pichincha, añadido: junta del 23-nov autorizó hasta 300 M en deuda convertible (primera emisión 80 M). Se había escapado porque la bolsa corta consultas simultáneas (curl 52); `hechos.py` ya reintenta. Repaso de 80 días de las once empresas: nada más sin recoger.
- Tarea semanal del agente: creada en la app, `asistente-bursatil-lectura-semanal`, viernes 18:00; primera corrida 25-dic. No guardó modo de permisos: puede detenerse a preguntar. Sin probar todavía.

- 10-Q de Nvidia INCORPORADO a su informe el 25-dic (orden de Francisco): secciones 1, 3, 4 y 6, con PDF y copia en Downloads. También en el Comparativo (secciones 1, 3 y 6), por orden posterior; el orden no cambia.
- **Consulta de fondo del comparativo (25-dic-2026), respondida en la conversación.** El orden no cambia. Dos correcciones autorizadas por Francisco y APLICADAS el 25-dic (Comparativo, Pichincha, Produbanco, Favorita, sus PDF e INSTRUCCIONES_SEGUIMIENTO): (a) cobertura de bancos: faltaba la cartera COVID-19 por vencer (cuentas 1491 y 1494): Pichincha 171 % (no 176), Produbanco 77 % (no 79; alerta en 75), sistema 111 % (no 113), Guayaquil 101 %; (b) descuento de Favorita: US$ 156 M sobre el patrimonio de los propietarios 2024, y solo US$ 38 M frente al de la matriz 2025. Nvidia: 10-Q leído en la SEC (se abre en el navegador integrado): debilidades materiales confirmadas; el dato que decide es la investigación del directorio.

## Archivos centrales
Locales en la PC, `E:\vars\var 5\Asistente-bursatil\`: `PDF\BancoPichincha_2026-12-23.pdf`, `PDF\Produbanco_2026-12-23.pdf`, `PDF\HolcimEcuador_2026-12-23.pdf`, `PDF\Inversancarlos_2026-12-23.pdf`, `PDF\CorporacionFavorita_2026-12-22.pdf`, `PDF\CerveceriaNacional_2026-12-22.pdf`, `PDF\BancoGuayaquil_2026-12-22.pdf` y `PDF\NVDA_2026-12-22.pdf` (principales), `NVDA_2026-12-22.html`, `bolsas.py`, `datos\`.
`ecuador.py`, `revision_semanal.py` y `resumenes\` (misma carpeta). Tareas de Windows: «Asistente bursatil (viernes 0400 / 1100 / 1700)».

## Siguiente paso concreto
Revisar el primer resumen del viernes 25-dic-2026 (feriado: mostrará el último cierre). Después, octava empresa del grupo ecuatoriano (sugerida: Banco Bolivariano) y seguir el dinero de Nvidia.

## Pendientes / preguntas abiertas
- Leer el 10-Q de Nvidia completo de forma directa.
- Contrastar dividendos de Ecuador con los estados financieros de cada emisor.

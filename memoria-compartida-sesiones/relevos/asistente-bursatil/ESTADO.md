# RELEVO — Asistente bursátil

| Campo | Valor |
|---|---|
| **TURNO** | PC |
| Principal | Sesión local "Asistente bursátil" (PC) |
| Espejo | Sesión nube "Espejo — Asistente bursátil" |
| Último checkpoint | 2026-12-22 22:42 — PC: tres revisiones semanales activas (viernes 04:00, 11:00 y 17:00), con bolsas del mundo y del Ecuador |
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

## Archivos centrales
Locales en la PC, `E:\vars\var 5\Asistente-bursatil\`: `PDF\NVDA_2026-12-22.pdf` (principal), `NVDA_2026-12-22.html`, `bolsas.py`, `datos\`.
`ecuador.py`, `revision_semanal.py` y `resumenes\` (misma carpeta). Tareas de Windows: «Asistente bursatil (viernes 0400 / 1100 / 1700)».

## Siguiente paso concreto
Revisar el primer resumen del viernes 25-dic-2026 (feriado: mostrará el último cierre). Después, análisis crítico de una empresa ecuatoriana y seguir el dinero de Nvidia.

## Pendientes / preguntas abiertas
- Leer el 10-Q de Nvidia completo de forma directa.
- Contrastar dividendos de Ecuador con los estados financieros de cada emisor.

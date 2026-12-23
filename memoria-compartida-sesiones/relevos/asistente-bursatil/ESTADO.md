# RELEVO — Asistente bursátil

| Campo | Valor |
|---|---|
| **TURNO** | PC |
| Principal | Sesión local "Asistente bursátil" (PC) |
| Espejo | Sesión nube "Espejo — Asistente bursátil" |
| Último checkpoint | 2026-12-22 22:34 — PC: informe de Nvidia v1 y recolector de 35 cotizaciones, probados |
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

## Archivos centrales
Locales en la PC, `E:\vars\var 5\Asistente-bursatil\`: `PDF\NVDA_2026-12-22.pdf` (principal), `NVDA_2026-12-22.html`, `bolsas.py`, `datos\`.

## Siguiente paso concreto
Esperar la decisión de Francisco sobre la vigilancia automática. Luego, seguir el dinero: quiénes le deben a Nvidia (nubes y ensambladores).

## Pendientes / preguntas abiertas
- Leer el 10-Q completo de forma directa (control interno y plazos de pago se leyeron vía Perplexity y prensa).
- Vigilancia programada: no activada, falta el sí de Francisco.

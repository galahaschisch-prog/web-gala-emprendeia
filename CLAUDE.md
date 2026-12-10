# Notas del proyecto (para Claude Code)

Vista previa **borrador** de la landing de marca personal de Gala Haschisch (@gala.emprendeia).

## Stack
- Una sola página estática: `index.html` (HTML + CSS + JS en el mismo archivo, sin build).
- Imágenes en `img/` (jpg de respaldo + webp/png en `srcset`).
- Tipografía: Inter Tight (Google Fonts).
- Formulario de diagnóstico que recomienda un plan; el backend (Apps Script + Sheets) **no** está en este repo y el `endpoint` está vacío.
- `robots.txt` y `<meta name="robots" content="noindex, nofollow">`: es un borrador, no debe indexarse.

## Paleta
- Cream `#F2EFE9` (fondo) · Sapphire `#1355B2` (dominante) · Blanco en tarjetas · Rose `#F5569B` solo como acento chico (el punto del logo).
- Títulos: Inter Tight 800.

## Orden de secciones
`#inicio` → `#sobre-gala` → `#como-funciona` → `#trayectoria` → `#problema` → `#para-quien` → `#casos` → `#planes` → `#cierre` → `#aplicar` → `#faq` → `#cta-final`

## Reglas
1. **Solo números reales.** No inventar precios, resultados, testimonios ni métricas. Si falta un dato, dejar un recuadro amarillo «a completar».
2. **Sin nombres de clientes.** Los casos se nombran por rubro (p. ej. «Inmobiliaria», «Consultora de salud»). Tampoco en atributos, comentarios, `alt` ni metadatos. Única excepción: los testimonios de la sección «Clientes con quienes trabajo hace más de un año», con nombre aprobado por Gala (solo dentro de esa sección; sus capturas de WhatsApp `img/testimonio-N` también, sin metadatos).
3. **Mostrar a Gala antes de cualquier cambio publicado.** No publicar, no sacar la banda de borrador ni el `noindex` sin su OK.
4. Sin teléfono ni email en la página. Contacto: Instagram @gala.emprendeia.
5. Precios vigentes (aprobados): Básico $349.000/mes · Optimización $512.000/mes · Auditoría 1h30 $253.000 · Consultoría [PRECIO CONSULTORÍA]. El presupuesto de anuncios va aparte.
6. Este repo es una **copia limpia** generada por un script; la fuente de verdad está en el proyecto de trabajo de Gala.

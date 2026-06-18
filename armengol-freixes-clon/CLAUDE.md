# armengol-freixes-clon — Notas del experimento

Rama: `experimento-armengol` | Creado: junio 2025
Referencia original: armengolfreixes.com (WeWeb, 4 idiomas)
Objetivo: plantilla HTML pura reutilizable para despachos legales / servicios profesionales

---

## Qué se clonó del original

- Todos los textos del despacho (verbatim donde existían): tagline, texto "El Despacho", nombres de ambos abogados, dirección, teléfonos, email
- Las 17 tipologías delictivas del Código Penal cubiertas
- Los 10 tipos de asesoramiento (fases procesales)
- Estructura de navegación: Inicio / El Despacho / Áreas de Dedicación / Contacto
- Mención a la colaboración con VMFB Advocats

---

## Qué se mejoró respecto al original

### 1. CTA activos (el original no tiene ninguno)
- Botón flotante de WhatsApp en todas las páginas con texto "Consulta confidencial"
- CTA "Consulta inicial confidencial" en hero, al final de cada sección y en el banner final
- Teléfono en la nav en desktop, siempre visible

### 2. Áreas de dedicación como tarjetas con iconos
- El original muestra las 17+10 categorías como un bloque de texto plano
- Este clon las convierte en grid de cards con icono SVG, título y hover animado
- Las fases de asesoramiento tienen su propia sección con icono + descripción de cada servicio

### 3. Sección de confianza / prueba social
- Trust bar con 4 cifras: +15 años, 2 abogados, 17 tipologías, fundado 2019
- Colaboración con VMFB Advocats destacada en despacho.html y footer (en el original solo aparecía en el pie)

### 4. SEO técnico desde el origen
- `<head>` único y limpio, sin duplicados
- H1 ≠ title tag en cada página
- Meta description única por página, orientada a conversión
- Schema JSON-LD en index (LegalService + Person + FAQPage), despacho (LegalService con foundingDate) y contacto (LegalService con geo + openingHours)
- Teléfonos con formato `tel:+34618919834` correcto en todos los enlaces
- `aria-current="page"` en nav para la página activa
- ARIA labels en botones y secciones

### 5. FAQ (el original no tiene)
- 5 preguntas con accordion accesible (aria-expanded, aria-hidden)
- Incluidas en Schema FAQPage del index
- Preguntas: primera consulta, qué hacer si me detienen, duración procedimiento, víctimas, casos fuera de Barcelona

### 6. Formulario de contacto
- Campos: nombre, apellidos, email, teléfono, tipo de asunto (select), mensaje
- Validación client-side básica
- Estado de éxito con mensaje post-envío
- Pendiente: conectar a Formspree / Netlify Forms / backend real

### 7. Paleta legal diferenciada del original
- El original usa tonos fríos sin jerarquía clara
- Este clon: navy blue (`oklch(24% 0.07 260)`) como primario + gold (`oklch(72% 0.17 75)`) como acento
- Fuentes: Cormorant Garamond (display, autoridad) + Inter (body, legibilidad)

---

## Estructura de archivos

```
armengol-freixes-clon/
  index.html              ← Inicio: hero + trust bar + despacho resumen + áreas teaser + FAQ + CTA
  despacho.html           ← Historia, perfiles de los dos abogados, valores, colaboración VMFB
  areas-dedicacion.html   ← 17 tipologías en grid + 10 servicios + proceso 4 pasos
  contacto.html           ← Info de contacto + formulario + placeholder mapa
  CLAUDE.md               ← Este archivo
  assets/
    css/                  ← Vacío: CSS está inline en cada HTML (patrón del repo)
    img/                  ← Vacío: pendiente fotos reales del despacho
  es/                     ← Vacío: estructura reservada para versión castellano canónica
  ca/                     ← Vacío: estructura reservada para versión català
```

---

## Qué falta para que sea vendible a un cliente real del sector legal

### Obligatorio antes de entregar
- [ ] Fotografía real del despacho (para `despacho__img-wrap` en index y despacho)
- [ ] Fotografías reales de Berta y David-Xavier (para `.perfil__img` en despacho.html)
- [ ] Conectar formulario a backend real (Formspree, Netlify Forms, o solución propia)
- [ ] Reemplazar placeholder del mapa por iframe de Google Maps real
- [ ] Añadir favicon (`<link rel="icon">` en todos los `<head>`)
- [ ] Revisar textos con el cliente: los perfiles de cada abogado son una redacción propia, no texto oficial
- [ ] Añadir aviso legal y política de privacidad (obligatorio RGPD para formulario de contacto)

### Recomendable para venta premium
- [ ] Versión en català (`ca/`) — el despacho es barcelonés y opera en catalán
- [ ] Open Graph image (og:image) real para previews en redes
- [ ] Activar GTM real (sustituir `GTM-XXXXXXX`)
- [ ] Testear accesibilidad con axe o Lighthouse (objetivo: score ≥ 90)
- [ ] Añadir página de Blog/Actualidad (potencial SEO muy alto para términos long-tail penales)

### Para la plantilla genérica (sector legal)
- [ ] Extraer tokens de color a `assets/css/tokens.css` para facilitar recolor por cliente
- [ ] Documentar en README las 5 variables que hay que cambiar para adaptar a otro despacho (nombre, color primario, teléfono, email, dirección)
- [ ] Añadir variante "dark mode" opcional

---

## Decisiones de diseño tomadas conscientemente

| Decisión | Motivo |
|---|---|
| CSS inline en cada HTML | Patrón del repo `webs-clientes`; evita dependencia de build |
| Sin librerías externas | Carga rápida, sin riesgo de breaking changes |
| Cormorant Garamond + Inter | Serif de autoridad para titulares + sans legible para cuerpo — estándar en webs legales premium |
| Navy + gold (no verde del original) | El verde del original no transmite autoridad penal; el navy+gold es el estándar del sector (bufetes, notarías) |
| Tarjetas con hover translate en áreas | Mejora la escaneabilidad; el texto plano del original requería leer todo para entender el alcance |
| Trust bar de 4 cifras | Convierte datos implícitos (fundado 2019 = +5 años) en prueba social explícita |
| WhatsApp float | Canal de contacto preferido en España para consultas legales urgentes; el original no lo tiene |

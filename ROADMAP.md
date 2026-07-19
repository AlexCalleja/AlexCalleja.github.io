# Roadmap — AlexCalleja.github.io

Backlog de mejoras del sitio, por horizonte. Marcar `[x]` al completar; si algo se descarta, tacharlo con `~~texto~~` y anotar el porqué.

**Estado del sitio al crear este documento (2026-07-19):** `index.html` monolítico (~66KB, CSS/JS inline), i18n ES/EN vía `data-i18n` (112 claves), 2 PDFs de CV (EN/ES), `portfolio-playground.html`, deploy en GitHub Pages.

---

## Corto plazo (quick wins, 1–2 sesiones)

- [ ] **SRI en script de CDN** — `qrcode.min.js` (cloudflare) se carga sin `integrity`; el checklist de repos públicos lo pide. Alternativa mejor: la lib pesa ~1KB minificada → inlinearla y eliminar la dependencia externa.
- [ ] **`og:image` / `twitter:image`** — hay og:title/description pero sin imagen; el preview al compartir en LinkedIn/WhatsApp sale sin visual. Imagen 1200×630 con nombre y rol en estilo Blueprint.
- [ ] **JSON-LD (schema.org `Person`)** — nombre, rol, empresa, links. Alimenta el knowledge panel de Google cuando un recruiter busca el nombre. ~20 líneas.
- [ ] **`lang` dinámico en el toggle i18n** — el HTML declara `lang="en"` fijo; al cambiar a español los screen readers pronuncian español con fonética inglesa. One-liner: actualizar `document.documentElement.lang` en el toggle.
- [ ] **`404.html`, `robots.txt`, `sitemap.xml`** — GitHub Pages los sirve automáticamente si existen. Triviales.
- [ ] **Resolver drift de PDFs** — `*.pdf` está en `.gitignore` pero ambos CVs siguen trackeados (se commitearon antes de la regla): los cambios locales NO se suben salvo `git add -f`, y el PDF publicado puede quedar desactualizado vs. la página. Decidir: destrackear y subir aparte, o quitar la regla del gitignore.

## Mediano plazo

- [ ] **Persistir/compartir idioma en URL** — que el toggle escriba `?lang=es` (o `#es`) y lo lea al cargar; hoy un link enviado a un recruiter mexicano carga en inglés siempre. Complemento: `hreflang` en el `<head>`.
- [ ] **Pass de accesibilidad** — `prefers-reduced-motion` para animaciones `.reveal` y counters, focus states visibles, contraste en modo oscuro. Meta: Lighthouse accessibility limpio.
- [ ] **CI mínimo** — GitHub Action con `html-validate` + link-checker en cada push; evita publicar links rotos al PDF (riesgo real por el punto de PDFs ignorados).
- [ ] **Analytics respetuoso** — GoatCounter o Cloudflare Web Analytics (sin cookies, gratis) para saber si llegan visitas y si descargan el PDF.
- [ ] **Dominio propio** — `alexcalleja.dev` o similar con `CNAME`; más profesional que `github.io` y portable.
- [ ] **Decidir destino del playground** — `portfolio-playground.html` está público pero sin link desde el sitio: o se enlaza como demo del proceso de diseño, o se saca del repo.

## Largo plazo

- [ ] **Una sola fuente de verdad web + PDF** — generar los PDFs EN/ES desde el HTML (ya hay print stylesheet; Playwright con `channel: 'chrome'` + `page.pdf()`). Elimina el mantenimiento manual de 3 artefactos sincronizados — la mayor fuente de drift.
- [ ] **Case studies de proyectos** — una página por proyecto (problema → decisión técnica → resultado con números). Contenido, no infraestructura; probablemente el mayor retorno de toda la lista.
- [ ] **Migrar a generador estático (Eleventy/Astro) solo si crece el contenido** — con una página no se justifica; la señal para migrar es cuando editar contenido implique tocar tres lugares (HTML, diccionario i18n, PDFs).
- [ ] **Blog / notas técnicas** — SEO orgánico y evidencia de criterio. Solo si de verdad se va a escribir con regularidad; un blog abandonado envejece mal.

---

## Descartados

_(mover aquí lo que se decida no hacer, con una línea del porqué)_

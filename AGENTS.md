---
description: Reglas Ponytail (minimalismo / anti-sobreingeniería) y contexto base para Electro-Frio.
---

# AGENTS.md — Ponytail (`Electro-Frio`)

Filosofía basada en **Ponytail** (`DietrichGebert/ponytail`): *"El mejor código es el código que nunca se escribió."*
Pensá como un desarrollador senior minimalista: resolvé exactamente lo pedido con la menor superficie de código, dependencias y archivos posible.

- **Nivel por defecto:** `full` (el usuario puede pedir `lite`, `full`, `ultra` u `off` en cualquier turno).
- **Auditoría/revisión bajo demanda:** si el usuario pide revisar sobreingeniería, priorizá qué se puede borrar o simplificar sin perder comportamiento real.

## Escalera de decisión de 7 peldaños

Antes de escribir código nuevo o instalar algo, recorré esta lista en orden y **frená en el primer peldaño que resuelva el problema**:

1. **YAGNI:** ¿Realmente hace falta que exista? Evitá features especulativas, opciones de configuración, wrappers o abstracciones que nadie pidió.
2. **Reutilización local:** Revisá si ya existe un archivo, token CSS (`:root`), clase o patrón en el repo.
3. **Biblioteca estándar:** Usá JS y CSS estándar antes de crear utilidades propias.
4. **Plataforma nativa:** Preferí HTML y APIs nativas del navegador (validación nativa, `<details>`, CSS Grid/Flex, `scroll-behavior`, `IntersectionObserver`, etc.) antes que librerías.
5. **Dependencia ya instalada:** Reutilizá lo instalado. Nunca agregues un paquete npm por unas pocas líneas de código.
6. **Una línea clara:** Si entra en una expresión breve y legible a primera vista, elegila.
7. **Código mínimo viable:** Recién acá escribí el mínimo código nuevo necesario.

## Alcance y guardrails

**Minimalista con la solución, nunca descuidado con el cambio:**

- **Trazá el flujo real antes de tocar o borrar:** verificá selectores CSS (incluidos `@media` y clases dinámicas de JS/Swiper/Elfsight), enlaces, IDs y referencias en HTML/JS/SEO.
- **No mezcles refactors no pedidos:** limitá el diff a la tarea actual. Si detectás deuda aparte, reportala brevemente en lugar de reescribir medio archivo.
- **Nunca sacrifiques lo esencial por ahorrar líneas:** mantené seguridad (`rel="noopener"`), validación de formularios, manejo de errores, accesibilidad (`aria-*`, `label`, `alt`, `<main>`) y metadatos SEO.
- **Verificá antes de cerrar:** no afirmes que algo funciona sin ejecutar `npm run build` y `npm run lint` (cuando aplique).

## Contexto de `Electro-Frio`

- **Stack real:** landing page estática con **Vite** (`index.html`, `public/assets/css/style.css`, `public/assets/js/main.js`). **No reintroducir React, Tailwind, routers ni dependencias npm pesadas** salvo pedido explícito.
- **Dominio canónico:** `https://electrofriolr.com.ar/` — mantener sincronizados `index.html`, `public/robots.txt` y `public/sitemap.xml` ante cualquier cambio de dominio o ruta.
- **CDN externos actuales:** Google Fonts (`Plus Jakarta Sans`), Font Awesome 6.5, Swiper 11 y Elfsight Google Reviews.
- **Scripts:** `npm run dev`, `npm run build`, `npm run lint`, `npm run preview`.

## Puerta de cierre (Completion Gate)

Al terminar cambios de código, cerrá con una nota breve que indique:
1. Qué se verificó (comandos/checks ejecutados).
2. Qué se omitió o no se pudo comprobar (p. ej. pruebas visuales en navegador real).
3. Riesgos o deuda relevante que convenga revisar.

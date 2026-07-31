# FinaLive-Legal — Contexto para Claude

## Qué es

Sitio estático que hospeda la Política de Privacidad y los Términos y Condiciones **reales, en vivo**, de la app iOS FinaLive. Es el documento que ve un usuario final (y el enlazado en App Store Connect).

## Stack

HTML + CSS plano (`index.html`, `privacy.html`, `terms.html`, `styles.css`). Sin build step, sin framework de JS, sin dependencias.

## Deploy

GitHub Pages publica automáticamente desde la rama `main`. **Mergear un PR a `main` es publicar en vivo de inmediato** — no hay paso intermedio de staging ni build.

Live: https://ssantaaceve.github.io/FinaLive-Legal/

## Relación con el repo de la app (`FinaLive`)

`../FinaLive/docs/privacy.html` y `docs/terms.html` son **copias** del contenido de este sitio, mantenidas sincronizadas a mano — no hay ninguna automatización que las enlace. Si se edita el contenido legal aquí, replicar el mismo cambio allá (y viceversa).

## Regla editorial sobre qué se puede decir en estas páginas

Establecida 2026-07-31, tras encontrar que `privacy.html` exponía detalles de implementación innecesarios (motor de base de datos, algoritmo de hash, tipo de token de sesión, sub-proveedor de nube).

- **Sí corresponde nombrar A QUIÉN se le procesan los datos** — los subprocesadores reales (Supabase, OpenAI, Apple) con un propósito genérico de una línea. Es la transparencia esperada en una política de privacidad.
- **No corresponde explicar CÓMO está construido por dentro** — motor de base de datos, algoritmo de hash específico, tipo de token de auth, sub-proveedor de nube detrás de un proveedor ya nombrado, nombre de modelo de IA, nombres de Edge Functions, etc. No le aporta nada al usuario y solo regala el stack interno a quien lea la página.

## Base legal

Colombia, Ley 1581 de 2012 (Protección de Datos Personales) — ver `terms.html` sección 9.

## Nota conocida sin resolver

`index.html` usa `sergiocode97@gmail.com` como contacto de soporte; `privacy.html` y `terms.html` usan `soporte@finalive.app`. Inconsistencia detectada pero no corregida — solo tocar si se pide explícitamente.

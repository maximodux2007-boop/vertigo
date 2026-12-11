# Vértigo — app instalable (PWA)

Esta carpeta es la app lista para subir a internet. Una vez publicada, se instala en cualquier móvil Android o iPhone desde el navegador ("Añadir a pantalla de inicio") y funciona sin conexión.

## Contenido

- `index.html` — la app completa
- `manifest.webmanifest` — nombre, icono y colores para instalarla como app
- `sw.js` — permite que funcione sin conexión
- `icons/` — iconos provisionales (cámbialos cuando tengamos el logo definitivo)
- `privacidad.html` — borrador de política de privacidad (revisar antes de publicar)

## Paso 1. Publicarla gratis en internet (10 minutos)

Opción recomendada: **GitHub Pages** (gratis).

1. Crea una cuenta en github.com (gratis).
2. Crea un repositorio nuevo, por ejemplo `vertigo`.
3. Sube todos los archivos de esta carpeta (botón "Add file" → "Upload files").
4. En el repositorio: Settings → Pages → Source: "Deploy from a branch" → rama `main`, carpeta `/ (root)` → Save.
5. En un par de minutos tendrás la app en `https://TU-USUARIO.github.io/vertigo/`.

Alternativa igual de fácil: netlify.com → "Deploy manually" → arrastra la carpeta.

## Paso 2. Probarla en el móvil

Abre la dirección en Chrome (Android) o Safari (iPhone) → menú → "Añadir a pantalla de inicio".

## Paso 3. Google Play (cuando las series estén validadas)

- La PWA se empaqueta para Play Store como "Trusted Web Activity" con la herramienta gratuita Bubblewrap o con PWABuilder (pwabuilder.com).
- Cuenta de desarrollador de Google Play: pago único (requiere tu autorización).
- Las cuentas personales nuevas necesitan una prueba cerrada con al menos 12 testers durante 14 días seguidos antes de publicar.

## Paso 4. App Store (iPhone)

Requiere empaquetar con Capacitor y compilar en un Mac (o un servicio de compilación en la nube) y la cuenta de Apple Developer (cuota anual). Apple suele rechazar apps que solo envuelven una web: antes habrá que añadir funciones nativas.

## Lo que todavía es simulado

- **Pagos:** las compras no cobran. Para cobrar: Stripe en la web; Google Play Billing / Apple In-App Purchase dentro de las tiendas.
- **Cuentas y datos:** el progreso se guarda solo en el navegador. Para cuentas reales: un servidor como Supabase (tiene plan gratuito).
- **Vídeos:** hoy los episodios son escenas animadas con voz del navegador. Los vídeos IA se suben desde el Estudio; para que se guarden hace falta almacenamiento (Supabase Storage o similar).

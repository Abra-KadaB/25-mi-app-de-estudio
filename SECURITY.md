# Seguridad y privacidad — apps de Frater Abrakadab

Auditoría: 16 de diciembre de 2026.

## SOPH IA
- Sin secretos en el código: solo clave *publishable* de Supabase (pública por diseño); nunca `service_role` ni llaves secretas en el navegador.
- CSP estricta por meta, `referrer` restringido, Permissions-Policy (cámara/micrófono/pagos/USB denegados; ubicación solo si el usuario la pide para horas planetarias), enlaces externos con `noopener noreferrer`, sanitización de entradas y anti-clickjacking en cliente.
- GA4 solo tras consentimiento, IP anonimizada, sin Google Signals ni personalización publicitaria.
- Biblioteca: bucket privado y enlaces firmados de 5 minutos.
- Dependencias externas mínimas y fijadas (Three.js, Supabase JS) vía jsDelivr; fuentes Google Fonts e imágenes CloudFront son los únicos terceros visuales.

## EST25 - Mi App de Estudio
- Sin analíticas ni rastreadores de terceros; datos solo en el dispositivo (localStorage).
- CSP por meta que bloquea orígenes externos, `no-referrer`, `noindex`, Permissions-Policy total, contraseñas guardadas solo como hash SHA-256 y entradas escapadas (anti-XSS).

## Riesgos residuales honestos
- GitHub Pages no permite cabeceras de servidor completas (HSTS sí lo pone GitHub; X-Frame-Options/frame-ancestors y COOP/COEP no se pueden fijar): la protección anti-incrustación es en cliente.
- Ninguna web pública puede impedir que un visitante vea su código fuente ni que su proveedor de internet vea el dominio visitado; no se promete anonimato total ni imposibilidad de rastreo por terceros ajenos a la app.
- Las contraseñas de EST25 en una app estática son una barrera de acceso escolar, no seguridad bancaria: quien tenga el enlace puede inspeccionar el código. Para datos sensibles de menores se requiere backend con cuentas reales (Supabase con RLS) antes de guardar información personal.
- En Supabase, la seguridad real depende de RLS activado en cada tabla y políticas por usuario; debe verificarse en el panel tras cada tabla nueva. La clave publishable es segura solo con RLS correcto.
- Recomendado: 2FA en GitHub y Supabase, contraseñas únicas, revisar accesos de la app de Muse a los repos y rotar cualquier secreto que alguna vez se haya pegado en chat o código.

# Cierre de Caja (Nancyms1012/cierre-caja)

Leer primero HANDOFF.md (contexto completo).

- Sitio estático HTML/CSS/JS (index.html, styles.css, app.js), Cloudflare Pages, rama main, push directo.
- localStorage clave `cierreCaja_v1`. UI en español con voseo, moneda ₡ es-CR.
- Concepto = `<select>` fijo: Alimentación, Transporte, Gasolina/Diesel, Limpieza, Hospedaje, Otros.
- Filtro Desde/Hasta afecta solo la tabla; resumen y exportaciones usan todas las facturas.
- Pendientes: guardado en la nube (Workers KV), envío por correo (Resend), foto de facturas.
- Validar con `bash -lc 'node --check app.js'`. Pedir recarga Ctrl+Shift+R tras publicar.

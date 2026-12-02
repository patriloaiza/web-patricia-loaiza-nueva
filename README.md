# Web Patricia Loaiza — nueva versión

Proyecto independiente en Astro para reconstruir el sitio institucional. El repositorio original no se modifica.

## Arquitectura prevista
- `/`: sitio institucional Astro compilado a HTML/CSS.
- `/blog/`: WordPress + Blocksy, separado del despliegue Astro.
- `/prediagnostico/`: por ahora el CTA apunta al prediagnóstico externo oficial `https://test.creaymonetiza.online/diagnostico_p1-page`. No crear una ruta local hasta definir integración.
- Publicación futura: GitHub Actions + SFTP selectivo, excluyendo siempre `/blog/`, `.htaccess`, archivos de WordPress y cualquier carpeta ajena al build.

## Desarrollo
```bash
npm install
npm run dev
npm run build
npm run preview
```

## Recursos visuales oficiales incorporados
Los archivos aprobados por Patricia están copiados localmente en `public/images/` y no dependen de enlaces externos:
- `patricia-loaiza.webp` — fotografía profesional original.
- `logo-patricia-loaiza-horizontal.webp` — logo horizontal oficial.
- `isotipo-patricia-loaiza.webp` — isotipo PL oficial.

Se conservaron los archivos originales sin modificar el rostro ni redibujar los logos. Se verificó que sus hashes SHA-256 coinciden con los tres adjuntos proporcionados.

## Contenido: criterios de uso
- Se tomó como base el documento de identidad y negocio, la guía de voz y los componentes actuales del repositorio original.
- Se usa la arquitectura vigente de cinco pilares y cinco fases descrita en el contexto de trabajo más reciente.
- El Pilar 4 se presenta como jornada de ocho horas. El Pilar 5 se presenta con plazo de una semana.
- Se evita publicar precios porque las fuentes del repositorio contienen referencias comerciales históricas que no coinciden entre sí.
- No se publican cifras biográficas como “más de 30 años” ni hitos con fechas hasta validación documental.
- Se menciona Administración de Empresas; validar universidad, título exacto y año antes de publicar credenciales detalladas.
- La certificación BMS figura como en proceso en el repositorio. No presentarla como certificación completada.
- No se presenta Universidad Online como producto propio.
- La metodología BMS se atribuye a sus autores y no se presenta como creación de Patricia.

## Contacto confirmado por la propietaria
- WhatsApp: `https://api.whatsapp.com/send/?phone=573003043250&text=Patricia+deseo+m%C3%A1s+informaci%C3%B3n+sobre+tu+servicio+de+consultor%C3%ADa.&type=phone_number&app_absent=0`
- Correo: `hola@soypatricialoaiza.com`
\n## Antes de producción
1. Revisar visualmente la fotografía y los logos oficiales en escritorio y móvil. (Pendiente de navegador/renderizado.)
2. Validar biografía, credenciales, años, enlaces de insignias y trayectoria.
3. Confirmar nombres, alcance, entregables y tiempos definitivos de cada pilar.
4. Validar el enlace y el flujo del prediagnóstico.
5. Revisar metadatos Open Graph/Twitter, sitemap.xml, robots.txt y datos estructurados iniciales incluidos en esta versión; añadir favicon oficial.
6. Ejecutar pruebas funcionales, responsive, accesibilidad y SEO.
7. Configurar despliegue en entorno de prueba; nunca borrar `/blog/` ni `.htaccess`.
8. No conectar el dominio principal hasta aprobar pruebas.

Este proyecto no contiene credenciales, datos de WordPress ni secretos de despliegue. El workflow de publicación no está habilitado.

## Estado de QA técnico (2 de diciembre de 2026)
- Revisados manualmente los archivos de las seis páginas, layout, CSS, sitemap, robots y workflow.
- Confirmadas las rutas locales de las tres imágenes y su inclusión en el proyecto.
- Añadido enlace para saltar al contenido y estilos de foco visibles.
- Se corrigió el workflow de GitHub Actions: no usa `npm ci` porque este proyecto todavía no incluye `package-lock.json`; instala dependencias con `npm install`.
- `npm install --no-audit --no-fund` agotó el tiempo disponible en este entorno. Por tanto, `npm run build` y la vista renderizada no se han podido validar aquí. El workflow permite hacer esa validación en GitHub Actions.
- No se desplegó el sitio ni se modificó Hostinger, DNS, WordPress o el repositorio original.

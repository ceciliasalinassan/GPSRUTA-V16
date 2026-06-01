GPSRUTA INDEXEDDB ESCALABLE: sitio estático sin npm/build. Usa IndexedDB para soportar muchas facturas. Subir index.html a Vercel/Netlify.

Agregado dashboard futurista premium, Radar IA, Top 10, paneles premium y animaciones.


MEJORAS ADJUNTOS PDF:
- Los PDF se guardan en IndexedDB en store independiente "attachments".
- El respaldo JSON ahora incluye facturas y PDFs adjuntos.
- Al marcar factura como pagada, se elimina automáticamente el PDF adjunto para liberar espacio.
- Al gestionar por WhatsApp, el sistema pregunta si quieres eliminar el PDF adjunto.
- Recomendación: PDF máximo 4 MB por factura.

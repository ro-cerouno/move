# MOVE — Your Lifestyle Club

Aplicación web estática (PWA) sin cuentas ni servidor de datos. Incluye 15 estudios que el usuario confirmó en TP4 y opciones adicionales de box/gym con su estado de verificación. Los horarios no comprobados se indican como pendientes. Los enlaces de mapa/fotos abren Google Maps; no se incluyen fotografías de terceros. Puedes añadir tus propias fotos y reseñas.

## Publicar gratis en GitHub Pages

1. Entra en https://github.com/new y crea un repositorio público nuevo llamado `move` (no es necesario añadir README). El repositorio es público: no subas respaldos personales.
2. Descomprime el ZIP. Sube **los archivos de esta carpeta** directamente a la raíz del repositorio usando Add file > Upload files. Deben quedar `index.html`, `manifest.webmanifest`, `sw.js`, `icon-192.png` e `icon-512.png` en el mismo nivel. Puedes incluir este README.
3. En Settings > Pages, elige Deploy from a branch, rama `main` y carpeta `/ (root)`, luego Save.
4. Cuando GitHub muestre la URL publicada en Settings > Pages, ábrela en Safari. Activa HTTPS si fuera necesario.
5. En Safari del iPhone, toca Compartir > Agregar a pantalla de inicio. Si aparece Abrir como app web, actívalo. Pulsa Agregar.

## Uso

- Agenda: toca un día y edita estudio, disciplina, hora y notas. Los sábados son de gym, los domingos no son editables y Commando está limitado a dos citas mensuales. Los lunes y jueves, verifica que la clase finalice antes de las 17:00. En Progreso revisa una sesión de box por semana, incluso después de editar.
- El modo cercano estima zonas de Portales; no calcula distancias exactas. Los cambios personales persisten al alternar modos.
- Estudios: filtra, consulta fichas, agenda y mapas. Puedes confirmar accesos, guardar fotos personales y valorar instalaciones, instructor y ambiente.
- Progreso: marca asistencia y consulta el uso de Commando.
- Exportar a Calendario genera un archivo ICS con eventos tentativos cuando no has confirmado una reserva. Si no hay hora se marca como evento de día completo para señalar que falta reservar.
- Ajustes: tema claro/oscuro y respaldo JSON de tus datos. El navegador puede borrar almacenamiento local; guarda respaldos periódicos. No existe sincronización con TotalPass ni reserva automática.

La app usa caché mediante service worker en un servidor HTTPS. Las fichas externas requieren internet. Los datos no se envían a un servidor. El código no incluye credenciales ni domicilio exacto. La instalación y funcionamiento offline real requieren probar el sitio una vez publicado.
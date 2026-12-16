# mys-shorts · cola de publicación de MARKINGYOURSTYLE

Repo **público** que solo hace de buzón entre el sistema (repo privado `mys-video-kit`) y YouTube.

- `cola/AAAA-MM-DD.json` + `cola/AAAA-MM-DD.mp4`: el Short de ese día, ya revisado (QA técnico + de contenido).
- Cada día a las **09:00 (Madrid)** el flujo de Zapier "MYS · Publicar Short 09:00" lee el de hoy y, si `estado` es
  `listo` y `qa.ok` es `true`, lo sube a YouTube en público.
- Al confirmar el ID en YouTube, el sistema marca `estado: publicado` y borra el MP4 (se queda el JSON como registro).
- `videos/`: vídeos antiguos hechos a mano.

No subir aquí nada privado: todo lo de esta carpeta es visible para cualquiera.

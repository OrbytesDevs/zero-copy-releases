# ZeroCopy

Transferencia de archivos rápida y recuperable para Windows.

ZeroCopy copia carpetas completas con un motor propio: planifica antes de
escribir, mantiene un journal en SQLite y puede reanudar un trabajo interrumpido
sin volver a copiar lo que ya estaba confirmado.

## Descargar

La última versión estable está en
[Releases](https://github.com/OrbytesDevs/zero-copy-releases/releases/latest).
Las versiones beta aparecen marcadas como *pre-release* en la misma página.

Cada release publica `SHA256SUMS.txt` con el hash de los binarios.

## Qué hace

- Copia recursiva de carpetas con planificación previa.
- E/S superpuesta sobre IOCP y `FILE_FLAG_NO_BUFFERING` para archivos grandes.
- Escritura a un temporal y publicación por renombrado atómico.
- Reanudación por archivo desde el último byte confirmado.
- Verificación opcional con SHA-256.
- Políticas de conflicto: reemplazar, omitir, conservar ambos.
- Conservación de fechas y atributos.

## Requisitos

- Windows 10 1809 o posterior, x64.
- No requiere .NET ni instalar SQLite: usa `winsqlite3.dll`, incluida en Windows.

## Estado

Beta. Puede contener errores. Mantén copias de seguridad de los archivos que
manipules con la aplicación.

## Licencia

Software propietario. Los binarios se distribuyen bajo los términos de
[LICENSE](LICENSE). El código fuente no se distribuye ni se concede licencia
sobre él.

## Seguridad

Para reportar un problema de integridad o pérdida de datos, usa el aviso privado
del repositorio de desarrollo; no abras un issue público con detalles
explotables.

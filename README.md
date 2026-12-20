# SkipKey — descargas para Linux y Windows

Este repositorio contiene **solo los binarios oficiales** de SkipKey para Linux y Windows.
El código fuente de SkipKey es privado y no se publica aquí.

- **Android:** descarga desde Google Play: <https://play.google.com/store/apps/details?id=com.ivanuxs.skipkey>
- **Linux:** paquete `.deb` (Ubuntu y derivados) o `AppImage`.
- **Windows:** instalador para Windows 10 y 11.

Descarga siempre desde la sección **[Releases](../../releases/latest)** de este repositorio.
Cada versión publicada incluye los archivos `.deb`, `.AppImage` y `.exe` correspondientes.

## ¿Qué archivo descargar?

| Archivo | Sistema | Qué es |
|---|---|---|
| `skipkey_1.5.14_amd64.deb` | Linux (Ubuntu, Debian y derivadas) | Instalador recomendado para Linux; instala SkipKey y crea los accesos directos. |
| `skipkey-1.5.14-x86_64.AppImage` | Linux genérico (x86_64) | Versión portátil: dale permiso de ejecución (`chmod +x`) y ábrela directamente, sin instalar. |
| `SkipKey_Instalador_1.5.14.exe` | Windows 10 y 11 | Instalador para Windows; no requiere permisos de administrador. |
| `SHA256SUMS` | — | Sumas de comprobación para verificar los archivos descargados. |

En resumen: **Ubuntu/Debian → `.deb`**, **otra distro Linux → `.AppImage`**, **Windows → `.exe`**.

> **Aviso sobre los `Source code`:** los `Source code (zip)` y `Source code (tar.gz)` los genera GitHub automáticamente para cada tag. Contienen únicamente este `README.md`, **no la aplicación ni el código fuente de SkipKey**. Para descargar SkipKey usa los archivos de la tabla.

## Verificar una descarga

Compara el `sha256` del archivo con el que aparece en las notas de la versión:

```bash
sha256sum skipkey_1.5.14_amd64.deb
```

Los archivos se publican sin firmar; Windows puede mostrar un aviso al ejecutar el instalador.

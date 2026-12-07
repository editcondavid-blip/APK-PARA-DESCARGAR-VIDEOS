#DESCARGADOR DE VIDEOS DE YOUTUBE
Apk desarrollado por un pequeño usuario @editcondavid 
# YouTube Downloader

Aplicación sencilla desarrollada en Python y Flet para descargar videos individuales de YouTube desde un enlace directo, con seguimiento de progreso en tiempo real y guardado automático en la carpeta de descargas.

## Características
- **Descarga de videos individuales:** Descarga un solo video por enlace (`noplaylist: True`) eligiendo la mejor calidad disponible (`best/bv*+ba/b`).
- **Progreso en tiempo real:** Muestra el porcentaje de descarga, el estado del proceso y una barra de progreso sin congelar la interfaz.
- **Guardado automático en Descargas:** Detecta `/storage/emulated/0/Download` en Android y usa `~/Downloads` en otros sistemas.
- **Interfaz limpia en modo oscuro:** Campo de enlace, botón de descarga y mensajes claros de estado o error.

## Tecnologías utilizadas
- **Lenguaje:** Python 3
- **Interfaz:** Flet
- **Descarga de videos:** `yt-dlp`
- **Concurrencia:** `threading` y `os` (librería estándar de Python)

## Capturas de pantalla
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/e73d757e-2704-4518-bcc6-06963af6f817" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/0dd33656-355b-487e-b842-a532caa00e68" />


## Cómo ejecutarlo o compilarlo
1. Clona este repositorio:
   ```bash
   git clone [https://github.com/TU-USUARIO/TU-REPOSITORIO.git](https://github.com/TU-USUARIO/TU-REPOSITORIO.git)
   cd TU-REPOSITORIO

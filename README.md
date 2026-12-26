# Nexora Search

**Instant search for everything on your Windows PC. Written in Rust.**

Press **Alt+J**, start typing, and your apps, games, folders and files show up as you type.

### [Download for Windows 10 and 11](https://github.com/JaviM01/nexora-search/releases/latest/download/nexora-search-setup.exe)

[Leer en español](#español)

![Nexora Search installer](installer.png)

> Available in English and Spanish. It follows your Windows language automatically. Until version 0.4.1 it was called Buscador; if you have it, updating keeps your shortcut and history.

## Features

- **Finds everything by name:** apps, games (Steam, Epic, Riot), folders and files, on internal drives and on USB sticks, including exFAT and FAT32.
- **Forgiving:** words in any order, ignoring case and accents. They can match the file name or its folders.
- **Filters:** type `.pdf` to see only PDFs, or `beach .jpg .png` for several types.
- **Learns:** what you open most often moves up the list.
- **Always up to date:** new, renamed and deleted files are picked up in about a second.
- **Private:** no telemetry. Your index and history stay on your PC. It only goes online when you click the update button.

It searches names, not the text inside files, and it doesn't index network drives.

## Resource usage

Measured on a Ryzen 5 5600X with about 3 million files and folders, version 0.3.1:

| | |
|---|---|
| RAM while idle | about 2 MB in total (0.6 MB service + 1.4 MB search bar) |
| RAM while searching | about 115 MB, handed back to Windows about 10 seconds later |
| CPU while idle | 0% (no CPU time measured over 30 seconds) |
| Time per search | 10–40 ms |
| First index of the whole drive | about 11 seconds, only once |
| Installed size | 7 MB, plus the index (about 40 bytes per file) |

RAM figures are physical memory in use. Task Manager's "Commit size" column stays at around 115 MB, because that memory is reserved but not occupying RAM.

## How it works

Nexora Search is written entirely in Rust on top of the native Windows API, with no Electron and no web view. It has two parts:

- **The search bar** runs without administrator rights. It listens for the shortcut, draws the results with Direct2D and opens what you choose.
- **The index service** reads the NTFS file table (MFT) directly instead of walking through every folder, which is why indexing takes seconds. It then follows the drive's change journal (USN) to stay current. USB sticks and drives that aren't NTFS are scanned folder by folder and watched for changes.

They talk over a local pipe. The service checks every result against your Windows permissions, so you only see files you can access.

## Gaming

It won't open on top of a fullscreen game. It uses no drivers, no hooks and no code injection, it doesn't read other programs' memory, and the shortcut uses the standard Windows hotkey function. That keeps the risk with anti-cheat software low, but nobody can guarantee it is zero.

## Shortcuts

| Key | Action |
|---|---|
| Alt+J | Open or close the bar |
| Arrow keys | Move through the results |
| Enter | Open the selected result |
| Ctrl+Enter | Show it in its folder |
| Esc | Close |

To change the shortcut, right-click the icon next to the clock and choose **Change shortcut**.

## Updates

Right-click the icon next to the clock and choose **Check for updates**. Every release is signed (ECDSA P-256), and Nexora Search verifies the signature before installing anything.

## Installing

Works on any version of Windows 10 or 11, 64-bit or 32-bit. Windows may warn about an unknown publisher, because the installer doesn't have a commercial certificate. It asks for administrator permission to install the index service.

This repository hosts the downloads only; the source code is not published here.

---

# Español

**Busca al instante cualquier cosa de tu PC con Windows. Hecho en Rust.**

Pulsa **Alt+J**, escribe, y tus apps, juegos, carpetas y archivos aparecen mientras escribes.

### [Descargar para Windows 10 y 11](https://github.com/JaviM01/nexora-search/releases/latest/download/nexora-search-setup.exe)

![Instalador de Nexora Search](instalador.png)

> En español y en inglés: usa solo el idioma que tengas en Windows. Hasta la versión 0.4.1 se llamaba Buscador; si la tienes, al actualizar conservas tu atajo y tu historial.

## Qué hace

- **Encuentra todo por su nombre:** apps, juegos (Steam, Epic, Riot), carpetas y archivos, en los discos internos y en memorias USB, también exFAT y FAT32.
- **No es quisquilloso:** las palabras van en cualquier orden, sin importar mayúsculas ni acentos. Pueden estar en el nombre o en sus carpetas.
- **Filtra:** escribe `.pdf` para ver solo los PDF, o `playa .jpg .png` para varios tipos.
- **Aprende:** lo que más abres sube de puesto.
- **Siempre al día:** los archivos nuevos, renombrados o borrados se notan en cosa de un segundo.
- **Privado:** sin telemetría. El índice y el historial se quedan en tu PC. Solo se conecta a internet cuando pulsas el botón de actualizar.

Busca nombres, no el texto de dentro de los archivos, y no incluye unidades de red.

## Lo que consume

Medido en un Ryzen 5 5600X con unos 3 millones de archivos y carpetas, versión 0.3.1:

| | |
|---|---|
| RAM en reposo | unos 2 MB en total (0,6 MB el servicio y 1,4 MB la barra) |
| RAM al buscar | unos 115 MB, que devuelve a Windows unos 10 segundos después |
| CPU en reposo | 0 % (ningún tiempo de CPU medido en 30 segundos) |
| Tiempo por búsqueda | 10–40 ms |
| Primera lectura del disco entero | unos 11 segundos, solo una vez |
| Tamaño instalado | 7 MB, más el índice (unos 40 bytes por archivo) |

Las cifras de RAM son de memoria física en uso. La columna «Tamaño de asignación» del Administrador de tareas se queda en unos 115 MB, porque esa memoria está reservada, pero no ocupa RAM.

## Cómo funciona

Está hecho entero en Rust sobre las funciones propias de Windows, sin Electron ni páginas web por dentro. Tiene dos partes:

- **La barra** funciona sin permisos de administrador. Espera el atajo, dibuja los resultados con Direct2D y abre lo que eliges.
- **El servicio de índice** lee directamente la tabla de archivos de NTFS (MFT) en vez de recorrer todas las carpetas, y por eso tarda segundos. Después sigue el diario de cambios del disco (USN) para estar al día. Las memorias USB y los discos que no son NTFS se recorren carpeta a carpeta y se vigilan.

Se comunican por una tubería local. El servicio comprueba cada resultado con tus permisos de Windows, así que solo ves los archivos a los que tienes acceso.

## Con juegos

No se abre encima de un juego a pantalla completa. No usa drivers ni hooks, no inyecta código, no lee la memoria de otros programas y el atajo usa la función normal de Windows. Eso deja muy bajo el riesgo con los anticheats, pero nadie puede garantizar que sea cero.

## Teclas

| Tecla | Qué hace |
|---|---|
| Alt+J | Abre o cierra la barra |
| Flechas | Moverse por los resultados |
| Enter | Abre lo señalado |
| Ctrl+Enter | Lo enseña en su carpeta |
| Esc | Cierra |

Para cambiar el atajo, haz clic derecho en el icono que hay junto al reloj y elige **Cambiar atajo**.

## Actualizar

Clic derecho en el icono que hay junto al reloj y **Buscar actualización**. Cada versión va firmada (ECDSA P-256) y Nexora Search comprueba la firma antes de instalar nada.

## Al instalarlo

Funciona en cualquier Windows 10 u 11, de 64 o de 32 bits. Windows puede avisar de que el editor es desconocido, porque el instalador no lleva un certificado comercial. Pide permiso de administrador para instalar el servicio de índice.

En este repositorio solo están las descargas; el código no está publicado aquí.

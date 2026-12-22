<div align="center">

<img src="docs/assets/banner.svg" alt="Pixy2 + Arduino" width="100%">

### Librería, programa y guía para usar la cámara Pixy2 con Arduino (enero 2023)

![Estado](https://img.shields.io/badge/estado-archivado_ene_2023-6e7781?style=for-the-badge)
![Arduino](https://img.shields.io/badge/Arduino-UNO-00979D?style=for-the-badge&logo=arduino&logoColor=white)
![Pixy2](https://img.shields.io/badge/c%C3%A1mara-Pixy2-f97316?style=for-the-badge)
![Windows](https://img.shields.io/badge/PixyMon-Windows-0078D6?style=for-the-badge&logo=windows&logoColor=white)

</div>

---

## 📑 Índice
- [Qué es](#-qué-es)
- [Conexión](#-conexión)
- [Instalación](#-instalación)
- [Cómo funciona](#-cómo-funciona)
- [Estructura](#-estructura)
- [Aprende más](#-aprende-más)
- [Para Claude y otras IAs](#-para-claude-y-otras-ias)
- [Licencia](#-licencia)

## 🎯 Qué es
Recopila lo necesario para que la Pixy2 aprenda colores, piezas y líneas y le mande señales a un Arduino: la librería Pixy2 para Arduino y el programa PixyMon para Windows.

## 🔌 Conexión
Con cables dupont, del puerto **ICSP** del Arduino UNO al puerto **SPI** de la Pixy2, en el orden de las imágenes:

![Conexión ICSP a SPI](https://user-images.githubusercontent.com/64658804/213935594-8d98e04c-bcd9-4432-96d0-863c768d0a26.png)
![Orden de los pines](https://user-images.githubusercontent.com/64658804/213935638-3eab0b8b-f823-43c5-a392-1d4b715552cc.png)

## 🚀 Instalación
1. Instala **PixyMon** (`pixymon_v2_windows-3.0.24.exe`).
2. En el IDE de Arduino: *Programa → Incluir librería → Añadir .ZIP* con `arduino_pixy2-1.0.3.zip`.
3. Versiones más nuevas: <https://pixycam.com/downloads-pixy2/>

## ⚙️ Cómo funciona
```mermaid
flowchart LR
  P[PixyMon en la PC] -- enseña colores y piezas --> C[Pixy2]
  C -- SPI / ICSP --> A[Arduino UNO]
  A -- librería Pixy2 --> S[Señales y acciones]
```
Conecta la Pixy2 y el Arduino al mismo tiempo; con PixyMon le enseñas colores o piezas y, cuando los reconoce, el Arduino recibe los datos.

## 🗂️ Estructura
| Archivo | Qué es |
|---|---|
| `arduino_pixy2-1.0.3.zip` | Librería Pixy2 para Arduino, v1.0.3 (38 KB) |
| `pixymon_v2_windows-3.0.24.exe` | Instalador de PixyMon v2 3.0.24 para Windows (17 MB) |
| `tools/mapa.py` | Genera `MAPA.md` |

## 📚 Aprende más
- [Inicio rápido de Pixy](https://docs.pixycam.com/wiki/doku.php?id=wiki:v1:pixy_regular_quick_start)
- [Conectar Pixy2 a un microcontrolador (Arduino)](https://docs.pixycam.com/wiki/doku.php?id=wiki:v2:hooking_up_pixy_to_a_microcontroller_-28like_an_arduino-29)
- [API de Arduino](https://docs.pixycam.com/wiki/doku.php?id=wiki:v1:arduino_api)
- [Arduino meets Pixy (Medium)](https://medium.com/jungletronics/arduino-meets-pixy-36138c474912)
- **LabVIEW:** [Pixy2LabVIEW](https://github.com/charmedlabs/Pixy2LabVIEW) · [su wiki](https://github.com/charmedlabs/Pixy2LabVIEW/wiki) · [Pixy2 con roboRIO](https://docs.pixycam.com/wiki/doku.php?id=wiki:v2:hooking_up_pixy2_to_roborio)

## 🤖 Para Claude y otras IAs
Lee `MAPA.md` y `CLAUDE.md`. No bajes el `.exe` ni el `.zip` si no hacen falta: clona con `--filter=blob:none --sparse`.

## 📄 Licencia
La librería y PixyMon son de Charmed Labs y se redistribuyen tal cual. Guía © 2023 Carlos Emiliano Escamilla Garibay.

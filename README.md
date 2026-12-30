# 🎵 Fluxo Player

<div align="center">

**Reproductor de música offline-first para Android**  
*Respetuoso con tus archivos, poderoso en funcionalidades*

[![License: GPL v3](https://img.shields.io/badge/License-GPLv3-blue.svg)](https://www.gnu.org/licenses/gpl-3.0)
[![Android](https://img.shields.io/badge/Android-5.0+-brightgreen.svg)](https://www.android.com/)
[![Kotlin](https://img.shields.io/badge/Kotlin-1.9+-purple.svg)](https://kotlinlang.org/)
[![Release](https://img.shields.io/github/v/release/plutarcoperez/Fluxo-Player)](https://github.com/plutarcoperez/Fluxo-Player/releases)

</div>

---

## 📖 Descripción

**Fluxo** es un reproductor de música para Android diseñado bajo la filosofía **offline-first** y **FOSS** (Free and Open Source Software). A diferencia de otros reproductores, Fluxo respeta tus archivos: lee y escribe directamente en tus listas de reproducción `.m3u` sin crear copias ocultas ni depender de servicios en la nube.

Tu música es tuya. Fluxo solo la reproduce.

---

## ✨ Características Principales

### 🎧 Reproducción
- ✅ Reproducción offline de archivos MP3, FLAC, OGG, WAV, M4A y más
- ✅ Soporte completo para **Android Auto**
- ✅ Botón **Flow/Shuffle** con ícono nativo de Android Auto
- ✅ Notificación de reproducción persistente con controles completos
- ✅ Modo aleatorio inteligente

### 📋 Gestión de Playlists
- ✅ **Edición directa de archivos `.m3u`** (sin copias fantasma)
- ✅ Detección automática de playlists en todo el dispositivo
- ✅ Selector nativo de carpetas (SAF) para guardar nuevas playlists
- ✅ Limpieza automática de duplicados legacy
- ✅ Portabilidad real: copia tus `.m3u` a cualquier dispositivo

### 🎨 Interfaz
- ✅ Material Design 3 con tema dinámico
- ✅ Modo oscuro/claro automático
- ✅ Carátulas de álbum extraídas de metadatos ID3
- ✅ Navegación intuitiva y fluida

### 🔧 Funcionalidades
- ✅ Escaneo inteligente de biblioteca con metadatos completos
- ✅ Sistema de **actualizaciones automáticas** desde GitHub Releases
- ✅ Favoritos sincronizados con archivo `.m3u` físico
- ✅ Búsqueda rápida en toda la biblioteca
- ✅ Cola de reproducción dinámica

---

## 📸 Capturas de Pantalla

<div align="center">
<table>
<tr>
<td><img src="screenshots/home.png" width="200" alt="Pantalla principal"/></td>
<td><img src="screenshots/player.png" width="200" alt="Reproductor"/></td>
<td><img src="screenshots/playlists.png" width="200" alt="Playlists"/></td>
<td><img src="screenshots/settings.png" width="200" alt="Ajustes"/></td>
</tr>
</table>
</div>

*Nota: Agrega tus capturas de pantalla en la carpeta `screenshots/` del repositorio*

---

## 📥 Instalación

### Opción 1: Desde GitHub Releases (Recomendada)

1. Ve a la página de [Releases](https://github.com/plutarcoperez/Fluxo-Player-Releases/releases)
2. Descarga el archivo `Fluxo-vX.X.X.apk` más reciente
3. Abre el archivo en tu dispositivo Android
4. Si es la primera vez, acepta "Instalar apps desconocidas"
5. ¡Listo! La app te avisará automáticamente cuando haya nuevas versiones

### Opción 2: Compilar desde el código fuente

```bash
# Clonar el repositorio
git clone https://github.com/plutarcoperez/Fluxo-Player.git

# Abrir en Android Studio
cd Fluxo-Player
# Abrir el proyecto en Android Studio

# Compilar e instalar en tu dispositivo
./gradlew installDebug

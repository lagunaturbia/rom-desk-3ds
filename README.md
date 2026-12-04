# ROM Desk 3DS

A lightweight, portable Windows utility for managing Nintendo 3DS ROM files, written in Go.

ROM Desk 3DS combines ROM decryption, format conversion and Azahar ROM bundle creation in a single graphical application.

## Features

- Decrypt `.3ds`, `.cci` and `.cia` files.
- Convert Nintendo 3DS cartridge images to CIA and vice versa for base games.
- Create `.bcci` ROM bundles containing a base game, updates and DLC.
- Automatic decryption when required during bundle creation.
- Support for user-provided `aes_keys.txt` and `seeddb.bin` files.
- Native Windows graphical interface.
- Portable executable with no installation required.
- Lightweight design.

## Supported formats

| Operation | Input | Output |
|---|---|---|
| Decryption | 3DS, CCI, CIA | Decrypted copy |
| Conversion | 3DS / CCI | CIA |
| Conversion | Base game CIA | 3DS / CCI |
| ROM bundle | Base game + updates / DLC | BCCI |

Updates and DLC must remain in CIA format when used separately.

## Download

Download the latest Windows x64 executable from the [Releases](../../releases) section.

## Usage

1. Launch `ROM-Desk-3DS.exe`.
2. Select the desired operation.
3. Choose the source files and destination.
4. Load your AES keys and seed database if required.
5. Process the files.

ROM bundles are intended for compatible versions of the Azahar emulator, including compatible Libretro-based implementations.

## Requirements

- Windows x64.
- Your own legally obtained Nintendo 3DS files.
- AES keys and title seeds when required.

## Credits

- [Azahar](https://github.com/azahar-emu/azahar) — ROM bundle format.
- [3dsconv](https://github.com/ihaveamac/3dsconv) — public certificates.
- Developed with the assistance of OpenAI Codex.

This is an unofficial utility and is not affiliated with Nintendo or the Azahar Emulator Project.

---

# ROM Desk 3DS — Español

Herramienta portátil y ligera para gestionar archivos de Nintendo 3DS desde Windows, desarrollada en Go.

La aplicación reúne en una única interfaz gráfica las principales operaciones de descifrado, conversión y creación de paquetes de ROMs para Azahar.

## Funcionalidades

- Descifrado de archivos `.3ds`, `.cci` y `.cia`.
- Conversión de juegos base entre los formatos de cartucho y CIA.
- Creación de archivos `.bcci` que contienen el juego base, sus actualizaciones y DLC.
- Descifrado automático cuando sea necesario durante la creación de paquetes.
- Carga de archivos `aes_keys.txt` y `seeddb.bin`.
- Interfaz gráfica nativa de Windows en español.
- Aplicación portátil, sin necesidad de instalación.
- Tamaño reducido.

## Descarga

Descarga el ejecutable para Windows x64 desde la sección [Releases](../../releases).

## Instrucciones

1. Ejecuta `ROM-Desk-3DS.exe`.
2. Selecciona la operación deseada.
3. Selecciona los archivos de origen y el destino.
4. Carga tus claves AES y semillas si son necesarias.
5. Procesa los archivos.

Los paquetes `.bcci` permiten organizar juegos, actualizaciones y DLC en un único archivo, facilitando su uso en versiones compatibles de Azahar.

Utiliza esta herramienta exclusivamente con archivos obtenidos legalmente.

Proyecto desarrollado con la asistencia de OpenAI Codex.

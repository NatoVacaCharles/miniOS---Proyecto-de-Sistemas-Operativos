# Manual de Instalación y Ejecución — miniOS

Guía paso a paso para preparar el entorno, compilar `miniOS` (`x86 32-bit`, C `gnu99` *freestanding* + NASM) y arrancarlo en QEMU sobre **Linux** y **Windows**.

---

## 1. Requisitos Previos

De acuerdo con el `Makefile` del proyecto, se necesitan las siguientes herramientas:

| Herramienta | Uso en miniOS |
| :--- | :--- |
| `gcc` (soporte `-m32` / `gcc-multilib`) | Compilación C *freestanding* de 32 bits (`-m32 -std=gnu99 -ffreestanding -O2 -Wall -Wextra -Werror`) |
| `nasm` | Ensamblado de `boot/boot.asm` en formato `elf32` |
| `ld` (`binutils`) | Enlazado estático `elf_i386` con `linker.ld` hacia `build/kernel.elf` |
| `grub-file` y `grub-mkrescue` (`grub-pc-bin`, `xorriso`, `mtools`) | Verificación de cabecera Multiboot 1 y creación de la imagen `build/minios.iso` |
| `qemu-system-i386` | Emulador x86 de 32 bits para ejecutar la ISO (`-m 128M -no-reboot -no-shutdown`) |
| `make` y `git` | Automatización de compilación y control de versiones |

---

## 2. Instalación en Linux

### 2.1 Ubuntu / Debian

```bash
sudo apt update
sudo apt install -y build-essential gcc-multilib nasm binutils \
    grub-pc-bin grub-common xorriso mtools qemu-system-x86 make git
```

### 2.2 Arch Linux / Manjaro

*(Asegúrate de tener habilitado el repositorio `[multilib]` en `/etc/pacman.conf` si usas soporte 32-bit adicional, aunque `gcc` con `lib32-gcc-libs` soporta `-m32`.)*

```bash
sudo pacman -Syu --needed base-devel lib32-gcc-libs nasm binutils \
    grub libisoburn mtools qemu-system-x86 make git
```

### 2.3 Clonado, compilación y arranque (Linux)

```bash
git clone <URL_DEL_REPOSITORIO> miniOS
cd miniOS

# Limpiar artefactos previos, compilar kernel, validar Multiboot y generar build/minios.iso
make clean && make

# Verificación manual de la cabecera Multiboot 1 (debe devolver código de salida 0)
grub-file --is-x86-multiboot build/kernel.elf

# Iniciar miniOS en QEMU
make run
# Equivalente directo:
qemu-system-i386 -cdrom build/minios.iso -m 128M -no-reboot -no-shutdown
```

---

## 3. Instalación en Windows (vía WSL2 Ubuntu — método recomendado)

`grub-mkrescue`, `ld -m elf_i386` y `gcc -m32` requieren un entorno POSIX ELF; por ello, el método recomendado en Windows 10/11 es compilar dentro de **WSL2 Ubuntu** y ejecutar en QEMU (ya sea desde WSLg o con QEMU nativo para Windows).

### 3.1 Habilitar WSL2 e instalar Ubuntu

Abre **PowerShell como Administrador** y ejecuta:

```powershell
wsl --install -d Ubuntu
```

Reinicia Windows si se solicita, abre **Ubuntu** desde el menú Inicio y crea tu usuario y contraseña de Linux.

### 3.2 Instalar dependencias y compilar dentro de Ubuntu (WSL2)

```bash
sudo apt update
sudo apt install -y build-essential gcc-multilib nasm binutils \
    grub-pc-bin grub-common xorriso mtools qemu-system-x86 make git

git clone <URL_DEL_REPOSITORIO> miniOS
cd miniOS

make clean && make
grub-file --is-x86-multiboot build/kernel.elf
```

### 3.3 Ejecutar miniOS en QEMU desde Windows

- **Opción A — Directamente desde WSL2 (Windows 11 con WSLg):**
  ```bash
  make run
  ```

- **Opción B — Usando QEMU nativo para Windows:**
  1. Descarga e instala QEMU para Windows (incluye `qemu-system-i386.exe`) y agrégalo al `PATH` (por defecto `C:\Program Files\qemu`).
  2. Desde **PowerShell** en la carpeta del repositorio (o usando la ruta WSL `\\wsl$\Ubuntu\home\<tu_usuario>\miniOS`):
     ```powershell
     qemu-system-i386.exe -cdrom build\minios.iso -m 128M -no-reboot -no-shutdown
     ```

---

## 4. Solución Rápida a Errores Comunes

- **`cannot find -lgcc` o error al compilar con `-m32` (`gnu/stubs-32.h: No such file or directory`):**
  Falta el soporte multilib de 32 bits. En Ubuntu/Debian instala `gcc-multilib`; en Arch/Manjaro instala `lib32-gcc-libs`.
- **`grub-mkrescue: error: xorriso not found`:**
  Falta la utilidad para generar imágenes ISO9660. Instala `xorriso` (Ubuntu/Debian) o `libisoburn` (Arch/Manjaro).
- **`grub-mkrescue` genera una ISO vacía o QEMU muestra `No bootable device`:**
  Falta el soporte BIOS de GRUB para x86 (`grub-pc-bin`) o `mtools`. Instala `grub-pc-bin` y `mtools` en Ubuntu/Debian y ejecuta `make clean && make`.
- **`grub-file --is-x86-multiboot build/kernel.elf` falla:**
  Verifica que `boot/boot.asm` se haya ensamblado con `nasm -f elf32` y enlazado con `ld -m elf_i386 -T linker.ld`.

# Guía de Uso — miniOS

Manual práctico para operar la Shell interactiva de `miniOS` en QEMU y entender la salida de cada subsistema.

---

## 1. Flujo de Arranque e Interacción

1. **Carga con GRUB Multiboot 1:** Según [boot/grub/grub.cfg](../boot/grub/grub.cfg), GRUB arranca automáticamente (`timeout=0`) el binario `/boot/kernel.elf` mediante el protocolo Multiboot 1.
2. **Inicialización del kernel:** `kernel_main()` inicializa la terminal VGA (`0xB8000`), el gestor de procesos, el gestor de hilos, memoria, E/S, sistema de archivos en RAM y el teclado PS/2, mostrando los mensajes `[OK]` en pantalla.
3. **Prompt interactivo:** La Shell imprime `Type 'help' to see available commands.` y muestra el prompt:
   ```text
   miniOS> 
   ```

### Teclado Español Latinoamérica y Terminal VGA
El controlador PS/2 ([shell/keyboard.c](../shell/keyboard.c)) traduce *scancodes* a codificación **CP437** para la memoria VGA:
- **Caracteres latinos:** `ñ` / `Ñ`, `°` (`Shift + |`) y vocales acentuadas (`á é í ó ú Á É Í Ó Ú`) usando la tecla muerta de acento agudo (`0x1A`) antes de la vocal, además de diéresis (`ü` / `Ü`) con `Shift` + tecla muerta (`0x1A`).
- **Símbolo `@`:** `AltGr + Q`.
- **Edición y envío:** `Backspace` (`0x0E`) retrocede una columna y borra el carácter en pantalla sin borrar el prompt `miniOS> `; `Enter` (`0x1C`) ejecuta la línea (longitud máxima de entrada: **127 caracteres**).
- **Scroll vertical VGA:** La pantalla es de 80×25 caracteres. Al superar la fila 24, las filas `1..24` se desplazan hacia arriba (`0..23`) y la última fila queda limpia para seguir escribiendo.

---

## 2. Uso Práctico por Subsistema

### 2.1 Comandos Base
- `help`: Lista los 20 comandos disponibles agrupados por subsistema (`[Base]`, `[Process]`, `[Sync]`, `[Memory]`, `[I/O]`, `[FS]`).
- `clear`: Limpia toda la pantalla VGA y coloca el cursor en `(0, 0)`.
- `about`: Muestra arquitectura (`x86 32-bit (GRUB Multiboot 1)`), lenguaje (`C GNU99 freestanding and NASM`) y versión (`1.0.0`).

---

### 2.2 Procesos y Planificación (Simulación Determinista)

El sistema mantiene una tabla estática de hasta **16 procesos** con PIDs únicos crecientes.

1. **Crear procesos y asignar ráfagas (`run`):**
   ```text
   run P1 0 5
   run P2 1 3
   run P3 2 2
   ```
   - `arrival` y `burst` son opcionales (por defecto `arrival=0`, `burst=4`).
   - Salida: `Process created: PID=1 arrival=0 burst=5`.

2. **Listar procesos activos (`ps`):**
   ```text
   ps
   ```
   - Muestra columnas: `PID`, `NAME`, `STATE` (`READY`, `RUNNING`, `BLOCKED`, etc.), `ARR` (llegada), `BURST` (ráfaga), `WAIT` (espera) y `TAT` (*turnaround*).

3. **Simular planificación (`sched`):**
   - **FCFS (por orden de llegada, desempate por PID menor):**
     ```text
     sched fcfs
     ```
     Imprime los intervalos `Execution slices: P1:0-5, P2:5-8, P3:8-10` y la tabla `ps` actualizada (`P1: WAIT=0 TAT=5`, `P2: WAIT=4 TAT=7`, `P3: WAIT=6 TAT=8`).
   - **Round Robin (con `quantum > 0`, por defecto `2`):**
     ```text
     sched rr 2
     ```
     Imprime las tajadas por quantum `Execution slices: P1:0-2, P2:2-4, P3:4-6, P1:6-8, P2:8-9, P1:9-10` y las métricas finales (`P1: WAIT=5 TAT=10`, `P2: WAIT=5 TAT=8`, `P3: WAIT=2 TAT=4`).

4. **Terminar un proceso (`kill`):**
   ```text
   kill 2
   ```
   - Libera el slot del proceso `PID 2` (`Terminated PID 2`) y deja de aparecer en `ps`.

---

### 2.3 Concurrencia y Deadlocks

- `threads`: Ejecuta dos hilos cooperativos (`counter_A` y `counter_B`) por *callbacks* que incrementan un contador compartido protegido por un `KernelMutex`. Salida esperada: `[OK] Threads demo passed (counter=10).`
- `sync`: Valida exclusión mutua y propiedad estricta de `KernelMutex` junto con los límites de un `KernelSemaphore` contador. Salida esperada: `[OK] Synchronization demo passed.`
- `deadlock`: Ejecuta el algoritmo de detección **Work/Finish** sobre matrices de asignación/solicitud en dos casos: uno seguro (sin bloqueo) y uno con espera circular (`P0` y `P1` bloqueados entre sí, `P2` libre). Salida esperada: `[OK] Deadlock detection demo passed (safe + circular).`

---

### 2.4 Memoria Paginada FIFO (Simulación)

El gestor simula **16 páginas virtuales** (`0..15`) respaldadas por solo **4 marcos físicos** (`0..3`).

1. **Consultar estadísticas (`mem`):**
   ```text
   mem
   ```
   Muestra `allocated=X/16 resident=Y free_frames=Z faults=F replacements=R`.

2. **Reservar y acceder a páginas (`alloc`):**
   ```text
   alloc 5
   ```
   - Reserva 5 páginas contiguas (`0..4`) y accede a cada una en orden:
     - Páginas `0..3` ocupan los marcos `0..3` (4 fallos de página, 0 reemplazos).
     - Al acceder a la página `4`, los 4 marcos están ocupados: aplica **FIFO** y desaloja la página `0` del marco `0` (`faults=5`, `replacements=1`).

3. **Ver tabla de páginas (`paging`):**
   ```text
   paging
   ```
   - Lista cada página asignada indicando `present=1` (en marco) o `present=0 frame=-1` (desalojada por FIFO).

4. **Liberar páginas (`free`):**
   ```text
   free 0 5
   ```
   - Libera 5 páginas contiguas desde el índice `0` y devuelve sus marcos a estado libre (`free_frames=4`).

---

### 2.5 Entrada/Salida y Sistema de Archivos en RAM

> **Importante:** Tanto los búferes de E/S (capacidad **128 bytes**) como el sistema de archivos (máx. **8 archivos**, nombre de hasta **23 caracteres**, contenido de hasta **127 bytes**) residen **en memoria RAM y son volátiles**: se pierden al apagar o reiniciar QEMU.

- **E/S lógica (`io`):**
  ```text
  io hola miniOS
  ```
  Alimenta el búfer de entrada, lee la cadena, la escribe en el búfer de salida y la recupera mostrando `IO output (11 bytes): hola miniOS`. Si el búfer acumulado alcanza los 128 bytes, la Shell lo reinicia automáticamente con `io_init()`.

- **Ciclo completo de archivos (`touch`, `write`, `ls`, `cat`, `rm`):**
  ```text
  touch notas.txt
  write notas.txt contenido de prueba
  ls
  cat notas.txt
  rm notas.txt
  ```
  - `touch` crea el archivo vacío (`Created file 'notas.txt'.`).
  - `write` sobrescribe el texto completo permitiendo espacios (`Updated file 'notas.txt'.`).
  - `ls` muestra nombre y tamaño en bytes.
  - `cat` imprime el contenido guardado.
  - `rm` elimina el archivo y libera su slot (`Deleted file 'notas.txt'.`).

---

## 3. Solución Rápida de Errores en Uso

| Mensaje en la Shell | Causa habitual | Cómo resolverlo |
| :--- | :--- | :--- |
| `Unknown command: ...` | Comando mal escrito | Ejecuta `help` para ver los 20 comandos válidos. |
| `Error: command too long.` | Línea de entrada $\ge$ 128 caracteres | Acorta el comando o texto ingresado. |
| `Error: process not found.` | El `PID` ingresado en `kill` no existe o ya terminó | Consulta los PIDs activos con `ps`. |
| `Error: cannot create process (code -2).` | Tabla de procesos llena (máximo 16 activos) | Elimina procesos con `kill <pid>` antes de crear más. |
| `Error: no schedulable processes (use 'run' first).` | Se ejecutó `sched` sin procesos activos | Crea al menos un proceso con `run <nombre> [arr] [burst]`. |
| `Error: quantum must be > 0.` | Se pasó `0` o un valor no numérico a `sched rr` | Usa un entero positivo, p. ej. `sched rr 2`. |
| `Error: insufficient contiguous virtual pages.` | No hay `n` páginas contiguas libres (máx. 16) | Revisa páginas ocupadas con `paging` y libera con `free <inicio> <n>`. |
| `Error: invalid page range or unallocated pages.` | Rango fuera de `0..15` o páginas no asignadas en `free` | Verifica `inicio` y `n` con `paging`. |
| `Error: cannot create file.` | Nombre vacío, $\ge$ 24 chars, duplicado o 8 archivos llenos | Usa `ls` para verificar nombres/espacio y `rm <nombre>` para liberar slots. |
| `Error: cannot write file (missing or too large).` | Archivo no creado o contenido $\ge$ 128 bytes | Crea primero el archivo con `touch <nombre>` y usa texto $\le$ 127 bytes. |
| `Error: file not found.` | Archivo inexistente en `cat` o `rm` | Verifica los nombres existentes con `ls`. |

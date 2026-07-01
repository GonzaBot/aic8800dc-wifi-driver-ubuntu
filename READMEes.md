# Driver Wi-Fi Tenda AX300 (AIC8800DC) — Guía de Reinstalación en Ubuntu

Solucioná el problema del Tenda AX300 (o cualquier adaptador USB Wi-Fi con chipset AIC8800DC) después de que una actualización de kernel lo rompa en Ubuntu.

![Chipset](https://img.shields.io/badge/chipset-AIC8800DC-informational)
![OS](https://img.shields.io/badge/OS-Ubuntu-E95420?logo=ubuntu&logoColor=white)
![Kernel](https://img.shields.io/badge/kernel-6.17%2B-blue)

[🇬🇧 English](README.md) · **🇪🇸 Español** · [🇧🇷 Português (BR)](README.pt-BR.md)

Me pasó cada vez que un `apt upgrade` traía un kernel nuevo en mi máquina Ubuntu OEM: el adaptador desaparecía de la lista de redes sin ningún error visible en ningún lado. Este repo documenta la solución completa para no tener que resolverlo de cero otra vez. El chipset AIC8800DC también aparece en varios adaptadores Wi-Fi 6 genéricos vendidos bajo otras marcas, así que esta guía debería servir sin importar qué diga la caja, siempre que `lsusb` reporte un dispositivo AIC8800DC.

## Índice

- [Por Qué Pasa Esto en Cada Actualización del Kernel](#por-qué-pasa-esto-en-cada-actualización-del-kernel)
- [Entorno Probado](#entorno-probado)
- [Repositorios Utilizados](#repositorios-utilizados)
- [Antes de Empezar](#antes-de-empezar)
- [Paso 0: Verificar el Entorno](#paso-0-verificar-el-entorno)
- [Paso 1: Desinstalar el Driver Anterior](#paso-1-desinstalar-el-driver-anterior)
- [Paso 2: Instalar Dependencias](#paso-2-instalar-dependencias)
- [Paso 3: Descargar Driver y Firmware](#paso-3-descargar-driver-y-firmware)
- [Paso 4: Instalar el Firmware](#paso-4-instalar-el-firmware)
- [Paso 5: Compilar e Instalar el Driver](#paso-5-compilar-e-instalar-el-driver)
- [Paso 6: Cargar los Módulos](#paso-6-cargar-los-módulos)
- [Paso 7: Reconectar y Verificar](#paso-7-reconectar-y-verificar)
- [Paso 8: Configurar Carga Automática](#paso-8-configurar-carga-automática)
- [Solución de Problemas](#solución-de-problemas)
- [Referencia Rápida](#referencia-rápida)
- [Flujo Completo](#flujo-completo)

## Por Qué Pasa Esto en Cada Actualización del Kernel

Todo módulo de kernel de Linux (un archivo `.ko`) se compila contra los headers y las estructuras internas exactas de una build específica del kernel. Ese binario compilado solo funciona para esa build puntual — vive bajo `/lib/modules/<versión-de-kernel>/`, una ruta atada directamente a lo que devuelve `uname -r`.

El driver de AIC8800DC que usamos acá es un módulo "out-of-tree": no forma parte del kernel oficial de Linux, y este repo en particular no trae configuración de DKMS, que es el mecanismo que normalmente recompilaría el módulo automáticamente cada vez que cambia el kernel. Entonces, cuando `apt upgrade` instala un kernel nuevo — aunque sea un cambio de versión chico, como `6.17.0-1025-oem` → `6.17.0-1028-oem` — el sistema arranca con un kernel que no tiene un `aic8800_fdrv.ko` ni un `aic_load_fw.ko` correspondiente bajo su carpeta `/lib/modules/`. Los módulos viejos siguen ahí, pero para una versión de kernel que ya no está corriendo.

**Síntomas que vas a reconocer:**

- El adaptador sigue apareciendo bien en `lsusb`.
- `lsmod | grep aic` no devuelve nada.
- No aparece ninguna interfaz inalámbrica en `ip link show`.
- Las redes que ayer andaban, hoy simplemente no están.

Si te suena conocido, no hace falta que debuguees nada — segui los pasos de abajo para recompilar y reinstalar el driver contra tu kernel actual. Lleva unos diez minutos.

> Una solución permanente para este tipo de problema es DKMS, que recompila módulos out-of-tree automáticamente en cada actualización de kernel. Este repo no incluye un `dkms.conf`, así que por ahora es un proceso manual (pero rápido y repetible). Se aceptan contribuciones que agreguen soporte DKMS.

## Entorno Probado

- **Adaptador:** Tenda AX300 — USB ID `2604:0013`, chipset AIC8800DC
- **SO:** Ubuntu, rama de kernel OEM
- **Kernels verificados:** `6.17.0-1025-oem`, `6.17.0-1028-oem`
- Debería aplicar a cualquier kernel `6.17+`. No verificado en kernels más viejos ni en variantes no-OEM — abrí un issue si probás alguno.

## Repositorios Utilizados

- **Driver** (con fixes para kernel 6.17+): [BLUEMOON233/AIC8800-Linux-Driver](https://github.com/BLUEMOON233/AIC8800-Linux-Driver)
- **Firmware** (repo completo, incluye la variante DC): [radxa-pkg/aic8800](https://github.com/radxa-pkg/aic8800)

## Antes de Empezar

A lo largo de esta guía vas a ver mucho la expresión `$(uname -r)`. **Eso no es un placeholder que tengas que reemplazar a mano.** Es sintaxis de bash: cuando ejecutás el comando, el shell corre `uname -r` (que devuelve la versión de kernel activa, por ejemplo `6.17.0-1028-oem`) y reemplaza esa parte por el resultado. Lo copiás y pegás tal cual.

Si por error escribís algo como `TU_KERNEL` en su lugar, el comando va a operar sobre un directorio que no existe y no va a hacer nada útil, generalmente sin tirar ningún error visible.

## Paso 0: Verificar el Entorno

Antes de tocar nada, confirmá que el adaptador está conectado y en qué kernel estás parado.

```bash
# Ver versión de kernel activa
uname -r

# Confirmar que el adaptador es reconocido por el sistema
lsusb | grep Tenda
# Esperado: Bus 001 Device XXX: ID 2604:0013 Tenda AIC8800DC
```

Si el `lsusb` no muestra nada, probá otro puerto USB antes de seguir.

## Paso 1: Desinstalar el Driver Anterior

Antes de instalar cualquier cosa, eliminá por completo el driver y firmware previos para evitar conflictos. Todos estos comandos requieren `sudo`.

**Descargar los módulos si están cargados:**

```bash
sudo rmmod aic8800_fdrv 2>/dev/null
sudo rmmod aic_load_fw 2>/dev/null
```

**Si fue instalado con el `.deb` oficial de Tenda:**

```bash
sudo dpkg --purge ax300-wifi-adapter-linux-driver
```

**Si fue instalado con `make install` (el método de esta guía):**

```bash
sudo rm -rf /lib/modules/$(uname -r)/kernel/drivers/net/wireless/aic8800
sudo depmod -a
```

**Eliminar firmware viejo** — versiones mezcladas pueden congelar el sistema, no te saltees este paso:

```bash
sudo rm -rf /lib/firmware/aic8800DC
sudo rm -rf /lib/firmware/aic8800D80
```

## Paso 2: Instalar Dependencias

```bash
sudo apt update
sudo apt install git make gcc build-essential linux-headers-$(uname -r)
```

Verificá que los headers quedaron instalados:

```bash
ls /lib/modules/$(uname -r)/build
# Si el directorio existe y lista archivos fuente del kernel, los headers están bien instalados
```

## Paso 3: Descargar Driver y Firmware

Si ya tenés clones anteriores dando vueltas, conviene borrarlos primero:

```bash
cd ~
sudo rm -rf ~/AIC8800-Linux-Driver ~/aic8800
```

Después cloná los dos repos:

```bash
# Driver (con fixes para kernel 6.17+)
git clone https://github.com/BLUEMOON233/AIC8800-Linux-Driver.git

# Firmware (repo completo, incluye la variante DC)
git clone https://github.com/radxa-pkg/aic8800.git
```

## Paso 4: Instalar el Firmware

```bash
sudo mkdir -p /lib/firmware/aic8800DC
sudo cp ~/aic8800/src/USB/driver_fw/fw/aic8800DC/* /lib/firmware/aic8800DC/
```

Verificá que copiaron:

```bash
ls /lib/firmware/aic8800DC/
# Debe listar varios .bin y .txt, incluyendo fmacfw_patch_8800dc_u02.bin
```

## Paso 5: Compilar e Instalar el Driver

Este es el paso crítico. **Hay que entrar al subdirectorio `drivers/aic8800` y compilar desde ahí.** El Makefile con el target `install` está ahí adentro, no en la raíz del repo — si corrés `make install` desde `~/AIC8800-Linux-Driver` te va a tirar `No rule to make target 'install'`.

```bash
# Entrar al repo y correr el setup
cd ~/AIC8800-Linux-Driver
sudo bash install_setup.sh
# Usá bash y no sh — sh en Ubuntu es dash y tira warnings de sintaxis.
# Nota: este script instala firmware para aic8800D80 y las reglas udev.
# El firmware del chip DC ya lo instalaste vos en el Paso 4.

# Entrar al subdirectorio donde está el Makefile real
cd drivers/aic8800

# Compilar — vas a ver muchos warnings, eso es normal.
# Lo único que importa es que ninguno diga "Error".
make

# Recién ahora instalar
sudo make install
# Esto copia los .ko a /lib/modules/$(uname -r)/kernel/drivers/net/wireless/aic8800/
# y corre depmod -a automáticamente.
```

Una compilación exitosa termina con estas dos líneas (sin la palabra "Error" en ningún lado del log):

```
LD [M]  aic_load_fw/aic_load_fw.ko
LD [M]  aic8800_fdrv/aic8800_fdrv.ko
```

Mirá [Warnings Durante el make](#warnings-durante-el-make) más abajo para la lista completa de warnings que son seguros de ignorar.

## Paso 6: Cargar los Módulos

```bash
sudo modprobe cfg80211
sudo modprobe aic_load_fw
sudo modprobe aic8800_fdrv
```

Verificá que cargaron:

```bash
lsmod | grep aic
```

Salida esperada:

```
aic8800_fdrv    696320  0
aic_load_fw      94208  1 aic8800_fdrv
cfg80211       1462272  1 aic8800_fdrv
```

## Paso 7: Reconectar y Verificar

Desconectá el adaptador USB físicamente y volvelo a enchufar. Esto fuerza al kernel a re-enumerar el dispositivo con el driver nuevo.

```bash
# Ver logs del kernel al reconectar
dmesg | tail -30
```

Buscá líneas parecidas a estas, que confirman que la conexión funcionó:

```
rwnx_send_sm_connect_req ... connect to <tu_red>
rwnx_rx_sm_connect_ind ind->status_code:0
cfg80211_connect_result pass
```

```bash
# Ver que apareció la interfaz inalámbrica (normalmente wlxXXXXXXXXXXXX o wlan0)
ip link show | grep wl

# Probar conectividad real
ping -c 3 google.com
```

## Paso 8: Configurar Carga Automática

```bash
# Agregar los módulos a /etc/modules para que carguen solos
echo "aic_load_fw" | sudo tee -a /etc/modules
echo "aic8800_fdrv" | sudo tee -a /etc/modules

# Verificar que quedaron
cat /etc/modules | grep aic
```

Llegado a este punto el adaptador funciona completo y sobrevive a un reinicio — hasta la próxima actualización de kernel, cuando vas a tener que repetir esta guía.

## Solución de Problemas

### El Adaptador No Aparece en lsusb

- Probá otro puerto USB.
- Verificá que el adaptador tiene la luz LED encendida.

### Error: firmware file failed to open

```
rwnx_load_firmware: fmacfw_patch_8800dc_u02.bin file failed to open
```

El firmware no está en el lugar que el driver espera. Repetí el [Paso 4](#paso-4-instalar-el-firmware).

### make: No rule to make target 'install'

Estás en el directorio equivocado. El Makefile con `install` está en `drivers/aic8800/`, no en la raíz del repo:

```bash
cd ~/AIC8800-Linux-Driver/drivers/aic8800
make
sudo make install
```

### install_setup.sh Tira "[: unexpected operator"

Lo estás corriendo con `sh` (que en Ubuntu es `dash`). Usá `bash`:

```bash
sudo bash install_setup.sh
```

El script igual termina aunque tire ese warning con `sh`, pero conviene evitarlo.

### Permission Denied en rm, depmod o mkdir

Te olvidaste el `sudo`. Todos los comandos que tocan `/lib/`, `/etc/` o `/usr/` lo requieren.

### dpkg -r No Hace Nada y Tira "only the config files are on the system"

El paquete ya fue removido pero quedaron archivos de configuración residuales. Usá `--purge` en lugar de `-r`:

```bash
sudo dpkg --purge ax300-wifi-adapter-linux-driver
```

### Error de Compilación por Headers Faltantes

```bash
sudo apt install linux-headers-$(uname -r)
ls /lib/modules/$(uname -r)/build   # verificar que ahora existe
```

### El Adaptador Aparece Pero No Conecta al Wi-Fi

```bash
sudo rfkill unblock wifi
rfkill list   # verificar que wifi no está bloqueado
```

### Los Módulos No Cargan al Reiniciar

```bash
cat /etc/modules | grep aic   # verificar que están listados
sudo modprobe aic_load_fw
sudo modprobe aic8800_fdrv
```

### Warnings Durante el make

Si ves cosas como:

- `no previous prototype for ...`
- `this statement may fall through`
- `sprintf argument 3 overlaps destination object` (sobre `aic_fw_path`)
- `the compiler differs from the one used to build the kernel`
- `call to '__write_overflow_field' declared with attribute warning` (de `fortify-string.h`)
- `Skipping BTF generation ... due to unavailability of vmlinux`
- `jobserver unavailable: using -j1`

Todo eso es **normal y esperable** en kernels 6.17+. Lo único que importa es que la compilación termine con `LD [M] aic8800_fdrv/aic8800_fdrv.ko` y `LD [M] aic_load_fw/aic_load_fw.ko`, y que la palabra "Error" no aparezca en ningún lado del log.

### Opcional: Limpiar los Repos Descargados

Una vez que todo funciona, podés borrar el código fuente clonado:

```bash
rm -rf ~/AIC8800-Linux-Driver ~/aic8800
```

Tené en cuenta que vas a tener que volver a clonarlos la próxima vez que una actualización de kernel rompa el driver, a menos que guardes una copia local en otro lado.

## Referencia Rápida

```bash
uname -r                          # Versión de kernel activa
lsusb | grep Tenda                # Ver que el adaptador USB es reconocido
lsmod | grep aic                  # Ver que los módulos del driver cargaron
dmesg | tail -30                  # Ver logs de conexión
ip link show | grep wl            # Ver que existe la interfaz Wi-Fi
sudo rfkill unblock wifi          # Desbloquear Wi-Fi si está bloqueado por soft
```

## Flujo Completo

```bash
# 0. Verificar
uname -r
lsusb | grep Tenda

# 1. Desinstalar el driver viejo
sudo rmmod aic8800_fdrv 2>/dev/null
sudo rmmod aic_load_fw 2>/dev/null
sudo rm -rf /lib/modules/$(uname -r)/kernel/drivers/net/wireless/aic8800
sudo rm -rf /lib/firmware/aic8800DC /lib/firmware/aic8800D80
sudo depmod -a

# 2. Dependencias
sudo apt update
sudo apt install git make gcc build-essential linux-headers-$(uname -r)

# 3. Clonar
cd ~
sudo rm -rf ~/AIC8800-Linux-Driver ~/aic8800
git clone https://github.com/BLUEMOON233/AIC8800-Linux-Driver.git
git clone https://github.com/radxa-pkg/aic8800.git

# 4. Firmware
sudo mkdir -p /lib/firmware/aic8800DC
sudo cp ~/aic8800/src/USB/driver_fw/fw/aic8800DC/* /lib/firmware/aic8800DC/

# 5. Compilar e instalar
cd ~/AIC8800-Linux-Driver
sudo bash install_setup.sh
cd drivers/aic8800
make
sudo make install

# 6. Cargar módulos
sudo modprobe cfg80211
sudo modprobe aic_load_fw
sudo modprobe aic8800_fdrv
lsmod | grep aic

# 7. Reconectar el USB físicamente y verificar
dmesg | tail -30
ip link show | grep wl
ping -c 3 google.com

# 8. Autoarranque
echo "aic_load_fw" | sudo tee -a /etc/modules
echo "aic8800_fdrv" | sudo tee -a /etc/modules
```

---

Esta guía no tiene licencia asignada — usala, adaptala y redistribuila libremente. Si una versión de Ubuntu u otra rama de kernel se comporta distinto, abrí un issue o un pull request.

Mantenido por [GonzaBot](https://github.com/GonzaBot).
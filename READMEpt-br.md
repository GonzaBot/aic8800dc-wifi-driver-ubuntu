# Driver Wi-Fi Tenda AX300 (AIC8800DC) — Guia de Reinstalação no Ubuntu

Resolva o problema do Tenda AX300 (ou qualquer adaptador USB Wi-Fi com chipset AIC8800DC) depois que uma atualização de kernel quebra ele no Ubuntu.

![Chipset](https://img.shields.io/badge/chipset-AIC8800DC-informational)
![OS](https://img.shields.io/badge/OS-Ubuntu-E95420?logo=ubuntu&logoColor=white)
![Kernel](https://img.shields.io/badge/kernel-6.17%2B-blue)

[🇬🇧 English](README.md) · [🇪🇸 Español](README.es.md) · **🇧🇷 Português (BR)**

Isso acontecia toda vez que um `apt upgrade` trazia um kernel novo na minha máquina Ubuntu OEM: o adaptador simplesmente sumia da lista de redes, sem nenhum erro visível em lugar nenhum. Este repositório documenta a solução completa para não precisar resolver tudo de novo do zero. O chipset AIC8800DC também aparece em vários adaptadores Wi-Fi 6 genéricos vendidos com outras marcas, então este guia deve ajudar independente do que está escrito na caixa, desde que o `lsusb` reporte um dispositivo AIC8800DC.

## Sumário

- [Por Que Isso Acontece a Cada Atualização do Kernel](#por-que-isso-acontece-a-cada-atualização-do-kernel)
- [Ambiente Testado](#ambiente-testado)
- [Repositórios Utilizados](#repositórios-utilizados)
- [Antes de Começar](#antes-de-começar)
- [Passo 0: Verificar o Ambiente](#passo-0-verificar-o-ambiente)
- [Passo 1: Remover o Driver Anterior](#passo-1-remover-o-driver-anterior)
- [Passo 2: Instalar Dependências](#passo-2-instalar-dependências)
- [Passo 3: Baixar Driver e Firmware](#passo-3-baixar-driver-e-firmware)
- [Passo 4: Instalar o Firmware](#passo-4-instalar-o-firmware)
- [Passo 5: Compilar e Instalar o Driver](#passo-5-compilar-e-instalar-o-driver)
- [Passo 6: Carregar os Módulos](#passo-6-carregar-os-módulos)
- [Passo 7: Reconectar e Verificar](#passo-7-reconectar-e-verificar)
- [Passo 8: Configurar Carregamento Automático](#passo-8-configurar-carregamento-automático)
- [Solução de Problemas](#solução-de-problemas)
- [Referência Rápida](#referência-rápida)
- [Fluxo Completo](#fluxo-completo)

## Por Que Isso Acontece a Cada Atualização do Kernel

Todo módulo de kernel Linux (um arquivo `.ko`) é compilado contra os headers e as estruturas internas exatas de uma build específica do kernel. Esse binário compilado só funciona para aquela build — ele fica em `/lib/modules/<versão-do-kernel>/`, um caminho diretamente ligado ao que `uname -r` retorna.

O driver do AIC8800DC usado aqui é um módulo "out-of-tree": não faz parte do kernel oficial do Linux, e este repositório em particular não traz configuração de DKMS, que é o mecanismo que normalmente recompilaria o módulo automaticamente a cada mudança de kernel. Então, quando o `apt upgrade` instala um kernel novo — mesmo uma atualização pequena, tipo `6.17.0-1025-oem` → `6.17.0-1028-oem` — o sistema reinicia num kernel que não tem um `aic8800_fdrv.ko` nem um `aic_load_fw.ko` correspondente na pasta `/lib/modules/`. Os módulos antigos continuam lá, só que para uma versão de kernel que não está mais rodando.

**Sintomas que você vai reconhecer:**

- O adaptador continua aparecendo normalmente no `lsusb`.
- `lsmod | grep aic` não retorna nada.
- Nenhuma interface sem fio aparece em `ip link show`.
- As redes que funcionavam ontem simplesmente não estão mais lá hoje.

Se isso soa familiar, não precisa debugar nada — só seguir os passos abaixo para recompilar e reinstalar o driver contra o seu kernel atual. Leva uns dez minutos.

> Uma solução permanente para esse tipo de problema é o DKMS, que recompila módulos out-of-tree automaticamente a cada atualização de kernel. Este repositório não inclui um `dkms.conf`, então por enquanto é um processo manual (mas rápido e repetível). Contribuições adicionando suporte a DKMS são bem-vindas.

## Ambiente Testado

- **Adaptador:** Tenda AX300 — USB ID `2604:0013`, chipset AIC8800DC
- **SO:** Ubuntu, ramo de kernel OEM
- **Kernels verificados:** `6.17.0-1025-oem`, `6.17.0-1028-oem`
- Deve funcionar em qualquer kernel `6.17+`. Não verificado em kernels mais antigos nem em variantes não-OEM — abra uma issue se testar algum.

## Repositórios Utilizados

- **Driver** (com correções para kernel 6.17+): [BLUEMOON233/AIC8800-Linux-Driver](https://github.com/BLUEMOON233/AIC8800-Linux-Driver)
- **Firmware** (repositório completo, inclui a variante DC): [radxa-pkg/aic8800](https://github.com/radxa-pkg/aic8800)

## Antes de Começar

Você vai ver bastante a expressão `$(uname -r)` ao longo deste guia. **Isso não é um placeholder que precisa ser substituído manualmente.** É sintaxe do bash: quando você executa o comando, o shell roda `uname -r` (que retorna a versão de kernel ativa, por exemplo `6.17.0-1028-oem`) e substitui essa parte pelo resultado. Copie e cole exatamente como está.

Se por engano você digitar algo como `SUA_VERSAO_DE_KERNEL` no lugar, o comando vai operar silenciosamente sobre um diretório que não existe e não vai fazer nada útil, geralmente sem mostrar nenhum erro visível.

## Passo 0: Verificar o Ambiente

Antes de mexer em qualquer coisa, confirme que o adaptador está conectado e qual kernel você está rodando.

```bash
# Ver a versão de kernel ativa
uname -r

# Confirmar que o adaptador é reconhecido pelo sistema
lsusb | grep Tenda
# Esperado: Bus 001 Device XXX: ID 2604:0013 Tenda AIC8800DC
```

Se nada aparecer no `lsusb`, tente outra porta USB antes de continuar.

## Passo 1: Remover o Driver Anterior

Antes de instalar qualquer coisa, remova completamente o driver e o firmware anteriores para evitar conflitos. Todos os comandos abaixo precisam de `sudo`.

**Descarregar os módulos, se estiverem carregados:**

```bash
sudo rmmod aic8800_fdrv 2>/dev/null
sudo rmmod aic_load_fw 2>/dev/null
```

**Se foi instalado com o `.deb` oficial da Tenda:**

```bash
sudo dpkg --purge ax300-wifi-adapter-linux-driver
```

**Se foi instalado com `make install` (o método deste guia):**

```bash
sudo rm -rf /lib/modules/$(uname -r)/kernel/drivers/net/wireless/aic8800
sudo depmod -a
```

**Remover firmware antigo** — versões misturadas podem travar o sistema, não pule esta etapa:

```bash
sudo rm -rf /lib/firmware/aic8800DC
sudo rm -rf /lib/firmware/aic8800D80
```

## Passo 2: Instalar Dependências

```bash
sudo apt update
sudo apt install git make gcc build-essential linux-headers-$(uname -r)
```

Verifique se os headers ficaram instalados:

```bash
ls /lib/modules/$(uname -r)/build
# Se o diretório existir e listar arquivos-fonte do kernel, os headers estão OK
```

## Passo 3: Baixar Driver e Firmware

Se você já tem clones antigos por aí, o ideal é apagar eles primeiro:

```bash
cd ~
sudo rm -rf ~/AIC8800-Linux-Driver ~/aic8800
```

Depois clone os dois repositórios:

```bash
# Driver (com correções para kernel 6.17+)
git clone https://github.com/BLUEMOON233/AIC8800-Linux-Driver.git

# Firmware (repositório completo, inclui a variante DC)
git clone https://github.com/radxa-pkg/aic8800.git
```

## Passo 4: Instalar o Firmware

```bash
sudo mkdir -p /lib/firmware/aic8800DC
sudo cp ~/aic8800/src/USB/driver_fw/fw/aic8800DC/* /lib/firmware/aic8800DC/
```

Verifique se os arquivos foram copiados:

```bash
ls /lib/firmware/aic8800DC/
# Deve listar vários .bin e .txt, incluindo o fmacfw_patch_8800dc_u02.bin
```

## Passo 5: Compilar e Instalar o Driver

Esta é a etapa crítica. **É preciso entrar no subdiretório `drivers/aic8800` e compilar a partir dali.** O Makefile com o alvo `install` está dentro dessa pasta, não na raiz do repositório — rodar `make install` a partir de `~/AIC8800-Linux-Driver` vai falhar com `No rule to make target 'install'`.

```bash
# Entrar no repositório e rodar o script de setup
cd ~/AIC8800-Linux-Driver
sudo bash install_setup.sh
# Use bash, não sh — o sh do Ubuntu é o dash e gera avisos de sintaxe.
# Nota: este script instala firmware para o aic8800D80 e as regras udev.
# O firmware do chip DC já foi instalado no Passo 4.

# Entrar no subdiretório com o Makefile real
cd drivers/aic8800

# Compilar — você vai ver bastante warning, isso é esperado.
# A única coisa que importa é que nenhum deles diga "Error".
make

# Só agora instalar
sudo make install
# Isso copia os .ko para /lib/modules/$(uname -r)/kernel/drivers/net/wireless/aic8800/
# e roda o depmod -a automaticamente.
```

Uma compilação bem-sucedida termina com estas duas linhas (sem a palavra "Error" em nenhum lugar do log):

```
LD [M]  aic_load_fw/aic_load_fw.ko
LD [M]  aic8800_fdrv/aic8800_fdrv.ko
```

Veja [Warnings Durante o make](#warnings-durante-o-make) mais abaixo para a lista completa de avisos que são seguros de ignorar.

## Passo 6: Carregar os Módulos

```bash
sudo modprobe cfg80211
sudo modprobe aic_load_fw
sudo modprobe aic8800_fdrv
```

Verifique se carregaram:

```bash
lsmod | grep aic
```

Saída esperada:

```
aic8800_fdrv    696320  0
aic_load_fw      94208  1 aic8800_fdrv
cfg80211       1462272  1 aic8800_fdrv
```

## Passo 7: Reconectar e Verificar

Desconecte o adaptador USB fisicamente e conecte novamente. Isso força o kernel a reenumerar o dispositivo com o driver novo.

```bash
# Ver os logs do kernel após reconectar
dmesg | tail -30
```

Procure linhas parecidas com estas, que confirmam que a conexão funcionou:

```
rwnx_send_sm_connect_req ... connect to <sua_rede>
rwnx_rx_sm_connect_ind ind->status_code:0
cfg80211_connect_result pass
```

```bash
# Ver se a interface sem fio apareceu (geralmente wlxXXXXXXXXXXXX ou wlan0)
ip link show | grep wl

# Testar conectividade de verdade
ping -c 3 google.com
```

## Passo 8: Configurar Carregamento Automático

```bash
# Adicionar os módulos ao /etc/modules para carregarem sozinhos
echo "aic_load_fw" | sudo tee -a /etc/modules
echo "aic8800_fdrv" | sudo tee -a /etc/modules

# Confirmar que foram adicionados
cat /etc/modules | grep aic
```

Neste ponto o adaptador está funcionando por completo e sobrevive a uma reinicialização — até a próxima atualização de kernel, quando você vai precisar repetir este guia.

## Solução de Problemas

### O Adaptador Não Aparece no lsusb

- Tente outra porta USB.
- Verifique se o LED do adaptador está aceso.

### Error: firmware file failed to open

```
rwnx_load_firmware: fmacfw_patch_8800dc_u02.bin file failed to open
```

O firmware não está onde o driver espera. Repita o [Passo 4](#passo-4-instalar-o-firmware).

### make: No rule to make target 'install'

Você está no diretório errado. O Makefile com `install` está em `drivers/aic8800/`, não na raiz do repositório:

```bash
cd ~/AIC8800-Linux-Driver/drivers/aic8800
make
sudo make install
```

### install_setup.sh Retorna "[: unexpected operator"

Você está rodando com `sh` (o `sh` do Ubuntu é o `dash`). Use `bash`:

```bash
sudo bash install_setup.sh
```

O script termina mesmo com esse aviso rodando em `sh`, mas o ideal é evitar isso.

### Permission Denied em rm, depmod ou mkdir

Faltou o `sudo`. Todo comando que mexe em `/lib/`, `/etc/` ou `/usr/` precisa dele.

### dpkg -r Não Faz Nada e Diz "only the config files are on the system"

O pacote já foi removido, mas sobraram arquivos de configuração residuais. Use `--purge` em vez de `-r`:

```bash
sudo dpkg --purge ax300-wifi-adapter-linux-driver
```

### Erro de Compilação por Headers Faltando

```bash
sudo apt install linux-headers-$(uname -r)
ls /lib/modules/$(uname -r)/build   # verificar que agora existe
```

### O Adaptador Aparece Mas Não Conecta ao Wi-Fi

```bash
sudo rfkill unblock wifi
rfkill list   # verificar que o wifi não está bloqueado
```

### Os Módulos Não Carregam ao Reiniciar

```bash
cat /etc/modules | grep aic   # verificar que estão listados
sudo modprobe aic_load_fw
sudo modprobe aic8800_fdrv
```

### Warnings Durante o make

Se você ver coisas como:

- `no previous prototype for ...`
- `this statement may fall through`
- `sprintf argument 3 overlaps destination object` (sobre `aic_fw_path`)
- `the compiler differs from the one used to build the kernel`
- `call to '__write_overflow_field' declared with attribute warning` (do `fortify-string.h`)
- `Skipping BTF generation ... due to unavailability of vmlinux`
- `jobserver unavailable: using -j1`

Tudo isso é **normal e esperado** em kernels 6.17+. A única coisa que importa é que a compilação termine com `LD [M] aic8800_fdrv/aic8800_fdrv.ko` e `LD [M] aic_load_fw/aic_load_fw.ko`, e que a palavra "Error" não apareça em nenhum lugar do log.

### Opcional: Limpar os Repositórios Baixados

Depois que tudo estiver confirmado funcionando, você pode remover o código-fonte clonado:

```bash
rm -rf ~/AIC8800-Linux-Driver ~/aic8800
```

Lembre-se de que vai precisar clonar de novo na próxima vez que uma atualização de kernel quebrar o driver, a menos que guarde uma cópia local em outro lugar.

## Referência Rápida

```bash
uname -r                          # Versão de kernel ativa
lsusb | grep Tenda                # Ver se o adaptador USB é reconhecido
lsmod | grep aic                  # Ver se os módulos do driver carregaram
dmesg | tail -30                  # Ver logs de conexão
ip link show | grep wl            # Ver se a interface Wi-Fi existe
sudo rfkill unblock wifi          # Desbloquear Wi-Fi se estiver bloqueado por software
```

## Fluxo Completo

```bash
# 0. Verificar
uname -r
lsusb | grep Tenda

# 1. Remover o driver antigo
sudo rmmod aic8800_fdrv 2>/dev/null
sudo rmmod aic_load_fw 2>/dev/null
sudo rm -rf /lib/modules/$(uname -r)/kernel/drivers/net/wireless/aic8800
sudo rm -rf /lib/firmware/aic8800DC /lib/firmware/aic8800D80
sudo depmod -a

# 2. Dependências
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

# 6. Carregar módulos
sudo modprobe cfg80211
sudo modprobe aic_load_fw
sudo modprobe aic8800_fdrv
lsmod | grep aic

# 7. Reconectar o USB fisicamente e verificar
dmesg | tail -30
ip link show | grep wl
ping -c 3 google.com

# 8. Carregamento automático
echo "aic_load_fw" | sudo tee -a /etc/modules
echo "aic8800_fdrv" | sudo tee -a /etc/modules
```

---

Este guia não tem licença atribuída — use, adapte e redistribua livremente. Se uma versão diferente do Ubuntu ou outro ramo de kernel se comportar diferente, abra uma issue ou um pull request.

Mantido por [GonzaBot](https://github.com/GonzaBot).
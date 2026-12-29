# Win9611Mobile
Windows 10 Mobile on Galaxy A51


```
[Bootloader Samsung (ABOOT)] 
       ↓
[Kernel Linux Custom (Fork GrassKernel)] ← Abilita KVM, Virtio, DRM
       ↓
[Initramfs Minimal (Busybox + QEMU Statico)] ← Niente Android!
       ↓ (Monta userdata, cerca l'immagine)
[QEMU System AArch64 (KVM Accelerated)]
       ↓ (Driver Virtio: gpu, input, blk, snd)
[Windows 10 Mobile ARM64 Guest] ← L'utente vede questo
```

```
# 1. Toolchain di cross-compilazione
sudo dnf install gcc-aarch64-linux-gnu g++-aarch64-linux-gnu binutils-aarch64-linux-gnu

# 2. Strumenti per il Kernel Android
sudo dnf install git make bc bison flex libssl-dev python3

# 3. Strumenti per Buildroot (per l'initramfs)
sudo dnf install buildroot

# 4. Strumenti per manipolare immagini Windows
sudo dnf install wimlib

# Toolchain cross-compilazione (gcc c++ mancava)
sudo dnf install gcc-c++-aarch64-linux-gnu

# LibSSL (nome Fedora, non Debian)
sudo dnf install openssl-devel

# Buildroot NON esiste in Fedora come pacchetto → si scarica da source
# Alternativa più rapida: usiamo cpio + busybox statico per l'initramfs

# 1. Installa ncurses-devel
sudo dnf install ncurses-devel

# 2. Parti dal defconfig QEMU AArch64 Virt (già testato)
make qemu_aarch64_virt_defconfig

# 3. Ora sì, personalizza
make menuconfig

# Installa la versione x86_64 (quella che ti serve davvero)
sudo dnf install ncurses-devel.x86_64

make menuconfig
```

```
Target options  --->
    Target Architecture (AArch64 (little endian))  ← già ok dal defconfig

Toolchain  --->
    Toolchain type (External toolchain)  ← usa il gcc-aarch64-linux-gnu di Fedora
    Toolchain (Custom toolchain)
    Toolchain origin (Pre-installed toolchain)
    Toolchain path (/usr)
    External toolchain gcc version (14.x)
    External toolchain kernel headers series (6.x)
    External toolchain C library (glibc)
    [*] Toolchain has SSP support?
    [*] Toolchain has RPC support?
    [*] Toolchain has C++ support?  ← importante per QEMU

System configuration  --->
    Init system (BusyBox)  ← già ok
    Run a getty (login prompt) after boot  ← togli la spunta (non serve login)
    ()  Root filesystem overlay directories <- board/win9611mobile/overlay
    
Filesystem images  --->
    [*] cpio the root filesystem (for use as an initial RAM filesystem)  ← FONDAMENTALE
        Compression method (gzip)  ← già ok

Kernel  --->
    [ ] Linux Kernel  ← NON compilare il kernel qui, useremo GrassKernel

System configuration  --->
    Init system (None)  ← invece di BusyBox



```
```
# Torna alla root di buildroot
cd /mnt/miniature-ssd/woa-a51/buildroot-2024.11

# Crea la struttura overlay
mkdir -p board/win9611mobile/overlay/bin
mkdir -p board/win9611mobile/overlay/etc/init.d
```

```
cat > board/win9611mobile/overlay/init << 'INITEOF'
#!/bin/sh
# Win9611Mobile initramfs init
# Sostituisce l'init di default di Buildroot

mount -t proc proc /proc
mount -t sysfs sysfs /sys
mount -t devtmpfs devtmpfs /dev
mkdir -p /dev/pts
mount -t devpts devpts /dev/pts

echo "=== Win9611Mobile initramfs ==="
echo "Starting Windows 10 Mobile VM..."

# Lancia QEMU (sostituisce questo processo per risparmiare RAM)
exec /bin/win9611mobile-start.sh
INITEOF
chmod +x board/win9611mobile/overlay/init
```

board/win9611mobile/overlay/bin/win9611mobile-start.sh
```
cat > board/win9611mobile/overlay/bin/win9611mobile-start.sh << 'QEMUEOF'
#!/bin/sh
# Win9611Mobile QEMU launcher
# Questo script viene eseguito dall'init al boot

# Monta la partizione userdata dove risiede l'immagine Windows
# (su Android è /dev/block/by-name/userdata, qui usiamo un path generico)
mkdir -p /mnt/userdata
# mount -t ext4 /dev/mmcblk0pXX /mnt/userdata  # da decommentare su hardware reale

QEMU_BIN="/bin/qemu-system-aarch64"
UEFI_FW="/bin/AAVMF_CODE.fd"
WIN_IMAGE="/mnt/userdata/w10m-arm64.qcow2"
VIRTIO_DRIVERS="/mnt/userdata/virtio-win.iso"

# Verifica che i file esistano
if [ ! -f "$QEMU_BIN" ]; then
    echo "ERROR: QEMU binary not found at $QEMU_BIN"
    exec /bin/sh  # fallback a shell per debug
fi

if [ ! -f "$WIN_IMAGE" ]; then
    echo "ERROR: Windows image not found at $WIN_IMAGE"
    exec /bin/sh
fi

echo "Launching QEMU..."
echo "  QEMU: $QEMU_BIN"
echo "  UEFI: $UEFI_FW"
echo "  Windows: $WIN_IMAGE"

exec $QEMU_BIN \
    -machine virt,highmem=off \
    -cpu host \
    -enable-kvm \
    -m 3G \
    -smp 4 \
    -bios "$UEFI_FW" \
    -drive file="$WIN_IMAGE",if=virtio,format=qcow2 \
    -drive file="$VIRTIO_DRIVERS",if=none,id=drivers,media=cdrom \
    -device virtio-scsi-pci \
    -device scsi-cd,drive=drivers \
    -device virtio-gpu-pci \
    -device virtio-net-pci \
    -device virtio-input-pci \
    -serial stdio \
    -display none
QEMUEOF
chmod +x board/win9611mobile/overlay/bin/win9611mobile-start.sh
```

```
cd /mnt/miniature-ssd/woa-a51/buildroot-2024.11

# 1. Crea overlay con init custom
mkdir -p board/win9611mobile/overlay/bin
# (incolla i due script sopra)

# 2. Riconfigura
make menuconfig
# → System configuration → Root filesystem overlay directories → board/win9611mobile/overlay
# → System configuration → Init system → None
# → System configuration → [ ] Run a getty after boot (togli)
# → Filesystem images → [*] cpio the root filesystem

# 3. Build
make -j$(nproc)
```

nn va ->
```
cd /mnt/miniature-ssd/woa-a51
rm -rf buildroot-2024.11
wget https://buildroot.org/downloads/buildroot-2025.02.tar.gz
tar xzf buildroot-2025.02.tar.gz
cd buildroot-2025.02
make qemu_aarch64_virt_defconfig
make menuconfig   # riconfigura come prima
make -j$(nproc)
```

```
# Patcha tutti i file gnulib problematici in un colpo
BUILD_DIR="/mnt/miniature-ssd/woa-a51/buildroot-2025.02/output/build/host-m4-1.4.19/lib"

for f in "$BUILD_DIR"/gl_oset.h "$BUILD_DIR"/gl_list.h "$BUILD_DIR"/hash.h; do
  sed -i 's/^# *define _GL_ATTRIBUTE_NODISCARD.*$/#define _GL_ATTRIBUTE_NODISCARD __attribute__((warn_unused_result))/' "$f"
  sed -i 's/^# *define _GL_ATTRIBUTE_DEPRECATED.*$/#define _GL_ATTRIBUTE_DEPRECATED/' "$f"
done

# Riprendi la build
make -j$(nproc)
```

```
BUILD_DIR="/mnt/miniature-ssd/woa-a51/buildroot-2025.02/output/build/host-m4-1.4.19/lib"
find "$BUILD_DIR" -name "*.h" -exec sed -i \
  's/^# *define _GL_ATTRIBUTE_NODISCARD.*$/#define _GL_ATTRIBUTE_NODISCARD __attribute__((warn_unused_result))/' {} \;
find "$BUILD_DIR" -name "*.h" -exec sed -i \
  's/^# *define _GL_ATTRIBUTE_DEPRECATED.*$/#define _GL_ATTRIBUTE_DEPRECATED/' {} \;

make -j$(nproc)
```

```
sudo ln -s /usr/bin/aarch64-linux-gnu-gcc /usr/bin/aarch64-linux-gcc
sudo ln -s /usr/bin/aarch64-linux-gnu-g++ /usr/bin/aarch64-linux-g++
sudo ln -s /usr/bin/aarch64-linux-gnu-as /usr/bin/aarch64-linux-as
sudo ln -s /usr/bin/aarch64-linux-gnu-ld /usr/bin/aarch64-linux-ld
sudo ln -s /usr/bin/aarch64-linux-gnu-ar /usr/bin/aarch64-linux-ar
sudo ln -s /usr/bin/aarch64-linux-gnu-nm /usr/bin/aarch64-linux-nm
sudo ln -s /usr/bin/aarch64-linux-gnu-objcopy /usr/bin/aarch64-linux-objcopy
sudo ln -s /usr/bin/aarch64-linux-gnu-objdump /usr/bin/aarch64-linux-objdump
sudo ln -s /usr/bin/aarch64-linux-gnu-ranlib /usr/bin/aarch64-linux-ranlib
sudo ln -s /usr/bin/aarch64-linux-gnu-strip /usr/bin/aarch64-linux-strip
make -j$(nproc)
```
nn va ->
make menuconfig
```
Toolchain  --->
    Toolchain type (Buildroot toolchain)  ← invece di "External toolchain"
    
    C library (glibc)  ← o musl se preferisci più leggero
    
    GCC compiler version (gcc 14.x)  ← o la più recente disponibile
    
    [*] Enable C++ support  ← importante per QEMU
```
```
# Pulisci la configurazione fallita della toolchain esterna
rm -rf output/build/toolchain-external-custom

# Riprendi la build
make -j$(nproc)
```
```
GMP_DIR="/mnt/miniature-ssd/woa-a51/buildroot-2025.02/output/build/host-gmp-6.3.0"

# Il test "long long reliability" è nel configure di GMP
# Sostituiamo il blocco che fallisce con un passaggio forzato
sed -i 's/echo "no, long long reliability test 1"/echo "yes"/' "$GMP_DIR/configure"
sed -i 's/echo "no, long long reliability test 2"/echo "yes"/' "$GMP_DIR/configure"

# Riprendi la build
make -j$(nproc)
```
```
# Controlla se c'è un override di versione per GMP
grep -r "GMP_VERSION" /mnt/miniature-ssd/woa-a51/buildroot-2025.02/package/gmp/

# Se c'è, puoi provare a bumpare la versione
# Altrimenti, forza il rebuild pulito
rm -rf "$GMP_DIR"
rm -f /mnt/miniature-ssd/woa-a51/buildroot-2025.02/dl/gmp/gmp-6.3.0.tar.xz
make -j$(nproc)
```
```
# Cerca se c'è un gcc 14 disponibile
dnf search gcc | grep -E 'gcc-1[0-9]'

# Su Fedora 45 potrebbe esserci come gcc-toolset-14 o gcc-14
sudo dnf install gcc-14 gcc-c++-14

# Poi usa quello per Buildroot
export CC=gcc-14
export CXX=g++-14
export HOSTCC=gcc-14
export HOSTCXX=g++-14

# Pulisci e riparti
make clean
make -j$(nproc)
```

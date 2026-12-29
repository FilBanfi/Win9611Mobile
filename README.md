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

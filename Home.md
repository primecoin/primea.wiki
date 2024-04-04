Welcome to the Primea Wiki!

Primea is under initial design and testing process.

Currently testing is performed on various motherboards and NixOS.

```
Motherboard                    CPU          OS Qualified           Issues
------------------------------------------------------------------------------------------------------------------------------
Asus H610T D4 CSM              i3-12100T    NixOS 23.05 Gnome      BIOS: Monitor->Fan Speed Monitor->CPU Fan Speed->Ignore
                               i5-12500T    NixOS 23.05 Plasma

Gigabyte GA-H110TN GSM PLUS    Celeron      NixOS 22.11 Gnome      RAM support only up to total 32GB (1x32 or 2x16)
                               G3900                               12V power - user mistake of 19V insertion possible

Aaeon EMB-H81B                 i7-4765T     NixOS 23.05 Plasma     BIOS default has CPU turbo disabled
                                                                   Mouse lagging with Unigine Valley on 22.11 Gnome

Asus H81T                      i7-4765T                            Gnome task bar startup hang, not usable
                                                                   Plasma desktop empty but start menu working

AsRock IMB-183                 i7-4785T                            noise when powered off
                                                                   Unigine Valley crashes with sound turned on when throttling
```
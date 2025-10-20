# KERNELOS - Distribution Arch Linux Personnalisée avec KDE

## Description
KERNELOS est une distribution Linux basée sur Arch Linux avec l'environnement de bureau KDE Plasma, personnalisée selon vos besoins.

## Fonctionnalités
- Base Arch Linux
- Environnement de bureau KDE Plasma
- Thème personnalisé
- Packages pré-installés optimisés
- Installateur simplifié

## Structure du projet
```
KERNELOS/
├── archiso/                 # Configuration archiso
│   ├── airootfs/           # Système de fichiers racine
│   ├── efiboot/            # Configuration EFI
│   ├── syslinux/           # Configuration bootloader
│   └── profiledef.sh       # Définition du profil
├── scripts/                # Scripts de build et utilitaires
├── customization/          # Personnalisations (thèmes, configs)
└── packages/              # Packages personnalisés
```

## Prérequis
- Arch Linux ou distribution basée sur Arch
- archiso installé
- Droits sudo
- Au moins 4GB d'espace libre

## Build
```bash
sudo ./scripts/build.sh
```

## Test
```bash
./scripts/test-vm.sh
```

# RainFall — Exploitation Binaire & Reverse Engineering

Projet de sécurité offensive de l'**École 42** consacré à l'analyse de binaires ELF sous Linux et à l'exploitation de vulnérabilités mémoire sur architecture x86.

### Axes techniques étudiés

| Classe de vulnérabilité | Mécanismes analysés | Contre-mesures associées |
| :--- | :--- | :--- |
| **Stack Buffer Overflow** | Écrasement d'adresse de retour (`EIP`), redirection de flux, injection de shellcode | Compilation avec Stack Canary (`-fstack-protector`), pile non exécutable (`NX`) |
| **Format String** | Lecture et écriture arbitraire en mémoire via `printf` non formaté (`%x`, `%n`) | Utilisation systématique de chaînes de format constantes |
| **Memory & Logic Bugs** | Variables d'environnement, manipulation de pointeurs sur le tas (`heap`), élévation de privilèges SUID | Activation de l'ASLR, principe du moindre privilège |

### Outils & Environnement
<kbd>Linux x86</kbd> <kbd>GDB</kbd> <kbd>Objdump</kbd> <kbd>Ltrace</kbd> <kbd>Strace</kbd> <kbd>Python</kbd> <kbd>C</kbd> <kbd>Assembly</kbd>

> **Note :** Conformément aux règles de l'École 42, ce dépôt documente la méthodologie d'analyse et les principes de remédiation sans publier les drapeaux (*flags*) d'accès

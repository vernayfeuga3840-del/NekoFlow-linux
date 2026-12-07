w# Installer NekoFlow sur Linux

L'installation est tres simple :

1. Ouvre le terminal.
2. Copie-colle cette commande :

```bash
tmp=$(mktemp -d) && cd "$tmp" && curl -fL "https://github.com/vernayfeuga3840-del/NekoFlow-linux/raw/refs/heads/main/NekoFlow-Linux.zip" -o nekoflow.zip && unzip -o nekoflow.zip && cd NekoFlow && chmod +x install.sh && ./install.sh
```

3. Attends la fin de l'installation.

Ensuite, ferme et rouvre ton terminal et lance :

```bash
nekoflow
```

Et voila, bon visionnage !

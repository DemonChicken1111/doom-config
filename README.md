## Adding this to newly installed Doom Emacs


1. Clone repo into .config/

```shell
cd .config/
git clone https://github.com/DemonChicken1111/doom-config.git doom-profiles
cd doom-profiles
```
2. Symlink profiles.el

```shell
ln -sf ~/.config/doom-profiles/profiles.el ~/.config/doom-profiles.el
```
3. Backup default doom config

```shell
cd .config/
mv doom/ doom.bak/
```

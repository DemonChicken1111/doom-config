## Adding this to a machine

```shell
# 1. Clone repo into .config/

cd .config/
git clone https://github.com/DemonChicken1111/doom-config.git doom-profiles
cd doom-profiles

# 2. Symlink profiles.el

ln -sf ~/.config/doom-profiles/profiles.el ~/.config/doom-profiles.el

# 3. Backup default doom config

cd .config/
mv doom/ doom.bak/
```

Short command
==
1. If you newly install rvx-builder v3.9.15+ on termux (android), you don't need to type it

2. If you are updating from rvx-builder v3.9.12 or earlier, you should type the following command in termux

```
echo "alias rvx='./rvx-builder.sh run'" >> ../usr/etc/bash.bashrc && echo "alias rvxre='./rvx-builder.sh reinstall && ./rvx-builder.sh run'" >> ../usr/etc/bash.bashrc && echo "alias rvxup='./rvx-builder.sh update && ./rvx-builder.sh run'" >> ../usr/etc/bash.bashrc && echo "alias opon='nano rvx-builder/options.json'" >> ../usr/etc/bash.bashrc
```

3. after typing, force close termux and re-launch


List of available commands
==
* `rvx`: launch rvx-builder
* `rvxre`: reinstall rvx-builder
* `rvxup`: update rvx-builder
* `opon`: edit options.json
# Dotfiles — CachyOS + niri + DMS + fish

Repo manual (sin stow/chezmoi). Los archivos aquí son copia de `~/.config`.

## Mapa repo -> sistema

- `niri/config.kdl` -> `~/.config/niri/config.kdl`
- `niri/cfg/*.kdl` -> `~/.config/niri/cfg/` (animation, autostart, keybinds, input, display, layout, rules, misc)
- `niri/dms/*.kdl` -> `~/.config/niri/dms/` — GENERADO por DMS (`dux-shell` 2.1.1), preferir cambiar desde la UI de DMS
- `fish/config.fish`, `fish/fish_variables` -> `~/.config/fish/`
- `fish/functions/*.fish` -> `~/.config/fish/functions/`
- `starship/starship.toml` -> `~/.config/starship.toml` — prompt de fish, paquete `starship` de `extra` (instalado con `pacman`, **no** con el script `curl` que deja `/usr/local/bin/starship` huérfano). Se activa con `starship init fish | source` al final de `fish/config.fish`, después del `source` de CachyOS para ganar al prompt por defecto de fish. Alacritty usa `family = "monospace"` (Noto Sans Mono, sin glifos Nerd Font) pero alacritty hace fallback vía fontconfig, así que los símbolos se dibujan desde `Adwaita Mono` / `*Nerd Font*`.
- `DankMaterialShell/settings.json`, `clsettings.json`, `plugins.lock.json` -> `~/.config/dms/` (dux-shell >= 2.1; la ruta antigua `~/.config/DankMaterialShell/` ya no se usa)
- `DankMaterialShell/i18n/*` -> `~/.config/dms/i18n/` — override de traducción al español: `es.json` completo (PR #4203, adaptado a es-419), `DCommon-es.json` y `dms-es-apply.sh`, que se ejecuta como `ExecStartPre` de `dms.service` vía `systemd/user/dms.service.d/i18n-es.conf`. Parchea la extracción de `$XDG_RUNTIME_DIR/dms-shell/<rev>` antes de arrancar el shell; se reaplica solo tras reinicios/actualizaciones.
- `dux-files/i18n/*` -> `~/.config/dux-files/i18n/` — override de traducción es-419 de Dux Files (`dfiles`, paquete `dux-files-bin`): `duxfiles-es.json` (658/658 términos propios) y `dfiles-es-apply.sh`, que corre como **`ExecStartPost`** (con `--wait`) de `dfiles.service` vía `systemd/user/dfiles.service.d/i18n-es.conf`. No es `ExecStartPre` como DMS porque `dfiles` **reescribe** su extracción de `$XDG_RUNTIME_DIR/dfiles-shell/<rev>` en cada arranque; el script espera al proceso `qs -p <rev>` y parchea antes de que QML cargue las traducciones. Reutiliza `~/.config/dms/i18n/DCommon-es.json`. Requiere `dfiles.service` habilitado y enlazado en `niri.service.wants/`.
- `dms-greeter/i18n/*` + `dms-greeter/install-es.sh` -> `/etc/greetd/i18n/` — override de traducción es-419 del **login** (DMS Greeter, paquete `dux-greeter-bin`). `es.json` cubre las 25 cadenas propias del greeter y `DCommon-es.json` las 130 de los widgets comunes (el original trae 4/25 y 52/130). Se instala con `sudo dms-greeter/install-es.sh`, que deja `systemd/system/greetd.service.d/i18n-es.conf` con dos ganchos: `ExecStartPre` parchea las revisiones ya extraídas y `ExecStartPost --wait` espera al proceso `qs -p <rev>` para parchear una revisión **nueva** en el mismo arranque (el cache se reextrae al cambiar de versión). También parchea al instante la revisión ya extraída de `/var/cache/dms-greeter/.cache/dms-greeter-shell/<rev>/`. El cache se reutiliza entre arranques, así que el parche sobrevive reinicios y `dms-greeter sync`.
- `systemd/user/*` -> `~/.config/systemd/user/`
- `systemd/system/*` -> `/etc/systemd/system/` — requiere root; unidades y drop-ins de sistema (p. ej. `var-cache.mount.d/lazy-unmount.conf`, `greetd.service.d/i18n-es.conf`)
- `usr-local/bin/*` -> `/usr/local/bin/` — requiere root. Scripts propios; hoy solo `set-cachyos-boot-order`, que ejecuta `fix-boot-order.service` (`systemd/system/`) en cada arranque para dejar CachyOS primero en el `BootOrder` de la UEFI; el resto de entradas (NixOS, Windows, arranque de red...) conserva su orden, salvo que existan `Arch Linux` / `Windows Boot Manager`, que se priorizan justo detrás. Solo falla si CachyOS no está en la NVRAM (con Windows ausente ya no falla: antes exigía CachyOS *y* Windows y marcaba `failed` en cada boot). El PNY CS900 de 110 G (`sdc`) alojaba Arch Linux con su propia ESP+limine; el 2026-12-08 se borraron sus particiones (`wipefs`+`blkdiscard`, disco en blanco) y sus entradas UEFI (`Arch Linux`, `UEFI OS` en `sdc1`) para instalar **NixOS** ahí. Copia de la NVRAM previa: `~/efibootmgr-backup-2026-12-08_074015.txt`.
- `xdg-desktop-portal/niri-portals.conf` -> `~/.config/xdg-desktop-portal/niri-portals.conf` — override **mínimo**: fija `default=gtk;`, `FileChooser=dfiles;gtk;` y `ScreenCast`/`Screenshot=wlr;`. El resto de interfaces (Secret, etc.) se hereda de `/usr/share/xdg-desktop-portal/niri-portals.conf`; no copiar el archivo completo del sistema, o se congelan los defaults de niri. `wlr` es el backend de `xdg-desktop-portal-wlr` (nativo wlroots: niri soporta `wlr-screencopy` y `ext-image-copy-capture`), sin GNOME ni Nautilus. Aplicar con `cp` y `systemctl --user restart xdg-desktop-portal` (en la sesión gráfica); validar con `XDG_CURRENT_DESKTOP=niri dfiles portal status` y creando una sesión `ScreenCast`.
- `xdg-desktop-portal-wlr/config` -> `~/.config/xdg-desktop-portal-wlr/config` — opciones del backend ScreenCast/Screenshot. Ahora `chooser_type=none` (una sola salida, HDMI-A-2: comparte el monitor completo) y `max_fps=30`. Para elegir monitor o ventana hace falta un menú tipo dmenu: instalar `fuzzel` y poner `chooser_type=default`; con `wlr` 0.8.4 + niri 26.04 el listado de ventanas usa `ext-foreign-toplevel-list`. Ojo: 0.8.4 tiene un fallo de primer frame con `wlr-screencopy` + NVIDIA (no aplica a esta Intel, que usa `ext-image-copy-capture`).
- `environment.d/*.conf` -> `~/.config/environment.d/` — variables de la sesión systemd de usuario (las lee systemd al iniciar sesión; Telegram autostart cuelga de `systemd --user`). `10-qt-portal.conf` fija `QT_QPA_PLATFORMTHEME=xdgdesktopportal` para que los apps Qt nativos usen `QFileDialog` vía portal (dfiles): sin eso, Qt en niri usa su diálogo de widgets y Telegram/otros nunca llaman a `org.freedesktop.portal.FileChooser`. Requiere reiniciar el app (y re-login para que systemd lo importe; en caliente: `systemctl --user set-environment QT_QPA_PLATFORMTHEME=xdgdesktopportal`).
- `wireplumber/wireplumber.conf.d/*.conf` -> `~/.config/wireplumber/wireplumber.conf.d/` (ajustes de audio/PipeWire, p. ej. no suspender sink Bluetooth)
- `udev/rules.d/*.rules` -> `/etc/udev/rules.d/` — requiere root; NO copiar con `cp` normal, usar `sudo`/`pkexec` (ver ejemplo abajo)
- `modprobe/*.conf` -> `/etc/modprobe.d/` — requiere root (parámetros de módulos, p. ej. `btusb`)
- `dconf/wm-preferences.ini` -> dconf, ruta `/org/gnome/desktop/wm/preferences/` — NO es un archivo de `~/.config`. Aplicar con `dconf load /org/gnome/desktop/wm/preferences/ < dconf/wm-preferences.ini`. `button-layout=':'` quita los botones de ventana (min/max/cerrar) de las apps GTK3/GTK4 (Nautilus); afecta a todas ellas, niri no lo usa.
- `firefox/userChrome.css`, `firefox/user.js` -> `~/.config/mozilla/firefox/<perfil>.default-release/` (`chrome/userChrome.css` y `user.js`) — Firefox 159+ usa la ruta XDG (`~/.config/mozilla`), no `~/.mozilla`; `user.js` activa `toolkit.legacyUserProfileCustomizations.stylesheets` y oculta los botones de ventana

Nautilus/Firefox no tienen ajuste propio para ocultar botones y niri no dibuja
títulos. En GTK4 no se pueden ocultar widgets por CSS (`display`/`visibility` no
existen) y `~/.config/gtk-4.0/settings.ini` se ignora: GTK lee
`org.gnome.desktop.wm.preferences button-layout`. Firefox se hace con
userChrome.css. Cerrar ventanas sin botón: `Mod+Q` (niri), `Ctrl+Shift+W`
(Firefox), `Ctrl+W` (Nautilus).

`config.kdl` principal solo tiene `include`. No aplanar los includes.

Los `include` de `dms/*` van **después** de `cfg/*`, así que DMS gana en valores
escalares repetidos (gaps, geometría de bordes, colores...). No dupliques esos
ajustes en `cfg/`: se cambian desde la UI de DMS.

DMS arranca con `dms.service` (`systemctl --user`), enlazado en
`niri.service.wants/`. No pongas `spawn-at-startup "dms run"` en
`niri/cfg/autostart.kdl`: arrancaría dos instancias. Noctalia no forma parte del
setup; si está instalado no debe autostartearse.

DMS 2.1 genera un set completo de keybinds en `dms/binds.kdl`, incluido en
`config.kdl` y con prioridad sobre `cfg/keybinds.kdl`. `cfg/keybinds.kdl` solo
conserva los binds propios que DMS no genera (apps, screenshots, mover a
workspaces...). Si cambias keybinds desde la UI de DMS, no dupliques en `cfg/`
los que ya genere `dms/binds.kdl`.

## Login (greeter)

El display manager es **greetd** con **DMS Greeter** (`dux-greeter-bin`), no SDDM:

- `display-manager.service` -> `/usr/lib/systemd/system/greetd.service`
- `sddm.service` está `masked` (no borrado, por si hay que volver)
- `/etc/greetd/config.toml` ejecuta:
  `dms-greeter --command niri --cache-dir /var/cache/dms-greeter -C /etc/greetd/niri/config.kdl`
- `/etc/greetd/niri/{config.kdl,dms.kdl}` los genera `dms-greeter sync` (no editar a mano)
- Tras cambiar tema/fuente/fondo en DMS: `dms-greeter sync` (pide sudo) y el slot
  `users/fabian` es *live* (sigue a `~/.config/dms` sin re-sync)
- Tras añadir el usuario al grupo `greeter` hace falta cerrar sesión para que aplique
- Traducción del login al español: ver `dms-greeter/i18n/*` en el mapa. El greeter **no** usa
  `~/.config/dms/i18n`; su UI va embebida y se parchea en `/var/cache/dms-greeter/.cache/dms-greeter-shell/<rev>/`
- Revertir a SDDM: `sudo systemctl unmask sddm && sudo systemctl enable sddm && sudo systemctl disable greetd`
  (script: `~/dotfiles-backup-20261108_210456/greeter/revert-to-sddm.sh`)

## Reglas duras

- No romper arranque de niri: toda edición KDL debe pasar `niri validate`.
- Nunca ejecutar `niri msg action quit`, `pkill niri`, ni reiniciar sesión sin confirmación explícita.
- No editar `niri/dms/*` a mano salvo que DMS no lo cubra; si se edita, anotarlo en el commit.
- fish: validar con `fish -n <archivo>`. No usar sintaxis bash/zsh en `config.fish`.
- `config.fish` hace `source /usr/share/cachyos-fish-config/cachyos-config.fish` — no quitar esa línea sin reemplazo.
- No commitear secretos, tokens, `*.backup*`, cachés ni `fish_variables` con rutas de máquina si contienen datos sensibles. Revisar `git diff` antes de commit.
- CachyOS = Arch-base: usar `pacman` / `paru`, `systemctl --user`. Nunca `apt`, `dnf`.
- wireplumber: tras editar un `.conf`, `systemctl --user restart wireplumber` **corta el audio ~1 s** y puede desconectar dispositivos Bluetooth. Verificar con `journalctl --user -u wireplumber` que no haya errores de config.
- udev: las reglas van a `/etc/` (root). Validar sintaxis con `udevadm test /sys/<dispositivo>` — una clave de match inválida hace que udev **descarte la regla entera** en silencio (el log solo dice `Invalid key`).
- udev, caso real: `DEVTYPE` es una propiedad, no un atributo sysfs. Hay que usar `ENV{DEVTYPE}=="usb_device"`; con `ATTR{DEVTYPE}` la regla nunca matchea y no verás errores. Comprobar que el `udevadm test` muestre la escritura del `ATTR{...}` esperado.
- dux-files: `dfiles` **reescribe** su extracción en `$XDG_RUNTIME_DIR/dfiles-shell/<rev>` en cada arranque, así que un `es.json` copiado antes de lanzarlo se pierde. El parche va como `ExecStartPost=... --wait` (espera a `qs -p <rev>`) y requiere `dfiles.service` habilitado; no lo cambies a `ExecStartPre`. Tras editar `duxfiles-es.json` o el script: copiar a `~/.config/dux-files/i18n/` y `systemctl --user restart dfiles`.

## Flujo de trabajo

1. Editar en `~/.config/...`, probar, luego copiar al repo — o al revés, pero nunca dejarlos divergentes sin commit.
2. Validar:
  - `niri validate`
  - `fish -n ~/dotfiles/fish/config.fish`
  - `starship print-config > /dev/null` (valida `starship/starship.toml`)
  - `python3 -m json.tool ~/dotfiles/DankMaterialShell/settings.json > /dev/null`
  - `bash -n ~/dotfiles/dux-files/i18n/dfiles-es-apply.sh`
  - `python3 -m json.tool ~/dotfiles/dux-files/i18n/duxfiles-es.json > /dev/null`
  - `bash -n ~/dotfiles-main/usr-local/bin/set-cachyos-boot-order`
  - WirePlumber: no hay validador; reiniciar el servicio y revisar el journal por errores.
3. Copiar al sistema (ejemplo):
  `cp ~/dotfiles/niri/config.kdl ~/.config/niri/config.kdl`
  `cp ~/dotfiles/niri/cfg/* ~/.config/niri/cfg/`
  `cp ~/dotfiles-main/starship/starship.toml ~/.config/starship.toml`
  `cp ~/dotfiles/DankMaterialShell/*.json ~/.config/dms/` (dux-shell >= 2.1)
  `cp -r ~/dotfiles/DankMaterialShell/i18n ~/.config/dms/ && chmod +x ~/.config/dms/i18n/dms-es-apply.sh`
  `cp -r ~/dotfiles/dux-files/i18n ~/.config/dux-files/ && chmod +x ~/.config/dux-files/i18n/dfiles-es-apply.sh && systemctl --user restart dfiles`
  `cp -r ~/dotfiles/xdg-desktop-portal ~/.config/ && cp -r ~/dotfiles/xdg-desktop-portal-wlr ~/.config/ && systemctl --user restart xdg-desktop-portal`
  `cp ~/dotfiles/systemd/user/* ~/.config/systemd/user/ && systemctl --user daemon-reload`
  `sudo cp -r ~/dotfiles/systemd/system/* /etc/systemd/system/ && sudo systemctl daemon-reload`
  `cp ~/dotfiles/wireplumber/wireplumber.conf.d/*.conf ~/.config/wireplumber/wireplumber.conf.d/`
  `sudo cp ~/dotfiles/udev/rules.d/*.rules /etc/udev/rules.d/ && sudo udevadm control --reload-rules && sudo udevadm trigger --subsystem-match=usb --action=change`
  `sudo cp ~/dotfiles/modprobe/*.conf /etc/modprobe.d/` (los parámetros de módulo se aplican al recargar el módulo o al reiniciar)
4. Recargar sin cerrar sesión: `niri msg action load-config-file` o `niri msg action reload-config` según versión. Si falla, `niri validate` y revertir.
5. Commit con mensaje claro: `niri: ...`, `fish: ...`, `dms: ...`, `dux-files: ...`, `wireplumber: ...`, `udev: ...`.

## Dependencias

- `niri`, `quickshell`, DMS (`dux-shell` 2.1 / Dux Shell), `fish`, `paru`, `starship` (prompt de fish, `extra`), `xdg-desktop-portal-wlr` (ScreenCast/Screenshot; arrastra `grim` y `slurp`)
- Fuente `Comfortaa` (`ttf-comfortaa`), `arch-audit` (lo usa `audit-packages`), agentes polkit para operaciones root
- Temas referenciados en settings: iconos `Tela-circle-blue`, cursor `Bibata-Modern-Classic`, `fontScale` global `0.9`, `controlCenterIconScale` `1.0`, barra con `iconScale` `1.22`
- Sonido de notificaciones DMS: `useSystemSoundTheme=true` (tema `freedesktop`: la notificación mapea a `dialog-information.oga`, 47 ms, muy bajo).
- `xdg-desktop-portal-gnome` y Nautilus no son necesarios: `ScreenCast`/`Screenshot` los cubre `xdg-desktop-portal-wlr`. Nautilus no debe instalarse como gestor ni aparecer en `mimeapps.list`. El gestor y el diálogo de archivos del portal son `dfiles` (`dev.duxlabs.files.desktop`).
- `/var/cache` es un subvolumen btrfs aparte en `/etc/fstab`. Al apagar, el `plymouthd` del splash de apagado (`plymouth-reboot`/`plymouth-poweroff`) carga la fuente del tema `cachyos-bootanimation` (`Font=Inter`) vía Pango -> fontconfig, y fontconfig mapea `/var/cache/fontconfig/*.cache-12`; ese mmap hace que `umount` falle con EBUSY y salga `Failed unmounting /var/cache`. No es un fallo real (systemd-shutdown lo desmonta después), pero se silencia con `LazyUnmount=yes` en `systemd/system/var-cache.mount.d/lazy-unmount.conf`. No es Proton VPN ni un proceso con fds abiertos.
- Bluetooth: el adaptador es un Intel 7260 (`8087:07dc`) con ROM de 2013; su firmware no cumple el flow-control de A2DP (`Missing completion reports`). La regla udev de `udev/` y `modprobe/btusb-no-autosuspend.conf` le desactivan el autosuspend USB, que agravaba los microcortes. Al volver de suspensión el adaptador se reenumera (`hci0` -> `hci1`), recarga firmware y el transporte A2DP se corta: es una limitación del hardware.

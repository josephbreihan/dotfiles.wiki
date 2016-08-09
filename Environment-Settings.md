# Dell XPS 13 (9350) + Dell 2005FPW

### Sane display settings (monitor to the left of laptop):
``xrandr --output eDP-1 --auto --pos 3360x0 --scale 1x1 --output DP-1 --auto --scale 2x2 --pos 0x0``

### Remap Caps Lock == Compose
``setxkbmap -option compose:caps``

### Disable Awful Tap-to-click
``xinput set-prop 12 292 0``

``xinput set-prop 12 295 0,0,0,0,0,0,0``
# antares-os

this is early design document of antares-os. my new linux distro

> warning. probably isnt going to be real thing

---

## sextant

sextant: the package manager name

it will have declaritive nature like nix. and mainly its going to have source builds

one thing. sextant is going to have normal binary packages too. when its possible of course

---

## config.anres

dsl is going to be based on xenon language itself

all the dsl commands are going into config.anres file inside /etc/antares-os

reminding. the file .anres isnt going to have version of the distro. im not copying nixos

```
func packages [
mgba
aurora-x11
..
]

func binaries [
binary-packages => enable
]

func hardware [
mesa => enable
]

func nonfree [
nonfree => enable
]

func star [         ## stars are the services of constelinit system
sshd
dbus
...
]

func user [
username => your-nickname
groups => wheel,video,audio,input,kvm
doas-permit => enable
doas-persist => enable
]
```

---

## no rollbacks

> im going to remind you. the new distro **IS NOT GOING TO HAVE ROLLBACKS. GENERATIONS.OLD PACKAGE VERSIONS NEXT TO NEW. OR ANYTHING RELATED TO IT.** its just having the declaritive setup like nix

---

## install

the distro is going to have normal graphical installer. writen from scratch of course.

the system is going to have command antres-generate which generates config.anres on minimal image

the minimal image is going to have similiar setup to nixos with doas antares-os install after generating the .anres file

---

## rebuild

the nixos-rebuild switch analogue is here also. called antares-os rebuild.

examples of what you would see. when you ran doas antares-os rebuild. its only a snippets not an actual output of the rebuild

```
[1/3]  [mgba]         v0.10.5   [downloading]       [%25]          [-----------------------------------------------]
[2/3]  [aurora-x11]   v0.1      [downloading]       [%25]          [-----------------------------------------------]
[3/3]  [librewolf]    v161      [downloading]       [%25]          [-----------------------------------------------]
```

```
[1/3]  [mgba]         v0.10.5   [compiling]         [25/250]       [-----------------------------------------------]
```

it shows the 1 compile at the time while downloading and installing do every package at once

```
[1/3]  [mgba]         v0.10.5   [installing]        [%25]          [-----------------------------------------------]
[2/3]  [aurora-x11]   v0.1      [installing]        [%25]          [-----------------------------------------------]
[3/3]  [librewolf]    v161      [installing]        [%25]          [-----------------------------------------------]
```

---

## system

the system is going to use doas instead sudo

the packages install into /antares-os/store. the symlinks will be pointing anywhere the outside app wants

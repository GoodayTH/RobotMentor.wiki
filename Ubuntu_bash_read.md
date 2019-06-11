* [참고사이트](https://kldp.org/node/27886)

---

> Redhat 기준. login shell 기준. bash 기준<br>
> (읽어 들이는 순서 보장 못함, 빠진 거 있을 수 있음.)<br>

```s
/etc/rc.d/rc.sysinit
/etc/rc.d/rcN.d # N은 0-6 사이.
/etc/rc.d/rc.local
/etc/profile
/etc/profile.d/*
/etc/bashrc

$HOME/.bash_profile
$HOME/.bashrc

X를 띄우면, 위에꺼 더하기,

/etc/X11/xinit/xinitrc
/etc/X11/xinit/Xclient
/etc/X11/xinit/xinitrc.d/*
/etc/X11/sysconfig/i18n

$HOME/.xinitrc
$HOME/.Xclient
$HOME/.Xclient-$HOSTNAME
```
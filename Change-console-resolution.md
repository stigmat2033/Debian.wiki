1. Check grub supported screen resolutions
* Boot and enter grub console
* Set pager param to 1
`set pager=1`
* Check for supported resolutions
`vbeinfo`
2. Set console resolution
* Boot to system and edit file `/etc/default/grub`
* Uncomment `GRUB_GFXMODE`and set needed resolution
* Update grub `update-grub`
* Reboot
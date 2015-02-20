### Boot DebianDog
Boot in **DebianDog live-boot v3 in RAM live persistence** of DebianDog-Wheezy-openbox_xfce.iso.

### Install local
<code lang="bash">
apt-get update 
apt-get install locales 
</code>


<code lang="bash">
dpkg-reconfigure locales
# Select en_US.UTF-8 UTF-8.
# Set default locale to en_US.UTF-8.
</code>

### Install your desired fonts(e.g. Chinese)
<code lang="bash">
# Install Chinese fonts so that it display correctly in Iceweseal/Firefox and in the console.
apt-get install fonts-arphic-ukai fonts-arphic-uming
</code>

### Reboot
Reboot so that changes will take effect.


### Bonus

1.  To keep your locale small, `apt-get install localepurge`.
2.  Edit `/etc/locale.nopurge` to keep the locale you like to preserve. For example, I want to preserve all Chinese locales. Therefore, I will add the followings:

<code>
en 
en_US.UTF-8
zh
zh_CN
zh_CN.UTF-8
zh_TW
zh_TW.UTF-8
</code>

### References

*   http://murga-linux.com/puppy/viewtopic.php?p=829186#829186
*   http://unix.stackexchange.com/questions/39542/how-to-make-chinese-characters-display-properly-on-chromium
*   https://packages.debian.org/wheezy/fonts/
*   https://fruit.je/utf-8
*   http://unix.stackexchange.com/questions/14027/what-fonts-are-good-for-unicode-glyphs
*   https://packages.debian.org/search?keywords=unifont
*   http://meta.wikimedia.org/wiki/List_of_Wikipedias
*   http://git.wikimedia.org/blob/mediawiki%2Fcore.git/HEAD/languages%2FNames.php


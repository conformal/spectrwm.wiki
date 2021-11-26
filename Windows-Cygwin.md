<a href="wiki/Cygwin.png">[[Cygwin.png|width=400px|alt=Cygwin Screenshot]]</a>

A port to Windows/[cygwin](https://linkify.me/WdsQT9I) was created to make Windows useful for UNIX people. Following are the compilation and installation steps.

Compile spectrwm from the linux directory of the snapshot:
<pre>
cd linux
make
Install spectrwm:
sudo make install
</pre>
Download dmenu and patch config.mk with:
<pre>
$ diff -uNp config.mk.old config.mk
--- config.mk.old       2010-01-11 16:23:55.503440600 -0600
+++ config.mk   2010-01-11 16:24:04.300315600 -0600
@@ -20,7 +20,7 @@ LIBS = -L/usr/lib -lc -L${X11LIB} -lX11 

# flags
CPPFLAGS = -D_BSD_SOURCE -DVERSION=\"${VERSION}\" ${XINERAMAFLAGS}
-CFLAGS = -std=c99 -pedantic -Wall -Os ${INCS} ${CPPFLAGS}
+CFLAGS = -Wall -Os ${INCS} ${CPPFLAGS}
LDFLAGS = -s ${LIBS}

# Solaris

</pre>
Compile it:
<pre>
make
</pre>
Install dmenu:
<pre>
sudo make install
</pre>
To get Windows ALT key sequences (such as ALT+TAB) picked up by spectrwm, and let you use CTRL+ALT+Backspace to exit the X server, create a .xserverrc in the home dir of the user with the following line:
<pre>
exec XWin :0 -nodecoration -unixkill -keyhook
</pre>
Create a .xinitrc in the home dir of the user and add at least the following line:
<pre>
exec /usr/local/bin/spectrwm
</pre>
If the stupid menu bar in xterm angers you add the folowing line to ~/.Xdefaults
<pre>
xterm.ToolBar:          false
</pre>
This all results in spectrwm bliss!

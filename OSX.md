<a href="wiki/Osx.png">[[Osx.png|width=400px|alt=OSX Screenshot]]</a>

A port to OSX was created to make OSX useful for UNIX people. Following are the compilation and installation steps.

Compile spectrwm from the osx directory of the snapshot:
<pre>
cd osx
make
</pre>

If you are using homebrew instead of macports, uncomment the lines:
<pre>
INCFLAGS+= -I/opt/X11/include
LDADD+=  -lX11 -lXcursor -lXft -L/opt/X11/lib
INCFLAGS+= -I/usr/local/Cellar/freetype/2.4.10/include/freetype2
</pre>
and comment out the lines:
<pre>
INCFLAGS+= -I/opt/local/include/freetype2 -I/opt/local/include
LDADD+=  -L/opt/local/lib -lX11 -lXcursor -lXft
</pre>

To compile spectrwm on OSX 10.5 edit the Makefile and replace:
<pre>
libswmhack.so.$(LVERS): swm_hack.so
	$(CC) -shared -fpic -o libswmhack.so.$(LVERS) $(LDADD) swm_hack.so
</pre>

With:
<pre>
libswmhack.so.$(LVERS): swm_hack.so
	$(CC) -shared -bundle -fpic -o libswmhack.so.$(LVERS) $(LDADD) swm_hack.so
</pre>

Or if you get clang errors:
<pre>
libswmhack.so.$(LVERS): swm_hack.so
	$(CC) -bundle -fpic -o libswmhack.so.$(LVERS) $(LDADD) swm_hack.so
</pre>
Install spectrwm:
<pre>
sudo make install
</pre>
Download dmenu and compile it:
<pre>
make
</pre>
Install dmenu:
<pre>
sudo make install
</pre>
Create a .xinitrc in the home dir of the user and add at least the following line:
<pre>
exec spectrwm
</pre>
Set the X11 preferences of OSX to the following:

[[Osx1.png|width=400px]] [[Osx2.png|width=400px]]
[[Osx3.png|width=400px]] [[Osx4.png|width=400px]]
[[Osx5.png|width=400px]]

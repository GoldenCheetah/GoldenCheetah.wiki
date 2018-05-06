Following the recent upgrade to GC V3.5 1804 and included upgrade to 'R'3.4.3 , I discovered that some of the trends I had downloaded, no longer functioned. Errors were shown in the 'R' Console for 'Fatigue Profile' trend, 'Peak' trend & 'Fatigue' trend.
It turns out that the path to R 3.4.3 was invalid and had to be modified manually.
See section 2.3 of this link: 
https://cran.r-project.org/bin/windows/base/rw-FAQ.html#Should-I-run-32_002dbit-or-64_002dbit-R_003f 
I used the ‘Change my environment variables’ method, which worked for me in Windows 10 64.

2.30 Rcmd is not found in my PATH!
This has often been reported after an upgrade.
The R installer does not put Rcmd.exe (nor any other R executable) on your PATH. What seems to have happened is that people did this for themselves in the past, upgraded R (which by default will install to a different location) and un-installed the old version of R. If you do that (or install R for the first time), you need to edit the PATH.
The element you want to add to the path is something like
c:\Program Files\R\R-3.1.0\bin\x64
for 64-bit Rcmd.exe, replacing x64 by i386 for 32-bit.
How you set the path depends on your OS version. Under recent versions, go to ‘User Accounts’ in the Control Panel, and select your account and then ‘Change my environment variables’. (System policies can prevent end users making changes.)
An alternative is to set the PATH in the shell you are running (Rcmd.exe is a command-line program). For those using the standard Windows ‘Command Prompt’ Duncan Murdoch suggested:
The simple way to do it just for the command prompt is to write a little batch file setpath.bat containing
set PATH=newstuff;%PATH%
and then run cmd with
CMD /K setpath.bat

Just wonder if there is anything that needs to be done for subsequent updates? Should we perhaps uninstall all previous versions of R when GC needs a newer version?


### cc1plus.exe: out of memory allocating 3154664 bytes

You need to have at least 4GB of ram!

If your OS is 32bit, then in cmd (as Admin) put `bcdedit /set IncreaseUserVa 3072`

Install masm32;

open cmd (as admin too);

put `cd C:\msys64\mingw32\lib\gcc\i686-w64-mingw32\[VERSION]`

put `C:\masm32\bin\editbin.exe /LARGEADDRESSAWARE cc1plus.exe`

Be sure to find out which cc1plus.exe you are using, this is for mingw if you use QT add its own pat, usually

put cd `C:\Qt\Tools\mingw492_32\libexec\gcc\i686-w64-mingw32\[VERSION]`

put `C:\masm32\bin\editbin.exe /LARGEADDRESSAWARE cc1plus.exe`


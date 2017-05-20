Download ```pscp.exe``` from this [webside](http://www.chiark.greenend.org.uk/~sgtatham/putty/download.html).

Open Window's ```cmd```.

Change directory (```cd```) to the directory where ```pscp.exe``` has been saved.

**Copy from Linux to Windows**

Copy the source file, say ```kernel.cu```, from the Linux source directory, say ```/home/user/Desktop```, to the Windows destination directory, say ```c:\Users\user\Desktop```:

    pscp user@xxx.xxx.xxx.xxx:/home/user/Desktop/kernel.cu c:\Users\user\Desktop

**Copy from Windows to Linux**

Copy the source file, say ```Geometry.cdr```, from the Windows source directory, say ```c:\Users\user\Desktop```, to the Linux destination directory, say ```\Users\user\Desktop```.

    pscp c:\Users\user\Desktop\Geometry.cdr user@xxx.xxx.xxx.xxx:/home/user/Desktop

In windows ,system path can only support on python path.

- e.g. Python2 was installed in C:\Python27

- e.g. Python3 was installed in C:\Python35

- Create a new folder C:\Python
- Create bat file, named py.bat in C:\Python with contents:

        @echo off
        call C:\Python27\python.exe %*

- Create bat for python3, named py3.bat in C:\Python with contents:

        @echo off
        call C:\Python35\python.exe %*

- Add C:\Python to your system path. Then you can use python2 as py, python3 as py3 in command line.
- You can also add pip\ipython to bat file.
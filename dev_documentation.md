## Getting start

### 1. Install python3

#### Windows

[Install python3](install_py_on_windows)

[python2 and python3 in windows](py2_and_py3_in_windows)

#### OSX

[Install python3](install_py_on_osx)


### 2. Install QT 5.7

Download and install [QT](https://www.qt.io/download-open-source/)

### 3. Install PyQt5

- pip
  
  pip install pyqt5

- Windows

  Download and install [binary package](https://sourceforge.net/projects/pyqt/files/PyQt5/PyQt-5.6/)

- OSX

  Download [SIP](https://sourceforge.net/projects/pyqt/files/sip/sip-4.18.1/sip-4.18.1.tar.gz)
  Download [source](https://sourceforge.net/projects/pyqt/files/PyQt5/PyQt-5.7/PyQt5_gpl-5.7.tar.gz)
  
      tar -xvf sip-4.18.1.tar.gz
      cd /sip-4.18.1
      python configure.py
      make
      make install
      
      cd..
      tar -xvf PyQt-gpl-5.7.tar.gz
      cd PyQt-gpl-5.7
      python configure.py
      make
      make install
  
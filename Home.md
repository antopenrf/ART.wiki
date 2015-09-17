##ART wiki!##
  
 
###Get it installed.###
1. Install [Python 2.7.x ]
(https://www.python.org/ftp/python/2.7.10/python-2.7.10.msi): The link here takes you to the Windows installation package.

2. Install [Matplotlib](http://matplotlib.org/downloads.html)

3. Install [wxPython](http://www.wxpython.org/download.php#msw) 


4. The instrumentation is controlled via PyVISA(1.6.x or later) for GPIB and COM interfaces.  LAN interface is simply done via the built-in socket module from Python itself.  

To install PyVISA, download from [here](https://github.com/hgrecco/pyvisa/archive/master.zip).  Unzip the package then run
```
python setup.py install
```
If you have installed previous version of PyVISA, you may need to run the following command to get your PyVISA updated.
```
pip install -U pyvisa
```

Note: [Python(x,y)](http://python-xy.github.io/) contains all of the first three packages (Python, Matplotlib and wxPython).  You may install Python(x,y) instead then jump to number 4.


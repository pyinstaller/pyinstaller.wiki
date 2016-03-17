1 xl_test.py:

'# -- coding: utf-8 --
import pandas as pd

df = pd.DataFrame(data=[[1, 2, 3]], columns=("a", "b", "c"))
df.to_excel("xlstest.xlsx")
'

2 >pyinstaller -F xl_test.py

3 > xl_test.exe

Traceback (most recent call last):
File "", line 5, in 
File "site-packages\pandas\core\frame.py", line 1403, in to_excel
File "site-packages\pandas\io\excel.py", line 570, in new
File "site-packages\pandas\io\excel.py", line 58, in get_writer
AttributeError: 'module' object has no attribute 'version'
xl_test returned -1

how to solve?
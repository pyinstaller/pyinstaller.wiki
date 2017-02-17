The following script can trace program execution. This script may be used for debugging purposes:

```python
import os
import sys
from contextlib import suppress

pid = os.getpid()

def trace_calls(frame, event, arg):
    if event != 'call':
        return
    co = frame.f_code
    func_name = co.co_name
    if func_name == 'write':
        # Ignore write() calls from print statements
        return
    elif event == 'return':
        print('[{}] {} => {}'.format(pid, func_name, arg))
        return
    line_no = frame.f_lineno
    filename = co.co_filename
    
    caller_line_no = frame.f_back.f_lineno
    caller_filename = frame.f_back.f_code.co_filename
    
    if 'multiprocessing' not in filename:
        return
    
    #with suppress(Exception):
    print('[{}] Call to {} on line {} of {} from {} of {}'.format(pid, func_name, line_no, filename, caller_line_no, caller_filename))
    
    for i in range(frame.f_code.co_argcount):
    #    with suppress(Exception):
        name = frame.f_code.co_varnames[i]
        if name in frame.f_locals:
            value = frame.f_locals[name]
        elif name in frame.f_globals:
            value = frame.f_globals[name]
        else:
            value = ''
            
        if type(value) is not str:
            with suppress(Exception):
                value = repr(value)
        
        if type(value) is not str:
            with suppress(Exception):
                value = str(value)
        
        if type(value) is not str:
            value = ''
        
        print("[{}]    Argument {} is {}".format(pid, name, value))
   
    
sys.settrace(trace_calls)
```
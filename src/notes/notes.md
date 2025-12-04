# Dev Notes

## Choice of Libraries

1. Multiprocessing

I want to use multiprocessing package because it uses processes and not threads. This helps to avoid GIL (global interpreter lock). GIL is lock which forces python to run only one thread of python code for memory safety and simple interpreter design. So I can't achieve the real power of multicore using the `threading` library.  
Multiprocessing will help me to 
- Create separate processes
- Sending tasks to those processes and getting the results easily

2. psutil

psutil is responsible for 
- pinning a process to a specific CPU core
- giving system level info

If you're interested in working on Windows support, here's a partial list of things you'll need to do:

- Use Windows file-watching APIs: [ReadDirectoryChangesW](http://msdn.microsoft.com/en-us/library/windows/desktop/aa365465%28v=vs.85%29.aspx)
- Translation layer to convert internal UTF-8 to UTF-16 and back, for Win32 syscalls
- Replacement for `fork`/`exec` in `daemonize()`
- Using the Win32 threading API instead of pthreads
- Translation layer switching forward slashes to backslashes and back, for Win32 syscalls (maybe?)
- Either use Windows socket APIs or ensure Winsock works
This serves as a reminder page for myself where I left off in researching how to do async reads from windows console

TODO: import and create signature for
[ReadConsoleInput](https://msdn.microsoft.com/en-us/library/ms685035(v=vs.85).aspx)

    import asyncdispatch, asyncfile, winlean

    var secAttr = new SECURITY_ATTRIBUTES
    secAttr.nLength = sizeOf(secAttr).int32

    var inhandle = createFileW("CONIN$".newWideCString, 
      GENERIC_READ.DWORD,
      FILE_SHARE_READ.DWORD,
      addr secAttr,
      OPEN_EXISTING.DWORD, 
      0.DWORD,
      0.Handle)

    if inhandle == INVALID_HANDLE_VALUE:
      echo getLastError()
      quit("")

    echo "inhandle:",inhandle

    var input: array[1, byte] = [1.byte]
    var handle = getFileHandle(stdin)

    while true:
      var n = waitForSingleObject(inhandle, 100)
      if n == 0x102:
        continue
      elif n == 0x0:
        # TODO: this does not work. use ReadConsoleInput instead
        #read the bytes
        echo "reading"
        var s = readBytes(stdin, input, 0.Natural, 1.Natural)
        echo s, repr(input)
        echo "done reading"




Since thread on Windows and Unix are based on platform API, util::thread provide unified interface for App.

# Classes #

### Mutex ###

A wrapper of different platform mutex.

### Synchronize ###

RAII way to use mutex.

```
{
    Synchronize sc(_mutex)
    ...
}
```

### Lock ###

A wrapper of platform semaphores.

### MultiLock ###

A wrapper of platform multi-semaphores.

### Thread ###

A wrapper of platform thread.

```
Thread td(UtilBind(&threadFunc));
td.start();
td.join();
```

### WorkerThread ###

WorkerThread is implemented with Thread, extends WorkThread and override virtual method run().

### MsgThread ###

MsgThread is a message queuing thread. Start the thread and keep on queueMsg(MsgPtr pmsg), all messages would be executed in virtual method msgProc(MsgPtr pmsg), override it and implement your own message processing.

# Functions #

### sleep(size_t ms) ###

Sleep in seconds.

### msleep(size_t ms) ###

Sleep in miliseconds.

### getCurrentThreadId() ###

Get thread id of current thread.
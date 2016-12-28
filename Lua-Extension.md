This is not only a standard lua wrapper, but also extensions which give lua more useful functionalities.

## luaexec interpreter ##

Make sure main function of Util project is like this (which is default): 

```
int main(int argc, char* argv[])
{
    luaExecutor(argc, argv);
}
```

Run make.py, rename executable file Util to luaexec, then you got luaexec interpreter. 

Lua state cannot cross thread, so thread & process extensions are not recommend to use (sub-thread cannot access lua variables defined in main-thread). If you want to write async code, coroutine is a better choice.

## API of luaexec ##

### Lua standard ###
```
_G
_VERSION
assert(v [, message])
collectgarbage([opt [, arg]])
coroutine.create(f)
coroutine.isyieldable()
coroutine.resume(co [, val1, ...])
coroutine.running()
coroutine.status(co)
coroutine.wrap(f)
coroutine.yield(...)
debug.debug()
debug.gethook([thread])
debug.getinfo([thread,] f [, what])
debug.getlocal([thread,] f, local)
debug.getmetatable(value)
debug.getregistry()
debug.getupvalue(f, up)
debug.getuservalue(u)
debug.sethook([thread,] hook, mask [, count])
debug.setlocal([thread,] level, local, value)
debug.setmetatable(value, table)
debug.setupvalue(f, up, value)
debug.setuservalue(udata, value)
debug.traceback([thread,] [message [, level]])
debug.upvalueid(f, n)
debug.upvaluejoin(f1, n1, f2, n2)
dofile([filename])
error(message [, level])
getmetatable(object)
io.close([file])
io.flush()
io.input([file])
io.lines([filename, ...])
io.open(filename [, mode]) -> LuaObject (file)
io.output([file])
io.popen(prog [, mode])
io.read(...)
io.tmpfile()
io.type(obj)
io.write(...)
io.fileobj.close()
io.fileobj.flush()
io.fileobj.lines(...)
io.fileobj.read(...)
io.fileobj.seek([whence [, offset]])
io.fileobj.setvbuf(mode [, size])
io.fileobj.write(...)
ipairs(t)
load(chunk [, chunkname [, mode [, env]]])
loadfile([filename [, mode [, env]]])
math.abs(x)
math.acos(x)
math.asin(x)
math.atan(y [, x])
math.ceil(x)
math.cos(x)
math.deg(x)
math.exp(x)
math.floor(x)
math.fmod(x, y)
math.huge
math.log(x [, base])
math.max(x, ...)
math.maxinteger
math.min(x, ...)
math.mininteger
math.modf(x)
math.pi
math.rad(x)
math.random([m [, n]])
math.randomseed(x)
math.sin(x)
math.sqrt(x)
math.tan(x)
math.tointeger(x)
math.type(x)
math.ult(m, n)
next(table [, index])
os.clock()
os.date([format [, time]])
os.difftime(t2, t1)
os.execute([command])
os.exit([code [, close]])
os.getenv(varname)
os.remove(filename)
os.rename(oldname, newname)
os.setlocale(locale [, category])
os.time([table])
os.tmpname()
package.config
package.cpath
package.loaded
package.loadlib(libname, funcname)
package.path
package.preload
package.searchers
package.searchpath(name, path [, sep [, rep]])
pairs(t)
pcall(f [, arg1, ...])
print(...)
rawequal(v1, v2)
rawget(table, index)
rawlen(v)
rawset(table, index, value)
require(modname)
select(index, ...)
setmetatable(table, metatable)
string.byte(s [, i [, j]])
string.char(...)
string.dump(function [, strip])
string.find(s, pattern [, init [, plain]])
string.format(formatstring, ...)
string.gmatch(s, pattern)
string.gsub(s, pattern, repl [, n])
string.len(s)
string.lower(s)
string.match(s, pattern [, init])
string.pack(fmt, v1, v2, ...)
string.packsize(fmt)
string.rep(s, n [, sep])
string.reverse(s)
string.sub(s, i [, j])
string.unpack(fmt, s [, pos])
string.upper(s)
table.concat(list [, sep [, i [, j]]])
table.insert(list, [pos,] value)
table.move(a1, f, e, t [,a2])
table.pack(...)
table.remove(list [, pos])
table.sort(list [, comp])
table.unpack(list [, i [, j]])
tonumber(e [, base])
tostring(v)
type(v)
utf8.char(...)
utf8.charpattern
utf8.codepoint(s [, i [, j]])
utf8.codes(s)
utf8.len(s [, i [, j]])
utf8.offset(s, n [, i])
xpcall(f, msgh [, arg1, ...])

```
### basic & string extension ###
```
sleep(s)
msleep(ms)
platformInfo() -> string
strTrim(s) -> string
strTrimLeft(s) -> string
strTrimRight(s) -> string
strTrimEx(s, chstr) -> string
strTrimLeftEx(s, chstr) -> string
strTrimRightEx(s, chstr) -> string
strReplace(s, find, replace) -> string
strRelaceAll(s, find, replace) -> string
strLeft(s, n) -> string
strRight(s, n) -> string
strMid(s, pos, n) -> string
strAreEqual(s1, s2, [case_sensitive = true]) -> boolean
strContains(s, contain, [case_sensitive = true]) -> boolean
strCompare(s1, s2, [case_sensitive = true]) -> number
strStartWith(s, start, [case_sensitive = true]) -> boolean
strEndWith(s, end, [case_sensitive = true]) -> boolean
strJoin(t, del) -> string
strSplit(s, del, [limit = 0]) -> table
strSplitEx(s, del, start_flag, end_flag, [limit = 0]) -> table

```
### file ###
```
file.readTextFile(file) -> string
file.writeTextFile(file, str, [append = false]) -> boolean
file.createBinaryFile(file, size, bval) -> boolean
file.readBinaryFile(file, buf, size, [streamoff = 0], [seekdir = 0]) -> boolean
file.writeBinaryFile(file, buf, size, [append = false]) -> boolean
file.overwriteBinaryFile(file, buf, size, [streamoff = 0], [seekdir = 0]) -> boolean
file.fileSize(file) -> number 
file.fileExtension(file) -> string
file.fileBaseName(file) -> string
file.fileCopy(srcfile, destfile, [fail_if_exist = true]) -> boolean
file.setCurrentPath(path) -> boolean
file.currentPath() -> string
file.appPath() -> string
file.relativePathToAbsolutePath(path) -> string
file.isPathExists(path) -> boolean
file.isPathDir(path) -> boolean
file.isPathFile(path) -> boolean
file.isPathEmpty(path) -> boolean
file.pathRemoveAll(path)
file.pathRemove(path) -> boolean
file.pathRename(oldname, newname) -> boolean
file.splitPathname(file) -> string (directory), string (file)
file.mkDir(path) -> boolean
file.findFilesInDir(path, [ext = ""]) -> table
file.findPathInDir(path) -> table
file.findFilesInDirRecursively(path, [ext = ""]) -> table

```
### memory ###
```
memory.createMemory(size) ->  LuaObject (memory)
memory.offset(p, offset) -> userdata
memory.memset(p, v, len)
memory.memcpy(pd, ps, len)
memory.memmove(pd, ps, len)
memory.strcpy(pd, [ps, string])
memory.memstr(p, len) -> string
memory.tostring(p) -> string
memory.setUInt8(p, uint8)
memory.setUInt16(p, uint16)
memory.setUInt32(p, uint32)
memory.getUInt8(p)
memory.getUInt16(p)
memory.getUInt32(p)
memory.setBytes(p, ...)
memory.memobj.destroy()
memory.memobj.size() -> number
memory.memobj.clear()
memory.memobj.buf() -> userdata

```
### cfg ###
```
cfg.createTextCfg([file = '']) -> LuaObject (TextCfg)
cfg.textcfgobj.destroy()
cfg.textcfgobj.getCfgFile() -> string
cfg.textcfgobj.load(file)
cfg.textcfgobj.save([file = ''])
cfg.textcfgobj.getValue(key, defaultValue) -> string
cfg.textcfgobj.setValue(key, value)

```
### csv ###
```
csv.create([file = ""], [delimiter = ','], [enclosure = '"']) -> LuaObject (csv)
csv.csvobj.destroy()
csv.csvobj.read(file) -> boolean
csv.csvobj.write([file = ""]) -> boolean
csv.csvobj.empty() -> boolean
csv.csvobj.clear()
csv.csvobj.rows() -> number
csv.csvobj.cols() -> number
csv.csvobj.getCellValue(row, col) -> string
csv.csvobj.setCellValue(row, col, value) -> boolean
csv.csvobj.addRow(...) -> boolean

```
### net ###
```
net.createUdp([family = 1]) -> LuaObject (udp object)
net.createTcp([family = 1]) -> LuaObject (tcp)
net.createRaw([family = 1], protocol) -> LuaObject (raw-socket)
net.ipArrayToStr(family, p, len) -> string
net.ipStrToArray(family, s, p, len) -> userdata
net.htons(uint16) -> number
net.ntohs(uint16) -> number
net.htonl(uint32) -> number
net.ntohl(uint32) -> number
net.closeSocket(socket) -> number
net.udpobj.destroy()
net.udpobj.getSocket() -> number
net.udpobj.init() -> boolean
net.udpobj.isOk() -> boolean
net.udpobj.setBlock([block = true]) -> number
net.udpobj.bind(ip, port) -> boolean
net.udpobj.recvFrom() -> number, string (ip), number (port)
net.udpobj.sendTo([p, s], len, ip, port) -> number
net.udpobj.getRecvBuf() -> userdata
net.udpobj.close() -> boolean
net.tcpobj.destroy()
net.tcpobj.getSocket() -> number
net.tcpobj.init() -> boolean
net.tcpobj.isOk() -> boolean
net.tcpobj.setBlock([block = true]) -> number
net.tcpobj.bind(ip, port) -> boolean
net.tcpobj.listen(n) -> boolean
net.tcpobj.accept() -> number
net.tcpobj.connect(ip, port) -> boolean
net.tcpobj.clientRecv() -> number
net.tcpobj.clientSend([p, s], len) -> number
net.tcpobj.serverRecv(client_socket) -> number
net.tcpobj.serverSend(client_socket, [p, s], len) -> number
net.tcpobj.getRecvBuf() -> userdata
net.tcpobj.close() -> boolean
net.rawobj.destroy()
net.rawobj.getSocket() -> number
net.rawobj.init() -> boolean
net.rawobj.isOk() -> boolean
net.rawobj.setBlock([block = true]) -> number
net.rawobj.bind(ip, port) -> boolean
net.rawobj.recvFrom(buf, len) -> number, string (ip), number (port)
net.rawobj.sendTo([p, s], len, ip, port) -> number
net.rawobj.listen(n) -> boolean
net.rawobj.accept() -> string (ip), number (port) 
net.rawobj.connect(ip, port) -> boolean
net.rawobj.recv(sock, buf, len) -> number
net.rawobj.send(sock, [p, s], len) -> number
net.rawobj.close() -> boolean

```
### regex ###
```
regex.create(re, [flag = 0 (SingleLine=0x01, MultiLine=0x02, Global=0x04, IgnoreCase=0x08, RightToLeft=0x10, Extended=0x20)]) -> LuaObject (regex)
regex.regexobj.destroy()
regex.regexobj.compile(s)
regex.regexobj.match(s) -> boolean
regex.regexobj.search(s) -> boolean
regex.regexobj.getMatchedGroupCnt() -> number
regex.regexobj.getMatchedGroupByIndex(idx) -> string
regex.regexobj.getMatchedGroupByName(name) -> string

```
### thread (test) ###
```
thread.createThread(file, func, ...) -> LuaObject (thread)
thread.createMutex() -> LuaObject (mutex)
thread.createLock() -> LuaObject (lock)
thread.getThreadId() -> number
thread.sleep(s)
thread.msleep(ms)
thread.threadobj.destroy()
thread.threadobj.start([stack_size = 0]) -> boolean
thread.threadobj.join()
thread.threadobj.kill()
thread.mutexobj.destroy()
thread.mutexobj.lock()
thread.mutexobj.unlock()
thread.lockobj.destroy()
thread.lockobj.wait([reset = true])
thread.lockobj.timedWait([ms = 2000], [reset = true]) -> boolean
thread.lockobj.notify()

```
### process (test) ###
```
process.create() -> LuaObject (process)
process.executeProcess(cmdline, path) -> number
process.executeProcessAsyn(cmdline, path) -> boolean
process.processobj.destroy()
process.processobj.start(cmdline, path, input, output, file, func) -> boolean
process.processobj.kill()
process.processobj.input(str) -> boolean
```



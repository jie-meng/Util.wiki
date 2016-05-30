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
file:close()
file:flush()
file:lines(...)
file:read(...)
file:seek([whence [, offset]])
file:setvbuf(mode [, size])
file:write(...)
getmetatable(object)
io.close([file])
io.flush()
io.input([file])
io.lines([filename, ...])
io.open(filename [, mode])
io.output([file])
io.popen(prog [, mode])
io.read(...)
io.tmpfile()
io.type(obj)
io.write(...)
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
run(file)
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
file.fileExtension(file) -> string
file.fileBaseName(file) -> string
file.fileRename(oldname, newname) -> boolean
file.fileCopy(srcfile, destfile, [fail_if_exist = true]) -> boolean
file.splitPathname(file) -> string (directory), string (file)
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
file.mkDir(path) -> boolean
file.findFilesInDir(path, [ext = ""]) -> table
file.findPathInDir(path) -> table
file.findFilesInDirRecursively(path, [ext = ""]) -> table
```
### memory ###
```
memory.create(size) -> userdata (memory object)
memory.destroy(m)
memory.size(m) -> number
memory.clear(m)
memory.buf(m) -> userdata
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
```
### csv ###
```
csv.create(file, [delimiter = ','], [enclosure = '"']) -> userdata (csv object)
csv.destroy(c)
csv.read(c, file) -> boolean
csv.write(c, [file = ""]) -> boolean
csv.empty(c) -> boolean
csv.clear(c)
csv.rows(c) -> number
csv.cols(c) -> number
csv.getCellValue(c, row, col) -> string
csv.setCellValue(c, row, col, value) -> boolean
csv.addRow(c, ...) -> boolean
```
### net ###
```
net.ipArrayToStr(family, p, len) -> string
net.ipStrToArray(family, s, p, len) -> userdata
net.htons(uint16) -> number
net.ntohs(uint16) -> number
net.htonl(uint32) -> number
net.ntohl(uint32) -> number
net.udpCreate(family = 1) -> userdata (udp object)
net.udpDestroy(udp)
net.udpGetSocket(udp) -> number
net.udpInit(udp) -> boolean
net.udpIsOk(udp) -> boolean
net.udpSetBlock(udp, block) -> number
net.udpBind(udp, ip, port) -> boolean
net.udpRecvFrom(udp) -> number, string (ip), number (port)
net.udpSendTo(udp, [p, s], len, ip, port) -> number
net.udpGetRecvBuf(udp) -> userdata
net.udpClose(udp) -> boolean
net.tcpCreate(family = 1) -> userdata (tcp object)
net.tcpDestroy(tcp)
net.tcpGetSocket(tcp) -> number
net.tcpInit(tcp) -> boolean
net.tcpIsOk(tcp) -> boolean
net.tcpSetBlock(tcp, block) -> number
net.tcpBind(tcp, ip, port) -> boolean
net.tcpListen(tcp, n) -> boolean
net.tcpAccept(tcp) -> number
net.tcpConnect(tcp, ip, port) -> boolean
net.tcpClientRecv(tcp) -> number
net.tcpClientSend(tcp, [p, s], len) -> number
net.tcpServerRecv(tcp, client_socket) -> number
net.tcpServerSend(tcp, client_socket, [p, s], len) -> number
net.tcpGetRecvBuf(tcp) -> userdata
net.tcpClose(tcp) -> boolean
net.rawCreate(family = 1, protocol) -> userdata (raw-socket object)
net.rawDestroy(raw)
net.rawGetSocket(raw) -> number
net.rawInit(raw) -> boolean
net.rawIsOk(raw) -> boolean
net.rawSetBlock(raw, block) -> number
net.rawBind(raw, ip, port) -> boolean
net.rawRecvFrom(raw, buf, len) -> number, string (ip), number (port)
net.rawSendTo(raw, [p, s], len, ip, port) -> number
net.rawListen(raw, n) -> boolean
net.rawAccept(raw) -> string (ip), number (port) 
net.rawConnect(raw, ip, port) -> boolean
net.rawRecv(raw, sock, buf, len) -> number
net.rawSend(raw, sock, [p, s], len) -> number
net.rawClose(raw) -> boolean
net.closeSocket(socket) -> number

```
### regex ###
```
regex.create(re, [flag = 0]) -> userdata (regex object)
regex.destroy(re)
regex.compile(re, s)
regex.match(re, s) -> boolean
regex.search(re, s) -> boolean
regex.getMatchedGroupCnt(re) -> number
regex.getMatchedGroupByIndex(re, idx) -> string
regex.getMatchedGroupByName(re, name) -> string

```
### matrix ###
```
matrix.create(row, col, [type = 0]) -> userdata (matrix object)
matrix.destroy(m)
matrix.clear()
matrix.toString(m) -> string
matrix.rows(m) -> number
matrix.cols(m) -> number
matrix.get(m, i, j) -> number
matrix.set(m, i, j, v)
matrix.setElements(m, ...) -> boolean
matrix.empty(m) -> boolean 
matrix.square(m) -> boolean
matrix.elements(m) -> number
matrix.rank(m) -> number
matrix.determinant(m) -> number
matrix.invertable(m) -> boolean 
matrix.inverse(m) -> userdata (matrix object)
matrix.transpose(m) -> userdata (matrix object)
matrix.conjugate(m) -> userdata (matrix object)
matrix.adjoint(m) -> userdata (matrix object)
matrix.addScalar(m, s) -> userdata (matrix object)
matrix.subtractScalar(m, s) -> userdata (matrix object)
matrix.multiplyScalar(m, s) -> userdata (matrix object)
matrix.divideScalar(m, s) -> userdata (matrix object)
matrix.add(lhs, rhs) -> userdata (matrix object)
matrix.subtract(lhs, rhs) -> userdata (matrix object)
matrix.multiply(lhs, rhs) -> userdata (matrix object) 
matrix.getRow(m, i) -> number, number, ...
matrix.getCol(m, i)) -> number, number, ...
matrix.clone(m) -> userdata (matrix object)

```
### thread (test) ###
```
thread.create(file, func, ...) -> userdata (thread object)
thread.destroy(td)
thread.start(td, [stack_size = 0]) -> boolean
thread.join(td) -> boolean
thread.kill(td)
thread.mutexCreate() -> userdata (mutex object)
thread.mutexDestroy(mtx)
thread.mutexLock(mtx)
thread.mutexUnLock(mtx)
thread.lockCreate() -> userdata (lock object)
thread.lockDestroy(lock)
thread.lockWait(lock, [reset = true])
thread.lockTimedWait(lock, [ms = 2000], [reset = true]) -> boolean
thread.lockNotify(lock)
thread.multiLockCreate([lock_cnt = 1], [wait_all = true]) -> userdata (multi-lock object)
thread.multiLockDestroy(mlock)
thread.multiLockWait(mlock, [reset = true])
thread.multiLockTimedWait(mlock, [ms = 2000], [reset = true]) -> boolean
thread.multiLockNotify(mlock, idx)
thread.multiLockNotifyAll(mlock, idx) 
```
### process (test) ###
```
process.create() -> userdata (process object)
process.destroy(ps)
process.start(ps, cmdline, path, input, output, [file, func) -> boolean
process.kill(ps)
process.input(ps, str) -> boolean
process.executeProcess(cmdline, path) -> number
process.executeProcessAsyn(cmdline, path) -> boolean
```



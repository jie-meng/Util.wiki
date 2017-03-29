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

### util platform ###
```
util.platformInfo() -> string
```
### util string ###
```
util.strTrim(s) -> string
util.strTrimLeft(s) -> string
util.strTrimRight(s) -> string
util.strTrimEx(s, chstr) -> string
util.strTrimLeftEx(s, chstr) -> string
util.strTrimRightEx(s, chstr) -> string
util.strReplace(s, find, replace) -> string
util.strReplaceAll(s, find, replace) -> string
util.strLeft(s, n) -> string
util.strRight(s, n) -> string
util.strMid(s, pos, n) -> string
util.strAreEqual(s1, s2, [case_sensitive = true]) -> boolean
util.strContains(s, contain, [case_sensitive = true]) -> boolean
util.strCompare(s1, s2, [case_sensitive = true]) -> number
util.strStartWith(s, start, [case_sensitive = true]) -> boolean
util.strEndWith(s, end, [case_sensitive = true]) -> boolean
util.strJoin(t, del) -> string
util.strSplit(s, del, [limit = 0]) -> table
util.strSplitEx(s, del, start_flag, end_flag, [limit = 0]) -> table
```
### util file ###
```
util.readTextFile(file) -> string
util.writeTextFile(file, str, [append = false]) -> boolean
util.createBinaryFile(file, size, bval) -> boolean
util.readBinaryFile(file, buf, size, [streamoff = 0], [seekdir = 0]) -> boolean
util.writeBinaryFile(file, buf, size, [append = false]) -> boolean
util.overwriteBinaryFile(file, buf, size, [streamoff = 0], [seekdir = 0]) -> boolean
util.fileCopy(srcfile, destfile, [fail_if_exist = true]) -> boolean
util.fileSize(file) -> number 
util.fileExtension(file) -> string
util.fileBaseName(file) -> string
util.isTextFile(file) -> boolean
util.setCurrentPath(path) -> boolean
util.currentPath() -> string
util.appPath() -> string
util.relativePathToAbsolutePath(path) -> string
util.isPathExists(path) -> boolean
util.isPathDir(path) -> boolean
util.isPathFile(path) -> boolean
util.isPathEmpty(path) -> boolean
util.pathRemoveAll(path)
util.pathRemove(path) -> boolean
util.pathRename(oldname, newname) -> boolean
util.splitPathname(file) -> string (directory), string (file)
util.mkDir(path) -> boolean
util.findFilesInDir(path, [ext = ""]) -> table
util.findPathInDir(path) -> table
util.findFilesInDirRecursively(path, [ext = ""]) -> table

```
### util memory ###
```
util.newMemory(size) ->  LuaObject (Memory)
util.strcpy(pd, [ps, string])
util.memset(p, v, len)
util.memcpy(pd, ps, len)
util.memmove(pd, ps, len)
util.memOffset(p, offset) -> userdata
util.memContent(p, len) -> string
util.memToString(p) -> string
util.memSetUInt8(p, uint8)
util.memSetUInt16(p, uint16)
util.memSetUInt32(p, uint32)
util.memGetUInt8(p)
util.memGetUInt16(p)
util.memGetUInt32(p)
util.memSetBytes(p, ...)
util.memobj.delete()
util.memobj.size() -> number
util.memobj.clear()
util.memobj.buf([index = 0]) -> userdata
```
### util cfg ###
```
util.newTextCfg([file = '']) -> LuaObject (TextCfg)
util.textcfgobj.delete()
util.textcfgobj.getCfgFile() -> string
util.textcfgobj.load(file)
util.textcfgobj.save([file = ''])
util.textcfgobj.getValue(key, defaultValue) -> string
util.textcfgobj.setValue(key, value)

```
### util csv ###
```
util.newCsv([file = ""], [delimiter = ','], [enclosure = '"']) -> LuaObject (Csv)
util.csvobj.delete()
util.csvobj.read(file) -> boolean
util.csvobj.write([file = ""]) -> boolean
util.csvobj.empty() -> boolean
util.csvobj.clear()
util.csvobj.rows() -> number
util.csvobj.cols() -> number
util.csvobj.getCellValue(row, col) -> string
util.csvobj.setCellValue(row, col, value) -> boolean
util.csvobj.addRow(...) -> boolean
```
### util net ###
```
util.newUdpSocket([family = 1]) -> LuaObject (UdpSocket)
util.newTcpSocket([family = 1]) -> LuaObject (TcpSocket)
util.newRawSocket([family = 1], protocol) -> LuaObject (RawSocket)
util.ipArrayToStr(family, p, len) -> string
util.ipStrToArray(family, s, p, len) -> userdata
util.htons(uint16) -> number
util.ntohs(uint16) -> number
util.htonl(uint32) -> number
util.ntohl(uint32) -> number
util.closeSocket(socket) -> number
util.udpsocketobj.delete()
util.udpsocketobj.getSocket() -> number
util.udpsocketobj.init() -> boolean
util.udpsocketobj.isOk() -> boolean
util.udpsocketobj.setBlock([block = true]) -> number
util.udpsocketobj.bind(ip, port) -> boolean
util.udpsocketobj.recvFrom() -> number, string (ip), number (port)
util.udpsocketobj.sendTo([p, s], len, ip, port) -> number
util.udpsocketobj.getRecvBuf() -> userdata
util.udpsocketobj.close() -> boolean
util.tcpsocketobj.delete()
util.tcpsocketobj.getSocket() -> number
util.tcpsocketobj.init() -> boolean
util.tcpsocketobj.isOk() -> boolean
util.tcpsocketobj.setBlock([block = true]) -> number
util.tcpsocketobj.bind(ip, port) -> boolean
util.tcpsocketobj.listen(n) -> boolean
util.tcpsocketobj.accept() -> number
util.tcpsocketobj.connect(ip, port) -> boolean
util.tcpsocketobj.clientRecv() -> number
util.tcpsocketobj.clientSend([p, s], len) -> number
util.tcpsocketobj.serverRecv(client_socket) -> number
util.tcpsocketobj.serverSend(client_socket, [p, s], len) -> number
util.tcpsocketobj.getRecvBuf() -> userdata
util.tcpsocketobj.close() -> boolean
util.rawsocketobj.delete()
util.rawsocketobj.getSocket() -> number
util.rawsocketobj.init() -> boolean
util.rawsocketobj.isOk() -> boolean
util.rawsocketobj.setBlock([block = true]) -> number
util.rawsocketobj.bind(ip, port) -> boolean
util.rawsocketobj.recvFrom(buf, len) -> number, string (ip), number (port)
util.rawsocketobj.sendTo([p, s], len, ip, port) -> number
util.rawsocketobj.listen(n) -> boolean
util.rawsocketobj.accept() -> string (ip), number (port) 
util.rawsocketobj.connect(ip, port) -> boolean
util.rawsocketobj.recv(sock, buf, len) -> number
util.rawsocketobj.send(sock, [p, s], len) -> number
util.rawsocketobj.close() -> boolean
```
### util regex ###
```
util.newRegex(re, [flag = 0 (SingleLine=0x01, MultiLine=0x02, Global=0x04, IgnoreCase=0x08, RightToLeft=0x10, Extended=0x20)]) -> LuaObject (Regex)
util.regexobj.delete()
util.regexobj.compile(s)
util.regexobj.match(s) -> boolean
util.regexobj.search(s) -> boolean
util.regexobj.getMatchedGroupCnt() -> number
util.regexobj.getMatchedGroupByIndex(idx) -> string
util.regexobj.getMatchedGroupByName(name) -> string
```
### util thread ###
```
util.sleep(s)
util.msleep(ms)
```

### util cmdline ###
```
util.newCmdLineParser([is_case_sensitive=false], [params_del=' -'], [key_value_del=' '], [value_start_flag='"'],[value_end_flag='"'], [param_format_word=true]) -> LuaObject (CmdLineParser)
util.newCmdLineMaker([is_case_sensitive = false], [params_del = ' -'], [key_value_del = ' ']) -> LuaObject (CmdLineMaker)
util.cmdlineparserobj.delete()
util.cmdlineparserobj.isCaseSensitive() -> boolean
util.cmdlineparserobj.getCmd() -> string
util.cmdlineparserobj.getCmdLine() -> string
util.cmdlineparserobj.getRet() -> string
util.cmdlineparserobj.getContent() -> string
util.cmdlineparserobj.parse(cmdline) -> boolean
util.cmdlineparserobj.hasKey(key) -> boolean
util.cmdlineparserobj.removeKey(key)
util.cmdlineparserobj.getValue(key, [default_value = '']) -> string
util.cmdlinemakerobj.delete()
util.cmdlinemakerobj.isCaseSensitive() -> boolean
util.cmdlinemakerobj.getCmd() -> string
util.cmdlinemakerobj.setCmd(cmd)
util.cmdlinemakerobj.getCmdLine() -> string
util.cmdlinemakerobj.removeKey(key)
util.cmdlinemakerobj.addKeyValue(key, value)
util.cmdlinemakerobj.sort(key1, key2, ...)
```
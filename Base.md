This is the basic component of util library, all the other components based on this.

You can choose to use the macros _MSVC_, _BOOST_, _CPP11_ are based on your build environment.

Except definitions and common data types, basic components still contain following parts:

## Constants ##

Constants of utils were defined here.

## Memory ##

This is safety wrappers of C++ raw memory operations.

safeDelete(T*& ref_p) and safeDeleteArray(T*& ref_p) release heap object and set pointer to NULL

Class 'Memory' wrap heap memory create/operate/destroy with RAII.

## In ##

getInput() and getLine() read user input.

## Out ##

toString(const T& t) converts any object to std::string.

print(const char* fmt, ...) and printLine(const char* fmt, ...) write everything to stdout.

printMemory(char* buf, size_t bytes) print memory content to console.

## Base class ##

Some basic templates/classes were defined here:

- Interface
- Uncopyable
- Singleton
- NullType
- EmptyType
- Int2Type
- Type2Type
- Select
- ScopedFlag
- Exception

## String ##

Extensions of std::string.

## Time ##

Wrap <ctime> localtime/gmttime/mktime operations.

## platform ##

platformInfo() returns platform information with strings separated with ','.


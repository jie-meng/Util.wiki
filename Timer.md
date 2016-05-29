Platform independent Timer classes were provided in util::timer.

# Classes #

### Timer ###

util::Timer is implemented by util::WorkThread. Extends it and override run() method.

### TaskObjTimer ###

util::TaskObjTimer needs an object which has a run() method.

### TaskFuncTimer ###

util::TaskFuncTimer needs a function "UtilFunction\<void ()\>".
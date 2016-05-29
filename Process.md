Since process programming are totally different on Windows (CreateProcess) and Unix (fork & exec), util provide unified interface for process.

# Classes #

### Process ###

Create a process with a cmdline, get subprocess's stdin/stdout/stderr channel.

# Functions #

### int executeProcess(const std::string& cmdline, const std::string& cur_path = "") ###

Create process synchronize, returns subprocess's return code.

### bool executeProcessAsyn(const std::string& cmdline, const std::string& cur_path = "") ###

Create process asynchronize, returns whether create subprocess success or not.


Although BSD socket has unified interface on different platforms, some data structures and api are different, util::net provide unified interface for net programming.

# Classes #

### Socket ###

This is bsd socket wrapper class. You should always use DgramSocket or StreamSocket.

### DgramSocket ###

Udp socket.

### StreamSocket ###

Tcp socket.

# Functions #

### uint16_t u_htons(uint16_t value) ###
### uint16_t u_ntohs(uint16_t value) ###
### uint32_t u_htonl(uint32_t value) ###
### uint32_t u_ntohl(uint32_t value) ###
### uint64_t u_htonll(uint64_t value) ###
### uint64_t u_ntohll(uint64_t value) ###

### std::string ipArrayToStr(Family family, unsigned char* ip_byte_array, size_t len) ###
Convert ip array to string.
### unsigned char* ipStrToArray(Family family, const std::string& ip_str, unsigned char* ip_byte_array, size_t len) ###
Convert string ip to ip array.
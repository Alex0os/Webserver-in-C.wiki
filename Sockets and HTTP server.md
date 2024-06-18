## What are sockets?

Sockets are an abstraction of the complex connection system between 2 endpoints
on a network, allowing developers to create programs that can send and receive
information between systems, programs, applications and remote devices.

In C, the toolkit that facilitates the development of programs with sockets is
called "Berkeley sockets", which is a group of header files that provide a
series of functions, structs and values that allow the creation, manipulation
and implementation of sockets.

Within the programming constructs that "Berkeley sockets" (a.k.a "BSD sockets")
offer, there are 5 functions that are of interest right now (all of them
provided by "sys/socket.h"):

## 1. socket(int domain, int type, int protocol)

The "socket()" function is nothing more than an abstraction that creates the
socket itself. An endpoint where its connection protocol and other properties
can be defined within the arguments that you pass to the function. The values
that concern the project are:

* int domain: AF_INET --> Defines the domain family. AF_INET corresponds to the
  Ipv4 domain family. You can use AF_LOCAL to open a connection can be only 
  accessed locally.

* int type: SOCK_STREAM --> Defines the underlying comunication type (the
  way the data is transfer in the network). SOCK_STREAM sets it to TCP.

* int domain: defines the protocol of the socket. We already defined that with
  the 2 previous arguments, so we put 0 so the value doesn't compromise the
  defined parameters

The function returns a file descriptor, a non-negative integer that the
executed process that ran the function and then will interact with the socket
will use to get access to the socket.

### But at its core, what is a socket?

A socket is just a bunch of resources linked to the file descriptor that we
mentioned earlier, where you can find buffers, control blocks, data-streams and
other structures that will be used to receive and send information

2. bind()
3. listen()
4. accept()
5. send()


# What are sockets?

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
  defined parameters.

The function returns a file descriptor, a non-negative integer that the
executed process that ran the function and then will interact with the socket
will use to get access to the socket.

### But at its core, what is a socket?

A socket is just a bunch of resources linked to the file descriptor that we
mentioned earlier, where you can find buffers, control blocks, data-streams and
other structures that will be used to receive and send information.

## 2. bind(int socketfd, const struct sockaddr* addr, int addrlen)

This function is used to associate the created socket to an address and port
to be identified and found on the internet. It take 3 arguments.

* int socketfd: The socket file descriptor returned by the "socket()" function.

* const struct sockaddr* addr: A pointer to a kind of struct that is given by
  the same "socket.h" header file. There are 2 type of "sockaddr" structs:
  "sockaddr_in" and "sockaddr_in6" and it has to be chosen based on the domain
  family defined on the "socket()" function first argument. This project set
  the socket's domain family to IPv4, so the struct MUST be "sockaddr_in".

  This struct has 3 members:
    
    + sin_family: It specifies (again) the domain family. You have to assign
       the same value that you passed to the first argument in "socket()" 
       function.

    + sin_port: Assign the port of the socket. You must use the "htons()"
      function first to convert the byte order of the port number. Why? because
      the network uses a different arrange of bytes than the computer
      architecture does, so the information won't be able to be read.

    + sin_addr.s_addr = Is the member that assings the address. For
      convenience, INADDR_ANY is used.

* int addrlen: The size of the "sockaddr" struct used.

Whit this, the socket is *ready to be used and listen for requested connections*

## 3. listen(int socketfd, int backlog)

Given the socket descriptor and an non-negative integer as first and second
argument respectively, this function marks the socket as a passive one. A
passive socket is a socket that is set to receive and enqueue *incoming
connection requests*.

* int socketfd: As mentioned before, is the descriptor of the created and
  already set socket

* int backlog: It asigns the maxiamount of enqueued requests that will
  be left to wait while the socket is accepting or rejecting requests.

4. accept()
5. send()


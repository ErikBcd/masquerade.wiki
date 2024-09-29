The client is set up as a multithreaded architecture. 
Once started, the `ConnectIpClient.run()` function will start the threads that are used for communication with the QUIC server and the TUN device.
Threads are communicating by using `mpsc` channels.

![Client overview](https://github.com/ErikBcd/masquerade/blob/stable/doc/wiki/client_thread_comm.svg)
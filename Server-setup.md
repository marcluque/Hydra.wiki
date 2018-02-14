In case you might be wondering why I start out with the explanation of the server setup. In my opinion, first setting up the server makes more sense than starting off with the client setup.

# Step one:
Take a look at the raw base, that is used to set up the server:
```java
HydraServer server = new Server.Builder("localhost", 8888, new SampleProtocol())
                .bossThreads(2)
                .workerThreads(4)
                .option(StandardSocketOptions.TCP_NODELAY, true)
                .build();
```
The first thing one might notice is the usage of the builder-pattern. It is supposed to make the work with the server easier, as it allows the user to change configurations of the server with ease at any time. The builder returns an instance of the class [HydraServer](https://github.com/DataSecs/Hydra/blob/master/server/src/main/java/de/datasec/hydra/server/HydraServer.java). One probably would expect the builder to return an instance of type Server, but for convenience and "builder-pattern reasons" the HydraServer class concludes the most important methods the user needs.
The HydraServer gives you all the methods you need to work with the server. We are going to see more of that later.
The constructor of the nested Builder class in the Server class takes 3 parameters. They are not part of the builder-pattern methods because they are obligatory. The first and second parameter are obviously the local address and the port number the server is supposed to be bind to. The third parameter is a bit more interesting. Let's say for now that the protocol handles the packets that are send between the communicating opponents. So you are going to be responsible of registering your packets in the protocol. In case you would like to skip to the part of the wiki where the protocol is elaborated: [the protocol]().
So far we know about packets and how we create a packet class. So now it is time to understand how the communicating opponents know whether they received something and even distinguish what they received. The idea of a listener is very common and widely used, especially for networking. The purpose of a listener in this case is simply notifying the receiving opponent about a new packet.

# Step One:
There are 2 important classes for the usage of a listener. The first important class is the [Packet listener class](https://github.com/DataSecs/Hydra/blob/master/shared/src/main/java/de/datasecs/hydra/shared/protocol/packets/listener/HydraPacketListener.java). This class functions as a wrapper class for the listener that are supposed to be registered. The next important class is the [Packet handler annotation class](https://github.com/DataSecs/Hydra/blob/master/shared/src/main/java/de/datasecs/hydra/shared/protocol/packets/listener/PacketHandler.java). This annotation is used when you create your own listener class to tell Hydra about the methods that are intended to be used for a specific package.

# Step Two:
We now want to actually use this wrapper class and the annotation. Here is a [simple example](https://github.com/DataSecs/Hydra/blob/master/example/src/main/java/de/datasecs/hydra/example/client/ExampleClientPacketListener.java) of the usage of the wrapper class and the annotation.

```java
@PacketHandler
public void sampleListenerMethod(ExamplePacket examplePacket, Session session) {
   // Code here
}
```
In order to understand what the purpose of the annotation is we are going to look at the above example.
The method here can be called however you want, the only important thing are the parameters. These have to be in this exact order (packet class first, followed by the session class). ExamplePacket is a class that extends the Packet class and is used to determine which method is supposed to be called after rebuilding the packet. The session parameter provides the session the packet was sent with. This for example comes handy in case you would like to send a specific answer to the opponent who send that specific packet.
The last thing to remember is to use the wrapper class for the listener. This wrapper class allows you to register the listener to the [protocol of Hydra](https://github.com/DataSecs/Hydra/wiki/The-protocol), thus it is essential.
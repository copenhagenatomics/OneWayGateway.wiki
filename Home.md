The [UdpToHttpGateway](https://github.com/copenhagenatomics/OneWayGateway/tree/main/UdpToHttpGateway) forwards https(s) requests received via a 1 way / ipv4 UDP only communication link.

Currently we have an arm64 Debian 12 build that can you can run on a raspberry pi. To run it:

```
wget https://carelease.blob.core.windows.net/onewaygateway/udptohttpgateway-0.2.1.zip && unzip udptohttpgateway-0.2.1.zip -d udptohttpgateway && cd udptohttpgateway && chmod +x configure.sh
sudo ./configure.sh
```

The first line downloads and unpacks the app, and the second line installs it as a systemd service and starts it.
By default it allows forwarding requests from all network interfaces, so it is recommended to update the EndPoint in its configuration file at /usr/local/sbin/udptohttpgateway/appsettings.json. It should be set to IP of the network interface connected to the 1 way communication link, so that only UDP packets coming via the link are processed.

**Important regarding https support:** In the current gateway version, the https request is in plain text when sent via the 1 way communication link to the gateway, so https only protects the communication between the gateway and the end destination of the request. Depending on your use case, you may need to use additional mechanisms to protect the data while in transit via the 1 way communication link.

**Sending data**
To send the http(s) requests across, the client application and/or the device network stack, must utf8 encode the request into an ipv4 UDP packet and send it via the one way communication link to the gateway running on a device on the other side of the link.

If you are using .net, you can use the [UdpToHttpGateway.Client](https://www.nuget.org/packages/UdpToHttpGateway.Client) nuget package for this. It comes with a handler, so you can use the HttpClient as usual: `new HttpClient(new SendViaUdpGatewayMessageHandler(gatewayIpEndpoint))`. Since the communication is 1 way, it can not know what ends up happening with the request on the other side, so it always responds with `new HttpResponseMessage(HttpStatusCode.OK)` after sending the UDP packet.
# Use of Google Proto3's

Communication between the pas server and its front end client (or middleman) is accomplished using Google's protocol buffers version 3. These are used in place of XML and json, etc. 

The protos themselves are located in protos/commands.proto.

## Framing

In order to send structured data using a streaming transport such as TCP, you must manually implement framing in some way. In pas the following method is used...

### From client to pas

1. Send an unsigned int (32 bits) in binary form to pas. This is the number of bytes of proto you are about to send.
2. Check for error.
3. Send the proto string. It should be the same number of bytes as specified by the binary length sent in step 1.
4. Check for error.

### Receiving from pas back at the client.

The same steps except instead of send() you are using recv() - expressed in terms of Berkeley sockets.

### In both cases

The proto string does not have to be endian aware but the binary length does. You must use your equivalent of htonl and ntohl to ensure the binary value intended is sent and received.

### Code example

This is transmitting a serialized protocol buffer.

    static void SendPB(string & s, int server_socket)
    {
        assert(server_socket >= 0);

        size_t length = s.size();
        size_t ll = length;
        LOG2(_log_, to_string(length), VERBOSE);

        length = htonl(length);
        size_t bytes_sent = send(server_socket, (const void *) &length, sizeof(length), 0);
        if (bytes_sent != sizeof(length))
            throw LOG2(_log_, "bad bytes_sent for length", FATAL);
        LOG(_log_, to_string(bytes_sent));

        bytes_sent = send(server_socket, (const void *) s.data(), ll, 0);
        if (bytes_sent != ll)
            throw LOG2(_log_, "bad bytes_sent for message", FATAL);
        LOG2(_log_, to_string(bytes_sent), VERBOSE);
    }

Here is similar code for receiving a protocol buffer:

    size_t length = 0;
    bytes_read = recv(socket, (void *) &length, sizeof(length), 0);
    if (bytes_read != sizeof(length))
        throw LOG2(_log_, "bad recv getting length: " + to_string(bytes_read), FATAL);
    LOG2(_log_, "recv of length: " + to_string(length), VERBOSE);
    string s;
    length = ntohl(length);
    s.resize(length);
    bytes_read = recv(socket, (void *) &s[0], length, 0);
    if (bytes_read != length)
        throw LOG2(_log_, "bad recv getting pbuffer: " + to_string(bytes_read), LogLevel::FATAL);
    if (!CommandProcessor(socket, s, dacs, ndacs))
        break;

Both of the above snippets come from connection_manager.cpp.

Once you have received a protocol buffer you must decode its type. Its type must be known before you can deserialize the full message completely. To do so, first sniff it. That is, decode it into a minimal protocol buffer - one containing only its type.

    GenericPB g;
    g.ParseFromString(s);

Now you can check g's type to know what else to do. For example:

    SelectQuery c;
    if (!c.ParseFromString(s))
        throw LOG2(_log_, "select failed to parse", FATAL);

You can now access all the fields in c using their proper getter and setter.

## Using protos in general in pas

All pas protos begin with an integer type chosen from a specific set of values. These values are reflected at the top of the protos file. This type first must be the first item in any pas compatible proto. Also, if the contents of the type field does not match any enum, the buffer will be / should be ignored.

This type field is how you and pas tell commands apart.

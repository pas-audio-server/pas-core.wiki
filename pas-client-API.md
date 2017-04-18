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

### From pas back at the client.

The same steps except instead of send() you are using recv() - expressed in terms of Berkeley sockets.

### In both cases

The proto buffer string does not have to be endian-aware but the binary length does. You must use your equivalent of htonl and ntohl to ensure the binary value intended is sent and received.

### Code example

This is transmitting a serialized protocol buffer. That is, it is assumed that the protocol buffer you wish to send is already found in string s. Remember, the string type is used only as a container. The contents are not strings. 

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

## Using protos in general in pas

All pas protos begin with an integer type chosen from a specific set of values. These values are reflected at the top of the protos file. This type first must be the first item in any pas compatible proto. Also, if the contents of the type field does not match any enum, the buffer will be / should be ignored.

This type field is how you and pas tell commands apart.

Here is the pas protocol buffer specification for the simplest message, the GenericPB discussed below:

    message GenericPB {
        Type type = 1; 
    }

What looks like an assignment to *type* isn't. All members have their ordinal position specified. 'type' is the first member of GenericPB.

*Type* is an enum contained in the commands.proto.

## Receiving an unknown protocol buffer

*This bit applies if you have no idea what kind of proto buffer you're receiving next. Typically clients do not have this problem as pas's response to you should be documented here.*

Once you have received a protocol buffer you must decode its type. Its type must be known before you can deserialize the full message completely. To do so, first sniff it. That is, decode it into a minimal protocol buffer - one containing only its type.

    GenericPB g;
    g.ParseFromString(s);

Now you can check g's type to know what else to do. For example:

    if (g.type() == SELECT_QUERY) {
        SelectQuery c;
        if (!c.ParseFromString(s))
            throw LOG2(_log_, "select failed to parse", FATAL);

You can now access all the fields in *SelectQuery c* using their proper getters and setters.

## Receiving an expected protocol buffer

If you know what type to expect, feel free to deserialize it directly into the specific message type you expect. It would be wise, however, to err on the safe side and check the type field anyway.

## Worked examples

Please see client/client.cpp and curses/client.cpp to see actual sample clients. 

# Message architecture

Originally, every kind of object (proto) is defined separately. For example:

    // This is a send type.
    // A OneInteger is expected back.
    message TrackCountQuery {
        Type type = 1; 
    }

    // This is a send type.
    // A OneInteger is expected back.
    message ArtistCountQuery {
        Type type = 1; 
    }

In gaining more experience with proto3 we noticed this is gratuitous. See how the structure of both messages are the same? In fact, they are identical to the GenericPB discussed above. We observe that the only thing really necessary to distinguish messages from one another is the value in the *type* enum.

Going forward we will use generically named messages depending upon the type field to distinguish them. You have to set the type regardless, so there is no extra work. For example, both the *TrackCountQuery* and the *ArtistCountQuery* can be replaced with the *GenericPB*. Also, notice that the return expected by both of these is the same generically named *OneInteger* whose definition follows:

    message OneInteger {
        Type type = 1; 
        uint64 value = 2;
    }

## Variadic messages

Sophisticated data types are handled using proto3 *repeated* and *map* type. These are analogous to arrays and, well, maps. Learning to use these is not straightforward. Fortunately, this is documented here to short circuit the joys of discovery.

Let us examine two messages:

    message Row {
        Type type = 1;
        map <string, string> results = 2;
    }

    message DacInfo {
        Type type = 1;
        repeated Row row = 2;
    }

A *Row* is well suited for returning the rows of a database in which every column is identified by a *key* in the *map*.

A *DacInfo* contains an array of *Row*.

Here is complete c++ code illustrating building these things:

    case Type::DAC_INFO_COMMAND:
    {
       SelectResult sr;
       sr.set_type(SELECT_RESULT);
       LOG2(_log_, "SELECT_RESULT", CONVERSATIONAL);
       for (int i = 0; i < ndacs; i++)
       {
            if (acs[i] == nullptr)
                continue;

            Row * r = sr.add_row();
            LOG2(_log_, nullptr, VERBOSE);
            r->set_type(ROW);
            google::protobuf::Map<string, string> * result = r->mutable_results();
            LOG2(_log_, nullptr, VERBOSE);
            (*result)[string("index")] = to_string(i);
            (*result)[string("name")] = acs[i]->HumanName();
            (*result)[string("who")] = acs[i]->Who();
            (*result)[string("what")] = acs[i]->What();
            (*result)[string("when")] = acs[i]->TimeCode();
            LOG2(_log_, nullptr, VERBOSE);
        }
        if (!sr.SerializeToString(&s))
            throw LOG2(_log_, "t_c could not serialize", FATAL);
        LOG2(_log_, nullptr, VERBOSE);
        SendPB(s, socket);
    }
    break;

Here is complete code receiving this message (from the *curses* client):

    SelectResult sr;
    if (!sr.ParseFromString(s)) {
        throw string("dacinfocomment parsefromstring failed");
    }
    for (int i = 0; i < sr.row_size(); i++) {
        Row r = sr.row(i);
        google::protobuf::Map<string, string> results = r.results();

        dac_name = results[string("name")];
        // not germane
        string g = results[string("who")];
        // not germane
        g = results[string("what")];
        // not germane
        waddstr(bottom_window, results[string("when")].c_str());
    }

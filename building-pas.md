This being Linux, building from source seems unavoidable. Sigh.

0. Get git. 

`apt-get install git`

1. Close the repository.

`git clone https://github.com/pkivolowitz/pas.git`

2. Get the mysql c++ connector.

`apt-get install libmysqlcppconn-dev`

3. Get Google Protocol Buffers (proto3) located here:

`https://github.com/google/protobuf/releases/tag/v3.0.0`

Ubuntu comes with protoc2. You need protoc3.

One way to resolve this is by removing protoc2.

You'll need to download a cpp and an ARCH archive for proto3. When you get the missing this and that, recursively copy the src includes over to where you put the includes for proto.

This entirely sucks and is so typical of Linux.

4. Get go.

`apt-get install golang-go`

5. Set $GOPATH, typically ~/go.

`cd`
`mkdir go`
`export GOPATH=~\go`

6. Get go helpers

`go get -u github.com/golang/protobuf/protoc-gen-go`

7. Get libpulse-dev

`apt-get install libpulse-dev`

8. Get libavcodev

`apt-get install libavcodec-dev`

9. Get libavformat

`apt-get install libavformat-dev`

10. Seriously reconsider why anyone would develop on Linux.

11. Just try to find the right version of libprotodev. I dare you.

12. Give up on installing proto3 manually - just compile it from source.

Follow directions here:

`https://github.com/google/protobuf/blob/master/src/README.md`

13. Have dinner. It takes forever to build proto3 from source.

Wait. You can't leave your terminal. Have dinner at your terminal.

14. Go out for drinks. It takes forever to build proto3 from source.

Wait. You can't leave your terminal. Have drinks at your terminal.

15. Reconsider why anyone develops on Linux.



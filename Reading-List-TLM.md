# Telemetry Reading List

Broadly speaking, projects under telemetry will concern themselves with networking (TCP, UDP), preparing data to be read and sent over a network, and GUI (graphical user interface) design.

These resources should make you failiar with React, Java and C++, which are the main technologies used at the moment.

## React

- Go through [the official React tutorial](https://reactjs.org/tutorial/tutorial.html) and have a working version of the tic tac game.
- Read [React Hooks documentation](https://reactjs.org/docs/hooks-intro.html) and familiarise yourself with it, as this is the main way we use React in HYPED.
- Have a look at the [code base](https://github.com/Hyp-ed/mission-control-2021/tree/master/frontend).

## Java Spring

- If you don't already have experience with Java, try to find a suitable tutorial on Youtube, learn the basics and practise until you are comfortable using it.
- Read about [websockets](https://blog.teamtreehouse.com/an-introduction-to-websockets), as this is how GUI communicates with the backed (base-station).
- Read about [using WebSocket](https://spring.io/guides/gs/messaging-stomp-websocket/), as it will almost fully cover our use case of the Java Spring framework.
- Have a look at the [code base](https://github.com/Hyp-ed/mission-control-2021/tree/master/src/main).

## Networking

- Networking requires some knowledge of C++, which you should acquire from workshops that will be organised for the entire Software Team.
- Watch [these videos](https://www.youtube.com/playlist?list=PLowKtXNTBypH19whXTVoG3oKSuOcw_XeW) on networking.
  - Excellent introduction to how networking works all the way from voltages over a wire to the basics of TCP
  - Quite a few videos, we suggest watching one or two a day.
- Read [this page](https://en.wikibooks.org/wiki/Communication_Networks/TCP_and_UDP_Protocols#Connection-Oriented_vs_Connectionless) about TCP and UDP.
  - Read the first few paragraphs about TCP (the part that gives the general overview of TCP, stop before TCP Header Structure).
  - Read the first few paragraphs about UDP (stop before UDP Header Structure).
- Read [this page](https://beej.us/guide/bgnet/html//index.html#what-is-a-socket) (until "Jumping from IPv4 to IPv6") about sockets and IP adresses in C++ and more networking stuff.
- Have a look at the C++ part of the [code base](https://github.com/Hyp-ed/hyped-2022/tree/develop/src/telemetry).

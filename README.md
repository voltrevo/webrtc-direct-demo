# webrtc-direct-demo (retired)

This demo showed a browser connecting straight to a server by IP address and certificate hash, with no domain, no
certificate authority and no signalling server. It used libp2p's
[WebRTC Direct](https://github.com/libp2p/specs/blob/master/webrtc/webrtc-direct.md) transport (a Node `js-libp2p`
server and a browser app), and ran a chat with end-to-end encrypted DMs and a small Ethereum block explorer on top.

It has been retired, and its demo server is gone. Its successor is
**[KPS (Key Pinned Streams)](https://github.com/ethereum/kps)**: the same idea as a small library, with one address
(`<ip>:<port>:<certhash>`) that works from browsers over WebRTC and from native code over QUIC. The chat and explorer
live on as the [KPS demo](https://ethereum.github.io/kps/).

For WebRTC Direct itself, see the
[libp2p spec](https://github.com/libp2p/specs/blob/master/webrtc/webrtc-direct.md).

The code is left here for reference: [`server/`](server/) and [`server-go/`](server-go/) are the servers, [`web/`](web/)
the browser app. The GitHub Pages site now shows a short retirement note ([`retired/`](retired/)).

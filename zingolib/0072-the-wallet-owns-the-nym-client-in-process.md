# The wallet owns the Nym client in process

## Status

proposed

Ruled in session 2026-12-03, pending review, a measurement, and
implementation. The measurement named under "Open" is a gate: this
record does not become accepted before it.

Supersedes
[ADR-0049](0049-every-transport-comes-from-a-long-lived-host.md) (no
host remains to supply a transport). Amends
[ADR-0011](0011-nym-mixnet-transmission.md) (the consumption model, the
runtime boundary, and the confinement of `ring` to the proxy),
[ADR-0026](0026-mixnet-capability-compiles-by-default.md) (the `nym`
feature is no longer light),
[ADR-0041](0041-a-platform-typed-mixnet-session-acquires-every-transport.md)
(no platform host acquires a transport), and
[ADR-0054](0054-the-binding-layer-lives-beside-the-surface-it-wraps.md)
(the Binding Layer is one UniFFI crate).

## Context

The wallet reaches the mixnet across a runtime boundary. A separate
artifact runs the Nym client and opens a SOCKS5 listener on the loopback
interface, and the wallet dials that listener. On desktop the artifact
is a child process that the wallet spawns and supervises. On mobile it
is a second UniFFI component that the application hosts, and the
application carries the listener's address into the wallet.

Two constraints forced that shape, and ADR-0011 records both. The
`nym-sdk` stack and the Zcash cryptography stack could not share one
`Cargo.lock`, so the Nym client could not link into the wallet. A mobile
application cannot spawn a subprocess, so the boundary had to be one
that a child process or an application host could each supply.

The first constraint is gone. ADR-0011's amendment of 2026-10-21
records that one lockfile now holds both stacks. The second constraint
argues for an in-process client and not against one: the iOS Prebuilt
Bundle already links the wallet crate and the Nym stack into one
archive, and the Android application already loads the Nym stack into
its own process as a shared library. ADR-0049 states that mobile "has
no subprocess to isolate into".

The boundary now costs more than it buys. Every mobile consumer must
write a host in its RN Bridge. The Unattached state exists because a
platform start can fail outside the wallet. A desktop consumer that
links the crate, such as zingo-pc, must bundle, sign, and spawn a
binary to have a mixnet. The loopback listener is reachable by every
other process on the device.

The Nym project's guide for Zcash wallets no longer recommends the
SOCKS5 client. It recommends `nym-smolmix`, a crate that carries TCP
through the mixnet in process, and it lists the SOCKS5 client as the
choice for "legacy apps with SOCKS support".

## Decision

1. **The wallet owns the Nym client in process, on every platform.** No
   child process, no application-serviced host, and no loopback
   listener remains. The attach entries, the liveness probe of a
   foreign endpoint, and the host-death event leave zingolib.

2. **`nym-smolmix` carries the wallet's TCP through the mixnet.** It
   replaces the SDK's SOCKS5 client. This is a ratified exception to
   the rule against new dependencies, for the crate and for what it
   brings beneath it. The crate is pinned with `=` in the cohort of the
   other Nym crates.

3. **The wallet resolves a mixnet destination's hostname itself,
   through the tunnel.** `nym-smolmix` dials a socket address and never
   a hostname. The wallet's existing resolver runs over DoH or DoT,
   dialed through the tunnel, to a resolver whose address is a literal
   held as a named constant. A lookup for a mixnet destination never
   travels on nakednet, and it refuses when the tunnel is not ready.

4. **An Exit Node is a node that declares the IP Packet Router role.**
   The Network Requester no longer qualifies a node. Recorded
   convictions are discarded, because they describe a service the
   wallet no longer contacts. No build offers both kinds.

5. **The Nym stack stays behind the `nym` feature.** zingolib's `nym`
   feature forwards to `zl-netutils`. A build without the feature
   compiles no Nym crate and runs on nakednet.

6. **`zl-netutils` owns the Nym client.** It exposes a tunnel and a
   connector, and it classifies a tunnel's failures in its own
   taxonomy. zingolib keeps roles, pools, and routes, and it holds an
   opaque MixnetConduit. The word "Nym" is spoken inside `zl-netutils`
   alone. The seam rule of the glossary then names a crate boundary
   where it named a socket.

7. **A client's death is found on use, and by the probe that exists.**
   A dial or a read that fails with a tunnel error is that client's
   death. It convicts the exit and births a successor. The Session
   Indexer exit's client keeps its periodic probe. `zl-netutils` joins
   each tunnel's tasks, so a panic inside the Nym stack is the same
   typed death. No client sends a heartbeat. One death event remains.

8. **The mixnet is never a precondition for running.** Every consumer
   keeps a nakednet build and a nakednet session. `GrpcIndexer` keeps a
   direct dial path that involves no Nym code, and the tunnel connector
   is an alternative beside it.

9. **The rules of consent, policy, and boot do not change.** The
   Transmit policy stays a per-session choice that is never persisted.
   The price fetch and the probe stay mixnet-only. Boot proves one exit
   for each role, as ADR-0071 rules. A user who names their own indexer
   reaches it off the mixnet by the Transmit policy, and the mixnet
   still carries that session's non-indexer traffic.

10. **Both transports may stand in the tree during the work, and never
    at run time.** Each consumer moves in one pull request. No mobile
    consumer pins a Published Commit that lies between the wallet's
    switch and the Binding Layer's switch.

The consumers this decision must keep working are zingo-mobile, Edge,
zingo-pc, zingo-cli, and the two delegators. They reach zingolib
through two surfaces, the Rust crate and the Prebuilt Bundle.

## Considered options

**Keep the SOCKS5 client and move it in process.** This removes the
host and the second artifact, and it leaves the wallet dialing a
loopback listener. It was rejected because the listener stays reachable
by other processes, and because the stack would rest on the client that
the Nym project calls legacy.

**Speak the SOCKS5 request protocol in process, without the listener.**
This adds no dependency and keeps the Network Requester exits. It was
rejected because zingolib would maintain a client of a protocol that
the SDK does not publish as a surface.

**Build TCP over the SDK's raw IP stream.** The SDK's `IpMixStream` is
in the dependency graph already. It was rejected because the wallet
would then own a TCP stack, which is what `nym-smolmix` is.

**Keep the supervised child on desktop.** A panic in the Nym stack
would then end a child and not the wallet. It was rejected because the
attach entry, the liveness probe, and the host-death event would all
stay in the library, so the boundary would survive wherever the crate
is linked.

**Make the Nym stack an unconditional dependency.** Every `cfg` fork
would disappear. It was rejected because it removes the nakednet-only
build, it links the stack into every consumer, and it denies a host
application that brings its own mixnet the means to avoid a second one.

**Carry both exit kinds for a time.** It was rejected because the
Network Requester path needs the SOCKS5 client, and with it the
listener.

**Resolve hostnames by plain DNS through the tunnel, or on nakednet.**
Plain DNS shows the exit each query in clear text. Nakednet resolution
tells the local network which indexer the wallet is about to reach
through the mixnet, and it is forbidden.

**A heartbeat through every tunnel.** It finds an idle death sooner. It
was rejected because it gives every role a regular timing signature
that the wallet does not emit today.

**Give a user's own indexer a stored property, or change which exits
boot proves under the nakednet policy.** Both were considered for a
user whose indexer no exit can reach. They were rejected for this
record. That user is not the main case, and the defect they meet exists
today and does not depend on where the Nym client runs. It is tracked
as an issue.

**One atomic change.** It was rejected because it would exceed any
reviewable size, and because the coverage of the new exit kind would be
learned only after the work was done.

## Consequences

The Binding Layer becomes one UniFFI crate. Each Prebuilt Bundle
carries one native library and one Binding Set, and the Android bundle
no longer ships a proxy library. The RN Bridge owns nothing beyond
marshalling. The glossary's Mobile platform entry retires, and its
Binding Layer, Prebuilt Bundle, RN Bridge, Exit Node, and seam rule
entries change. Each glossary change lands with the pull request that
makes it true.

`LightClient` loses `attach_mixnet` and `enable_mixnet_via_host`. This
breaks consumers that call them, and the CHANGELOG records it. One
entry that turns the mixnet on remains.

A consumer that links the crate with `features = ["nym"]` receives a
working mixnet from that line alone. zingo-pc and the desktop delegator
no longer need a bundled proxy binary.

The `nym` feature of zingolib now compiles the whole Nym stack. The
cost argument of ADR-0026 no longer holds, though its ruling does: the
capability compiles by default in zingo-cli, and activation stays a
runtime consent. The continuous-integration feature sweep excludes
`nym` for zingolib as it does for `zl-netutils`.

`ring` enters the wallet binary of every build that turns `nym` on.
ADR-0011 confined it to the proxy. The exception stands, and its scope
widens to the `nym` feature of the wallet.

A panic in the Nym stack now occurs inside the wallet's process on
desktop, where a restartable child once contained it. The profiles keep
the unwind panic strategy, so a panic inside a task ends that task.
Mobile has always run this risk.

The price fetch leaves `reqwest`, which cannot dial through a caller's
stream. It moves to the HTTP client that `zl-netutils` already uses for
the indexer. `reqwest`, `tokio-socks`, the `socks5-transmit` and
`socks5-fetch` features, the `nym-proxy` binary, and the proxy shim
crate leave the tree when the last consumer has moved.

Every recorded conviction is lost once, at the change of exit kind.

A host application that carries its own Nym stack can build the Binding
Layer's crate without `nym`. Whether Edge is such a host is not
verified.

## Open

**The measurement.** No one has measured how many nodes declare the IP
Packet Router role, how quickly they prove, or which indexer ports
their exit policies relay. The `birth-trial` workbench tool gains a
mode that measures this, before any wallet code moves. If the coverage
is too thin, decision 2 reopens.

**Panics outside tasks.** It is not established whether a panic on a
thread that the Nym stack starts outside the async runtime can end the
process. A test against the real stack settles it.

**The stability of `nym-smolmix`.** Its documentation warns that its
interface "may still change between minor releases". The `=` pin holds
a build steady, and each upgrade of the Nym cohort is a deliberate act.

**The order of work.** The upgrade of the Nym crates to 3.0.1 comes
first, since `nym-smolmix` requires it. Then follow the measurement,
this record's acceptance, the tunnel and connector in `zl-netutils`,
the wallet's switch, the Binding Layer's switch, and the deletion of
the old transport.

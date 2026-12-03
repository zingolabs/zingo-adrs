# A birth binds one declared exit, and its first task proves it

## Status

proposed

Ruled in session 2026-12-02, pending review and implementation.

Supersedes
[ADR-0035](0035-the-acquisition-race-speaks-the-literatures-vocabulary.md)
(no acquisition is raced, so its vocabulary names nothing live). Amends
[ADR-0043](0043-a-survey-proves-its-exit-with-a-sentinel.md) (the
Sentinel is an arbiter and never a gate),
[ADR-0044](0044-a-client-proves-its-exit-before-its-first-role.md) (the
first task is the proof),
[ADR-0045](0045-boot-proves-four-exits-and-assigns-them-by-role.md)
(boot births one client per role and holds no spare), and
[ADR-0041](0041-a-platform-typed-mixnet-session-acquires-every-transport.md)
(a platform host starts a transport over the one exit the session drew).

## Context

Records 0043 to 0049 reason from one measurement: a quarter to a third
of Exit Node draws carried nothing. The measurement was correct and its
cause was misread. Exit Node discovery admitted every described node
that published a network requester address, and every Nym node
publishes one. A census of the Nym directory on 2026-12-02 counted 906
such nodes, of which 254 did not declare the exit role. The silent
draws were draws of nodes that were never exits.

zingolib#3275 restricted discovery to nodes that declare the exit role.
With the restriction in place, 30 live births of 30 carried the
Sentinel. The dated corrections to the five records that state the rate
landed with zingo-adrs#71.

Four mechanisms were built to absorb the misread rate, and each
outlived its cause.

The Acquisition Race drew a Clutch of four reservations and raced a
connect attempt over them under a hedged launch policy. The desktop
session had already stopped using it: a birth draws one reservation and
hands the proxy a one-exit list, so its race has one arm. The mobile
host still ran the race, over four exits that it discovered for itself
and that the session's Exit Pool never reserved, which is outside the
reservation invariant ADR 0041 promises every platform.

The birth Sentinel made every proving birth complete a round trip to a
public address before it took work. The probe gated healthy births to
detect the unhealthy quarter.

The health index remembered proof as well as failure. A proven exit was
preferred by later draws, a later client could inherit the proof, a
fifth routing mode named a client up on inherited proof, and a deadline
fired the Sentinel when inherited proof aged out. The preference also
contradicted the reservation's own statement that the draw is uniform.

The spare exit was a third client that boot proved and held so that a
failing role would cost no birth. No code ever took the spare up. Each
session ran an idle mixnet client for its whole life, and boot refused
the session when that client could not be proven.

Beneath all four sat the mislabeling itself. The glossary defined an
Exit Node as an exit gateway together with its network requester, which
is the reading that admitted the non-exits. The identity type could be
minted from any string, and two public constructors bound a proxy to
any text.

## Decision

**An Exit Node is a node that declares the exit role and publishes a
network requester.** The declaration is what makes a node an exit. One
function reads a directory description and yields an identity, and it
is the only producer of identities from the directory. Discovery
carries the identity type from that function to the Exit Pool without
flattening it to text. The constructors that bind a proxy to an
arbitrary string become private.

**A birth draws exactly one Exit Node Reservation and binds that node,
on every platform.** The Clutch and the Acquisition Race are retired,
with the race planner, the launch policies, the redraw, and the
in-place reconnect. A platform host starts a transport over the one
exit the session drew, so the mobile host's own discovery and draw are
removed and the reservation invariant holds there too. The only
redundancy is succession: a birth that fails to bind or to prove
recycles its reservation and is succeeded by a birth over a fresh draw,
within the existing bound on births.

**A birth's first task proves its exit.** The task's completed round
trip is the proof. For the client that serves the Session Indexer, the
first task is the attach health round trip. For a client that serves a
third-party lookup, it is the lookup.

**The Sentinel is an arbiter and never a gate.** It is probed only when
a task through an exit has failed and the failure could belong to the
exit or to the Destination. An answer charges the Destination. Silence
within the Sentinel's budget convicts the exit. A healthy birth never
probes it.

**The session remembers convictions and nothing else about an exit's
health.** A conviction lapses after one Nym epoch. The draw is uniform
over exits that are unissued and unconvicted, and reaches a convicted
exit only at exhaustion. Proof is a present fact about one client, is
stored nowhere, and is never inherited. The stored proven verdict, the
inherited proof, the routing mode that named it, and the proof deadline
are retired. The standing client's exit is adjudicated on suspicion
alone.

**Boot births one client per role and holds no spare.** A failing role
costs one fresh birth.

**The two time budgets are derived from one measurement.** The exit
announcement grace and the Sentinel budget are each the measured mean
plus four standard deviations on the filtered population, taken from
one run of the birth trial and recorded as named constants. The
speed-prioritized acquisition deadline counts births, each one grace
long, because a healthy birth no longer probes.

## Considered options

**Keep the race and re-size the Clutch.** The smallest change to the
records. Rejected: the desktop session already births over one exit, so
the race is live only where it escapes the Exit Pool, and each extra
arm on a phone is a whole mixnet client.

**Keep the Sentinel before the first task.** It gives every birth the
same proof and keeps a failed first task unambiguous. Rejected: it
charges every healthy birth one round trip to detect a failure the
filtered population has not shown, and the arbiter resolves the same
ambiguity on the failure path alone. One measured round trip took 3485
milliseconds against a budget of 3500, so the gate was also close to
convicting live exits.

**Keep the proven-first preference.** A replacement birth would land on
an exit already known to carry traffic. Rejected: the preference
concentrates a session's births on few exits, contradicts the uniform
draw the reservation promises, and carries the inherited proof, the
fifth routing mode, and the proof deadline with it.

**Keep the spare and give it a reader.** This is what the glossary
described. Rejected: under first-task proof a spare has no task to
prove it, so it would keep the birth Sentinel alive for one idle
client, and the premium it insured against is gone.

**Mint a separate proof type for a declared exit.** A type that only
discovery can construct would carry the declaration in the signature.
Rejected: identities cross the child-process seam as text and the
mobile seam through the host, so the session would mint the type again
from a string and the proof would be nominal. The guarantee lives in
the single producer and the private constructors.

## Consequences

The mobile host's start function takes the exit the session drew, so
the proxy host seam and its Binding Layer function both break, and the
changelogs say so. The host's own directory query is removed.

A failed first task costs its own timeout before the arbiter runs, so
the failure path is slower than it was under the birth Sentinel. The
healthy path is one round trip shorter.

Thirty births of thirty bounds the filtered population's failure rate
below about ten percent and does not show it to be zero. The bound on
successive births stays, and the birth trial's next run is the
measurement both budgets are derived from.

The race planner module, the Clutch constant, the redraw and reconnect
paths, the proven verdict, the inherited proof, the routing mode that
named it, the proof deadline, the spare role, and the role-to-exit map
are deleted.

A replacement birth lands on an exit of unknown health. The session
accepts that in exchange for a draw that is uniform in fact.

[ADR-0066](0066-an-exit-role-is-a-destination-class-carried-in-the-type.md),
proposed and not yet merged, stands on this record. Its exclusion of an
exit from the other role for one epoch is unchanged and becomes the
draw's third exclusion beside use and conviction. Its unassigned state
disappears: a client is born for one role and its first task both
proves its exit and gives that exit the role, so no proven exit is ever
without a role, and its paragraph on the Sentinel's role is moot. This
record uses that record's role names.

The glossary retires Clutch, Acquisition Race, spare exit, EpochProven,
and PreviouslyProvenThisEpoch, and redefines Exit Node, Exit-Proven,
Sentinel, Observation, NodeHealthIndex, Proven Client, and
ProofAcquisition.

zingolib#3277 closes when the birth trial's measurement and the two
derived budgets are recorded.

## Open

Whether boot births two clients on a phone.
[ADR-0048](0048-a-mobile-session-rotates-one-client.md) gives a mobile
session one client for every role, and ADR 0066 left that conflict
unruled. This record's "one client per role" holds where the platform
hosts more than one client, and it takes the mobile answer from
whichever ruling settles ADR 0066.

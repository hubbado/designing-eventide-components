# Rules

Each rule records a cost already paid or a decision already taken, with its
reason. Apply them when you sketch candidate models, when you write the
model, and when you walk the scenarios.

## Contents

- The parts of a design
- Streams, stores and state
  - A component never reads another component's store
  - A component is the authority over its own data
  - Design each entity as a component of its own
  - One entity is on one stream
  - Afferent components take commands, and efferent components coordinate them
  - A handler decides from the one thing that it writes
  - A decision and what follows from it are one write
  - Reason about the entity, not about stream positions
  - A value that is fixed before the commit does not say when a message became visible
  - An entity takes a recorded value from its event
  - A component holds its state in streams, not in an SQL database
  - A version-gated row takes updates from one category only
  - Every handler is idempotent, and the model says how
  - A consumer's stored position is not a fact to design on
  - Give each read of a stream or a category its stop
  - Build on Eventide's patterns, not on the store's mechanics
  - Keep each component's streams tidy
  - An entity's collections stay small for the life of its stream
- Messages
  - Name messages in plain business words
  - Say what is true now, in the words that people use
  - Name each concept with a term or with the words of the business
  - Name attributes within their message
  - A message carries its context
  - An event names one kind of transition
  - Give at once what is known at once
  - A command acts on the entity's current state
  - A screen action can send several commands
  - A value that is set and then changed has an Add and a Change
- Order, guards and faults
  - Accept messages in any order where that is cheap
  - Write events in the order in which their facts make sense
  - Write from what the stream knows
  - Guard only where it is strictly necessary
  - Keep the component's facts true, and leave policy to people
  - A command's own attributes are checked by its validation
  - Stop the line on incoming data that is wrong
- Simplicity
  - Design for least surprise and solubility
  - Compensating events are a warning
  - Record every "simpler if" decision
- Keeping the documents true
  - When a term changes, change it in every current document
  - Say which position: a stream's or the store's
  - A pattern in a model is not a rule
- Patterns you will meet

## The parts of a design

- **Streams.** One stream for each entity instance. Choose the key so that
  the stream holds everything that its decisions read, and write down why.
  The command stream of a category is `<category>:command-<key>`.
- **Messages.** Commands are imperative and events are in the past tense:
  `Close` and `Closed`. When a document uses one phrase for both sides of a
  pair, such as `RefreshRequested`, give the command the imperative,
  `Refresh`, and the event a past tense. List each message's attributes, and
  mark the optional ones. Name the attribute that says who acted. A command
  for a decision that the component owns is a plain verb. A command that
  records a fact decided outside the component, such as a payment made in
  another system, starts with `Record`, because the component is not the
  authority for that fact ("A component is the authority over its own
  data").
- **Rejections.** A handler that refuses a command, from the entity's state,
  writes a rejection: an event that lists its reasons, so that the sender or
  the screen can react to it.
- **Domain failures.** A domain failure is an event, not an exception. When an
  action outside the store fails in a way that the business expects, such as
  an external system that refuses a stale code, the handler records it as an
  event, such as `AuthorizationFailed`, and goes on. An error of the external
  system's adapter becomes such an event. A fault of the infrastructure, such
  as a lost network or database connection, raises, and the consumer retries
  the message. A handler that raises on a domain failure stops its consumer,
  and the consumer must keep running to handle the retry that the person
  sends next. In its first test, a handler that exchanged an authorization
  code with an external system raised when the system refused a stale code,
  and its consumer stopped.
- **Handlers.** A handler reads messages, takes actions, writes messages,
  and refuses to write them. For each one, write what it reads (the message
  that it handles, and its entity), what actions it takes outside the store,
  what it writes and sends, and what it ignores. An ignore is a refusal: it
  writes nothing, and logs. A guard that nothing downstream reacts to is a
  log-and-ignore, not a rejection event. A command is ignored only when what
  it asks for is already true. One that the handler cannot do is rejected,
  because the sender waits for an answer, so no ignore applies in a state in
  which a rejection applies.

## Streams, stores and state

### A component never reads another component's store

A handler fetches only its own component's entities, and reads only its own
read models. To know something that another component owns, handle that
component's events and keep what you need in your own entity or read model.
Or send it a command and handle its reply. Within a component, each category
is projected through one store class, with one entity class.

**Why:** components are independent services with their own streams and
stores, and they communicate only through messages. A read of another
component's store couples the two, and it skips the workflow that protects the
other component's invariants.

**Why, also:** Eventide's entity cache and snapshots are not keyed by the
stream's category. The store gives the cache only the entity class and the
specifier, and the cache keeps its records by those and the id. A snapshot is
written to a stream named from the entity class's short name and the id, so an
entity class `Invoice` writes `invoice:snapshot-{id}`, whatever its component.
Two components that project the same ids into entity classes with the same
short name share that snapshot stream, and after a cache miss each restores
the other's entity data and version. Nothing fails until someone turns
snapshots on. A check that they must remember then, or a `specifier` that
they must remember to set, is not a safeguard. (Checked in evt-entity_store
2.0.4.1, evt-entity_cache 2.0.1.4 and evt-entity_snapshot-postgres 2.1.1.0.)

**In the model:** a handler decides only from the one thing that it writes
(the next rule), so no handler can read another component's store. When a
decision needs data that another component owns, a scenario must show where
that data arrived: an earlier step in which a handler of this component
received the other component's event, or a command that carries the data.

### A component is the authority over its own data

A component is always the authoritative source over its own data. A decision
about that data is written only by that component. Another component that
needs the decision sends it a command and handles its answer, or handles its
events. It never writes the decision itself. Inside a component, the same
holds for its streams: one stream decides each fact.

A component can keep a copy of another component's decision, as a consumer
of its event ("A component holds its state in streams"). A copy does not
decide. The stream that writes it never refuses it, because a refusal would
be a second decision about the same fact. For the same reason, a command that
records a fact decided in another system starts with `Record`: the component
records the fact, and does not decide it.

**Why:** two places that decide one fact can disagree. For example, a
transfer component keeps a copy of each account's balance, and refuses a
transfer that its copy cannot cover. The account has just taken a deposit
that the copy has not seen yet. The transfer component decides that the
balance does not cover the transfer, while the account would decide that it
does, and the customer is refused for money that the account holds.

**In the model:** every event that records a decision is written by a
handler of the component that owns the decision's data. A decision that
another component needs reaches it as a command that it sends, with the
answer that it handles, or as an event that it copies. No handler refuses a
copy of another component's decision.

### Design each entity as a component of its own

Design each entity, that is its stream and its command stream, as a component
of its own, also when it is deployed in one component with other entities.
"A component is the authority over its own data" then holds for each entity:
another entity changes it only with a command to its command stream, and
learns of its changes only from its events. Its own handlers alone write its
stream. A handler belongs to the entity whose stream it writes, and it knows
only that entity's rules.

A handler that writes on the stream of another entity in the same deployed
component needs a written reason. That is very rare.

An entity may know an entity on which it depends. Whether it learns from that
entity's events or is told by commands follows the direction of coupling,
and the direction follows the next rule, "Afferent components take commands,
and efferent components coordinate them", applied to each entity.

**Why:** a design had one component for a worker's payments, with a stream for
each payment and a stream for each pay period, which lets one payment at a
time hold the pay period. The pay period had no commands. A handler of the
payment's events wrote the pay period's claim directly on the pay period's
stream, so the pay period's one rule, one payment at a time, lived in the
payment's handler. Handlers of the payment's other events wrote its release on
the pay period's stream, and the payment's changes on the streams of the
items that it paid. Each entity held the knowledge of another, and none could
change or move to a component of its own without the others. "A handler
decides from the one thing that it writes" did not find this, because each
handler read only the stream that it wrote. The fault is in whose stream a
handler writes, not in what it reads.

**In the model:** each handler's `writes` names the stream of one entity, and
that entity's own messages. A stream that other entities change has commands.
A handler that writes on another entity's stream has a comment that gives its
reason, and the change log records the decision.

### One entity is on one stream

Keep all of one entity's facts, and every decision about them, on one stream.
Do not split an entity between two streams, such as one stream that records
the thing's facts and the order in which they arrived, and another that
decides what they mean.

Two streams can each hold part of what looks like one thing, when two
processes use it and each process can take every one of its decisions from
its own stream alone. Even then, a reader must find both streams to learn the
whole state of the thing, so avoid it.

**Why:** a design kept a worker's account, which decided whether each of the
worker's shares of an invoice was open, paid, or owed back after a void. A
second stream for each share recorded the share once and its void once, and
gave them to the account with the share first. To learn what a void did, a
reader had to hold both streams, and the order in which one fed the other.
Neither stream was the authority over the share: one decided that the share
was recorded and voided, and the other decided what that meant for the
worker's money.

**In the model:** the `why` of each stream names the one entity that it
holds, and every decision about that entity is written on that stream.
Another stream can hold a copy of its events, which decides nothing ("A
component is the authority over its own data"). A stream that holds part of
the same thing as another has a comment that names the two processes, and
says how each one decides from its own stream alone.

### Afferent components take commands, and efferent components coordinate them

A component's afferent couplings are the components that depend on it. Its
efferent couplings are the components that it depends on. A component depends
on another when it sends that component commands or handles its events,
because it must know that component's messages. The model shows each
coupling, in the handlers' `handles` and `sends`.

A component is afferent when many processes need to change its state. A
change to it can reach every component that depends on it, so it is hard to
change. Keep change in it to a minimum. It takes commands: each process that
needs it sends it commands and handles its events, so a new process needs no
change in it. It does not handle the events of the components that depend on
it. It holds no message, attribute or state that only one of the processes
that use it needs, such as an attribute that every other sender leaves empty.

A component is efferent when it depends on many components, and few or none
depend on it. It costs little to change. It tends to be a coordinating
component: it sends commands to afferent components and handles their events.
Put a process, and the state and guards that it needs, in an efferent
component, where change is cheap.

An afferent component is general, and an efferent one is special: it serves
one process. Special logic in an afferent component is the mistake to look
for, because every component that depends on it must change with it.

Between two components, coupling goes one way. The efferent component sends
the afferent one commands and handles its events. The afferent component does
neither.

Which components are afferent is a fact of the business: how many processes
change a thing, now and later. One design's requirements often name only one
of them.

**Why:** a design put the transfer of money between two accounts in the
account stream, with no stream for the transfer. The account then had
transfer commands and events, a list of its transfers in progress, a
transfer's id on its deposit that every other deposit left empty, and a guard
so that a deposit from another sender could not end a transfer. Every other
process that moves money in or out of an account would add the same to the
account.

**Source:** Scott Bellware, [SAGE: Early Warning System for Design
Mistakes](https://madabout.software/articles/sage-early-warning-system-for-design-mistakes/)
(2019), a restatement of Robert Martin's distance from the main sequence.

**In the model:** after the walks, read the couplings again, and put each
entity, afferent or efferent, to the reviewer in `questions`, with the
couplings that support it.

### A handler decides from the one thing that it writes

A handler that writes events decides from one entity: the entity of the stream
that it writes, fetched with its version. A handler that upserts a read-model
row decides from that row. It reads nothing else to decide: no second entity,
and no read model. Data that the decision needs from elsewhere comes in the
message. A command carries what the screen read from a read model, and an
event handler keeps what it needs in its own entity.

**Why:** the write with `expected_version` orders the decision against every
other write to that stream. A second stream or a read model has its own order,
and nothing ties it to the write, so a decision that reads it can act on an
old view without knowing. For example, a payment handler that read a read
model to find voided documents could act on a list that had not caught up.
Instead, the command carries the amounts of the documents that the person
saw, and a void that arrives after the payment is corrected in a later
payment.

It also keeps a reader and the stream that it reads in one component. A
handler that only reads a second stream of its own component still works when
that stream is later moved into a component of its own, and it then reads
another component's store, which the previous rule forbids. A handler that
writes the stream that it decides from cannot be separated from it.

**In the model:** `reads` lists the state of that one entity or row that the
decision uses: `reads: [pending_addition_id]`. A handler that decides nothing
has no `reads`.

### A decision and what follows from it are one write

When a decision has facts that follow from it, the handler that makes the
decision writes them all in one write. For example, a void of a document and
the recovery that the void makes owed, or a payment and the settlement of
each item that it pays.

Do not write the decision alone, and leave what follows to a handler that
subscribes to its event. Between the write of that event and its handling,
the component can take another command or event. The entity is then in a
state between the two: the decision is recorded, and what follows from it is
not. Each handler must then consider that state, and what to do with a
message that arrives in it. One write removes that state, so no handler has
to consider it.

One write goes to one stream. So the stream that decides also holds the
state of what follows, such as each open item that a payment can settle.
"An entity's collections stay small for the life of its stream" still
applies: the entity drops each item when no decision reads it again. When
many items can be open at the same time, the one stream is still large. That
is a trade-off for the reviewer. Give both costs: the size of the one stream,
and the states between writes that a split would add.

When what follows is another component's data, it cannot be in the same
write ("A component is the authority over its own data"). The other component
decides it from the event or from a command, and the scenarios walk the
messages that can arrive in between.

The same holds when the decision is made on a copy of another component's
event ("A component holds its state in streams"). When the decision needs the
stream's state from before the copy is applied, such as whether a share was
still open when its void arrived, the copy and the decision are one write. A
separate handler of the copy fetches the stream with the copy applied, and
cannot see that state. The model's comment on the consumer says why it
decides.

**Why:** for example, a handler writes the void of a document that was paid.
A handler that subscribes to the void then writes the recovery that the void
makes owed. A payment that arrives between the two writes finds no recovery
to take off, so it pays too much. Every handler that pays must then check for
a void whose recovery is not written yet.

**In the model:** a handler that writes a decision `writes` each fact of this
component that follows from it, in the same write. A handler of the
component's own event that writes what follows from that event is a split:
join the two writes, or say in a comment why the state between them is safe.

### Reason about the entity, not about stream positions

A handler fetches its entity as projected from the whole stream up to its
head, not up to the message that it is handling. The message is a trigger to
act. The state comes from the entity, and the entity is a record of decisions
already taken. So in a scenario walk, ask "what does the entity look like when
the handler fetches it?", not "what has the consumer seen at this position?".
Across components, ask what has arrived in your own entity or read model. That
can lag.

**Why:** a handler wrote a "complete" event when the last of three expected
documents arrived. Its consumer was stopped while all three arrivals were
written. When it started again, it handled each arrival against the entity
projected to the head of the stream, found all three documents each time, and
wrote "complete" three times. The design had assumed that only the handler of
the third arrival would see three.


### A value that is fixed before the commit does not say when a message became visible

A handler reads the clock, and the store gives a message its global position,
before the write commits. In that short time other messages can become
visible. So neither value says what a consumer had handled when the message
became visible.

- **The clock time.** Between the handler's read of the clock and the commit,
  a message with a later time can be written and handled. The clocks of two
  hosts also differ.
- **The global position.** The store gives it at the insert. Inside one
  category the store's write lock keeps the order of global positions the
  same as the order of commits. Across two categories it does not: a message
  with a higher global position can become visible before one with a lower
  global position.

Do not decide from either value which messages of another category a consumer
handled before an event. Inside one stream the position decides, because each
write to a stream checks its expected version.

**Why:** this is one of the hazards of a handler that ignores a message by a
filter that can change later ("Every handler is idempotent, and the model
says how"). A consumer that takes each message of its category in order and
decides it for good never needs to know which messages it handled before an
event of another category. A design whose filter can change does, each time
that the filter changes.

One such design had to know which documents of another category its consumer
had handled before a setting was changed. It first took those with a time
before the time that the handler read from its clock. A document with a time
one second later was handled before the change was written, and it was lost.
It then took those with a global position below that of the change event. A
build held one write open, and a message with a higher global position was
visible 300 ms before one with a lower global position. In normal use the
time between an insert and its commit was under a millisecond, so the fault
is rare, and it gives no sign.

**In the model:** a rule that puts a message of one category before or after
an event of another category has a comment that says why it is safe. A rule
inside one stream uses positions.

### An entity takes a recorded value from its event

When an event records a value that a handler calculated, such as a total, the
projection takes the value from that event. It does not calculate it again
from other values in the stream. A projection calculates only a value that no
event records, and only until an event records it.

**Why:** the recorded value is the fact, and a second calculation can give
another result. In one design, a document's entity calculated its totals from
its lines, and did not apply the totals that its issued event recorded. For
documents whose lines were in an older event that the projection no longer
applied, the entity had totals of zero, while the issued event held the
correct totals. A void that copied the document's details from the entity
would have recorded the zeros.

**In the model:** when a handler `reads` a value that an event records, the
stream's comment names that event. For a value that no event records, the
comment says what the entity calculates it from.

### A component holds its state in streams, not in an SQL database

A component's handlers write events to the component's own streams. They do
not, as a matter of course, write what they handle into a database table. An
SQL database exists to answer queries, and a component's handlers do not
query. They fetch one entity from one stream.

There are two uses for a database, and both are queries:

- **The read side.** Screens query, so a read model is built for them, by
  consumers of the component's events. It is fed from the streams, not
  instead of them. The application that owns the screens can own the read
  model too, so a screen is not by itself a reason for the component to have
  a database.
- **A genuine query across streams.** The message store reads one stream at a
  time. When a decision needs data from two structures that cannot share a
  stream, a database is the only way: for example, items published on one
  side, and the people who subscribe to their categories on the other. That
  need is rare, and a design should try to avoid it.

**Why:** a draft model had a consumer upsert rows instead of writing events.
The design then had no stream that recorded the arrival of the upstream fact,
and nothing in the component could react to it.

**Why, also:** a payment sent its holds to its items from a handler of the pay
period's `Claimed`, and decided that it was paid in the handler of its last
item's answer. Its stream then showed holds with no claim before them, and
`Paid` in the same write as an answer, so no event showed what caused either;
the logic was only in code. Eventide's funds transfer example copies the
account's `Withdrawn` into its own stream as its own `Withdrawn`, and sends
`Deposit` from that. With a copy first, every decision follows an event of
the stream's own that caused it, and only the copying consumer knows the
other stream's message.

**In the model:** a consumer of another component's event, or of another
entity's event ("Design each entity as a component of its own"), writes one
event to a stream of this component, the same each time it is handled. It is
a copy of that event, or of the part of it that is about the stream that it
writes, such as one worker's entry in a list of shares: the attributes of the
stream's key first, then those of the upstream event or of its part. A copy
of a whole event takes the event's name with its stream's name in front:
`invoice.Issued` becomes `InvoiceIssued`. The consumer almost never
calculates or decides, so that its one job stays simple; where it does, a
comment in the model says why. The usual case is a decision that needs the
stream's state from before the copy is applied ("A decision and what follows
from it are one write"). Otherwise a decision, or a command sent, is a handler
of the stream's own events. The consumer that writes the copy is then one of
several that write the stream, beside the stream's own consumers of its
commands and events. Now and then two of them write with the same expected
version, and one write fails. Its consumer retries the message ("Every
handler is idempotent"), so such a conflict is expected, and is not a fault in
the design. An `outside` read model is written only by handlers of
this component's own events, or it is a genuine query across streams, with a
note that says why.

### A version-gated row takes updates from one category only

A read-model row whose version is the global position of the message that
last wrote it ignores a message whose global position is not newer. Messages
of one category reach their consumer in the order of their global positions,
but messages of two categories do not. So when two consumers update the same
row, an update that arrives late carries a lower global position than one
already applied,
and it is lost without an error.

**Why:** a draft model had a second consumer write a flag onto a row that the
first consumer also updates. A correction that arrived after the flag would
have been dropped.

**In the model:** the handlers that write one row handle messages of one
category. When another category must add to that row, give it a row of its
own.

### Every handler is idempotent, and the model says how

A message is delivered when it is written to its stream. One message can be
handled more than once: its consumer reads it again after a restart. The same
thing can also be delivered more than once, as two messages. A handler cannot
tell from its stream position that it did the work before ("Reason about the
entity"), so its idempotence must be explicit. These are the mechanisms.

- **A sequence check**, the usual default. The entity records, for each
  source, the global position of the last message that it applied. The
  handler first checks the message's global position against it, and logs
  and ignores a message that it has already processed. It stops
  one message from being processed again. It does nothing for the same thing
  delivered as a second message. This works only while
  the global positions of the messages that cause the events in a stream
  never go down: an event that follows an older message lowers the recorded
  global position, and messages already handled are then handled again.

  It also cannot bring back a message that the handler passed. The entity
  records the global position of the last message that it applied, and takes
  each message at or below it as done. So a message that was ignored below
  that mark is ignored again each time that it is handled again.

  The sequence check therefore fits only a step where each message is
  decided for good the first time. To ignore a message by a fact that never
  changes for it, such as its type, its owner or a flag that it carries, is
  such a decision, and it is the usual way to take the few messages that a
  handler wants from another stream. To ignore a message by a filter that
  can change later, such as a time window that an operator can widen, is
  not: the message that was passed can be wanted later, and the sequence is
  then past it.

  Do not repair such a step with a list of exceptions to the sequence. The
  list must say in advance which messages may come back, and a message that
  it does not name stays lost. Change the step so that it passes no message
  that it can want later: record the message in the handler's own stream,
  and let the filter that can change decide there.

  One risk stays, and a design accepts it. A fault, such as wrong code in the
  handler, can make the handler pass a message that it must apply. If the
  consumer then goes on, the next message that the entity applies puts the
  recorded global position above the passed one, and no replay brings it
  back. When that occurs, it is a major problem. It is also a fact of every
  idempotence that rests on a sequence, and it is almost always acceptable.
  Do not design a repair for it, such as a repair command, or a list in
  another component that finds such a message.
- **A reservation.** This is for a command that carries its own idempotence
  key. The handler first writes a copy of the command, with `write.initial`,
  to a stream keyed by the original ids plus the key. A second copy finds
  that stream and is ignored. It stops the same thing, delivered as
  two messages, from being processed two times. The handler's block runs each time it handles
  the copy, as on a consumer replay, so the block still starts with the
  sequence check. A command takes the reservation when it can be sent again
  out of order and sets a state that another command can reverse, such as a
  start that can be cancelled, or terms that can change back. Once the state
  has come back, a check of the entity cannot tell a copy from a new command;
  only the id can. A command whose state never comes back, such as the
  closing of something that cannot reopen, is ignored by state and needs no
  id.
- **A version-gated upsert.** A read-model row written with the message's
  global position as its version ignores a version that is older or equal.
- **Ids that stay the same on a retry:** an id that the client supplies, or
  a deterministic UUID v5 of the ids that make the request unique.
- **A state guard.** A transition that is already done, such as a second
  set-up, is logged and ignored.

Optimistic concurrency is not idempotence, but it goes with it. The handler
fetches with `include: :version` and writes with `expected_version`. On a
conflict the consumer retries the message: it fetches again and decides
again. Fetch, decide, write and retry are one unit.

**Why:** a notification handler recorded nothing about the documents that it
had notified. Only its consumer's position kept it away from them. When the
handler moved to a consumer with a new position, that consumer read the
category from the start and sent the notifications for every old document
again.

A stream copied another component's documents, but only those inside a time
window that an operator could widen. A document that was issued in the
instant while the window was changed was passed, and it fell below the
sequence. The reviewer did not object to the race. He objected that the
document was then missing with no sign, and that no replay and no command
could bring it in: the loss "would be undetectable and, in the current
design, unfixable". The design now copies every document of the owner that
it serves, and the window decides inside the stream.

**In the model:** a handler that does not use the sequence check says which
mechanism it uses, in `idempotence`. A handler of another component's event
has no `ignores` that rests on a value that can change; a filter that can
change is in a handler of the stream's own events.

### A consumer's stored position is not a fact to design on

A consumer writes its position to the store only after each run of messages,
a hundred by default, and not when it stops. So the stored position is behind
what the consumer has handled, and it stays behind while the category is
quiet. Do not design a step that needs the stored position to be current, and
do not set the interval to one message to make it current. The stored
position only saves work after a restart. Idempotence is the work of the
handlers.

**Why:** a write for each message that a consumer reads takes away most of
its speed, for every message of the category, wanted or not. A consumer whose
position is always current also hides a handler that is not idempotent, until
the day that a message does arrive a second time. One design had a tool that
must know when a consumer had read its category again from the start. It
waited until the consumer's stored position had passed the end of the
category. In a quiet category the stored position stayed a few messages
below the end, so the wait never finished, and the repair that was proposed
was an interval of one message.

**In the model:** no handler, tool or scenario decides from a consumer's
stored position. A step that must know that a message was handled reads what
its handler wrote. A tool that must know that it has read a category to its
end reads the category itself.

### Give each read of a stream or a category its stop

A handler or a tool that reads a stream or a category gives the read the
place at which it stops: a position in a stream, or a global position in a
category. Do not read "to the end" of a thing that still takes messages. Its
end moves while the read runs, and nothing says that the read reaches it.

**Why:** a tool was to read a whole category of another component, hand each
wanted message to a handler, and then report that it had finished. Its first
form read the category until no message was left. That category takes
messages all day. It is unlikely that the tool never reaches the end, but
nothing in the design makes it certain, and the report depends on it. With a
stop at a global position that is fixed before the read starts, the read is
finite, and the design can say who handles each message above the stop.

**In the model:** each read of history in a `reads` names its stop: the
version that the handler's write expects, or the position of the event that
it handles. A tool's read of a category names the event whose global position
is its stop, and says who handles the messages above it.

### Build on Eventide's patterns, not on the store's mechanics

A design uses the message store through what Eventide documents: streams and
categories, expected versions, the sequence check, the reservation. No write,
and no handler's idempotence, rests on how the store is built inside: its
indexes, or a value that the store or the writer gives a message, such as its
id.

A query that only reads is not such a mechanic. A query class can select from
the store's messages by category and message type, for example to list the
entities of a category when a process starts.

**Why:** the store belongs to another project, and no document promises its
inside. One design made a copy idempotent by a message id that the handler
calculated from the copied message, so that the store's unique index on ids
refused a second copy. A build showed that it worked. It also showed a raw
database error in place of a library's error, an entry in the database's log
for each refusal, and a rule that no document of the store describes. The
reviewer refused it: those mechanics "are not ours to play with".

**In the model:** each `idempotence` is one of the mechanisms in "Every
handler is idempotent, and the model says how". A tool reads with the
libraries' readers, or with a query class that only reads.

### Keep each component's streams tidy

A handler does not write a message again when it can know that it already
wrote it, even when the reader of the message would ignore the copy.
Idempotence stops a copy from doing harm. Tidiness keeps the copy out of the
stream.

The usual case is a command sent to another component. The handler that sends
it also records, in its own stream, that it sent it (`…Sent`). When a restart
or a replay makes it handle the cause again, it finds that record and sends
nothing. Send first, then record: a restart between the two sends the command
again, which the receiver ignores by the command's id, but the other order
would lose the command. So the receiver's idempotence is still needed.

When the receiver cannot refuse the command, the outcome can be recorded
when the command is sent. Then the record of the send names the outcome. An
assignment that sends RemoveAssignment to a purchase order, which cannot
refuse it, writes RemovedFromPurchaseOrder. A command that the receiver can
refuse gets `…Sent`, because its outcome comes only with the receiver's
answer.

**Why:** a reader of a stream takes each message in it as something that
happened. For example, a component sends AddItem to another component, and
its consumer restarts and handles the cause again. Without a record of the
send, it sends AddItem a second time. The receiver ignores the copy, so no
figure is wrong. But its command stream now holds two AddItem commands for one
addition, and the next person who reads that stream to find a fault must
first find out which one acted.

**In the model:** a handler that `sends` a command also `writes` its `…Sent`
event, or the event of its outcome when the receiver cannot refuse the
command. Its `idempotence` says how it finds that record. Usually that is the
sequence check: the record follows the cause, so the cause's global position
is recorded.

### An entity's collections stay small for the life of its stream

A consumer keeps each entity that it fetches in memory, whole, for as long as
it runs: Eventide's entity cache keeps the entities in a hash, and nothing
takes one out. So a consumer's memory is the number of entities that it has
handled times their size. A collection on an entity, such as a list of start
dates or a set of the documents that it has recorded, grows each time a
message adds an entry. When the stream lives for years and the entries come
with volume, the entity grows for years.

Any collection that can grow for the life of the stream is a defect, however
rare the event that adds an entry. A rare event still adds an entry that the
entity must project and keep, and a design that allows one such collection
soon has several. Keep only what a decision that is often made needs, and drop
each entry when no such decision reads it again. A sequence kept for each
source stream, for idempotence ("Every handler is idempotent"), is such a
collection too. Two ways do most of the work:

- **A stream of its own.** When a decision that is often made needs a fact
  that a small key finds, the fact goes in a stream of its own, keyed by that
  key: each person's part of a document, keyed by the person and the
  document, or a claim on each period, keyed by the period. Such a stream
  holds one thing, so it stays small. It records a fact that it owns, once,
  or it holds a claim that a release frees, as the command reservation holds
  a key that nothing frees. A state that other decisions change, such as
  whether a part is paid, stays in the stream that makes those decisions:
  moved out, each decision on several parts would become a protocol between
  streams ("A decision and what follows from it are one write").
- **A read of the stream that the handler writes.** A rare command that
  needs an old fact, such as undoing a payment made months ago, reads it from
  the stream that its handler writes, up to the version that its write
  expects. It uses the message store's plain read, not the entity store,
  whose cache would keep what it reads. One reader gives the state of the
  parts that a command asks about, and makes no decision. Keep such reads
  unusual: a decision that is made often decides from the entity.

Growth that ends only when a person acts, such as the parts of someone whom
nobody has set up yet, is a problem for the reviewer to accept or refuse, with
its escape hatch ("Problems found").

**Why:** an entity that grows shows no fault in the tests or at go-live. Its
cost shows years later, and a restart does not remove it. Each time a message
about the entity arrives, the consumer holds the whole entity in memory, and
after a restart the first such message projects the whole stream again.
Eventide's entity cache is different: it grows with the number of entities
that a consumer has fetched since it started, but a restart empties it. The
consumer then loads only the entities that get new messages, and a stream
that holds one thing gets none after its work is done. In an event-sourced
system, an entity that grows is very hard to fix after the fact. Snapshots
make a fetch shorter, but the entity in memory is the same size. An earlier version of this rule allowed a collection whose entries came
with a rare business act. A design built that way soon had several, because
the information has to be projected and stored however rare the event.

**In the model:** a handler's `reads` names what the entity keeps. For each
collection in it, the stream's comment says what keeps it small. A read of
the stream that the handler writes is in `reads`, and a comment says why the
path is unusual.

## Messages

### Name messages in plain business words

Command and event names avoid technical words, so that someone who knows the
business can read a stream and understand it. It is not always possible, but
it is the aim. A command named `VoidAgreementEnd` was correct, but nobody in
the business would say it. `Reopen` then read as opening something again,
once the design had another thing that opens and closes. `RemoveEndDate`, the
words that its screen shows, fitted. A plain word can still mislead when the
same design uses it for something else. A command's name is also the label
that the screen shows for it: if the screen would not show it, it is the
wrong name.

When no name fits at all, the problem is usually in the design, not in the
words: the message is not clear about what it does or, more often, it
combines two or more things that should be separate. For example, an event
that both moved an entity's start time earlier and said that the messages
missed since then must be replayed had no name that fitted, because it
combined a fact about the entity with an operation. Apart, the fact had a
plain name, and the replay needed no message at all.

An event about the whole entity is a bare verb, and an event about a part of
it names the part. A purchase order is `Created`, `Closed` and `Reopened`,
but has an `EndDateAdded`; an invoice is `Issued` and `Voided`, but has a
`DueDateCorrected`. The command follows its event: `Close`, but
`AddEndDate`. Before you drop the entity's name, check that the event is
about the whole entity. A command that cancels only the latest start of an
agreement cancels a part of it, so its event is `StartCancelled`: a bare
`Cancelled` would say that the whole agreement was cancelled. Its screen can
still say "Cancel agreement": this rule wins over the rule that a command's
name is its screen label, because a reader of the stream must see that only a
start was cancelled.

Do not put the stream's name in front of its own events to tell them from
another stream's events with the same name. The category tells them apart, as
`invoice.Voided` and `creditNote.Voided` do; in the model and the scenarios,
write the category in front where two streams have the name. The stream's name
goes in front only on a copy in another stream, where it shows where the copy
came from ("A component holds its state in streams").

An event's name is a fact of the business, never something mechanical that
the message store or a consumer did. `ShareReceived`, for a message that came
from another stream, is mechanical: every event was received by something, so
the word says only that a message came. Receiving can be part of the business
process, such as goods that a warehouse receives, and then `GoodsReceived` is
the right name. When a stream takes in a fact that another stream owns, its
copy names the fact, with its source in front ("A component holds its state in
streams"): a void copied from a credit note's stream is `CreditNoteVoided`,
not `CreditNoteVoidReceived`. When what the consumer writes is the stream's own
fact, and nothing waits on it for a later decision, it takes the stream's own
name: in the purchase order example, the assignment records the purchase
order's `AssignmentAdded` as its own `AddedToPurchaseOrder`. When it holds the
other stream's fact for a decision that comes later, it takes the source's
name in front, as `CreditNoteVoided` does.

One kind of stream may use mechanical words: a stream that exists only so
that one holder at a time has something, such as a stream that lets one
payment at a time hold a pay period. There, `Claimed`, `ClaimRefused` and
`Released` are the business, and each means the same thing at every step. A
stream that holds a thing's life, such as a worker's share of an invoice that a
payment takes and then pays, uses the business's words for what happens to
it: `AddedToPayment`, not `ItemHeld`. There, "claimed" would mean asked for at
one step and held at the next, and only the step would tell a reader which.

**In the model:** read each command and event name aloud, as the operator
would say it. If it needs explaining, look for the word that the business
uses. If no plain word fits, keep the name, and say why in a comment. If no
name fits at all, look at the design first: separate what the message
combines, or make clear what it does. When one round of names fails, do not
offer another. Say that no name fits, and ask what the message combines. No
event's name is mechanical, such as `Received` for a message that came.

### Say what is true now, in the words that people use

A design reads its streams as records, and its words drift into the words of
records: "a start", "an end", "the agreement has a start that is not
cancelled". Then a word such as *started* has two meanings: that the stream
holds a `Started` event, and that the thing is running now. People use it only
in the second meaning. An engine that was started and then turned off is not
started, and nobody refuses to start it because it is "already started". So an
agreement that has ended is not started.

- A word for a state, such as started, ended, in force, open or closed, means
  the state now.
- A rule that depends on history says so, with words for history: "has been
  started", "was in force on 3 Oct", "has never started".
- A refusal reason says what stands in the way, as you would say it to the
  person who sent the command: `already_started`, `already_ended`,
  `not_after_last_end_date`. A negation is correct when it is what a person
  says. A reason is not the model's condition made shorter: one design's
  refusal `not_ended` was "the latest active start has no end" made shorter,
  and it became `already_started`.
- The `when` conditions use the same words, because the reasons, the code and
  the screens are written from them.

**Why:** a word with two meanings makes each reader choose one. The code, the
screens and the messages that a person sees are then written from different
meanings, and nobody notices until a reader asks what the word means.

**In the model:** read each condition, ignore and reason aloud, as you would
say it to the operator about the thing now. Where a word for a state means
"the stream holds this event", say the state, or mark the history.

### Name each concept with a term or with the words of the business

A requirement, a comment, a condition, a note or a question to the reviewer
names each concept with an entry in the design document's Terms, or with
words that the business uses. Do not make a noun from a message, such as
"the record" for an event `ExemptionRecorded`. Do not use a term that Terms
defines for one thing for another thing, such as "stands", defined for a
payment, said of a start. Do not write a handler's check out as prose, such
as "while the latest start that stands has no end"; say the rule as the
business says it: "while the arrangement is in force". When no business word
fits, propose an entry for Terms to the reviewer.

Words that only developers use, such as the name of a consumer, go in a part
of Terms of their own. A consumer's name gives its component and the category
that it reads, such as "billing's invoice consumer", because several
components often read the same category.

**Why:** a shorthand reads as the design's own word, so it spreads into the
requirements, into the questions put to the reviewer, and into text that the
reviewer approves. In one design, a noun cut from a message name appeared 62
times before the reviewer asked what it meant, and the reviewer corrected four
other shorthands in the same session. Each correction fixed one word, and the
habit stayed. An audit by a new session then found 21 more.

**In the requirements and the model:** before you write a sentence with a
special word, read the word against Terms. A noun that only a message name
gives, a term used for something that its entry does not say, and a consumer
named without its component are each a fault. After a large change, a new
session reads the documents for words that Terms does not define, because the
author no longer sees their own shorthand.

### Name attributes within their message

An attribute is named within the scope of its message. The message's name
says what the fact is, so the attribute does not repeat it: an `Opened` event
has `time`, the time from which the thing is open, not `open_time`, and a
`PaymentTimeCorrected` has `time` for the corrected payment time. An id keeps
the name of the entity that it identifies, such as `invoice_id`, never a bare
`id`.

`time` is the time of the message's own fact, and an event copies it from its
command. Most commands do not need it. A command carries `time` when the
fact's time differs from the time at which it is processed and a consumer of
the event needs it: an import of history written today for actions taken
months ago, or an effective date that a back office enters later. Say why in
a comment on the command. `processed_time` is the time at which the handler
wrote the event, from the
clock, and an event carries it only when the business needs to know it.
Message DB records when it wrote each message in any case.

**Why:** a void event carried a bare `date`, copied from the event that made
the charge. Later, nobody could tell if it was the date of the charge or the
date from which the void applied. In the same way, three components set `time`
to the moment at which the handler wrote the event, while other events used
`time` for the time of their fact, so a reader could not tell which time an
event held.

**In the model:** read each attribute with its message's name in front of it.
If the attribute repeats the message's name, remove the repeat.

### A message carries its context

An event carries the context that a consumer needs to act on it alone: the
parties, the kind of thing, the amounts and the lines, as the event that
created the thing carried them. Do not cut an event down to an id because the
other facts are in an earlier event. Add the context of the thing that
changed, not the parameters that one consumer needs. An attribute shaped for
one consumer is the same narrow message from the other side.

The attributes of the message's own fact are another matter: each one needs a
reader. Ask what reads it. If nothing does, it does not exist yet. Ask it also
of each attribute that a design document proposes, before you copy it: a
free-text `reason` on a command that nothing reads is an audit string, and it
goes; a `reason` that names a value of the domain, which a handler reads,
stays. The context of the thing that changed comes whole, also the parts that
no reader uses today: a `Voided` carries all the attributes of the `Issued`
before it.

The same holds for a value that an entity or event copies from somewhere else.
Ask: when the source changes, must the copy change too? If it must, it is one
fact in two places, and it must be kept up to date. If it must not, it is a
fact of the decision: what was agreed, when. Copy it, and never update it. The
terms that a payment used stay as they were when the terms change later. A
teacher's limit of 25 students for this term's class stays 25 when it rises
to 30 next term.

A command that carries its own id names a process with it. Each event that the
command causes, a refusal too, carries that id, so that a reader can follow the
process from the command to each of its events. In the purchase order example,
`addition_id` goes through `AddToPurchaseOrderInitiated`,
`PurchaseOrderAddAssignmentSent`, the purchase order's `AssignmentAdded`, and
`AddedToPurchaseOrder`.

**Why:** a message that carries only an id acts as the parameters of one call.
A consumer that cannot act on it alone must keep a copy of the earlier event's
state, or read another component's store. One model kept a stream for each
document only so that a `Voided` that carried just the document id could
reach the stream that needed it. With the context on the upstream events,
that stream and the handlers that passed the void on went. A reply on the
Eventide Slack put it this way: "Messages aren't subject to normalization.
They're subject to contextualization."

**In the model:** when the design needs context that an existing upstream
event does not carry, change the upstream event. Do not add a stream to work
around it. Mark the attributes that it adds as `proposed`. An event has one
schema: if the schema is wrong, change it everywhere, stored events
included, so that no consumer has to handle old versions of an event. Stored
events are backfilled with the context, and a handler does not accept an
event without it: a handler that tolerates missing context hides bad data.

### An event names one kind of transition

Each event records one kind of change to its entity's state, and its name says
which. An attribute can describe the change: its amount, its reason, or the
items that it settles. An attribute must never decide what kind of change
happened, so that a consumer must read the attribute to know what to do with
its state.

When a decision can lead to changes of different kinds, write each kind as an
event of its own, in the same write as the decision's event. For example,
removing a payment of a document opens the document again, unless the document
was voided after the payment; then the debt that the void made ends instead.
So the removal writes its own event, and, only when the document was voided,
an event named for the end of the debt. A boolean such as `open_again` on the
removal must not choose between the two.

A kind or a reason that only describes the change can stay an attribute. The
kind of item that a payment settles is information about one change, a
settlement, and a consumer does the same thing with each kind.

**Why:** a consumer learns what happened from the names of events. One design
put a list of the debts that a removal ended on the removal's event, and a
flag that said whether the removed item was open again. The name of the event
told a consumer nothing, and each consumer had to find the attribute and
repeat its condition. A stream that held one entity's payments and the state
of its items made such combined events easy to write.

**In the model:** for each event, ask whether any value of any attribute would
make a consumer change its state in a different way. A boolean, a state, or a
list filtered by a condition is the usual sign. Each such value is a kind of
change of its own, and needs an event of its own.

### Give at once what is known at once

When the information for an act is known at one time, one message carries all
of it. Do not split it into a message that starts a thing and more messages
that add its parts, such as a command that opens a document and a command for
each of its lines. A large and complex schema is not a fault when it holds
what the handler needs to act. The lines of one document are one fact ("A
screen action can send several commands").

Use separate messages only for parts that become known at different times,
such as a due date that is corrected after issue ("A value that is set and
then changed has an Add and a Change").

**Why:** a thing given in pieces cannot be checked or calculated as a whole
until its last piece arrives, so the work that needs the whole moves to a
later message or into the projection. In one design, a document was opened by
one command, and each line was added by a command of its own. The opening
event could not hold the totals, because no line existed yet, so the entity
added up the totals as each line was applied. When the lines later moved into
the opening command, the totals stayed in the projection, where the old shape
had put them, and no event recorded them until the document was issued.

**In the model:** a command that starts a thing carries all that the sender
knows at that time. For a command that adds a part of a thing, name the
requirement in which the part becomes known later than the thing. If there is
none, put the part on the command that starts the thing.

### A command acts on the entity's current state

The stream names the entity, and the handler decides from its current state
which part a command means: the latest start, the latest end, the open
request. Do not give a command a key that picks out a part of the entity,
unless a requirement needs to act on a part that is not the current one. An
event can still carry that value as context, so that a reader sees what
happened: an agreement's `EndDateRemoved` carries the end date that no longer
applies.

**Why:** a key on a command is database-update thinking: an `UPDATE` needs the
row's key. It also tends to serve an improbable case, such as cancelling an
older start of an agreement while a later one stands, and every message then
carries it. "A message carries its context" is about events telling a reader
what happened, not about commands choosing a target.

**In the model:** for each command attribute that selects part of the entity,
name the requirement that needs it. If there is none, remove it.

### A screen action can send several commands

What seems to happen on a screen does not have to map one-to-one to the
commands that the screen sends. When a user selects five items and applies
one action to all of them, the screen can send five commands, one for each
item. Shape a command around what its handler decides, not around the
screen.

**Why:** a command that takes a list must decide what happens when one item
of it cannot be done, and the screen then needs a partial answer. A list
belongs on a command only when the list is one fact: one payment that
settles several invoices, with one calculation, is one fact, so its command
names them all.

**In the model:** for a command that takes a list, say why the list is one
fact. If it is only what the screen shows together, take one item.

### A value that is set and then changed has an Add and a Change

When a value is set once and can change later, such as an assignment's client
or a worker's terms, give it two commands and two events:

- `Add<Value>` and `<Value>Added` for the first value.
- `Change<Value>` and `<Value>Changed` for a business change from then on.
- `Correct<Value>` and `<Value>Corrected` only when a requirement must put
  right an error in the past. A change applies from now on; a correction says
  that the old value was wrong.

One handler takes both commands. It decides from the entity's current state,
not from the command's name:

- no value yet: write `<Value>Added`;
- the same value: ignore, and log that it is not changed;
- another value: write `<Value>Changed`.

The command says what the sender meant. The event says what happened to the
entity. So the order of arrival does not matter: a `Change` that arrives
before the `Add` writes `Added`, and the `Add` that arrives after it writes
`Changed` when the values differ. Nothing is refused, and nothing is lost. The
cost: the command that is handled last sets the value, even when it was sent
first. The screen shows the value as it is, so a person can see it and change
it again.

A command expresses intent, and an event records what was decided, so one
command can lead to different events. One command is enough when the sender
means the same thing in every state of the entity. For example, an `Open`
command that means "open from this time" can write `Opened` the first time,
`OpenedEarlier` when a later `Open` gives an earlier time, and nothing when it
gives the same or a later time. Use two commands when the first value and a
later change mean different things to the sender.

Do not use a `Change` command for the first value. One design's `ChangeTerms`
had to be sent before anything else could happen, and the first time it was
sent, it changed nothing.

**In the model:** list both commands and both events, and give each command
its own handler entry with the same branches. Walk a scenario in which the
`Change` arrives before the `Add`.

## Order, guards and faults

### Accept messages in any order where that is cheap

In a distributed system, messages from different streams and different
components can arrive in any order. They are delayed, sent again, and overtake
each other: the network is not reliable, and latency is not zero. A component
that accepts them in any order is less coupled to its senders, and more
reliable than one that waits for the expected order or refuses another. Record what arrives, and deal later with a state that the
expected order would not have made.

For example, a component that records shipments can receive a shipment for an
order before the order itself, because the order comes from a slower system.
A shipment for an unknown order looks wrong. But if the shipment is recorded,
the fact is kept whether the order arrives or not, and something can deal
later with a shipment for an order that never arrived.

Accept any order where that is cheap: a fact that only adds to the entity, or
a check on a path that reads the history already, such as a second void of
the same document that must not owe the money back twice. A producer's
guarantee lives in its code, and its code can change without this component
knowing, so a cheap acceptance keeps the component correct if the guarantee
goes.

Where an order would cost state, a read at every message, or branches of its
own, read the code of each producer, and of each consumer between it and this
component, for the order that it guarantees. A component writes its own stream
in the order of its decisions, and a consumer reads each stream in order: a
component that writes a void of a document only after the document's issue
guarantees that its consumers see the issue first. If a producer guarantees
the order, design for that order only. An order that the producer forbids is
then that producer's fault, to detect and report. "Cheap" counts the code and
the specs, not only the time to run: a branch for an order that no producer
writes is reached only by a spec's control, never by a walk.

A fact from another component that can arrive before the fact that it follows
has still happened. Record it when it arrives, under the name of the fact, and
let the entity's state give it its meaning when the earlier fact arrives,
unless the early record would mislead ("Write events in the order in which
their facts make sense"). Do not name a message for a wait, such as `Held` or
`Pending`, and do not write the fact a second time later, as though it
happened then.

A command that arrives before the fact that it needs is different: nothing
has happened yet, it has only been asked. When the entity accepts it, record
the request as started, and let the handler of the later fact complete it.
A `Void` for a document whose issue is not yet complete writes
`VoidInitiated`, and the handler of `Issued` then writes `Voided`. Name the
started fact `<Fact>Initiated`, so that a reader of the stream sees a
process that has started and is not complete, and recognises the same case
in every component.

A command handler also tries to accept commands in any order. It balances
that against two costs: the entity's own state must stay correct, and the
complexity must stay low. Accept where it is cheap: a fact that only adds to
the entity, and changes nothing else, can come before the fact that it seems
to follow. Refuse, with an answer, where to accept would need the entity to
hold or pair messages that have not arrived, or would break a rule that the
entity keeps, such as a booking checked against the seats left when it
arrives. A command sent again is the usual case, and its own id makes it
cheap: see "Every handler is idempotent".

**Why:** if every message had to be accepted in every order, the cases would
grow with every pair of messages, and each case is a guard that every reader,
change and test pays for. One design recorded the void of a share that arrived
before the share, with a set of early voids, amounts that could be missing,
a path of their own, and eight specs. The component that wrote both messages
wrote a void only after its issue, so the order could not happen, and only
the specs' controls ever reached that code.

**In the model:** for each pair of messages whose order matters, say whether
accepting both orders is cheap. If it is, accept both. If it is not, name who
guarantees their order: if a producer does, design for that order, and name
the producer in a note. If nobody does, walk both orders: a credit note
recorded before its invoice, for example, which the screen marks until the
invoice arrives. A handler of another component's event writes the fact when
it arrives, and no event's name says that the fact waits. A command handler
that refuses a command because of what has or has not arrived before it says
why, in the model: what accepting it would cost.

### Write events in the order in which their facts make sense

A component writes its own events in the order in which their facts make
sense: a thing before a change to it, and a change before its reversal. A
consumer reads the events in that order, so a change written before the thing
that it changes must still make sense on its own.

Where an order that can happen would break that, prefer the order as it comes
when the events agree in either order. A correction of a document's due date
that arrives while the document's issue is in progress is recorded when it
arrives, and the issue then carries the corrected date. Hold a change back
until its thing exists only when the early change would mislead. Then write
it in the same write as the thing, after it, with no event that says that a
change waits.

**Why:** holding a change back costs state or a read at every message. One
design held back each void that arrived before its document, so that it could
write the void after the document. To know what it held, the handler of every
document read the whole stream, for an order that the document's producer
never wrote.

**In the model:** for each event that can be written before the thing that it
changes, say whether the two events agree in either order. If they do, write
the event as it comes. If they do not, say what holds it back, and in which
write it is written.

### Write from what the stream knows

Write each requirement, condition and note from what is known: the messages
that have arrived on the stream. A fact that another component owns exists
for this stream only from the moment it arrives. Never describe a state that
the stream cannot see, such as a void "in flight", "pending" or "not yet
arrived", and never a gap measured from outside, such as "the consumer's
lag". A condition about another component's fact names what the stream has
recorded: "the worker's stream has recorded a void for the document".

**Why:** in a distributed system with no two-phase commit, a component always
finds out about another component's facts later, and it can never know that
something is on its way. A rule written from outside promises what no handler
can check, so it seems to disagree with the scenarios that show the later
arrival, and a reviewer stops trusting the list. A rule "a voided document is
not paid" read as broken by the scenario in which a void arrives after the
payment.

**In the requirements and the model:** a requirement about another
component's fact says what the system has recorded: "the system MUST NOT pay
a share whose void it has recorded". A handler's condition or a note names
what the stream has recorded. What happens when the fact arrives after a
decision is a separate scenario, written as an arrival: "a void that arrives
after the payment".

### Guard only where it is strictly necessary

A stream gets a message from another stream in two ways: it subscribes to
the other stream's events, or the other stream sends it a command. Nothing
else is sent to a stream. A handler can refuse either, but the refusal means
a different thing:

- **A command** asks the stream to decide, so the stream is always free to
  refuse it. Keep the refusals to those that are strictly necessary, and
  leave the rest to the application or to a correction. A design is often
  simpler when it is organised so that a command is never refused, because
  then no sender has to plan for a refusal. A check that completes a set of
  checks on the same command may stay for consistency ("Design for least
  surprise and solubility").
- **An event** is a fact in the stream that owns it. A subscriber can decline
  to process it, but it cannot undo it: the fact stays in its own stream,
  whatever the subscriber does. So a subscriber records the fact and corrects
  forward.

A command that records an action already taken in another system shows both
sides. When the money that it records moves only later, it can still refuse:
it refuses an item that has since been cancelled, and the person corrects the
other system before the money moves. It need not check a date that only a
stale screen could get wrong, when the check would make the component turn
times into dates and add guards to other commands. It can check a date that
every command able to break it writes to the same stream: that guard needs
nothing new, and the stream keeps it in every order of arrival.

**Why:** every guard costs a rejection, a reason, and often another guard to
keep it true. One design's date check would have made the component turn
times into dates, and needed refusals on two other commands that existed only
to keep it true.

**In the model:** a refusal is a branch of a handler of a command, never of a
subscribed event. For each one, say why it is strictly necessary. If nothing
needs it, move the check to the application, or let the command through and
correct forward. Before you propose a refusal, check it against the other
rules here: a blank attribute is the command's validation, and a message can
arrive in any order.


### Keep the component's facts true, and leave policy to people

A component refuses a command only to keep its own facts true: an item
settled twice, money for a voided document, figures that disagree. It does
not refuse a command to enforce how the business ought to operate, such as
closing a book while some of its accounts are still open, or paying a person
outside the payroll. Those are policies. The business decides them, they
change, and a person can have a good reason to act against one. The component
records what the person did, and what follows from it, truthfully. Whoever
sends the command, a screen or the people who operate it, keeps the policy,
and the design names what a person does to put a mistake right.

**Why:** the edge cases of operation have no end, and each one that a
component tries to stop costs a refusal, a reason, a scenario, and often a
second guard to keep the first one true. One design could close a book from a
time, and could not tell whether documents after that time were still to come.
A guard would have needed the book to keep every document. The business
decided that whoever closes the book checks first that its accounts have
finished.

**In the model:** for each refusal, ask whether it keeps one of the
component's own facts true, or enforces a policy. Take out a refusal that
enforces a policy. Leave the policy to the sender, and write it down in
"Problems found" as a limitation, with its escape hatch.

### A command's own attributes are checked by its validation

A check that needs nothing but the command's own attributes is the command's
validation, at the sender, not a refusal by its handler: a required attribute
is present and not blank, an id is a UUID, a revision is an integer, a time
is in ISO 8601. An invalid command never reaches the command stream. For
example, a `Void` is refused there when its `reason` is blank.

So a missing or blank attribute is never a rejection reason or an ignore. A
handler's rejections and ignores are decisions from the entity's state. A
condition that depends on state is not validation either: when a note is
required only for some approvals, the application requires it.

**Why:** a rejection for a blank attribute adds a reason, a branch and a walk
for a check that the sender already makes, and that the handler never sees
fail.

**In the model:** on a command, an attribute without `?` is required, and its
validation refuses it missing or blank. Do not list that as a reason or an
ignore. When a requirement says that a command carries something, such as
"with a note", its row in Design coverage names the validation.

### Stop the line on incoming data that is wrong

A handler that cannot read a message, because a value that it needs is
missing or in a form that it does not know, raises an error and stops. It
does not skip the message, guess a value, or log the message and go on. The
component host reports the error, and the consumer starts again at the same
message and fails again, until the fault is corrected where it is:

- a fault in the handler is corrected by a release that reads the message;
- a fault in the message is corrected in the component that wrote it, and a
  sysadmin corrects the stored message from that component's own records.

Nobody moves a consumer past a message. This is "stop the line": the fault is
fixed when it is found, not carried forward.

A stop is not a guard. A guard refuses a fact for a business reason, which
"Guard only where it is strictly necessary" forbids for a subscribed event. A
stop says that the data is not yet a fact that the handler can record. It is
also not a domain failure: a domain failure is an outcome that the business
expects, so it is recorded as an event; wrong incoming data is a fault, so it
stops the line.

**Why:** a message that is skipped or read with a guessed value loses or
changes a fact, and nobody knows. The result is found later, if at all, far
from its cause. A stop is loud, and its cost is a wait: every message behind
it in the category waits until the fault is corrected.

**In the model:** no `ignores` entry covers a message that the handler cannot
read. The requirements say what stops and how it is corrected, and the design
accepts the wait as a problem with its own id.

## Simplicity

### Design for least surprise and solubility

A component should do what a reader expects of it: the principle of least
surprise. Its process should also be easy for an engineer to understand: its
solubility. When two designs are equally correct, choose the one that
surprises less and reads more easily.

One result: a check that is one of a set on the same command may stay for
consistency, even when it is not strictly necessary, because a gap in the set
reads as a mistake. A refusal of a payment with nothing to pay can stay beside
the other checks on a payment, even when the screen would stop it anyway.

**In the model:** when two choices are close, say which one surprises less,
and record that reason with the decision.

### Compensating events are a warning

When a design keeps adding events that take back, undo or apply again what
other events did, to deal with one scenario after another, stop and raise it
as a concern. Each one is a new path for the walks to cover, and together
they usually patch a shape that is wrong. Look for ways to reduce the
complexity before you add the next one, and start with the list below.

For example, a component recorded incoming documents from a start time, and
each customer's agreement decided which recorded documents were paid. When the
change-over to the new system had to happen later, the first design moved the
recording start time later. That needed an event to take records back out, an
event to put them back if the time moved again, and a rule for records that
had already been paid. The simplification: an agreement may not start before
the recording start time. A later change-over is then a later start of the
agreements, the documents recorded before an agreement's start are never paid
through it, and nothing recorded is ever taken back.

**In the model:** when a handler only takes back or applies again what another
handler wrote, say so in the model's `questions`, and record the concern in
the design document's Open.

**Ways that complexity has been reduced:**

- **Let the entity that acts be bounded by what is recorded.** Record facts
  generously, and let a later decision, made by the entity that acts, choose
  which of them count, with the rule that it may not reach back before the
  recording starts. A change to what is acted on is then a change to that
  entity, not to the records, and no record is ever taken back. The recording
  start then only needs to move earlier, which only adds records.
- **Look for a rule or a command that already covers the case.** Read the
  requirements and the commands before you add a message: a constraint may
  already stop the case from happening, and a command may already carry what
  it needs. In the proposal, name the nearest one and say why it is not
  enough. If a second new message is needed to patch the first, look again
  for a simpler shape.
- **Keep operations off the stream.** A replay or a backfill is a step that a
  person or a tool does, not a fact about the entity. A message that combines
  a fact with an operation cannot be named ("Name messages in plain business
  words").
- **Correct forward with a new fact, not with a compensation.** Record what
  happened next, such as "paid, then cancelled: money is owed back", instead
  of undoing what happened. A compensation is often impossible once money or
  goods have moved, and it adds coupling.
- **Follow the real process, not states added for it.** Ask how people do the
  work before you model a pause in it. When they do it in one sitting, a held
  or prepared state, with its discard and its ageing, is not needed.
- **Do not lock where a person is on every path.** A lock protects a step that
  a machine does with no person in it. Where a person decides each step, a
  missed correction can be put right in the next one.
- **Decide in one place, and record in the other.** When two places would
  calculate the same thing, let one calculate, and let the other record the
  result and check the inputs that it started from. Otherwise the two
  calculations must stay the same, or correct work is refused.
- **Accept a rare limitation that leaves true information.** A guard or an
  event that costs more than the breach is not needed ("Guard only where it is
  strictly necessary"). Write the limitation down, so that the reviewer can
  agree to it.

### Record every "simpler if" decision

When a decision makes the design simpler, "this is simpler if that", write it
down at once: the decision, what it removes, and what it costs. For example, a
stream that holds the one agreement between two parties, with its terms and
all of its starts and ends, removes three questions: a calculation uses the
terms as they are, one payment can hold items from two periods, and a restart
is a new start of the same agreement. The cost: an item is calculated with
the terms as they are when it is paid, not as they were when it was issued.

**Why:** these decisions are the easiest to lose. Afterwards the simple design
looks obvious, and nobody can see the questions that it removed. A reviewer
then opens them again, and nobody can show that the answer was not easy to
find.

**In the requirements and the model:** record it in the design document's
"Model selected", and as an entry in the change log, with what it replaced. A
scenario note can point to it, but a note is not the record.

## Keeping the documents true

### When a term changes, change it in every current document

A term is a word that the design gives a special meaning: an entry in the
design document's Terms, a requirement id, or the name of a message, an
attribute or a rejection reason. When a decision changes a term, change it in
the same commit in every document that says what is true now: the design's
own files, the model and its panels included, and the project's guides. Do
not leave it for a later rewrite. Leave history as it is: the
change log, any work log, and each document with a date in its name, such as
a plan for one piece of work. Each records what was true on its date. A
quotation, or an account of what happened, keeps the words of its time.

When the decision that renames a message also changes its attributes or what
its handler does, put the whole decision into the model in the same commit,
so that the model never shows a new name with an old shape.

**Why:** a reader takes each word in a current document as current. A design
document kept an old term for a later rewrite, after a decision had replaced
it. The next reader used the old term in a proposal to the reviewer, who had
to correct it. A question asked in an old term can also get an answer about
the old thing. A design that kept a renamed command's old name in its model
also hid the reason for the rename: the new name gave the command's undo a
noun.

**In the requirements and the model:** before you commit a decision that
changes a term, search the design's folder and the project's guides for the
old term in each of its forms, such as the verb, the past tense and the noun.
Change each use outside the history.

### Say which position: a stream's or the store's

A message has two positions. Its position, "P" for short, is its place in
its own stream, and it starts at 0. Its global position, "GP" for short, is
its place in the whole message store. Each sentence, step and diagram that
gives a position says which of the two it is. A design can show either one,
or both: the rule is only that a reader always knows which.

A category has no position of its own. A consumer reads a category in the
order of global position, and the sequence that a sequence check records is
a global position.

**Why:** the two put messages in different orders, and a rule of the design
can rest on either. A walk said that a replay of a category "had reached
500" when a change made an "earlier" document wanted, "at 300". Both numbers
were global positions. The document's own date was later than the others',
and that date was the reason that nothing had copied it yet. The reviewer
took "earlier" to be the document's date, and could not see how the case
arose.

**In the model and the scenarios:** a comment or an `idempotence` line says
"position" for a place in a stream and "global position" for a place in the
store. A step's Data, and a diagram, give a number as `P 2` or `GP 300`.

### A pattern in a model is not a rule

When an existing model does something that this skill does not allow, follow
the skill and raise the pattern as a question. Do not copy it to new places.

**Why:** a pattern copied from a model looks agreed, and it spreads a
mistake. In one design, a handler listed its idempotence ignore in `ignores`,
and that pattern was copied to six more handlers, although the model format
says not to list the idempotence ignores.

**In the model:** put the pattern in the design document's Open until the
reviewer decides.

## Patterns you will meet

From the purchase order example and the designs before it:

- **A request to another component.** Record the intent (`…Initiated`). Send
  the command and record that it went (`…Sent`). Then record the reply
  (`…Added` or `…Rejected`). From the `…Initiated` to the reply, the request
  is in progress.
- **A correlation id.** Put an id on the request (`addition_id`, a UUID v5 of
  the target's id and the command's id) and copy it onto the reply. The
  requester ignores a reply whose id is not the one that it waits for.
  Without it, requests to A, then B, then A again can make the requester act
  on the reply to the first A.
- **Cancel by clearing the pending id.** To abandon a request in flight, clear
  the pending id. The late reply is then ignored. The handler that sends the
  request checks the pending id too, so a request that is not yet sent is
  never sent. Without that check, a cancel handled before the send leaves the
  target holding what the requester has abandoned (the example's scenario 4).
- **Undo early.** When a new request replaces one that is still in flight,
  send the undo, such as `RemoveAssignment`, at once, and assume that it
  succeeds. The purchase order design chose this over rejecting the second
  request.
- **Pass a rejection through.** The requester's rejection copies the reasons
  of the reply. The screen must show a sensible message for a reason that it
  does not know.
- **One stream before a workflow.** When an invariant fits in one stream, keep
  it there. One design rejected a stream for each payment with two-phase
  holds, and compensating events, because its invariant fitted in one stream
  and a person's action in an outside system sat inside the window.
- **Select by query, not by reaction.** Things that a person chooses from are
  shown from a read model built from this component's events, with their
  states computed at query time. Nothing gets stuck when messages arrive out
  of order.

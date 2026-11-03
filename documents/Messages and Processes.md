## Defining the Requirements

Messages, protocols, processes, and transactions are inseparable in OLTP architecture – they are just different views of the same business reality.

### Messages

In OLTP, a message is a structured request or response between autonomous parties, carrying both data and an expectation of action. A message is not just an event or a packet of data moving between devices; it is the thing that starts work, carries business meaning, and often requires a response (a response is a message that does not, necessarily, require a response). A message says what is to be done, who is to do it, and often by when.

### Protocols

A protocol gives messages meaning. It is the metadata that tells each side how to interpret the data, how messages are sequenced, and what counts as success, failure, retry, or correction. In that sense, a protocol externalizes part of the processing logic: instead of burying meaning inside one program, it makes the conversation explicit between cooperating but autonomous entities. In banking, this was essential because the ATM, the bank application, journals, statistics, and customer-facing devices all had to coordinate through agreed message formats and rules. Message numbering, acknowledgment conventions, resend requests, and duplicate detection were all parts of the protocol needed to achieve "exactly once" behavior.

### Transactions

A transaction is the mechanism that makes the effects of those messages dependable. In the simple database view, a transaction is "begin, update, commit." But in the real OLTP problem, that definition is incomplete. The real problem starts with receiving a message, updating the account and related hot-spot data, recording the journal entry, and preparing the response message. If the request is committed but the response is lost, the business action is incomplete. So, the real transaction is not merely a database update; it is a unit of coordinated state change across data and communication. A process is framed by messages at both ends, not by database operations alone.

### Processes

In OLTP systems, the user is not "having a discussion with a database," but with a bank. The interaction is therefore a conversation between autonomous parties, mediated by messages. In that sense, processes are really message-governed workflows. The ATM sends a request, the bank responds, the ATM acts, and further messages confirm what actually happened. The process is the total sequence of the two partner's workflows; the messages are the links that connect its steps.

### Lessons Learned

Because the internal state of the other party is not visible, the message becomes the only reliable trace of the interaction. As a result, messages have to be stored, recoverable, and treated with the same seriousness as a database record.

To achieve that goal, messages must be treated as durable, transactional objects. For one partner, "Send a message" effectively begins a transaction as does "Receive a message" for the other partner. And "processing" includes not only updating the account but also doing "the other stuff" such as updating statistics, notifying a teller, and – critically – creating and sending the response which is the "next message." A message is "a record where a reaction is required." That is a strong statement: messages are not side effects of the process; they are part of its state and control structure.

This leads to a deeper point: messages are the observable trace of a process, while the processing performed by each partner may remain internally hidden. In interactions among autonomous entities, each participant runs its own workflow and is largely a black box to the other. What is visible, and legally or operationally significant, is the sequence of messages exchanged under a protocol. Those messages reveal what stage the conversation has reached, what commitments were made, and what must happen next. The workflow is long-running and stateful; the message sequence is how that state becomes visible and coordinated across participants.

This is why messaging has to behave like a resource manager. The system has to know not just that a message was delivered, but whether it belonged to a valid conversation state, whether it arrived in order, whether any previous messages had been missed, whether it had already been processed, and whether its effects were recoverable. This requires exactly-once handling, sequencing, idempotence, and keeping messages in the same journal as database changes so that communication and data state remain consistent.

Banking systems (or any OLTP system) must, therefore, treat messaging as part of transaction processing rather than as something outside it. A cash withdrawal is valid only if the bank reserves or debits funds and the ATM actually dispenses cash. The workflow may involve escrow, confirmation messages, and follow-up steps, but from the business point of view it is one coherent act. Messages have to be created and consumed in the context of the transaction that processed them. The journal and queue were not side systems: they were part of the reliability model.

The deeper lesson is that messages, protocols, and transactions form a stack. Messages carry intent. Protocols define the legal structure of the conversation. Transactions ensure that the conversation and the database remain consistent, recoverable, and auditable. Processes are triggered by, consume, and create messages.

Messages define, trigger, and document processes; processes consume, generate, and validate messages. In early OLTP, especially ATM systems, correctness does not mean merely changing a balance correctly. It means ensuring that the message that requested the action, the internal updates, and the response message all form one coherent, recoverable whole. That is why these systems were built around end-to-end message-driven workflow rather than around isolated database updates.

In classic OLTP, especially with IMS/Fast Path, this combination made it possible to achieve both high throughput and extreme reliability. The result was not just fast database processing, but a system in which communication itself became durable, ordered, and legally meaningful.
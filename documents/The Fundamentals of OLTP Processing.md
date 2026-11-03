# The Fundamentals of OLTP Processing

## Executive Summary

Online transaction processing, or OLTP, is often described as the rapid execution of short database transactions. That definition is correct but incomplete.

The fundamental problem addressed by the first OLTP systems was not simply how to update a record quickly. It was how to conduct a reliable business interaction, in real time, between autonomous parties with computers, storage devices, communications networks, and applications that could fail at any point. The solutions developed in those OLTP systems provide the basis for solutions in the modern world of long running processes, events, and multiple participants – for sagas.

The early automated teller machine provides the clearest example. A customer requested cash from a bank through a remote device. The request had to be authenticated, transmitted to a central computer, checked against the customer's available funds, approved or rejected, reflected in the bank's accounts and operating statistics, and answered with a message instructing the ATM what to do. The bank then had to know whether the ATM actually dispensed the cash.

This interaction established the essential elements of OLTP: current-state data, inventory control, transactions, messages, journals, ledgers, concurrency control, workflow, and recovery. IBM's IMS and IMS/VS Fast Path developed many of the techniques required to combine those elements at scale, including main-memory databases, hierarchical data structures, specialized hotspot management, group commit, log-write-ahead techniques, application journals, transactional messaging, and continuous preparation for restart.

Although hardware has changed dramatically since the 1970s, the underlying business problem remains. Modern applications still manage inventories, coordinate independent participants through messages, reserve resources, handle uncertain outcomes, and reconstruct processes from immutable histories. What has changed is that a single transaction is now frequently one step in a longer-running saga composed of many parallel workflows.

## From Batch Processing to Online Banking

Before OLTP, most commercial data processing was organized around batches. Bank branches gathered transactions during the day and sent them for processing later. Computers could update accounts overnight, generate reports, and produce paper records for use the following day. Customers generally interacted with tellers, and access to an account was often tied to the branch that held the relevant records.

This model simplified processing. A batch program could well be the only actor updating the database. The database could be taken offline, and all transactions could be processed in a controlled sequence. If something failed, processing could be restarted from a known point.

The introduction of online banking and ATMs removed those simplifying assumptions. Thousands of customers could initiate transactions concurrently. The database had to remain available while it was being updated. Each transaction had to complete independently, and there was no longer a single clean point to which the entire system could be rolled back.

The two major industries that adopted OLTP were banks with ATMs and airline reservation systems. Both industries required speed, scalability, and availability. Banking also demanded extreme reliability in an increasingly all digital environment where a discrepancy was not merely inconvenient but could violate financial and regulatory obligations. An airline could both retain a physical ticket as a record of the transaction and treat overbooking as "cost of doing business."

Work on IBM's IMS Fast Path began in 1974 to address these demands for the banking system. The mechanisms developed eventually supported transaction rates measured in the thousands per second and continuous operations lasting years.

### OLTP Systems as Inventory Management

The debit-and-credit transaction is the traditional model of OLTP, but it is also a special case of a broader problem: inventory management.

An inventory contains resources. A debit/credit transaction asks whether some quantity or item is available and, if so, issues it. The inventory may consist of dollars in an account, units of a product, hotel rooms, airline seats, tickets, computing capacity, digital licenses, or delivery slots.

As inventory management systems, the common business question is: There is something in inventory, and someone wants to acquire, reserve, transfer, or consume it.

Banking provided the foundation because money is a particularly convenient inventory. Dollars within an account are cumulative and interchangeable. Withdrawing \$100 does not normally require selecting particular dollars. The system can validate that the balance is sufficient and reduce an aggregate quantity.

Many modern OLTP applications follow the same pattern. A merchant reduces quantity on hand. A ticketing system reserves admission capacity. A cloud platform allocates processing resources. A hotel blocks a room for specified dates. An airline assigns a seat.

However, not every inventory behaves like money. Airline seats are distinguishable by location and characteristics (aisle, window, business-class, general-seating, etc.). Hotel rooms are associated with dates and room types (lower floors, high floors, square footage, etc.). A customer changing a reservation is not performing a simple cumulative debit. These differences become important when a short transaction is extended into the longer process of sagas.

### The Debit/Credit Interaction

A cash withdrawal begins when a customer formulates a request at an ATM. The ATM packages that request as a structured message containing information such as the terminal identity, customer credentials, account, amount, transaction type, and message sequence number.

The message is sent to the bank's central computer. Centralization was essential in the original systems because the authoritative account inventory was held in one place. The ATM could not independently determine the customer's true balance. The ATM was an autonomous device communicating with an autonomous institution with the bank's system was the authority for the account.

The bank then had to perform several operations:

1. Receive and validate the request.
2. Authenticate the customer.
3. Locate the account.
4. Determine the available balance.
5. Approve or reject the withdrawal.
6. Reserve or deduct the requested amount.
7. Update branch, terminal, and bank-wide statistics.
8. Record the activity in the appropriate history.
9. Create a response message.
10. Return success or failure to the ATM.

The ATM's workflow and the bank's workflow were separate. The ATM authenticated the user, requested cash, received approval, and dispensed money. The bank received the request, required authentication, verified the credentials, reserved the amount, and sent approval. Messages connected the steps of those workflows.

This distinction is fundamental. The customer is not having a conversation with a database. The customer is interacting with a bank through a device. The database update is just one internal part of a larger business conversation that begins with a message and ends with another message.

### A Transaction Is More Than an Update

A simplified benchmark may represent a debit/credit transaction as reading an account, changing a balance, updating a few statistics, and committing. This is useful for measuring part of the workload, but it excludes much of the real transaction.

TPC-A, for example, concentrated on the central debit/credit processing step. It did not fully represent the customer preparing the request, the ATM communicating with the bank, the bank returning its answer, or the ATM dispensing the cash. It therefore measured a small (though important) section of the complete business interaction.

The full transaction must preserve the relationship between the request, the database changes, and the response. A technically correct balance update is not a successful withdrawal if no cash is delivered. Conversely, dispensing cash without recording the withdrawal is also a failure.

This is why messaging is not merely an attachment to transaction processing. Messaging is part of the transaction's meaning.

### Messages Between Autonomous Parties

An ATM and a bank are separate agents. In broader business-to-business systems, the agents may also be legally independent companies. Each participant controls its internal workflow, applications, and data. One party generally cannot inspect the other party's internal state.

What the parties can observe is the sequence of messages exchanged under an agreed protocol.

A message carries structured information and an expectation of action. A withdrawal request asks the bank to make a decision. An approval instructs the ATM to dispense cash. A completion message reports what the ATM actually did. Each message advances the process.

Messages are also, therefore, the externally visible trace of the interaction. In a business relationship, message also become the legally significant evidence of what was requested, promised, approved, rejected, or completed. Internal workflow state is private; the exchanged messages are shared evidence.

For this reason, messages must be created and consumed within the same transactional context as the associated data changes. A message should not be treated as an unreliable side effect emitted after the database commits. The system must either preserve both the change and the message or preserve neither.

A useful definition is that a message is a database record that requires attention. Ordinary state data records what is currently true. A queued message records work that must be performed.

### Handling Missing and Duplicate Messages

Communications can fail at every boundary. A request may be sent but not received. The bank may process it and fail before returning the response. The ATM may receive an approval, dispense cash, and fail before reporting completion. A retry may cause a message to be delivered twice.

The original ATM protocols addressed these cases by numbering messages sequentially and retaining histories of sent and received messages. Each participant knew the last message it had successfully received.

If a bank received message 104 after message 102, it could detect that message 103 was missing and request retransmission. If the bank received message 102 after processing message 103, it could identify the new message 102 as a duplicate and avoid than processing the message twice. Each participant had to retain enough history to replay messages when requested.

This is the operational foundation of exactly-once processing. It does not mean that a network can physically transmit a packet only once. Networks may retry. Exactly-once behavior means that the business operation is recognized and applied once, despite loss, duplication, restart, or retransmission.

The retained messages also support reconciliation after a system failure. The ATM and the bank can compare their last confirmed message numbers and determine whether one side missed a request or response.

### The Journal, the Ledger, and Statistics

Early OLTP systems had to maintain three different forms of information that are sometimes confused: the system journal, the business ledger, and operating statistics.

The **system journal** exists for recovery. It contains the compact information required to reproduce committed work or undo incomplete work after failure. It is optimized for rapid writing and restart, not for human reporting.

The **ledger** records, as a time series, the history of business decisions and activities. It can answer questions such as what happened to a customer's account, what a branch did during the day, or how the institution's position evolved. It is a business-facing, insert-only history associated with the order in which transactions commit.

**Statistics** summarize current activity. A bank may maintain totals for a terminal, branch, transaction type, or the institution as a whole. These aggregates are needed to understand the bank's present operating status.

The journal serves the machine's need for recoverability. The ledger serves the organization's need for memory, audit, and reporting. Statistics serve management's need to know what is happening now.

All three could become bottlenecks. Many concurrent transactions might try to update the same bank-wide counter or append to the same ledger area. These highly active resources became known as hotspots.

### Concurrency and Hotspots

Conventional get-and-put processing performs poorly on a hotspot. A transaction locks a record, reads it, modifies it, writes it, and retains the lock until commit. If every transaction updates the same counter, the entire system becomes serialized behind that record.

IMS Fast Path addressed this problem through the in-memory Main Storage Databases (MSDBs) and the unitary VERIFY/CHANGE operation. Instead of reading a counter and writing a replacement value in two operations, an application could verify a condition and make the change in one operation (i.e. If balance is greater than requested withdrawal, debit the balance by the requested withdrawal). The record was unavailable to other operations only for the single VERIFY/CHANGE instruction.

This contained the essential elements of optimistic concurrency control. Transactions could prepare changes concurrently, while the system performed final validation and application during commit.

Different types of data received different concurrency strategies. Frequently accessed aggregates were kept in memory in memory in the MSDBs. Large, less-contentious account data was organized on disk in Data Entry Databases (DEDBs). In the DEDBs, historical records (effectively, an account level ledge) were stored as immutable sequential dependents linked to account roots.

Sequential dependents were immutable after insertion and were ordered by commit time. They could be retrieved through an individual account's chain or scanned chronologically for batch processing. Space allocation was deferred until commit so that many transactions did not compete for the same next physical location.

Fast Path's broader lesson was that there is no single best concurrency-control technique for every data type. Current balances, aggregates, histories, messages, and large account records have different access patterns and should not be forced into one locking model.

### Making Transactions Recoverable Fast Enough

Reliability does not require every changed database page to be written immediately to its final disk location. Reliability requires the transaction to be recoverable before its outcome is exposed to the outside world.

The system journal therefore became the critical path. On 1970s disks, a seek, rotational delay, and block write could consume tens of milliseconds. For an interactive service expected to respond in roughly a tenth of a second, that cost was severe.

The Log Write Ahead Dataset reduced the delay by writing a small journal record at a location requiring little or no seek rather than waiting to fill and position a large conventional block. Later, the more compact final journal could be written efficiently in bulk. The technique reduced the time required to reach recoverability from roughly 30 milliseconds to around one or two milliseconds.

Group commit further reduced cost by allowing multiple transactions to share one physical journal write. As workload increased, activities were bunched together. The important measure became the number of expensive operations rather than the number of transactions included in each operation.

Fast Path commit processing acquired the critical locks, assembled journal after-images, performed the protected updates, and released the critical resources before waiting for the journal buffer to reach external media. The transaction's results were not externalized until the journal was safely written, but hotspot locks were held only for milliseconds.

This separation between internal completion and external visibility was crucial. The system could optimize internal work while preserving a firm rule: do not tell the outside world that the transaction succeeded until the transaction can survive failure. The transaction is complete not when the change is committed but when the change is recoverable. The amount involved was held in escrow until finally updated.

### Hierarchical Data and Structured Messages

IMS used the most sophisticated data storage system at the time: DL/1 hierarchical databases. This was, in practice, an advantage because business information is naturally hierarchical. A bank contains regions, branches, terminals, customers, accounts, transactions, and line-item details. A travel request contains a traveler, itinerary, flights, hotels, dates, preferences, prices, and conditions.

As a result, the hierarchical model matched the way business objects were assembled and navigated. Modern JSON serves a similar purpose by allowing nested, name-value structures that can evolve without forcing every participant into one rigid tabular representation.

This matters because messages must carry the complete structure needed by autonomous parties. A fixed collection of scalar columns is often inadequate for expressing a business document, request, offer, or response. The protocol must establish shared meaning, while each organization may map the message into its own internal data model.

SQL's relational model became highly successful for state management and queries, but traditional SQL systems generally treated messaging as external to the database transaction. That separation hid a central OLTP requirement: communication and data changes must remain consistent.

### Failure Is an Expected Operating Condition

The early OLTP architects assumed that programs, processors, storage devices, communications links, and entire systems would fail. The goal was not to prevent every failure. The goal was for the system to be able to recover in less time than a normal transaction so that, should the system fail, the system would recover without the participants noticing.

Extended Restart Facility, or XRF, kept a backup system synchronized by allowing it to follow the primary system's journal and control state. When the primary failed, the backup did not need to reconstruct the entire database from the beginning. It already possessed most of the required state and needed to resolve only the work that had been active at the moment of failure.

The result was takeover in seconds rather than hours. Terminals remained logically connected, message sequence numbers supported reconciliation, and customers could continue without being aware that processing had moved to another system.

The deeper principle is that recovery should begin before failure. A system should continuously maintain the information and alternate capacity required to restart. Waiting for a crash before preparing for recovery is too late for mission-critical OLTP.

## What Hardware Has Changed

Modern hardware has relieved many of the constraints that shaped the first implementations.

Storage capacity is vastly larger, so applications no longer have to discard context as aggressively. Faster processors reduce the need to remove every instruction from the execution path. Solid-state storage greatly lowers random-access and journal-write latency. Networks now connect many distributed systems rather than only terminals to one central computer.

Yet additional hardware has not removed the conceptual problems. It has often allowed applications to distribute across more services, databases, queues, regions, and organizations. Conversations can involve more than two participants.

A modern system may have plentiful compute capacity but still fail between updating a database and publishing an event. A fast network may still partition. A durable queue may still deliver a message more than once. A reservation may still expire while another service believes it remains valid. The old questions—what committed, what message was sent, what was received, and what should happen next—remain.

## The Modern Problem: Sagas and Process Management

The original ATM transaction can be viewed as a short workflow joining an ATM and a bank. Modern applications frequently involve longer-running processes with more participants operating in parallel with inventory assets that are not consumed immediately but reserved to be consumed later. These processes are commonly called sagas.

A travel-purchase saga may involve a customer, airline, hotel, payment provider, employer, and ground-transport service. Each participant owns its inventory and executes its own local transactions. No participant can lock every resource across every organization for the duration of the process.

The journal therefore becomes more than a single time series clustered by commit time. A modern process consists of multiple time series progressing in parallel. Each service records its own events, while messages connect one workflow to another.

Materialized views can present the current state of the saga: flight offered, room held, payment authorized, approval pending, or compensation required. These views are derived from immutable histories, but they are organized around the process rather than only around global time.

Processes communicate through events and messages, but the distinction remains important. An event records that something occurred. A message directs information to a recipient with an expectation that the recipient will react.

### Escrow and Non-Identical Inventories

Sagas also expose the differences among inventory types.

Money is cumulative and interchangeable. Withdrawing \$100 can be represented as reducing the account's available balance while holding the amount in escrow. If the process succeeds, the escrow is finalized. If it fails, the reservation is released.

Airline seats are not identical. Reserving seat 12A cannot always be compensated by assigning seat 34B. Hotel inventory is associated with dates, room classes, and cancellation rules. Changing a hotel stay is not equivalent to adding or subtracting a cumulative quantity.

Modern systems therefore need explicit representations of intent, reservation, ownership, custody, expiration, and compensation. Escrow represents an expected future state: a resource is no longer freely available, but final transfer or consumption has not yet occurred. Participants need to be notified when changes are made to a saga's various escrows (e.g. a flight is canceled, a hotel is rebooked). Participants subscribe to events on escrow, specifying what changes to the escrow the participant is needs to be notified about so that participants can compensate (e.g. stay an additional night at the hotel).

As IMS/VS Fast Path did with banking transactions, these operations that are required by sagas should be supported by the process infrastructure rather than implemented repeatedly in every service. Otherwise, much of each application becomes code for detecting incomplete work, reversing reservations, and rebuilding context after failure.

### The Single Source of Truth

In sagas, every inventory item must have an authoritative owner. Other services may maintain caches, search indexes, analytical views, recommendations, or process-specific projections, but only one source should decide whether a particular item is available and how its state may change.

This does not require all information to reside in one physical database. It requires unambiguous authority.

Other agents subscribe to the authoritative source and maintain local materialized views. Because propagation can fail, subscriptions must support detection of gaps, replay, retrieval, duplicate suppression, and reconstruction from retained history. This is the modern equivalent of numbered ATM messages and resend protocols.

The architecture therefore shifts from query to subscription, from mutable state to immutable evolution, and from isolated transactions to sagas and processes.

## Conclusion

The fundamentals of OLTP were established while solving the first online banking problems. A reliable transaction had to begin with a structured message, consult authoritative inventory, perform protected state changes, update operating information, record an immutable history, and return a recoverable response.

IMS and Fast Path demonstrated that performance and reliability had to be designed together. Specialized concurrency control handled hotspots. Hierarchical structures represented business data. Sequential dependents created durable histories. Journaling, group commit, and log-write-ahead techniques made transactions recoverable quickly. Transactional messages connected autonomous participants. Continuous restart preparation made failure nearly invisible.

Modern applications operate on faster hardware and across far more distributed environments, but they still solve the same fundamental problem: coordinating changes to inventory through reliable conversations among autonomous agents.

The unit of business is not merely the database row. It is the process. Transactions make each local step recoverable. Messages connect the steps. The journal preserves their evolution. Subscriptions propagate authoritative change. Sagas manage the period in which some work is complete, some is reserved, and some remains uncertain.

The central lesson from the origins of OLTP is therefore enduring: correctness requires treating data, messages, transactions, and workflow as one integrated system.
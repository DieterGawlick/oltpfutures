# Making OLTP Work

At the start of the 1970s, the most challenging application in IT was managing a bank account online. More precisely: Moving from a batch-oriented, overnight processing world to one where the electronic relationship between a bank and all of its customers in was managed in real time including withdrawing money at ATMs, opening accounts, moving and money between accounts. What's interesting about the solutions to those challenges is that they work equally well today.

Managing money can be seen as an inventory management problem that requires 100% accuracy. From that point of view, banking is not just the paradigm of all inventory management problems but the most demanding. And many of our current online applications are just variations on that fundamental inventory problem.

## The Simple Problem and the Real Problem

In its essence, managing a bank account is simply an inventory management system…but thinking "in essence" can lead to a significant failure: You can end up defining the problem you'd prefer to solve rather than the real problem that you have to solve.

It would be tempting, for example, to define the problem of "electronic banking" like this:

1\. Begin a transaction

2\. Within that transaction, make one or more updates

3\. Commit (or rollback) the transaction

But, while that's a simple problem, it's not the real problem.

In the real problem, we also need to consider how the application interacts with the user: For example, in the customer's interaction with an ATM, when does the transaction begin? When do we notify the user that the transaction has completed (does the user have to wait until all the updates are written to disk)?

And this ATM customer, while forming our largest number of users (and adding, literally, hundreds thousands of transactions the original banking systems), is only one of the groups an online banking application must support.

For example, after the ATM customers, there are the bank's tellers and other bank agents and, bank management, who are keenly interested in the application's performance in business terms (e.g. number of transactions performed, dollar amounts transacted, and the other statistics that a bank uses to manage its business).

At the end of the list are the auditors and agencies who set the level of record keeping the application has to meet, both to prevent fraud and support regulatory requirements. Those requirements include supporting the customer's physical account book, which was still the legal "instrument of record" for a customer's accounts. Electronic records would have to, eventually, support being printed in a customer's account book.

And all these activities (including bringing a customer's account book "up-to-date") are happening over a network of separate devices that communicate by sending messages to each other…and \*none\* of those messages can be lost.

## The Real Problem

Which means the real problem to be solved looks like this:

1\. Prepare and send a message from some device (ATM, teller's terminal)

2\. Receive a message

3\. Get an account record

4\. Update the account record

5\. Update all online statistics

6\. Record the transaction in a journal

7\. Prepare a response message

8\. Send the response message to the terminal

9\. Commit (or rollback)

Defining the real problem like this identifies some critical issues beyond just supporting the increased number of transactions:

\* That second step – receiving a message – must be part of the transaction to ensure that no message is lost

\* Similarly, preparing the response message must also be part of the transaction (if, for no other reason, so that a message declaring success can be discarded in the event of a rollback)

\* The process creates at least two permanent hot spots (updating the online statistics and adding a new entry to the journal) where there will be multiple processes reading and writing to the same sector on the hard disk

\* In addition, there will also be "transient" hot spots where different users (a teller performing some maintenance activity and a customer at an ATM, for example) will simultaneously be updating the same account

## Diagnosing the Real Problem

And, while that describes the tasks of an online banking system, it leaves out \*how\* those tasks need to be performed. The two most important criteria in this area are speed and reliability.

Unlike the existing batch process, an online, interactive application must operate at the speed of the customer's life. Prior to moving online, a typical batch banking transaction involved roughly 120,000 machine instructions (and that ignores additional instructions required to handle contention) and took ??? minutes.

In an online application, functioning at the speed of the customer's life (with, literally, hundreds of thousands of those customers), there simply isn't time to process 120,000 instructions for any transaction. Any implementation has to substantially streamline transaction processing to improve throughput – down to, for example, ??? milliseconds.

But executing instructions is only part of improving throughput: There's also I/O. The two slowest activities an application can perform are issuing a request to another computer and writing to a disk or a terminal. To support the speed of real life, reducing I/O is also critical while, of course, also guaranteeing that no transaction is lost.

And then there are the hot spots. The traditional answer for dealing with hot spots is record locking. But record locking not only adds additional I/O but stops other processes that use the locked records from continuing…which further reduces throughput. It gets worse: With record locking, as the number of transactions increases, the number of record locks increases, both adding additional I/O and delaying processing at the moment when increasing throughput is critical.

And then there's reliability where the answer really is simple: The application simply can not fail or, at least, not fail in a way that is visible to users. If, for example, the application crashes and must, as part of restarting, reconnect with its terminals reconnecting a hundred thousand terminals would take hours.

So, in the event of a failure (any failure), the application must be able to resume processing fast enough that there is no visible interruption in service. That means not only finishing the processing for all messages received up to the point of failure but processing any messages sent from a terminal during the failure but not received by the application.

## Transactional Messaging

What's essential here is implementing "exactly once" processing: As a message is received multiple times, it's essential that it be written to the ledger "exactly once"; As the ledger is processed, it's essential that the updates performed on the accounts happen "exactly once."

Ensuring that occurred meant treating the incoming messages from terminals and ATMs as database records that were enrolled into the transactions they either triggered or were generated from. For example, a message was only dequeued when a transaction succeeded as just another part of committing the transaction.

## Fast Path Responsiveness

For speed, the focus has to be on fast path processing: Shortening the number of instructions. There are multiple tools for dealing with this but the critical ones are the system's ledger and escrow accounts.

Originally, the ledger was just a record of what transactions had been processed – the ledger was, essentially, a side effect of updating the accounts. To achieve the necessary speed for an OLTP system, the ledger had to become the central activity while updating the actual accounts became the side effect.

Under this new paradigm, as messages were received, they were written to the ledger and committed. Because writing to the ledger didn't involve any seeking or reading (transactions were, by and large, just inserted at the head of the ledger), the number of instructions was reduced from thousands to dozens.

More importantly, because a transaction was now complete when the ledger entry was committed, the response time for processing a transaction was reduced by an order of magnitude, from 30 milliseconds to 3 milliseconds. Transactions could now be handled at the "speed of real life."

Of course, the accounts must be updated…but, with the ledger as the primary update target, updating the accounts was a follow-on activity that wasn't driven by the incoming messages – instead, it was driven by the entries in the ledger. The accounts in the database become just a particular view: the transactions that have been committed from the ledger. And, effectively, updating the accounts from the ledger becomes a batch activity with the correspondingly high throughput associated with batch processing.

This "separation of concerns" meant there was a a highly responsive ledger-based component for managing messages that was coupled with a high throughput component for processing the ledger entries. The result of that high throughout meant that the number of accounts "in process." At the end of any time period, only a small percentage of transactions over that period were "in process" (after an hour, for example, less than one-thousandth of one percent of the transactions were "in process"0.

## Escrow Reliability

But with the account updates lagging behind the ledger entries, there is the possibility of a read operation (retrieving a balance) getting stale information – a balance that did not reflect all of the transactions committed against that account that were committed to the ledger but not yet performed against the account.

While some inventory management systems can live with "eventual consistency" a banking system can not: It's essential that an up-to-date balance (among other critical information) be available at all times to all users (customers at the ATM, tellers at the bank, among other agents).

Here is where the concept of escrow becomes useful. As debits and credits are recorded in the ledger, an escrow account keeps track of the net change to the account. Subsequent updates to any account in escrow would be able to determine if, for example, the balance in an account would support a withdrawal. As updates are performed to the accounts, the amount in escrow would be correspondingly adjusted. When the escrow amount reaches zero, it can be discarded. At any one time, the number of accounts in escrow would be a tiny subset of the total number of accounts.

Leveraging the ledger and escrow accounts also enables supporting "future transactions": withdrawals and deposits that were not to be performed immediately could be recorded in the ledger to be performed at some time in the future and, for withdrawals, the amount to be removed in the escrow account.

Escrow now also becomes another kind of view: It represents the value of the accounts currently in process.

## The New Process and a Two Phase Commit

At the central database, the process now becomes

1. Receive a message
2. Record it in the ledger
3. Update the escrow for the account
4. Prepare a response to be sent as part of the transaction
5. Either commit, finishing the transaction and dispatching the message

Or

Rollback, marking the entry as 'not to be performed,' updating the escrow, and discarding the message (a failure message would be generated automatically)

The two-phase commit is usually thought of in terms of distributing transactions across devices and is notoriously hard to implement. But what we have with the ledger, is a two-phase commit within a single file. And a "single file" two-phase commit is not only relatively easy to implement but with the right support, fast.

## Speeding Commits

The issue with keeping the leger fast is "the time to commit": The time between when the app says to commit any pending changes and when control is returned to the app after the changes are committed. The underlying I/O system was what controlled this: Lock Write Ahead would give you 5 writes per second with the storage system and 50 writes per second would overload the system.

Here, understanding the real problem means recognizing that there are three different commit scenarios, each of which requires its own solution. Those three scenarios are:

\- When traffic is intermittent and, at any time, there only one row to commit

\- When traffic is continuous but within the capacity of the storage system

\- When traffic is high and the number of rows to commit has "piled up" beyond the capacity of the storage system

It's worthwhile to think of as a problem in traffic control. If you have a small number of cars where two roads cross, you can put up stop signs at the intersection. On the odd occasion when two cars show up on the two different roads, each car can wait its turn.

This is the Single Journaling solution: Each row is committed as its time comes. Response time is fast because, typically, there is no wait time for a row to be committed (and, occasionally, when there is a wait time, it's only the time for a one other row to be committed).

If traffic is continuous (think of this as a road with intersections but no traffic on the crossroads) a write to wherever the head is can handle writing to the ledger because you are always writing to the "end of the ledger": The new record goes to the storage system immediately after the previous record.

However, if you have an intersection and having two or more cars at the intersection is common, then the wait time increases dramatically – every car is having to wait for its turn.

In the traffic problem, the solution is to put up a stop light. Instead of having each car wait, we have all the cars on one of the roads wait. But, while all of the cars one road are waiting, \*all\* of the cars on the other road can go through: The cars share a single wait time rather than waiting individually.

This scenario is implemented by a group commit which writes out multiple records at a time. While that reduced the number of trips to the storage subsystem, it did require a locking mechanism to prevent updates to records in the group as the group was written out. The net result was faster than writing out individual records and useful when the number of pending writes was large. A record's wait time to commit was the time to do a single commit of multiple rows – that took longer than committing a single

The issue in choosing when to implement a group commit: When is traffic heavy enough to add traffic lights. Waiting for "enough" records to create a group could impose too long a wait but failing to group causes transactions to wait their turn, waiting for previous transactions to complete.

## Reliability

But that still leaves reliability as a critical task. The metrics here were as stringent as ones for the transaction processing: In the event of \*any\* failure, the system had to be back up in seconds – specifically, in less time than the longest response time for any "normal" transaction. Quantifying that meant we could expect any user to wait no more than two minutes before saying "it's not working" (in the end, we achieved recovery in one minute).

In practice what this means was that the system could fail but could not be seen to have failed. This led to the Extended Restart Facility (XRF) which was facilitated by ledger and escrow – all that was necessary was to keep a second copy of the database and its management software on a separate computer with its own storage sub system. Synchronized the two systems consisted of making sure that all transactions were written to the ledgers for both systems (operations that, since they executing on separate computers and storage systems, could not interfere with each other).

Failing over to the back up system eliminated any cleanup on restart because any transactions in the ledger was either done (and could be ignored) or not done (and needed to be processed as part of the failover). Typically, there was just one block to recover which contained the current pending transaction (it might be more accurate to save "to process" rather than "to recover"). Recovery did not have touch the data in the accounts because that would be handled by processing on the new, current ledger.

That's not to say that effective engineering isn't required to provide suitable implementations. Supporting adding rows to the ledger quickly was enabled by Log Write Ahead Dataset (and further sped up by log-structured merge trees - \[LSM\]{ <https://en.wikipedia.org/wiki/Log-structured_merge-tree}>. LSM dramatically improved the speed of inserts into history tables while also maintaining an index for rapid retrieval (often, by keeping part of the index in memory). Message handling at the ATM and the central store needed to be robust enough that either party could detect if a message had been missed and could ask for a resend (assign sequential Ids to each message and including that Id in any response addressed much of that).

Key questions:

What is left to do

An algebra of databases but not a calculus: missing situational analysis

Next

transactions are sufficient

Processes are what we need to mention
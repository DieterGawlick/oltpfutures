# Reducing Transaction Commit Costs: Cars at an Intersection

One of the essential problems in building systems is handling scale: As the number of transactions increases (i.e. as the system comes under stress) processing costs pile up, choking the system. In non-scalable system, as demand increases, the ability of the system to meet that demand actually decreases.

While speeding up individual transactions is always a good thing, a more successful strategy for scalable systems is to reduce the overhead costs associated with individual transactions. While it would be ideal if the overhead cost for any individual transactions was zero, a more realistic approach is to ensure that the overhead costs do not increase as the number of transactions increase (or increase far more slowly).

OLTP processing provides an example of this strategy of reducing overhead costs to create highly scalable solutions.

## The OLTP Problem

In OLTP systems, it's often the case that the costs of the actual transaction (e.g. debiting an account) are relatively small. The big cost – the biggest demand on the system as a whole – occurs when the transaction is committed. The costs of context switching, cache invalidation, and (of course) actually writing to the journal, are often much higher than the costs of the operation itself.

Since those "commit transaction costs" are incurred on every transaction, as the number of transactions increases, the costs of committing transactions swamps the system, preventing the system from having the resources required to actually process a transaction.

While the obvious solution is to find ways to reduce the "commit transaction costs" there are, at least, two other solutions:

- Share "commit transaction costs" across multiple transactions
- Eliminate the drivers for the "commit transaction costs"

## An Analogy

Consider an intersection between two streets with a four-way stop.

This scenario is actually preferable to OLTP costs because the "intersection transaction cost" for each car is very small when there is only one car (one transaction) in the system: A driver stops and then proceeds through the intersection.

When the number of cars at the intersection increases but remains small – if there are, at most, two cars at the intersection at any time and they are on different streets – the "intersection transaction cost" still remains small: The driver stops, checks to see if it is "their turn," and then proceeds. The driver may have to wait for one other car to clear the intersection and the cost of checking for "their turn" is small.

However, if there are many cars at the intersection simultaneously then the "intersection transaction cost" becomes high: The driver must line up behind all the other cars in the driver's lane and wait as the cars in line ahead of the driver clear the intersection. Each car incurs the "intersection transaction cost" not once but many times: As each car in a lane clears the intersection, each driver behind it in the lane pulls ahead, stops, and waits.

When the driver does (finally) reach the intersection, the driver must check if it is "their turn" (a more complicated process when all the lanes are waiting) and may have to wait, again, while up to two other cars clear the intersection.

The result is that, as the number of cars at the intersection – demand – increases, the "intersection transaction cost" increases to the point where drivers find the wait unendurable.

## The Traffic Light Solution

For the intersection problem, the solution is to put in a traffic light. While a driver has to wait through the red light when the light turns green, it's the turn not of one car but of all the cars in the lane. Each driver incurs the "intersection transaction cost" once, when they stop after the last car in their lane. When the light turns green, the car proceeds through the intersection.

What's key here is that the "intersection transaction cost" for each driver remains is the same when the number of cars at the intersection is large as when the number of cars at the intersection is small. Effectively, a traffic light batches the cars and then processes all the cars in the batch with a single "intersection transaction cost" shared among all the cars in the batch. As a side effect, the cost of determining if it's "their turn" is reduced to "is the light green?".

A similar strategy can be applied in transaction management cost: instead of incurring transaction costs for each transaction, the system can batch many transaction into a group that incurs the "commit transaction cost" once for all of the transaction. Effectively, the number of times the "commit transaction cost" is incurred remains the same when there are few transaction as when there are a large number of transactions.

The amount of data to be written increases but probably has no appreciable effect on performance (the system is probably always writing out a "sector's worth" of data) and transactions are delayed while a transaction batch is built (and that delay can be adjusted to achieve whatever the agreed SLA for response time is).

## Previous Implementations

An example of applying this strategy is the Write Ahead Dataset (WADS). With WADS, all changes to data were written to a permanent, append-only log on disk as a series of immutable records. That dataset might contain the information for a single transaction or for multiple transactions – the "commit transaction cost" was shared across multiple transactions. To put it another way, the "commit transaction cost" for multiple transaction was the same as "commit transaction cost" for a single transaction. In addition, while the number of transactions increased, the number of times the "commit transaction cost" was incurred increased far more slowly (and, eventually, plateaued).

In IMS Fast Path, WADS performance was further enhanced by eliminating many of the drivers of the "commit transaction cost. In IMS Fast Path, the information for individual transactions (which rows to update with what data) was written to a buffer shared by multiple transactions. When that buffer was "full enough" (or "too much" time had passed since the last commit), the address of the buffer was passed to a write process that wrote the buffer to the journal. Process switching, cache validation, and other costs associated with a commit simply disappeared.
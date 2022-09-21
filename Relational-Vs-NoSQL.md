1. ACID Property
   1. Atomicity: Either All or None. Any transaction failure then will roll back to the original state. E.g. If transaction commit didn't succeed then can we rollback the transaction
   2. Consistency: Keep consistency always E.g. Money deducted from one account then it should also credit from another account
   3. Isolation: Each transaction is in isolation event there are running in shared memory and CPU.
   4. Durability: DB needs to be durable by taking backup so that we can't data loss. 
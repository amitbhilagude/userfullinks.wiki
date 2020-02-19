1. Is Service bus Premium Tier? How many messaging units are crating?
   start with 1 or 2 and decide based on CPU usage.
2. Have we also scale down or up based on Primitive or reactive scaling?
3. have we closed or reopened client objects for each message?
4. Are these concurrent operations? are all calls async? e.g send.async and receive
5. Is send operations with batch.async call or send.async call? Batching has default delay which can be changed.
6. Batch store is enabled default for send message. delay of 20 ms. Have we disabled EnableBatchedOperations property?
7. Have we enable PreFetch count for receive caching?
8. Have we created one queue for each application? Dedicated sender and receiver?
9. EnableFilteringMessagesBeforePublishing is false? Only recommended to true in dev environment.
10.
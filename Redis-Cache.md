1. Best practices:
    1. Write redis cache in async way
    2. Shared redis cache, It needs have unique key for use e.g. prefix with userid
    3. Autokey expiry imple,entation
2. Patterns
    1. Cache side pattern: https://docs.microsoft.com/en-us/azure/architecture/patterns/cache-aside
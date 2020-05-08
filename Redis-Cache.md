1. Best practices:
    1. Write redis cache in async way
    2. Shared redis cache, It needs have unique key for use e.g. prefix with userid
    3. Autokey expiry implementation
    4. Smaller keys for better performances
    5. Cache Instance and application should be in same region.
    6. Reuse same connection
    7. Connection timeout is min 15 seconds
    8. Use TLS encryption
    9.
    
2. Patterns
    1. Cache side pattern: https://docs.microsoft.com/en-us/azure/architecture/patterns/cache-aside
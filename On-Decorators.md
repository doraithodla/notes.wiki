ChatGPT answer:

Decorators are a design pattern in Python that allows you to modify or enhance a function's behavior without changing its code. They take a function as input and return another function as output, usually adding some additional functionality in the process.

Here are 5 examples to illustrate their use:

1. Logging the function execution:


def log_execution(func):
    def wrapped(*args, **kwargs):
        print(f"Executing {func.__name__}")
        return func(*args, **kwargs)
    return wrapped

@log_execution
def greet(name):
    print(f"Hello, {name}")

greet("John")


2. Timing a function execution:


import time

def time_execution(func):
    def wrapped(*args, **kwargs):
        start_time = time.time()
        result = func(*args, **kwargs)
        end_time = time.time()
        print(f"{func.__name__} executed in {end_time - start_time} seconds")
        return result

    return wrapped

@time_execution
def some_calculation():
    time.sleep(2)

some_calculation()


3. Cache results to improve performance:


def cache(func):
    store = {}
    def wrapped(*args):
        if args not in store:
            store[args] = func(*args)
        return store[args]
    return wrapped

@cache
def expensive_operation(x, y):
    return x + y

print(expensive_operation(1, 2))
print(expensive_operation(1, 2))


4. User authentication:


def authenticate(user_role):
    def decorator(func):
        def wrapped(*args, **kwargs):
            if user_role == "admin":
                return func(*args, **kwargs)
            else:
                print("Insufficient permissions.")
        return wrapped
    return decorator

@admin_only = authenticate("admin")

def sensitive_operation():
    print("Sensitive operation executed.")


5. Retrying a function on failure:


import random

def retry(func):
    def wrapped(*args, **kwargs):
        for _ in range(3):
            try:
                return func(*args, **kwargs)
            except Exception as e:
                print(f"Retrying due to error: {e}.")
        return None
    return wrapped

@retry
def unreliable_operation():
    if random.random() < 0.7:
        raise ValueError("Unstable function")
    return "Success!"

print(unreliable_operation())


Answer from some of the articles:
https://towardsdatascience.com/python-decorators-for-data-science-6913f717669a

1. Waiting and retrying failed services
2. Caching
3. Authenticating users
4. Timing decorators (to time some function)
5. Recursive function speed up (like fibo)
6. Logging decorators (wrap functions to create logs)

### Multiple decorators for a single function

### To 50 uses
1. Timing function execution
2. Profiling code performance
3. Logging function calls
4. Caching function results
5. Counting function calls
6. Validating function arguments
7. Providing thread safety
8. Implementing rate limiting
9. Checking user authentication
10. Implementing authorization rules
11. Checking function input/output types
12. Implementing memoization
13. Implementing lazy evaluation
14. Implementing retry logic
15. Implementing circuit breaker pattern
16. Wrapping functions for exception handling
17. Implementing function tracing
18. Enabling/disabling features conditionally
19. Creating domain-specific languages via decorators
20. Injecting functionality into existing objects via decorators
21. Implementing method decorators for classes
22. Implementing class decorators
23. Checking for deprecation of functions or methods
24. Implementing retry with exponential backoff
25. Implementing defensive programming measures
26. Implementing object serialization
27. Implementing marshalling and unmarshalling of functions
28. Implementing tracing of functions across distributed systems
29. Implementing decorators for web APIs
30. Enforcing HTTPS or CORS rules
31. Implementing mocking and patching for unit testing
32. Implementing security measures such as encryption or hashing
33. Implementing compliance rules for data storage and handling
34. Implementing decorators for wrapper classes
35. Implementing decorators for function aliasing or renaming
36. Implementing decorators for function signature normalization
37. Implementing decorators for function currying
38. Implementing decorators for function partial application
39. Implementing decorators for function composition
40. Implementing decorators for function lifting
41. Implementing decorators for function lowering
42. Implementing decorators for function flattening
43. Implementing decorators for function mapping
44. Modifying class attributes dynamically via decorators
45. Creating function proxies via decorators
46. Creating memoizing decorators for methods
47. Validating function inputs against input contracts
48. Implementing aspect-oriented programming via decorators
49. Implementing lazy object initialization via decorators
50. Implementing dependency injection via decorators

These are just some of the many possible uses of decorators in Python, demonstrating their versatility and power as a language feature.

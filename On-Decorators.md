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

---
title: 'Speeding Up I/O-Bound Python: From Sequential Loops to Production-Ready Asyncio'
source_url: https://www.kdnuggets.com/speeding-up-i-o-bound-python-from-sequential-loops-to-production-ready-asyncio
source_site: KDnuggets
source_slug: kdnuggets
description: 'Build a batch URL checker in Python four ways: a sequential loop, threading,
  asyncio, and a production-level version with semaphores, timeouts, and queuing.
  Compare their speed and resilience for I/O-bound work.'
image: https://www.kdnuggets.com/wp-content/uploads/kd-photo-2-concurrency-io-bound-1200x600-1.png
published: '2026-12-22T00:00:00Z'
scraped_at: '2026-12-29T06:59:06Z'
categories:
- Technology & Software
- Science
people:
- Iván Palomares Carrascosa
locations: []
organisations:
- Asyncio Python
- CPU
---

# Speeding Up I/O-Bound Python: From Sequential Loops to Production-Ready Asyncio

Build a batch URL checker in Python four ways: a sequential loop, threading, asyncio, and a production-level version with semaphores, timeouts, and queuing. Compare their speed and resilience for I/O-bound work.

![Speeding Up I/O-Bound Python: From Sequential Loops to Production-Ready Asyncio](https://www.kdnuggets.com/wp-content/uploads/kd-photo-2-concurrency-io-bound-1200x600-1.png)

## Introduction and Motivation

A substantial number of data and machine learning practitioners — and software engineers as a whole — are involved in moving data from one place to another. Take, for instance, the process of scraping text from the web, validating a ton of image URLs, or interacting with large language model APIs to generate synthetic data.

Writing sequential

```
for
```

loops for these **I/O-bound procedures** could waste hours of work unnecessarily. Using a batch URL checker as a use case, this article guides you through the process of discovering alternative approaches to I/O-bound work and measuring their efficiency, culminating in a production-level, high-throughput asynchronous mechanism. You can apply the same techniques to parallel API calls, inference serving, and distributed data collection.

Of course, we will rely on free, open-source Python tools along the way!

## 1. The Sequential Baseline

The most intuitive approach to implementing a batch-level URL checker is to process the URLs one by one in a sequential loop. This code is easy to implement and read for anyone fairly familiar with any programming language, but it presents an important drawback, especially for data-intensive applications like machine learning pipelines: the CPU "sits" and remains idle while waiting for the network to respond.

This code simulates the approach for a small set of replicated URLs and measures the time taken to check them through HTTP requests.

```
```
import time
import requests

URLS = ["[https://httpbin.org/status/200"]](https://httpbin.org/status/200"]) * 10

def check_sequential(urls):
    results = []
    for url in urls:
        try:
            response = requests.get(url, timeout=3)
            results.append(response.status_code)
        except requests.RequestException:
            results.append(None)
    return results

start = time.time()
check_sequential(URLS)
print(f"Sequential took: {time.time() - start:.2f} seconds")
```
```

Output:

```
```
Sequential took: 1.69 seconds
```
```

Let's take note of this latency figure, as we will shortly witness the extent to which we can decrease it through alternative solutions!

## 2. Quick-Win Threading

In our I/O-bound scenario, our program is (at the moment) forced to wait for external responses to HTTP requests. Through the

```
ThreadPoolExecutor
```

class in Python's **```
concurrent.futures
```** module, it is possible to trigger multiple requests at once. We do so, aided by a Python lambda function, as follows:

```
```
import concurrent.futures

def check_threaded(urls):
    results = []
    # Using 5 workers limits the number of concurrent connections
    with concurrent.futures.ThreadPoolExecutor(max_workers=5) as executor:
        # Map automatically manages queuing and gathers results
        results = list(executor.map(lambda u: requests.get(u, timeout=3).status_code, urls))
    return results

start = time.time()
check_threaded(URLS)
print(f"Threaded took: {time.time() - start:.2f} seconds")
```
```

Output:

```
```
Threaded took: 0.36 seconds
```
```

Besides the obvious efficiency gain, threading is a go-to approach for applications like image scraping to build computer vision datasets. You'll definitely feel the difference compared to classic, one-by-one loops.

## 3. High-Throughput Engines with Asyncio

Python's **```
asyncio
```**library relies on a single thread and an event loop to work on multiple requests asynchronously. To implement a solution based on this library in our target scenario, we also need**```
aiohttp
```**. This is how we can check our batch of URLs aided by these libraries:

```
```
import asyncio
import aiohttp

async def fetch_status(session, url):
    try:
        async with session.get(url) as response:
            return response.status
    except aiohttp.ClientError:
        return None

async def check_async(urls):
    async with aiohttp.ClientSession() as session:
        # Creating a list of tasks
        tasks = [fetch_status(session, url) for url in urls]
        # Running tasks concurrently
        return await asyncio.gather(*tasks)

start = time.time()
await check_async(URLS) # Use this instead if you aren't in a notebook environment: asyncio.run(check_async(URLS))
print(f"Async took: {time.time() - start:.2f} seconds")
```
```

Output:

```
```
Async took: 0.31 seconds
```
```

We got a slightly better figure still!

```
asyncio
```

is a common choice for Python services that handle many simultaneous connections. Technologies like **FastAPI**, often used to build backends for machine learning model serving, are based on these mechanisms.

## 4. Production-Level Control with Semaphores, Timeouts, and Queuing

While its speed is unparalleled, using

```
asyncio
```

in a raw fashion can get you IP-banned if you run a lot of requests concurrently. Aspects like failure handling and queuing become necessary at this point.

This is a balanced solution that integrates a

```
Semaphore
```

for limiting concurrency, a queue for dynamically processing tasks, and timeouts for preventing hanging tasks. It is a bit more complex, as it implements low-level concurrent programming mechanisms, but it provides a resilient approach. Note that

```
asyncio.timeout()
```

requires Python 3.11 or later:

```
```
async def worker(name, queue, session, semaphore, results):
    try:
        while True:
            # Getting a URL from the queue
            url = await queue.get()

            try:
                # 1. Semaphore: Limit concurrent requests (e.g. max 3 at a time)
                async with semaphore:
                    # 2. Timeout: Don't wait forever for a slow response
                    try:
                        async with asyncio.timeout(2.0):
                            async with session.get(url) as response:
                                results.append(f"{name}: {response.status}")
                    except asyncio.TimeoutError:
                        results.append(f"{name}: TIMEOUT")
                    except aiohttp.ClientError:
                        results.append(f"{name}: ERROR")
            finally:
                # Marking task as done whether it succeeded or failed
                queue.task_done()

    except asyncio.CancelledError:
        # 3. Cancellation: Handle graceful shutdown
        print(f"{name} shutting down cleanly.")

async def robust_batch_checker(urls):
    queue = asyncio.Queue()
    results = []
    semaphore = asyncio.Semaphore(3) # Max 3 concurrent network calls

    # Loading the queue
    for url in urls:
        queue.put_nowait(url)

    async with aiohttp.ClientSession() as session:
        # Spinning up 3 worker tasks
        workers = [
            asyncio.create_task(worker(f"Worker-{i}", queue, session, semaphore, results))
            for i in range(3)
        ]

        # Waiting until the queue is fully processed
        await queue.join()

        # Canceling the workers now that the queue is empty
        for w in workers:
            w.cancel()

        # Waiting for workers to finish their cancellation routines
        await asyncio.gather(*workers, return_exceptions=True)

    return results

# Run the production-ready batch process
start = time.time()
# Use this instead if you aren't in a notebook environment:
# final_results = asyncio.run(robust_batch_checker(URLS))
final_results = await robust_batch_checker(URLS)
print(f"Production Async took: {time.time() - start:.2f} seconds")
print(f"Results processed: {len(final_results)}")
```
```

Output:

```
```
Worker-0 shutting down cleanly.
Worker-1 shutting down cleanly.
Worker-2 shutting down cleanly.
Production Async took: 0.80 seconds
Results processed: 10
```
```

There is a trade-off between speed and stability to explain here: compared to the third approach, raw

```
asyncio
```

, there is a moderate loss in speed, but that is due to the concurrency limit doing precisely its job. Trading around half a second for a lower risk of getting IP-banned by external APIs might, in some applications, be the most reasonable approach to follow.

## Wrapping Up

This article illustrated a variety of mechanisms, from classic sequential loops to high-throughput, semaphore-driven strategies, to handle intensive I/O-bound processes such as checking large batches of URLs or retrieving datasets from the cloud. For a handful of URLs, threading may be all you need; for larger batches against external APIs, the queue-based version is the safer starting point.

Iván Palomares Carrascosa is a leader, writer, speaker, and adviser in AI, machine learning, deep learning & LLMs. He trains and guides others in harnessing AI in the real world.

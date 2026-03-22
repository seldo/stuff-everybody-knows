---
title: Performance Is UX
subtitle: Speed is the feature your users care about most
order: 7
description: Why speed beats every other feature, and how to think about it
---

One of the most frequently overlooked aspects of UX is performance. In any situation where you are trading a feature for speed, you should always choose speed.

People prefer speed to any other aspect of a webpage you can possibly invent.

## Speed encourages exploration

Speed doesn't just feel nice — it changes behavior. People will tolerate a really mediocre interface if it's super fast, because they can click into something, discover it's not what they wanted, and go back instantly. If every click on your website costs a second or two, people stop exploring. They stop trying things. They give up on discovering how your interface works.

## The terrifying graph

There's a well-known graph showing how many people abandon a webpage based on how long it takes to load. After two seconds, about 12% of your users have already left. After four seconds, a quarter of them are gone. If your webpage takes five seconds to load, you've thrown away more than 25% of your potential audience — just by being too slow.

If you think "I must have this JavaScript widget and it must load before anyone can do anything," reconsider. You may be trading a significant chunk of your users for a feature they never asked for.

## Do less stuff

If you can make your web app faster by buying more hardware, buy more hardware. If you can make it faster by doing less unnecessary work, do less work.

Google search results are the canonical example. They're ten blue links and a little bit of text, and they've been that way since the beginning of time. That's not because Google doesn't have enough engineers to make the page fancier. It's because any time they add even slightly more complexity to that page, it gets slower, and when it gets slower, people do fewer searches. Even a 0.1% drop in searches at Google's scale is millions of dollars. So they don't do it.

In fact, Google does absurd things to make searches *faster*. They helped invent HTTP/2. They built their own browser largely so that you could load Google search results a little bit faster. They understand that speed is the most important thing.

## Speed vs. efficiency vs. latency

There are several ways to measure performance — speed, efficiency, throughput, latency — but really the only one you should spend your time caring about is **speed**. It's the only one your users care about, and therefore the only one you should care about. Why are you solving problems other than your users' problems?

### Efficiency

A lot of people confuse efficiency and speed because they think of hardware as a fixed asset. "If I make my code twice as efficient, it'll run twice as fast." Maybe — but you could also just buy a second machine and get the same result.

Hardware is much cheaper than your time. When you're working at a startup with millions of dollars of funding and four developers, you want to spend money to make sure the developers do as little unnecessary work as possible. Put it on as many machines as it takes.

Efficiency starts to matter when you have a hundred machines and your bill is approaching $10,000 a month. At that point, making your app twice as efficient might save enough money to hire another person. But not before then.

### Latency

Latency *feels* like speed but isn't quite the same thing. Speed is how long your application takes to do something. Latency is how long the user waits for a response — which includes the time it takes for the request to travel to your server and back.

If your user is sitting next to your server, latency and speed are the same thing. If they're in Australia, it takes about 500 milliseconds for the request to get there and 500 milliseconds to come back. Your 0.1-second app now takes 1.1 seconds. It's ten times slower in Australia, and it's not your fault.

**CDNs** (Content Delivery Networks) solve this by putting thousands of servers around the world so that your response comes from a physically nearby machine. A CDN can drop your latency for every user on the planet without requiring a single change to your application.

**Caching** is the other approach: put the same data somewhere faster. If your HTML is stored in S3, it takes half a second to retrieve. That's an eternity. Put your HTML in memory — in a cache, in Redis, anything closer than a disk — and it comes back instantly. Retrieving something from S3 is exactly as slow as putting your server in Australia. That's how slow it is.

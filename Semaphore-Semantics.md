## Background

Initially, Jukebox used Win16 semaphores, then OS/2 semaphores, then, when the project was being ported into Java, it turned out that there's no adequate concept. Well, it was silly to bring all the OS-dependent stuff along, so new semaphore model was created - it is strange, but then again, over a decade of production usage prove that it has the right to exist.

## Introduction

Java core didn't provide semaphore semantics until JDK 1.5 (almost nine years later). To fix this annoying oversight, the following semaphore abstractions were created:

* Mutex semaphore. Classic one. Now extinct, replaced with `java.util.concurrent.Semaphore` which is a superset of a mutex.
* [Event semaphore](https://github.com/climategadgets/jukebox/blob/master/jukebox-sem/src/main/java/net/sf/jukebox/sem/EventSemaphore.java). Provides inter-thread synchronization based on events (as opposed to locks, which `java.util.concurrent` is doing).
* [ACT](https://github.com/climategadgets/jukebox/blob/master/jukebox-sem/src/main/java/net/sf/jukebox/sem/ACT.java), a.k.a. Asynchronous Completion Token. One-time use, disposable event semaphore.
* [Semaphore group](https://github.com/climategadgets/jukebox/blob/master/jukebox-sem/src/main/java/net/sf/jukebox/sem/SemaphoreGroup.java). Provides multiple-wait feature, very useful in complex systems. Unlike `java.util.concurrent` (which implement 'multiple wait' with locks), supports semaphore polymorphism.

## Jukebox Semaphores vs. java.util.concurrent

They do not compete, but rather compliment each other. First of all, Jukebox semaphores precede `java.util.concurrent` by about a decade (java.util.concurrent appeared in JDK 1.5, and Jukebox semaphores in late 1995), second, they were created in times when the only concurrency currency, pun intended, was the `synchronized` keyword and Java itself wasn't that sophisticated, either.

Today, Jukebox semaphores and `java.util.concurrent` coexist happily because they are at somewhat different levels of abstraction, and the entity maps they operate with are not quite compatible. Sometimes, Jukebox semaphores can be rewritten simpler using tools that `java.util.concurrent` provides, and it's not "if", it's "when" it will happen. In any case, the APIs will not be dropped, and Jukebox semaphores are safe to use.

# Event Semaphore Semantics

(coming up in a few minutes, stay tuned)
# General Information

The timertt v.1.2 is a lightweight header-only C++ library. All the library code is in single header file `timertt/all.hpp`. The timertt v.1.2 uses only standard C++11 library. No external dependencies.

The timertt supports timeout-based timers only (e.g. timers which expired after several milliseconds/seconds/minites from activation moment). Wallclock-timers are not supported. The timertt uses several different timers mechanism and can handle tens and hundreds of millions of timers.

The timertt v.1.2 is being tested by Visual C++ (Windows), GCC (Linux) and Clang (Linux, FreeBSD, MacOS). There is no any system dependent code inside timertt so it should be easily ported on any platform with C++11-compilant compiler. Please note that since v.1.2 timertt won't compile by compilers without decent support of C++11 (like Visual C++ 2012 or older).

The timertt v.1.2 is distributed under 3-clauses BSD-license.

## What's New

### Version 1.2.5

Development moved to GitHub. Switching to CMake from Ruby/MxxRu.

### Version 1.2.4

It's a bug fix release that fixes an error in heap_remove implementation in timer_heap_engine.

### Version 1.2.3

More strict control for `noexcept`-ness of user-provided loggers and exception handlers. If an error logger or exception handler throws then the whole application will be terminated (or aborted if C++ compiler doesn't support `noexcept` keyword).

### Version 1.2.2

A support for Visual C++ 12.0 (from Visual Studio 2013) added. Because VC++12 doesn't support `alignas(T)` construct from C++11 `__declspec(align(8))` is used for VC++12 in implementation of `buffer_allocated_object`.

### Version 1.2.1

A version macro `TIMERTT_VERSION` is added. Now the version of timertt can be checked at the compile time. For example:

```cpp
#include <timertt/all.hpp>

#if !defined(TIMERTT_VERSION)
    // This is timertt 1.0.* or 1.1.*
    ...
#elif TIMERTT_VERSION >= 1002010
    // This is timertt 1.2.10 or above.
#endif
```

A new methods `reschedule` are added to timer threads and timer manages. They allow to reactivate a timer by one action. So instead of:

```cpp
auto t = tt.allocate();
tt.activate(t, std::chrono::seconds(30), []{...});
...
// Timer needs to be rescheduled.
// Deactivate it first.
tt.deactivate(t);
// Reactivate it.
tt.activate(t, std::chrono::seconds(45), []{...});
```

it is possible to write:

```cpp
auto t = tt.allocate();
tt.activate(t, std::chrono::seconds(30), []{...});
...
// Timer needs to be rescheduled.
tt.reschedule(t, std::chrono::seconds(45), []{...});
```

There are two important notes for `reschedule` method:

1. It can be used for activated and deactivated timers. If timer is already activated it will be deactivated first (but this operation can fail). It timer is deactivated it will be simply activated.
2. There is no guarantee that a timer will be rescheduled successfully. If it is in processing now then it can't deactivated and exception will be thrown. Because of this `reschedule` can be used with additional care.

### Version 1.2.0

**Version 1.2.0 breaks compatibility with previous 1.0 and 1.1 versions.**

Some typedefs like timer_wheel_thread_t were removed (they were present in v.1.1 for compatibility with version 1.0).

There is no more `timer_action` type. It is replaced by `timertt::default_timer_action_type`.

There is a possibility to specify a type of timer action as a template parameter Timer_Action. By default the type of timer action is still `std::function<void()>`.

Scoped timer objects are introduced. These timer objects is not allocated by timertt's timer_managers or timer_threads. A user creates them and controlls their lifetimes. Something like:

```cpp
void f() {
 	timertt::default_timer_wheel_thread tt;
 	timertt::default_timer_wheel_thread::scoped_timer_object timer;
 	tt.start();
 	...
 	tt.activate(timer, std::chrono::milliseconds(250), []{...});
 	...
 	tt.shutdown_and_join();
}
```

New names: `timertt::default_timer_wheel_thread`,  `timertt::default_timer_heap_thread` and `timertt::default_timer_list_thread` as an aliases for timer threads with default template parameters.

### Version 1.1.3

Method `empty()` added to timer manager and timer threads.

### Version 1.1.1

A simple way for run-time monitoring of timertt's timert_managers and timers_threads has been added. Now there are methods get_timer_quantities() in managers/threads which return information about current quantities of single-shot and periodic timers known to managers/threads.

For example:

```cpp
using namespace std;
using namespace std::chrono;
using namespace timertt;

timer_list_manager_template< thread_safety::unsafe > tm;

// The simple single-shot timer.
tm.activate( milliseconds( 20 ),
		[] { cout << "Simple one-shot" << endl; } );

// The simple periodic timer.
// Will work until sample finished.
tm.activate( milliseconds( 20 ), milliseconds( 20 ),
		[] {
			static int i = 0;
			cout << "Simple periodic (" << i << ")" << endl;
			++i;
		} );

// Allocation of timer and explicit activation.
auto id1 = tm.allocate();
tm.activate( id1, milliseconds( 30 ),
		[]() {
			cout << "Preallocated single-shot timer" << endl;
		} );

// Ask for the current statistics.
const timer_quantities q = tm.get_timer_quantities();
cout << "single-shot timers: " << q.m_single_shot_count
    << ", periodic timers: " << q.m_periodic_count << endl;
// Will print: single-shot timers: 2, periodic timers: 1
```

Please note that get_timer_quantities returns count of timer objects known to manager/thread. Some of those timers could be already deactivated but not removed yet. It means that in some cases the actual count of activated timers will be different than count returned by get_timer_quantities. It depends on deactivation scheme which are specific to timer_engine: actual timer deactivation and deallocation may be delayed because of processing of expired timers.

### Version 1.1.0

A timer_managers have been introduced. They allow use timer inside just one thread without necessity of creating additional working thread.

For the most names in the library the naming convention have been changed: suffix _t has been removed. Some names are kept intact for compatibility with version 1.0 (for example: `timer_t`, `timer_holder_t`, `timer_wheel_thread_t`, `timer_heap_thread_t`, `timer_list_thread_t`). 

## Obtaining and Using

Source code of timertt can be downloaded as archive from [Releases](https://github.com/Stiffstream/timertt/releases) section or exported/checked out from [GitHub repository](https://github.com/Stiffstream/timertt).

There are two types of archives with timertt's source code:

1. An archive with single header file only. Without any tests, samples or documentation. Archives of that type have names like `timertt-X.Y.Z-headeronly.7z`. To use that form of timertt distribution it is necessary only to download an archive and unpack it somewhere.
2. An archive with main header file with all tests, samples and Doxygen-generated API Reference Manual. Archives of that type have names like `timertt-X.Y.Z-full.7z`.

To use timertt in a software project it is necessary to specify path to timertt folder in project's settings, or in INCLUDE environment variable, or in C++ compiler command-line options.

## Working Principles

The timertt library implements timer thread/manager with several different timer mechanisms. Timer thread/manager controls timers timeouts and calls user-supplied handler functions on its context. The timertt handles only timers specified by relative timeouts (like 20ms or 15s from now), wallclock timers are not supported.

Timers can be single-shot or periodic. Single-shot timers are deactivated automatically after processing. Periodic timers are automatically rescheduled for the next timeout. It means that single-shot timers can be used, for example, for events to be handled after 15 seconds. And periodic timers can be used, for example, for events to be handled first time after 15 seconds and then every 5 seconds.  

The timertt library contains several implementations of timer threads and managers each of them uses different data structures for storing and handling timers information. Those implementations are `timer_wheel_thread_template`, `timer_heap_thread_template` and `timer_list_thread_template` classes for timer threads. And `timer_wheel_manager_template`, `timer_heap_manager_template` and `timer_list_manager_template` classes for timer managers. Those classes are independent and have no common base class. But they have identical public interface. It makes possible to use different threads in the same code via C++ templates: 

```cpp
template< class Timer_Thread >
void application_specific_code( Timer_Thread & tt )
{
  tt.start();
  tt.activate( ... );
  ..
  tt.shutdown_and_join();
}
...
// Use of timer thread based on timer_wheel.
timertt::default_wheel_thread_thread wheel_timer;
application_specific_code( wheel_timer );

// Use of timer thread based on timer_list.
timertt::default_timer_list_thread list_timer;
application_specific_code( list_timer );
```

## Differences Between Timer Threads and Timer Managers

Since v.1.1.0 there are two different entities in timertt library: timer threads and timer managers.

Timer threads use addition working thread. This thread handles timeouts and calls timer actions for expired timers. So when the user activates timer this timer is passed to work thread and live inside it. User doesn't known about timeouts and need not to think when and how timer actions should be called.

Timer managers do not use additional thread. They do all they work on the same thread where they are used. Because of that user of a timer manager must take care of timeouts and moments when expired timers must be processed. So user must organize something like event-loop in which timer manager's methods `process_expired_timers` and `nearest_time_point`/`timeout_before_nearest_timer` will be called manually.

This difference can be illustrated by those simple code fragments:

Typical timer thread usage:

```cpp
timertt::default_timer_heap_thread tt;
tt.start();

tt.activate( std::chrono::milliseconds(100), []{ std::cout << "hello!" << std::endl; } );
tt.activate( std::chrono::milliseconds(200), []{ std::cout << "bye!" << std::endl; } );

std::this_thread::sleep_for( 300 );
tt.shutdown_and_join();
```

Typical timer manager usage

```cpp
timertt::timer_heap_manager_template< timertt::thread_safety::unsafe > tm;

tm.activate( std::chrono::milliseconds(100), []{ std::cout << "hello!" << std::endl; } );
tm.activate( std::chrono::milliseconds(200), []{ std::cout << "hello!" << std::endl; } );

auto stop_point = std::chrono::system_clock::now() + std::chrono::milliseconds(300);
while( stop_point > std::chrono::system_clock::now() )
{
  tm.process_expired_timers();
  std::this_thread::sleep_for( tm.timeout_before_nearest_timer( std::chrono::milliseconds(10) ) );
}
```

## Timer Threads Basics

An object of appropriate thread type must be created. For example:

```cpp
timertt::default_timer_wheel_thread tt;
```

Then timer thread must be started by calling start() method:

```cpp
timertt::default_timer_wheel_thread tt;
tt.start();
```

**Note.** *Timers must be added to timer thread only after the start of timer thread.*

There are two kind of timers: single-shot and periodic. Single-shot timers are created by `activate()` methods with only *pause* argument. Periodic timers are created by `activate()` methods with *pause* and *period* arguments:

```cpp
timertt::default_timer_wheel_thread tt;
tt.start();

// Adding single-shot timer.
tt.activate( std::chrono::milliseconds( 500 ),
  []() { std::cout << "Hello, World" << std::endl; } );

// Adding periodic timer.
tt.activate(
	// Pause before the first timer activation.
	std::chrono::milliseconds( 250 ),
	// Period of timer activations.
	std::chrono::milliseconds( 500 ),
	[]() { std::cout << "Hello, World. Again" << std::endl; } );
```

Timers can be deactivated. To do that it is necessary to preallocate timer and store timer identifier as `timer_holder` object. This object then passed to `activate()` and `deactivate()` methods:

```cpp
timertt::default_timer_wheel_thread tt;
tt.start();

// Adding single-shot timer.
timertt::default_timer_wheel_thread::timer_holder id1 = tt.allocate();
tt.activate( id1, std::chrono::milliseconds( 500 ),
  []() { std::cout << "Hello, World" << std::endl; } );

// Adding periodic timer.
auto id2 == tt.allocate();
tt.activate(
    // Timer ID.
    id2,
    // Pause before the first timer activation.
    std::chrono::milliseconds( 250 ),
    // Period of timer activations.
    std::chrono::milliseconds( 500 ),
    [id2, &tt]() {
        static int invocations = 1;
        std::cout << "Hello, World. Again (" << invocations << ")" << std::endl;
        if( ++invocations > 3 )
            tt.deactivate( id2 );
    } );
...
// Deactivate single-shot timer.
tt.deactivate( id1 );
```

Timer thread must be stopped. It can be done several ways:

**1**. Timer thread is stopped automatically in timer object destructor.

**2**. There is a method `shutdown_and_join()` which sends shutdown signal to the timer thread and waits the finishing of the timer thread:

```cpp
timertt::default_timer_wheel_thread tt;
tt.start();
...// Some work with timers...
tt.shutdown_and_join();
```

**3.** There is a method `shutdown()` which only sends shutdown signal to the thread, but no waits. And a method `join()` which waits the timer thread. Those methods can be useful if shutdown signal must be sent from timer action:

```cpp
timertt::default_timer_wheel_thread tt;
tt.start();

tt.activate( std::chrono::milliseconds( 500 ),
		std::chrono::milliseconds( 1000 ),
		[&tt]()
		{
			if( some-condition )
				tt.shutdown();
			...
		} );

tt.join();
```

## Timer Managers Basics

An object of appropriate manager type must be created. For example:

```cpp
timertt::timer_wheel_manager_template< timertt::thread_safety::unsafe > tm;
```

or:

```cpp
timertt::timer_heap_manager_template< timertt::thread_safety::safe > tm;
```

Each timer manager parametrized by several template parameters. The first of them is the most important: it defines thread safety for the manager. This parameter can have one of the two values:

* `timertt::thread_safety::unsafe`. This value means that manager will not be thread safe. Only one thread can work with such manager. The behavior and consequences of using not-thread-safe manager from several parallel threads are undefined;
* `timertt::thread_safety::safe`. This value means that manager can be used from several parallel threads. But with some care: any thread can call `allocate`/`activate`/`deactivate` methods. But `process_expired_timers` and `nearest_time_point`/`timeout_before_nearest_timer` must be called on the context on just one thread.

The not-thread-safe manages (e.g. managers with `thread_safety::unsafe` parameter) are intended for single-threading applications where just one thread is used for all application tasks. Those managers do not use any synchronization primitives (like mutexes or atomics).

The thread-safe manages (e.g. managers with `thread_safety::safe` parameter) are intended for multi-threading applications where several threads can create and schedule timers but just one thread handles them all. And this timer-handling thread does some other work (perform event-loop actions for example). If timer-handling thread does only timer-processing actions it is better to think about using timer_threads (see description above).

Like with timer threads two kinds of timers are supported: single-shot and periodic:

```cpp
// Anonymous single-shot timer.
tm.activate( std::chrono::milliseconds(100), [] { ... } );
// Anonymous periodic timer.
tm.activate(
  std::chrono::milliseconds(100),
  std::chrono::milliseconds(500),
  [] { ... } );

// Preallocated single-shot timer.
auto id1 = tm.allocate();
tm.activate( id1, std::chrono::milliseconds(100), [] { ... } );
// Preallocated periodic timer.
auto id2 = tm.allocate();
tm.activate( id2,
  std::chrono::milliseconds(100),
  std::chrono::milliseconds(500),
  [] { ... } );

// Deactivation of timer.
auto id3 = tm.allocate();
tm.activate( id3,
  std::chrono::milliseconds(100),
  std::chrono::milliseconds(500),
  [id3, &tm] {
    ...
    tm.deactivate( id3 );
  } );
```

Timer manages, unlike timer threads, have no its own working context for loop of sleep-exec actions. Because of that the user of a timer manager must write this loop by itself. Typically this loop will looks like:

```cpp
timertt::timer_heap_manager_template< timertt::thread_safety::unsafe > tm( ... );
...
while( true )
{
  process_some_application_specific_events();

  // Handle all expired timers.
  tm.process_expired_timers();
  // Sleep for the next timer expiration.
  std::this_thread::sleep_for(
    tm.timeout_before_nearest_timer( std::chrono::milliseconds(100) ) );
}
```

There is another timer_manager method for handling timeouts before next timer expiration: `nearest_time_point`, but it requires some attention:

```cpp
while( true )
{
  process_some_application_specific_events();

  // Handle all expired timers.
  tm.process_expired_timers();
  auto n = tm.nearest_time_point();
  if( std::get<0>( n ) )
  {
    // There is at least one timer.
    std::this_thread::sleep_until( std::get<1>( n ) );
  }
  else
    // There is no timers at all.
    // Do some other actions or simple finish work.
    wait_for_something();
}
```

Please note that there is no need to start or stop timer manager: it is ready for work just after creation. This is a big difference from timer threads: a timer can be scheduled to a timer thread only after invocation of `start` method for the timer thread. But `allocate`/`activate` methods for timer managers can be called at any time.

## Custom Timer Action Types

Before v.1.2 timertt used `std::function<void()>` type as timer action type. Such approach provided a great flexibility but at the cost of hidden memory allocation and/or reference counting inside `std::function`. Sometimes such price could be inappropriate. Because of that in v.1.2 timertt allows to provide a user-define type of timer action. For example:

```cpp
// This type defines an action to be performed when timer expires.
class operation_canceler {
    operation_manager & manager_;
    operation_id id_;
public:
    operation_canceler(operation_manager & manager, operation_id id)
        : manager_{manager}, id_{id}
    {}
    void operator()() const noexcept
    {
        manager_.cancel(id_);
    }
};
...
// Define type of timer thread which was use operation_canceler as
// a timer action type.
using my_timer_wheel_thread = timertt::timer_wheel_thread_template<
    operation_canceler,
    timertt::default_error_logger,
    timertt::default_actor_exception_handler >;
...
// Create and use this timer thread.
my_timer_wheel_thread tt;
tt.start();
...
tt.activate( std::chrono::milliseconds(750), operation_canceler{manager, current_id});
```

There is just one specific requirement for custom timer action type: this type must be Moveable and MoveConstructible.

But there is a common requirement for all types of timer actions: they should not throw. See the corresponding section below for more details.

## Scoped Timer Objects

The timertt was developed with idea that timer objects must be allocated and deallocated dynamically. This is why there is `allocate` method in timer threads and timer manages. But the practice of use timertt shows that sometimes it is better to create timer objects at the stack or inside some other objects to avoid dynamic memory allocation.

Since v.1.2.0 there is a support for *scoped* timer objects. timertt doesn't control lifetime of these timer objects, an user is in charge of this.

User creates an instance of `scoped_timer_objects` and then activates it by using `activate()` method like usual. For example:

```cpp
void do_something_complex() {
    timertt::default_timer_wheel_thread tt;
    tt.start();
    ...
    timertt::default_timer_wheel_thread::scoped_timer_object timer;
    // Activate
    tt.activate(timer, std::chrono::milliseconds(250), ...);
    ...
    // Timer can be deactivated in usual way.
    tt.deactivate(timer);
    ...
    tt.shutdown_and_join();
}
```

Please note that timertt can't control lifetime of `scoped_timer_object`. If such object is destroyed when a timer thread/manager holds a reference to it than something bad can happens (like memory corruption, segmentation fault or similar). Because of that `scoped_timer_object` must be used with additional care.

# Implementation Details

## Timer Holders

In timertt v.1.1 timer objects are created by timer threads/managers in `allocate()` methods. Every thread/manager creates its own objects with thread-specific type. But all timer object types are derived from common `timertt::timer_object` type.

An intrusive smart pointer with type `timertt::timer_object_holder` is returned by an `allocate()` method. This smart pointer plays role of timer identifier. It must be used in timer's activation and deactivation operations:

```cpp
timer_wheel_thread_t tt;
tt.start();
...
// Create timer and receive timer id.
auto timer_id = tt.allocate();
// Activate timer.
tt.activate( timer_id, ... );
...
// Deactivate timer.
tt.deactivate( timer_id );
```

The timer_object_holder uses reference-counting scheme. The reference counter is in timer object. The timer_object_holder increments and decrements this counter as necessary (in copy-operations for example). A timer object stays alive until there are references to it.

It is not necessary to hold timer_object_holder instance after timer activation if user don't want to deactivate timer later. If all timer_object_holder instances are gone then timer thread/manager will deallocate timer object automatically after timer processing (in case of single-shot timer) or at timer thread shutdown. Because of that it is possible to allocate and activate timers like this:

```cpp
tt.activate( tt.allocate(), ... );
```

Because it seems to be a very frequently used scenario there are some `activate()` methods which do not require preallocated timer object:

```cpp
// Timer will be created and activated automatically.
// User doesn't receive timer id.
tt.activate( std::chrono::milliseconds(200), []() { ... } );
```

If timer was deactivated inside timer thread after handling but user still holds a reference to the timer by timer_object_holder instance then timer won't be deallocated. It will be just deactivated and removed from internal timer thread data structures. In that case timer object will be deallocated after destroying all timer_object_holder instances.

## Timer States

There are two possible state for a timer:

* timer activated;
* timer deactivated.

The initial state for a timer is _deactivated_.

Only a timer in 'deactivated' state can be activated. Timer is switched to 'activated' state inside `activate()` methods. An attempt to pass an activated timer to any of `activate()` methods will lead to an exception.

Call to `deactivate()` method not necessary leads to immediately deactivation of the timer. It depends of the timers processing stage inside timer thread. Sometimes timer only marked in a special way and deactivated completely some time later. 

A single-shot timer is automatically switched to 'deactivated' state after processing all elapsed timers. Also all timers are switched to 'deactivated' state during the timer thread shutdown.

This behavior of timer threads means that timer objects should not be reused. Or should be reused with care. For example an attempt to activate the same timer right after return from `deactivate()` method will lead to an exception with high probability:

```cpp
auto id = tt.allocate();
tt.activate( id, milliseconds(200),
  [id]() {
    ... /* some actions */
    if( not_ready_yet )
    {
      tt.deactivate( id );
      // An exception could be thrown here.
      tt.activate( id, milliseconds(500), []() { finish_anyway(); } );
    }
  } );
```

It is better to create new timers for each allocation. Old timers will be deallocated automatically after processing.

## Different Timer Mechanisms

The timertt library is intended for handling a big amount of timers (tens and hundreds of millions) and for quick timers processing (millions per seconds). There is no one universal timer mechanism which will be best for the all cases. Because of that timertt provides several timer mechanisms each of them has its own strengths and weaknesses.

### timer_wheel Mechanism

The *timer_wheel* mechanism implements timer handling by using very small time steps. A duration of time step is specified to the timer thread at the start. At the beginning of every time step thread handler all elapsed timers. If timers handling took less time than time step size then thread will sleep until next time step begins. If timers handling took more time than time step size then the next time step is started immediately. 

This type of work means that timer precision cannot be more accurate than time step duration. For example if time step duration is 10ms and timer pause is 22ms then timer will be handled after 20ms or after 30ms.

Another feature of the timer_wheel is: timer is never scheduled to the current time step. For example let the time step duration is 20ms. At the beginning of the time step a new timer with 15ms pause is activated. This timer will be handled only on the next time step despite the fact that there could be enough time before the end of the current time step.

**Note.** The timer_wheel does rounding up timer's pause during time step calculation. For example if time step if 10ms and a new timer pause is 12ms then this pause will be rounded to 10ms. But if a new timer pause is 15ms or 18ms then this pause will be rounded to 20ms.

The timer_wheel mechanism uses fixed size vector which is used as ring buffer (the "wheel"). Each item of this vector is a simple list of timers.

At every time step only one vector item is processed. A list of timers for a vector item contains timers to be handled at the corresponding time step. When the processing for the current time step finished the switch to the next item in the vector is performed. When the last item of the vector is processed then the first item of the vector will be processed next (this means full roll of the timer wheel).

This work principle means that addition, deletion and selection of elapsed timers are very efficient and processed very quickly. This allows to timer_wheel to process a very big amount of single-shot or/and periodic timers.

But sometimes timer_wheel could be very expensive. For example when there is a few timers in the application or when there is no timers at all. The timer_wheel thread will work anyway because timer wheel must be rotated. This means that timer_wheel thread will consume resources even without active timers. Therefore it is not a good idea to use timer_wheel thread in such applications.

In the timertt library the timer_wheel thread is represented as template class `timer_wheel_thread_template`. To simplify usage the name `timer_wheel_thread_t` is defined as a typedef of `timer_wheel_thread_template` with default parameters.

A timer manager for timer_wheel mechanism is represented as template class `timer_wheel_manager_template`.

Main working parameters for timer_wheel -- they are the size of the "wheel" and the time step duration -- can be passed to the timer_wheel_thread_t's constructor:

```cpp
default_timer_wheel_thread tt(
  // Wheel for 500 time steps.
  500,
  // Time step granularity -- 100 milliseconds.
  std::chrono::milliseconds( 100 ) );
```

If the default constructor is used then timer_wheel_thread_template::default_wheel_size() will be used as "wheel" size. And timer_wheel_thread_template::default_granularity() will be used as time step size. For the timer_manager those methods are: timer_wheel_manager_template::default_wheel_size() and timer_wheel_manager_template::default_granulatiry().

The efficiency of timer_wheel depends on the size of the wheel: the biggest wheel the shortest timers list for every wheel item, the quickest the processing of every list.

#### Distinctive Feature of timer_wheel_manager_template::nearest_time_point

There is an important feature of `nearest_time_point`/`timeout_before_nearest_timer` methods implementation for timer_wheel mechanism. If there is some timer then nearest_time_point will not return time point of this timer expiration. The time point of next wheel turn will be returned instead.

For example:

```cpp
timertt::timer_wheel_manager_template< timertt::thread_safety::unsafe > tm(
  100, // Wheel size.
  std::chrono::milliseconds( 25 ) // Granulity of wheel turns.
);

tm.activate( std::chrono::milliseconds( 100 ), [] { ... } );
auto t = tm.timeout_before_nearest_timer( std::chrono::seconds( 1000 ) );
```

The `t` variable will be less or equal to 25 milliseconds. Just because next wheel turn must be not further than 25 millisecond from timer manager creation.

But for other timer mechanisms (like timer_heap and timer_list) the value of `t` will be approximatelly 100 milliseconds.

This feature must be taken with care in timer-handling loops implementations.

### timer_heap Mechanism

The timer_heap mechanism uses [binary heap](http://en.wikipedia.org/wiki/Binary_heap) data structure. The key feature of this data structure is that minimal item is always is on the top of the binary tree. When this item is removed the tree is automatically rebuilt and the next minimal item will be placed on the top of the tree.  

The timer_heap thread stores timers in the heap data structure. It means that the thread is always known which timer must be processed next and how much time left before processing of that timer. The thread sleeps for that time point then wakes up, processes this timer and check is the next timer must be processed. If so then the thread handles next timer. If not then the thread will sleep until the next timer elapsed.

The addition and deletion of items in the heap data structure is quite efficient (O(log n), where n -- is a count of timers). Because of that timer_heap can be used in applications where there are many timers with different pauses and repetition intervals. And, unlike the timer_wheel, the timer_heap thread doesn't consume resources if there is no any timers.

Unlike timer_wheel and timer_list, the timer_heap mechanism handles elapsed timers one-by-one. It means that the thread blocks, then gets the top item from the heap, then unblocks, then handles timer, then blocks again, then checks the next item and so on, and so on. There are many blocks/unblocks operations. Because of that the timer handling is not such efficient as in timer_wheel/timer_list cases (where a sublist of elapsed timers are made in blocking state and then whole sublist processed in unblocked state). For example, timer_wheel/timer_list can process several millions of timers per second, but timer_heap can process only about a million.

Another specific feature of timer_heap mechanism is the usage of addition array of pointers. This array is used for storing heap data structure. The heap-array is growing as necessary but never reduced in the size. And the growing of that heap-array can slow down the timer activation operations.

In the timertt library the timer_heap thread is represented as template class `timer_heap_thread_template`. To simplify usage the name `default_timer_heap_thread` is defined as a typedef of `timer_heap_thread_template` with default parameters.

A timer manager for timer_heap mechanism is represented as template class `timer_heap_manager_template`.

Main working parameter for timer_heap -- the initial size of heap-array -- can be passed to the timer_heap_thread_template's constructor:

```cpp
default_timer_heap_thread tt(
  // Initial heap array size.
  10240 );
```

If the default constructor is used then timer_heap_thread_template::default_initial_heap_capacity() will be used as initial heap-array size. For timer_manager this is timer_heap_manager_template::default_initial_heap_capacity() method.

The bigger the initial heap-array size -- the quicker will be timer activation procedure. But the more memory will be consumed by the timer thread.


### timer_list Mechanism

The timer_list mechanism uses simple ordered list of timers. The first item in this list is the timer with the earliest handling time. The timer thread sleeps until this time point, then wakes up, handles it, removes it from the list, checks the time of the new first timer in the list and sleeps again if necessary.

The timer_list thread, like timer_heap thread, doesn't consume resources if there is no timers. Because of that this timer thread can be uses in the cases when an application uses timer rarely.

Like the timer_wheel mechanism the timer_list mechanism can handle timers very quickly. The timer_lisp thread builds sublist of elapsed timers in blocking state, then unblocks just one time and processes the whole sublist without block/unblock operations. It allows to timer_lisp to process elapsed timer more efficiently than timer_heap.

But the timer activation and rescheduling of periodic timer can cost must more for the timer_lisp mechanism. It is because the simple scan of timer list can be necessary to detect the appropriate position for the timer in the list. This operation can be very expensive if the list is long (which is the case for big amount of timers).

Because of that it is not recommended to use timer_lisp for applications with big amount of timers with different pauses and repetition periods. But if an application uses a lot of timers with the same pauses then timer_list could be very efficient.

In the timertt library the timer_list thread is represented as template class `timer_list_thread_template`. To simplify usage the name `default_timer_list_thread` is defined as a typedef of `timer_list_thread_template` with default parameters.

A timer manager for timer_list mechanism is represented as template class `timer_list_manager_template`.

## Exceptions from Timer Handlers

Main requirement for timer handlers is:

**Timer handler must not throw exceptions**

If a timer handler throws an exception and this exception is a descendant of std::exception then timer thread uses object of Actor_Exception_Handler. By default an object of `timertt::default_actor_exception_handler` is used as exception handler. This object simple calls std::abort() and terminates application.

If an exception is not a descendant of std::exception then timer thread uses object of Error_Logger for showing error messages and then calls std::abort().

If a user wants to supply different exception handling logic he/she must implement its own type of function for exception handler. For example:

```cpp
// Exception handler type.
class custom_exception_handler
{
private :
    logger_t * m_logger;

public :
    custom_exception_handler( logger_t * logger )
    :    m_logger( logger )
    {}

    // Reaction to unhandled exception.
    void operator()( const std::exception & x )
    {
        m_logger.alarm( "Unhandled exception from timer action", x );
    }
};

// Type of timer thread which will use custom exception handler.
using custom_timer_wheel_thread_t = timertt::timer_wheel_thread_template<
        // Default timer action type.
        timertt::default_timer_action_type,
        // Default error logger.
        timertt::default_error_logger,
        // But custom exception handler.
        custom_exception_handler >;
...
custom_timer_wheel_thread_t tt(
    // Default error logger.
    timertt::default_error_logger(),
    // But custom exception handler.
    custom_exception_handler( m_app_logger ) );
```

An object of type `timertt::default_error_logger` is used as Error_Logger by default. It prints error message to std::cerr stream. It user wants something else he/she can implement its own Error_Logger type or function. For example:

```cpp
// Type of timer thread which will use custom error logger.
using custom_timer_heap_thread_t = timertt::timer_heap_thread_template<
    // Type of timer action.
    timertt::default_timer_action_type,
    // Type of error logger.
    std::function< void(const std::string &) >,
    // But default exception handler,
    timertt::default_actor_exception_handler >;
...
void log_error( std::ostream * to, const std::string & msg )
{
    (*to) << "ERROR: " << msg << std::endl;
}
...
custom_timer_heap_thread_t tt(
    // Custom error logger.
    std::bind( log_error, &std::cout, _1 ),
    // But default exception handler.
    timertt::default_actor_exception_handler() );
```

### Actor_Exception_Handler and Error_Logger must not throw

User-provided types Actor_Exception_Handler and Error_Logger must not throw exceptions. Since v.1.2.3 an exception raised from Actor_Exception_Handler or Error_Logger will lead to the termination of the whole application. It is because Actor_Exception_Handler/Error_Logger is called from `noexcept` methods. If the compiler doesn't support `noexcept` keyword (like VS2013) then `std::abort` is called by timertt itself.

# Known Problems

## Visual C++ 2013 has no real steady_clock

A correctly implemented [std::chrono::steady_clock](http://en.cppreference.com/w/cpp/chrono/steady_clock) class must be in standard C++ library. Unfortunately Visual C++ 2013 uses std::chrono::system_clock as steady_clock and doesn't implement steady_clock correctly. Because of that timertt v.1.1 won't work as expected on system clock readjustment (time corrections or switching to daylight saving time).
# Welcome to the FuelSample wiki!

## Philosophy
All injections are done lazy, instance construction is only performed if the injection is actually used; this greatly benefits code that uses injectables under programmatic conditions (like we all do).

Fuel can coexist with other Dependency Injetion Frameworks such as Dagger as it does NOT rely on javax @Inject.  This ideal for Android Library projects that need DI but don't want to force the Application code to use a specific DI framework.

Highly configurable and extremely simple integration.

Supports Application, Activity, Fragment and Object Scoping of Injections & Singletons.

Roboguice-like usage.

## Performance Metrics:
All Tests were performed with a Galaxy Note 4 Running Marshmallow.

Injectables are a 1:1 mix of POJO and Singletons.

Numbers are the average of 10 runs each.

**Note: that the test was arranged so that each injection is not cached.**

**All injections are performed; real use-cases would be much faster as many injections can be skipped when unused**
```
Initialization Time: 3ms // regardless of number of dependencies.
  1ms =   100 Injects
  2ms =   200 Injects
  7ms =   500 Injects
 13ms =  1000 Injects
 21ms =  2000 Injects
 58ms =  5000 Injects
117ms = 10000 Injects
```
Performance Pros:
* Fuel scales linearly not exponentially.
* Mind bending fast in the "realistic" 100 - 1000 injection range while still competitive in the 10,000 injection range.
* Extremely low initialization overhead
* Lazy / Adhoc Injection - Only inject what you use, no waste.

Performance Cons:
* Potentially slow in the unrealistic mega 100,000 injection range.

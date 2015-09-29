Because our react-native binding implementation is built on JSCore it does not work when users are debugging using chrome. Here are 3 options for supporting chrome debugging in the react binding:

#### 1 - Don't support it
Obviously the simplest option, but this may be a deal-breaker for many users. We need to figure out how to prioritize this feature in general.
#### 2 - V8 binding/native chrome plugin with code injection
Since chrome no longer supports un-sandboxed native plugins, we would need to jump though a bunch of hoops to make this work (beyond implementing a v8 binding). If we can hook into v8 there would be no restrictions on what apis are supported.
#### 3 - Implement all apis in js and inject into chrome debugging tab
It is easy to execute our own js code in chrome using the react native apis so either of the following options seem like they may work: 
- Only support async api calls and back our realm using the JSContext implementation. Because we would have to communicate using js apis, all of our apis would have to be asynchronous or wrapped in an asynchronous call. For object getters/accessors we would either need an async version or we could force users to wrap synchronous calls in an asynchronous call (essentially a read transaction). The benefit of this approach is we would be running mostly the same backing code in all contexts.
- Implement a js only in-memory version of our apis. If we did there there would be no restrictions on our apis, but it would be a significant effort as all synchronous apis would need a js only implementation. Building the query engine and some other components in js may be infeasible, in which case we either wouldn't support these features when using chrome debugging, or we could have to restrict users to asynchronous usage.

Notes:
- If we make users `require Realm` we don't have to execute code remotely
- Detect if Realm object is available - if not provide the fake realm object
- We could always run node server on the computer


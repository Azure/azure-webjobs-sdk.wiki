The initialization pipeline is:
1. **Create a new JobHostConfiguration**. For example, `new JobHostConfiguration()`
2. **Add Services**. Override default services via calls to `AddService<>`. Common services to override are the ITypeLocator and IJobActivator. 
3. **Register any new extensions**. This is done via `JobHostConfiguration.AddExtension`. Extensions implement IExtensionConfigProvider.   This just adds extensions to a list but does not yet call their Initialize method. The Extension's Initialize() method may in turn call AddService<> too. 
4. **Create a new JobHost**. For example, `var host = new JobHost(config)`
5. Modifying the JobHostConfiguration is allowed, but the caller must be extremely careful to not trigger any `static initialization`.
6. **Query static services**. You can call `JobHost.GetService` to get services based on the configuration, such as a Metadata provider (For binding extensibility). This will trigger **static initialization** which means: 
a) calling Initialize on all registered extensions. 
b) creating the final set of services (like IDistributedLockManager). These services may take dependencies on user-registered services.  
7. **Start the listeners**. call `JobHost.Start()`. This will also trigger "static initialization" (if it hasn't happened yet) and then **runtime initialization**.  This will 
a) do indexing - which means it will use the ITypeLocator to get the types to index. 
b) produce index-time errors, 
c) start the listeners.  This means it can trigger functions, which means it will invoke IJobActivator per trigger. 
8. **Stop the listener**. call `JobHost.Stop()`. This will stop the listeners. After Stop(), you can call Start() again to resume the listeners. 

Note that 
- the JobHost should not modify the JobHostConfiguration. 
- The JobHostConfiguration should not be modified after the JobHost has done "static initialization" phase.  
- Multiple JobHost objects may share a single JobHostConfiguration.


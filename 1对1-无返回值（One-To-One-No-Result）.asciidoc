*   IServiceCollection services = new ServiceCollection();
*   services.AddEventBus();
*   var provider = services.BuildServiceProvider();
*   var eventBus = provider.GetService<IEventBus>();
*   await eventBus.Send(new ExampleRequest() { Message = "事件命令发送" });///单独的命令
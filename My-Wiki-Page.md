There are a few changes we have to make for us to test a data service. 

1. The most important one is to remove all dependencies on `ContextFactory`. This includes all helper methods that gets items from the cache and if not exists query the database.
2. No more calling `SaveChanges `inside the data access layer as we need to mock that.
3. DataAccess needs to move from the `DataAccess `assembly to the `DataService `assembly. Keep the existing one where it is, re-implmenet the method needed behind an interface.
4. Give DataService.UnitTest access to the DataService's internal methods

Change the data service from using ContextFactory to use UnitOfWorkFactory instead.

```C#
using (DataModel.ContextFactory ctx = new DataModel.ContextFactory(identity))
{
    // Some business logic
    
    SomeDataAccess.PerformAction()
    
    ctx.SaveChanges(); // This sometimes happens in the DataAccess Layer
}
```
Needs to be changed to

```C#
using (IUnitOfWork uow = _unitOfWorkFactory.Create(identity))
{
    // Some business logic
    
    // Save Changes are not allowed to be called in here
    uow.GetDataAccess<ISomeDataAccessInterface>().PerformAction();
    
    uow.Commit() // This does the save changes now. It can only be done in here
}
```
Notice that we are using `_unitOfWorkFactory` to create a new UnitOfWork. We need to make sure that the constructor of the service sets these values. The `loggerFactory` is not as important, but since we are trying to move away from the static logger, we can add that in too. As a bonus this allow us to test when we log things.

The `UnitOfWorkFixture` we are going to use for tests does a greedy load on a service and will look for the constructor with most parameters to create a mock of.

```C#
private readonly IUnitOfWorkFactory _unitOfWorkFactory;
private readonly ILogger<SomeDataService> _logger;

public SomeDataService(IUnitOfWorkFactory unitOfWorkFactory, ILoggerFactory loggerFactory)
{
    _unitOfWorkFactory = unitOfWorkFactory ?? throw new ArgumentNullException(nameof(unitOfWorkFactory));
    _logger = _logger ?? loggerFactory.CreateLogger<SomeDataService>();
}
```
While the ServiceLocator is still a thing, we need to also set the following constructor on that service. This will allow service locator to get us an instance of the services we need.
```C#
protected SomeDataService()
{
    if (_unitOfWorkFactory == null)
    {
        _unitOfWorkFactory = ServiceLocator.Resolve<IUnitOfWorkFactory>();
    }            
    _logger = _logger ?? ServiceLocator.Resolve<ILogger<SomeDataService>>();
}
```
Next we need to reimplement the data access calls we want to use inside the data service assembly. This will need to be behind an interface. Both interface and service should be internal. We initialise the db contexts in the constructor of the services. The new unit of work will make sure we get an instanciated version of each of those through the `.GetDataAccess<T>()` method.
```C#
internal interface ISomeDA
{
    void DoSomething();
}

internal class SomeDAImplementaion : ISomeDA
{
    private readonly Accounting_Entities _accountingContext;
    public SomeDAImplementaion(Accounting_Entities accountingContext)
    {
        _accountingContext = accountingContext;
    }
    
    public void DoSomething()
    {
        // do some data access stuff
    }
}
```
We then need to add the follwing to the data service assembly so that we can mock the data access calls. We need to give the test project access to the internal methods in the data service. We also need to give the dynamic proxy generator access, it's used by automock.
```C#
[assembly: InternalsVisibleTo("SomeDataService.UnitTests")]
[assembly: InternalsVisibleTo("DynamicProxyGenAssembly2")]
```
The actual testing for data services uses 5 new libraries, so when setting up a new test project, these will need to be added.

Autofixture - Docs
AutoFixture.AutoMoq
FluentAssertions - Docs
Moq - Docs
XUnit - Docs

Also need to add a referene to the new `Infrastructure.Persistence.EF.UnitTests` project. This is to get access to the `UnitOfWorkFixture` and the extension method to make testing logging easier.

I'm summary, how it all works. We use UnitOfWorkFactory to create a new UnitOfWork instance. With the UnitOfWork instance we call `GetDataAccess<T>()` which will return an instance of the implementation of the interface that was given. Using this instance we can do very specific things that we have defined on the interface and nothing more. If we have altered data in the database, we will use the `UnitOfWork` instance to `Commit()` changes. `Commit()` does not need to be called if we are only querying.

When we are testing, we are using AutoFixture to mock the `UnitOfWorkFactory` and `UnitOfWork`. This is done by using the UnitOfWorkFixture. This will allow us to use the `GetDAMock<T>()` method to mock out the underlying DataAccess methods using the new DataAccess interface we creted. This means we can test all the business logic in the data service. There is an added bonus where we can `VerifyLogging()` on the `UnitOfWorkFixture` to test if exceptions are thrown and handled etc.

Example Implementation can be found looking at Delete Reconciliation:
```C#
SaveResult DeleteReconciliation(ContextIdentity identity, int reconciliationHeaderId)
```
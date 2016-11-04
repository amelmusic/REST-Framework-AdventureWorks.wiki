Let's take for example, that we need to create Departments API from AdventureWorks database with filters enabled on field **name** (starts with and equal), **groupName** (equal and list of groups) and of course we need to be able to paginate and sort data since we can for example have 1000 departments.
Based on architecture described before, in order to implement this functionality we need few things:
* Model or DTO if you will Department and DepartmentSearchObject which will enable us to filter departments
* Interface IDepartmentService because we need possibility to change implementations or extend it with plugins
* Service DepartmentService - this will hold queries with filters
* WebAPI - "departments" REST api which calls IDepartmentService
This seems like a pretty straitforward task, and if we have 100 codetables in our system, code will be more or less the same just on different entity. That's where T4 comes in. We recognize this pattern and put it in a script.
This is how our model looks like:
```cs
[Entity]
    [DefaultInterfaceBehaviour(DefaultInterfaceBehaviourEnum.ReadService, DefaultImplementationEnum.EntityFramework, "departments")]
    public partial class Department
    {
        [Key]
        [Filter(FilterEnum.List)]
        public short DepartmentID { get; set; }
        [Filter(FilterEnum.Equal | FilterEnum.GreatherThanOrEqual)]
        public string Name { get; set; }
        [Filter(FilterEnum.Equal | FilterEnum.List)]
        public string GroupName { get; set; }
        public System.DateTime ModifiedDate { get; set; }
    }
```
Beside POCO we added few attributes that will help T4 do it's job. First thing that we have to do is to add `[Entity]` attribute. This tells T4 that we need its help.
Second thing we added was attribute `[DefaultInterfaceBehaviour(DefaultInterfaceBehaviourEnum.ReadService, DefaultImplementationEnum.EntityFramework, "departments")]` this will tell T4 that it's classical readonly code table.
Third thing that we added is filter attribute: `[Filter(FilterEnum.Equal | FilterEnum.GreatherThanOrEqual)]`.

That's it, we have our service ready. And best of all, it's really hard to create bug this way.

Run T4 scripts in this order (right click -> run custom tool):
* AdventureWorks.Model\Core\ModelTemplate.tt 
* AdventureWorks.Interfaces\Core\InterfaceTemplate.tt
* AdventureWorks.Services\Core\ServiceTemplate.tt
* AdventureWorks.WebAPI\Core\APITemplate.tt


First thing T4 added for us is search object:
```cs
public partial class DepartmentSearchObject : A.Core.Model.BaseSearchObject<DepartmentAdditionalSearchRequestData>
{
//...
	public virtual System.String Name { get; set; }
	public virtual System.String NameGTE { get; set; }
        public virtual System.String GroupName { get; set; }
//...	
}
```
It simply created new class and added filters that we need. No more, no less. It won't create all possible combinations for filtering.

Second thing T4 added in Interfaces project is interface.
```cs
[DefaultServiceBehaviour(DefaultImplementationEnum.EntityFramework, "departments")]
		public partial interface IDepartmentService : IReadService<AdventureWorks.Model.Department, AdventureWorks.Model.SearchObjects.DepartmentSearchObject, AdventureWorks.Model.SearchObjects.DepartmentAdditionalSearchRequestData>
		{
		
		}
```

Third thing is implementation in Services project:

```cs
public partial class DepartmentService : AdventureWorks.Services.Core.BaseEFBasedReadService<AdventureWorks.Model.Department,AdventureWorks.Model.SearchObjects.DepartmentSearchObject,AdventureWorks.Model.SearchObjects.DepartmentAdditionalSearchRequestData, Context>, AdventureWorks.Interfaces.IDepartmentService
	{
	
						protected override void AddFilterFromGeneratedCode(AdventureWorks.Model.SearchObjects.DepartmentSearchObject search, ref System.Linq.IQueryable<AdventureWorks.Model.Department> query)
						{
							base.AddFilterFromGeneratedCode(search, ref query);
							if(search.DepartmentIDList != null && search.DepartmentIDList.Count > 0)
								{
									query = query.Where(x => search.DepartmentIDList.Contains(x.DepartmentID));
	
								}
								if(!string.IsNullOrWhiteSpace(search.Name))
								{
									query = query.Where(x => x.Name == search.Name);
	
								}
								if(!string.IsNullOrWhiteSpace(search.NameGTE))
								{
									query = query.Where(x => x.Name.StartsWith(search.NameGTE));
	
								}
								if(!string.IsNullOrWhiteSpace(search.GroupName))
								{
									query = query.Where(x => x.GroupName == search.GroupName);
	
								}
								if(search.GroupNameList != null && search.GroupNameList.Count > 0)
								{
									query = query.Where(x => search.GroupNameList.Contains(x.GroupName));
	
								}
								if(search.DepartmentID.HasValue)
								{
										query = query.Where(x => x.DepartmentID == search.DepartmentID);
								}
								
						}
			
	}
```

Notice that DepartmentService inherits AdventureWorks.Services.Core.BaseEFBasedReadService class. It contains common code for all services (get by id, paging, sorting etc). Since it's in your project go ahead and change it is you need.

Also, since we logically need to bind interface with default implementation, T4 did that for us.
```cs
public partial class ServicesRegistration : A.Core.Interface.IServicesRegistration
	{
		public int Priority {get; set; }
		public ServicesRegistration()
		{
			Priority = 0; //This is root, If you want to override this. Add new class with higher priority
		}
		public void Register(ref Microsoft.Practices.Unity.UnityContainer container)
		{
//skipped code for readability
	container.RegisterType<AdventureWorks.Interfaces.IDepartmentService, DepartmentService>(new HierarchicalLifetimeManager());
		}
	}
```

One more thing we need to do - add mapping file for EF. We do this in Services project, so that we can change if we need to switch databases. It's located inside AdventureWorks.Services.Mapping folder.

Last thing T4 did, was to create REST service for us:
```cs
[RoutePrefix("departments")]
public partial class departmentsController : System.Web.Http.ApiController
{
	[Microsoft.Practices.Unity.Dependency]
	public AdventureWorks.Interfaces.IDepartmentService Service { get; set; }

					[Route("{id}")]
[System.Web.Http.Description.ResponseType(typeof(AdventureWorks.Model.Department))]
					[System.Web.Http.HttpGet]
					public System.Web.Http.IHttpActionResult  Get(System.Int16 id, [FromUri]AdventureWorks.Model.SearchObjects.DepartmentAdditionalSearchRequestData additionalData)
					{
						var result = Service.Get(id, additionalData);
						if(result == null)
						{
							return NotFound();
						}
						else
						{
							return Ok(result);
						}
					}

				[Route("")]

 [System.Web.Http.Description.ResponseType(typeof(A.Core.Model.PagedResult<AdventureWorks.Model.Department>))]
				[System.Web.Http.HttpGet]
				public System.Web.Http.IHttpActionResult  GetPage([FromUri]AdventureWorks.Model.SearchObjects.DepartmentSearchObject search)
				{
					var result = Service.GetPage(search);
					return Ok(result);
				}
	}
```
How did T4 know how to generate REST service? Well, our IDepartmentService has methods that again, by attribute explain what they do.
```cs
        [DefaultMethodBehaviour(BehaviourEnum.GetById)]
        TEntity Get(object id, TSearchAdditionalData additionalData = null);

        /// <summary>
        /// Returns data by specified search object
        /// </summary>
        /// <param name="search"></param>
        /// <returns></returns>
        [DefaultMethodBehaviour(BehaviourEnum.Get)]
        PagedResult<TEntity> GetPage(TSearchObject search);
```
If you run [application](http://localhost:34515/swagger/ui/index#/departments), you will see our departmens service implemented.

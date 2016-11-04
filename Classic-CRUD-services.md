For R from CRUD, please go to [simple codetables page](https://github.com/amelmusic/REST-Framework-AdventureWorks/wiki/Simple-codetables). Now let's make things a little bit more interesting. 

Let's say that we have user story regarding Vendor information.

As a user, I want to be able to insert or update vendor information based on the following conditions
* User can insert all fields except IsActive flag. It's true by default, but can be updated later.
* Account number can't be longer than 15 characters
* Name can't be longer than 50 characters
* Credit rating has to be between 1 .. 5
* User can assign vendor to existing business entity OR new business entity will be created if it isn't specified
 so that user can manipulate vendor list.

As before, first thing that we need to do is to create model and apply some attributes to it:

```cs
    [Entity]
    [DefaultInterfaceBehaviour(DefaultInterfaceBehaviourEnum.CRUDService, DefaultImplementationEnum.EntityFramework, "vendors")]
    public partial class Vendor : BaseEntityWithDateTokens
    {
        public Vendor()
        {
            ActiveFlag = true;
        }

        [Key]
        [RequestField("Insert")]
        public int BusinessEntityID { get; set; }
        [Filter(FilterEnum.Equal | FilterEnum.GreatherThanOrEqual)]
        [RequestField("Insert"), RequestField("Update")]
        [Required]
        [MaxLength(15)]
        [DefaultValue("")]
        public string AccountNumber { get; set; }
        [RequestField("Insert"), RequestField("Update")]
        [Required]
        [MaxLength(50)]
        [DefaultValue("")]
        public string Name { get; set; }
        [RequestField("Insert"), RequestField("Update")]
        [Required]
        [Range(1, 5)]
        [DefaultValue(0)]
        public byte CreditRating { get; set; }
        [RequestField("Insert"), RequestField("Update")]
        public bool PreferredVendorStatus { get; set; }
        [RequestField("Update")]
        public bool? ActiveFlag { get; set; }
        [RequestField("Insert"), RequestField("Update")]
        [MaxLength(1024)]
        public string PurchasingWebServiceURL { get; set; }
    }
```

After we run scripts as described [here](https://github.com/amelmusic/REST-Framework-AdventureWorks/wiki/Simple-codetables)`` that would be pretty much it. We've covered validations, logging, transactions, REST api etc.

If you take a look at generated code, we would get two new classes besides standard ones as discribed in previous chapter.
We got: 
```cs
public partial class VendorInsertRequest
{
	public System.Int32 BusinessEntityID { get; set; }
	public System.String AccountNumber { get; set; }
	public System.String Name { get; set; }
	public System.Byte CreditRating { get; set; }
	public System.Boolean PreferredVendorStatus { get; set; }
	public System.String PurchasingWebServiceURL { get; set; }
}
										
public partial class VendorUpdateRequest
{
	public System.String AccountNumber { get; set; }
	public System.String Name { get; set; }
	public System.Byte CreditRating { get; set; }
	public System.Boolean PreferredVendorStatus { get; set; }
	public System.Boolean? ActiveFlag { get; set; }
	public System.String PurchasingWebServiceURL { get; set; }
}
```
Note that we don't have **ActiveFlag** inside insert request and we got partial classes so that we can extend them. This way our API is much more intuitive instead of sending model as a request from API.

We have one more thing to solve - "User can assign vendor to existing business entity OR new business entity will be created if it isn't specified so that user can manipulate vendor list."
To solve this problem we will override VendorService Insert method.
```cs
    public partial class VendorService
    {
        [Dependency]
        public Lazy<IBusinessEntityService> BusinessEntityService { get; set; }

        public override Model.Vendor Insert(Model.Requests.VendorInsertRequest request, bool saveChanges = true)
        {
            if(request.BusinessEntityID == 0)
            {
                var businessEntity = BusinessEntityService.Value.Insert(new Model.Requests.BusinessEntityInsertRequest());
                request.BusinessEntityID = businessEntity.BusinessEntityID;
            }
            
            return base.Insert(request, saveChanges);
        }
    }
```

We could also write custom validation etc. Some of these methods are:
```cs
public override A.Core.Validation.ValidationResult ValidateInsert(Model.Requests.VendorInsertRequest request, Model.Vendor entity)
        {
            return base.ValidateInsert(request, entity);
        }
        protected override void OnBeforeInsert(Model.Vendor entity)
        {
            base.OnBeforeInsert(entity);
        }

        protected override Model.Vendor CreateNewInstance()
        {
            return base.CreateNewInstance();
        }
```

Running your [application](http://localhost:34515/swagger/ui/index#/vendors) you can see implemented CRUD service.
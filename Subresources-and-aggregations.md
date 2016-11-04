Usually we can't send everything to a client, sometimes because of security reasons, sometime because of performance.
For example, lets say that we have to implement API for currency rates. If we take a look at DB model in AdventureWorks DB, we would see that we have 2 related tabels. CurrencyRates and Currency.

From UI perspective it would be great to have description of Currency when we show currency rates but some other API doesn't really care about currency description. So we would have to provide a way for client to tell server that it would be great to include currency in the response.

We can achieve this by using [LazyLoad] attribute.

```cs
    [Entity]
    [DefaultInterfaceBehaviour(DefaultInterfaceBehaviourEnum.ReadService, DefaultImplementationEnum.EntityFramework, "currencyRates")]
    public partial class CurrencyRate
    {
        [Key]
        public int CurrencyRateID { get; set; }
        public System.DateTime CurrencyRateDate { get; set; }
        [Filter(FilterEnum.Equal)]
        public string FromCurrencyCode { get; set; }
        [Filter(FilterEnum.Equal)]
        public string ToCurrencyCode { get; set; }
        public decimal AverageRate { get; set; }
        public decimal EndOfDayRate { get; set; }
        public System.DateTime ModifiedDate { get; set; }
        [LazyLoading]
        public virtual Currency FromCurrency { get; set; }
        [LazyLoading]
        public virtual Currency ToCurrency { get; set; }
    }
```
This attribute will create inside search object flags that we can set to true from client side in order to return us requested data.
```cs
public partial class CurrencyRateAdditionalSearchRequestData :  A.Core.Model.BaseAdditionalSearchRequestData
{
	protected bool? mIsFromCurrencyLoadingEnabled = false;
	public virtual bool? IsFromCurrencyLoadingEnabled { get { return  mIsFromCurrencyLoadingEnabled; } set { mIsFromCurrencyLoadingEnabled = value; } }
	

	protected bool? mIsToCurrencyLoadingEnabled = false;
	public virtual bool? IsToCurrencyLoadingEnabled { get { return  mIsToCurrencyLoadingEnabled; } set { mIsToCurrencyLoadingEnabled = value; } }
}
```
Also since we have choosen EF as data provider, we can use .Include() method from EF to include related entities:
```cs
partial void OnGetIncludeList(AdventureWorks.Model.SearchObjects.CurrencyRateAdditionalSearchRequestData search);
						protected override IList<string> GetIncludeList(AdventureWorks.Model.SearchObjects.CurrencyRateAdditionalSearchRequestData search)
						{
							if(search.IsFromCurrencyLoadingEnabled.HasValue && search.IsFromCurrencyLoadingEnabled == true)
									{
										search.IncludeList.Add("FromCurrency");
									}if(search.IsToCurrencyLoadingEnabled.HasValue && search.IsToCurrencyLoadingEnabled == true)
									{
										search.IncludeList.Add("ToCurrency");
									}
							OnGetIncludeList(search);
							return base.GetIncludeList(search);
						}
```
Run the [application](http://localhost:34515/swagger/ui/index#!/currencyRates/currencyRates_GetPage) and test these new flags.

Sometime this won't be sufficient. When it isn't, well you go back to old school and write some code. You can also leverage attributes and only override Get method where you can put your query. Everything else stays same. Usually it's good to create VIEW on DB level, that way you can have much more flexibility. For example, you can add hints to your query like WITH(NOLOCK), WITH INDEX().. etc.
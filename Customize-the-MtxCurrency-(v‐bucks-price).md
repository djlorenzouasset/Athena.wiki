## How to customize the Fortnite Catalog

### 1. Custom MtxCurrency (V-Bucks) price.

For edit the MtxCurrency (vbucks price), open the file [ShopModel.cs](https://github.com/djlorenzouasset/Athena/blob/main/Athena/Models/ShopModel.cs) and go to the class `Price` or `DynamicBundleInfo`:

### **Price Class**

Here you can change the prices where the number is `100`

```cs 
public class Price
{
    public string currencyType = "MtxCurrency";
    public string currencySubType = string.Empty;
    public int regularPrice = 100; // you can change here the in-game price
    public int dynamicRegularPrice = 100;
    public int finalPrice = 100;
    public DateTime saleExpiration = new DateTime(9999, 12, 31, 23, 59, 59);
    public int basePrice = 100;
}
```

You can do the same thing here for bundles.

```cs
public class DynamicBundleInfo
{
    public int discountedBasePrice = 100; // you can change here the in-game price
    public int regularBasePrice = 0;
    public int floorPrice = 100;
    public string currencyType = "MtxCurrency";
    public string currencySubType = string.Empty;
    public string displayType = "AmountOff";
    public List<object> bundleItems = new();
}
```

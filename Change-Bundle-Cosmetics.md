## How to customize the Fortnite Catalog

### 2. Change a bundle cosmetics with custom ones.

For edit a bundle item (single item), open the file [ShopModel.cs](https://github.com/djlorenzouasset/Athena/blob/main/Athena/Models/ShopModel.cs) and go to the class `BundleRequirement`:

Here you can add or modify a bundle item. By default the program use `AthenaCharacter:CID_349_Athena_Commando_M_Banana` as bundle cosmetic, but you can change it as you want using a Cosmetic Id!

> ⚠️ Remember to use this format: `BackendType:CosmeticID`

```cs
public class BundleRequirement
{
    public bool bCanOwnMultiple = false;
    public int regularPrice = 0;
    public int discountedPrice = 0;
    public int alreadyOwnedPriceReduction = 0;
    public Item item = new() { templateId = "AthenaCharacter:CID_349_Athena_Commando_M_Banana", quantity = 10 }; // yes, 10 peelys
}
```
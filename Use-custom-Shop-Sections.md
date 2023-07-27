### 3. Custom Shop Section name.

You can use a custom Shop Section name in your ItemShop! By default the program use **Daily** and **Featured** sections, but how can you change the section name?

If you're using [Neonite V2](https://github.com/NeoniteDev/NeoniteV2), you can go in the [fortnite-game.json](https://github.com/NeoniteDev/NeoniteV2/blob/main/managers/fortnite-game.js) file and change the `sectionDisplayName` with a custom one where the `sectionId` is **Featured** or **Daily**.

Example:
```json
{
    "bSortOffersByOwnership": false,
    "bShowIneligibleOffersIfGiftable": false,
    "bEnableToastNotification": true,
    "background": {
        "stage": "summer",
        "_type": "DynamicBackground",
        "key": "vault"
    },
    "_type": "ShopSection",
    "landingPriority": 70,
    "bHidden": false,
    "sectionId": "Featured",
    "bShowTimer": true,
    "sectionDisplayName": "Your Custom Name Here",
    "bShowIneligibleOffers": true
}
```
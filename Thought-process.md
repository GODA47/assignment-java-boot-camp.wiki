* Have `User`, `Product`, `Cart`, `ShippingAddress`, `PaymentMethod` be entities.
* Each `User` is linked to one `Cart`, one saved `ShippingAddress`, and one saved `PaymentMethod` by `userId`.
* `Cart` keeps an ArrayList of `ProductPack`, `Product` will be attached with an integer indicating the quantity to construct `ProductPack`.
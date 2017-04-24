## Data

- settings: {}
- currentPage: {}
- pageDetails: {}
- categoryDetails: null
- productDetails: null
- categories: []
- products: []
- productsTotalCount: 0
- productsHasMore: false
- productsMinPrice: 0
- productsMaxPrice: 0
- paymentMethods: []
- shippingMethods: []
- loadingProducts: false
- loadingMoreProducts: false
- loadingShippingMethods: false
- loadingPaymentMethods: false
- processingCheckout: false
- productFilter
  - onSale
  - search
  - categoryId
  - priceFrom
  - priceTo
  - sort
- cart: {}
- order: {}
- checkoutFields: {}

## Methods

- addCartItem(item)
- deleteCartItem(item_id)
- updateCartItemQuantiry(item_id, quantity)
- loadMoreProducts()
- setSearch(search)
- setSort(sort)
- setPriceFromAndTo(priceFrom, priceTo)
- setPriceFrom(priceFrom)
- setPriceTo(priceTo)
- setLocation(path)

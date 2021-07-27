## Backend Routes
### HTML
* ```GET /``` ```StaticPagesController#root```

### API Endpoints

#### ```users```
* ```POST /api/users``` -sign up

#### ```session```
* ``` POST /api/session ``` -log in
* ``` DELETE /api/session ``` -log out

#### ```reviews``` 
* ``` GET /api/reviews ``` -returns all users reviews
* ``` GET /api/reviews/:id ``` -returns specific review
* ``` POST /api/reviews ``` -creates a review
* ``` PATCH /api/reviews/:id ``` -edit review
* ``` DELETE /api/reviews/:id ``` -remove review 

#### ``` items ``` 
* ``` GET /api/items ``` -returns relevant items (filtered by ```data```/```params```)
* ``` GET /api/items/:id ``` -returns specific item

#### ``` Cart_items ``` 
* ``` GET /api/cart-items ``` -returns all items in cart
* ``` GET /api/cart-item ``` -return an item from the cart
* ``` POST /api/cart-items/:id ``` -add an item to the cart
* ``` REMOVE /api/cart-items/:id ``` -remove an item from the cart


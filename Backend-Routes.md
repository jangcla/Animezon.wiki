## Backend Routes
### HTML
* ```GET /``` ```StaticPagesController#root```
### API Endpoints
#### ```users```
* ```POST /api/users``` -sign up

#### ```reviews``` 
* ``` GET /api/reviews ``` -returns all users reviews
* ``` GET /api/reviews/:id ``` -returns specific review
* ``` POST /api/reviews ``` -creates a review
* ``` PATCH /api/reviews/:id ``` -edit review
* ``` DELETE /api/reviews/:id ``` -remove review 

#### ``` items ``` 
* ``` GET /api/items ``` -returns relevant items (filtered by ```data```/```params```)
* ``` GET /api/items/:id ``` -returns item

#### ``` 

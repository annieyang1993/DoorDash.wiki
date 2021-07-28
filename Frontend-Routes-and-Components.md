```
* `/`
> * `Splash`
* `/login-user`
>  * `SessionForm`
* `/signup-user`
> * `SessionForm`
* `/login-restaurant`
> * `SessionForm`
* `/signup-restaurant`
> * `SessionForm`

* `/feed`
> * `RestaurantIndex`
> > * `RestaurantIndexMenu`
> > > * `RestaurantIndexMenuItem`
 
* `/users/:userId`
> * `ProfileComponent`

* `/restaurants/:restaurantId`
> * `ProfileComponent`
> * `RestaurantMenu`
> > > * `RestaurantMenuItem`

* `/items/new`
> * `ItemForm`
* `/items/:itemId`
> * `ItemShow`
* `/items/:itemId/edit`
> * `ItemForm`
```
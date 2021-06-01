# Frontend Routes
* `/`
  * `Home page`
* `/login`
  * `SessionForm`
* `/signup`
  * `SessionForm`
* `/houses`
  * `HouseIndex`
    * `HouseIndexItem`
* `/users/:userId`
  * `ProfileComponent`
  * `RentalIndex`
    * `RentalIndexItem`
  * `HouseIndex` (optional)
    * `HouseIndexItem` (optional)
* `/rental/new`
  * `CheckInForm`
* `/rental/:rentalID`
  * `RentalShow`
* `/rental/:rentalID/edit`
  * `RentalForm`
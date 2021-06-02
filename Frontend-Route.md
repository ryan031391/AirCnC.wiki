# Frontend Routes
* `/`
  * `Home page`
* `/login`
  * `SessionForm`
* `/signup`
  * `SessionForm`
* `/houses`
  * `HouseIndex`
* `/houses/:houseId`
  * `HouseIndexItem`
  * `ReviewIndex` (optional)
    * `ReviewIndexItem` (optional)
* `/users/:userId`
  * `ProfileComponent`
  * `RentalIndex`
    * `RentalIndexItem`
  * `HouseIndex` (optional)
    * `HouseIndexItem` (optional)
  * `ReviewIndex` (optional)
    * `ReviewIndexItem` (optional)
* `/rental/new`
  * `CheckInForm`
* `/rental/:rentalID`
  * `RentalShow`
* `/rental/:rentalID/edit`
  * `RentalForm`
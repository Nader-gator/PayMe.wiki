# Backend Routes

## root app urls

+ `login/`
+ `logout/`
+ `register/`
+ `profile/`
+ `""`: to Dashboard app urls
+ `landlord`: to landlord app urls(auth protected from here)

## Dashboard app urls
+ `/`: `views.home` show landlord or user button

## Landlord app urls

+ `/`: `views.summary` show landlords summary (rents, late)
+ `/<rent_id>/summery`show specific rent summary
+ `GET /<rent_id>/new_charge`show the new charge form
+ `POST /<rent_id>/new_charge` create the charge

## Renter app urls

+ `/`: `views.summary` show renter summary (charges, late, upcoming)
+ `GET /<charge_id>/pay`show the pay form for charge
+ `POST /<charge_id>/pay` post the transaction
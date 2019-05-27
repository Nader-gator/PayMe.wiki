# Backend Routes

## root

+ `GET admin`: django admin
+ `GET login/`: login as view
+ `GET logout/`: logout as view
+ `GET register/`: new_user view
+ `GET renter/`: renter.urls
+ `GET landlord/`: landlord.urls
+ `GET /`: homepage.urls

# homepage.urls

+ `GET ''`: homepage
+ `GET dashboard`: dashboard

# renter.urls

+ `GET ''`: renter dashboard
+ `GET and POST pay/<int:charge_id>/`: pay charge
+ `GET pay/success/`: payment success
+ `GET pay/failed/` : payment failed

# landlord.urls

+ `GET ''`: landlord dashboard
+ `GET and POST new_rent/` create new rent
+ `GET rents/<int:rent_id>/`: show rent
+ `GET and POST rents/<int:rent_id>/new_charge`: create new charge

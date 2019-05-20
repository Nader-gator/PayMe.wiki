# Database Schema

## `user`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   |           primary key     |
| `email`           | string    |           unique          |
| `first_name`      | string    |           required        |
| `last_name`       | string    |           required        |
| `middle_name`     | string    |           optional        |
| `date_of_birth`   | datetime  |           required        |
| `phone_number`    | integer   |           optional        |

## `landlords`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   |           primary key     |
| `user_id`         | integer   |           foreign_key     |

## `renters`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   |           primary key     |
| `user_id`         | integer   |           foreign_key     |
| `rent_id`         | integer   |           foreign_key     |

## `rents`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | primary key                    |
| `landlord_id`    | integer   | foreign_key                    |


## `charges`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer  | primary key                     |
| `rent_id`            | integer  | foreign_key                     |
| `type`               | option   | ['one_time','recurring']        |
| `due_date`           | datetime | required                        |
| `recurring_until`    | datetime | optional                        |
| `active`             | boolean  | required,default=true           |
| `paid`               | boolean  | required,default=false          |

## `transactions`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, primary key          |
| `charge_id`          | integer   | required                       |
| `amount`             | integer   | required                       |
| `transaction_id`(tbd)| string    | required, internal stripe stuff|



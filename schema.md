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
| `recurring`          | bool     | default: false                  |
| `due_date`           | datetime | required                        |
| `recurring_until`    | datetime | optional                        |
| `active`             | boolean  | required,default=true           |
| `paid`               | boolean  | required,default=false          |
| `num_months paid`    | integer  | optional                        |
| `amount_paid`        | integer  | optional                        |
| `payment_token`      | datetime | optional                        |




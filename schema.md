# Database Schema

## `renters`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   |           primary key     |
| `email`           | string    |           unique          |
| `first_name`      | string    |           required        |
| `last_name`       | string    |           required        |
| `middle_name`     | string    |           optional        |
| `date_of_birth`   | datetime  |           required        |
| `phone_number`    | integer   |           optional        |
| `rent_id`         | integer   |           foreign_key     |

## `landlords`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   |           primary key     |
| `email`           | string    |           unique          |
| `first_name`      | string    |           required        |
| `last_name`       | string    |           required        |
| `middle_name`     | string    |           optional        |
| `date_of_birth`   | datetime  |           required        |
| `phone_number`    | integer   |           optional        |

## `rents`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | primary key                    |
| `landlord_id`     | integer   | foreign_key                    |


## `charges`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer  | primary key                     |
| `rent_id`            | integer  | foreign_key                     |
| `type`               | option   | ['one_time','recurring']        |
| `due_date`           | datetime | required                        |
| `recurring`          | datetime | optional                        |
| `active`             | boolean  | required                        |
| `paid`               | boolean  | required                        |

## `transactions`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, primary key          |
| `charge_id`          | integer   | required                       |
| `amount`             | integer   | required                       |
| `transaction_id`(tbd)| boolean   | required,(internal stripe stuff|



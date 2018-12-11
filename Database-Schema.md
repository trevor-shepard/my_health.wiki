##  `users`
|column name   |data type   |details   |
|---|---|---|
|`id`   |integer   |not null, primary key   |
|`username`   |string   |not null, indexed, unique   |
|`fname`   |string   |not null   |
|`lname`   |string   |not null   |
|`dob`   |date   |not null   |
|`email`   |string   |not null, unique   |
* `has_many` appointments
* `has_many` prescriptions

## `providers`
|column name   |data type   |details   |
|---|---|---|
|`id`   |integer   |not null, primary key   |
|`fname`   |string   |not_null   |
|`lname`   |string   | not_null  |
|`type`   |string   |not_null   |
|`degree`   |string   |not_null   |
* `has_many` appointments
* `has_many` shifts
* `has_many` clinics (through shifts)


## `appointments`
|column name   |data type   |details   |
|---|---|---|
|`id`   |integer   |not null, primary key   |
|`user_id`   |integer   |not_null, indexed, foreign key   |
|`provider_id`   |integer   |not_null, indexed, foreign key   |
|`clinic_id`   |integer   |not_null, indexed, foreign key   |
|`date`   |date   |not_null   |
|`start`  |time   |not_null   |
|`end`   |time   |not_null   |
* `belongs_to` user 
* `belongs_to` provider 
* `belongs_to` clinic 

## `shifts` joins table between Providers and Clinic
|column name   |data type   |details   |
|---|---|---|
|`id`   |integer   |not null, primary key   |
|`clinic_id`   |integer   |not_null, indexed, foreign key   |
|`provider_id`   |integer   |not_null, indexed, foreign key   |
|`start`   |time   |not_null   |
|`end`   |time   |not_null   |
|`date`   |date   |not_null   |
* `belongs_to` provider 
* `belongs_to` clinic 

## `clinics`
|column name   |data type   |details   |
|---|---|---|
|`id`   |integer   |not null, primary key   |
|`name`   |string   |not_null, unique   |
|`address`   |string   |not_null   |
|`state`   |string   |not_null   |
|`zip`   |string   |not_null   |
|`county`   |string   |not_null   |
|`phone`   |string   |not_null   |
|`fax`   |string   |not_null   |
* `has_many` shifts
* `has_many` providers (through shifts)
* `has_many` appointments


## `prescriptions`
|column name   |data type   |details   |
|---|---|---|
|`id`   |integer   |not null, primary key   |
|`medication_id`   |integer   |not_null, indexed, foreign key   |
|`provider_id`  |integer   |not_null, indexed, foreign key   |
|`user_id`  |integer   |not_null, indexed, foreign key   |
|`count`   |integer   |not_null   |
|`refills`   |integer   |not_null   |
* `belongs_to` provider
* `belongs_to` medication
* `belongs_to` user


## `medications`
|column name   |data type   |details   |
|---|---|---|
|`id`   |integer   |not null, primary key   |
|`name   |string   |not_null, unique   |
|`brand_name`   |string   |not_null, unique   |
* `has_many` prescriptions


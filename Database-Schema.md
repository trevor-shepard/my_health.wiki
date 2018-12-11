
|column name   |data type   |details   |
|---|---|---|
|   |   |   |
|   |   |   |
|   |   |   |

##  `users`
|column name   |data type   |details   |
|---|---|---|
|`id`   |integer   |not null, primary key   |
|`username`   |string   |not null, indexed, unique   |
|`fname`   |string   |not null   |
|`lname`   |string   |not null   |
|`dob`   |date   |not null   |
|`email`   |string   |not null, unique   |

## `appointments`
|column name   |data type   |details   |
|---|---|---|
|user_id   |   |   |
|   |   |   |
|   |   |   |
|   |   |   |
|   |   |   |
|   |   |   |
|   |   |   |
# Appointments
* user_id: integer,
* provider_id: integer,
* clinic_id: integer,
* date- date,
* start-hours: integer,
* start-minute: integer,
* length- integer

# Providers 
* name: string
* education: string,
* title: string

# Shift #Joins table between Providers and Clinic
* provider_id: integer,
* clinic_id: integer,
* start-time-hour: integer
* shift-length

# Clinic 
* name: string,
* address: string,

# Appointments 
* user_id: integer,
* provider_id: integer
* clinic_id: integer

# Prescriptions 
* medication_id- integer,
* dosage: integer,
* amount: integer,
* refills: integer
* prescribing_clinician_id: integer,
* user_id: integer

# Medications 
* name: string,
* brand-name: string

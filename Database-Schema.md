User: {
    username: string,
    name: string,
    dob: date,
    email_address: string  
}

Appointments: {
    user_id: integer,
    provider_id: integer,
    clinic_id: integer,
    date- date,
    start-hours: integer,
    start-minute: integer,
    length- integer
}

Providers {
    name: string,
    education: string,
    title: string
}

Shift { #Joins table between Providers and Clinic
    provider_id: integer,
    clinic_id: integer,
    start-time-hour: integer
    shift-length
}

Clinic {
    name: string,
    address: string,
    specalties_id: integer
}

Appointments {
    user_id: integer,
    provider_id: integer
}

Prescriptions {
    medication_id- integer,
    dosage: integer,
    amount: integer,
    refills: integer
    perscribing_clinition_id: integer,
    user_id: integer

}

Medications {
    name: string,
    brand-name: string


}

Specialties { #Possibly Bonus
    name: integer
}

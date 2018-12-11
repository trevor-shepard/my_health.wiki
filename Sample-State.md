```javascript
Sample State {
    entities {
        user: {
            name: 'Trevor Shepard'
            dob: 11/20/1989
            email: 'trevorbshepard@gmail.com'

        }
        providers: {
            1: {
                name: 'Jennifer Beaudin'
                shifts_ids: [1, 2]
                bio: 'text'
                
            }
        }
        clinics: {
            1: {
                name: 'Providence Portland Team 4'
                address: '5050 Northeast Hoyt Street Suite 454'
                
            }
        },
        shifts {
            1: {
                provider_id: 1
                clinic_id: 1
                start_time_hour: 10
                shift_length: 6
            }
        },
        appointments {
            1: {
                user_id: 1
                clinic_id: 1
            }
        },
        perscriptions {
            1: {
                name: 'advil'
                dosage: "80"
                refills: 2
                provider_id: 1
                user_id: 1
            },
        articles {
            1: {
                title: 'Fighting Fatigue',
                text: 'lots of text',
                author: 'Aubre Gilbert'
            }
        },
        
    }

    },
    session {
        token: 'session_token'

    },
    errors {
        appointments: []

    },
    ui {
        formDisplay: {
            provider: 'Jen Beaudin',
            apptType: 'wellness'
            location: 'Portland, OR'
        }
}
```
``` rb
{
    entities: {
        events: {
            1: {
                id: 1, 
                creator_id: 13,
                organizer: ----, 
                title: ----, 
                description: -----, 
                location: -----, 
                event_type: ----, 
                category: ----,  
                price: 24, 
                start_date: -----, 
                start_time: -----, 
                end_date: -----,
                end_time: -----,
                attendeeIds: [3, 6]
            }, 
            2: {
                id: 2, 
                creator_id: 24, 
                organizer: ----, 
                title: ----, 
                description: -----, 
                location: -----, 
                event_type: ------, 
                category: ----, 
                price: 0, 
                start_date: -----,
                start_time: -----, 
                end_date: -----,
                end_time: -----,
                attendeeIds: [3, 6]
            } 
        },
        users: {
            13: {
                id: 13, 
                username: ----, 
                eventsMadeId: [1], 
                registeredEventIds: [1, 2]
            }, 
            24: {
                id: 24, 
                username: ----, 
                eventsMadeId: [2], 
                registeredEventIds: [24, 2]
            } 
        }
    }
        ui: {
            loading: true/false
        }, 
        errors: { 
            login:["Incorrect login info"], 
            eventForm: ["Cannot leave blank"]
        },
        session: { currentUserId: 25 }
}
```
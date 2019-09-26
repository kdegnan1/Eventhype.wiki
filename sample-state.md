``` rb
{
    entities: {
        events: {
            1: {
                id: 1, 
                creator_id: 13,
                title: ----, 
                description: -----, 
                category: ----, 
                type: -----, 
                date: ----, 
                paid: true, 
                price: 24, 
                refund: false, 
            }, 
            2: {
                id: 2, 
                creator_id: 24, 
                title: ----, 
                description: -----, 
                category: ----, 
                type: -----, 
                date: ----, 
                paid: false, 
                price: 0, 
                refund: true, 
            } 
        },
        users: {
            13: {
                id: 13, 
                username: ----, 
                eventsMadeId: [1], 
            }, 
            24: {
                id: 24, 
                username: ----, 
                eventsMadeId: [2], 
            } 
        }, 
        eventLikes: {
            10: {
                userId: --, 
                eventId: --, 
            }, 
            13: {
                userId: --, 
                eventId: --, 
            }
        }, 
        eventRegistration: {
            10: {
                userId: --, 
                eventId: --, 
            }, 
            13: {
                userId: --, 
                eventId: --, 
            }
        }, 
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
```js
{
    entities: {
        users: {
            1: {
                id: 11,
                username: "pepe"
            },
            2: {
                id: 11,
                username: "paco"
            },
            3: {
                id: 3,
                username: "mike"
            },
            3: {
                id: 4,
                username: "juan"
            }
        },
        relationships: {
            1: {
                id: 1,
                name: "sf flat",
                description: null,
            },
            2: {
                id: 5,
                name: "trip to Hawaii",
                description: "sharing the expenses of the business trips to hawaii"
            }
        },
        relationshipsUsers: {
            1: {
                id: 1, 
                relationship_id: 1,
                user_id: 1
            },
            2: {
                id: 2,
                relationship_id: 1,
                user_id: 2
            },
            3: {
                id: 3,
                relationship_id: 1,
                user_id: 4
            }
        },
        bills: {
            1:{
                id: 1,
                payer_id: 1,
                relationship_id: 1,
                name: "lunch"
                amount: 40,50

            },
            2: {
                id: 2,
                payer_id: 2,
                relationship_id: 1,
                name: "supermarket"
                amount: 11,30
            }
        },
        created_debts:{
            1: {
                id: 1,
                bill_id: 2,
                debtor_id: 1,
                amount: 5.65
            },
            1: {
                id: 1,
                bill_id: 2,
                debtor_id: 4,
                amount: 5.65
            },
        },
        comments: {
            1: {
                id: 1,
                bill_id: 1, 
                user_id: 4,
                body: "I thought this was on you lol"
            }
        }
    },
    ui: {
        loading: true/false,
        modal: true/false
    },
    errors: {
        login: [
                "Incorrect username/password combination"
            ],
        billForm: [
                "Bill name cannot be blank"
            ],
    },
  session: { currentUserId: 25
    }
}
```
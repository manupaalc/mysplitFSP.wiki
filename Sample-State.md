```js
{
    entities: {
        users: {
            1 : {
                id: 1,
                username: "pepe"
                },
            2: {
                id: 2,
                username: "paco"
            },
            3: {
                id: 3,
                username: "mike"
            },
            3: {
                id: 4,
                username: "jaun"
            }
        },
        groups: {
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
        groupsUsers: {
            1: {
                id: 1, 
                group_id: 1,
                user_id: 1
            },
            2: {
                id: 2,
                group_id: 1,
                user_id: 2
            },
            3: {
                id: 3,
                group_id: 1,
                user_id: 4
            }
        },
        expenses: {
            1:{
                id: 1,
                payer_id: 1,
                group_id: 1,
                name: "lunch"
            },
            2: {
                id: 1,
                payer_id: 2,
                group_id: 1,
                name: "supermarket"
            }
        },
        expenseSplits:{
            1: {
                id: 1,
                expense_id: 2,
                debtor_id: 1,
                amount: 5.65
            },
            1: {
                id: 1,
                expense_id: 2,
                debtor_id: 4,
                amount: 5.65
            },
        },
        comments: {
            1: {
                id: 1,
                expense_id: 1, 
                user_id: 4,
                body: "I thought this was on you lol"
            }
        },
        friends:{
            1:{
                id: 1,
                user_id: 1,
                friend_id: 2
            },
            2:{
                id: 2,
                user_id: 1,
                friend_id: 3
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
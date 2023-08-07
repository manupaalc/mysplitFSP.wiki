```js
{
    entities: {
        users: {
            1: {
                id: 11,
                username: "pepe",
                imgUrl: "https://upload.wikimedia.org/wikipedia/en/3/38/An_image_of_the_character_Mike_Wheeler_%28portrayed_by_Finn_Wolfhard%29_from_season_3_of_the_Netflix_series_%22Stranger_Things%22.png"
            },
            2: {
                id: 11,
                username: "paco",
                imgUrl: "https://resizing.flixster.com/AGYWRjQq-v8jxaYa0HOCzZuLorI=/300x300/v2/https://flxt.tmsimg.com/assets/p7608_v_v9_aa.jpg"
            },
            3: {
                id: 3,
                username: "mike",
                imgUrl: "https://cdn.phttps://upload.wikimedia.org/wikipedia/en/9/9a/Pep%C3%A9_Le_Pew.svgixabay.com/photo/2015/10/01/16/43/toucan-967334_960_720.jpg",
            },
            3: {
                id: 4,
                username: "jaun",
                imgUrl: "https://cdn.https://static.wikia.nocookie.net/mamarre-estudios-espanol/images/a/a3/FB_IMG_1596591789564.jpg/revision/latest?cb=20200806023457&path-prefix=es://upload.wikimedia.org/wikipedia/en/9/9a/Pep%C3%A9_Le_Pew.svgixabay.com/photo/2015/10/01/16/43/toucan-967334_960_720.jpg",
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
                image_url: "https://static.wikia.nocookie.net/p__/images/f/f3/Bill_schoolhouse_rock.png/revision/latest?cb=20161029171330&path-prefix=protagonist"
            },
            2: {
                id: 1,
                payer_id: 2,
                relationship_id: 1,
                name: "supermarket"
                image_url: null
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
```js
{
    entities: {
        products: {
            1: {
                id: 1,
                name: "McDouble w/ Big Mac Sauce",
                image: "http://imageurl.com/photo/mcDouble",
                rating: 3,
                description: "The best cheap burger",
                location: "McDonalds",
                author_id: "14",
            },
            2: {
                id: 2,
                name: "Travis Scott Burger",
                image: "http://imageurl.com/photo/TravisScottBurger",
                rating: 4,
                description: "It's LIT!!",
                location: "McDonalds",
                author_id: "12",
            },
            3: {
                id: 3,
                name: "Good Burger",
                image: "http://imageurl.com/photo/GoodBurger",
                rating: 3,
                description: "Welcome to Good Burger, Home of the Good Burger",
                location: "GoodBurger",
                author_id: "13"
            }
         },
        users: {
            12: {
                id: 12,
                username: "JD",
                email: "jd@aa.io"
            },
            24: {
                id: 24,
                username: "Jacky",
                email: "jacky@aa.io"
            }
            25: {
                id: 25,
                username: "Peter",
                email: "peter@aa.io"
            }
        },
        comments: {
            1: {
                id: 1,
                comment: "IT WAS LIT!!",
                user_id: 24,
                burger_id: 2,
            }
            2: {
                id: 2,
                comment: "Not that good of a burger....",
                user_id: 12,
                burger_id: 3
            }
        },
        likes: {
            1: {
                id: 1,
                liker_id: 25,
                burger_id: 1
            }
        },
        friends: {
            1: {
                id: 1,
                friender_id: 12,
                friendee_id: 24
            }
        },
        ui: {
            loading: true / false
        },
        errors: {
            login: ["Incorrect username/password combination"],
        },
        session: { currentUserId: 12 }
    }
}
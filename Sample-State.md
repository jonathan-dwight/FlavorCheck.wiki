```js
{
    entities: {
        burgers: {
            1: {
                id: 1,
                name: "McDouble w/ Big Mac Sauce",
                image: "http://imageurl.com/photo/mcDouble",
                rating: 3,
                description: "The best cheap burger",
                restaurantId: 1,
                authorId: "14",
            },
            2: {
                id: 2,
                name: "Travis Scott Burger",
                image: "http://imageurl.com/photo/TravisScottBurger",
                rating: 4,
                description: "It's LIT!!",
                restaurantId: 1,
                authorId: "12",
            },
            3: {
                id: 3,
                name: "Good Burger",
                image: "http://imageurl.com/photo/GoodBurger",
                rating: 3,
                description: "Welcome to Good Burger, Home of the Good Burger",
                restaurantId: 2,
                authorId: "13"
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
            },
            25: {
                id: 25,
                username: "Peter",
                email: "peter@aa.io"
            }
        },
        followers: {
            1: {
                id: 1,
                followerId: 12,
                followeeId: 24
            }
        },
        restaurants: {
            1: {
                id: 1,
                name: "McDonald's"
            },
            2: {
                id: 2,
                name: "Good Burger"
            }
        },
        comments: {
            1: {
                id: 1,
                comment: "IT WAS LIT!!",
                userId: 24,
                burgerId: 2
            },
            2: {
                id: 2,
                comment: "Not that good of a burger....",
                userId: 12,
                burgerId: 3
            }
        },
        likes: {
            1: {
                id: 1,
                likerId: 25,
                burgerId: 1
            }
        }
   },
   ui: { loading: true / false},
   errors: {
        session: ["Incorrect username/password combination"],
        post:["Unable to add your flavor! :("]
    },
   session: { currentUserId: 12 }
}
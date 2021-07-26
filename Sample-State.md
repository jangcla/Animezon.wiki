## Sampla State
```{
    entities: {
        users: {
            1: {
                id: 1,
                username: 'Jangcla'
            },
            2: {
                id: 2,
                username: 'Jbezos'
            },
            3: {
                id: 3,
                username: 'Bgates'
            },
            4: {
                id: 4,
                username: 'Scurry'
            }
        },
        reviews: {
            8: {
                id: 8,
                user_id: 1,
                item_id: 1,
                title: "Best anime out there!",
                body: "Watching One Piece has been one of my go to things to do for the past 6 years...",
                stars: 5.0,
            },
            9: {
                id: 9,
                user_id: 4,
                item_id: 3,
                title: "Basket no Ball!!!",
                body: "Kuroko no bosuke was forsure one of my favorite anime as it makes you feel the world of basketball...",
                stars: 5.0,
            },
            10: {
                id: 10,
                user_id: 3,
                item_id: 2,
                title: "Gates are another pathway to another world!",
                body: "Steins gate was an interesting watch, makes me wonder what other universes might contain...",
                stars: 4.7,
            }
        },
        items: {
            1: {
                id: 1,
                name: "One Piece seasons 1 through 7 bundle deal",
                type_tag: "anime",
                description: "A box set of the classic anime series One Piece, with remastered first season until the 7th all in one piece",
                review_id: [8, ...],
                price: "$49.99",
                availability: true,
                imgUrl: "https://images-na.ssl-images-amazon.com/images/I/51Mq35jRR2L._SY348_BO1,204,203,200_.jpg"
            },
            2: {
                id: 2,
                name: "Steins Gate",
                type_tag: "anime",
                description: "First season of steins gate box set with included season 2 preview poster",
                review_id: [10, ...],
                price: "$24.99",
                availability: true,
                imgUrl: "https://m.media-amazon.com/images/I/61EObBCnIRL._AC_.jpg"
            },
            3: {
                id: 3,
                name: "Kuroko no Bosuke Anime Figure",
                type_tag: "figure",
                description: "A figure of the phantom sixth man Kuroko in his Seirin High uniform",
                review_id: [9, ...],
                price: "$14.99",
                availability: true,
                imgUrl: "https://i.pinimg.com/originals/95/a3/b6/95a3b65c0936e613274080d4ec9f9f7a.jpg"
            }
        },
        cart_items: {
            1: {
                id: 1,
                item_id: [3, 27],
                currentUserId: 4,
                cart_items: 2
            },
            2: {
                id: 2,
                item_id: [1, 19, 12],
                currentUserId: 1,
                cart_items: 3
            },
            3: {
                id: 3,
                item_id: [2, 78, 101, 112],
                currentUserId: 3,
                cart_items: 4
            },
        }
    },
    ui: {
        loading: true/false,
        modal: true/false
    },
    errors: {
        login: ["Incorrect username/password combination"],
        cartForm: ["Must be logged in to access cart!"],
        itemsForm: ["Must be logged in to put into cart.", "Currently out of stock"],
        reviewsForm: ["Must have bought item to leave a review.", "Must be logged in to create a review"]
    },
    session: { currentUserId: 2 }
}```
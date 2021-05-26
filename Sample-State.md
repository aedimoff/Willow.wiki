```
{
    entities: {
        users: {
            1: {
                id: 1,
                email: 'jean_watson@yahoo.com',
            },
            2: {
                id: 2,
                email: 'patriciabenner@outlook.com'
            }
        },
        listings: {
            7: {
                id: 7,
                address: '95 Juneau Circle',
                zip code: '80466',
                city: 'Nederland Colorado',
                price: '$569,000',
                description: 'A very cozy home',
                status: 'for sale'
                sellerId: 35
            },
            9: {
                id: 9,
                address: '25 Sharon Street',
                zip code: '94114',
                city: 'San Francisco California',
                price: '$2,399,000',
                description: 'A quaint place to rest in the heart of the city',
                status: 'pending',
                sellerId: 87
            }
        },
    },
    saves: {
        4: {
            id: 4,
            listingId: 7,
            saverId: 2
        },

        5: {
            id: 5,
            listingId: 9,
            saverId: 16
        }
    }
    errors: {
        listingCreateForm: ["Address cannot be blank"],
        login: ["Incorrect email or password"]
    },
    session: { currentUserId: 16 }
}
```
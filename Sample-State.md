
```json
{
    entities: {
        users: {
            2: {
                id: 2,
                username: "ash"
            },
            24: {
                id: 24,
                username: "kobe"
            }
            37: {
                id: 37,
                username: "mom"
            }
        },
        servers: {
            1: {
                id: 1,
                ownerId: 2,
                name: "pokemon league"
            },
            2: {
                id: 2,
                ownerId: 24,
                name: "champions only"
            },
            3: {
                id: 3,
                ownerId: 2,
                name: "goats"
            }
        },
        channels: {
            45: {
                id: 45,
                serverId: 1,
                name: "general"
            },
            78: {
                id: 78,
                serverId: 1,
                name: "meetups"
            },
            125: {
                id: 125,
                serverId: 2,
                name: "general"
            }
        },
        direct_messages: {
            98: {
                id: 98,
                userId: 2,
                friendId: 24
            },
            187: {
                id: 187,
                userId: 24,
                friendId: 37
            }
        },
        messages: {
            22: {
                id: 22,
                senderId: 1,
                body: "hey guys",
                chattableId: 125,
                chattableType: "channel"
            }
            23: {
                id: 23,
                senderId: 1,
                body: "im the best",
                chattableId: 187,
                chattableType: "direct_message"
            }
        },
        memberships: {
            2: {
                id: 2,
                userId: 2,
                serverId: 1
            }
            3: {
                id: 3,
                userId: 24,
                serverId: 2
            }
            4: {
                id: 4,
                userId: 37,
                serverId: 2
            }
        },
        friendships: {
            5: {
                id: 5,
                userId: 2,
                friendId: 24
            }
        },
        ui: {
            loading: false,
            modal: false
        },
        session: {
            currentUserId: 24
        },
        errors: {
            login: ["Invalid email or password"]
        }
    }
}
```
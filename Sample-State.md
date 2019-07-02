# Sample State Showing Normalization
```javascript
{
    entities: {
        users: {
            1: {
                id: 1,
                name: "test tester",
                email: "test@testuser.com",
                biography: "An experienced product designer who has been in consumer electronics for 10 years.",
                location: "San Francisco, CA",
                timeZone: "PST",
                privacy: true,
                //created and backed_project ids obtained through selectors
            }
        },
        projects: {
            1: {
                id: 1,
                title: "Back This Project",
                description: "One of the greatest projects ever. You won't regret backing this.",
                authorId: 1,
                amtPledged: 6000,
                pledgeGoal: 10000,
                end_date: "Mon July 1 2019 03:24:00 GMT...",
                categoryId: 1,
                location: "San Francisco, CA",
                campaign: "Lorem ipsum dolor sit amet, consectetur adipiscing elit."+
                 "Maecenas ultrices vitae massa sit amet aliquam. Lorem ipsum dolor sit amet,"+ 
                 "consectetur adipiscing elit. Nulla mattis libero in purus pretium, commodo efficitur augue accumsan." +
                 "In venenatis feugiat imperdiet. Suspendisse ac est lorem. Cras molestie purus sit amet quam porta, at feugiat felis malesuada."+
                 "Suspendisse cursus malesuada porttitor. Quisque justo velit, commodo ut lorem in, pharetra eleifend augue. Sed in elit odio."+ 
                 "Praesent volutpat enim vitae libero efficitur elementum. Integer at dui fermentum, lacinia metus vel, mollis quam."+ 
                 "Cras volutpat venenatis libero, quis ornare risus rutrum in. Duis blandit augue quis dui egestas efficitur."+ 
                 "Donec varius augue ac velit dictum pellentesque. Aenean ac lorem hendrerit, bibendum enim sit amet, pretium ipsum."+ 
                 "Phasellus quam justo, fermentum vitae faucibus nec, elementum quis turpis.",

                //rewards and backers from selectors
            }
        },
        rewards: {
            1: {
                id: 1,
                projectId: 1,
                title: "Deluxe, Early Backer Package",
                description: "Pledge $250 and receive exclusive limited edition models",
                deliveryDate: "Mon August 1 2019",
                shipLoc: "Anywhere In The World",
                pledgeAmount: 250,
                //backers obtained through selectors
            }
        },
        backings: {
            1: {
                backerId: 1
                rewardsId: 1
            }
            2: {
                backerId: 2
                rewardsId: 1
            }
            3: {
                backerId: 1
                rewardsId: 2
            }
        },
        
        categories: {
            1: {
                categoryName: "Tech"
            }
            2: {
                categoryName: "Art"
            }
       }
    }
    errors: {
        session: ["Invalid Credentials"]
    }
    sessions: {
    }
    ui: {
        loading: true
    }
}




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
                time_zone: "PST",
                privacy: true,

                created_project_ids: [
                    1,
                    2
                ],
                
                backed_project_ids: [
                    1,
                    2,
                    3
                ],

            }

        },

        projects: {

            1: {
                id: 1,
                title: "Back This Project",
                description: "One of the greatest projects ever. You won't regret backing this.",
                author_id: 1,
                amt_pledged: 6000,
                pledge_goal: 10000,
                end_date: "Mon July 1 2019 03:24:00 GMT...",
                category_id: 1,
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

                reward_ids: [
                     1,
                     2,
                     3
                 ],

                backer_ids: [
                    1,
                    2,
                    3
                ]


            }
        },

        rewards: {

            1: {
                id: 1,
                project_id: 1,
                title: "Deluxe, Early Backer Package",
                description: "Pledge $250 and receive exclusive limited edition models",
                delivery_date: "Mon August 1 2019",
                ship_loc: "Anywhere In The World",
                pledge_amount: 250,
                backer_ids: [
                    1,
                    2,
                    3
                ]
            }

        },

        backings: {

            1: {
                backer_id: 1
                rewards_id: 1
            }
            
            2: {
                backer_id: 2
                rewards_id: 1
            }

            3: {
                backer_id: 1
                rewards_id: 2
            }

        },
        
        categories: {

            1: {
                category_name: "Tech"
            }
            
            2: {
                category_name: "Art"
            }
       }
    }

    errors: {
    
    }
}




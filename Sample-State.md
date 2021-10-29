```js
{
  entities: {
    projects: {
      1: {
        id: 1,
        authorId: 11,
        body: "...",
        title: "...",
        description: "...",
        categoryId: "...",
        locationId: "...",
        startDate: "...",
        endDate: "...",
        goal: "...",
        risks: "..."
      },
      2: {
        id: 2,
        authorId: 25,
        body: "...",
        title: "...",
        description: "...",
        categoryId: "...",
        locationId: "...",
        startDate: "...",
        endDate: "...",
        goal: "...",
        risks: "..."
      },
      3: {
        id: 3,
        authorId: 11,
        body: "...",
        title: "...",
        description: "...",
        categoryId: "...",
        locationId: "...",
        startDate: "...",
        endDate: "...",
        goal: "...",
        risks: "..."
      }
    },
    users: {
      11: {
        id: 11,
        name: "James McNeal",       
      },
      25: {
        id: 25,
        name: "Daniel Bradley"
      }
    },
    locations: {
        1: {
           id: 1, 
           name: 2,
        }
    },
    categories: {
        1: {
           id: 1, 
           name: 2,
        }
    },
    pledges: {
        1: {
           id: 1, 
           pledgeId: 2,
           rewardId: 4
        }
    },
    faqs: {
        1: {
           id: 1, 
           projectId: 2,
           question: '...',
           answer: '...'
        }
    },
      rewards: {
        1: {
           id: 1, 
           pledgeAmount: 300,
           title: "...",
           description: "...",
           deliveryDate: "Feb 2022",
           limit: 3,
           projectId: 3,
           shippingType: "..."
        }
    }
  },
  ui: {
    loading: true/false,
    modal: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    projectForm: ["Project body cannot be blank"],
  },
  session: { currentUserId: 25 }
}
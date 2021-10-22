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
        category_id: "...",
        location_id: "...",
        start_date: "...",
        end_date: "...",
        goal: "...",
        risks: "..."
      },
      2: {
        id: 2,
        authorId: 25,
        body: "...",
        title: "...",
        description: "...",
        category_id: "...",
        location_id: "...",
        start_date: "...",
        end_date: "...",
        goal: "...",
        risks: "..."
      },
      3: {
        id: 3,
        authorId: 11,
        body: "...",
        title: "...",
        description: "...",
        category_id: "...",
        location_id: "...",
        start_date: "...",
        end_date: "...",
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
           pledge_id: 2,
           reward_id: 4
        }
    },
    faq: {
        1: {
           id: 1, 
           project_id: 2,
           question: '...',
           answer: '...'
        }
    },
      rewards: {
        1: {
           id: 1, 
           pledge_amount: 300,
           title: "...",
           description: "...",
           delivery_date: "Feb 2022",
           limit: 3,
           project_id: 3,
           shipping_type: "..."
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
}```
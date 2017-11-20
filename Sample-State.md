## Sample State

    {
      entities: {
        photos: {
          1: {
            id: 1,
            user_id: 7,
            image_url: ‘drone-photo-1322657.jpeg',
            title: ‘Lake Tahoe’,
    	albums: [“3”, “4”],
            comments: [“1”, “2”],
            tags: [“5”, “6”]
          },
          2: {
            id: 2,
            user_id: 9,
            image_url: ‘portrait-photo-42356797.jpeg',
            title: ‘sunset’,
    	albums: [“5”],
            comments: [“1”, “2”, “3”],
            tags: [“5”, “6”, “9”, “11”]
          }
        },
        users: {
          1: {
            id: 1,
            username: “Jdoyle”
            photos: ["1", “2”, “3”, “4”, “5”],
            albums: [“3”, “6”, “7”, “9”]
          },
          2: {
            id: 2,
            username: “Stevens”
            photos: [“11”, “13”, “22”],
            albums: [“2”, “5”]
          }
        },
        comments: {
          1: {
            id: 1,
            body: “So pretty!“,
            author_id: 6,
            photo_id: 9
          },
          2: {
            id: 2,
            body: “I don’t like it…“,
            author_id: 3,
            photo_id: 16
          }
        },
        tags: {
          1: {
            id: 1,
            name: “drone”
          }
        },
        albums {
          1: {
            id: 1,
            title: “A Day In The Park“,
            user_id: 3,
            photos: [3, 4, 5, 6, 7]
          }
        }
      },
      ui: {
        loading: true/false
      },
      errors: {
        session: [“Invalid Credentials”],
        photoForm: [“Did not select a photo“],
        albumForm: ["Title cannot be blank"]
      },
      session: {
        currentUser: {
          id: 1,
          username: “Jdoyle”
        }
      }
    }
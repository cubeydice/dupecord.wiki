```
{ entities: {
  users: {
    1: { id: 1,
    username: "dupe",
    email: "dupe@example.com",
    avatar_url: "./avatar.png",
    bio: "dupe this!",
    pronouns: "he/him",
    created_at: "2023-09-28T12:00:00Z",
    },
    2: { id: 2,
    username: "dupette",
    email: "dupette@example.com",
    avatar_url: "./avatar2.png",
    bio: "always hungry",
    pronouns: "she/her",
    created_at: "2023-09-28T12:00:00Z",
    }
  },
  servers: {
    1: {
      id: 1,
      name: "dupe dupe dupe",
      owner_id: 1,
      icon_url: "./server_icon.png",
      created_at: "2023-09-28T12:00:00Z",
    },
    2: {
      id: 2,
      name: "hiya",
      owner_id: 2,
      icon_url: "./server_icon2.png",
      created_at: "2023-09-28T12:00:00Z",
    }
  },
  channels: {
    1: {
      id: 1,
      server_id: 1,
      name: "general",
      category: "general"
      type: "text",
      created_at: "2023-09-28T12:00:00Z",
    },
    2: {
      id: 2,
      server_id: 1,
      name: "random",
      category: "general",
      type: "text",
      created_at: "2023-09-28T12:00:00Z",
    },
    3: {
      id: 3,
      server_id: 2,
      name: "welcome",
      category: "admin",
      type: "text",
      created_at: "2023-09-28T12:00:00Z",
    }
  },
  userServers: {
    1: {
      user_id: 1,
      server_id: 1,
    },
    2: {
    user_id: 2,
    server_id: 1,
    group_id: 1
    },
    3: {
    user_id: 2,
    server_id: 2,
    group_id: 1
    }
  },
  messages: {
    1: {
      id: 1,
      user_id: 1,
      messageable_id: 1,
      messageable_type: 'channel',
      content: "Hello world!",
      created_at: "2023-09-28T12:05:00Z",
    },
    2: {
      id: 2,
      user_id: 1,
      messageable_id: 1,
      messageable_type: 'channel',
      content: "How're we doing today?",
      created_at: "2023-09-28T12:05:01Z",
    },
    3: {
      id: 3,
      user_id: 2,
      messageable_id: 1,
      messageable_type: 'direct_message',
      content: "hey, what's up?",
      created_at: "2023-09-28T12:05:01Z",
    },
  },
  direct_messages: {
    1: {
      id: 1,
      friendship_id: 1,
      created_at: "2023-09-28T12:05:01Z",
    },
  },
  friends: {
    1: {
      id: 1,
      friender_id: 2,
      friendee_id: 1,
      status: 'friends',
      created_at: "2023-09-28T12:05:01Z",
    },
  },
  },
  ui: {
    loading: true/false,
    modal: true/false
  },  
  errors: {
    login: ["Incorrect credential/password combination"],
    messageForm: ["Message body cannot be blank"],
  },
  session: { currentUserId: 2 }
}
```
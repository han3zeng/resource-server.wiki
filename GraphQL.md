```

  type leaf {
    text: String!
    italic: Boolean,
    bold: Boolean,
  }

  union Children = leaf | storyNode

  type storyNode {
    type: String!,
    url: String,
    children: [Children]
  }

  type story {
    id: ID!
    userId: String,
    storyId: String,
    content: [storyNode],
    title: String
  }

```

```js

const resolvers = {
  Query: {
    getStories,
    getStory
  },
  Mutation: {
    createStory
  },
  Children: {
    __resolveType (obj, context, info) {
      if (obj.text) {
        return 'leaf';
      } else {
        return 'storyNode';
      }
    }
  }
};

```


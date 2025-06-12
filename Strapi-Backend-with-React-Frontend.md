
#  Project Setup: Strapi Backend with React Frontend

Welcome to the documentation for a full-stack project using **Strapi** (as the backend CMS) and **React** (as the frontend). This guide walks through setting up both parts, creating content types, testing with Postman, and finally linking Strapi to React for dynamic content rendering.

---

##  Step 1: Create the Strapi Backend

```bash
npx create-strapi-app ig-backend --quickstart
```

- This command creates a new Strapi project called `ig-backend`.
- The `--quickstart` flag tells Strapi to:
  - Use the default SQLite database.
  - Install all dependencies.
  - Automatically start the development server.

Once done, Strapi will launch at `http://localhost:1337`.

---

##  Step 2: Create the React Frontend

```bash
npx create-react-app ig-frontend
```

- This sets up a new React project in a folder called `ig-frontend`.
- Includes Webpack, Babel, and a basic folder structure ready for development.

---

##  Step 3: Set Up Strapi Admin

Visit: `http://localhost:1337/admin`

- Create your **admin user account** for Strapi.
- This account will give you access to the admin dashboard where you manage content and roles.

---

##  Step 4: Start Both Projects

- To start the **React app**:
  ```bash
  npm start
  ```

- To start the **Strapi backend**:
  ```bash
  npm run develop
  ```

---

##  Step 5: Create Collection Type "Post"

In Strapi Admin > Content-Type Builder:

Create a **Collection Type** called `Post`, and add the following fields:

| Field Name | Type       | Purpose                            |
|------------|------------|------------------------------------|
| `image`    | Media      | To store an uploaded image/icon    |
| `description` | Rich Text | Text content of the post         |
| `likes`    | Number     | Number of likes                    |
| `user`     | Relation   | Relation to User (optional)        |

Save and apply changes.

---

##  Step 6: Edit Public Permissions

To allow public API access to `Post` content:

- Go to **Settings > Roles > Public**
- Under **Permissions**, enable:
  - `find`
  - `findOne` for `post`

Save the changes. This allows your frontend and Postman to retrieve post data.

---

##  Step 7: Create Example Posts

Using the Strapi admin panel:

- **Post 1**:
  - Image: application icon
  - Description: _"This post is for the application."_
  - Likes: 20

- **Post 2**:
  - Image: application icon
  - Description: _"This post is for the calculation."_
  - Likes: 12

---

##  Step 8: Test with Postman

- Send a `GET` request to:

  ```
  http://localhost:1337/api/posts?populate=*
  ```

- Confirm that data is returned, including:
  - `likes`
  - `description` (as structured text)
  - `image` with full metadata

---

##  Step 9: Create React Component: Post.js

In your React project (`ig-frontend`), create a `components` folder. Inside it, add `Post.js`.

```jsx
import React from "react";

export default () => (
  <div className="Post">
    This is a post
  </div>
);
```

Update `App.js` to import and render it:

```jsx
import Post from './components/Post';

function App() {
  return (
    <div className="App">
      <Post />
    </div>
  );
}
```

---

##  Step 10: Hardcoded Post with JSON Format

Manually render a post using JSON structure:

```jsx
const post = {
  description: [{ children: [{ text: "This post is for the application." }] }],
  likes: 20,
  image: {
    url: "/uploads/application_92601f38a8.svg"
  }
};

const API_URL = 'http://localhost:1337';
const formatImageUrl = (url) => \`\${API_URL}\${url}\`;

export default () => {
  const url = post.image.url;
  const description = post.description[0].children[0].text;
  const likes = post.likes;

  return (
    <div className="Post">
      <img src={formatImageUrl(url)} alt="Post" />
      <h4>{description}</h4>
      <div>Likes: {likes}</div>
    </div>
  );
};
```

---

##  Step 11: Passing Data via Props

Update `Post.js` to receive props:

```jsx
export default ({ description, likes, url }) => {
  const API_URL = 'http://localhost:1337';
  const formatImageUrl = (url) => \`\${API_URL}\${url}\`;

  return (
    <div className="Post">
      <img src={formatImageUrl(url)} alt="Post" />
      <h4>{description}</h4>
      <div>Likes: {likes}</div>
    </div>
  );
};
```

Update `App.js`:

```jsx
const post = {
  likes: 20,
  description: "this is a post",
  image: { url: "/uploads/application_92601f38a8.svg" }
};

<Post
  likes={post.likes}
  description={post.description}
  url={post.image.url}
/>
```

---

##  Step 12: Render Multiple Posts with `Array.map()`

```jsx
const posts = [
  {
    likes: 20,
    description: "this is a post",
    image: { url: "/uploads/application_92601f38a8.svg" }
  },
  {
    likes: 33,
    description: "this is a second post",
    image: { url: "/uploads/application_92601f38a8.svg" }
  }
];

{posts.map((post, index) => (
  <Post
    key={index}
    likes={post.likes}
    description={post.description}
    url={post.image.url}
  />
))}
```

---

##  Step 13: Use `useState` and `useEffect`

```jsx
const [posts, setPosts] = useState([]);

useEffect(() => {
  setPosts(mockPosts);
}, []);
```

This mimics the behavior of fetching data and re-renders when the data changes.

---

##  Step 14: Fetch Live Data from Strapi

```jsx
useEffect(() => {
  const getPosts = async () => {
    const response = await fetch('http://localhost:1337/api/posts?populate=*');
    const json = await response.json();
    setPosts(json.data);
  };
  getPosts();
}, []);
```

When rendering:

```jsx
{posts.map((post, index) => (
  <Post
    key={index}
    likes={post.attributes.likes}
    description={post.attributes.description[0].children[0].text}
    url={post.attributes.image.data.attributes.url}
  />
))}
```

---

##  Conclusion

You now have a working full-stack project using **Strapi for content management** and **React for dynamic rendering**. You can now:

- Create posts in Strapi
- Fetch them in React using the REST API
- Display them in a styled, component-based UI

---

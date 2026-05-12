# Short Response: useEffect, Fetching, and the Vite Proxy

Answer each question below. Write in complete sentences (3–5 per answer).

---

## Question 1 — useEffect and the Dependency Array

Explain what `useEffect` does and the role of the dependency array. In your answer, describe the difference in behavior between these three calls:

```js
useEffect(sideEffect);
useEffect(sideEffect, []);
useEffect(sideEffect, [currentUser]);
```

**Your answer:**

`useEffect` is a React hook for executing "side effect" logic caused by component rendering. The dependency array is so that the `useEffect` function doesn't get executed at every re-render of the component. For example, that is what happens when `useEffect` is invoked with just the callback function and no second argument (`useEffect(sideEffect)`). However, with a blank dependency array the callback will only execute when on the component first renders and if you put values, the callback only re-runs when any of those values change between renders.

## Question 2 — Why Not `async` Directly?

The code below throws an error. Explain why and what the correct workaround is?

```jsx
// This throws an error — why?
const loadData = async () => {
  const { data } = await loadData();
  setData(data);
};

useEffect(loadData, []);
```

**Your answer:**

The code throws an error because you can't provide async callbacks directly to `useEffect` since they return promises and React the expects `useEffect` callback to return `undefined` or a cleanup function. Also, `loadData` is calling itself which doesn't make sense. A workaround would be to call something else like a fetch function and then in the `useEffect` add an anonymous function that invokes the side effect.

## Question 3 — Refetch After Write

Describe the **refetch-after-write** pattern. Why do we re-fetch the full list from the server after a POST, PATCH, or DELETE, rather than just updating the state array directly in the frontend?

**Your answer:**

We re-fetch after a POST, PATCH, or DELETE so that the state is always synced up with the database. Updating the state array directly in the frontend can lead to errors since the server transforms data it is better to just the new data from the server instead of just guessing it and updated the array manually.

## Question 4 — Same-Origin vs. Cross-Origin and the Vite Proxy

In development, the React app runs on `http://localhost:5173` and the Express server runs on `http://localhost:8080`.

(a) If you write `fetch('/api/entries')` in your React code, what origin does the request go to (without a proxy)?

(b) What does the Vite proxy do, and how does it solve that problem?

(c) Why don't we need the proxy in production?

**Your answer:**

If you write `fetch('/api/entries')` in your React code it goes to the origin of 5173 which is the wrong server. The Vite proxy intercepts the matching api requests and redirects them to port 8080 so that the browser's request can reach the express server. We don't need the proxy in production because React and the API are served from the same origin so the URL already point to the same place.

## Question 5 — Bug Fix

The component below is supposed to fetch a list of posts when the user types a search query and hits Search. But it has a bug: every time any state in `App` updates (for any reason), the fetch fires again — even when the search query hasn't changed.

Identify the bug and explain why the original code causes this behavior. Then explain how you would fix it.

```jsx
const App = () => {
  const [query, setQuery] = useState("");
  const [posts, setPosts] = useState([]);
  const [count, setCount] = useState(0);

  // Bug is here
  useEffect(() => {
    const load = async () => {
      if (!query) return;
      const { data } = await searchPosts(query);
      setPosts(data);
    };
    load();
  });

  return (
    <>
      <button onClick={() => setCount((c) => c + 1)}>
        Clicked {count} times
      </button>
      <input value={query} onChange={(e) => setQuery(e.target.value)} />
      <button onClick={() => {}}>Search</button>
      <PostList posts={posts} />
    </>
  );
};
```

**Your answer:**

The bug in this code is that there is no dependency array in the `useEffect` so the effect runs after every render. So any change that happens will trigger a re-render which triggers the effect which triggers a fetch. To fix this I would add `[query]` to the end of `use Effect`.

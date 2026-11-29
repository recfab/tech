---
created: 2025-10-27T11:32:46-07:00
day: "[[2025-10-27]]"
up: "[[react-router]]"
---
When you define a route using react router, this hook lets you get the parameters to the route.

> [!note]
> This is not about query strings. For that, see [[useSearchParams]].

> [!example]
> ```tsx
> // App.tsx
> <Router>
>   <Routes>
>     {/* ... */}
>     <Route path="/posts/:postId" element={<PostPage />} />
>     {/* ... */}
>   </Routes>
> </Router>
> 
> // PostPage.tsx
> export default function PostPage(props: PostPageProps) {
> 	{ postId } = useParams();
> }
> ```

## References

- https://reactrouter.com/api/hooks/useParams

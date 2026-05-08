# TODO - Routing + Filtering Next.js App

- [ ] Inspect existing Tailwind/global styles (if needed)
- [ ] Create sample posts data in `lib/posts.ts`
- [ ] Create `components/PostLink.tsx` (links to `/posts/[id]`)
- [ ] Update `app/page.tsx` (home page shows all posts using `PostLink`)
- [ ] Create `app/posts/page.tsx` (posts listing page with filtering via query params)
- [ ] Create `app/posts/[id]/page.tsx` (dynamic post page with programmatic navigation back to home `/`)
- [ ] Add filtering UI (optional component) driven by `searchParams`
- [ ] Run `npm run dev` and manually verify:
  - [ ] `/` shows all posts
  - [ ] `/posts` shows list and responds to query params
  - [ ] click a post -> `/posts/[id]`
  - [ ] “Back” on post -> `/` via programmatic navigation


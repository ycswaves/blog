---
title: "SSR Is a Dial, Not an Architecture: Going Client-First with TanStack Start"
date: 2026-09-09 10:00:00
tags: [tanstack-start, tanstack-query, ssr, react-router, type-safety]
---

## 1. Most web apps aren't documents

Every mainstream React framework of the last five years starts from the same assumption: your app is a document. The server assembles HTML, ships it, and the client's job is to make that document interactive. Server-side rendering isn't a feature of these frameworks — it's their worldview.

The product I work on is an e-learning platform. Everything interesting happens behind a login: course creators build material, learners submit work, reviewers leave feedback. There is no page a search engine will ever index, no HTML two users could share a cache entry for, and almost no screen whose value is "text appears quickly." The value is in the interactions after first paint.

That app is not a document. Most web *apps* — dashboards, editors, admin panels, anything behind auth — aren't. And I've come to think the frameworks' document-first default quietly costs those apps more than it gives them. TanStack Start is the first framework I've used that inverts the default, and this post is about why that inversion matters more than any single feature.

## 2. The slow-backend problem

The SSR pitch is that the server can deliver meaningful pixels faster than the client can. That's true under one condition people rarely say out loud: the server can get the data quickly.

For an authed app, it usually can't. The data is per-user, so there's no shared HTML cache in front of it. The render needs three or four service calls, a permissions check, maybe an aggregation. Your time-to-first-byte is now hostage to your slowest backend call.

At this point SSR gives you exactly two options:

1. **Block.** Wait for the data, render the full document, and ship it. Your TTFB *is* your backend latency. This is the naive mode, and it's strictly worse than a SPA, which at least paints a shell while it waits.
2. **Stream.** Send the shell immediately, `defer` the slow data, and let it stream in. This is the standard rebuttal to "SSR is slow" — and it works. But look at what you shipped: a shell, with data arriving afterwards. That is *functionally what a client-first app does anyway*.

The difference is what you paid for it. To stream that shell you're running a server rendering runtime, serializing loader data across a network boundary, debugging hydration mismatches, and keeping every component's server/client behavior in your head. That's a real complexity tax, and with a slow backend it buys you a shell you could have had for free.

To be clear about where this argument stops: for content — marketing pages, docs, blogs, anything public and cacheable — SSR genuinely wins, and nothing here applies. This post is about the other half of the web: the app behind the login. There, what users actually feel is not first paint. It's every interaction *after* first paint — and that's a caching problem, not a rendering problem.

## 3. Client-first inverts the default

TanStack Start's answer is to flip the assumption. It's not a server app that degrades to the client; it's a client app that can *opt into* the server. Tanner Linsley calls this client-first, and it shows up everywhere in the design: the router is a full client-side router first, data loading is built to run on either side, and server rendering is something you dial in where it earns its keep — not an architecture you must build inside of.

That's the thesis. The rest of this post is the evidence: three places where the client-first design produces things the document-first frameworks can't, drawn from the contrast between my day job — a React Router (Remix) app — and a side project I've been building on TanStack Start.

## 4. Type safety that spans the route tree

Here's a scar. In our React Router (Remix) app, a parent route loads the course and a child route needs a slice of it. The framework has an answer — `useRouteLoaderData` — but look at what it costs:

```tsx
// child route — React Router (Remix)
import type { loader as courseLoader } from "./courses.$courseId";

const course = useRouteLoaderData<typeof courseLoader>("routes/courses.$courseId");
```

Two problems in three lines. The route is addressed by a magic string that no compiler checks — rename the file and this fails at runtime, types still green. And the type only exists because you imported `typeof loader` from another route module. The type-only import is the benign case; the moment you want to reuse the *logic* — call the same query from a sibling's loader — route modules start importing each other, and cyclic imports follow. The sanctioned fix is extracting every shared query into its own module, which works, but now each small change fans out across the route file, the shared module, and the `typeof` plumbing. We've done that dance often enough that "just reuse the parent's data" carries a review-comment tax.

In TanStack Router (which Start is built on), the route tree is one inferred type graph, and sharing data downward is a designed-in mechanism, not an extraction pattern. A parent provides context; every descendant's loader receives it, typed:

```tsx
// parent
export const Route = createFileRoute("/courses/$courseId")({
  beforeLoad: async ({ params }) => ({
    course: await fetchCourse(params.courseId),
  }),
});

// child — no import of the parent module, no magic string
export const Route = createFileRoute("/courses/$courseId/assignments")({
  loader: ({ context }) => fetchAssignments(context.course.id), // context.course: Course
});
```

This isn't just nicer syntax — it's a capability gap. React Router (Remix) loaders run isolated and in parallel; a child loader *cannot* see its parent's data, so you re-fetch or hoist. And when a component elsewhere needs another route's data, `getRouteApi("/courses/$courseId")` hands back a typed handle: the route ID is checked against the route tree at compile time, and there's no import of the route module to cycle back on you. (With TanStack Query in the mix there's an even simpler move — two loaders ensure the same query and the cache dedupes — but that's section 6's story.)

The same tree-wide inference covers the small stuff that used to need its own tooling. At work we adopted [safe-routes](https://github.com/yesmeck/safe-routes) just to make `<Link>` paths type-checked — codegen, with a watcher, and types only as fresh as the last run. Search params arrive as `string | null`, parsed by hand, validated by hope. In TanStack Router, both are just… the router:

```tsx
export const Route = createFileRoute("/courses/$courseId")({
  validateSearch: (s): { page: number; tab: "overview" | "reviews" } => ({
    page: Number(s.page ?? 1) || 1,
    tab: s.tab === "reviews" ? "reviews" : "overview",
  }),
});

const { page, tab } = Route.useSearch(); // typed, already validated
<Link to="/courses/$courseId" params={{ courseId }} search={{ page: page + 1 }} />; // compile-checked
```

No codegen, no watcher, no magic strings. The types are inferred from the route tree itself, so they cannot drift — the things I spent a package, a build step, and a shared-module convention approximating are simply how the router works.

## 5. Code runs where it makes sense

The deeper difference is *how you address server code*. React Router (Remix) is route-centric: server code lives in loaders and actions, and loaders and actions live on routes. That's elegant right up until a data need isn't shaped like a route — an autocomplete, a poll, a mutation fired from a component nested five levels deep. Then you either bolt it onto some route's action and multiplex with `?intent=` switches, or you create a resource route: a URL that exists only so your own client has something to `fetch`. Either way, the route table becomes a registry of internal endpoints, and types don't flow across that boundary without more codegen.

TanStack Start is function-centric, with two distinct mechanisms — and the distinction matters:

**Loaders are isomorphic.** The same loader runs on the server for the first load and on the client for every navigation after. One function, no double-fetch on hydration, no "this only runs on the server" asterisks to memorize.

**Server functions are typed RPC.** When code *must* stay on the server — secrets, database access — `createServerFn` marks the boundary at the function level:

```tsx
// Always executes on the server; call it from anywhere like a local function
export const getCourseStats = createServerFn({ method: "GET" })
  .validator((courseId: string) => courseId)
  .handler(async ({ data: courseId }) => {
    return db.courseStats.aggregate(courseId); // never shipped to the client
  });
```

Import it, call it, get full type inference on input and output. No route to invent, no URL to name, no `?intent=` switch. The client/server boundary is a function boundary, not a route boundary.

(Next.js server actions are the same function-centric idea, worth crediting — but they're built for mutations: POST-only and executed serially, which makes them a poor general-purpose data-fetching RPC. That role, in the TanStack world, belongs to server functions plus the piece that ties this whole argument together.)

## 6. SSR as a per-query dial

Because here's where the thesis pays off. The problem in section 2 was never server rendering itself — it was *all-or-nothing, document-first* SSR that lets your slowest query hold the whole page hostage. Client-first flips the default to "nothing blocks," and then TanStack Start + TanStack Query let you opt individual queries back into the server, one at a time:

```tsx
export const Route = createFileRoute("/courses/$courseId")({
  loader: ({ context, params }) =>
    // Cheap and cache-friendly: render it on the server
    context.queryClient.ensureQueryData(courseQuery(params.courseId)),
  // The heavy stats query isn't here — it loads client-side, non-blocking
});
```

The course header is fast to fetch, so it goes through the loader and arrives server-rendered. The expensive aggregation doesn't appear in the loader at all — it streams in client-side without blocking anything. And after first load, Query owns the story: per-query `staleTime` decides what's fresh enough to skip refetching, invalidation is surgical, optimistic updates are native. The SSR'd data isn't thrown away and refetched — it's *dehydrated into the Query cache*, so the client picks up exactly where the server left off.

That's the whole argument in one route file. SSR stops being an architecture you live inside and becomes a dial you set per route, per query — turned up where data is cheap and first paint matters, turned off where the backend is slow and interactivity is the product. The "SSR vs SPA" debate dissolves, because it was never a binary. The frameworks just made it one.

## 7. What I'd want before betting big

Honesty section. My TanStack Start experience comes from a side project, not from production traffic; the scars in this post are from shipping the React Router app. Start hit 1.0 recently, its ecosystem is a fraction of Next's, deployment recipes are younger, and the API has churned on its way to stable. If I were betting a large team's product on it today, I'd want a spike on our ugliest routes first, and I'd budget for fewer Stack Overflow answers.

But the direction is the part I'm confident in. Most of what I build is apps, not documents. A framework that starts from that premise — types inferred rather than generated, boundaries drawn at functions rather than routes, and server rendering as a per-query dial rather than a mandatory architecture — is the first one in years that feels like it was designed for the work I actually do.

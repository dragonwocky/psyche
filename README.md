# 🧠 psyche

**psyche** is a fast, typo-tolerant, headless search for static and server-rendered sites.

Results are fuzzy matched in a web worker: a match is the minimum window subsequence, the shortest
span of text containing the query's characters in order, scored by how densely the query fills it.

## Install

```sh
pnpm add github:dragonwocky/psyche#semver:^1.2.1
```

## The index

The index is a JSON array of entries, served by your site: each is a record and its page's link,
`{ href, value: record }`. A record's values are yours: the fields you search, and anything else you
want in results, which is passed through to them untouched.

```ts
const entry = {
  href: "/posts/kale/",
  value: {
    title: "Growing kale",
    body: "Sow kale in late summer…", // the page's text
    headings: [{ value: "After a frost", href: "#frost" }], // a match in one links to it
    tags: ["Vegetables"],
    date: "27 October 2026", // not searched: passed through as data
  },
};
```

A searched value is text, or a record, matched by the same fields (e.g. an author's `name`). Either
can be linked, `{ value, href }`, with a link relative to the link of the record it's in: a result
whose best match is in a linked value links to it, e.g. a heading's `#id`. A field's value is plain
or linked, or an array of them:

```ts
type Plain = string | Record<string, unknown>;
type Linked = { value: Plain; href: string }; // only these two keys
type Value = Plain | Linked | (Plain | Linked)[];

const post = {
  title: "Growing kale",
  authors: [{ value: { name: "Alice" }, href: "/authors/alice" }], // fields: [..., { key: "name", tier: 0 }]
};
```

A record in a field scores its best value's match, without tiers, plus its field's tier: an author's
name matching outranks the body, as `authors` does, whatever `name`'s tier.

## The worker

Matching runs in psyche's own worker, which the store starts the first time search is used, and
which fetches the index then. Vite, and other bundlers that find a worker by
`new Worker(new URL("…", import.meta.url))`, bundle it from psyche for you. Otherwise, bundle
`@dragonwocky/psyche/worker` yourself and pass its url as `worker`:

```ts
// search.worker.ts, e.g. for esbuild
import "@dragonwocky/psyche/worker";
```

For a small index, the store can match on the page instead: pass `worker: false`. The matching is
then loaded as a separate chunk, the first time the search is used, and `index` can be a function
that loads it.

## The store

`createSearch` makes the search's store. Fields, and their tiers, are always yours: a record's score
is its best value's match (0 to 1) plus its field's tier, see [matching](#matching).

```ts
// search.ts, shared by your components
import { createSearch } from "@dragonwocky/psyche";

const search = createSearch<Page>({
  index: "/search.json", // relative to the page
  fields: [
    { key: "title", tier: 3 },
    { key: "headings", tier: 2.5 },
    { key: "tags", tier: 2 },
    { key: "body", tier: 1 },
  ],
});
```

Its options:

- `index` (required): the index's url, relative to the page. With `worker: false`, it can also be a
  function that loads the index's entries.
- `fields` (required): the fields searched, `{ key, tier }[]`. A record's score is its best value's
  match plus its field's tier.
- `limit`: the most results a search returns. Default: `6`.
- `length`: the most characters an excerpt keeps of a text, with a quarter of its context before its
  match. Default: `192`.
- `threshold`: how tightly a query's characters must sit together to match, from 0 to 1: the share
  of the match's span they fill. Default: `0.4`.
- `sitemap(result)`: whether a result is listed for an empty query. Default: every entry's. A
  result's `href` is its page's url, so e.g. without the homepage and `/about`:
  `sitemap: ({ href }) => !["/", "/about"].includes(new URL(href).pathname)`.
- `group`: a record's key that results are grouped by, e.g. `"section"`. Groups are ordered by their
  best result.
- `href(link, result, query)`: a result's `href`, from the link of its best match (its best value's,
  e.g. a heading's `#id`, or its page's). Default: that link with `?search=` the query.
- `worker`: psyche's worker's url, if your bundler doesn't find it, or `false` to match on the page,
  see [the worker](#the-worker).
- `origin`: loads the worker from the page's origin, not the script's, e.g. when scripts come from a
  dev server on another port that the page's server proxies.

Its state:

```ts
search.getState();
search.subscribe((state) => render(state)); // returns unsubscribe
// {
//   open, query, loading, selected,
//   results: [{ value, match?, matches, href, score }], // see below
//   groups: [{ group?, results: [{ result, index }] }],
//   page: { href?, query, located? }, // the loaded page's ?search= match, see load
// }
```

`loading` is whether a search is waiting on the worker, and `selected` is the selected result's
index. `results` are the best matches, or the sitemap for an empty query, and `groups` are the same
results grouped by `group` (a single group without it), each with its results' indexes.

A result is its entry's match, as `match` returns it for a record: `matches` has each field's match,
`{ value, match?, href?, score }` or an array of them, with `value` excerpted around the match, and
`match` is the best one's field (and item), `{ key, index? }`. Its `href` is the link to visit it
by, its best match's, see the `href` option, and its `value` has the record's other values: the
searched ones are left out, as their matches stand in for them.

Its actions:

- `open()`: opens the search, fetches the index if it hasn't been, and lists the sitemap if there's
  no query.
- `close()`: closes the search.
- `input(query)`: sets the query and searches. An empty query lists the sitemap.
- `select(i)`: selects the `i`th result, within the results.
- `visit(i?)`: clears and closes the search, and returns the `i`th result's link (default: the
  selected result's) for you to follow, e.g. with `location.assign` or your client router. A link
  within the page loaded last is loaded again, see `load`.
- `load(href)`: a page has loaded: its `?search=` query (`""` for none) is `page.query`, kept in the
  search bar to search again, and once the index has loaded, the entry it matched is `page.located`,
  a result, see [the landing page](#the-landing-page). Call it as each page loads, e.g. on your
  client router's page load (Astro's `astro:page-load`).

psyche adds nothing to the document: its keyboard shortcuts are yours to bind, e.g. with
[`isShortcut`](#keys):

```ts
import { isShortcut, platformModifier } from "@dragonwocky/psyche";

document.addEventListener("keydown", (event) => {
  const { open, selected } = search.getState();
  if (isShortcut(event, "k", { mod: true })) {
    event.preventDefault();
    (open ? search.close : search.open)();
  }
  if (!open) return;
  if (isShortcut(event, "Escape")) search.close();
  if (isShortcut(event, "ArrowUp")) (event.preventDefault(), search.select(selected - 1));
  if (isShortcut(event, "ArrowDown")) (event.preventDefault(), search.select(selected + 1));
});
search.load(location.href);
// for a legend: `${platformModifier()} + K` to toggle search
```

### Rendering a panel

Render from the state, and pass your input's text to `search.input`. psyche holds no elements:
highlighting a result's matches (see [Highlighting](#highlighting)), scrolling to the selected
result, and focusing the input are yours, as you render:

```ts
$input.oninput = () => search.input($input.value);
$input.onkeydown = (event) => {
  if (!isShortcut(event, "Enter")) return;
  const href = search.visit();
  if (href) location.assign(href);
};
// as each result renders, its match in the elements it's shown in
const remove = highlight(rangesOf({ title: $title, tags: $tags }, result));
// as the selection moves
$results[state.selected]?.scrollIntoView({ block: "center" });
```

[examples/lume](examples/lume/main.ts) renders a panel in plain DOM, bundled with psyche's worker by
Lume 4's `@lumeland/plugin-esbuild`:

```ts
// _config.ts
site.add("/main.ts");
site.add("/search.worker.ts");
site.use(esbuild());
```

### Frameworks

psyche has no framework adapters: subscribe to the store from your framework's own state. In Solid,
for example:

```tsx
import { highlight, rangesOf, type Result, type State, type Store } from "@dragonwocky/psyche";
import { type Accessor, createEffect, For, onCleanup, onMount } from "solid-js";
import { createStore } from "solid-js/store";
import { isServer } from "solid-js/web";

const useSearch = <T extends Record<string, unknown>>(search: Store<T>): Accessor<State<T>> => {
  if (isServer) return search.getState;
  const [state, setState] = createStore({ ...search.getState() });
  onCleanup(search.subscribe((next) => setState(next)));
  return () => state;
};

function Search() {
  const state = useSearch(search);
  onMount(() => search.load(location.href));
  return (
    <For each={state().results}>
      {(result, i) => <SearchResult result={result} selected={state().selected === i()} />}
    </For>
  );
}

function SearchResult(props: { result: Result<Page>; selected: boolean }) {
  let $a!: HTMLAnchorElement, $title!: HTMLElement;
  createEffect(() => onCleanup(highlight(rangesOf({ title: $title }, props.result))));
  // as the keyboard selects it, not the pointer
  createEffect(
    () => props.selected && !$a.matches(":hover") && $a.scrollIntoView({ block: "center" }),
  );
  return (
    <a ref={$a} href={props.result.href}>
      <h3 ref={$title}>{props.result.matches.title?.value}</h3>
    </a>
  );
}
```

See [examples/astro](examples/astro), whose panel is an island: `<Search client:only="solid-js" />`.

### The landing page

When a page loads with `?search=` in its url, psyche finds the entry it links to: of the entries at
its path, the one whose `href` has the most of the url's query params, so an entry linked to by a
param (e.g. a list's `?entry=`) is found before its page, as `page.located`: a result, like a
search's. Highlight it in the page's content with `highlightPage($root, match, name?)`, which
scrolls to it, highlights it again when its text is re-rendered (e.g. by components hydrating), and
returns its removal. A match in a value linking within the page (e.g. `#frost`) is highlighted in
the element it links to. Other array items, like tags, are left to your components, which read the
store's `page`:

```ts
import { highlightPage } from "@dragonwocky/psyche";

let located: unknown,
  removePage = () => {};
search.subscribe(({ page }) => {
  // page.query: as the page loads ("" for none)
  // page.located: the entry's result, as search results are, once the index has loaded
  if (page.located === located) return;
  located = page.located;
  removePage();
  const $article = document.querySelector("article");
  removePage = page.located && $article ? highlightPage($article, page.located) : () => {};
});
```

## Highlighting

Matches are highlighted as `::highlight(psyche)`:

```css
::highlight(psyche) {
  background-color: #fde047;
  color: #111;
}
```

`psyche` exports what it highlights with, for your own components. Highlighting is two steps:
`rangesOf` selects a match's ranges in the elements it's shown in, and `highlight` highlights them.

`rangesOf(target, match)` takes any of `match`'s matches, with the elements it's shown in:

```ts
rangesOf($title, match(query, title)); // a value's match, in its element
rangesOf($tags, match(query, tags)); // each value's match, in each item's element
rangesOf({ title: $title, tags: $tags }, match(query, record, { fields })); // each field's
rangesOf($article, match(query, record, { fields })); // within a page, as a landing page is
```

Texts are found ignoring whitespace and curly quotes, so excerpts are found across element
boundaries. Within a page, values linking within it are found in the element they link to, and other
array items (e.g. tags) are left to your components.

`highlight(ranges, name?)` highlights ranges in `::highlight(name)` (default: `psyche`), and returns
their removal, which removes only those ranges, so your components, the results and the landing page
never clear each other's:

```tsx
createEffect(() => onCleanup(highlight(rangesOf($tags, match(query(), tags)))));
```

`scrollToHighlight(name?, { behavior?, container? })` scrolls the first highlight in
`::highlight(name)` (default: `psyche`), in the page's order, to the middle of `container` (default:
the window, or the element your page scrolls in), skipping those not shown (e.g. the results', in a
closed dialog). `behavior` is `smooth` by default. It returns whether there was one, so you can fall
back, e.g. to an entry yet to hydrate and highlight itself:

```ts
if (!scrollToHighlight()) $feed.scrollIntoView();
```

## Matching

`match` and `rank` are psyche's fuzzy matching, for your own components to match by the same rules.
`match(query, input, options?)` finds every match in a value, values, a record or records, with
their scores:

```ts
match(query, "Growing kale"); // { value, match?, score }, value excerpted around the match
match(query, ["Kale", { value: "Frost", href: "#frost" }]); // each value's, kept whole, with its href
match(query, record, { fields }); // { value: record, match?, matches, score }
match(query, records, { fields }); // each record's
match(query, { value: record, href: "/kale" }, { fields }); // an entry's, with its href
```

A text's score is 0 for no match, up to 1, and its `match` is the text it matched. A record's
`matches` has each field's match, its score is its best value's plus its field's tier, and its
`match` is that value's field (and item), `{ key, index? }`. A linked value's match has its `href`.
Its options are the store's `length` and `threshold`, and `fields` for records.

`Match<V>` is a single value's match, as `match` returns it: a text's or a record's, with
`{ href: string }` if linked. An array's is `Match<V>[]`, one per item:

```ts
type Match<V extends Plain | Linked> =
  V extends Linked<infer P>
    ? Match<P> & { href: string }
    : V extends string
      ? { value: string; match?: string; score: number }
      : {
          value: V;
          match?: { key; index? };
          matches: { [field]?: Match | Match[] };
          score: number;
        };
```

`rank(matches, limit?)` orders matches by score, best first, without those that didn't match, and
keeps at most `limit`:

```ts
rank(match(query, records, { fields }), 6).map(({ value }) => value);
```

## Keys

`isShortcut` and `platformModifier` help you bind your own shortcuts:

- `isShortcut(event, key, modifiers?)`: whether a `KeyboardEvent` is `key` (case-insensitive),
  pressed with exactly the given modifiers, `{ mod?, shift?, alt? }`, each `false` by default. `mod`
  is **CTRL** or **⌘**, either on any platform.
- `platformModifier()`: the `mod` key's label, `"⌘"` on macs and iOS and `"CTRL"` elsewhere, e.g.
  for a legend.

## Types

`psyche` exports its types, each generic over your record's type, `T`:

- `Options<T>`, `State<T>` and `Store<T>`: `createSearch`'s options (and `match`'s, of them), its
  state, and the store it returns.
- `Result<T>`: a result, see [the store](#the-store), and `ResultGroup<T>`, a group of them,
  `{ group?, results: { result, index }[] }`.
- `Fields<T>`: the fields searched, `{ key, tier }[]`.
- `Value` and `Linked`: a field's value, and a linked one, see [the index](#the-index).
- `Match<V>`: a value's match, and `Match<V>[]` an array's, see [matching](#matching).

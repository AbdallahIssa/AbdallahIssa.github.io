# abdallahissa.github.io

My personal site. Seven plain files, no build step, no dependencies.

## How to change things

| I want to...            | Edit this                                        |
| ----------------------- | ------------------------------------------------ |
| Change any colour, font, or width | `style.css` (top of the file)          |
| Rewrite my bio          | `about.html`                                     |
| Tick something off the list | change `class="todo"` to `class="done"` in `list.html`, and bump the count in the line above the list |
| Add a project           | `projects.html`                                  |
| Publish a post          | see below                                        |

## Publishing a post

1. Copy `writing/hello.html` to `writing/your-title.html`
2. Rewrite the `<h1>`, the date, and the paragraphs
3. Add one line to `writing.html`:
   `<li><a href="/writing/your-title.html">Your title</a> <span class="dateline">Sep 2026</span></li>`
4. Add the same line to `index.html` under "Recent writing" if you want it on the front page
5. Commit. It's live in about a minute.

## Previewing before you publish

Don't double-click `index.html` — the links start with `/`, so opening the file
directly gives you unstyled text. Run a server in this folder instead:

    python3 -m http.server 8000

Then open http://localhost:8000

## Keeping it out of search results

If you'd rather this site not be indexed, add this line inside the `<head>` of
every page:

    <meta name="robots" content="noindex, nofollow">

and create a file called `robots.txt` containing:

    User-agent: *
    Disallow: /

That hides it from search engines. Anyone with the link can still visit — a
static site can't do real passwords. For an actual login wall you'd need your
own domain plus Cloudflare Access (free up to 50 people).

## Using abdallahissa.com later

Nothing here has to change. Buy the domain, add four A records
(185.199.108.153, .109.153, .110.153, .111.153) plus a `www` CNAME pointing to
`abdallahissa.github.io`, then set the custom domain in Settings → Pages and
tick "Enforce HTTPS".

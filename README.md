# benedikthering.me

My personal website, styled like a terminal session: a small interactive shell, my CV as a git log, and projects and stack as ASCII art.

**Live:** [benedikthering.me](https://benedikthering.me)

## How it works

- Plain HTML, CSS and JavaScript: no framework, no build step, no dependencies
- German and English, switchable at runtime
- No cookies, no tracking, fonts hosted locally

Type `help` in the shell to see all commands.

## Files

```
index.html         the whole site, styles and scripts included
impressum.html     legal notice
datenschutz.html   privacy policy
fonts/             IBM Plex Mono, Latin subset
CNAME              domain for GitHub Pages
```

## Run it locally

```sh
git clone https://github.com/bmhering/website.git
cd website
python3 -m http.server 8000
```

Then open [localhost:8000](http://localhost:8000). Opening `index.html` directly in the browser works too.

## Deployment

GitHub Pages publishes every push to `main`.

## Font license

IBM Plex Mono is licensed under the [SIL Open Font License 1.1](fonts/OFL-LICENSE.txt).

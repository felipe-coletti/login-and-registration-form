# Login and registration form

Sign-in, sign-up and password reset pages in plain HTML and CSS, with no JavaScript and no dependencies. The pages hold the interface only: sending the forms and checking accounts belong to the project that uses them.

## Pages

| File | Page | Fields |
| ---- | ---- | ------ |
| `index.html` | Sign in | `email`, `password` |
| `sign-up.html` | Sign up | `displayName`, `email`, `password` |
| `reset-password.html` | Reset password | `email` |

Each field has a `name`, the key its value is sent under, and an `autocomplete` value, so browsers and password managers fill it in: `current-password` when signing in and `new-password` when signing up.

## Use

Create a repository from this one with **Use this template**, or copy the files. Then:

- Point each `<form>` at the server with `action` and `method`; without them, a form is sent to its own page.
- Fill in the links to the terms of use, privacy policy and cookie use in `sign-up.html`, left empty here.
- Change the colors in the tokens at the top of `css/style.css`, under `:root`.

## License

MIT. See [LICENSE](LICENSE).
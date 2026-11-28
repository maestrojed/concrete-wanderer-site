# concretewanderer.com

Static announcement site for [Concrete Wanderer](https://github.com/maestrojed/concrete-wander), hosted on GitHub Pages.

- `index.html`: the whole site (no build step). Fonts from Google Fonts; everything else inline.
- `favicon.svg`: the brass survey-disk mark.
- `CNAME`: custom domain for GitHub Pages.

## Beta sign-ups

The form posts to [Web3Forms](https://web3forms.com), which emails each request to the account owner. The access key in `index.html` is public by design; in the Web3Forms dashboard, restrict it to `concretewanderer.com` to limit abuse.

## DNS for concretewanderer.com

At the registrar:

| Type | Host | Value |
| --- | --- | --- |
| A | @ | 185.199.108.153 |
| A | @ | 185.199.109.153 |
| A | @ | 185.199.110.153 |
| A | @ | 185.199.111.153 |
| CNAME | www | maestrojed.github.io |

Then in the repo's Settings → Pages, confirm the custom domain and tick "Enforce HTTPS" once the certificate is issued.

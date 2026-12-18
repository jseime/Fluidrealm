# Fluidrealm website

Static site for Fluidrealm (fractional CFO/COO and back office solutions), hosted free on GitHub Pages at https://fluidrealm.com.

## Files
- `index.html` – the site
- `styles.css` – styling
- `404.html` – not-found page
- `CNAME` – tells GitHub Pages to serve the site at fluidrealm.com

## Contact form
The form posts to Formspree. In `index.html`, replace `YOUR_FORM_ID` in
`https://formspree.io/f/YOUR_FORM_ID` with your form's ID from formspree.io.

## DNS for fluidrealm.com (at your domain registrar)
| Type  | Host | Value |
|-------|------|-------|
| A     | @    | 185.199.108.153 |
| A     | @    | 185.199.109.153 |
| A     | @    | 185.199.110.153 |
| A     | @    | 185.199.111.153 |
| AAAA  | @    | 2606:50c0:8000::153 |
| AAAA  | @    | 2606:50c0:8001::153 |
| AAAA  | @    | 2606:50c0:8002::153 |
| AAAA  | @    | 2606:50c0:8003::153 |
| CNAME | www  | jseime.github.io |

Then in the repo: Settings → Pages → check "Enforce HTTPS" once the certificate is issued.

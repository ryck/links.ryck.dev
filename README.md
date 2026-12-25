# links.ryck.dev

Short links on `*.ryck.dev`, as host-based redirects in [`vercel.json`](vercel.json):

| Short link | Goes to |
|---|---|
| github.ryck.dev | github.com/ryck |
| linkedin.ryck.dev | linkedin.com/in/ryck |
| x.ryck.dev, twitter.ryck.dev | x.com/ryck |
| bsky.ryck.dev | bsky.app/profile/ryck.dev |
| instagram.ryck.dev | instagram.com/ryck |
| lastfm.ryck.dev, as.ryck.dev | last.fm/user/Ryck |
| cv.ryck.dev | the CV, [ryck.dev/ricardo-gonzalez-cv.pdf](https://ryck.dev/ricardo-gonzalez-cv.pdf), built from [ryck.dev](https://github.com/ryck/ryck.dev) |
| anything else | ryck.dev |

Deployed on Vercel (project `links.ryck.dev`) on every push to `main`. To add a link, add a redirect for its host here and the domain to the `links.ryck.dev` Vercel project.

The CV redirect is temporary (307), so its target can change; the rest are permanent (308).

# Go

[Open mbnnOS](https://mustbenotnull.github.io/go/)

I’m **[MustBeNotNull](https://github.com/mustbenotnull)**. I build portable Windows apps, mess around with privacy tools, and like running my own stuff. **mbnnOS** is my personal site.

## Why this repo exists

The site runs on Tor, but sometimes I just want to send someone a link they can open in a regular browser. That’s what **Go** is for. Bookmark the link at the top, not the temporary address it loads.

Cloudflare gives each new [Quick Tunnel](https://developers.cloudflare.com/tunnel/get-started/quick-tunnels/) a different `trycloudflare.com` address. When that address changes, the updater writes the new one to [`current.json`](current.json). The GitHub Pages entry point reads that file and loads the site using the latest address. If the tunnel is down, the regular-browser link might be temporarily unavailable.

That browser link goes through Cloudflare; it isn’t a Tor connection. This repo holds the entry page and its current address, not the code for mbnnOS itself.

# ev.dagint.com

Static host for one PUBLIC key file, used by Home Assistant's Tesla Fleet integration:

    https://ev.dagint.com/.well-known/appspecific/com.tesla.3p.public-key.pem

- Only the public key belongs here. The private key stays on the Home Assistant box.
- `.nojekyll` is required, or GitHub Pages drops the `.well-known` dot-directory.
- DNS: `ev.dagint.com` CNAME `dagint.github.io`, DNS-only (grey cloud) in Cloudflare.

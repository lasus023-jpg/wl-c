# Contoh Waline

Direktori ini adalah contoh singkat dari aplikasi [Waline](https://waline.js.org/) yang dapat diimplementasikan dengan Vercel dan tanpa konfigurasi.

## Deploy Your Own

Deploy your own Waline project with Vercel.

[![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/import/project?template=https://github.com/walinejs/waline/tree/main/example)

### How We Created This Example

```js
//index.js
const Waline = require('@waline/vercel');
module.exports = Waline();

//vercel.json
{
  "builds": [
    {
      "src": "index.js",
      "use": "@vercel/node"
    }
  ],
  "routes": [
    {
      "src": "/(.*)",
      "dest": "index.js"
    }
  ]
}
```

## Deploying Dari Terminal Anda (optional)

Anda dapat menyebarkan proyek Waline baru Anda dengan satu perintah dari terminal Anda menggunakan [Vercel CLI](https://vercel.com/download):

```shell
vercel
```

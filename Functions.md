Finder uses CloudFlare Pages Functions to perform some operations dynamically, like uploading images.
They are located in [functions](https://github.com/alsosee/finder/tree/main/functions) directory.

Functions logs can be streamed using [Wrangler CLI](https://developers.cloudflare.com/workers/wrangler/), e.g.:

```bash
wrangler pages deployment tail --project-name finder https://122efd2b.finder-5z4.pages.dev/
```

## [upload.js](https://github.com/alsosee/finder/blob/main/functions/upload.js)

`/upload` endpoint accepts only PUT requests where body is an image binary and headers contain `x-file-name` header with file name.
It uploads image to CloudFlare R2 media bucket and triggers [media/pull](https://github.com/alsosee/media/actions/workflows/pull.yml) GitHub Action to download it to the repository and commit changes.

Function uses `MEDIA` R2 bucket binding to access `media` bucket.
`GHP_TOKEN` environment variable is required to be set in CloudFlare Pages settings to allow hitting GitHub API. That token should have `repo` scope.

Function is triggered from `uploader_upload` JavaScript function in `index.gohtml` template, after image was cropped using `croppie` and `Jimp`.

For local development run [r2upload](https://github.com/alsosee/r2upload) on port 8780.

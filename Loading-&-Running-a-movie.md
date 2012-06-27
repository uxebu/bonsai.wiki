## Using a built version of BonsaiJS:

```html
<div id="movie"></div>

<script src="bonsai.js"></script>
<script>
  bonsai.run(
    document.getElementById('movie'),
    'path/to/my_movie.js',
    {
      // Extra config
      width: 500,
      height: 400
    }
  );
</script>
```

### Available configuration options:

 * `width`
 * `height`
 * `url`
 * `urls`
 * `plugins`
 * `baseUrl`
 * `assetBaseUrl`
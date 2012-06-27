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

 * `width` - Width of movie in pixels
 * `height` - Height of movie in pixels
 * `framerate` - Framerate of movie (FPS)
 * `url` - URL to be loaded [usually passed as second arg to `bonsai.run()`]
 * `urls` - URLs to be loaded (multiple)
 * `plugins` - Plugins to be loaded (multiple)
 * `baseUrl` - Base URL for loading movie URLs and plugins
 * `assetBaseUrl` - Base URL for assets loaded within movies/plugins (defaults to `baseUrl`)
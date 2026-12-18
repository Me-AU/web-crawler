# Web Spider

I built this early PHP prototype to explore how a crawler can fetch several pages concurrently and discover the next URLs in the returned HTML. The crawl loop is unfinished. You can inspect the form locally and trace the request through the multi-cURL queue and DOM parser in the source.

<a name="features"></a><a name="overview"></a>

## Follow a request

1. [The form](index.html) posts a seed URL to [the PHP handler](crawl.php).
2. The handler creates a [WebSpider](WebSpider.php) and starts its queue.
3. The class contains a multi-cURL loop, a basic robots.txt check and DOM parsing for links.

<a name="usage"></a><a name="technologies-used"></a>

## Local setup

Use PHP with the cURL and DOM extensions. From the repository root run

```sh
php -S 127.0.0.1:8000
```

Open [the local form](http://127.0.0.1:8000/index.html). This starts the interface only. Use a development machine and keep this exercise local.

<a name="notes"></a>

## Implementation status

The missing concurrency limit can leave queued requests waiting indefinitely. The depth counter is shared across the run, and relative links lack a base URL at the point where they are added. The robots.txt parser handles only a small subset of the format. I would address those issues and add fixture tests before using this unfinished prototype for a collection job.

For a working example of extraction and comparison using local HTML, see [Pricegram](https://github.com/Me-AU/pricegram-crawler).

<a name="contributors"></a>

[Syed Ahsan Ullah Tanweer](https://github.com/Me-AU)

## License

[MIT](LICENSE)

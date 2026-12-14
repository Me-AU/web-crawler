# Web Spider

My early PHP exploration of web crawling started with a form and a queue. Following a URL through those two pieces shows where a basic crawler has to deal with relative links, repeated visits and requests that never finish. The implementation is unfinished. I’ve documented the gaps below.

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

The crawl loop reads a concurrency limit that the class never initializes. The queue may therefore fail to advance. The depth counter is shared across the run, and relative links lack a base URL at the point where they are added. The robots.txt parser handles only a small subset of the format. I would address those issues and add fixture tests before using this code for a collection job.

For a working example of extraction and comparison using local HTML, see [Pricegram](https://github.com/Me-AU/pricegram-crawler).

<a name="contributors"></a>

[Syed Ahsan Ullah Tanweer](https://github.com/Me-AU)

## License

[MIT](LICENSE)

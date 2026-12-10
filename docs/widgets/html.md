---
title: HTML
parent: Widgets
nav_order: 6
---

# HTML

The HTML widget shows your own markup, for example an `<iframe>` that embeds a page. The markup can also be built from the response of any URL, which lets you show data from a service that has no widget of its own.

To embed a page, a template is all you need:

```json
{
  "template": "<iframe src=\"https://example.com/embed\" height=\"300\"></iframe>"
}
```

To show data from a service, add a request, and read its response in the template:

```json
{
  "request": {
    "url": "https://api.example.com/v1/summary"
  },
  "template": "<p>{{ options.label }}: {{ response.total }}</p>",
  "options": { "label": "Open tickets" }
}
```

You need a `template`, a `request`, or both.

## Template

`template` is the markup to show, written as a [Liquid](https://shopify.github.io/liquid/) template. It can read two values: `response`, which is the response of the request, and `options`, which are the values you set in `options`. A JSON response is already parsed, so you can read its fields like `{{ response.total }}`.

If there is no template, the response of the request is shown as it is. A request whose `response_format` is `html` can't have a template, as its HTML is shown as it is.

## Request

`request` is where the data comes from. It needs a `url` that starts with `http://` or `https://`. For your safety, the URL must point to a public address, so addresses on a private network, like `localhost` or `192.168.0.10`, are refused.

By default the request is a `get` that expects JSON. Change `http_method` to use another method, like `post`, and `response_format` to `html` if the service answers with HTML.

Use `params` for the values to send to the URL. They go in the query of the URL for methods that have no body, like `get`, and in the body for the others. The body is JSON, or a form when the `response_format` is `html`.

```json
{
  "request": {
    "url": "https://api.example.com/v1/tickets",
    "params": { "limit": 5, "status": "open" }
  }
}
```

## Options

`options` are values for the template to read as `options`. They let you reuse one template with different values, without changing the markup.

```json
{ "options": { "label": "Open tickets", "color": "#d8576b" } }
```

## Caching

The response is kept for 15 minutes, so the service is not asked on every visit. Change `cache_ttl` to keep it for longer or shorter. It is in seconds, and it can't be less than 300, which is 5 minutes.

## Headers

Many services need a token to answer. Put it in the headers of the request instead of the URL, so it stays secret.

```json
{ "headers": { "Authorization": "Bearer 123456" } }
```

The headers are stored encrypted. When you edit the widget again, their values are masked, and leaving a masked value as it is keeps the secret you set.

## Frame

The markup is shown without the frame around it by default, which suits an embedded page. Set `frameless` to `false` to show it inside the frame of the widget.

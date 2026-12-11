<img width="300" height="240" alt="Wounded Spectre in the Ruined Battlefield" src="https://github.com/user-attachments/assets/b9237351-d43d-4b8a-b5b2-4099ce53403e" />


# Spectre

An extremely fast, Express.js-style web microframework for Crystal. Routes, middleware, route params,
typed JSON bodies, groups, static files, and `(req, res)` handlers, on top of
Crystal's own `HTTP::Server`.

```crystal
require "spectre"

app = Spectre.new
app.use Spectre::Middleware.logger

app.get "/hello/:name" do |req, res|
  res.json({message: "Hello, #{req.params["name"]}!"})
end

app.listen 3000
```

## Install

Add to `shard.yml`:

```yaml
dependencies:
  spectre:
    github: eyszu/spectre
```
install via shards:

```bash
shards install
```

Requires Crystal 1.10 or newer (developed on 1.11.2). No other dependencies.

## For full user guide, see [Docs.md](https://github.com/eyszu/spectre/blob/main/Docs.md)

## Benchmark: vs Other Crystal Framework.
- [benchmark1](https://github.com/eyszu/crystal-web-framework-benchmark)
- [benchmark2](https://github.com/eyszu/crystal-web-framework-benchmark-2)


## Real-world App example
- [Radiance](https://github.com/eyszu/radiance)
- [Omu](https://github.com/eyszu/Omu)
- [Shonin](https://github.com/eyszu/shonin)
- [POSSO-Starter](https://github.com/eyszu/posso-starter)


---

MIT licensed.

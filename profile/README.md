# VenusianPHP

**PHP applications that run on an event loop: native desktop windows, games, hardware and MCP servers, packaged into builds you can ship.**

Venusian is a PHP framework for long-running applications. Instead of answering one request and exiting, a Venusian application is a process: a command you run with `php computer`, a sketch that keeps going frame after frame with `php rocket`, and worker pools that take blocking work off the loop.

It is not a web framework, but it will feel familiar if you know one: a service container, service providers, configuration, a database layer with an ORM, queues, cache and a console, in a Laravel-like syntax.

## Get started

You need PHP 8.4 or newer and Composer.

```shell
composer global require venusian/installer
venusian new example-app
```

The [installation guide](https://venusian.projectsaturnstudios.com/docs/framework/getting-started/installation) takes it from there.

## Repositories

| Repository | What it is |
|---|---|
| [framework](https://github.com/VenusianPHP/framework) | The framework itself: the event loop, container, database, queues and workflows |
| [venusian](https://github.com/VenusianPHP/venusian) | The skeleton a new application starts from |
| [topside](https://github.com/VenusianPHP/topside) | Visual output: windowing, toolkits, drawing, painting, fonts, images, input and media |
| [surface](https://github.com/VenusianPHP/surface) | The display panel framework: native windows, framebuffers, drawing engines and embedded panels |
| [silk](https://github.com/VenusianPHP/silk) | Self-drawn, springy widgets |
| [serve](https://github.com/VenusianPHP/serve) | The web server framework: routing, auth, sessions, validation and views |
| [terran-game-engine](https://github.com/VenusianPHP/terran-game-engine) | A Godot-shaped game engine: scenes, a world, viewports and physics on the loop |
| [installer](https://github.com/VenusianPHP/installer) | The `venusian` command that creates applications |
| [build](https://github.com/VenusianPHP/build) | Bundles an application into something another machine installs |
| [sapi](https://github.com/VenusianPHP/sapi) | The Venusian PHP SAPI |
| [probe](https://github.com/VenusianPHP/probe) | A REPL for Venusian applications |
| [letterhead](https://github.com/VenusianPHP/letterhead) | Bitmap fonts |
| [docs](https://github.com/VenusianPHP/docs) | The documentation's source |

## Where to read next

- [The event loop](https://venusian.projectsaturnstudios.com/docs/framework/architecture-concepts/event-loop), which everything else joins
- [Sketches](https://venusian.projectsaturnstudios.com/docs/framework/the-basics/sketches) and [loop mail](https://venusian.projectsaturnstudios.com/docs/framework/the-basics/loop-mail), the shape of a program that keeps running
- [Deployment](https://venusian.projectsaturnstudios.com/docs/framework/getting-started/deployment), for turning an application into an installable build
- [Serving your application](https://venusian.projectsaturnstudios.com/docs/serve/serving), when it should also answer HTTP
- [Superconductor MCP](https://venusian.projectsaturnstudios.com/docs/superconductor/overview), when an AI client should be able to use it

## Part of VenusianScrapyard

VenusianScrapyard is one PHP ecosystem for building software that isn't a website: desktop applications, games, embedded devices and AI tooling. It is spread over several organizations, each holding one layer.

**Framework**

- [VenusianPHP](https://github.com/VenusianPHP): the framework, its visual output, widget, web server and game engine packages, the installer and build tooling, and the docs ← you are here
- [venusian-voyager](https://github.com/venusian-voyager): the framework's components, one read-only repository each
- [venusian-surface](https://github.com/venusian-surface): the visual output components, one read-only repository each
- [venusian-mariner](https://github.com/venusian-mariner): the web server's components, one read-only repository each
- [jovian-packages](https://github.com/jovian-packages): drivers that plug windowing toolkits, rendering engines, fonts, audio and video into the framework

**Hardware**

- [ScrapyardIO](https://github.com/ScrapyardIO): the GPIO framework: I2C, SPI, UART, digital pins and PWM behind one API
- [general-purpose-io](https://github.com/general-purpose-io): the GPIO framework's components, as `gpio/*` packages
- [microscrap](https://github.com/microscrap): adapters that connect the GPIO framework to real hardware
- [DeptOfScrapyardRobotics](https://github.com/DeptOfScrapyardRobotics): chip drivers for displays, sensors, inputs and LEDs

**AI**

- [superconductor-mcp](https://github.com/superconductor-mcp): Model Context Protocol servers and clients for Venusian applications
- [superconductor-fabricate](https://github.com/superconductor-fabricate): Superconductor's components, one read-only repository each

**Native extensions**

- [php-io-extensions](https://github.com/php-io-extensions): PHP extensions that bind C libraries and kernel interfaces 1:1, usable with or without the framework

**Applications**

- [venusian-scrapyard-presents](https://github.com/venusian-scrapyard-presents): applications built with all of the above: Stargazer, Tetriminos and MCP Inspector

Documentation for all of it is at [venusian.projectsaturnstudios.com/docs](https://venusian.projectsaturnstudios.com/docs).

# 🐧 Penguin Proxy Client

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Version](https://img.shields.io/badge/version-0.0.1-blue.svg)](https://github.com/Prshhnt/Penguin-Proxy-Client)

**Penguin Proxy Client** exposes your localhost to the world for easy testing and sharing! No need to mess with DNS or deploy just to have others test out your changes.

Great for working with browser testing tools, external API callback services, or testing webhooks that require a public URL.

> **Note:** This project is a customized fork of [localtunnel/localtunnel](https://github.com/localtunnel/localtunnel) by Roman Shtylman, enhanced with full Windows compatibility and modern tooling.

### Why "Penguin Proxy"?

Because penguins are excellent at creating pathways through ice (tunnels), and this tool acts as a reverse proxy that tunnels traffic from the internet to your localhost. Plus, penguins are reliable, community-oriented, and work great in cold environments—just like this reverse proxy server! 🐧

## ✨ Features

- 🪟 **Windows-First Design** - Fully compatible with Windows, macOS, and Linux
- 🚀 **Easy Setup** - Get started in seconds with npx
- 🔌 **Multiple Commands** - Use `pp` or `penguin-proxy` command
- 🔧 **Custom Server Support** - Connect to your own [Penguin Proxy Server](https://github.com/Prshhnt/Penguin-Proxy-Server)
- 📦 **NPM & Programmatic API** - Use as CLI or integrate into your projects
- 🔄 **Auto-Reconnect** - Smart detection and reconnection on local server restarts

## 🚀 Quick Start

```bash
npx penguin-proxy-client --port 8000
```

Or use with your custom server:

```bash
npx penguin-proxy-client --port 8000 --host http://localhost:3000
```

## 📦 Installation

### Globally (Recommended)

```bash
npm install -g penguin-proxy-client
```

### As a dependency in your project

```bash
npm install penguin-proxy-client
# or
yarn add penguin-proxy-client
```

## 💻 CLI Usage

When installed globally, use the `pp` or `penguin-proxy` command to start the tunnel.

```bash
pp --port 8000
# or
penguin-proxy --port 8000
```

That's it! It will connect to the tunnel server, set up the tunnel, and tell you what URL to use for your testing. This URL will remain active for the duration of your session.

You can restart your local server all you want, the client is smart enough to detect this and reconnect once it is back.

### Connect to Custom Server

To use your own [Penguin Proxy Server](https://github.com/Prshhnt/Penguin-Proxy-Server):

```bash
pp --port 8000 --host http://localhost:3000
```

### 🔧 Command Line Arguments

Below are the most common arguments. See `pp --help` for all options.

| Argument | Alias | Description | Default |
|----------|-------|-------------|---------|  
| `--port` | `-p` | Internal HTTP server port | Required |
| `--host` | `-h` | Upstream server providing forwarding | `http://localhost:3000` |
| `--subdomain` | `-s` | Request a specific subdomain | Random |
| `--local-host` | `-l` | Tunnel traffic to this host instead of localhost | `localhost` |
| `--local-https` | | Enable tunneling to local HTTPS server | `false` |
| `--open` | `-o` | Open tunnel URL in browser | `false` |
| `--print-requests` | | Print basic request info | `false` |

### Environment Variables

You may also specify arguments via environment variables:

```bash
# Windows (PowerShell)
$env:PORT=3000; pp

# Linux/Mac
PORT=3000 pp
```

## 📚 API

The Penguin Proxy client is also usable through an API (for test integration, automation, etc)

### penguinProxy(port [,options][,callback])

Creates a new tunnel to the specified local `port`. Will return a Promise that resolves once you have been assigned a public tunnel URL. `options` can be used to request a specific `subdomain` or `host`. A `callback` function can be passed, in which case it won't return a Promise.

```js
const penguinProxy = require('penguin-proxy-client');

(async () => {
  const tunnel = await penguinProxy({ 
    port: 3000,
    host: 'http://localhost:3000' // Your Penguin Proxy Server
  });

  // the assigned public url for your tunnel
  // i.e. http://brave-panda-42.localhost:3000
  console.log(tunnel.url);

  tunnel.on('close', () => {
    // tunnels are closed
  });
})();
```

#### 🔧 Options

- `port` (number) [required] The local port number to expose through the tunnel.
- `subdomain` (string) Request a specific subdomain on the proxy server. **Note:** You may not receive this name depending on availability.
- `host` (string) URL for the upstream proxy server. Defaults to `http://localhost:3000`. **Use your Penguin Proxy Server URL here!**
- `local_host` (string) Proxy to this hostname instead of `localhost`. This will also cause the `Host` header to be re-written to this value in proxied requests.
- `local_https` (boolean) Enable tunneling to local HTTPS server.
- `local_cert` (string) Path to certificate PEM file for local HTTPS server.
- `local_key` (string) Path to certificate key file for local HTTPS server.
- `local_ca` (string) Path to certificate authority file for self-signed certificates.
- `allow_invalid_cert` (boolean) Disable certificate checks for your local HTTPS server (ignore cert/key/ca options).

Refer to [tls.createSecureContext](https://nodejs.org/api/tls.html#tls_tls_createsecurecontext_options) for details on the certificate options.

### 📡 Tunnel Events & Methods

The `tunnel` instance returned emits the following events:

| Event | Args | Description |
| ------- | ---- | ------------------------------------------------------------------------------------ |
| request | info | Fires when a request is processed by the tunnel, contains _method_ and _path_ fields |
| error   | err  | Fires when an error happens on the tunnel |
| close   |      | Fires when the tunnel has closed |

**Methods:**

| Method | Args | Description |
| ------ | ---- | ---------------- |
| close  |      | Close the tunnel |

## 🪟 Windows Compatibility

Penguin Proxy Client is fully compatible with Windows:
- ✅ Works with Windows PowerShell and Command Prompt
- ✅ Compatible with WSL2
- ✅ Environment variables work in PowerShell
- ✅ No special configuration needed

## 🤝 Use with Penguin Proxy Server

This client works seamlessly with [Penguin Proxy Server](https://github.com/Prshhnt/Penguin-Proxy-Server):

```bash
# Start your Penguin Proxy Server
cd penguin-proxy-server
npm start -- --port 3000

# Connect your client to it
pp --port 8000 --host http://localhost:3000
```

## 🌐 Other Clients

Clients in other languages (compatible with localtunnel protocol):

- **Go:** [gotunnelme](https://github.com/NoahShen/gotunnelme), [go-localtunnel](https://github.com/localtunnel/go-localtunnel)
- **C#/.NET:** [localtunnel-client](https://github.com/angelobreuer/localtunnel.net)
- **Rust:** [rlt](https://github.com/kaichaosun/rlt)

## 📄 License

MIT

## �️ Roadmap

Upcoming features planned for Penguin Proxy Client:

### 🚀 Planned Features

- [ ] **Connection Pooling** - Maintain multiple tunnel connections for better reliability
- [ ] **Auto-Retry Logic** - Smarter reconnection strategies with exponential backoff
- [ ] **Local Configuration File** - Save preferred settings in `.penguinrc` file
- [ ] **Multiple Tunnels** - Run multiple tunnels simultaneously from one client
- [ ] **Traffic Inspection** - Built-in request/response logging and debugging
- [ ] **Bandwidth Monitoring** - Real-time bandwidth usage statistics
- [ ] **Custom Subdomain Persistence** - Remember and reuse favorite subdomains
- [ ] **Tunnel Health Checks** - Automatic connection quality monitoring
- [ ] **CLI Improvements** - Interactive mode, better error messages, colored output
- [ ] **Desktop Notification** - System notifications for tunnel events
- [ ] **SSH Tunnel Support** - Tunnel through SSH for added security
- [ ] **HTTP/2 Support** - Enhanced performance with HTTP/2 protocol

### 📋 Future Considerations

- GUI application for non-technical users
- Browser extension for one-click tunneling
- Mobile companion app
- Integration with popular development frameworks
- Docker container support

Contributions and feature requests are welcome! Open an issue to discuss new features.

## �🐧 Author

**Prshhnt**
- GitHub: [@Prshhnt](https://github.com/Prshhnt)
- Client Repo: [Penguin-Proxy-Client](https://github.com/Prshhnt/Penguin-Proxy-Client)
- Server Repo: [Penguin-Proxy-Server](https://github.com/Prshhnt/Penguin-Proxy-Server)

## 💬 Support

If you encounter any issues or have questions:
- Open an issue on [GitHub Issues](https://github.com/Prshhnt/Penguin-Proxy-Client/issues)
- Check the [Server repository](https://github.com/Prshhnt/Penguin-Proxy-Server) for server-side issues

---

**Made with 🐧 by Prshhnt**

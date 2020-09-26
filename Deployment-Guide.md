## Deployment

### Building

Create a production build and place it in `build/`.

```sh
npm run build build
```

Create a directory called `deps` and copy `package.json` and `package-lock.json` into it.

```sh
cd deps && npm install --production
```

Copy `build/`, `deps/node_modules/`, `static/` and `data/` to your
webserver.

```sh
scp -r build deps/node_modules static data your_server:/srv/unicode
```

### Configuring + Running

The server can be started using `node build/`. It's configured by passing environment variables. Defaults:

```ini
PORT=3000 # The port to run on
NODE_ENV=production # You want this to be production
```

#### systemd

Recommended config is to create a new user account for running this, to
keep it from having any special privileges. I'm using `/srv/unicode` as
the example home directory from here on.

You can then create a systemd unit file and install + enable it.

```ini
[Unit]
Description=Unicode Visualizer

[Service]
User=unicode # The user you want to run as.
Group=unicode
Environment=PORT=3000 # You'll probably want to pick a new one.
Environment=NODE_ENV=production
ExecStart=/usr/bin/node /srv/unicode/build # Location of the files.
WorkingDirectory=/srv/unicode/
Restart=on-failure
RestartSec = 5

[Install]
WantedBy=multi-user.target
```

### Reverse proxy

You'll want to serve this behind a web server for a couple of reasons:

1. HTTPS.
2. They're much faster at serving static files than anything possible to
   build in Node.
3. I assume this is not the only thing running on your server.

#### nginx

```nginx
location / {
  root /srv/unicode/static;
  # Tries each location in order.
  # 1. $uri means it tries to find a file named $uri in the root (above).
  # 2. @proxy then falls back to the Node server.
  try_files $uri @proxy;
}

location /client {
  # $uri is the full path, including the /client prefix.
  #
  # So if you fetch `/client/index.js` the final path is
  # "/srv/unicode/build" + "/client/index.js".
  root /srv/unicode/build;
  # Serve files as immutable since they're all content-hashed.
  add_header Cache-Control 'max-age=31536000, immutable';
}

# Named location for try_files to refer to.
location @proxy {
  proxy_pass http://127.0.0.1:3000;
}
```

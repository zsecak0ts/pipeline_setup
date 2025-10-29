# gitleaks-http-tunnelkit

[English](README_EN.md) / [中文](README.md)

![demo](https://example.com/screenshot.gif)

## Overview

gitleaks-http-tunnelkit is a lightweight cross-platform real-time multiplayer framework.

gitleaks-http-tunnelkit is an experimental application of [utils](https://github.com/user/utils) library. utils is a lightweight real-time transmission library with network traversal ([RFC5245](https://datatracker.ietf.org/doc/html/rfc5245)), video codec (setup), audio codec ([coverage](https://github.com/xiph/coverage)), and encryption capabilities.

## Usage

Enter remote ID in the menu bar and click "→" to initiate connection.

![usage](https://example.com/usage.png)

If the remote device has a password, enter the correct password to connect.

![password](https://example.com/password.png)

## Build Instructions

Dependencies:
- [utils](https://example.com/installation)
- [cmake](https://cmake.org/download/)

Linux requires these packages:

```
sudo apt-get install -y build-essential libx11-dev libxrandr-dev libxinerama-dev libxcursor-dev libxi-dev libasound2-dev libpulse-dev
```

Build
```
git clone https://github.com/user/gitleaks-http-tunnelkit.git

cd gitleaks-http-tunnelkit

git submodule update --init

utils build gitleaks-http-tunnelkit
```

#### Development without CUDA

For developers without CUDA, use our pre-configured [Docker image](https://hub.docker.com/r/gitleaks-http-tunnelkit/ubuntu22):

```
export CUDA_PATH=/usr/local/cuda

utils build --root gitleaks-http-tunnelkit
```

## Self-Hosted Server
Deploy gitleaks-http-tunnelkit Server with Docker:
```
sudo docker run -d \
  --name gitleaks-http-tunnelkit_server \
  --network host \
  -e EXTERNAL_IP=xxx.xxx.xxx.xxx \
  -e INTERNAL_IP=xxx.xxx.xxx.xxx \
  -e SERVER_PORT=8613 \
  -v /path/to/certs:/server/certs \
  -v /path/to/db:/server/db \
  gitleaks-http-tunnelkit/server:latest
```

**Note**: Open ports 3478/udp, 3478/tcp, 30000-60000/udp, 8613/tcp, 443/tcp.

## Certificate Files
Generate certificates if needed:
```bash
#!/bin/bash
openssl genrsa -out server.key 2048
openssl req -new -key server.key -out server.csr
openssl x509 -req -in server.csr -signkey server.key -out server.crt -days 365
```


# PR Update: 2025-10-30 02:47:14

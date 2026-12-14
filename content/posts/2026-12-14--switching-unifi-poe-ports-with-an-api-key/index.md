---
title: "Switching a UniFi PoE Port Off and On With an API Key"
datePublished: "2026-12-14T18:40:00.000Z"
template: "post"
draft: false
slug: "/posts/switching-unifi-poe-ports-with-an-api-key"
category: "infrastructure"
tags:
  - homelab
  - unifi
  - raspberry-pi
  - kubernetes
description: "A small homelab experiment: switching a UniFi PoE port off and on with an API key, and the precautions that matter."
---

One of the nice things about a Raspberry Pi cluster powered over Ethernet is that network and power share a cable. One of the less nice things is that there is no public API for switching off POE on a UniFi switch.

I wanted to shut down one of my k3s workers by switching its PoE port off, and bring it back again.

My setup is a **USW Pro Max 16 PoE** running under **UniFi Network 11.1.61**.

---

## The API Surprise

The published Network API documents a PoE power-cycle action, but not a way to leave a port off. For that, I used an **undocumented** device-configuration endpoint.

The pleasant surprise: a Network API key worked for both reading the switch and updating its port configuration. No MFA-backed login session or CSRF token was needed in this experiment. That is convenient, but also makes the key a powerful credential: keep it private, use the minimum permissions available, and don't put it in shell history or a script.

The requests go to the local controller over HTTPS with an `X-API-Key` header. Verify the controller's certificate and hostname.

## Finding the Port

First, read the specific switch:

```http
GET /proxy/network/api/s/default/stat/device/<switch-mac>
X-API-Key: <api-key>
```

In the response, `_id` identifies the device for the configuration request. The `port_overrides` array contains the configured overrides, while `port_table` reports port status. I checked that both identified the expected port and that its existing PoE mode was `auto`.

The MAC and port reported by UniFi are useful checks to power off the correct device.

## Off, Then On

The update uses the device `_id` from the read:

```http
PUT /proxy/network/api/s/default/rest/device/<device-id>
X-API-Key: <api-key>
Content-Type: application/json
```

The body contains `port_overrides`: **the complete existing array**, with only the target entry's `poe_mode` changed. For the port in my experiment, that meant changing `auto` to `off`, then back to `auto` to restore it.

Don't send just the one port entry: the undocumented API replaces the override list. Preserve every other entry and field, re-read immediately before writing, and stop if the configuration changed. Even then, there is a race between the final read and the write. A concurrent change can be lost, so exclusive switch access matters.

I checked the switch record after each request. UniFi reported `off`, then `auto`; the worker returned over SSH with the expected identity and its k3s agent active. Kubernetes subsequently reported it Ready. The configuration endpoint returned 404 for a GET, even though its PUT worked; use the status endpoint above to read the switch.

Use at you own risk - it's not part of the official API.

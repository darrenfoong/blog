+++
date = '2026-12-20T14:04:43+09:00'
title = 'Moving Caddy from Docker to NixOS'
+++

I mentioned in a [previous post]({{< relref "bedrock" >}}) that I had
set up an EC2 instance on AWS running NixOS. At the time, my aim was
simply to get Open WebUI running in Docker. The main change I needed
to make to `/etc/nixos/configuration.nix` was:

```nix
  virtualisation.docker = {
    enable = true;
  };
```

This alone was impressive. Installing Docker on Linux is not difficult,
but there are always extra steps to allow a non-root user to run Docker
without having to use `sudo` (modulo security concerns).

I recently attended a [Nix meetup](https://events.nixseoul.club/W3WF4g1T9YK2jbJ9wolaj)
where someone asked, _"Why use Docker when you can use Nix?"_ That
inspired me to migrate my current deployment to NixOS-managed services
and to learn more about Nix.

My existing `docker-compose.yml` contained `open-webui` and `caddy`, and
the latter was the one getting nixed (hur hur). I gave the `Caddyfile`
to an LLM, which suggested adding the following to `/etc/nixos/configuration.nix`:

```nix
  services.caddy = {
    enable = true;

    virtualHosts = {
      "<hostname>".extraConfig = ''
        reverse_proxy 127.0.0.1:8080
      '';
    };
  };

  networking.firewall.allowedTCPPorts = [ <existing-ports> 80 443 ];
```

That was it. I could have used `configFile = <some-directory>/Caddyfile;`,
but the `Caddyfile` used `open-webui` (the Compose service name)
instead of `127.0.0.1`. Since the file was short, I chose to adapt it
and embed it directly in the NixOS configuration.

I tested the configuration with a dry run:

```bash
sudo nixos-rebuild dry-build
```

Then I applied it:

```bash
sudo nixos-rebuild switch
```

Everything worked! My goal next week is to migrate the Open WebUI
deployment. A [Nix package](https://search.nixos.org/packages?channel=26.11&query=open-webui)
is available, but I am considering using `virtualisation.oci-containers`
in the configuration because the packaged version may lag behind the
upstream release.

## DNS Configuration

The DNS server used is [Bind9](https://bind9.readthedocs.io/en/stable/), below are the domain records in use:

- `app.home.lab` points to the kubernetes gateway (load balancer)
- `*.app.home.lab` serves as subdomains for various docker services, such as `gitea.app.home.lab`, `minio.app.home.lab`, etc.
- `rpi.home.lab` points to the raspberry pi

The corresponding [zone file](https://bind9.readthedocs.io/en/v9.18.31/chapter3.html) is as follows:

```
$TTL 2d
$ORIGIN home.lab.

@         IN      SOA   ns.home.lab. admin.home.lab. (
                          ; serial     refresh retry expire minimum
                            2024082500 12h     15m   3w     2h
                        )
          IN      NS    ns.home.lab.
ns        IN      A     1.2.3.4

app       IN      A     1.2.3.4
*.app     IN      A     1.2.3.4

rpi       IN      A     5.6.7.8
```

The [NixOS configuration](https://github.com/NixOS/nixpkgs/blob/nixos-unstable/nixos/modules/services/networking/bind.nix):

```nix
{
  services.bind = {
    enable = true;
    forwarders = [
      "1.1.1.1" # cloudflare
      "8.8.8.8" # google
    ];
    zones = {
      "home.lab" = {
        master = true;
        file = "path/to/home.lab.zone;
      };
    };
  };
}
```

## Firewall Configuration

To make local services accessible from minikube, configure the firewall as follows:

```nix
{
  networking.firewall = {
    enable = true;
    allowedTCPPorts = [ 80 443 ];
  };
}
```

## Self-Signed Certificate

Install [mkcert](https://github.com/FiloSottile/mkcert) to create local CA and SSL certificates

```bash
mkcert -install # creates rootCA-key.pem and rootCA.pem in ~/.local/share/mkcert

cd certs
mkcert -cert-file cert.pem -key-file key.pem home.lab '*.home.lab' '*.app.home.lab' localhost 127.0.0.1
```

Add the generated root CA (`~/.local/share/mkcert/rootCA.pem`) to system's trust certificates

```nix
{
  security.pki.certificates = [
    ''
      -----BEGIN CERTIFICATE-----
      ...
      -----END CERTIFICATE-----
    ''
  ];

  # or

  security.pki.certificateFiles = [
    ./path/to/certificate
  ];
}
```

> [!NOTE]
> For Firefox, the root CA must be manually imported, go to:
> `about:preferences#privacy` -> `View Certificates` -> `Authorities` -> `Import...`

Next, setup [Gitea](Gitea-Setup)
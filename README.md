# traefik

Docker compose file to run Traefik secure using user and password for your domain.

Copy `.env.example` into `.env`.

## How to generate a password

```bash
sudo apt-get install apache2-utils
echo $(htpasswd -nbB admin "PASSWORD") | sed -e s/\\$/\\$\\$/g
```

## How to run

```bash
docker compose up
```

or

```bash
docker compose up -d
```



# Runbook

## Deploy
```bash
cd ~/homelab
docker compose up -d
```

## Check status
```bash
docker compose ps
docker compose logs -f pihole
```

## Restart Pi-hole
```bash
docker compose restart pihole
```

## Stop all services
```bash
docker compose down
```

## Rollback (revert to previous image)
```bash
docker compose down
docker pull pihole/pihole:previous_tag
# update image tag in docker-compose.yml
docker compose up -d
```

## Access Web UI
http://192.168.1.102/admin

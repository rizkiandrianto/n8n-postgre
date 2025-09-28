Migrating to Another Instance

1. Copy your docker-compose.yml + .env.

2. Backup volumes:

	sudo tar czf docker-volumes-backup.tgz /var/lib/docker/volumes


3. On the new server, install Docker + Compose, copy files, restore volumes, then:

	docker compose up -d

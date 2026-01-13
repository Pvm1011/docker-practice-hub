Docker Volumes (10 Questions)
1. Create a named volume mydata and use it in a container running MySQL.

2. List all volumes and inspect the details of mydata.

3. Run an Nginx container that serves files stored in a Docker volume nginxdata.

4. Check if a volume is being used by any container.

5. Remove an unused volume safely without affecting running containers.

6. Share the same volume between two containers for data persistence.

7. Backup a volume mydata into a .tar file using a temporary container.

tar cvf /backup/mydata.tar /data.
8. Restore the .tar backup into a new volume newdata.

9. Run a PostgreSQL container with data stored in a volume. Stop and remove the
container, then start a new one with the same volume to check persistence.

10. Inspect the host system path of a named volume and verify where Docker actually
stores data.

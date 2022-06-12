# General info
* If there are multiple developers, it is recommended to have one developer do the migration. 

# On docker-compose.yml
* Add the following text:
projectname.db:
    restart: on-failure
    image: *docker db image from docker hub*
    container_name: "projectname.db"
    environment:
*insert db name, username, password*
    volumes:
    - projectname-db/var/postgresql/data
    ports:
    - 

volumes:
    projectname-db:

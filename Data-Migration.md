# General info
* If there are multiple developers, it is recommended to have one developer do the migration. 

# On docker-compose.yml
* Add the following text:
  projectname.db:
    restart: on-failure
    image: "*docker db image from docker hub*"
    container_name: "projectname.db"
    environment: (might be depended on the docker image, this is for postgres)
    - *insert db name* 
    - *username* 
    - *password*
    volumes:
    - projectname-db:/var/lib/postgresql/data **for postgres**
    ports:
    - "XXXXX:5432"

volumes:
    projectname-db:

* Add the following lines at the end of projectname.api section.
    depends_on:
        - projectname.db



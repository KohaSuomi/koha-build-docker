# Koha Build Docker

This repository provides Docker configurations and scripts to build Koha-Suomi version of Koha, the open-source integrated library system, in a containerized environment.

## Getting Started

1. **Clone the repository:**

    ```
    git clone https://github.com/KohaSuomi/koha-build-docker.git
    cd koha-build-docker
    ```

2. **Build and run desired version**

    ```
    docker-compose build build-24.05
    ```

    ```
    docker-compose run --rm build-24.05
    ```

## Configuration

- Add /etc/environment variables or .env file. The system variables are used over .env
  * KOHA_AUTO_FETCH (default 0)
  * USER_ID (default 1000)
  * GROUP_ID (default 1000)
  * KOHA_BUILD_SCHEMAS (default 0)
  * KOHA_DB_24xx
  * KOHA_DB_25xx

- Schema build needs MariaDB bind-address to be commented and grant privileges for container
 - sudo vim /etc/mysql/mariadb.conf.d/50-server.cnf
 - GRANT ALL PRIVILEGES ON <db>.* TO 'youruser'@'host.docker.internal' IDENTIFIED BY 'yourpass';
 FLUSH PRIVILEGES;


## Prepare for upgrade

- Getting 'ksdev' branches from source repo and comparing the commits to target repo

    ```
    ./prepare-upgrade --source-repo-dir /path/to/source --target-repo-dir /path/to/target
    ```


## Contributing

Contributions are welcome! Please open issues or submit pull requests.

## License

This project is licensed under the MIT License.
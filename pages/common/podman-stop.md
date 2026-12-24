# podman stop

> Stop one or more running containers.
> More information: <https://docs.podman.io/en/latest/markdown/podman-stop.1.html>.

- Stop one or more containers:

`podman stop {{container_name1 container_name2 ...}}`

- Stop a container, waiting a specific number of seconds before forcibly killing it:

`podman stop {{[-t|--time]}} {{seconds}} {{container_name}}`

- Stop all running containers:

`podman stop {{[-a|--all]}}`

- Stop the latest created container:

`podman stop {{[-l|--latest]}}`

- Stop all containers with a specific label:

`podman stop {{[-f|--filter]}} "label={{key}}={{value}}"`

- Stop a container using the ID stored in a file:

`podman stop --cidfile {{path/to/file}}`

- Stop containers without failing if they do not exist:

`podman stop {{[-i|--ignore]}} {{container_name1 container_name2 ...}}`

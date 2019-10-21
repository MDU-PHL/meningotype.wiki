Any changes to meningotype code base should be pushed to the `MDU-PHL/meningotype` repo with a tag indicating versioning.

# Update container

If updates are made to underlying databases or code base of `meningotype` a user with sudo rights (Anders Gonçalves daSilva or Torsten Seemann) can re-build the singularity container:

1. Update singularity recipe

Navigate to `meningotype` directory and edit the `config.toml` with appropriate variables.

```
invoke update-singularity
```
This will update the Singularity recipe with build and version numbers.

2. Build the new container

While still in the `meningotype` directory

```
invoke build-container
```

This will re-build the container, move the previous container to the archive directory and replace it with the new container.
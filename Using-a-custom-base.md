`easy_sast` supports building a docker image image that has a custom base, such as a company standard base image for containers.  In order to override the base image of the `Final` stage, run the following, replacing `custom-base` and `3.2.1` with the image and tag you'd like respectively:
```bash
make build FROM_IMAGE=custom-base FROM_IMAGE_TAG=3.2.1
```
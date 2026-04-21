> **Notice:** This is a modified version of [MinIO Design System](https://github.com/minio/mds),
> customized for use by Focusnet Cloud Services. The original repository has been
> deleted by its maintainers. This copy is published in compliance with the
> [GNU AGPLv3](LICENSE) license under which the original code was released.

# MinIO Design System

The MinIO Design System is a design specification for all UI elements used in MinIO products.

## How to test

You can test this package using the embedded storybook. Please follow these steps:

1. Do `yarn install` in the root folder of mds
2. Start Story book by running `yarn storybook`
3. Open any browser and go to `http://localhost:6006`

## Build distribution files

To create distribution files you can run `yarn build` or `make build` in source folder. This will create the required dist folders.

This process is required everytime a new component is created and ready to be distributed

## License

MinIO Design System source is licensed under the GNU AGPLv3 license that can be found in the [LICENSE](https://github.com/minio/mds/blob/master/LICENSE) file.

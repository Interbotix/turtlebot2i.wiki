## FAQ:

## Troubleshooting:

### Error: python cannot import structs error
see https://github.com/ros-planning/moveit/issues/86

	I still have this issue, with ros-kinetic-moveit installed and fully updated Ubuntu 16.04 system.
	It is fixed by doing the following:

	pip install --user pyassimp

	It requires pyassimp 3.3, installed by default is 3.2.
# Getting Started

## Clone repository

```
git clone https://github.com/pantavisor/meta-pantavisor
cd meta-pantavisor
```

## Select Build Config

```
kas menu
```

<img width="559" alt="image" src="https://github.com/pantavisor/meta-pantavisor/assets/2370210/5d5a49de-6796-4169-b6a8-ea5bba0684ad">

1. Select 'singleconfig'
1. Select 'kirkstone'
1. Select 'pantavisor-remix'
1. Select a Machine filter for your board (e.g. sunxi for allwinner boards)
1. Select machine (e.g. sunxi orange pi r1)
1. Save & Exit

This will save your selection in a file called .config.yaml and will start the build.

## Add Containers to the pantavisor-remix

To add or change the containers that get added to the pantavisor-remix you would go
to the 'containers->' subsection in the `kas menu`

<img width="684" alt="image" src="https://github.com/pantavisor/meta-pantavisor/assets/2370210/04b11697-3fa2-481e-823b-c5940fb989d6">

Here you can choose which containers you want to add.

The first choice you have to make is if you want to make a 'root container' out of a yocto
image target. The default is to use the 'core-image-minimal' target of poky to produce a container
for you that gets automatically added to the remix.

If you have your own yocto image and want to transition to using pantavisor its often a good idea
to use your image target here.

Its also possible to build a pantavisor-remix without baking the yocto userspace into a container.
Simply unselect the `Make root container` option and select from the list of the other containers instead.

If you choose that route its usually advisable to select a container that offers networking.

We recommend to use the `pvwificonnect` container as a starting point for that.

Having the `pvr-sdk` container installed is also a good choice as it gives you some
on device developer convenience and the PVTX UI webserver.

## Build

To build you would again use kas

```
kas build
```

## Update to latest

To update the locally checked out meta layers you can use kas

```
kas checkout --update
```

Once finished your image will be in build/ directory.

Next follow the [Install Image Instructions](InstallImage) instructions.




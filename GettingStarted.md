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
1. Select the containers to add to the 'pantavisor-remix' image (keep the default: pvr-sdk)
1. Save & Exit

This will save your selection in a file called .config.yaml and will start the build.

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




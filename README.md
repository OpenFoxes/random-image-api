<h1 align="center">Random Image API</h1>

## What is this?
This repository contains a simple FastAPI server that selects a random image from a list of images.
The list can be configured with additional customizations.
It can, for example, select seasonal images in a dedicated time period.

Please mind, that the project was written quick and dirty.
It is not tested very well at the moment and may contain bugs.

## Why?
To explain when you could use this repo, I will explain the project, that I needed it for:

I have a private project, that includes cute images, that refresh regularly.
On these refreshed, I want to get random new images to make it more appealing and interesting.
I also need special seasonal images.
More on this project can be read [here](docs/full-project-description.md).

## Run
To run the project, install the following dependencies:
- fastapi
- uvicorn

Then run:
```shell
uvicorn main:app --reload
```

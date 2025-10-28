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

## Configuration
The `sources/configuration.json` file contains the configuration, on which an image is chosen.

### Endpoints
You can configure multiple endpoints that can be accessed in order to retrieve an image.

```json
{
  "endpoints": [
    {
      "name": "dog",
      "images": [
        {
          "file_name": "dog.png"
        }
      ]
    }
  ]
}
```

The example creates an endpoint `dog`.
On the call `http://localhost:8000/endpoints/dog` the image `sources/dog.png` is delivered directly over the http protocol.

Simultaneously you can define all the other endpoints you need under the endpoints array.

### Images
You can define any number of images, of which a random one is chosen on each call of the endpoint.

```json
{
  "endpoints": [
    {
      "name": "dog",
      "images": [
        {
          "file_name": "labrador.png"
        },
        {
          "file_name": "golden.png"
        },
        {
          "file_name": "corgi.png"
        },
        {
          "file_name": "cavalier.png"
        }
      ]
    }
  ]
}
```

### Filters
You can add additional rules to filter the returned images.
Currently, the filters outweigh each other.
If an image has `dateRange` defined and now is within that range,
all images with `timeRange` are ignored, even when now is in that range.

#### Rule weights
The configuration has differently weighted rules.
For example is the setting `This image should be shown on March 2nd 2026` more important than
`That image should be shown every march`.

The order of the rules is:
1. `important: first`
2. Specific Date and Time Range
3. Specific Date Range
4. Date and Time Range
5. Date Range
6. Time Range
7. Everything else

#### Importance
If you want to define that this rule is more important though, you can use the `importance: first` flag.

```json
{
  "endpoints": [
    {
      "name": "dog",
      "images": [
        {
          "file_name": "labrador.png",
          "dateRange": {
            "from": "02.03.2026",
            "to": "02.03.2026"
          }
        },
        {
          "file_name": "golden.png",
          "importance": "first",
          "annualDateRange": {
            "from": "01.03.",
            "to": "31.03."
          }
        }
      ]
    }
  ]
}
```

In the example `golden.png` would always be returned, although `labrador.png` has the more specific dateRange.

WARNING: THIS FEATURE IS NOT FULLY IMPLEMENTED YET.
IMAGES WITH THE FLAG `importance: first` IGNORE ALL OTHER RULES!
In the example, `golden.png` would always be returned, not only in march.

#### Date Range
You can define a specific range of dates, in which those images should be returned.

```json
{
  "endpoints": [
    {
      "name": "dog",
      "images": [
        {
          "file_name": "labrador.png",
          "dateRange": {
            "from": "02.03.2026",
            "to": "05.03.2026"
          }
        },
        {
          "file_name": "golden.png"
        }
      ]
    }
  ]
}
```

In the example from March 2nd 2026 to March 5th 2026, `labrador.png` would always be returned.
On any other date, `golden.png` would always be returned.

#### Annual Date Range
You can define a recurring range of dates within the year, in which those images should be returned.

```json
{
  "endpoints": [
    {
      "name": "dog",
      "images": [
        {
          "file_name": "labrador.png",
          "dateRange": {
            "from": "02.03.",
            "to": "05.03."
          }
        },
        {
          "file_name": "golden.png"
        }
      ]
    }
  ]
}
```

In the example every year from March 2nd to March 5th, `labrador.png` would always be returned.
On any other date of the year, `golden.png` would always be returned.

#### Time Ranges
You can always add a time range to the images.
It defines, at what time of day the image should be shown.
Note, that it is also a filter, meaning that all images
without a time range won't be shown, if any time range is active.

The time is currently only defined by the hour.

```json
{
  "endpoints": [
    {
      "name": "dog",
      "images": [
        {
          "file_name": "labrador.png",
          "dateRange": {
            "from": "02.03.",
            "to": "05.03."
          },
          "timeRange": {
            "from": "4",
            "to": "10"
          }
        },
        {
          "file_name": "golden.png",
          "timeRange": {
            "from": "8",
            "to": "14"
          }
        }
      ]
    }
  ]
}
```

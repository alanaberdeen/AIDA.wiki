# Run AIDA Locally
This code comes pre-built AIDA application and a skeleton nodeJS backend to run AIDA locally.

## Requirements 
The only requirement is nodeJS (> v8.0) and npm, download both from the [nodeJS website](https://nodejs.org/en/).

### Ubuntu

You can install `node.js` and `npm` using snap, 

```
sudo snap install node --classic --channel=12
```

where `channel` is the major version

## Getting Started 
A built and built version of the local application is included with the source code in the /dist directory. To begin using AIDA locally:

1. Clone the repository
2. cd to `/dist`
3. Install dependencies via `npm install`
4. Add the images you want to annotate to the `/dist/data/images` directory.
5. Run the nodeJS local application via `node aidaLocal.js`
6. Navigate to the localhost webserver specified in the console
7. Annotations are read from and written to `/dist/data/annotations`

## Adding Your Own Images  
When the local application runs, it will check the `/dist/data/images` directory for any images. Appropriate image files are saved to a list and written to `/dist/data/images.json`.

### Using ndpi images
You need to conver the images to .dzi format. For that, you need [vips](https://github.com/libvips/libvips). E.g., in Ubuntu,

```
sudo apt install libvips-tools
```

Then, you can convert a file with

```
vips dzsave file.ndpi ~/Software/AIDA/dist/data/images/file
```

This will create file `~/Software/AIDA/dist/data/images/file.dzi` and directory `~/Software/AIDA/dist/data/images/file_files`.

### Using DeepZoom Images 
To serve DeepZoom images locally, copy both the `foo.dzi` file and `foo_files` directory to `/dist/data/images`.

## Using Your Own Annotation Data 
When opening an image (`foo.dzi`) in AIDA, the application searches `/dist/data/annotation` for the associated annotation data, `foo.json`. The image and annotation data are assumed to have the same file name.

If the data is in the [expected format](https://github.com/alanaberdeen/AIDA/wiki/Annotation-Schema) it will be read and displayed over the image. 

Saving annotations inside AIDA **will overwrite this file**. 


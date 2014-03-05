### Get your own copy of finda
![Fork via Github](wiki/../readme_img/fork.png)

### Add your data

Finda can only read data formatted as [geojson](http://geojson.org/geojson-spec.html). If your data is on some other format (excel file, csv) you will need to convert it before using Finda.

To edit the data in Finda open the data.geojson file.

![Open the data file](wiki/../readme_img/open_data_file.png)

The geojson specification requires that objcts be stored in a FeatureCollection. An empty FeatureCollection looks like this:

    {
      "type": "FeatureCollection",
      "features": []
    }

Paste.

![Replace the data with your own](wiki/../readme_img/replace_data.png)

Inside the brackets add your own list of datapoints. Datapoints in geojson should look like this:

    {
      "type": "Feature",
      "geometry": {
        "type": "Point",
        "coordinates": [-72.6411923, 42.3250492]
      },
      "properties": {
        "property1": ["apples", "oranges"],
        "property2": "no dogs allowed",
        "property3": 14
      }
    }

![Replace the data with your own 2](wiki/../readme_img/paste_data.png)

Commit your changes!

![Save your changes](wiki/../readme_img/commit.png)

### Serve it

If you've forked the project on github then the hosting is already taken care of using github's [gh-pages](http://pages.github.com/#vanilla-step-1).

Navigate to http://your-github-username.github.io/finda to view your new website.

### Configure It

To configure the elements on the page edit the [Configuration](wiki/Configuration).
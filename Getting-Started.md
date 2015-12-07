## Get your own copy of finda
![Fork via Github](wiki/../readme_img/fork.png)

## Add your data

Finda can read data formatted as [geojson](http://geojson.org/geojson-spec.html) or data in [json](http://http://json.org/) format from [Socrata's Open Data Portal](https://www.socrata.com/products/open-data/) through the [SODA API](https://dev.socrata.com/docs/endpoints.html). If your data is on some other format (excel file, csv) you will need to convert it before using Finda.

###Flat geojson

To edit the data in Finda open the data.geojson file.

![Open the data file](wiki/../readme_img/open_data_file.png)

The geojson specification requires that objects be stored in a FeatureCollection. An empty FeatureCollection looks like this:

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

Edit the [Configuration](Configuration) to specify the data type to be a flat file:

    "data_type": "flat",
    "geojson_source": "data.geojson"

Commit your changes!

![Save your changes](wiki/../readme_img/commit.png)

###SODA data

Edit the [Configuration](Configuration) to specify the data type to be a Socrata query:

    "data_type": "soql",

And then specify the soql query, for example, to get open building permits labelled "Roxbury" from the city of Boston.

    "geojson_source": "https://data.cityofboston.gov/resource/msk6-43c6.json?$select=owner,address,permitnumber, worktype, permittypedescr, description, applicant, declared_valuation, issued_date, expiration_date, sq_feet, location &$where=city = 'Roxbury' AND owner IS NOT NULL AND status = 'OPEN' " 

## Serve it

If you've forked the project on github then the hosting is already taken care of using github's [gh-pages](http://pages.github.com/#vanilla-step-1).

Navigate to http://your-github-username.github.io/finda to view your new website.

## Configure it

To configure the elements on the page edit the [Configuration](Configuration).
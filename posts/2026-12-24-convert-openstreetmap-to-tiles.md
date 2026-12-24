---
title: Converting latitude and longitude to OpenStreetMap tiles
description: How to convert latitude and longitude coordinates to OpenStreetMap tile numbers
tags:
  - openstreetmap

---

Outline: 

Recently wanted to add a feature to waveshare eink project, a map with all nearby flights on it. The map would be centered around the user's provided location. 

Location given in lat long. Lat long needed to be converted to tile numbers, to get tile URL.  

Needed to get surrounding tiles to form a grid. Adding/subtracting based on grid position. 

Nearby flights from adsb.fi, provided in lat long. Convert to tile numbers to overlay on map. 


---

I recently wanted to create a new feature for my waveshare eink project, involving a map that displayed all nearby flights. 

![Map of flights near Heathrow airport](/assets/images/converting-openstreetmap-lat-long/001.png "Map of flights near Heathrow airport")

The user was already providing the location in latitude and longitude, but to display the map tiles I needed to figure out which ones their location corresponded to. 

The [OpenStreetMap wiki](https://wiki.openstreetmap.org/wiki/Slippy_map_tilenames) proved invaluable for this, but it did take me a while to understand how one would go from a location:


```
51.508056, -0.128056
```

to a tile URL:

```
https://tile.openstreetmap.org/19/261957/174337.png
```

The `19` was straightforward, it's the zoom level of the map. The other two require understanding the grid system that OpenStreetMap uses. 

## The grid system

At different zoom levels, OpenStreetMap divides the world into a grid of 2<sup>zoom</sup> * 2<sup>zoom</sup> tiles. So at zoom level 0, there's just 1 tile covering the entire world. The tile is 256 pixels by 256 pixels (at the time of writing, anyway).  

{% figure "/assets/images/converting-openstreetmap-lat-long/0.png", "Zoom level 0 tile showing the entire world", "", false %}

At zoom level 3, the world is divided into 2<sup>3</sup> * 2<sup>3</sup> = 8 * 8 = 64 tiles. Here I've overlayed a grid over a world map to illustrate. 

![Zoom level 3 tiles showing the world divided into 64 tiles](/assets/images/converting-openstreetmap-lat-long/002.png)

So as the zoom level increases, the number of tiles grows pretty rapidly. 

At zoom level 19, the maximum, we reach nearly 275 billion tiles. It's no wonder that hotlinking to OpenStreetMap is discouraged for heavy usage, the strain on their servers would be immense. 


## The tile URLs

The format for OpenStreetMap tiles is:

```
https://tile.openstreetmap.org/{zoom}/{x}/{y}.png
```

Where `{zoom}` is the zoom level, and `{x}` and `{y}` are the tile coordinates within the grid at that zoom level.

Now, on the 8*8 grid above (zoom level 3), eyeballing the tile I want is easy to do. For the middle of South America I can easily see that it's at `2,4`. Which means the URL would be:

```
https://tile.openstreetmap.org/3/2/4.png
```

{% figure "/assets/images/converting-openstreetmap-lat-long/4.png", "Zoom level 3, South America at tile 2,4", "", false %}

However, as the zoom level increases, the grid becomes much finer. And importantly, the projection plays a big part in determining where a given location would fall within. 

## Web Mercator projection

OpenStreetMap uses the Web Mercator projection, a specific variant of the well-known Mercator projection. In Mercator, the map is increasingly distorted the further you move from the equator, however its usefulness is that north always points in the same direction, which makes panning and zooming easier. Web Mercator differs from regular Mercator projection slightly; it treats the Earth as a perfect sphere rather than an ellipsoid. 

This decision has some implications detailed in a [Cartographica report](https://www.researchgate.net/publication/265895464_Implications_of_Web_Mercator_and_Its_Use_in_Online_Mapping). At wide zoomed-out views, this difference is imperceptible (on a regular wall map this would be about 1.5mm), but it becomes increasingly noticeable at higher latitudes and zoomed-in scales, with differences of up to 50km. Further, local angles (such as the angle at which two streets intersect) are normally preserved with regular Mercator, but aren't always perfectly preserved with Web Mercator. 

There's more; because Mercator stretches towards infinity at the poles, Mercator projection in general cannot represent the poles themselves. This is a reason that Web Mercator based maps cut off at 85.051129° latitude in order to fit the world into a perfectly square 2<sup>x</sup> by 2<sup>x</sup> tile grid. This decision may need revisiting in a few hundred million years though, given [contintental drift](https://en.wikipedia.org/wiki/Supercontinent_cycle). 

It's not known exactly why Web Mercator was chosen over Mercator or over other projections, but might be related to its efficiency at volume of usage. To [quote a cartographer](https://mapthematics.com/forums/viewtopic.php?f=8&t=251), 

> "The difference in complexity between the spherical and ellipsoidal versions of the Mercator could add up to tens of millions of dollars per year."

In any case, at some point someone decided that it was good enough. Eventually Google Maps adopted it and made it popular, and the rest of the web mapping world followed. Like many other technological decisions, it was good enough for its intended general purposes. 

## Converting latitude and longitude to tile coordinates

That was a bit of background, and on to the more practical part which is thankfully a solved problem. The page helpfully includes code snippets for converting latitude and longitude to tile coordinates at a given zoom level. 

```python
import math
def deg2num(lat_deg, lon_deg, zoom):
  lat_rad = math.radians(lat_deg)
  n = 1 << zoom
  xtile = int((lon_deg + 180.0) / 360.0 * n)
  ytile = int((1.0 - math.asinh(math.tan(lat_rad)) / math.pi) / 2.0 * n)
  return xtile, ytile
```

There's a lot going on here but it can be broken down step by step. I'm basically rehashing the OpenStreetMap explanation with some added context. 

Suppose we want to find the tile for Trafalgar Square at `51.508056, -0.128056`, zoom level `19`. 


### Projecting to Mercator plane

The X projection stays as-is, `-0.128056`, because east-west distances are uniform on a flat Mercator grid.

The Y projection uses `asinh(tan(lat_rad))`. 

```python
import math
x_proj = -0.128056  
y_proj = math.asinh(math.tan(math.radians(51.508056)))  # 1.0522915708620706
```
That y_proj formula is the curve that north-south distances follow at different latitudes on a Mercator projection. 

{% notice "info" %}
To find that `±85.0511°` cutoff mentioned earlier, where the vertical range hits `±π` and forms a square, you just run the formula in reverse. 

```
math.degrees(math.atan(math.sinh(math.pi)))  # gives 85.0511287798066  
```

{% endnotice %}

### Normalizing to a 1 by 1 square

With the X and Y projections, we then need to normalize them to their positions on a 1 by 1 square. Remember, the original coordinates are based on a system where `(0,0)` is at the _center_ of the map, and we're shifting them to a system where `(0,0)` is at the top left.

Dividing X by 360 will reduce its value into a range between `-0.5` and `+0.5`, because the longitude spans `-180` to `+180` degrees. Simply add `0.5` to shift it into the range `0` to `1`.

Because Y was converted to radians, and the latitude spans from `-π` to `+π`, dividing Y by `2π` will reduce its value into a range between `-0.5` and `+0.5`. Subtract the value from `0.5` to shift it into the range `0` to `1`.

So, 

```python
x = 0.5 + x_proj / 360  # 0.4996442888888889

y = 0.5 - y_proj / (2*math.pi)  # 0.332522594923366
```

Drawing this visualization helped me understand the Web Mercator normalization to a 1 by 1 square. 

![Web Mercator Normalization](/assets/images/converting-openstreetmap-lat-long/003.png)


### Scaling to zoom level tiles

That value above is for a 1 by 1 square. To convert it to the tile coordinates at zoom level 19, we multiply that value by `2**19`, the number of tiles along one axis at that zoom level. The resulting tiles need to be integers, so just wrap them with `int()`.

```python
zoom = 19
x_tile = int(x * (2**zoom))  # 261957.50493297778 --> 261957
y_tile = int(y * (2**zoom))  # 174337.6062471817 --> 174337
```

And with that, we can build the OpenStreetMap tile URL!

```python
url = f"https://tile.openstreetmap.org/{zoom}/{x_tile}/{y_tile}.png"
print(url)  # https://tile.openstreetmap.org/19/261957/174337.png
```


{% figure "/assets/images/converting-openstreetmap-lat-long/174337.png", "Trafalgar Square Tile", "", false %}

To show the same location at a different zoom level becomes easy once you have the tile numbers, simply divide by `2**(current_zoom - new_zoom)`. 


## The Waveshare project

There was a little more involved integrating it into my [waveshare eink dashboard project](https://code.mendhak.com/waveshare-epaper-display/privacy/map/). 

The dashboard usually runs on an 800x480 resolution eink screen. So I can't just grab a single tile, I'd need a grid. I built up a grid of 5x3 tiles to cover the entire display, placing the main user's location tile at the center. Figuring out the surrounding tiles was just a matter of simple adding and subtracting from the x and y tile coordinates. 

Overlaying the aircraft was a matter of fetching from the [ADSB.fi API](https://github.com/adsbfi/opendata/blob/main/README.md), which provided a list of aircraft positions within a specified radius of a location. Similar to before, convert the position to a tile coordinate, but this time without the int(), and subtract that new position from the top left tile coordinate, which gives the pixel position to place the aircraft. 

```python
def latlon_to_screen_position(latitude, longitude, zoom, origin_x, origin_y):
    """
    Convert a lat long to screen pixel coordinates. We subtract the origin x,y (the global-pixel coordinate of the canvas top-left).
    Returns pixel coordinates (x, y)
    """
    n = 2**zoom
    world_x = (longitude + 180) / 360 * n * 256
    world_y = (1 - asinh(tan(radians(latitude))) / pi) / 2 * n * 256
    return world_x - origin_x, world_y - origin_y
```

The full implementation can be found in the [Waveshare ePaper display project](https://github.com/mendhak/waveshare-epaper-display/blob/master/scripts/screen_map_get.py#L86-L94).





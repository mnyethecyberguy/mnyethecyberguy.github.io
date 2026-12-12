---
icon: lucide/globe
tags:
  - Data Science
  - Python
---

# Plotting Spatial Data

Spatial data analysis is becoming increasingly important as we have more access to geographical data. Visualizing our data on a map is powerful storytelling. For example, displaying global COVID-19 statistics over a map is much more effective than presenting them on a mundane table. In this section, we will learn how to plot the number of COVID-19 deaths per country over the world map. It should be noted that matplotlib has several extension modules for plotting geographical data. However, we will use the basic plot function to achieve our objective.

Download the following cvs file and the map image (map.png) to test the code in this section.

File: covid19_deaths_global_geo

```py
df=pd.read_csv('covid19_deaths_global_geo.csv')
print(df.head())
print(df.columns)
```

Our dataset includes county names, their latitudes (Lat) and longitudes (Long), and the number of deaths each day in the last two months. The dataset has a column for each day. For some countries, the data is broken down in terms of Province/State, and their latitudes (Lat) and longitudes (long) are also provided. Latitude is a measurement on a map of location north (+90) or south (-90) of the Equator (0). Longitude is a measurement of location east (180) or west (-180) of the prime meridian (0) at Greenwich, London. In our dataset, for example, the latitude and longitude of the USA are (37.0902, -95.7129), corresponding to Kansas. We will use longitude and latitude as x- and y axes, respectively, on our plot.

Now, let us plot the latitudes against longitudes to see all geographical locations on a figure. The figure almost looks like a word map. We will add the actual world map as a background later. In the following code, we set the marker size to 2 for all locations.

```py
plt.scatter(df['Long'], df['Lat'], zorder=1, alpha= 0.2, c='b', s=2)
```

Let us set the size of the markers to the number of deaths on a target day as shown below.

```py
plt.scatter(df['Long'], df['Lat'], zorder=1, alpha= 0.2, c='b', s=df['4/1/2020'])
```

The resulting figure does not look professional at all. This is a good example of a bad visualization. The audiences of this visualization are not interested in the actual number of deaths. They would like to see a quick comparison of the countries. Therefore, we will use relative marker sizes. In the following code, the sizes array holds the size of the marker for each country. We set the marker size as 4, 20, 200, and 400 to indicate the number of deaths less than 100, between 100 and 2000, between 2000 and 10000, and more than 10000.

```py
#set marker sizes. 
targetday='4/12/2020'
sizes=np.zeros(df.shape[0])
print(sizes)
for i in range(0,df.shape[0]):
    if df[targetday][i] < 100:
        sizes[i]=4
    elif df[targetday][i] < 2000:
        sizes[i]=20
    elif df[targetday][i] < 10000:
        sizes[i]=200
    else:
        sizes[i]=400  
 
#plot with the new marker sizes.
plt.scatter(df['Long'], df['Lat'], alpha= 0.2, c='b', s=sizes)
```

Now we are ready to lay our plot over the World map. There are different ways to obtain a map. We can download maps from opestreetmap.org as an image by specifying the maximum and minimum of latitudes and longitudes as the bounding box data. Alternatively, we can use a Python library (Geopans, or Basemap) to create a map. In either case, matching a background map with the overlaying data is a process of trial and error. We will use a map image created by Geopandas. The details of Geopandas is out of scope for this exercise, but the code of creating the map image is given at the end for the interested readers.

In the following code, the imread() function reads the map image into the code and then the `imshow()` function displays the code. Since the map image was created by a map generation program, the latitudes and longitudes are plotted in the correct location.

```py
BoundingBox=(-180, 180, -90, 90)
print(BoundingBox)
 
#plt.axis('off')
BoundingBox=(-180, 180, -90, 90)
plt.axis('off')
img= plt.imread('map.png')
plt.imshow(img,aspect='equal',extent=BoundingBox)
plt.show()
```


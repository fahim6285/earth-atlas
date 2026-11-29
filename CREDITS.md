# Credits and sources

Earth Atlas stands on the work of others. Thank you to everyone below. Files in tex/ were resized, compressed or recoloured for fast web use.

## Software

- three.js r128, MIT licence, Copyright 2010-2021 three.js authors. https://threejs.org

## Imagery

- Earth day, night and relief imagery: based on NASA Earth Observatory and Visible Earth imagery (Blue Marble and Black Marble families). NASA media is generally not copyrighted; see the NASA media usage guidelines at https://www.nasa.gov/nasa-brand-center/images-and-media/

## Natural Earth layers

Natural Earth is a free, public domain map dataset (https://www.naturalearthdata.com), used here from the project copy on GitHub. It supplies:

- Country borders, state and province borders, rivers, lakes, railways and major highways, each drawn as its own image layer.
- Towns and cities: the Populated Places dataset, keeping places above 150,000 people, with name, position, population and country.
- Airports (large and mid-size only) and major ports.

## India districts layer

The India districts layer was built from a public GeoJSON file of Indian district boundaries (760 districts, each with a district name, a state name and a vintage tag such as 2011_c). The boundaries were drawn onto one transparent image of India, and the middle of each district largest outline became its label point, saved with the names in tex/places.json. The exact name of the original GeoJSON file or its publisher was not recorded when the layer was built, so no specific publisher is claimed here. If you know it, or you hold rights to it, please open an Issue so it can be credited or replaced.

## Known limits

- Most district boundaries date from 2011. Districts created later, such as those formed in Andhra Pradesh in 2022, are not in the data.
- There are no villages, local roads or flight routes, only airports.
- Towns below 150,000 people are missing, so small towns will not appear.
- Boundaries are illustrative only and are not an official map. They express no opinion on any border or territory.

## Notices

- NASA and other named organisations do not endorse or sponsor this project, and their names and logos are not used as branding.
- Rights remain with the original creators. If something is missing, wrongly credited or should be removed, please open an Issue and it will be fixed quickly.
- See DISCLAIMER.md and LICENSE. The MIT licence covers the code only.

## How to cite

See CITATION.cff, or use the Cite this repository button on GitHub.

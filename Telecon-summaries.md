## 2015-05-06
Michael gave an update on clustering. He was working on positions from subimage to HiRISE full frame image and developing code to reconstruct the full frame HiRISE frame from the P4 tiles. He had some difficulty that we talked through on the call and seemed to solve, so he know gets the correct dimensions when assembling P4 tiles into full frame images. 

Meg ran her user statistics code to get final numbers for Season 2 and Season 3 to update the current versions of plots and values in the first half of the paper draft. She can confirm that nearly all tiles have 30 looks or more, and those that don't have very close to 30. 

That brought discussion about how to handle identifying final clusters. Our tiles have varying numbers of volunteers looking at the images, and so we need to account for the fact that more eyes looked at one image and marked than another tile, so we may be more sensitive to finer features on the tile where more people classified, but we want a catalog that's uniform so we need to do some scaling/adjusting for how many people marked per tile when identifying the final sources for the catalog. 

We also talked about overlap areas between images and whether we need to treat those regions differently than the centers of the image. Michael's going to plot up some titles and their adjacent tiles to look at the overlap and how people are marking those features for the next call on main P4 science.  

 Panoptes P4 CTX project - everyone seems willing to try and get this going for the May 21st launch date. The interface is mostly made, we made some tweaks on the call (I forgot none of the above option).  We took a look at the work flow builder and discussed what is really left to do if we decided to go for launching on May 21st. We discussed the images and a rough range of L_s that we would need to take for the CTX images. It looks straight forward to cut the images up into tiles since CTX images just work with ISIS. I'm going to grab the list of CTX images and see how many so we can discuss further if we want to narrow down the list. Anya and Michael were going to try and take a stab at writing some text about what CTX is and spider formation for the science page of the site. We agreed to continue discussions on email so Candy and everyone interested on the P4 listserv can be informed and discuss. Meg will send out an email with more todo and discussion items. 

## 2015-03-28
Notes on last week's call - Anya, Candy, Meg, and Michael were on the call.

Update on BBC Stargazing live - we didn't get a considerable bump in classifications this time around. The project that was launched by the Zooniverse (Snapshot Supernova) was on the new panoptes system.

Clustering - Michael updated his code so that the number of markings that go into a cluster is outputted. He's working on an algorithm to combine blotches and fan clusters to make final sources. Meg has previously sent Chris Lintott's thoughts on one way to do this.

Latitude/longitude conversion checks - Meg checked that the pipeline her summer student came up with is actually able to reproduce the latitude and longitude  in the non map images accurately enough for our purposes. She put down some random markers around features in a non-map image with SPICE info created by Chuhong's pipeline and then used ISIS to get the lat and lon and then used ISIS to get the corresponding x, and y position in the larger map-projected merged RGB image. The corresponding features were marked so the conversion looks good.

Translation from P4 tile to full frame HiRISE image - Meg double checked the conversion from P4 tile to HIRISE frame and sent the equation on to Michael who's incorporated that into his pipeline.

Update on text - Anya has written some introductory text for the Inca City section. Needs reduced clusters to do more at this point.

Nottingham Cratering Project - brief update. It should be going live

Manhattan Season 4 - Inca City Season 4 + bit of Season 5 & Season 1 is nearly all classified. Chris Snyder has prepped the Season 4 Manhattan images for upload so when Inca City is done, these images will go live. Michael is going to check that all available Manhattan images from Season 1 have been classified and if not put a list on github for Chris Snyder to go live.

Next region after Manhattan to go live - discussion of where to go next. Since a small amount of Ithaca Season 1 has been classified, there was some discussion of going back to that after Manhattan is complete.

Spider project - discussion of the decision tree. Ideally want a multiple choice question. Meg sent around example CTX images [ ~600 x 400 (width x height) pixel cutouts ]from a selection of images that were reviewed during the call.  We agreed that this resolution is good for human review. We determined that it's difficult to differentiate between  polygons and lace terrain. There isn't enough resolution from CTX so they should be lumped together as some sort of 'patterned ground". We came up with the categories: spiders, baby spiders, swiss cheese terrain, craters,  'patterned ground', none of the above. Meg is going to update the decision tree pdf and send off to Chris Lintott for review and input.
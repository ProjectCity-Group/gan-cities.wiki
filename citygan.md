# citygan module


### class citygan.CityGan()
Bases: `object`


#### generateMap()
Generate a map in uint8 RGB format


#### initialize()
Initialize the GAN - should be called after either the model has been loaded
or training on a set of data has completed.


#### loadMapsFromDir(dirName)
Loads training data from a directory - all maps are expected to be in PNG uint8 RGBA format
Args:

> dirName: The location of the folder in which the maps are located


#### loadMapsFromNpy_(filePath)
Load map training data from numpy file
Args:

> filePath


#### loadModel(filePath)
Load a keras model
Args:

> filePath: The location of the model


#### saveGeneratedMap(imageData, fileName)
Save a map in uint8 RGB format


#### train(numEpochs=500, batchSize=128)
Train the GAN on a previously loaded set of data.
Args:

> numEpochs: The number of epochs to train for
> batchSize: The size of each training batch


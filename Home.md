Welcome to the math-handwriting-lib wiki!

## How to generate the CSV data files and training the Java (encog) token engine
Example command lines

1. `mvn clean install -DskipTests`
2. `mvn exec:java -Dexec.mainClass="me.scai.handwriting.ml.TrainTokenRecogEngineSDV" -DhiddenLayerSize=100 -DmaxIter=200 -DtokenDir=/home/shanqing/plato/token-data -DdataDir=/home/shanqing/plato/token-ml-data -DengineDir=/home/shanqing/plato/token-engines`

Note that here you need to specify the following options in the mvn command line
* **hiddenLayerSize**: The size of the hidden layer
* **maxIter**: Number of training iterations 
* **tokenDir**: Path to the token data directory (see the [Token data repository](https://github.com/Glyphoid/token-data))
* **dataDir**: Path to the folder where the CSV machine-learning data will be written. These files can then be used by other token engine implementations, such as the TensorFlow token engine. 
* **engineDir**: Path to the folder where the serialized TokenRecogEngineSDV will be written

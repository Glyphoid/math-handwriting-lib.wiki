# How to build glyphoid math-handwriting-lib
1. Get the token set data from the [tokensets repository](https://github.com/Glyphoid/tokensets) 
2. cd to the root directory of math-handwriting-lib (i.e., where the pom.xml is)
3. On Linux and Mac, do

    `mvn clean install -DtokenSetPathPrefix=${TOKENSETS_DATA_DIR}/TS_`

    On Windows, do

    `mvn clean install -DtokenSetPathPrefix=${TOKENSETS_DATA_DIR}\TS_`

The environment variable tokenSetPathPrefix tells the tests in math-handwriting-lib the location of the test token set files. 
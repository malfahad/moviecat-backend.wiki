Checkout / Clone the app.

run `mvn clean install`

This builds the app, and outputs a jar file in the target directory


There are automated tests that run during the build process.

The tests require that the:

`~/.credentials.env` file be available and populated, and

`dbConfig.yml` be available at the root of the project - right next to the pom.xml file.


Once these 2 pre-requisites are met, and the right information is present in the files above, the application will build successfully.
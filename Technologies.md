Technologies to use for this project:

## Website 
### _Informational / Provides invite URL_ 

**Language**
 - Javascript
   - React


## For the Bot
### _Serves all channels implementing MusikDrone_

**Build system**
 - Gradle

**Language**
 - Java
   - Log4j2
   - Lombok
   - Sentry
   - LavaLibrary
   - Javacord
   - Mockito

**Database/Storage**
 - AWS S3
 - AWS DynamoDB

**Hosting**
 - To be hosted on EC2 t2.micro instance (possible scaling in the future if necessary)

## Discord Plugin (Perhaps)
### _Allows for users to see playlist, skip forward or back, etc_
 - Javascript
   - React


## Tenets
**Tests**
 - Unit tests
 - Functional tests

**CI/CD**
 - AWS CodePipeline?

**Near-zero downtime**
 - Allow for little-to-no downtime during upgrade/rollback
   - Also AWS related Deployment?

**Maintainable**

**Scaleable**

**Documentation**
 - Program architecture
 - Make Wiki pages for most aspects
 - Document in code

**Experiment!**
 - Try new technologies
 - Use as much of free tier AWS as possible
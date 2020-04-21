1. Commands
   1. docker ps : List of container running
   2. docker ps -a  :  List of containers which are exited
   3. docker run -it microsoft/windowsservercore cmd : Run command prompt inside a container and exit will return
   4. docker images : list of images on machine
   5. docker pull <imagename> : Pull image from docker hub
   6. docker inspect <containerId> : first two digits. Gives all configuration it also have ipaddress which will be used for browse. Important command for inspecting everything for images.
   7. docker commit: Create image without name
   8. docker tag <id in previouscommand> <imagename>  create tag and image name
   9. docker history <imagename> --no-trunc  : provides layers in images. it has all images mentioned in dockerfile
   10. docker build .        : Run this command in path which has dockerfile. 
   11. docker-compose <-f <list of .yml files>> -config  running multiple containers
2. Visual Studio and Docker
   1. Click on Docker-compose solution and build, In debug mode, it creates Empty folder under Project folder->obj->docker
      In release mode, It creates publish folder under Project folder->obj->docker
   
  
 
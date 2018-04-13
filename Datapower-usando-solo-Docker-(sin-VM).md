> Requisito previo: Tener Docker instalado en el SO.

## Entorno de desarrollo

DataPower Gateways no requiere de un entorno de desarrollo formal. La mayor parte de la configuración se realiza mediante la GUI Web. Si tiene que escribir artefactos de desarrollo, tales como JavaScript o XSLT se puede utilizar cualquier editor de texto y el uso de montajes de volúmenes en Docker para que estén disponibles para el sistema de archivos del contener de DataPower. Es lo mismo si desea cambiar la configuración, cada vez que guarde los cambios, DataPower escribe los archivos. Cuando los archivos se encuentran en los directorios que son los dos volúmenes Docker y en el control de versiones, no hay necesidad de copiar archivos de un lado o hacer algo especial, sólo probar las modificaciones.

### Obtener un DataPower funcionando

La implementación de la primera integración en DataPower debe ser una experiencia sencilla. Los siguientes pasos deben funcionar para esto:

1. Abra la consola de comando y cree un nuevo directorio llamado DataPower. Donde se ejecutará el contenedor DataPower desde este directorio

`cd DataPower`

 
2. Realice un pull de la imagen Docker de DataPower de DockerHub. Esto es opcional, Docker es lo suficientemente inteligente como para obtener la imagen cuando se ejecuta. Sin embargo, esto podría ser un buen momento para familiarizarse con lo que la imagen proporcionada. Ver la página de DataPower ibmcom/datapower para más detalles:

`docker pull ibmcom/datapower:latest`


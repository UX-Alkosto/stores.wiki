# Proceso para generar una nueva versión

Esta guia detalla los pasos para generar una nueva versión de este desarrollo, se recomienda trabajar los cambios en la rama [develop](https://github.com/UX-Alkosto/stores/tree/develop) y posteriormente hacer un [Pull Request](https://github.com/UX-Alkosto/stores/compare/master...develop) hacia la rama master.

### 1. Descargar la versión más reciente de la rama master: 
```git
git fetch origin master
git checkout -b develop
git merge master
```
### 2. Actualizar la versión en el package.json
### 3. Ejecutar el comando `npm run build`
### 4. Hacer commit de los cambios hechos en local incluyendo los archivos de la carpeta /dist `git commit -m`
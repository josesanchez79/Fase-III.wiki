Para contribuir al código, siga los siguientes pasos:

- Ir a https://github.com/josesanchez79/Fase-III y dar click en "Fork", copiar URL generada y pegar en navegador
- Usando la terminal, ir a folder dónde se clonara el repo usando $cd .. y la dirección del folder.
- Usando la terminal, usar $ git clone <url del fork>
- Ir al folder creado usando $ git <foldername>
- Connectar fork a repo original usando $ git remote add upstream https://github.com/josesanchez79/Fase-III
- Crear nuevo branch usando $ git branch <BRANCHNAME>
- Para trabajar en el branch, usar $ git checkout <BRANCHNAME>
- Una vez realizados los cambios, hacer un commit y push al fork usando: $ git add <FILENAME> y $ git commit -m "<commit message>"
- Para el push, usar $ git push origin <BRANCHNAME>
- Una vez satisfecho con los cambios en el fork hacer un pull request
- Ir al fork y dar click en new pull request
- Selecciona la branch que deseas subir
- Dar click en create pull request
- Dar click en send pull request
# Bitácora del laboratorio de rescate .
1. ¿Qué muestra cada comando? ¿Qué es el código que aparece al inicio de cada commit?git log muestra todo el historial de commits con detalles (autor, fecha y mensaje), y git log --oneline muestra lo mismo pero resumido en una sola línea. El código del inicio es el hash, que es el ID único de cada commit para identificarlo.

2. ¿Por qué el segundo git diff no mostró nada? ¿Qué muestra --staged?
El segundo git diff no mostró nada porque ese comando solo enseña los cambios que aún no se han agregado con git add. Como ya estaban preparados, sale vacío. --staged muestra precisamente esos cambios que ya están agregados y listos para el próximo commit.

3. ¿Qué hace git restore? ¿Funcionaría si nunca hubieras hecho commit de ese archivo?git restore descarta los cambios que hice en un archivo y lo deja como estaba en el último commit. No funcionaría si nunca hubiera hecho commit de ese archivo, porque Git no tendría ninguna versión anterior guardada para restaurarlo.

4. ¿Qué diferencia hay entre git restore y git restore --staged?git restore borra los cambios que hice en el archivo. En cambio, git restore --staged solo lo saca del área de preparación (deshace el git add), pero me deja los cambios intactos en el código.

5. ¿git revert borró el commit equivocado o creó uno nuevo? ¿Por qué es la opción segura cuando ya se hizo push?
Creó un commit nuevo que deshace los cambios del commit equivocado. Es la opción segura después de hacer push porque no borra ni altera el historial que ya tienen los demás, solo agrega la corrección encima sin generar conflictos.

6. ¿Qué diferencia hay entre git reset --soft y git revert? ¿Cuándo se usa cada uno?git reset --soft devuelve el historial a un commit anterior pero deja los cambios listos en staging; se usa cuando aún no he hecho push y quiero corregir algo local. git revert mantiene el historial y crea un commit nuevo que revierte el error; se usa cuando ya hice push a una rama compartida.

7. ¿Para qué sirve git stash? ¿Qué hace git stash pop?git stash guarda temporalmente cambios que llevo a medias sin necesidad de hacer commit, dejando el proyecto limpio para poder cambiar de rama. git stash pop vuelve a aplicar esos cambios guardados en mi carpeta de trabajo y los elimina del stash.
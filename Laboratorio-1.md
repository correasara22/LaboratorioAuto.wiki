Dataset escogido: Cancer Data, Dataset con 32 variables
Es un dataset de clasificacion, en el cual se clasifica si es un tumor beningno maligno teniendo en cuenta variables de tipo numericas
Existe solo una caracteristica de tipo binaria que es el target "Diagnosis" el cual puede tomar B y M, el resto de variables en el dataset son de tipo numerica 
En cuanto el protocolo de adquisicion se realizó por aspiracion de aguja del tumor mamario

EDA
Se realizo la distribucion de variables, en primera instancia se evidencio que habia un gran desbalance en el target, es decir hay mas Benigno que Maligno, el cual puede desencadenar un prueba muy grande al saber predecir mas facil un diagnostico Benigno que maligno
Con las demas caractertisticas se puede evidenciar que valor es mas recurrente

Despues se realizo el analisis descriptivo en el cual se pueden evidenciar outliers, se podrian eliminar variables irrelevantes como por ejemplo ID y tambien se puede evidenciar si se debe normalizar o estandarizar

Se realizó un mapa de calor para evidenciar una correlacion entre variables permitiendo dar peso a variables necesarias

Se aplico un pipeline para estandarizar los datos, despues se evaluaron 3 modelos distintos, KNN, Random forest y DNN
Despues de evaluar por metricas los 3 modelos, se observa que el mejor modelo es el de DNN, no hubo overfitting o underfitting ya que el dataset es muy pequeño entonces no habia como sobreajustar
Aunque DNN tuvo el mejor desempeño, se seleccionaria Random forest para reproducirlo gracias a la facilidad que hay en su estructura 

Despues de crear una nueva muestra y evaluarlo en random forest se obtiene que el modelo predice todas las muestras en clase M lo cual no tendria sentido ya que el modelo entreno con una base de datos desbalanceada con mas datos Benignos
Si se modifican las variables en torno a una correlacion entre ellas se puede llegar a evidenciar un mejor resultado

![alt](url)
<img width="1024" height="768" alt="Diagrama de fujo" src="https://github.com/user-attachments/assets/e2c0ce90-a1c4-434d-b126-99f051ba0681" />

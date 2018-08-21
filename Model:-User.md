# Modelo User

User::playerid(name) - **Se remplaza "name" por el nombre de la variable que deseas obtener**

## Variables

* `ORM_ID` - ID del ORM del usuario, se puede usar para guardar su información de la siguiente forma: `orm_save(User::playerid(ORM_ID)); `
* `id` - ID de la cuenta
* `name` - Nombre del jugador
* `password` - Contraseña del jugador
* `kills` - Kills del jugador
* `deaths` - Muertes del jugador
* `xPos` -  Posición X
* `yPos` -  Posición Y
* `zPos` -  Posición Z
* `aPos` - Angulo del jugador
* `interior` - Numero de Interior del jugador
* `skin` - ID de Skin
* `gender` - Sexo
* `level` - Nivel
* `exp` - Experiencia
* `admin` - Admin (1= Admin - 0=User)
* `developer` - Developer (1= Developer - 0=User)
* `IsLoggedIn` - El jugador esta conectado (true o false)


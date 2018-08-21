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

## Ejemplo:

`
// CMD para cambiar de skin | Required: AUTH & SINTAXIS
CMD:setskin(playerid,params[]) {
	if(User::playerid(admin))
	{
		new target, skinn;
		if(sscanf(params,"id",target, skinn)) return  Sintaxis(playerid, "/setskin <PlayerID> <SkinID>", 3);
		SetPlayerSkin(target, skinn);
		User::target(skin) = skinn;
		orm_save(User::target(ORM_ID));
		new string[128];
		format(string,sizeof(string), "AdminActions: Cambiaste el skin de %s a %d",User::target(name),skinn);
		SendClientMessage(playerid,0xFFFFFFFF,string);

	}
	else
	{
		return SendClientMessage(playerid,0xFFFFFFFF,"Error 401: No estás autorizado.");
	}
	return true;
}
`

Welcome to the Proyecto-ARSW-i wiki!

# Nombre por definir 
## ✒️Autores ✒️
* **Juan Mateo Mejia**

## 🚀Resumen🚀

_Este juego es un proyecto de ARSW y esta basado en el clásico juego de 3 en linea, como lo conocemos, el triqui. Este juego va a consistir en en una sala donde dos personas se van a enfrentar para jugar triqui._

### 📋Descripción📋
El juego va a ser montado en una app web y cuya idea principal es que los jugadores consigan hacer una lineal recta o una en diagonal con su símbolo correspondiente. Adicionalmente el juego va a contar con un sistema de registro para que el usuario se pueda registrar y pueda guardar información sobre su perfil, ya sea la cantidad de partidas jugadas, partidas ganadas y partidas perdidas e incluso algún elemento estético que haga desbloqueado completando alguna misión. 


### 🤓Casos de uso 🤓
## Pagina de login
![image](https://user-images.githubusercontent.com/42101956/173468746-9a26b6d9-c93f-4c83-8ea7-16f9e2324ed0.png)

## Pagina principal

![image](https://user-images.githubusercontent.com/42101956/173468849-af951809-3e1e-4f22-ba8d-abf8cbf06512.png)

## Durante el juego
![image](https://user-images.githubusercontent.com/42101956/173468988-8e75f372-9522-49b8-a7d1-312e9bee1d96.png)

## Finalizar el juego
![image](https://user-images.githubusercontent.com/42101956/173469129-390ef365-f4b0-4870-b8dd-2f8f982faa7a.png)

### ⌨️Historias de uso ⌨️

```
* Como Jugador QUIERO crear una cuenta PARA PODER jugar y guardar mi progreso en el juego.
* Criterios de aceptación: 
- Que no haya una cuenta registrada con el mismo correo.
- Que la contraseña tenga una longitud mínima.

```
```
* Como Jugador QUIERO unirme una sala PARA PODER jugar con amigos.
* Criterios de aceptación: 
-La cantidad máxima de jugadores es 2
-El juego no puede haber iniciado
-El juego solo iniciara cuando hayan dos jugadores en la sala 
```
```
* Como Jugador QUIERO desbloquear mejoras estéticas PARA PODER personalizar mi perfil.
* Criterios de aceptación: 
- Las mejoras desbloqueadas deben guardarse
- Se deben cumplir las misiones 
- Las mejoras solo son estéticas
- Las mejoras disponibles deben ser visibles para el jugador
```
```
* Como Jugador QUIERO ver las estadísticas de mi cuenta PARA PODER ver el progreso.
* Criterios de aceptación: 
- Las estadísticas se van a generar automáticamente 
- Las estadísticas no se van poder modificar manualmente 
```

```
* Como Jugador QUIERO los movimientos de mi rival en tiempo real PARA PODER tomar decisiones y conseguir la victoria.
* Criterios de aceptación: 
- Se debe poder ver donde el enemigo puso su ficha en tiempo real
- No voy a poder modificar las celdas que previamente ya fueron usadas
- El juego debe mostrar quien fue el ganador
- El tablero debe mostrar mi personalización, colores y movimientos en tiempo real del jugador enemigo 
```

```
* Como jugador QUIERO ver las estadísticas de mi enemigo PARA PODER saber que tanto me tengo que esforzar.}
* Criterios de aceptación: 
-En el ranking se debe mostrar cuantas partidas ha jugado, cuantas ha ganado y perdido
-Los jugadores no podrán modificar estos datos de forma manual
```
```
* Como Jugador QUIERO volver a la pagina principal PARA PODER iniciar una nueva partida.
* Criterios de aceptación:
- La sala debe desocuparse una vez se declare un ganador
- Los jugadores no deben poder volver al tablero de juego una vez termine la partida
``` 
